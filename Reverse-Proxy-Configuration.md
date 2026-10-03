# Reverse Proxy Configuration

`eao-nginx` runs nginx as the `rproxy` deployment and fronts every EPIC service on OpenShift.
The config is one template, `conf.d/server.conf.tmpl`. Helm values become environment variables on
the pod, and the container entrypoint substitutes them into the template with `envsubst` at startup.

Reference page. Deploy steps live in [[Deployment Pipeline|Deployment-Pipeline]], chart structure in
[[Helm Charts|Helm-Charts]].

## Architecture

```mermaid
graph LR
    U[Users] --> R["OpenShift Route<br/>(env host)"]
    R --> N["rproxy<br/>nginx:8080"]
    N -->|/| EP["eagle-public<br/>(dev) / Front Door (test, prod)"]
    N -->|/admin/| EA[eagle-admin]
    N -->|/api| API[eagle-api]
    N -->|/analytics/| PA["demi-apim-&lt;env&gt; (eagle-analytics)"]
    N -->|/eagle-search/| ES[localhost:9999 sentinel, 502]
    N -->|/demi-search/search| DM[demi-api on Azure]
    N -->|/demi-search/bulk-downloads| DM
    N -->|"/demi-projects/{id}"| DM
    N -->|/demi-search/config| DM
```

## Locations

| Path | nginx match | Upstream variable | Notes |
|------|-------------|-------------------|-------|
| `/` | prefix | `NGINX__EPIC__PROXY__ROOT` | Public frontend. Strips the basic-auth header before proxying |
| `/admin`, `/admin/` | prefix | `NGINX__EPIC__PROXY__ADMIN` | `eagle-admin:8080` |
| `/api/config` | exact | `NGINX__EPIC__PROXY__API` | Cached, and serves stale on a backend error |
| `/api/v2/projects`, `/api/v2/projects/<id>` | exact, regex | `NGINX__EPIC__PROXY__API` | Cached; cache bypassed when an `Authorization` header is present |
| `/api` | prefix | `NGINX__EPIC__PROXY__API` | Everything else on the API |
| `/api/analytics` | exact | — | Compatibility path for clients holding a stale `env.js`. Internal rewrite to `/analytics` |
| `= /analytics` | exact | — | Returns 410. Cached old bundles may still POST here |
| `^~ /analytics/` | prefix | `NGINX__EPIC__PROXY__ANALYTICS` | eagle-analytics API (`/events` ingest, `/query`, `/dashboards`). `demi-apim-<env>` in every environment |
| `^~ /analytics/events` | prefix | `NGINX__EPIC__PROXY__ANALYTICS` | Same upstream as `/analytics/`, but strips `Authorization` — anonymous event ingest needs no identity |
| `^~ /api/usage/` | prefix | `NGINX__EPIC__PROXY__ANALYTICS` | Browser-facing prefix for the eagle-analytics API. Rewritten to `/analytics/` on the upstream. Ad blockers block any path containing the string `analytics`, so browser clients call this prefix instead of `/analytics/` directly. The bare path `/api/usage` (no trailing slash) does not match and falls through to `/api` below, landing on eagle-api |
| `^~ /api/usage/events` | prefix | `NGINX__EPIC__PROXY__ANALYTICS` | Same upstream as `/api/usage/`, rewritten to `/analytics/events`. Strips `Authorization`, same as `/analytics/events` |
| `/eagle-search/` | `^~` prefix | `NGINX__EPIC__PROXY__SEARCH` | `/api/` appended by `proxy_pass`. `^~` so it beats `/api` |
| `/demi-search/search` | exact | `NGINX__EPIC__PROXY__DEMI` | `/api/search` appended. Exact match is the access control — one URL, nothing else |
| `/demi-search/bulk-downloads` | `^~` prefix | `NGINX__EPIC__PROXY__DEMI` | `/api/bulk-downloads` replaces the prefix; `GET .../<id>` polls a job. X-Forwarded-For passes through untouched so demi can read the client address (see demi wiki `Bulk-Download`) |
| `/s/` | `^~` prefix | `NGINX__EPIC__PROXY__DEMI` | `/api/s/` replaces the prefix. Short links (see `Short-Links`) |
| `/demi-projects/<id>` | regex | `NGINX__EPIC__PROXY__DEMI` | Rewritten to `/api/projects/<id>`. The regex admits a 24-character hex id and nothing else, and `limit_except GET` blocks other methods, so only the single-project read is published. eagle-public reads project phases from it |
| `/demi-search/config` | exact | `NGINX__EPIC__PROXY__DEMI` | `/api/config/public` replaces the path. `proxy_cache`s 200s for 1 minute, serves stale on upstream error; strips `Authorization`. eagle-public's alternate config source — see [[Configuration Management|Configuration-Management]]. Dark until eagle-public's `CONFIG_PATH` is set to this path |
| `/eguide` | prefix | `NGINX__EPIC__PROXY__EGUIDE` | `eagle-api:3000` |
| `/nginx_status` | prefix | — | `stub_status`, allowed from `10.0.0.0/8` and localhost only |

