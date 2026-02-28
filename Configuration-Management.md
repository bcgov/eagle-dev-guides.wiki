# Configuration Management

Runtime configuration pattern for EPIC platform applications.

## Overview

The EPIC platform uses a **runtime configuration pattern** where frontend applications fetch configuration from the eagle-api backend at initialization. This enables a single Docker image to be deployed across environments (dev, test, prod) with different configurations.

**Related documentation**:
- [[Keycloak Configuration|Keycloak-Configuration]] - Authentication setup
- [[Analytics Architecture|Analytics-Architecture]] - Privacy flags and tracking

---

## Configuration Architecture

```mermaid
graph TB
    subgraph BuildTime["Build Time"]
        EnvJS["src/env.js<br/>configEndpoint: false"]
        Dockerfile["Dockerfile<br/>sed → configEndpoint: true"]
        EnvJS --> Dockerfile
    end
    
    subgraph HelmDeploy["Helm Deployment"]
        Values["values-dev.yaml<br/>env: section"]
        ConfigMap["ConfigMap<br/>eagle-api"]
        Deployment["Deployment<br/>envFrom: configMapRef"]
        Values --> ConfigMap
        ConfigMap --> Deployment
    end
    
    subgraph API["eagle-api Pod"]
        ProcessEnv["process.env.*"]
        ConfigJS["config.js controller"]
        ConfigEndpoint["/api/config"]
        ProcessEnv --> ConfigJS
        ConfigJS --> ConfigEndpoint
    end
    
    subgraph Frontend["Frontend Startup"]
        Step1["1. Load env.js"]
        Step2["2. GET /api/config"]
        Step3["3. Merge (API wins)"]
        Step4["4. Preserve KEYCLOAK_CLIENT_ID<br/>(eagle-admin only)"]
        Step1 --> Step2
        Step2 --> Step3
        Step3 --> Step4
    end
    
    Deployment --> ProcessEnv
    ConfigEndpoint --> Step2
    
    style BuildTime fill:#fff4e6
    style HelmDeploy fill:#e8f5e9
    style API fill:#e3f2fd
    style Frontend fill:#f3e5f5
```

---

## ConfigService Pattern

Both `eagle-public` and `eagle-admin` use a ConfigService that:
1. Loads defaults from `env.js` (bundled at build time)
2. Optionally fetches runtime config from `/api/config`
3. Merges configs (API values override env.js)

```typescript
// Simplified ConfigService pattern
@Injectable()
export class ConfigService {
  private _config = signal<EnvConfig>({});

  public async init(): Promise<void> {
    // Step 1: Load env.js values
    this._config.set({ ...(window.__env || {}) });

    // Step 2: If deployed (configEndpoint=true), fetch from API
    if (this._config().configEndpoint === true) {
      const apiConfig = await this.getConfigFromApi();
      
      // eagle-admin ONLY: Preserve its own Keycloak client ID
      const preservedClientId = this._config().KEYCLOAK_CLIENT_ID;
      
      // Merge: API values override env.js (except preserved values)
      this._config.set({ 
        ...this._config(), 
        ...apiConfig, 
        KEYCLOAK_CLIENT_ID: preservedClientId
      });
    }
  }
}
```

**Key Difference**: eagle-admin preserves `KEYCLOAK_CLIENT_ID` because the API returns its own client ID. See [[Keycloak Configuration|Keycloak-Configuration]] for details.

---

## Build-Time Configuration (env.js)

### eagle-admin env.js

```javascript
// eagle-admin/src/env.js
window.__env.configEndpoint = false;  // Changed to true by Dockerfile
window.__env.ENVIRONMENT = 'local';
window.__env.API_PATH = '/api';
window.__env.KEYCLOAK_CLIENT_ID = 'eagle-admin-console';
window.__env.KEYCLOAK_URL = 'https://dev.loginproxy.gov.bc.ca/auth';
window.__env.KEYCLOAK_REALM = 'eao-epic';
```

### eagle-public env.js

```javascript
// eagle-public/src/env.js
window.__env.configEndpoint = false;
window.__env.API_LOCATION = 'https://eagle-dev.apps.silver.devops.gov.bc.ca';
window.__env.API_PATH = '/api';
// No Keycloak - public site
```

### Dockerfile Modification

During Docker build, `configEndpoint` is changed to `true`:

```dockerfile
RUN sed -i 's/configEndpoint = false/configEndpoint = true/' src/env.js
```

---

## Frontend env.js ConfigMap (Helm Deployments)

When deploying eagle-admin via Helm, the container's built-in env.js can be overridden by mounting a ConfigMap. **Keep this ConfigMap minimal** - it only needs values that:

1. Enable fetching config from API (`configEndpoint = true`)
2. Values that must NOT come from the API (e.g., `KEYCLOAK_CLIENT_ID` for eagle-admin)

### Correct Pattern

```yaml
# ConfigMap: eagle-admin-env-js
apiVersion: v1
kind: ConfigMap
metadata:
  name: eagle-admin-env-js
data:
  env.js: |
    (function (window) {
      window.__env = window.__env || {};
      window.__env.configEndpoint = true;
      window.__env.KEYCLOAK_CLIENT_ID = 'eagle-admin-console';
    }(this));
```

### Common Mistake (DO NOT DO THIS)

Do NOT put all config values in the env.js ConfigMap:

```yaml
# ❌ WRONG - defeats the purpose of /api/config
data:
  env.js: |
    window.__env.ENVIRONMENT = 'prod';
    window.__env.BANNER_COLOUR = '';
    window.__env.API_LOCATION = 'https://projects.eao.gov.bc.ca';
    window.__env.KEYCLOAK_URL = 'https://loginproxy.gov.bc.ca/auth';
    window.__env.ANALYTICS_API_URL = '/analytics';
    # ... etc
```

