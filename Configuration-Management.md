# Configuration Management - EPIC Platform

## Overview

The EPIC platform uses a **runtime configuration pattern** where frontend applications fetch configuration from the eagle-api backend at initialization time. This enables a single Docker image to be deployed across multiple environments (dev, test, prod) with different configurations.

## Configuration Architecture

```mermaid
graph TB
    subgraph BuildTime["Build Time - Docker Image"]
        EnvJS["env.js<br/>(defaults)<br/>configEndpoint: true"]
        ConfigController["config.js<br/>(controller)"]
    end
    
    subgraph Runtime["Runtime - OpenShift"]
        EnvVars["Environment Variables<br/>API_LOCATION<br/>KEYCLOAK_URL<br/>ANALYTICS_API_URL"]
        Deployment["Deployment<br/>eagle-api pod"]
        ConfigEndpoint["/api/config<br/>Returns env vars"]
        
        EnvVars --> Deployment
        Deployment --> ConfigEndpoint
    end
    
    subgraph Frontend["Frontend Startup"]
        Step1["1. Load env.js"]
        Step2["2. HTTP GET /api/config"]
        Step3["3. Merge configs<br/>(API overrides env.js)"]
        Step4["4. Initialize services"]
        
        Step1 --> Step2
        Step2 --> Step3
        Step3 --> Step4
    end
    
    BuildTime -.->|Bundled in image| Frontend
    ConfigEndpoint -->|Config response| Step2
    
    style BuildTime fill:#fff4e6
    style Runtime fill:#e3f2fd
    style Frontend fill:#f3e5f5
```

## ConfigService Pattern

### Frontend Implementation

Both `eagle-public` and `eagle-admin` use identical ConfigService patterns.

```typescript
import { Injectable } from '@angular/core';
import { HttpClient } from '@angular/common/http';
import { lastValueFrom } from 'rxjs';

export interface Config {
  ENVIRONMENT: string;
  API_LOCATION: string;
  API_PATH: string;
  ANALYTICS_API_URL: string;
  KEYCLOAK_CLIENT_ID?: string;
  KEYCLOAK_URL?: string;
  KEYCLOAK_REALM?: string;
  BANNER_COLOUR?: string;
  logLevel: number;
  configEndpoint: boolean;
}

@Injectable({
  providedIn: 'root'
})
export class ConfigService {
  private configuration: Config;
  private retryAttempts = 0;
  private maxRetries = 5;

  constructor(private http: HttpClient) {}

  /**
   * Initialize configuration at application startup
   * Called via APP_INITIALIZER provider
   */
  public async init(): Promise<void> {
    // Step 1: Load env.js (build-time defaults)
    this.configuration = (window as any).__env || {};
    console.log('Loaded env.js config:', this.configuration);

    // Step 2: If deployed (configEndpoint=true), fetch from API
    if (this.configuration.configEndpoint === true) {
      try {
        const apiConfig = await this.getConfigFromApi();
        // Merge: API values take precedence over env.js
        this.configuration = { ...this.configuration, ...apiConfig };
        console.log('Merged with API config:', this.configuration);
      } catch (error) {
        console.warn('Failed to load API config, using env.js defaults', error);
        // Fallback: Continue with env.js values
      }
    }

    // Step 3: Load additional data (lists, etc.)
    await this.loadListData();
  }

  /**
   * Fetch configuration from eagle-api /api/config endpoint
   * Implements exponential backoff retry logic
   */
  private async getConfigFromApi(): Promise<Partial<Config>> {
    const apiPath = this.configuration.API_LOCATION + this.configuration.API_PATH;
    const configUrl = `${apiPath}/config`;

    try {
      const config = await lastValueFrom(
        this.http.get<Partial<Config>>(configUrl)
      );
      this.retryAttempts = 0;  // Reset on success
      return config;
    } catch (error) {
      this.retryAttempts++;

      if (this.retryAttempts < this.maxRetries) {
        // Exponential backoff: 1s, 2s, 4s, 8s, 16s
        const delay = Math.pow(2, this.retryAttempts - 1) * 1000;
        console.warn(`Config fetch failed, retry ${this.retryAttempts}/${this.maxRetries} in ${delay}ms`);
        
        await new Promise(resolve => setTimeout(resolve, delay));
        return this.getConfigFromApi();  // Recursive retry
      }

      throw error;  // Max retries exceeded
    }
  }

  public getConfig(): Config {
    return this.configuration;
  }

  public get<K extends keyof Config>(key: K): Config[K] {
    return this.configuration[key];
  }
}
```

### Application Bootstrap

