# Reverse Proxy Configuration

**Retired.** The OpenShift nginx reverse proxy `rproxy` (repo `eao-nginx`, archived) is gone. Test
rproxy was scaled to 0 on 2026-09-16. Prod rproxy is scaled to 0 in the week of 2026-09-24 and
deleted after a 7-day soak. Azure Front Door is the browser-facing edge on both estates.

See [[Front Door Per-App Split|Front-Door-Per-App-Split]] for routes and patterns, and
[[Azure Hosting|Azure-Hosting-Cutover]] for the profile. This page maps each nginx function to
where it lives.

## Where each function lives

| Function | Location |
|---|---|
| Route per app: `/api*`, `/eguide*`, `/admin*`, DEMI paths, analytics paths | Front Door routes and origin groups |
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

Dev and test keep two explicit Route objects on the env host, for console links and the Keycloak
`redirect_uri`:

| Route | Path | Service |
|---|---|---|
| `eagle-admin` | `/admin/` | `eagle-admin:8080-tcp` |
| `eagle-api` | `/api` | `eagle-api:3000-tcp` |

Front Door reaches the apps through separate Routes, `eagle-api-6cdc9e-<env>` and
`eagle-admin-6cdc9e-<env>`.

Prod has no chart Route for these paths. Edge rollback steps are in
[[Rollback Procedures|Rollback-Procedures]].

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
