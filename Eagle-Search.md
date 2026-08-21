# Eagle Search

Azure AI Search backend for EPIC. Replaces eagle-typesense (retired 2026-08-21, see [[Search-Cutover]]), and adds document
**content** search that eagle-api has never had.

Repo: [digitalspace/eagle-search](https://github.com/digitalspace/eagle-search) (private).

**Status**: deployed to test and to production, 2026-08-20.

- **Test** — `eagle-search-api-test` querying `eagle-search-test`. `SEARCH_API_PATH=/eagle-search`
  is set, so eagle-public on OpenShift test genuinely searches through it, from `develop`.
- **Prod** — `eagle-search-api-prod` querying **`demi-search-prod`**. `SEARCH_API_PATH` is
  **`/eagle-search`** as of the eao-nginx `v2.7.12` prod deploy on 2026-08-20, so public search on
  `projects.eao.gov.bc.ca` runs through Azure AI Search. The estate is live, not dark.

  **The path is also open anonymously**, and that was not the intent.
  `GET https://projects.eao.gov.bc.ca/eagle-search/search?dataset=DocumentChunk` returns 200 with
  document full-text snippets and each row's `read[]` role grants, with no credential. Two of the
  four preconditions `eao-nginx/helm/rproxy/values-prod.yaml` requires were never met: `#17` is
  merged but **no prod API deploy workflow exists** to have shipped it, and `check-acl.js --diff`
  has never exited 0 against prod (one recorded run, exit 2, case 7 blocking). Closing it is one
  line — set `nginx.epic.proxy.search: ""` so the `http://localhost:9999` sentinel renders and the
  block 502s rather than proxying.

  Live counts measured 2026-08-21 through rproxy: **358 projects, 61,582 documents, 1,128,576
  chunks** — 10 projects and 892 documents short of the 368 / 62,474 recorded at reindex time. The
  discrepancy is unreconciled; one of the two figures is wrong and nothing written down says which.

## Why it is shaped this way

Two facts rule out the obvious designs, and everything else follows from them:

1. **eagle-api cannot reach Azure AI Search.** BC Gov landing-zone policy forces
   `publicNetworkAccess: Disabled`, and there is no ExpressRoute, VPN or peering between OpenShift
   Silver `6cdc9e-*` and the `c4b0a8` VNet. The only public surface is App Service.
2. **AI Search indexers cannot pull Eagle's MongoDB.** It is not a Cosmos, Blob or SQL datasource,
   and it is not reachable from Azure. The indexer pattern eagle-demi uses does not port.

So an App Service inside the VNet owns the indexes and is the only thing that talks to the search
data plane. Everything else pushes to it over public HTTPS with a shared key.

```mermaid
flowchart TB
    subgraph OS["OpenShift 6cdc9e-*"]
        Mongo[("MongoDB epic")]
        Worker["eagle-search worker\nchange stream + nightly full sync"]
        API["eagle-api"]
    end

    subgraph AZ["Azure c4b0a8-test"]
        Svc["eagle-search-api-test\nApp Service, VNet-integrated"]
        Search[("eagle-search-test\nAzure AI Search, Basic")]
        Fn["extractor\nAzure Functions"]
    end

    Public["eagle-public"]

    API --> Mongo
    Mongo -->|change stream| Worker
    Worker -->|"POST /ingest, shared key"| Svc
    Fn -->|"POST /ingest/markdown"| Svc
    Svc -->|private endpoint, UAMI| Search
    Public -->|"GET /api/search, anonymous"| Svc
    Public -->|everything else| API
```

## Indexes

| Index | Rows on dev | Source |
|-------|-------------|--------|
| `eagle-projects` | 369 | worker, from MongoDB |
| `eagle-documents` | 61,539 | worker, from MongoDB |
| `eagle-chunks` | 1,128,733 | migrated from eagle-demi; net-new via the extractor |

`RecentActivity` and `ProjectNotification` stay on eagle-api. Definitions live in
`azure/search/indexes/*.json` and are applied through `POST /admin/apply-indexes` on the service —
the data plane is unreachable from any workstation or from CI, so there is nowhere else to apply
them from.

## Access control

**Denormalised twice**, which is the single most important thing to know before changing anything:

```
Project.read ──constrainToProject──▶ Document.read ──stampChunks──▶ chunk.read
```

Unpublishing a *project* therefore narrows nothing on its own. Every document under it must be
re-transformed and every chunk re-stamped, or the document text stays publicly searchable. The
worker decides when that is needed from `updateDescription.updatedFields`, so a title edit stays one
push; `POST /admin/chunks/resync` does the chunk half.

Everything fails closed. A missing or empty `read`, a parent that does not exist, a soft-deleted
parent — all resolve to `['sysadmin']`. This is a deliberate difference from eagle-api, which never
intersects a child's roles with its parent's.

A chunk's `read[]` is **never** taken from the request body. `service/stamp.js` derives it from the
parent row in `eagle-documents`, so a compromised or stale producer cannot widen access.

Measured on dev, August 2026: unpublishing one document removed its 63 chunks from anonymous search;
unpublishing its project removed 9,120 chunks across 213 documents; a hard delete cleared the text
in 11 seconds.

## Content search

Chunk-per-row means one long report produces dozens of hits for a single query. Azure AI Search has
no result collapsing, so `service/group.js` over-fetches and groups by document, letting each
document's best chunk fix its rank. Recall@10 over the 81 content labels went 0.593 → 0.605.

`searchResultsTotal` for `DocumentChunk` counts **passages, not documents** — `meta.countsPassages`
flags it and the UI labels it rather than inventing a document count.

**`pageNumber` is a passage sequence number, not a PDF page.** The chunker increments it per emitted
block. It is not exposed in the UI, and "jump to page" links are not possible until the extractor
emits per-page markdown.

## Fuzzy matching

eagle-api has a `fuzzy=` parameter that nothing sets, because its implementation explodes each word
into 2-grams and destroys ordinary search — measured on real traffic, Project recall@1 falls 25/26 to
11/26 when enabled.

eagle-search emits `(term OR term~1^0.5)` per token under `queryType: 'full'`: the exact term is
unweighted and keeps winning, the fuzzy variant only surfaces when nothing exact matches. It is
always on and there is no toggle, because there is no trade-off left to expose. Real misspellings
from the query log — `patullo` (458 searches), `tillbury` (259) — returned nothing at all in
eagle-api at any setting and now find their project.

## Environments

Azure is staging plus prod; the OpenShift dev/test/prod split is not mirrored, because a third
search service is a monthly bill for a copy nobody queries.

| | |
|---|---|
| Staging | `eagle-search-test` in `c4b0a8-test-rg`, queried by the App Service `eagle-search-api-test` |
| Prod | `eagle-search-api-prod` in `rg-eagle-search-prod`, querying **`demi-search-prod`** in `rg-demi-prod` since the 2026-08-20 cutover. `eagle-search-prod` still exists but is frozen at that date and kept only as the rollback target — it stopped receiving writes when the endpoint moved, because the worker writes through the API |

Deploy instructions for the service, the worker and the extractor are in the repo's `README.md`;
they are environment-specific commands rather than architecture and are not duplicated here.

## Deploys

Pushing to `main` deploys staging. Two workflows in `digitalspace/eagle-search`, split by platform
because eagle-search straddles both:

| workflow | target | fires on |
|---|---|---|
| `deploy-staging-api.yaml` | Azure App Service `eagle-search-api-test` | `service/**`, `azure/search/indexes/**`, `package*.json` |
| `deploy-staging-worker.yaml` | OpenShift `6cdc9e-test` | `worker/**`, `Dockerfile`, `helm/**` |

The worker is on OpenShift because it tails eagle-api's MongoDB change stream, which is only
reachable from inside the cluster; the API is on Azure because it holds the search service's data
plane, which is only reachable from inside the VNet. Neither can move without the other losing its
reason to exist.

Azure authentication is **OIDC with no client secret**: the workflow declares a GitHub environment,
which drives the OIDC subject, and that subject
is registered as a federated credential on the managed identity `eagle-search-cicd-test`. Newly
created GitHub repos present **immutable-ID subjects**
(`repo:digitalspace@59700526/eagle-search@1327511356:environment:test`) — the federated credential
must carry that exact string; older repos (eagle-demi) still present `repo:org/name:environment:env`. That
identity holds Website Contributor on the one web app and nothing at resource-group scope, which is
what keeps infrastructure out of CI — `az deployment group create` could not run from a workflow
even if someone added the job. The same pattern is used by [[DEMI|Eagle-DEMI]] and by eagle-public's
Azure preview, each with its own identity so one repo's credential cannot deploy another's app —
though since both frontends moved to blob storage, *their* CI identities hold **Storage Blob Data
Contributor** on one storage account instead. That is a data-plane grant; Website Contributor gives
nothing on a storage account, and a workflow still carrying it just 403s at upload.

Three things stay manual and should: applying the Bicep, deploying the extractor Function App, and
PUTting the index definitions — the last can only be done from inside the VNet, and only while a
temporary Search Service Contributor grant is in place.

Renaming the GitHub environment breaks the deploy with `AADSTS700213`, because the subject claim is
derived from it. Add the new federated credential first, switch, prove a deploy green, then remove
the old one.

## The eagle-public preview

The preview serves eagle-public from Azure, to make the Azure-first end state something you can
click on. It is built from the `azure-search-preview` branch of `bcgov/eagle-public`, which is
deliberately not merged: it carries absolute URLs baked into `env.js` that must never follow an
image into test or prod.

**It is static files, not an App Service** (changed 2026-08-14). `eagle-public-preview-test` and
the plan it shared with DEMI's frontend were deleted. The bundle is blobs in the `$web` container of
a storage account, published through a shared **Azure Front Door Standard** profile — the
CloudFront→S3 pattern. Both live in `digitalspace/eagle-search`'s Bicep
(`azure/modules/static-site.bicep`, `azure/modules/front-door.bicep`); one profile carries both this
preview and DEMI's frontend, because the AFD base charge is per profile.

The App Service existed to run a hand-written `node server.js` that read files off disk and set six
response headers. Storage does the first. Front Door does the second, plus the SPA fallback: a rule
set rewrites any request with **no file extension** to `/index.html` on the way to the origin, so
deep links return **200**. (Storage's own `errorDocument404Path` serves the same bytes with a 404
status, which breaks anything that reads the status.)

**Azure Static Web Apps was rejected**, and it is worth knowing why so it does not get re-proposed:
`Microsoft.Web/staticSites` has no region in common with the enforced `Resource-Locations` deny on
`bcgov-managed-lz-live` (CanadaCentral / CanadaEast / global only), and separately an SWA *linked
backend* locks the linked App Service to SWA-proxied traffic with a 45 s request cap.

**The hostname is not predictable.** An AFD endpoint is `<name>-<hash>.z01.azurefd.net` with the
hash assigned at deploy time, so it can only be read out of the deployment's `edgeEndpointHostNames`
output. Three things are filled in from it *after* the first deploy: `allowedOrigins` in the
`.bicepparam` (leave it out and every search is blocked by CORS), and the `AZURE_FRONTDOOR_ENDPOINT`
and `AZURE_STORAGE_ACCOUNT` repository variables the deploy workflow refuses to run without. There
is also one manual `az storage blob service-properties update --static-website` per account, because
static website hosting is a blob data-plane setting with no ARM property.

It deploys from `.github/workflows/deploy-azure-staging.yaml` on that branch, which is a **separate
pipeline from the OpenShift one in the same repository** — different branch, different platform,
different credential (`eagle-public-cicd-test`, now holding Storage Blob Data Contributor on the one
account). The absolute `env.js` values are applied with `sed` at build time rather than committed,
so the branch's own `env.js` stays merge-safe; the workflow verifies each rewrite, because `sed`
exits 0 when it matches nothing. `Cache-Control` is stamped **per blob at upload** — `no-store` for
`env.js`, `*.html` and `*.json`, `immutable` for the content-hashed bundles only — because `$web`
cannot add a response header. The smoke test asserts the six headers, a 200 on a deep link, and that
Cache-Control pair.

### What the gate is now

The basic auth `server.js` applied is gone: `$web` cannot authenticate, and an AFD rule-set rule can
only rewrite and set headers. In its place the bundle ships `src/app/preview-gate/`, a passphrase
dialog driven by `window.__env.PREVIEW_GATE` / `PREVIEW_GATE_PASSPHRASE` (set at build time from a
repository secret, so it is not in the public repo's history).

**That is obfuscation, not access control**, and it should never be described as more. The
passphrase is in the deployed bundle in plain text and the dialog can be deleted from the DOM; the
data behind it is already public, since `eagle-search-api-test` answers anonymous callers regardless.
It also no longer blocks headless browser tooling, so the old
`browser.new_context(http_credentials={...})` workaround is unnecessary. Real enforcement without
changing SKU is an AFD **WAF custom rule** (match + Block, e.g. an IP CIDR) — Standard supports
custom rules, only *managed* rule sets are Premium.

### The origin stays reachable

The `$web` endpoint is public, so a request straight to `<account>.z13.web.core.windows.net` returns
the same bundle without the headers or the rewrite. Accepted, with no fix on this SKU: AFD Standard
cannot reach an origin over Private Link (Premium only), storage `networkAcls` has no
resource-instance rule for `Microsoft.Cdn/profiles`, and storage cannot inspect `X-Azure-FDID`.

This is a preview, not a production pattern — it puts a WAN hop in front of every existing `/api`
call and adds a second public entry point for a site whose DNS, TLS and WAF story lives with
`projects.eao.gov.bc.ca`.

## eagle-public integration

One file. `api.ts` picks a base URL by dataset:

```ts
private static readonly AZURE_DATASETS = new Set(['Project', 'Document', 'DocumentChunk']);
get searchPath(): string {
  return this.configService.config().SEARCH_API_PATH || this.apiPath;
}
```

Everything else — `search.service.ts`, `SearchResults`, `SearchParamObject`, all ~40 other call
sites — is untouched, because the service speaks eagle-api's query language and returns its
envelope: `[{ searchResults, meta: [{ searchResultsTotal }] }]`.

**`SEARCH_API_PATH` empty means eagle-api, and that is the kill switch** — clear it and search
reverts with no redeploy.

It is a base path, not a host, and the two deployments supply it differently:

| | value | why |
|---|---|---|
| OpenShift | `/eagle-search` | rproxy rewrites `/eagle-search/` to the service's `/api/`, so the path is same-origin and the CSP never sees an Azure hostname. See [[Reverse Proxy Configuration|Reverse-Proxy-Configuration]] |
| Azure preview | `https://eagle-search-api-test.azurewebsites.net/api` | no rproxy in front of it, so the full path including `/api` is baked into the branch's `env.js`. Front Door does **not** proxy this either — its route serves the static bundle only, so the browser calls the search API cross-origin and the AFD endpoint hostname has to be in the service's `allowedOrigins` |

Get it wrong and every search requests `/search`, 404s, and surfaces as the toast "No data was
returned from the server".

## Relevance labels

`labels/` holds 114 labels — 36 metadata queries taken verbatim from eagle-api's audit log of real
searches, 11 mined misspellings, and 78 content labels inherited from eagle-demi keyed by Eagle's own
document ids. `scripts/score-retrieval.js` scores them over HTTP, so the same set runs against
eagle-api and against eagle-search.

The gate that matters is **both numbers at once**: correctly-spelled Project recall@1 must not
regress (eagle-api scores 0.962, and there is nothing to win there) while the misspellings improve.

## See also

- [[Document Content Search|Document-Content-Search]] — the user-facing feature
- [[Search-Cutover]] — the record of what this replaced, and why
- [[Eagle DEMI|Eagle-DEMI]] — where the chunk corpus came from
