# Configuration Management - EPIC Platform

## Overview

The EPIC platform uses a **runtime configuration pattern** where frontend applications fetch configuration from the eagle-api backend at initialization time. This enables a single Docker image to be deployed across multiple environments (dev, test, prod) with different configurations.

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

## ConfigService Pattern

### Frontend Implementation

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
    // Step 1: Load env.js values (set before Angular loads)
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
        KEYCLOAK_CLIENT_ID: preservedClientId  // eagle-admin only
      });
    }
  }
}
```

**Key Difference**: eagle-admin preserves `KEYCLOAK_CLIENT_ID` from env.js because the API returns its own client ID (`eagle-api-console`), not the admin's (`eagle-admin-console`). eagle-public has no Keycloak and doesn't need this preservation.
```

## Build-Time Configuration (env.js)

### eagle-admin env.js

**File**: `eagle-admin/src/env.js`

```javascript
(function (window) {
  window.__env = window.__env || {};

  window.__env.logLevel = 0;
  window.__env.configEndpoint = false;  // Changed to true by Dockerfile

  window.__env.ENVIRONMENT = 'local';
  window.__env.BANNER_COLOUR = 'red';
  window.__env.API_LOCATION = '';
  window.__env.API_PATH = '/api';

  // Keycloak - eagle-admin uses its own client
  window.__env.KEYCLOAK_CLIENT_ID = 'eagle-admin-console';
  window.__env.KEYCLOAK_URL = 'https://dev.loginproxy.gov.bc.ca/auth';
  window.__env.KEYCLOAK_REALM = 'eao-epic';
  window.__env.KEYCLOAK_ENABLED = true;

  window.__env.ANALYTICS_API_URL = '/api/analytics';
  window.__env.ANALYTICS_DEBUG = true;
}(this));
```

### eagle-public env.js

**File**: `eagle-public/src/env.js`

```javascript
(function (window) {
  window.__env = window.__env || {};

  window.__env.logLevel = 0;
  window.__env.configEndpoint = false;  // Changed to true by Dockerfile

  window.__env.ENVIRONMENT = 'local';
  window.__env.API_LOCATION = 'https://eagle-dev.apps.silver.devops.gov.bc.ca';
  window.__env.API_PATH = '/api';
  window.__env.ADMIN_PATH = 'http://localhost:4200/admin/';

  // No Keycloak for public site
  window.__env.ANALYTICS_API_URL = '/api/analytics';
  window.__env.ANALYTICS_DEBUG = true;
  window.__env.GH_HASH = 'local-build';
}(this));
```

### Dockerfile Modification

During Docker build, `configEndpoint` is changed to `true`:

```dockerfile
# eagle-admin/Dockerfile and eagle-public/Dockerfile
RUN sed -i 's/configEndpoint = false/configEndpoint = true/' src/env.js
```

eagle-public also clears `API_LOCATION` so it uses relative paths:
```dockerfile
RUN sed -i "s/window.__env.API_LOCATION = .*/window.__env.API_LOCATION = null;/" src/env.js
```

## Runtime Configuration (/api/config)

### eagle-api Config Endpoint

The eagle-api exposes configuration via `/api/config`:

```javascript
// eagle-api/api/controllers/config.js
exports.publicGetConfig = async function (args, res) {
  let configObj = {
    debugMode: process.env.DEBUG_MODE === 'true',
    ENVIRONMENT: process.env.ENVIRONMENT,
    BANNER_COLOUR: process.env.BANNER_COLOUR,
    API_LOCATION: process.env.API_LOCATION,
    API_PATH: process.env.API_PATH,
    API_PUBLIC_PATH: process.env.API_PUBLIC_PATH,
    ADMIN_PATH: process.env.ADMIN_PATH || '/admin/',
    KEYCLOAK_CLIENT_ID: process.env.KEYCLOAK_CLIENT_ID,
    KEYCLOAK_URL: process.env.KEYCLOAK_URL,
    KEYCLOAK_REALM: process.env.KEYCLOAK_REALM,
    KEYCLOAK_ENABLED: process.env.KEYCLOAK_ENABLED === 'true',
    ANALYTICS_API_URL: process.env.ANALYTICS_API_URL || '/analytics',
    ANALYTICS_DEBUG: process.env.ANALYTICS_DEBUG === 'true' || process.env.ENVIRONMENT !== 'prod',
    SURVEY_URL: process.env.SURVEY_URL || null,
    SHOW_SURVEY_BANNER: process.env.SHOW_SURVEY_BANNER === 'true'
  };
  return Actions.sendResponse(res, 200, configObj);
};
```

### Live /api/config Response (Dev)