```typescript
import { ApplicationConfig, APP_INITIALIZER } from '@angular/core';
import { ConfigService } from './app/services/config.service';

export const appConfig: ApplicationConfig = {
  providers: [
    // ConfigService.init() runs before app starts
    {
      provide: APP_INITIALIZER,
      useFactory: (configService: ConfigService) => {
        return () => configService.init();
      },
      deps: [ConfigService],
      multi: true
    },
    // ... other providers
  ]
};

bootstrapApplication(AppComponent, appConfig)
  .catch(err => console.error(err));
```

**Initialization Flow**:
1. Angular app starts
2. `APP_INITIALIZER` runs `ConfigService.init()`
3. App waits for config to load (returns Promise)
4. Services can inject ConfigService and read config
5. App renders

## Build-Time Configuration (env.js)

### Local Development

**File**: `src/env.js`

```javascript
(function (window) {
  window.__env = window.__env || {};

  // Local development defaults
  window.__env.logLevel = 0;
  window.__env.configEndpoint = false;  // Don't fetch from API
  window.__env.ENVIRONMENT = 'local';
  window.__env.API_LOCATION = 'http://localhost:3000';
  window.__env.API_PATH = '/api/public';
  window.__env.ANALYTICS_API_URL = '/analytics';
  
  // Default banner (helps identify local vs deployed)
  window.__env.BANNER_COLOUR = 'local';
}(this));
```

**Key Points**:
- `configEndpoint = false` means the app uses only env.js values
- Developers can edit env.js to test different configurations
- No network call to `/api/config`

### Deployed Environments

During Docker build, the Dockerfile modifies env.js:

```dockerfile
# In Dockerfile
RUN sed -i 's/configEndpoint = false/configEndpoint = true/' src/env.js
```

This enables runtime configuration fetching in deployed environments.

## Runtime Configuration (/api/config)

### eagle-api Config Endpoint

The eagle-api exposes environment-specific configuration:

```javascript
// eagle-api/api/controllers/config.js
exports.getConfig = function(args, res) {
  return {
    ENVIRONMENT: process.env.ENVIRONMENT || 'dev',
    API_LOCATION: process.env.API_LOCATION || '',
    API_PATH: process.env.API_PATH || '/api',
    ANALYTICS_API_URL: process.env.ANALYTICS_API_URL || '/analytics',
    KEYCLOAK_URL: process.env.KEYCLOAK_URL,
    KEYCLOAK_REALM: process.env.KEYCLOAK_REALM,
    KEYCLOAK_CLIENT_ID: process.env.KEYCLOAK_CLIENT_ID,
    BANNER_COLOUR: process.env.BANNER_COLOUR || ''
  };
};
```

### Environment Variables Reference

| Variable | Dev | Test | Prod | Description |
|----------|-----|------|------|-------------|
| `ENVIRONMENT` | `dev` | `test` | `prod` | Environment identifier |
| `API_LOCATION` | `''` | `''` | `''` | API base URL (empty = relative) |
| `API_PATH` | `/api` | `/api` | `/api` | API path prefix |
| `ANALYTICS_API_URL` | `/analytics` | `/analytics` | `/analytics` | Analytics endpoint |
| `KEYCLOAK_URL` | SSO URL | SSO URL | SSO URL | Keycloak server |
| `KEYCLOAK_REALM` | Realm name | Realm name | Realm name | Keycloak realm |
| `BANNER_COLOUR` | `red` | `green` | *(none)* | Environment banner color |

### Configuration in Helm Values

```yaml
# helm/eagle-admin/values-dev.yaml
config:
  ENVIRONMENT: "dev"
  BANNER_COLOUR: "red"
  API_LOCATION: ""
  API_PATH: "/api"
  ANALYTICS_API_URL: "/analytics"

# helm/eagle-admin/values-test.yaml
config:
  ENVIRONMENT: "test"
  BANNER_COLOUR: "green"

# helm/eagle-admin/values-prod.yaml
config:
  ENVIRONMENT: "prod"
  BANNER_COLOUR: ""  # No banner in production
```

## Keycloak Configuration

### Overview

EPIC applications use BC Government's Common Sign-In Service (CSS) via Keycloak for authentication. Each application has its own client ID configured in the `eao-epic` realm.

**Keycloak Settings**:
- **URL**: `https://dev.loginproxy.gov.bc.ca/auth` (dev), `https://test.loginproxy.gov.bc.ca/auth` (test), `https://loginproxy.gov.bc.ca/auth` (prod)
- **Realm**: `eao-epic` (shared across all EPIC applications)
- **Client IDs**:
  - `eagle-api-console` - Backend API
  - `eagle-admin-console` - Admin frontend
  - `eagle-public-console` - Public frontend

### Client ID Preservation Pattern

**Problem**: Frontend applications fetch configuration from `/api/config`, which returns the API's Keycloak client ID (`eagle-api-console`). If frontends use this client ID, authentication fails with "Client not found" because each app needs its own client.

