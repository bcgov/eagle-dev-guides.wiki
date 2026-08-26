# Eagle Search

The standing rollback target for `projects.eao.gov.bc.ca` search: Azure AI Search, queried through
the `eagle-search-api-prod` App Service. Covers the `Project`, `Document` and `DocumentChunk`
datasets; `RecentActivity` and `ProjectNotification` stay on eagle-api.

Production search runs on demi-api instead, with this path kept synced as the fallback; see
[[Eagle DEMI|Eagle-DEMI]].

Repo: [digitalspace/eagle-search](https://github.com/digitalspace/eagle-search), archived and
read-only. Facts that lived only in that repo are on [[Eagle Search Archive|Eagle-Search-Archive]].

## Which backend answers

`SEARCH_API_PATH` in the Mongo `Config` document (`_schemaName: 'Config'`) decides. eagle-public
reads it from `/api/config` and sends `Project`, `Document` and `DocumentChunk` searches to that
base path; everything else goes to `/api`.

| Environment | `SEARCH_API_PATH` | Who answers |
|---|---|---|
| prod | `/demi-search` | rproxy `location = /demi-search/search` proxies to `demi-api-prod`; demi-api reads `demi-cosmos-prod` |
| prod (rollback) | `/eagle-search` | rproxy proxies `/eagle-search/` to `https://eagle-search-api-prod.azurewebsites.net/api/`; the App Service queries the `eagle-*` indexes on `demi-search-prod` (`rg-demi-prod`) |
| test | `/demi-search` | rproxy `location = /demi-search/search` proxies to `demi-api-test.azurewebsites.net`; demi-api reads Cosmos |
| dev | empty | eagle-api serves search from MongoDB |

Empty is the kill switch. Set it and search reverts to eagle-api with no deploy:

```javascript
db.epic.updateOne({ _schemaName: 'Config' }, { $set: { SEARCH_API_PATH: '' } })               // kill switch: eagle-api Mongo
db.epic.updateOne({ _schemaName: 'Config' }, { $set: { SEARCH_API_PATH: '/eagle-search' } })  // rollback: eagle-search
db.epic.updateOne({ _schemaName: 'Config' }, { $set: { SEARCH_API_PATH: '/demi-search' } })   // live: demi-api
```

Propagation is bounded by the `/api/config` cache and the browser's 60 s `max-age`, about 40 s to
two minutes.

The field governs whether eagle-public calls the path, not whether the path is open. Prod rproxy
renders `location ^~ /eagle-search/` and `location = /demi-search/search` whenever
`nginx.epic.proxy.search` / `.demi` are set in `eao-nginx/helm/rproxy/values-prod.yaml`, and both
answer anonymous callers. Set the value to `""` to make rproxy 502 the block instead. See
[[Reverse Proxy Configuration|Reverse-Proxy-Configuration]].

Eagle-search's own anonymous count, queried directly rather than through the path serving prod users,
measured 2026-08-26: 358 projects, 61,588 documents, 1,128,576 chunks. eagle-api's own count is
higher by the public documents whose parent project is not public; eagle-search withholds those and
eagle-api does not.

## Why it is shaped this way

Two facts rule out the obvious designs:

1. eagle-api cannot reach Azure AI Search. Landing-zone policy forces
   `publicNetworkAccess: Disabled`, and there is no ExpressRoute, VPN or peering between OpenShift
   Silver `6cdc9e-*` and the `c4b0a8` VNet. The only public surface is App Service.
2. AI Search indexers cannot pull Eagle's MongoDB. It is not a Cosmos, Blob or SQL datasource, and
   it is not reachable from Azure.

So a VNet-integrated App Service owns the indexes and is the only thing that talks to the search
data plane. The worker pushes to it over public HTTPS with a shared key (`x-ingest-key`).

```mermaid
flowchart TB
    subgraph OS["OpenShift 6cdc9e-prod"]
        Mongo[("MongoDB epic")]
        Worker["eagle-search-sync\nchange stream + nightly reindex 02:30"]
        API["eagle-api"]
        Rproxy["rproxy"]
    end

    subgraph AZ["Azure c4b0a8-prod"]
        Svc["eagle-search-api-prod\nApp Service, VNet-integrated"]
        Search[("demi-search-prod\nAzure AI Search, Basic")]
    end

    Public["eagle-public"]

    API --> Mongo
    Mongo -->|change stream| Worker
    Worker -->|"POST /ingest, x-ingest-key"| Svc
    Svc -->|private endpoint, UAMI| Search
    Public -->|"GET /eagle-search/search"| Rproxy
    Rproxy -->|"/api/search, anonymous"| Svc
    Public -->|everything else| API
```

The browser never sees an Azure hostname: eagle-public's CSP is `connect-src 'self'
https://*.gov.bc.ca`, so the same-origin hop through rproxy is load-bearing.

## Components

| | Where | Role |
|---|---|---|
| `eagle-search-api-prod` | `rg-eagle-search-prod`, subscription `c4b0a8-prod` | Query and ingest API. Holds no data. Applies the anonymous ACL filter `read/any(r: search.in(r, 'public', ','))` to every query |
| `demi-search-prod` | `rg-demi-prod` | Azure AI Search, Basic, 1 replica, 1 partition, `publicNetworkAccess: Disabled`, local auth off. Holds the three `eagle-*` indexes |
| `eagle-search-sync` | Deployment, `6cdc9e-prod` | Tails the Mongo change stream and pushes rows. Single replica, `Recreate` strategy: two consumers double-apply cascades |
| `eagle-search-reindex` | CronJob, `6cdc9e-prod`, `30 2 * * *` | Nightly full sync (`worker/full-sync.js`) |
| `eagle-search-ingest` | Secret, `6cdc9e-prod` | The shared ingest key. Read it back from here, never from the App Service you are about to redeploy |
| `eagle-search-prod` | `rg-eagle-search-prod` | Frozen AI Search service, rollback target only. See the archive page |

Image promotion is by digest: `oc tag 6cdc9e-test/eagle-search:test 6cdc9e-tools/eagle-search:<version>`
then `6cdc9e-tools/eagle-search:prod`. No CI deploys to prod exist.

## Indexes

Three indexes: `eagle-projects`, `eagle-documents`, `eagle-chunks`. Definitions are
`azure/search/indexes/*.json` in the repo, applied through `POST /admin/apply-indexes` on the service;
the data plane is reachable from nowhere else. Applying needs a temporary Search Service Contributor
grant on the service, revoked afterwards. The standing grant, Search Index Data Contributor, covers
documents but not definitions, which is what keeps "the app can push rows but can never drop an
index". Schema decisions are on the archive page.

## Access control

`read[]` is denormalised twice:

```
Project.read ──constrainToProject──▶ Document.read ──stampChunks──▶ chunk.read
```

Unpublishing a project therefore narrows nothing on its own: every document under it is
re-transformed and every chunk re-stamped, or the text stays publicly searchable. The worker decides
what a change needs from `updateDescription.updatedFields`; `POST /admin/chunks/resync` does the
chunk half. An unpublish reaches the index in about 6 s.

Everything fails closed. A missing or empty `read`, a parent that does not exist, a soft-deleted
parent, all resolve to `['sysadmin']`. eagle-api never intersects a child's roles with its parent's;
eagle-search does.

A chunk's `read[]` is never taken from the request body. `service/stamp.js` derives it from the
parent row in `eagle-documents`, so a stale or compromised producer cannot widen access.

DEMI does this differently (visibility derived from the parent document at query time). Do not port
the stamp/resync machinery there.

## Content search

Chunk-per-row means one long report produces dozens of hits for one query. Azure AI Search has no
result collapsing, so `service/group.js` over-fetches and groups by document, each document's best
chunk fixing its rank.

`searchResultsTotal` for `DocumentChunk` counts passages, not documents; `meta.countsPassages` flags
it. `pageNumber` is a passage sequence number, not a PDF page.

Prod eagle-public (`v2.7.28`) ships no content-search UI, so `DocumentChunk` is routed but nothing
in prod queries it. The `search/content` route exists on `develop`. User-facing description:
[[Document Content Search|Document-Content-Search]].

## Fuzzy matching

eagle-api's `fuzzy=` parameter explodes each word into 2-grams and destroys ordinary search
(Project recall@1 25/26 to 11/26 on real traffic), so nothing sets it.

eagle-search emits `(term OR term~1^0.5)` per token under `queryType: 'full'`: the exact term is
unweighted and keeps winning; the fuzzy variant surfaces only when nothing exact matches. Always on,
no toggle. Misspellings from the query log (`patullo`, `tillbury`, `caribuu`) return nothing on
eagle-api and find their project here. Counts change with the backend (`site c` matches 43 projects,
not 1), so judge the top hits, not the totals.

## Relevance labels

`labels/` in the repo holds 114 labels: 36 metadata queries from eagle-api's audit log, 11 mined
misspellings, 78 content labels keyed by Eagle document id. `scripts/score-retrieval.js` scores
them over HTTP against either backend. The gate is both numbers at once: correctly spelled Project
recall@1 must not regress (eagle-api scores 0.962) while the misspellings improve.

## eagle-public integration

One file, `src/app/services/api.ts`:

```ts
private static readonly AZURE_DATASETS = new Set(['Project', 'Document', 'DocumentChunk']);
get searchPath(): string {
  return this.configService.config().SEARCH_API_PATH || this.apiPath;
}
```

The service speaks eagle-api's query language and returns its envelope
(`[{ searchResults, meta: [{ searchResultsTotal }] }]`), so `search.service.ts` and every other
call site are unchanged. `SEARCH_API_PATH` is a base path, not a host; rproxy rewrites
`/eagle-search/` to the service's `/api/`. A wrong value makes every search request `/search`, 404,
and surface as the toast "No data was returned from the server".

## See also

- [[Eagle Search Archive|Eagle-Search-Archive]] — frozen estate, index schema decisions, rollback to the frozen index
- [[Document Content Search|Document-Content-Search]] — the user-facing feature
- [[Eagle DEMI|Eagle-DEMI]] — where the chunk corpus comes from, and the test backend
- [[Reverse Proxy Configuration|Reverse-Proxy-Configuration]] — the `/eagle-search/` and `/demi-search/search` blocks
