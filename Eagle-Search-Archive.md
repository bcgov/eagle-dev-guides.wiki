# eagle-search — archive record

`digitalspace/eagle-search` is being archived (record opened **2026-08-25**; the test estate retires first, then the repo flips read-only). This page carries the facts that lived
only in that repository, so archiving it does not lose them. For how search works today see
[[Eagle DEMI|Eagle-DEMI]] and [[Eagle Search|Eagle-Search]]; for how the move happened see
[[Search Cutover|Search-Cutover]].

## Status

**Prod still runs the eagle-search code path.** `SEARCH_API_PATH` is `/eagle-search` in the prod
Mongo `Config` doc, so `projects.eao.gov.bc.ca` search goes through rproxy to
`eagle-search-api-prod`, which queries the three `eagle-*` indexes on `demi-search-prod` and applies
the anonymous ACL filter. `eagle-search-sync` in `6cdc9e-prod` keeps those indexes current from prod
Mongo. None of that changes on archive — the repo is read-only, the estate keeps running, and it is
the emergency switch-back once prod moves to demi-api the way test already has
(`SEARCH_API_PATH: /demi-search`).

Nothing further is developed here. A change to the running prod estate means unarchiving, or
rebuilding the one file in whatever repo owns it by then.

Roll forward (prod onto demi-api): set prod `SEARCH_API_PATH` to `/demi-search`, matching test.
Roll back to eagle-api's Mongo search: set it to `''`. Both are one Mongo field, no deploy:

```javascript
db.epic.updateOne({ _schemaName: 'Config' }, { $set: { SEARCH_API_PATH: '/eagle-search' } })  // eagle-search
db.epic.updateOne({ _schemaName: 'Config' }, { $set: { SEARCH_API_PATH: '' } })               // eagle-api Mongo
```

Propagation is bounded by nginx's `proxy_cache` on that location plus the browser's 60s `max-age` —
about 40 seconds in practice.

## Estate at archive time

**Retired with the repo (test):** `eagle-search-api-test` (App Service on the shared
`demi-plan-test`), the `eagle-search-test` AI Search service, `pe-eagle-search-test` in
`c4b0a8-test-cond-ext-pe-subnet`, the extractor Function App and `eagle-search-extract-queue`, and
the sync worker Helm release in `6cdc9e-test`. Already gone before archive: the dev estate and
`azure/main.bicepparam` (2026-08-11), and `eagle-public-preview-test` / `demi-frontend-test` /
`demi-frontend-plan-test` (2026-08-15).

**Frozen and still running (prod):** resource group `rg-eagle-search-prod` in `c4b0a8-prod` holding
`eagle-search-api-prod`, its private endpoint in the existing `c4b0a8-prod-cond-ext-pe-subnet`, and
`snet-app-service` (`10.46.50.64/26`, delegated to `Microsoft.Web/serverFarms`). The indexes live on
`demi-search-prod` in `rg-demi-prod`. In `6cdc9e-prod`: the `eagle-search-sync` Deployment, the
`eagle-search-reindex` nightly CronJob, and the `eagle-search-ingest` secret.

**`eagle-search-prod`** — the AI Search *service*, Basic, 1 replica / 1 partition — is a frozen
snapshot of Mongo as of 2026-08-20 and serves nothing. It is the rollback target below, at
~100 CAD/month, deletable from ~2026-09-04 (14 days of non-empty prod `SEARCH_API_PATH`). Deleting
it forfeits the rollback.

Sizing, for whoever re-tiers this: Basic holds 15 GB per partition and supports three on services
created after April 2024. Test's two services held 4.11 GB and 4.31 GB — 8.4 GB of one 15 GB cap,
which is why test kept its own service rather than sharing `demi-search-test`. At the EAO's 300K-document
target the index is roughly 20 GB, so two partitions (~$148/mo); S1 is a later decision against a
measured sample, not that extrapolation. Prod took the other path on 2026-08-20: `demi-search-prod`
was stood up holding only the three `eagle-*` indexes, so isolation comes from being the sole
occupant.

## Rollback recipe — repointing prod at the frozen index

Reads and writes moved together at the cutover, because the worker pushes *through* the API
(`worker/sink.js` → `INGEST_URL` → the app → `SEARCH_ENDPOINT`). So `eagle-search-prod` has received
nothing since 2026-08-20 and drifts from Mongo daily. A rollback is not just the app setting:

1. Flip `searchEndpoint` in `azure/main.searchprod.bicepparam` and the `SEARCH_ENDPOINT` app setting
   to `https://eagle-search-prod.search.windows.net`.
2. `az webapp restart -g rg-eagle-search-prod -n eagle-search-api-prod`.
3. **Run `worker/full-sync.js`** — 109 s for the prod corpus (368 projects, 62,474 documents), but
   not zero. Until it finishes, production serves a stale index in which unpublished documents are
   still visible. That is the direction that matters for the public gate, so it is not a step to
   skip mid-incident.

## Index schema decisions

Three indexes — `eagle-projects`, `eagle-documents`, `eagle-chunks`. Bicep creates the search
service but cannot create definitions inside it, so the JSON plus its reasoning was the only record;
it is preserved here in summary.

- **`read` is the ACL field and the name is load-bearing.** `Collection(Edm.String)`, filterable,
  never sortable. Naming it `read` rather than Typesense's `allowed_roles` is what let
  `eagle-demi/src/helpers/access-odata.js` be copied byte-identical instead of re-derived.
- **Every resolved display name carries an `*Id` companion, and filters use the id.** Filtering an
  id against a name-valued field matches nothing and renders as an empty table, not an error, so the
  name fields are deliberately `filterable: false` — filter and facet on `*Id`, search/sort/display
  the name.
