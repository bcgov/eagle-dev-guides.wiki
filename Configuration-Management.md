# Configuration Management

Runtime configuration for EPIC platform applications.

## Overview

Frontend apps (eagle-admin, eagle-public) fetch configuration from `/api/config` at startup. This enables a single Docker image to work across all environments: the build bakes in only enough to reach the API, and everything else arrives at runtime.

**Config flow today**:
```
dev:       MongoDB Config document → eagle-api serves /api/config → frontends fetch on startup
test/prod: rproxy-config ConfigMap  → nginx serves /api/config     → frontends fetch on startup
```

---

## Architecture

```mermaid
graph LR
    subgraph OpenShift["OpenShift"]
        CM["rproxy-config<br/>ConfigMap"]
        Nginx["eao-nginx<br/>(rproxy)"]
        API["eagle-api"]
        Mongo[("MongoDB<br/>_schemaName: Config")]
        CM -->|"mounted (test, prod)"| Nginx
        Mongo -->|"dev"| API
        API --> Nginx
    end

    subgraph Frontends["Browser"]
        Admin["eagle-admin"]
        Public["eagle-public"]
    end

    Nginx -->|"/api/config"| Admin
    Nginx -->|"/api/config"| Public

    style CM fill:#e8f5e9
    style Nginx fill:#e3f2fd
    style Mongo fill:#fff3e0
```

**Key points**:
- **All three environments** are now served by eagle-api from a MongoDB document. Dev cut over first, test followed with rproxy `v2.7.11`, and prod followed on 2026-08-20 with `v2.7.12`
- The `rproxy-config` ConfigMap is still rendered and mounted in every environment, but it is **inert** — `oc edit configmap rproxy-config` no longer changes what any environment serves. It is kept so that rolling the image back to a pre-`v2.7.11` tag still has something to serve
- Propagation is up to ~2 min everywhere: eagle-api serves `max-age=60`, honoured twice — once by rproxy's `proxy_cache` and again by the browser
- Single source of truth across all frontends

### Database-backed config (dev)

**Every environment is cut over.** eagle-api serves `/api/config` from a single MongoDB document (`_schemaName: 'Config'`), so a config change is a document edit rather than a Helm deploy. Dev went first, test followed with rproxy `v2.7.11`, prod on 2026-08-20 with `v2.7.12`. The section heading below says "dev" for historical reasons; the mechanism it describes is now how all three work.

**The ordering constraint that governed the prod move is now historical, and it was honoured:** the ConfigMap copy goes inert only once eagle-api is on `v2.10.63+` **and** the rproxy image is on `v2.7.11+`, and the rproxy image must never lead eagle-api — deploy rproxy first and `/api/config` 404s until eagle-api catches up, which white-screens eagle-admin. eagle-api reached `v2.10.65` before the rproxy `v2.7.12` deploy.

**Seed the document before removing the nginx block, in that order.** `eao-nginx/conf.d/server.conf.tmpl` declared `location = /api/config` — an *exact* match, which takes priority over the `location /api` proxy block and made the eagle-api route unreachable through rproxy. Remove that block before the document exists and `/api/config` answers 404, which **fails eagle-admin's boot** — the console white-screens with an alert sentence rather than falling back. The gate between the two steps is to **diff the seeded document against the live ConfigMap** for the retained keys; a delta there is a silent behaviour change waiting to happen.

Two things changed for dev operators:

- **Propagation is up to ~2 min, not instant.** eagle-api serves `max-age=60`, and that is honoured twice — once by rproxy's `proxy_cache` and again by the browser. There is no `proxy_cache_valid` in eao-nginx to shorten the first hop. `oc edit configmap` no longer affects what dev serves.
- **The edit surface is a Mongo document, not a ConfigMap.**

**Rollback is re-tagging the previous rproxy image**, which restores the exact-match block:

```bash
oc tag rproxy:<prev> rproxy:dev -n 6cdc9e-tools
```

The ConfigMap and its mount stay in place for one full release so that rollback still has something to serve.

**Four** ConfigMap keys are deliberately **not** carried over: `API_LOCATION` (the frontend bootstraps from it, so a served value fights the one baked into `env.js`), `KEYCLOAK_CLIENT_ID` (eagle-admin overrides it locally and eagle-public has no Keycloak), `ENGAGE_API_URL` (no consumer in either frontend), and `TYPESENSE_ENABLED` (Typesense is retired). The ConfigMap holds 18 keys; the payload eagle-api serves holds 15 — 18 minus those four, plus `SEARCH_API_PATH`. Verified in production since 2026-08-20 with no frontend regression.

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
| `ENGAGE_API_URL` | string | Engage API base URL (eagle-public only; see [[ENGAGE-EAGLE-Integration]]) |
| `SURVEY_URL` | string | External survey link |
| `SHOW_SURVEY_BANNER` | boolean | Display survey banner |