```json
{
  "debugMode": false,
  "ENVIRONMENT": "dev",
  "API_LOCATION": "https://eagle-dev.apps.silver.devops.gov.bc.ca",
  "API_PATH": "/api",
  "API_PUBLIC_PATH": "/api/public",
  "ADMIN_PATH": "/admin/",
  "KEYCLOAK_CLIENT_ID": "eagle-api-console",
  "KEYCLOAK_URL": "https://dev.loginproxy.gov.bc.ca/auth",
  "KEYCLOAK_REALM": "eao-epic",
  "KEYCLOAK_ENABLED": true,
  "ANALYTICS_API_URL": "/analytics",
  "ANALYTICS_DEBUG": true,
  "ANALYTICS_ENHANCED_TRACKING": true,
  "SURVEY_URL": null,
  "SHOW_SURVEY_BANNER": false
}
```

### Environment Variables Reference

| Variable | Source | Default | Description |
|----------|--------|---------|-------------|
| `ENVIRONMENT` | ConfigMap | - | Environment identifier (dev/test/prod) |
| `BANNER_COLOUR` | ConfigMap | - | Environment banner color |
| `API_LOCATION` | ConfigMap | - | API base URL |
| `API_PATH` | ConfigMap | `/api` | API path prefix |
| `API_PUBLIC_PATH` | ConfigMap | `/api/public` | Public API path |
| `ADMIN_PATH` | Hardcoded | `/admin/` | Admin app path |
| `KEYCLOAK_*` | Deployment env | - | Keycloak settings (from Helm keycloak section) |
| `ANALYTICS_API_URL` | Hardcoded | `/analytics` | Analytics endpoint |
| `ANALYTICS_DEBUG` | Hardcoded | true (non-prod) | Analytics debug mode |
| `ANALYTICS_ENHANCED_TRACKING` | ConfigMap | false | Enable browser context data collection (see below) |
| `SURVEY_URL` | Hardcoded | null | Survey URL |
| `SHOW_SURVEY_BANNER` | Hardcoded | false | Show survey banner |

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
api/controllers/config.js
        ↓
    /api/config response
```

**ConfigMap Template** (`templates/configmap.yaml`):
```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: {{ include "eagle-api.fullname" . }}
data:
  {{- range $key, $value := .Values.env }}
  {{ $key }}: {{ $value | quote }}
  {{- end }}
```

**Deployment Template** (`templates/deployment.yaml`):
```yaml
envFrom:
  - configMapRef:
      name: {{ include "eagle-api.fullname" . }}
```

**Keycloak variables bypass ConfigMap** - they're set directly in the deployment template from `.Values.keycloak.*`

## Keycloak Configuration

### Overview

EPIC applications use BC Government's Common Sign-In Service (CSS) via Keycloak for authentication.

**Keycloak Settings**:
- **URL**: `https://dev.loginproxy.gov.bc.ca/auth` (dev), `https://loginproxy.gov.bc.ca/auth` (prod)
- **Realm**: `eao-epic` (shared across all EPIC applications)
- **Client IDs**:
  - `eagle-api-console` - Backend API
  - `eagle-admin-console` - Admin frontend
  - *(eagle-public has no Keycloak - public website)*

### Client ID Preservation Pattern (eagle-admin only)

**Problem**: `/api/config` returns the API's client ID (`eagle-api-console`), but eagle-admin needs its own (`eagle-admin-console`).

**Solution**: eagle-admin's ConfigService preserves `KEYCLOAK_CLIENT_ID` from env.js:

```typescript
// eagle-admin/src/app/services/config.service.ts
const preservedClientId = this._config().KEYCLOAK_CLIENT_ID;
this._config.set({ 
  ...this._config(), 
  ...apiConfig, 
  KEYCLOAK_CLIENT_ID: preservedClientId  // Don't use API's value
});
```

**eagle-public note**: Does NOT use Keycloak at all - it's a public website with no authentication.

### Helm Values for Keycloak

```yaml
# helm/eagle-api/values-dev.yaml
keycloak:
  enabled: true
  url: "https://dev.loginproxy.gov.bc.ca/auth"
  realm: eao-epic
  clientId: eagle-api-console
```

Deployment template injects these directly (NOT via ConfigMap):

```yaml
# helm/eagle-api/templates/deployment.yaml
{{- if .Values.keycloak.enabled }}
- name: SSO_ISSUER
  value: "{{ .Values.keycloak.url }}/realms/{{ .Values.keycloak.realm }}"
- name: SSO_JWKSURI
  value: "{{ .Values.keycloak.url }}/realms/{{ .Values.keycloak.realm }}/protocol/openid-connect/certs"
- name: KEYCLOAK_CLIENT_ID
  value: {{ .Values.keycloak.clientId }}
- name: KEYCLOAK_URL
  value: {{ .Values.keycloak.url }}
- name: KEYCLOAK_REALM
  value: {{ .Values.keycloak.realm }}
- name: KEYCLOAK_ENABLED
  value: "true"
{{- end }}
```