This defeats the entire purpose of the runtime configuration pattern. If all values are hardcoded in env.js, changes require updating the ConfigMap AND restarting pods, instead of just updating eagle-api's ConfigMap.

### Why This Matters

- **Centralized config**: eagle-api's `/api/config` is the single source of truth
- **Consistency**: eagle-public and eagle-admin get the same values
- **Simpler updates**: Change once in eagle-api, affects all frontends
- **Fewer ConfigMaps to manage**: Only eagle-api needs environment-specific config

---

## Runtime Configuration (/api/config)

### eagle-api Config Endpoint

```javascript
// eagle-api/api/controllers/config.js
exports.publicGetConfig = async function (args, res) {
  let configObj = {
    ENVIRONMENT: process.env.ENVIRONMENT,
    BANNER_COLOUR: process.env.BANNER_COLOUR,
    API_LOCATION: process.env.API_LOCATION,
    API_PATH: process.env.API_PATH,
    KEYCLOAK_CLIENT_ID: process.env.KEYCLOAK_CLIENT_ID,
    KEYCLOAK_URL: process.env.KEYCLOAK_URL,
    KEYCLOAK_REALM: process.env.KEYCLOAK_REALM,
    KEYCLOAK_ENABLED: process.env.KEYCLOAK_ENABLED === 'true',
    ANALYTICS_ENHANCED_TRACKING: process.env.ANALYTICS_ENHANCED_TRACKING === 'true',
    // ... additional vars
  };
  return Actions.sendResponse(res, 200, configObj);
};
```

### Environment Variables Reference

| Variable | Source | Description |
|----------|--------|-------------|
| `ENVIRONMENT` | ConfigMap | Environment identifier (dev/test/prod) |
| `BANNER_COLOUR` | ConfigMap | Environment banner color |
| `API_LOCATION` | ConfigMap | API base URL |
| `KEYCLOAK_*` | Deployment env | Keycloak settings (from Helm keycloak section) |
| `ANALYTICS_ENHANCED_TRACKING` | ConfigMap | Enable browser context collection |
| `LOG_LEVEL` | ConfigMap | Console log verbosity: 0=all (dev/test), 4=errors (prod) |

### Helm Configuration Flow

```
helm/eagle-api/values-dev.yaml
        ↓
    env: section
        ↓
templates/configmap.yaml (iterates .Values.env)
        ↓
templates/deployment.yaml (envFrom: configMapRef)
        ↓
    Container process.env
        ↓
api/controllers/config.js → /api/config
```

---

## Adding a New Configuration Variable

### Checklist

| Step | Repository | File | Action |
|------|------------|------|--------|
| 1 | eagle-api | `api/controllers/config.js` | Add `MYVAR: process.env.MYVAR` |
| 2 | eagle-api | `helm/eagle-api/values-*.yaml` | Add to `env:` section |
| 3 | eagle-admin | `src/env.js` | Add local dev default |
| 4 | eagle-admin | `src/app/services/config.service.ts` | Add to `EnvConfig` interface |
| 5 | eagle-public | `src/env.js` | Add local dev default |
| 6 | eagle-public | `src/app/services/config.service.ts` | Add to `EnvConfig` interface |

### Example: Adding MYVAR

**1. eagle-api/api/controllers/config.js**:
```javascript
MYVAR: process.env.MYVAR || 'default-value',
```

**2. eagle-api/helm/eagle-api/values-dev.yaml**:
```yaml
env:
  MYVAR: "dev-value"
```

**3. eagle-admin/src/env.js**:
```javascript
window.__env.MYVAR = 'local-default';
```

**4. eagle-admin/src/app/services/config.service.ts**:
```typescript
interface EnvConfig {
  MYVAR?: string;
}
```

### Variables That Must Be Preserved

If a frontend needs to keep its own value (like eagle-admin's KEYCLOAK_CLIENT_ID):

```typescript
const preservedMyVar = this._config().MYVAR;
this._config.set({ ...this._config(), ...apiConfig, MYVAR: preservedMyVar });
```

---

## Verification Commands

```bash
# View ConfigMap values
oc get configmap eagle-api -n 6cdc9e-dev -o yaml

# Check deployment env vars
oc get deployment eagle-api -n 6cdc9e-dev -o jsonpath='{.spec.template.spec.containers[0].env}' | jq .

# Test /api/config directly
curl -s https://eagle-dev.apps.silver.devops.gov.bc.ca/api/config | jq .
```

---

## Secrets Management

Sensitive values are stored in OpenShift Secrets:

```yaml
env:
  - name: MONGODB_USERNAME
    valueFrom:
      secretKeyRef:
        name: eagle-api-mongodb
        key: MONGODB_USERNAME
```

**Secrets are NOT exposed via /api/config** - they're only used server-side.

---

## Signals in Templates

Angular signals are functions that must be called with `()` to read their value. This is a common source of bugs.

**Template Usage**:
```html
<!-- ✅ CORRECT - call the signal -->
@if (loading()) {
  <spinner />
}

<!-- ❌ WRONG - checks if function exists (always truthy) -->
@if (loading) {
  <spinner />
}
```

See [[Troubleshooting#loading-spinner-stuck]] for debugging signal template issues.

---

## Related Pages

- [[Keycloak Configuration|Keycloak-Configuration]] - Authentication setup
- [[Analytics Architecture|Analytics-Architecture]] - Privacy flags (ANALYTICS_ENHANCED_TRACKING)
- [[Helm Charts|Helm-Charts]] - Helm chart configuration
- [[Architecture Overview|Architecture-Overview]] - Platform architecture
