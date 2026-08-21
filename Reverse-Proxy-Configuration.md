# Reverse Proxy Configuration

The `eao-nginx` reverse proxy routes traffic to EPIC platform services. It runs as an nginx container deployed via Helm charts.

## Architecture

```mermaid
graph LR
    subgraph "External"
        U[Users]
    end
    
    subgraph "OpenShift Routes"
        R1[eagle-dev.apps...]
        R2[projects.eao.gov.bc.ca]
    end
    
    subgraph "rproxy"
        N[nginx:8080]
    end
    
    subgraph "Services"
        EP[eagle-public]
        EA[eagle-admin]
        API[eagle-api]
        PA[penguin-analytics]
    end
    
    U --> R1 & R2
    R1 & R2 --> N
    N -->|/| EP
    N -->|/admin/| EA
    N -->|/api| API
    N -->|/analytics| PA
```

## Routing

| Path | Service | Description |
|------|---------|-------------|
| `/` | **prod:** Azure Front Door · **dev/test:** eagle-public:8080 | Public frontend. Prod cut over 2026-08-21 (eao-nginx `v2.7.14`) — see [[Azure Hosting Cutover\|Azure-Hosting-Cutover]] |
| `/admin/` | eagle-admin:8080 | Admin frontend |
| `/api` | eagle-api:3000 | API backend |
| `/api/analytics` | penguin-analytics-api:3000 | Legacy analytics path (cached clients) |
| `/analytics` | penguin-analytics-api:3000 | Analytics ingestion |
| `/eguide` | eagle-api:3000 | E-guide service (prod only) |
| `/nginx_status` | nginx | Health check |

**Note**: `/api/analytics` exists as a compatibility route. Clients with stale cached `env.js` (pre-v2.4.1) send analytics to `/api/analytics` instead of `/analytics`. Both paths proxy to penguin-analytics. Added in rproxy v1.0.5.

## Environments

| Environment | Namespace | URL | Auth |
|-------------|-----------|-----|------|
| Dev | `6cdc9e-dev` | https://eagle-dev.apps.silver.devops.gov.bc.ca | Basic (admin/fooey) |
| Test | `6cdc9e-test` | https://eagle-test.apps.silver.devops.gov.bc.ca | Basic (admin/fooey) |
| Test (vanity) | `6cdc9e-test` | https://test.projects.eao.gov.bc.ca | Basic (admin/fooey) |
| Prod | `6cdc9e-prod` | https://projects.eao.gov.bc.ca | None (public) |

## Configuration

### Environment Variables

Set via Helm values, substituted at container startup via `envsubst`:

```yaml
nginx:
  epic:
    serverName: "eagle-dev.apps.silver.devops.gov.bc.ca"
    proxy:
      root: "http://eagle-public:8080"   # dev/test. PROD is the Front Door endpoint since 2026-08-21
      api: "http://eagle-api:3000"
      admin: "http://eagle-admin:8080"
      analytics: "http://penguin-analytics-api:3000"
```

### HTTP Basic Auth

Dev and test environments use basic auth to restrict access:

```yaml
httpBasic:
  enabled: true
  username: ""  # Injected via GitHub secrets
  password: ""  # Injected via GitHub secrets
```

**Credentials are injected at deploy time** - never stored in values files.

## Rate Limiting

Multi-layer rate limiting is applied at the HAProxy (OCP4 Route) and nginx levels. Express-level limiting is handled by eagle-api — see [[API Architecture|API-Architecture]].

### HAProxy (OCP4 Route)

Configured via annotations in `helm/rproxy/templates/route.yaml`. Operates at the TCP connection level — cheapest possible rejection.

| Annotation | Value | Meaning |
|------------|-------|---------|
| `haproxy.router.openshift.io/rate-limit-connections` | `"true"` | Enable HAProxy TCP rate control |
| `haproxy.router.openshift.io/rate-limit-connections.concurrent-tcp` | `"100"` | Max simultaneous TCP connections per client IP |
| `haproxy.router.openshift.io/rate-limit-connections.rate-tcp` | `"50"` | Max new TCP connections per second per client IP |