### Troubleshooting Keycloak Issues

**"Client not found" error**:
- Frontend is using wrong client ID
- Check browser console: `ConfigService.config().KEYCLOAK_CLIENT_ID`
- Should be `eagle-admin-console`, NOT `eagle-api-console`

**"Page not found on Red Hat Single Sign-On"**:
- Verify realm exists: `curl https://dev.loginproxy.gov.bc.ca/auth/realms/eao-epic/.well-known/openid-configuration`

## Adding a New Configuration Variable

### Checklist

To add a new variable that flows from Helm → API → Frontend:

| Step | Repository | File | Action |
|------|------------|------|--------|
| 1 | eagle-api | `api/controllers/config.js` | Add `MYVAR: process.env.MYVAR` |
| 2 | eagle-api | `helm/eagle-api/values.yaml` | Add default to `env:` section |
| 3 | eagle-api | `helm/eagle-api/values-dev.yaml` | Add environment value |
| 4 | eagle-api | `helm/eagle-api/values-test.yaml` | Add environment value |
| 5 | eagle-api | `helm/eagle-api/values-prod.yaml` | Add environment value |
| 6 | eagle-admin | `src/env.js` | Add local dev default |
| 7 | eagle-admin | `src/app/services/config.service.ts` | Add to `EnvConfig` interface |
| 8 | eagle-public | `src/env.js` | Add local dev default |
| 9 | eagle-public | `src/app/services/config.service.ts` | Add to `EnvConfig` interface |

### Example: Adding MYVAR

**1. eagle-api/api/controllers/config.js**:
```javascript
let configObj = {
  // ... existing vars
  MYVAR: process.env.MYVAR || 'default-value',
};
```

**2. eagle-api/helm/eagle-api/values-dev.yaml**:
```yaml
env:
  # ... existing vars
  MYVAR: "dev-value"
```

**3. eagle-admin/src/env.js**:
```javascript
window.__env.MYVAR = 'local-default';
```

**4. eagle-admin/src/app/services/config.service.ts**:
```typescript
interface EnvConfig {
  // ... existing vars
  MYVAR?: string;
}
```

### Variables with Hardcoded Defaults

Some variables have defaults in `config.js` and don't need Helm values:
- `ANALYTICS_API_URL` → defaults to `/analytics`
- `ADMIN_PATH` → defaults to `/admin/`
- `SURVEY_URL` → defaults to `null`

### Variables That Must Be Preserved

