# Front Door per-app split (test)

Reference page for how Azure Front Door routes app traffic on test, repo `digitalspace/eagle-edge`.
See [[Azure Hosting|Azure-Hosting-Cutover]] for the profile-wide setup and for prod, which still
routes through rproxy.

## Per-app origin groups (test)

Test has no single backend origin group. Front Door holds one origin group per app and matches on
`UrlPath`:

| Origin group | Route(s) | Pattern | Origin | Probe |
|---|---|---|---|---|
| `og-eagle-public` | `default` | `/*` | Storage static website | — |
| `og-eagle-api` | `eagle-api` | `/api`, `/api/*`, `/eguide`, `/eguide/*` | `eagle-api-6cdc9e-test.apps.silver.devops.gov.bc.ca` | `GET /api/config` |
| `og-eagle-admin` | `admin` | `/admin`, `/admin/*` | `eagle-admin-6cdc9e-test.apps.silver.devops.gov.bc.ca` | `HEAD /admin/` |
| `og-demi` | `demi`, `demi-cached` | `/demi-search/*`, `/demi-projects/*`, `/s/*` (`demi-cached`: `/demi-search/documents/recent-uploads` only, cached, query string kept) | `demi-apim-test.azure-api.net` | none — APIM Consumption bills per call |
| `og-analytics` | `usage`, `analytics` | `/api/usage/*`, `/api/analytics`, `/analytics`, `/analytics/*` | `demi-apim-test.azure-api.net` | — |

Front Door rule sets carry the path rewrites for these routes: `rulesdemi` rewrites
`/demi-search/search` to `/api/search`, `/demi-projects/<id>` to `/api/projects/<id>`, and `/s/` to
`/api/s/`; `rulesusage` rewrites `/api/usage/` to `/analytics/` and `/api/analytics` to `/analytics`;
`ruleseagleapi` carries the `/api/v2/projects` to `/api/public/project` alias.

## rproxy retirement (test)

The `rproxy` Deployment in `6cdc9e-test` is scaled to 0 replicas. `eagle-test.apps.silver.devops.gov.bc.ca`
(the OpenShift route that fronted test app traffic) returns 503; nothing routes app traffic to it.

Rollback: `oc scale deploy rproxy -n 6cdc9e-test --replicas=2`. Front Door's routes on test are not
reverted by this; rolling back the edge itself needs the four per-app origin params redeployed empty
so test falls back to `og-eagle-backend` / `api-passthrough`, or a redeploy of the pre-split tag.

Prod cutover is prepared but not started: it needs the direct eagle-api and eagle-admin Routes
(eagle-api #897, eagle-admin #941) and the eagle-edge origin params (eagle-edge #38), and runs after
the test hold ends.