A second `server` block redirects `ajax.projects.eao.gov.bc.ca` to a fixed path on
`projects.eao.gov.bc.ca`.

### Upstreams by environment

| Variable | Dev | Test | Prod |
|---|---|---|---|
| `ROOT` | `http://eagle-public:8080` | Front Door `eagle-public-test-…a02.azurefd.net` | Front Door `eagle-public-prod-…a01.azurefd.net` |
| `API`, `ADMIN`, `EGUIDE` | in-cluster Services | in-cluster Services | in-cluster Services |
| `ANALYTICS` | `https://demi-apim-test.azure-api.net` (dev shares the test estate) | `https://demi-apim-test.azure-api.net` | `https://demi-apim-prod.azure-api.net` |
| `SEARCH` | `http://localhost:9999` sentinel | `http://localhost:9999` sentinel | `http://localhost:9999` sentinel |
| `DEMI` | `http://localhost:9999` sentinel | `https://demi-apim-test.azure-api.net` | `https://demi-apim-prod.azure-api.net` |

The `localhost:9999` sentinel means no upstream is configured; that location 502s. Front Door host
names are read back from Azure, never composed by hand — the zone code (`a01`, `a02`) resolves
through a wildcard when wrong and returns 404 on every page instead of failing the rollout.

On test and prod, Front Door serves `/admin/` from a storage static website and does not use rproxy for it;
the `ADMIN` upstream applies to dev. See
[[Front Door Per-App Split|Front-Door-Per-App-Split]].

To move prod's `/` back to the in-cluster pods:

```bash
oc set env deploy/rproxy NGINX__EPIC__PROXY__ROOT=http://eagle-public:8080 -n 6cdc9e-prod
```

## Environments

| Environment | Namespace | Host | Basic auth |
|-------------|-----------|------|------------|
| Dev | `6cdc9e-dev` | `eagle-dev.apps.silver.devops.gov.bc.ca` | On for `/`, `/demi-search/search` and `/demi-search/bulk-downloads` |
| Test | `6cdc9e-test` | `epic-6cdc9e-test.apps.silver.devops.gov.bc.ca`, `test.projects.eao.gov.bc.ca` | On for `/`, `/demi-search/search` and `/demi-search/bulk-downloads` |
| Prod | `6cdc9e-prod` | `projects.eao.gov.bc.ca` | On for `/eguide` only |

`/api` carries no basic auth in any environment, which is why a local dev server pointed at test can
call the API but has to reach `/demi-search` by another route.

Credentials are injected at deploy time from GitHub secrets. They are never stored in values files,
and never written down here.

## Configuration

Helm values, substituted at container startup:

```yaml
nginx:
  epic:
    serverName: "eagle-dev.apps.silver.devops.gov.bc.ca"
    proxy:
      root: "http://eagle-public:8080"
      api: "http://eagle-api:3000"
      admin: "http://eagle-admin:8080"
      analytics: "https://demi-apim-test.azure-api.net"

httpBasic:
  enabled: true
  directive: "auth_basic \"Restricted Content\"; auth_basic_user_file /tmp/.htpasswd;"
  username: ""   # injected at deploy
  password: ""   # injected at deploy
```

## Rate limiting

Three layers: HAProxy on the OpenShift Route, nginx here, and Express inside eagle-api
(see [[API Architecture|API-Architecture]]).

### HAProxy