- **Dates are `Edm.DateTimeOffset`, not epoch seconds.** Typesense's Int64 timestamps existed only
  because `default_sorting_field` had to be numeric. An omitted date now sorts last on `desc`
  instead of pretending to be 1970.
- **`centroid` is `Edm.GeographyPoint`, `sortable: false, facetable: false`** — creation 400s
  otherwise. It takes GeoJSON `[lng, lat]`, which is what MongoDB already stores; the lat-first swap
  was a Typesense artifact.
- **`documentFileName` gets a custom `filename` analyzer** — `PatternTokenizer` on `[^A-Za-z0-9]+`
  plus `lowercase`, because `en.microsoft` will not split `52_KsiLisimsLNG_25_Conclusions_Final.pdf`.
- **`content` is `retrievable: false`, not `stored: false`.** Measured 2026-08-08: `stored: false`
  on a string field is rejected on api-version `2024-07-01` *and* `2026-04-01` — `stored` shipped for
  vector fields only. So the value is still stored and the storage saving never arrived; highlighting
  via `@search.highlights.content` is unaffected.
- **Plain BM25 — no scoring profile, no semantic config, no vector fields.** `semantic` is
  explicitly `null` rather than omitted so a later edit has to be deliberate.
- **Chunk keys are `${documentId}_p${pageNumber}_c${chunkIndex}`.** AI Search keys allow only
  letters, digits, `-`, `_` and `=`, so DEMI's `${id}::p${n}::c${i}` is illegal here. `chunkIndex` is
  document-global (one 847-page document ran 0…14,333), so `_p` is redundant for uniqueness and kept
  for readability. Never re-derive a key to delete by it — read it back.

**Applying definitions needs a temporary grant.** The service is `publicNetworkAccess: Disabled`
(landing-zone `Deny-PublicPaaSEndpoints`) with local auth off, so index PUTs work only from inside
the VNet. The standing identity holds Search Index Data Contributor, which covers documents but not
definitions; applying schemas needs a temporary **Search Service Contributor** grant, revoked
afterwards. That revocation is what keeps the property "the app can push documents but can never
drop an index".

## Operational lessons

**Two propagation lags that look exactly like a failed deploy.** App Service CORS and Front Door
rule sets both keep enforcing the previous config for **up to about three minutes** after ARM
reports `Succeeded` — measured at 75 s once and 2 min 36 s on a later deploy of the same template.
A preflight in the window returns `400` with no `Access-Control-Allow-Origin`; a deep link returns
`index.html` with a **404 status**. Poll; a single check straight after a deploy proves nothing.
**Purge fixes neither** — it clears cached content and these are config.

**The INGEST_KEY whole-collection-PUT hazard.** `INGEST_KEY` is a plain app setting, and
`siteConfig.appSettings` is a whole-collection PUT: any infra deploy that does not supply it blanks
it, and one that mints a fresh key rotates the live credential while the OpenShift worker still
holds the old one. Either way the worker 401s, the index quietly goes stale, and **nothing alerts** —
`what-if` masks `@secure()` values as `*******` on both sides of the diff. The same shape destroyed
two live credentials in eagle-demi on 2026-08-13. Always read the current key back before
redeploying (from the OpenShift secret, not from the app you are about to overwrite), and treat
rotation as a deliberate three-step act, never a side effect of editing a CORS allowlist. A readback
that returns nothing sets the variable to *empty*, not unset, so guard it with
`: "${VAR:?readback returned nothing}"`.

**The origin stays reachable, and the preview gate is obfuscation.** A request straight to
`<account>.z13.web.core.windows.net` gets the same bundle with none of the security headers and none
of the SPA rewrite. Three dead ends, all checked: AFD **Standard** cannot reach an origin over
Private Link (Premium only); storage `networkAcls` resource-instance rules do not cover
`Microsoft.Cdn/profiles`; storage cannot inspect `X-Azure-FDID`. Accepted as a known bypass on this
SKU. Likewise the preview passphrase (`PREVIEW_GATE_PASSPHRASE`) ships in the deployed bundle in
plain text — `curl https://<host>/env.js` reads it — so it must always be a throwaway value, never a
credential used elsewhere. Real enforcement without changing SKU is a WAF custom rule (match +
Block); anything that actually prompts for a credential is an Entra app in front.

## Where things went

- **Search itself → DEMI (`eagle-demi`).** Test is already served by demi-api
  (`SEARCH_API_PATH: /demi-search`); prod follows. DEMI derives chunk visibility from the parent
  document at query time rather than cascading stamps, so eagle-search's `resync.js` / `stamp.js` /
  `awaitParents` machinery was deliberately not ported.
- **The ACL gate → `eagle-demi/src/scripts/probe-acl.js`**, replacing `scripts/check-acl.js`. The
  frontend gate (`scripts/check-frontend.py`) has no successor script: check the deployed app in a
  real browser on the AFD host and watch where the search calls go. That check existed because curl
  cannot answer its question — during the test rollout every header and path probe passed while the
  browser's own search calls were being blocked.
- **Shared Front Door, UAMI and observability Bicep → `digitalspace/eagle-edge`**, including
  `scripts/deploy-infra.sh`, the guarded deploy path that reads `INGEST_KEY` back instead of
  blanking it.
- **Extraction → DEMI.** `docs/extraction-design.md` described building a net-new-document extractor
  inside eagle-search: `POST /ingest/markdown` with a byte-identical copy of DEMI's chunker, plus a
  371-line `extract.py` over pypdfium2 and rapidocr-onnxruntime instead of porting the 1,193-line
  GPU worker. It was never finished, and it does not need to be — DEMI owns extraction and the
  1,128,733-chunk corpus that backfilled `eagle-chunks` on 2026-08-20 came out of DEMI's Cosmos.