`SEARCH_API_PATH` is also served, and is the kill switch for [[Eagle Search|Eagle-Search]]: empty means "use eagle-api", because `getSearchApiPath()` falls back to `getApiPath()`. That reverts search with no redeploy — and it is why any code touching this payload must preserve empty strings rather than filtering on truthiness.

---

## Updating Configuration

### Dev — edit the document

```bash
# Reach MongoDB, then edit the single _schemaName: 'Config' document
oc --context epic-dev port-forward -n 6cdc9e-dev svc/eagle-api-mongodb 27017:27017

# Verify — allow up to ~2 min: max-age=60 is honoured by rproxy's cache and again by the browser
curl -s https://eagle-dev.apps.silver.devops.gov.bc.ca/api/config | jq .
```

No pod restart needed. Editing `rproxy-config` in dev changes nothing.

### Test and prod — edit the ConfigMap (instant)

```bash
# Edit ConfigMap directly
oc edit configmap rproxy-config -n 6cdc9e-test

# Verify
curl -s https://eagle-test.apps.silver.devops.gov.bc.ca/api/config | jq .
```

Changes take effect immediately - no pod restart needed.

### Persistent Update (Helm)

Update Helm values files for the change to persist across deployments:

```bash
# Edit values file
vim eao-nginx/helm/rproxy/values-test.yaml

# Deploy
helm upgrade rproxy ./helm/rproxy -f ./helm/rproxy/values-test.yaml -n 6cdc9e-test
```

In dev the Mongo document *is* the persistent store; `values-dev.yaml`'s `config:` block is kept only so the rollback above has a ConfigMap to serve.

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
  engage:
    apiUrl: "https://epic-engage-web-dev.apps.gold.devops.gov.bc.ca/api"
  survey:
    url: null
    showBanner: false