If a frontend needs to keep its own value (like eagle-admin's KEYCLOAK_CLIENT_ID), add preservation logic in ConfigService:

```typescript
const preservedMyVar = this._config().MYVAR;
this._config.set({ ...this._config(), ...apiConfig, MYVAR: preservedMyVar });
```


## OpenShift Verification Commands

```bash
# View ConfigMap values
oc get configmap eagle-api -n 6cdc9e-dev -o yaml

# Check deployment env vars
oc get deployment eagle-api -n 6cdc9e-dev -o jsonpath='{.spec.template.spec.containers[0].env}' | jq .

# Check envFrom (ConfigMap reference)
oc get deployment eagle-api -n 6cdc9e-dev -o jsonpath='{.spec.template.spec.containers[0].envFrom}' | jq .

# Test /api/config directly
curl -s https://eagle-dev.apps.silver.devops.gov.bc.ca/api/config | jq .
```

## Secrets Management

Sensitive values are stored in OpenShift Secrets and referenced in deployment:

```yaml
# Secrets used by eagle-api
env:
  - name: MONGODB_USERNAME
    valueFrom:
      secretKeyRef:
        name: eagle-api-mongodb
        key: MONGODB_USERNAME
  - name: MINIO_ACCESS_KEY
    valueFrom:
      secretKeyRef:
        name: nr-object-store-credential
        key: user_account
```

**Secrets are NOT exposed via /api/config** - they're only used server-side.

## Analytics Privacy Configuration

### ANALYTICS_ENHANCED_TRACKING

Controls whether eagle-public transmits browser fingerprinting data to penguin-analytics.

| Environment | Value | Rationale |
|-------------|-------|----------|
| Local Dev | `true` | Full data for testing |
| Dev | `true` | Full data for development |
| Test | `true` | Full data for QA validation |
| Prod | `false` | Privacy-safe default (requires approval) |

**When `true` (enhanced tracking enabled)**:

Session Started and Page Viewed events include browser context, device info, and geo data:
```json
{
  // Page info
  "url": "https://projects.eao.gov.bc.ca/p/abc123/project-details",
  "title": "Project Name",
  "referrer": "https://google.com",
  
  // Screen & viewport
  "screen_width": 1920,
  "screen_height": 1080,
  "viewport_width": 1720,
  "viewport_height": 900,
  "pixel_ratio": 2,
  "color_depth": 24,
  
  // Locale & timezone
  "timezone": "America/Vancouver",
  "language": "en-CA",
  "languages": "en-CA,en-US,fr-CA",
  
  // Device & browser (client-side detection)
  "platform": "macOS",
  "browser": "Chrome",
  "browser_version": "120",
  "mobile": false,
  "touch_points": 0,
  
  // Network info
  "connection_type": "4g",
  "connection_downlink": 10,
  "connection_rtt": 50,
  
  // Geolocation (server-side, if GEO_ENRICHMENT_ENABLED=true)
  "country": "CA",
  "country_name": "Canada",
  "region": "BC",
  "city": "Victoria",
  "isp": "TELUS Communications Inc.",
  "asn": 852
}
```

**When `false` (privacy mode)**:

Only minimal data is sent:
```json
{
  "url": "/p/abc123/project-details",
  "title": "Project Name"
}
```

**Note**: This setting only affects eagle-public. eagle-admin always sends full browser context since it's an authenticated staff application.

### Implementation

**eagle-api** (`api/controllers/config.js`):
```javascript
ANALYTICS_ENHANCED_TRACKING: process.env.ANALYTICS_ENHANCED_TRACKING === 'true'
```

**eagle-public** (`src/app/services/analytics/penguin-analytics-plugin.ts`):
```typescript
const getBrowserContext = (config: PenguinAnalyticsConfig): Record<string, unknown> => {
  const basicContext = { url: window.location.pathname, title: document.title };
  if (!config.enhancedTracking) return basicContext;
  
  // Enhanced mode captures device, browser, network info
  return {
    ...basicContext,
    url: window.location.href,
    screen_width, screen_height, viewport_width, viewport_height,
    platform, browser, browser_version, mobile,
    timezone, language, connection_type, ...
  };
};
```

### GEO_ENRICHMENT_ENABLED (Server-Side)

Controls whether penguin-analytics enriches events with IP-based geolocation data.

| Environment | Value | Rationale |
|-------------|-------|----------|
| Dev | `true` | Full geo data for testing |
| Test | `true` | Full geo data for QA validation |
| Prod | `false` | Privacy-safe default (requires approval) |

**How it works**:
1. Client sends event with `ANALYTICS_ENHANCED_TRACKING=true` (includes `screen_width`)
2. penguin-analytics detects enhanced data presence
3. If `GEO_ENRICHMENT_ENABLED=true`, extracts client IP from `X-Forwarded-For` header
4. Looks up IP in MaxMind GeoLite2 databases (City + ASN)
5. Enriches event properties with country, city, ISP data
6. Stores enriched event in TimescaleDB

**Privacy considerations**:
- Raw IP addresses are hashed (SHA-256, truncated - not stored in clear)
- Private IPs (192.168.x.x, 10.x.x.x, ::1) are skipped entirely
- Only activates when client sends enhanced tracking data
- Uses free MaxMind GeoLite2 databases (GDPR-compliant)
- Requires attribution: "This product includes GeoLite2 data created by MaxMind"

**GeoIP Database Architecture**:

penguin-analytics uses an **initContainer** to download MaxMind databases on pod startup:

```yaml
# Each API pod downloads databases independently
initContainers:
- name: download-geoip
  image: curlimages/curl:latest
  # Downloads GeoLite2-City.mmdb (54MB) + GeoLite2-ASN.mmdb (11MB)
  # Extracts to emptyDir volume shared with API container
```

**Benefits**:
- No ConfigMap size limits (databases are 66MB total)
- Fresh databases on every deployment
- Auto-scales with replica count
- ~60 second startup overhead

**Database Updates**:
```bash
# Automatic: Monthly workflow (1st of month at 3am UTC)
gh workflow run update-geoip-databases.yml -f environment=dev --repo digitalspace/penguin-analytics

# Manual: Restart pods to trigger fresh download
oc rollout restart deployment/penguin-analytics-api -n 6cdc9e-dev
```

**Verification**:
```bash
# Check initContainer logs
POD=$(oc get pods -n 6cdc9e-dev -l app.kubernetes.io/component=api -o jsonpath='{.items[0].metadata.name}')
oc logs $POD -n 6cdc9e-dev -c download-geoip

# Check API loaded databases
oc logs $POD -n 6cdc9e-dev -c api | grep -i geoip
# Expected: "GeoIP City database loaded", "GeoIP ASN database loaded"
```

See [[Analytics Architecture|Analytics-Architecture]] for the complete two-tier privacy system documentation.

## Related Pages

- [[Architecture Overview]] - Platform architecture
- [[Analytics Architecture|Analytics-Architecture]] - Two-tier privacy system
- [[Helm Charts]] - Helm chart configuration
- [[Local Development]] - Local development setup
- [[Troubleshooting]] - Common issues and fixes
