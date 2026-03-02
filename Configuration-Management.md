# Configuration Management

Runtime configuration for EPIC platform applications.

## Overview

Frontend apps (eagle-admin, eagle-public) fetch configuration from `/api/config` at startup. This enables a single Docker image to work across all environments.

**Config flow**:
```
rproxy-config ConfigMap → nginx serves /api/config → frontends fetch on startup
```

---

## Architecture

```mermaid
graph LR
    subgraph OpenShift["OpenShift"]
        CM["rproxy-config<br/>ConfigMap"]
        Nginx["eao-nginx<br/>(rproxy)"]
        CM -->|mounted| Nginx
    end
    
    subgraph Frontends["Browser"]
        Admin["eagle-admin"]
        Public["eagle-public"]
    end
    
    Nginx -->|"/api/config"| Admin
    Nginx -->|"/api/config"| Public
    
    style CM fill:#e8f5e9
    style Nginx fill:#e3f2fd
```

**Key points**:
- Config served by nginx, not eagle-api (no API dependency for config)
- Instant updates: `oc edit configmap rproxy-config` → immediate effect
- Single source of truth across all frontends

---

## Configuration Variables

| Variable | Type | Description |
|----------|------|-------------|
| `ENVIRONMENT` | string | `dev`, `test`, `prod` |
| `BANNER_COLOUR` | string | CSS class: `red`, `orange`, `yellow`, `green`, `purple`, or empty |
| `LOG_LEVEL` | number | 0=All, 1=Debug, 2=Info, 3=Warn, 4=Error |
| `API_LOCATION` | string | API host URL |
| `API_PATH` | string | API route prefix (default: `/api`) |
| `ADMIN_PATH` | string | Admin frontend path (default: `/admin/`) |
| `KEYCLOAK_CLIENT_ID` | string | OAuth client ID |
| `KEYCLOAK_URL` | string | Keycloak server URL |
| `KEYCLOAK_REALM` | string | Keycloak realm (default: `eao-epic`) |
| `KEYCLOAK_ENABLED` | boolean | Enable authentication |
| `ANALYTICS_API_URL` | string | Analytics endpoint (default: `/analytics`) |
| `ANALYTICS_DEBUG` | boolean | Debug logging |
| `ANALYTICS_ENHANCED_TRACKING` | boolean | Browser fingerprinting (privacy) |
| `ANALYTICS_TRAFFIC_TRACKING` | boolean | Page navigation tracking |
| `SURVEY_URL` | string | External survey link |
| `SHOW_SURVEY_BANNER` | boolean | Display survey banner |

---

## Updating Configuration

### Quick Update (Instant)

```bash
# Edit ConfigMap directly
oc edit configmap rproxy-config -n 6cdc9e-dev

# Verify
curl -s https://eagle-dev.apps.silver.devops.gov.bc.ca/api/config | jq .
```

Changes take effect immediately - no pod restart needed.

### Persistent Update (Helm)

Update Helm values files for the change to persist across deployments:

```bash
# Edit values file
vim eao-nginx/helm/rproxy/values-dev.yaml

# Deploy
helm upgrade rproxy ./helm/rproxy -f ./helm/rproxy/values-dev.yaml -n 6cdc9e-dev
```

---

## Helm Values Structure

```yaml
# eao-nginx/helm/rproxy/values-dev.yaml
config:
  environment: "dev"
  bannerColour: "red"
  logLevel: 0
  apiLocation: "https://eagle-dev.apps.silver.devops.gov.bc.ca"
  apiPath: "/api"
  adminPath: "/admin/"
  keycloak:
    clientId: "eagle-api-console"
    url: "https://dev.loginproxy.gov.bc.ca/auth"
    realm: "eao-epic"
    enabled: true
  analytics:
    apiUrl: "/analytics"
    debug: true
    enhancedTracking: true
    trafficTracking: true
  survey:
    url: null
    showBanner: false
```

---

## ConfigService Pattern

Frontends use ConfigService to fetch and cache config:

```typescript
// Simplified flow
class ConfigService {
  async init() {
    // 1. Load defaults from env.js
    this._config = { ...window.__env };
    
    // 2. If deployed, fetch from /api/config
    if (this._config.configEndpoint === true) {
      const apiConfig = await fetch('/api/config').then(r => r.json());
      
      // 3. Merge (API wins, except preserved values)
      const preservedClientId = this._config.KEYCLOAK_CLIENT_ID;  // eagle-admin only
      this._config = { ...this._config, ...apiConfig, KEYCLOAK_CLIENT_ID: preservedClientId };
    }
  }
}
```

**eagle-admin note**: Preserves its own `KEYCLOAK_CLIENT_ID` (`eagle-admin-console`) rather than using the API's client ID.

---

## Adding a New Variable

1. **eao-nginx**: Add to `helm/rproxy/templates/configmap.yaml` and `values*.yaml`
2. **eagle-admin**: Add to `EnvConfig` interface in `config.service.ts`
3. **eagle-public**: Add to `EnvConfig` interface in `config.service.ts`
4. Update this wiki page

---

## Local Development

For local dev, frontends use `env.js` values directly (no API fetch):

```javascript
// src/env.js
window.__env.configEndpoint = false;  // Don't fetch from API
window.__env.API_LOCATION = 'https://eagle-dev.apps.silver.devops.gov.bc.ca';
```

The Dockerfile changes `configEndpoint` to `true` during build for deployed environments.

---

## Troubleshooting

### Check current config
```bash
curl -s https://eagle-dev.apps.silver.devops.gov.bc.ca/api/config | jq .
```

### Verify ConfigMap
```bash
oc get configmap rproxy-config -n 6cdc9e-dev -o jsonpath='{.data.config\.json}' | jq .
```

### Config not updating?
ConfigMap changes are instant. If not seeing changes:
1. Check you're editing the correct namespace
2. Hard refresh browser (Ctrl+Shift+R) to bypass cache
3. Verify nginx pod has the ConfigMap mounted

---

## Related Pages

- [[Keycloak Configuration|Keycloak-Configuration]] - Authentication setup
- [[Analytics Architecture|Analytics-Architecture]] - Tracking and privacy
- [[Reverse Proxy Configuration|Reverse-Proxy-Configuration]] - nginx routing