**Solution**: ConfigService preserves the frontend's own `KEYCLOAK_CLIENT_ID` from `env.js` even when other values are fetched from `/api/config`.

```typescript
// eagle-admin/src/app/services/config.service.ts
public async init(): Promise<void> {
  // Step 1: Load env.js defaults
  this._config.set({ ...(window.__env || {}) });

  // Step 2: Fetch config from API (if deployed)
  if (this._config().configEndpoint === true) {
    try {
      const apiConfig = await this.getConfigFromApi();
      
      // Preserve eagle-admin's own client ID (don't use API's client ID)
      const preservedClientId = this._config().KEYCLOAK_CLIENT_ID;
      
      // Merge: API values override env.js values (except KEYCLOAK_CLIENT_ID)
      this._config.set({ 
        ...this._config(), 
        ...apiConfig, 
        KEYCLOAK_CLIENT_ID: preservedClientId  // Preserved
      });
    } catch (e) {
      console.error('API config failed, using env.js defaults:', e);
    }
  }
}
```

### eagle-api Configuration

The API's Keycloak settings are configured in Helm values and passed as environment variables:

```yaml
# helm/eagle-api/values-dev.yaml
keycloak:
  url: "https://dev.loginproxy.gov.bc.ca/auth"
  realm: eao-epic
  clientId: eagle-api-console
```

Deployment template injects these into the API pod:

```yaml
# helm/eagle-api/templates/deployment.yaml
env:
  - name: KEYCLOAK_URL
    value: "{{ .Values.keycloak.url }}"
  - name: KEYCLOAK_REALM
    value: "{{ .Values.keycloak.realm }}"
  - name: KEYCLOAK_CLIENT_ID
    value: "{{ .Values.keycloak.clientId }}"
  - name: SSO_JWKSURI
    value: "{{ .Values.keycloak.url }}/realms/{{ .Values.keycloak.realm }}/protocol/openid-connect/certs"
```

The `/api/config` endpoint returns these values, which frontends use for **realm** and **URL** but must ignore the **client ID**.

### Troubleshooting Keycloak Issues

**"Client not found" error**:
- Frontend is using wrong client ID
- Check browser console: `ConfigService.config().KEYCLOAK_CLIENT_ID`
- Should be `eagle-admin-console`, NOT `eagle-api-console`
- Verify ConfigService preserves client ID from env.js

**"Page not found on Red Hat Single Sign-On"**:
- Keycloak realm doesn't exist
- Check `/api/config` returns `KEYCLOAK_REALM: "eao-epic"`
- Verify realm exists: `curl https://dev.loginproxy.gov.bc.ca/auth/realms/eao-epic/.well-known/openid-configuration`
- Should return HTTP 200 with JSON (not 404)

**Authentication redirect loops**:
- Check Keycloak client redirect URIs are configured correctly
- Dev: `https://eagle-dev.apps.silver.devops.gov.bc.ca/admin/*`
- Prod: `https://projects.eao.gov.bc.ca/admin/*`


## Configuration Flow Diagram

```mermaid
flowchart TD
    Build["1. Angular Build<br/>• src/env.js bundled with defaults<br/>• Dockerfile runs sed to set configEndpoint=true"]
    Bootstrap["2. App Bootstrap (APP_INITIALIZER)<br/>• ConfigService.init() runs BEFORE app starts<br/>• Loads window.__env from bundled env.js"]
    Fetch["3. Runtime Config Fetch<br/>(if configEndpoint=true)<br/>• HTTP GET to /api/config<br/>• eagle-api returns environment variables<br/>• Merge: {...env.js, ...apiConfig} (API wins)"]
    Usage["4. Component Usage<br/>• Components inject ConfigService<br/>• Read ConfigService.config.ENVIRONMENT, etc.<br/>• Values are accurate and environment-specific"]
    
    Build --> Bootstrap
    Bootstrap --> Fetch
    Fetch --> Usage
    
    style Build fill:#fff4e6
    style Bootstrap fill:#e3f2fd
    style Fetch fill:#e8f5e9
    style Usage fill:#f3e5f5
```

## Secrets Management

Sensitive values are stored in OpenShift Secrets and mounted as environment variables:

```yaml
# OpenShift Secret
apiVersion: v1
kind: Secret
metadata:
  name: eagle-api-secrets
type: Opaque
data:
  MONGODB_URI: <base64-encoded>
  KEYCLOAK_CLIENT_SECRET: <base64-encoded>
  S3_ACCESS_KEY: <base64-encoded>
```

Referenced in Helm values:

```yaml
# helm/eagle-api/values.yaml
envFrom:
  - secretRef:
      name: eagle-api-secrets
```

## Related Pages

- [[API Architecture|API-Architecture]] - Platform architecture overview
- [[Helm Charts]] - Helm chart configuration
- [[Local Development]] - Local development setup