```

---

## ConfigService Pattern

Frontends use `ConfigService` to load and expose config. The service runs in two phases:

**Phase 1 — env.js, synchronous**:
```typescript
this._config.set({ ...(window.__env || {}) });  // already on window, set by a script tag
```

**Phase 2 — `/api/config`, awaited (deployed only)**:
```typescript
if (this._config().configEndpoint === true) {
  await this.fetchRemoteConfig();   // merges over env.js, server wins
}
```

**This blocks bootstrap, and it is meant to.** `init()` is `async` and the app initializer awaits it (`eagle-public/src/app/app.config.ts`), because dependent services — analytics, Keycloak — must start with the environment's real values rather than the build's defaults. The fetch carries `AbortSignal.timeout(5000)`, so the worst case is a five-second delay to first paint.

**The two frontends handle failure differently, deliberately.**

In **eagle-public** a timeout or non-2xx is caught, logged to the console, and env.js defaults stand — `init()` still resolves and the app still renders. Public is unauthenticated and its env.js defaults are all relative paths that stay correct, so a config outage costs a stale banner rather than a white screen. It does mean *"the page loaded"* proves nothing about whether config arrived; see [Troubleshooting](#troubleshooting) for a check that can actually fail.

In **eagle-admin** the same failure throws. `init()` rejects, `bootstrapApplication` never completes, and the page shows one `role="alert"` sentence. Admin cannot fall back safely: its env.js carries a **dev** `KEYCLOAK_URL`, so a swallowed failure in production sends staff to the dev identity provider, decides the `sysadmin` check against dev's role assignments, and leaves the banner reading "dev" while the console writes to prod. A failed boot is the cheaper outcome. Both transport failures and a 200 whose payload has no `KEYCLOAK_URL`/`KEYCLOAK_REALM` reject — the model defaults both to `null`, so a partially seeded document is a valid 200 that would otherwise construct Keycloak with `url: null`.

**Lists** (filter dropdowns) are lazy-loaded on first component subscription — not during init:
```typescript
// First component to subscribe triggers the HTTP fetch
configService.lists.subscribe(lists => { ... });
```

**eagle-admin note**: Preserves its own `KEYCLOAK_CLIENT_ID` (`eagle-admin-console`) rather than accepting the API's value. This is set in env.js and not overwritten by `/api/config`.

---

## Adding a New Variable

1. **eao-nginx**: Add to `helm/rproxy/templates/configmap.yaml` and `values*.yaml` — still the source for test and prod. For dev, set the key on the Mongo document instead
2. **eagle-api**: Add to the schema in `api/helpers/models/config.js` **and** to `PUBLIC_KEYS` in `api/controllers/config.js`
3. **eagle-admin**: Add to `EnvConfig` interface in `config.service.ts`
4. **eagle-public**: Add to `EnvConfig` interface in `config.service.ts`
5. Update this wiki page

Step 2 is two edits on purpose. `/api/config` is unauthenticated, so the key set is declared twice: the schema drops undeclared fields on write, the controller's allowlist drops them on read. A key added to the collection is not published until it appears in both. That is what stops an operator pasting a secret into the document and having it served to the public.

**Choose the schema default carefully — it is a served value, not a fallback.** The controller hydrates rather than using `.lean()`, so a key the stored document lacks answers with its declared default, and the frontends merge the payload *over* `env.js` with the server winning. A careless default therefore overwrites whatever the build baked in.

---

## Local Development

For local dev, frontends use `env.js` values directly with no API fetch.

### Single Source of Truth: env.js

`env.js` is the **only file** developers need to edit for local configuration.
`proxy.conf.js` reads `API_LOCATION` from `env.js` at dev-server startup and
generates proxy rules automatically — no separate proxy file to maintain.

```mermaid
graph LR
    EnvJS["src/env.js<br/>API_LOCATION = localhost:3000"] -->|read by| ProxyJS["proxy.conf.js<br/>(auto-generated rules)"]
    ProxyJS -->|/api/*| API["eagle-api :3000"]
    ProxyJS -->|/analytics| API
    API -->|proxy| PA["penguin-analytics :3001"]
    style EnvJS fill:#e8f5e9
    style ProxyJS fill:#e3f2fd
```

### eagle-public

```javascript
// src/env.js (eagle-public)
window.__env.configEndpoint = false;  // Use env.js values only
window.__env.API_LOCATION = 'http://localhost:3000'; // proxy.conf.js reads this
window.__env.API_PATH = '/api';
window.__env.ANALYTICS_API_URL = '/analytics';
// To use the dev environment instead:
//   window.__env.configEndpoint = true;
//   window.__env.API_LOCATION = 'https://eagle-dev.apps.silver.devops.gov.bc.ca';
```

The Angular app uses **relative paths** (`/api`, `/analytics`) — never `API_LOCATION` directly.
The dev server proxy handles routing to the API, just like nginx does in production.

### eagle-admin

Same pattern:

```javascript
// src/env.js (eagle-admin)
window.__env.configEndpoint = false;
window.__env.API_LOCATION = 'http://localhost:3000';
window.__env.API_PATH = '/api';
window.__env.KEYCLOAK_CLIENT_ID = 'eagle-admin-console';  // Preserved — not from /api/config
window.__env.ANALYTICS_API_URL = '/analytics';
// To use the dev environment instead:
//   window.__env.configEndpoint = true;
//   window.__env.API_LOCATION = 'https://eagle-dev.apps.silver.devops.gov.bc.ca';
```

### Analytics Routing (Local Dev)

In production, nginx routes `/analytics` directly to penguin-analytics.
For local dev, `proxy.conf.js` routes `/analytics` to eagle-api (:3000),
which proxies to penguin-analytics (:3001) via its `/analytics` Express route.
This means only one target (`API_LOCATION`) needs to be configured.

### How proxy.conf.js works

```javascript
// proxy.conf.js (do not edit — reads from env.js automatically)
const vm = require('vm');
const envJs = fs.readFileSync('src/env.js', 'utf-8');
const sandbox = { __env: {} };
vm.runInNewContext(envJs, sandbox);
const target = sandbox.__env.API_LOCATION || 'http://localhost:3000';
const proxyRule = { target, secure: false, changeOrigin: true };
module.exports = {
  '/api':       proxyRule,
  '/analytics': proxyRule
};
```

### How configEndpoint switches

The Dockerfile changes `configEndpoint` to `true` at build time:

```dockerfile
RUN sed -i 's/configEndpoint = false/configEndpoint = true/' src/env.js
```

When `configEndpoint = true`, `ConfigService.init()` awaits a fetch to `/api/config` and merges the response over env.js defaults — see [ConfigService Pattern](#configservice-pattern) for why it blocks bootstrap. eagle-api answers that request from MongoDB in **all three** environments as of 2026-08-20.

---

## Troubleshooting

### Check current config
```bash
curl -s https://eagle-dev.apps.silver.devops.gov.bc.ca/api/config | jq .
```

### Verify ConfigMap (test, prod)
```bash
oc get configmap rproxy-config -n 6cdc9e-test -o jsonpath='{.data.config\.json}' | jq .
```

### Config not updating?
1. Check you're editing the correct namespace, **and the right source for that environment** — the Mongo document in dev, the ConfigMap in test and prod. See [Database-backed config (dev)](#database-backed-config-dev)
2. In dev, wait up to ~2 min: `max-age=60` is honoured by rproxy's cache and again by the browser
3. Hard refresh browser (Ctrl+Shift+R) to bypass cache
4. In test and prod, ConfigMap changes are instant — verify the nginx pod has the ConfigMap mounted

### Did config actually reach the app?

In **eagle-public** the fetch fails silently and falls back to `env.js`, so a rendered page is not evidence. Check for a key that **only** the server sends — `LOG_LEVEL` is uppercase in the payload and appears in no `env.js`:

```javascript
// browser console
'LOG_LEVEL' in window.__configService.config()   // true = the merge ran
```

`ENVIRONMENT` is a poor choice for this check: several build pipelines already bake it in, so it reads the same whether the fetch succeeded or not.

In **eagle-admin** the question does not arise. A failed fetch fails the boot, so a rendered console is itself the evidence — and when it fails there is no `window.__configService` to inspect, only the alert sentence and the error in the browser console.

### Which source answered?

Read the response headers — the two sources set different ones, so one request settles it with no cache timing to reason about:

```bash
curl -sI https://eagle-dev.apps.silver.devops.gov.bc.ca/api/config
```

| Reading | Answered by |
|---|---|
| `vary: origin` **and** `x-content-type-options: nosniff` | eagle-api |
| neither, plus a strong `etag` (no `W/`) | the nginx alias, from the ConfigMap |

**Do not use "no ETag" as the eagle-api signal.** Express does not disable etags, so eagle-api sends a **weak** one (`W/"…"`) on every JSON 200. Reading that as the alias is how a healthy cutover gets rolled back.

### env.js Caching

**Important**: `env.js` is a runtime config file but is served by angular's nginx as a static `.js` file. Left to the general `.js` rule it is cached for a year (`max-age=31536000, immutable`), so clients keep old config values across deployments — a wrong `ANALYTICS_API_URL`, or a stale `configEndpoint`.

Both Dockerfiles carry a dedicated no-cache block for it. **The two apps need different matchers**, because they are mounted differently:

```nginx
# eagle-public — served at the root, so the request path is /env.js
location = /env.js { ... }

# eagle-admin — served under /admin/, so the request path is /admin/env.js
location ~ ^/(admin/)?env\.js$ { ... }
```
```nginx
# both, in either case
expires -1;
add_header Cache-Control "no-cache, no-store, must-revalidate";
```

An exact `location = /env.js` was originally used in both. In eagle-admin it never fired: requests arrive as `/admin/env.js`, the exact match does not apply, and the sibling `location ~* \.(js|css|…)$ { expires 1y; immutable }` block won instead — so admin's env.js was served immutable for a year in every environment until this was corrected.

**One ordering caveat that the exact match did not have.** nginx picks the *first matching regex in file order*, and prefix/exact matches are order-independent. Now that admin's rule is a regex, it must stay declared **above** the static-asset regex. Move it below and the one-year cache comes back silently.

Verify with `curl -sI https://<host>/admin/env.js` — `no-store` is correct, `max-age=31536000` means the rule is not firing.

---

## DEMI

eagle-demi follows the same pattern on a different stack, and is worth reading as the reference implementation — it has no rproxy, so it shows what the pattern looks like without one.

| | Eagle | DEMI |
|---|---|---|
| Served by | eagle-api from MongoDB in dev; nginx from a ConfigMap in test and prod | `demi-api`, from a Cosmos `config` container overlaid on App Service settings |
| Frontend reaches it at | a **relative** `/api/config` — same origin, via rproxy | an **absolute** URL derived from `API_PATH` / `API_LOCATION` — the frontend and API are separate hosts |
| When the source fails | eagle-public: env.js defaults stand. eagle-admin: boot fails with an alert | app settings answer, exactly as before the container existed |

Two DEMI-specific notes that generalise:

- **Booleans.** Values in a JSON document are real booleans. That closes the `string(bool)` trap where Bicep renders `true` as the string `'True'` while the code compares against `'true'` — the bug that had DEMI's summariser reporting itself switched off. Only a real boolean is accepted from the document; anything else falls through to the environment variable.
- **`BUILD_ID` stays out of config.** It is read from a file stamped into the deploy package, never from an app setting or the database. An environment-sourced build id proves a *restart* happened, not that new code is answering — which is the exact failure it exists to catch.

Merged in [eagle-demi#95](https://github.com/digitalspace/eagle-demi/pull/95). The `config` container is created by Bicep; until it is seeded, the endpoint answers from app settings exactly as before.

---

## Related Pages

- [[Keycloak Configuration|Keycloak-Configuration]] - Authentication setup
- [[Analytics Architecture|Analytics-Architecture]] - Tracking and privacy
- [[Reverse Proxy Configuration|Reverse-Proxy-Configuration]] - nginx routing
- [[Eagle DEMI|Eagle-DEMI]] - Document extraction platform