> **Ops note**: After deploying, verify annotations are picked up by HAProxy:
> ```bash
> oc describe route rproxy -n 6cdc9e-dev | grep -i rate
> ```

**Implementation**: All three envs have `route.enabled: false` (Route pre-exists Helm). HAProxy annotations are applied by the GitHub Actions deploy workflows via an `oc patch route` step that runs after `helm upgrade`. The step is non-fatal (`|| echo "Warning..."`) — dev sometimes has no pre-existing Route; test and prod Routes do exist. A Helm post-upgrade hook (`helm/rproxy/templates/patch-route-annotations-hook.yaml`) exists in the chart but is disabled (`route.patchAnnotations.enabled: false`) in all env values files.

### nginx (leaky bucket per IP)

Zone definitions live at the top of `conf.d/server.conf.tmpl` — outside any `server {}` block but inside the `http {}` context (this file is included by `nginx.conf` which wraps it in `http {}`).

| Zone | Rate | Burst | Applied to |
|------|------|-------|------------|
| `api_search` | 10 r/s | 20 nodelay | `/eagle-search/` |
| `api_general` | 30 r/s | 50 nodelay | `/api` (all other) |
| `analytics` | 20 r/s | 30 nodelay | `/analytics`, `/api/analytics` |
| `conn_per_ip` | — | 50 concurrent | All locations (server-level `limit_conn`) |

- All throttled requests get **HTTP 429** (not default 503)
- Log level: **warn** (not error — throttling is expected, not a fault)
- `/eagle-search/` uses the `^~` prefix to take priority over the `/api` prefix block
- `nodelay` strategy: burst requests pass immediately (no queuing), preventing latency spikes for legitimate traffic
- Zone size: 10m ≈ 80k tracked client IPs per zone

## Deployment

### GitHub Actions Workflows

| Workflow | Trigger | Action |
|----------|---------|--------|
| `deploy-to-dev` | Push to `master` | Build → Scan → Deploy |
| `deploy-to-test` | Manual | Tag release → Deploy |
| `deploy-to-prod` | Manual | Deploy tagged version |

### Deploy Commands

```bash
# Dev (automatic, or manual trigger)
gh workflow run deploy-to-dev.yaml --repo bcgov/eao-nginx

# Test (creates git tag and release)
gh workflow run deploy-to-test.yaml --repo bcgov/eao-nginx -f version=v1.0.0

# Prod (uses existing release)
gh workflow run deploy-to-prod.yaml --repo bcgov/eao-nginx -f version=v1.0.0
```

### Manual Helm Deployment

```bash
helm upgrade --install rproxy ./helm/rproxy \
  -n 6cdc9e-dev \
  -f ./helm/rproxy/values-dev.yaml \
  --set httpBasic.username=admin \
  --set httpBasic.password=fooey
```

## Troubleshooting

### Check Deployment Status

```bash
oc get deployment rproxy -n 6cdc9e-dev
oc get pods -l app.kubernetes.io/name=rproxy -n 6cdc9e-dev
```

### View Logs

```bash
oc logs -l app.kubernetes.io/name=rproxy -n 6cdc9e-dev --tail=100
```

### Test nginx Configuration

```bash
oc exec deployment/rproxy -n 6cdc9e-dev -- nginx -t
```

### Verify Routing

```bash
# Health check
curl https://eagle-dev.apps.silver.devops.gov.bc.ca/nginx_status

# Test with auth
curl -u admin:fooey https://eagle-dev.apps.silver.devops.gov.bc.ca/
```

### Common Issues

| Issue | Cause | Solution |
|-------|-------|----------|
| 502 Bad Gateway | Backend service down | Check target service pods |
| 401 Unauthorized | Wrong credentials | Verify GitHub secrets |
| 503 Service Unavailable | No endpoints | Check service selectors match pod labels |

### Rollback

```bash
# View history
helm history rproxy -n 6cdc9e-dev

# Rollback to previous version
helm rollback rproxy -n 6cdc9e-dev
```

## Related

- [[Deployment Pipeline]] - CI/CD workflow details
- [[Helm Charts]] - Helm chart structure
- [[Eagle-Search]] - Search architecture and troubleshooting
- [eao-nginx repository](https://github.com/bcgov/eao-nginx)
