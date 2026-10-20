# Reverse Proxy Configuration

**Retired.** `rproxy` is the nginx reverse proxy in the `eao-nginx` repo (archived). Azure Front
Door routes the public hostnames to each app directly, so rproxy carries no public app traffic on test and prod.
Dev still runs rproxy behind the `eagle-public` Route at `/`.

See [[Front Door Per-App Split|Front-Door-Per-App-Split]] for routes and patterns, and
[[Azure Hosting|Azure-Hosting-Cutover]] for the profile. This page maps each nginx function to
where it lives.

## Where each function lives

| Function | Location |
|---|---|
| Route per app: `/api*`, `/eguide*`, DEMI paths, analytics paths | Front Door routes and origin groups |
| `/admin`, `/admin/*` | Front Door route `admin`, origin group `og-eagle-admin-static` (Azure storage) on test and prod; rproxy has no `/admin` location |
| DEMI path rewrites (`/demi-search/search`, `/demi-projects/<id>`, `/s/`) | Rule set `rulesdemi` |
| `/api/usage/` and `/api/analytics` rewrites to `/analytics` | Rule set `rulesusage` |
| `/api/v2/projects*` aliases, PRGT fact sheet redirect | Rule set `ruleseagleapi` |
| `/admin` redirect to `/admin/` | Rule set `rulesadmin` |
| `Authorization` header strip on DEMI paths | Front Door rule sets |
| Rate limits | Front Door WAF: search 600/min, analytics 1200/min, general 1800/min |
| TLS certificate for `projects.eao.gov.bc.ca` | Front Door managed certificate |
| Dev and test basic auth | Frontend access gate: `ACCESS_GATE` config flag, `POST /api/public/gate`, Secret `eagle-api-access-gate` |
| `/api/config` | eagle-api, reached directly. See [[Configuration Management|Configuration-Management]] |

## OpenShift Routes

| Environment | Route | Path | Target |
|---|---|---|---|
| Dev | `eagle-api` on `eagle-dev.apps.silver.devops.gov.bc.ca` | `/api` | Service `eagle-api`, port `3000-tcp` |
| Dev | `eagle-public` on `eagle-dev.apps.silver.devops.gov.bc.ca` | `/` | Service `rproxy`, port `8080-tcp` |
| Test | `eagle-api` on `eagle-test.apps.silver.devops.gov.bc.ca` | `/api` | Service `eagle-api`, port `3000-tcp` |
| Dev, test, prod | `eagle-api-direct` on `eagle-api-6cdc9e-<env>.apps.silver.devops.gov.bc.ca` | none | Service `eagle-api`, port `3000-tcp` |

The `eagle-api` chart renders the `eagle-api` rows when `route.enabled` is true (console links), and
the last row when `directRoute.enabled` is true. Front Door reaches eagle-api through the direct
Route. Prod sets `route.enabled: false`, so the chart renders no `eagle-api` Route there.

eagle-public has no OpenShift objects of its own; the dev Route above is the one rproxy serves.
Edge rollback steps are in [[Rollback Procedures|Rollback-Procedures]].

eagle-admin has no OpenShift objects in dev or test. It is served from Azure storage on test and
prod, and dev has no admin app. Prod keeps the `eagle-admin` Deployment at 0 replicas for rollback
only.

## rproxy per environment

| Environment | State |
|---|---|
| Dev | 1 replica, in use. Route `eagle-public` on the dev host sends `/` to rproxy, which proxies to the Front Door test beta site |
| Test | Helm release uninstalled, no Route. Restore with `helm rollback rproxy 59` |
| Prod | Deployment at 0 replicas, scaled on the cluster outside Helm. The Helm release still has `replicaCount: 2` |

Never point a new Route at rproxy.

`replicaCount: 0` is in `helm/rproxy/values-prod.yaml` on the `eao-nginx` `master` branch only, and
no tag holds it. A `helm rollback`, a Helm upgrade that reuses the release values, or `Deploy to Prod`
with tag `v2.7.40` or older sets prod rproxy back to 2 replicas.

## Related

- [[Front Door Per-App Split|Front-Door-Per-App-Split]]
- [[Azure Hosting|Azure-Hosting-Cutover]]
- [[Configuration Management|Configuration-Management]]
- [[Eagle Search|Eagle-Search]]