Annotations on the Route. Rejection happens at the TCP connection, which is the cheapest place.

| Annotation | Value |
|------------|-------|
| `haproxy.router.openshift.io/rate-limit-connections` | `"true"` |
| `haproxy.router.openshift.io/rate-limit-connections.concurrent-tcp` | `"100"` |
| `haproxy.router.openshift.io/rate-limit-connections.rate-tcp` | `"50"` |

All three environments set `route.enabled: false` — the Route pre-exists Helm — so the chart's
`route.yaml` does not render and the deploy workflows apply these annotations with `oc patch route`
after `helm upgrade`. That step is non-fatal, because dev does not always have a Route to patch.
The chart also carries a post-upgrade hook for the same job, disabled everywhere
(`route.patchAnnotations.enabled: false`).

Confirm the annotations landed:

```bash
oc describe route rproxy -n 6cdc9e-dev | grep -i rate
```

### nginx

Zones are declared at the top of `conf.d/server.conf.tmpl`, in the `http` context that
`nginx.conf` provides.

| Zone | Size | Rate | Applied to | Burst |
|------|------|------|------------|-------|
| `api_general` | 10m | 30 r/s | `/api`, `/api/v2/projects*`; `/s/` and `/demi-projects/<id>` share the zone | 50 nodelay, 10 on the two demi paths |
| `api_search` | 10m | 10 r/s | `/eagle-search/`, `/demi-search/search`, `/demi-search/bulk-downloads`, `/demi-search/config` | 20 nodelay |
| `analytics` | 5m | 20 r/s | `/analytics`, `/analytics/`, `/analytics/events`, `/api/analytics`, `/api/usage/`, `/api/usage/events` | 30 nodelay |
| `conn_per_ip` | 10m | — | whole server block, `limit_conn` | 50 concurrent |

- Throttled requests get HTTP 429, not the nginx default 503.
- Throttling logs at `warn`: it is expected traffic shaping, not a fault.
- `nodelay` lets burst requests through immediately instead of queuing them, so legitimate traffic
  does not pick up latency.
- A 10m zone tracks roughly 80k client IPs.
- `location = /api/config` sets no `limit_req` at all. A throttled config fetch fails
  eagle-admin's boot. `location = /demi-search/config` does carry `limit_req`: eagle-public falls
  back to `/api/config` on any non-2xx, so a throttled request there is survivable.
- `location = /demi-search/config` uses `proxy_connect_timeout 1s` and `proxy_send_timeout`/
  `proxy_read_timeout 3s`, tighter than the other `/demi-search` locations, so nginx gives up before
  the browser's 5 s fetch timeout does.

## Operations

| Task | Command |
|------|---------|
| Deployment status | `oc get deployment rproxy -n 6cdc9e-dev` |
| Pods | `oc get pods -l app.kubernetes.io/name=rproxy -n 6cdc9e-dev` |
| Logs | `oc logs -l app.kubernetes.io/name=rproxy -n 6cdc9e-dev --tail=100` |
| Validate config in the pod | `oc exec deployment/rproxy -n 6cdc9e-dev -- nginx -t` |
| Health check | `curl https://eagle-dev.apps.silver.devops.gov.bc.ca/nginx_status` |
| Release history | `helm history rproxy -n 6cdc9e-dev` |
| Roll back one release | `helm rollback rproxy -n 6cdc9e-dev` |

| Symptom | Usual cause |
|---------|-------------|
| 502 Bad Gateway | Upstream pod down, or the `localhost:9999` sentinel is still set for that location |
| 401 Unauthorized | Basic auth credentials wrong or missing |
| 503 Service Unavailable | Service has no endpoints — check selectors against pod labels |
| 429 Too Many Requests | Rate limit hit, at HAProxy or nginx |

## Related

- [[Deployment Pipeline|Deployment-Pipeline]] — CI/CD workflows
- [[Helm Charts|Helm-Charts]] — chart structure and values
- [[Configuration Management|Configuration-Management]] — what `/api/config` serves
- [[Eagle Search|Eagle-Search]] — search backends
- [[Azure Hosting|Azure-Hosting-Cutover]] — the Front Door profile `ROOT` points at
- [eao-nginx repository](https://github.com/bcgov/eao-nginx)
