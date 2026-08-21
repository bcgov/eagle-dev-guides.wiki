# EPIC/Eagle Platform Architecture

## Overview

The EPIC (Environmental Assessment Information Catalogue) platform is a microservices-based application deployed on OpenShift that provides public access to environmental assessment projects in British Columbia. The platform consists of multiple services working together through a combination of direct routing and reverse proxy patterns.

## Service Map

```mermaid
graph TB
    Route["OpenShift Routes<br/>eagle-{env}.apps.silver.devops.gov.bc.ca"]
    
    Route -->|/api direct| API["eagle-api<br/>Node.js/Express<br/>Port 3000"]
    Route -->|/ root| RProxy["rproxy<br/>nginx<br/>Port 8080"]
    
    API --> MongoDB[(MongoDB)]
    
    RProxy --> Public["eagle-public<br/>Angular<br/>Port 8080"]
    RProxy --> Admin["eagle-admin<br/>Angular<br/>Port 8080"]
    RProxy --> Analytics["penguin-analytics<br/>Node.js<br/>Port 3000"]
    
    Analytics --> TimescaleDB[("TimescaleDB<br/>PostgreSQL")]
    
    style Route fill:#e1f5ff
    style API fill:#fff4e6
    style RProxy fill:#f3e5f5
    style MongoDB fill:#e8f5e9
    style TimescaleDB fill:#e8f5e9
```

## Core Services

### eagle-api (Backend API)

**Technology**: Node.js/Express, MongoDB, Mongoose ODM  
**Port**: 3000  
**Repository**: [bcgov/eagle-api](https://github.com/bcgov/eagle-api)

The main backend API service providing RESTful endpoints for:
- Public project information (`/api/public/*`)
- Protected admin operations (`/api/*` - requires Keycloak authentication)
- Runtime configuration for frontends (`/api/config`)
- Document management and search
- User management and authorization
- Swagger UI interactive API documentation (`/api/docs`)

**Key Features**:
- Keycloak JWT authentication for admin endpoints
- MongoDB for data persistence
- S3/Minio integration for document storage
- Comprehensive search capabilities
- RESTful API design following OpenAPI specification
- Rate limiting via `express-rate-limit` (see below)

**Rate Limiting**:

eagle-api applies sliding-window rate limiting using `express-rate-limit` v8. All limits are per real client IP — `trust proxy: 1` is set so Express keys on the IP forwarded by nginx, not nginx's own address.

| Limiter | Window | Limit | Paths |
|---------|--------|-------|-------|
| `searchLimiter` | 60 s | 60 req | `/api/search` |
| `globalLimiter` | 60 s | 200 req | `/api` (all routes) |

- `globalLimiter` **skips** the search paths — only `searchLimiter` applies there, so `RateLimit` headers correctly show `limit=60` on those responses
- `globalLimiter` applies to all other `/api` routes (health check exempt)
- Responses include `RateLimit-*` headers (IETF draft-7 format)
- `X-RateLimit-*` legacy headers are suppressed (`legacyHeaders: false`)

**Search backend selection** (`api/controllers/search.js`):

`SEARCH_API_PATH` decides where Project, Document and DocumentChunk searches are served from. Set,
they route to eagle-search (Azure AI Search); empty, they fall back to eagle-api's own MongoDB
queries. That empty value is the kill switch, and it is why the fallback path must keep working.

The former `typesenseProxy.js` and its per-page and batch-size guards were deleted with Typesense on
2026-08-21; eagle-search enforces its own limits server-side. See [[Eagle-Search]].

### eagle-public (Public Frontend)

**Technology**: Angular 21 (standalone components), TypeScript  
**Port**: 8080 (nginx)  
**Repository**: [bcgov/eagle-public](https://github.com/bcgov/eagle-public)

Public-facing Angular application providing:
- Browse environmental assessment projects
- View project details, documents, and milestones
- Search functionality
- Responsive design for mobile/desktop
- Anonymous analytics tracking

**Deployment**: 2-stage Docker build
1. Build stage: Node compiles Angular app
2. Runtime stage: nginx serves static files

### eagle-admin (Admin Frontend)

**Technology**: Angular (standalone components), TypeScript  
**Port**: 8080 (nginx)  
**Repository**: [bcgov/eagle-admin](https://github.com/bcgov/eagle-admin)

Administrative interface for authorized users:
- Keycloak SSO integration
- Project management (CRUD operations)
- Document upload and management
- User and role management
- Authenticated analytics tracking

**Authentication Flow**:
1. User redirects to Keycloak login
2. Keycloak returns JWT token
3. Frontend includes JWT in Authorization header
4. eagle-api validates JWT for protected endpoints

### penguin-analytics-api (Analytics Service)

**Technology**: Node.js/Express, TimescaleDB (PostgreSQL + time-series)  
**Port**: 3000  
**Repository**: [bcgov/penguin-analytics](https://github.com/bcgov/penguin-analytics)

Dedicated analytics service for tracking user interactions:
- Anonymous event ingestion
- Time-series data storage
- Event schema validation
- Metabase dashboard integration
- Batch and single-event endpoints

**See**: [[Analytics Architecture|Analytics-Architecture]] for detailed analytics documentation.

### rproxy/eao-nginx (Reverse Proxy)

**Technology**: nginx (OpenShift S2I build)  
**Port**: 8080  
**Repository**: [bcgov/eao-nginx](https://github.com/bcgov/eao-nginx)

Central reverse proxy providing:
- Path-based routing to backend services
- HTTP caching layer
- Security headers
- Optional HTTP Basic Auth per location
- Single entry point for multiple services

## Request Routing Architecture

The platform uses **two distinct routing patterns** that work together:

### Pattern 1: Direct Route to eagle-api

**OpenShift Route Configuration**:
- Host: `eagle-{env}.apps.silver.devops.gov.bc.ca`
- Path: `/api`
- Target: `eagle-api:3000`
- TLS: Edge termination

**Request Flow**:
```mermaid
sequenceDiagram
    participant Browser as User Browser
    participant Route as OpenShift Route
    participant API as eagle-api:3000
    
    Browser->>Route: GET /api/projects
    Note over Route: Direct match on /api path
    Route->>API: Forward request
    API-->>Route: Response
    Route-->>Browser: Response
```

### Pattern 2: Centralized rproxy Route

**OpenShift Route Configuration**:
- Host: `eagle-{env}.apps.silver.devops.gov.bc.ca`
- Path: `/` (root - catches all non-/api paths)
- Target: `rproxy:8080`
- TLS: Edge termination

**rproxy nginx Routing Rules**:

| Path | Target Service | Purpose |
|------|----------------|---------|
| `/` | **prod:** Azure Front Door · **dev/test:** `eagle-public:8080` | Public frontend. Prod cut over 2026-08-21, eao-nginx `v2.7.14` |
| `/public`, `/lib` | *(no block of their own)* | Deleted in eao-nginx `5971894`. They reach `location /` instead — same upstream, same body |
| `/admin/` | `eagle-admin:8080` | Admin frontend |
| `/analytics` | `penguin-analytics-api:3000` | Analytics events |

**Request Flow Example** (accessing admin):
```mermaid
sequenceDiagram
    participant Browser as User Browser
    participant Route as OpenShift Route
    participant RProxy as rproxy:8080
    participant Admin as eagle-admin:8080
    
    Browser->>Route: GET /admin/
    Note over Route: Root / path matches
    Route->>RProxy: Forward to rproxy
    Note over RProxy: location /admin/ rule
    RProxy->>Admin: proxy_pass to :8080
    Admin-->>RProxy: Angular app
    RProxy-->>Route: Response
    Route-->>Browser: Angular app
```

## Why /api Bypasses rproxy

The `/api` path has **both** routing configurations:
1. **Direct OpenShift route** to eagle-api (explicit `/api` path)
2. **rproxy location block** that could also proxy `/api`

**The direct route takes precedence** at the OpenShift ingress level.

### Rationale for Direct Routing

**Performance**:
- Eliminates extra nginx hop for frequent API calls
- Reduces latency for data-heavy operations
- Direct TLS termination at OpenShift edge

**Simplicity**:
- Cleaner authentication header passing (Keycloak JWT)
- No nginx proxy_pass header manipulation needed
- Easier to debug connection issues

**Independence**:
- API can scale independently from rproxy
- API restarts don't affect rproxy
- Separate resource allocation and monitoring

**Backend Communication**:
- API handles sensitive operations (auth, authorization, data modification)
- Direct path provides better security audit trail
- Reduces complexity in request chain

### When rproxy is Used

rproxy is used for:
- **Frontend applications** (eagle-public, eagle-admin) - static file serving with caching
- **Analytics** - separate microservice integration
- **Path-based routing** - multiple services on same domain
- **Caching layer** - reduce load on backend services
- **Security headers** - centralized CSP, HSTS, etc.

## Service Communication Patterns

### Frontend → Backend API

**eagle-public**:
```typescript
// Via ConfigService
API_LOCATION: 'https://eagle-dev.apps.silver.devops.gov.bc.ca'
API_PATH: '/api/public'

// HTTP calls
this.http.get(`${API_LOCATION}${API_PATH}/projects`)
    ↓
https://eagle-dev.apps.silver.devops.gov.bc.ca/api/public/projects
    ↓
OpenShift Route (direct /api)
    ↓
eagle-api:3000/api/public/projects
```

**eagle-admin**:
```typescript
// Authenticated calls include JWT
this.http.get(`${API_LOCATION}${API_PATH}/projects`, {
  headers: { Authorization: `Bearer ${jwt}` }
})
    ↓
https://eagle-dev.apps.silver.devops.gov.bc.ca/api/projects
    ↓
eagle-api:3000/api/projects
    ↓
JWT validation via Keycloak
```

### Frontend → Analytics

```typescript
// Via AnalyticsService
ANALYTICS_API_URL: '/analytics'

// Event tracking
this.http.post(`${ANALYTICS_API_URL}`, eventData)
    ↓
https://eagle-dev.apps.silver.devops.gov.bc.ca/analytics
    ↓
OpenShift Route (root /)
    ↓
rproxy:8080
    ↓
location /analytics { proxy_pass penguin-analytics-api:3000/analytics; }
    ↓
penguin-analytics-api:3000/analytics
    ↓
TimescaleDB storage
```

### Frontend → Configuration

Both frontends use the **ConfigService pattern** for runtime configuration:

```typescript
// At application bootstrap
ConfigService.init()
    ↓
HTTP GET /api/config
    ↓
eagle-api:3000/api/config
    ↓
Returns: {
  ENVIRONMENT: 'dev',
  API_LOCATION: 'https://eagle-dev.apps.silver.devops.gov.bc.ca',
  API_PATH: '/api',
  ANALYTICS_API_URL: '/analytics',
  KEYCLOAK_URL: '...',
  // ... other config
}
    ↓
Frontend initializes services with runtime config
```

**See**: [[Configuration Management|Configuration-Management]] for detailed configuration documentation.

## MongoDB Query Patterns

### Collation Requirement

Every query in eagle-api uses `.collation({ locale: 'en', strength: 2 })` for case-insensitive string matching. **All indexes on the `epic` collection must be created with the same collation** — otherwise MongoDB ignores them and falls back to a full collection scan of 79,000+ documents.

The four performance indexes (added in migration `20260408000000-addCollatedIndexes`) are:

| Index | Fields | Covers |
|-------|--------|--------|
| `idx_schemaName_en` | `{_schemaName:1}` | All schema-filtered queries |
| `idx_document_by_project` | `{_schemaName:1, project:1}` | Document/CommentPeriod lists |
| `idx_comment_by_period` | `{_schemaName:1, period:1}` | Comment queries by period |
| `idx_recentActivity_active_pinned_date` | `{_schemaName:1, active:1, pinned:-1, dateAdded:-1}` | Homepage recent activity |

All are created with `collation: { locale: 'en', strength: 2 }`.

### $lookup Pipeline Ordering

`Utils.runDataQuery()` (the generic aggregation builder) runs `$lookup` stages **before** `$sort`/`$limit`. This is fine for paginated list queries, but is expensive for small-result endpoints — every joined document in the collection is processed before pagination discards most of them.

**Rule**: If an endpoint only needs a small fixed number of results (e.g., 4 homepage items from 2,400+ active records), write a custom pipeline that places `$sort`+`$limit` **before** any `$lookup` stages. See `api/controllers/recentActivity.js` for the reference implementation, which reduced response time from ~1,700 ms to ~200 ms.

```
// ✅ Fast — limit before lookup
$match → $sort → $limit(4) → $lookup → $lookup → ...

// ❌ Slow — lookup before limit
$match → $lookup(all 2,400 docs) → $sort → $limit(4)
```

## Materialized Views

Eagle-api pre-computes expensive aggregations on a schedule and caches results in a dedicated `materialized_views` MongoDB collection. Frontends read from this collection instead of running live aggregations across millions of documents.

### Architecture

```
CronJob (Kubernetes, eagle-api image)
  └─ worker/matview-worker.js
       └─ direct MongoDB connection (no HTTP)
            └─ api/materialized_views/updateViews.js
                 └─ 15 report files → bulkWrite (replaceOne + upsert)
                 └─ collection: materialized_views
```

The CronJob runs the worker directly — it does not call the API over HTTP. This prevents view rebuilds from consuming API server resources or being affected by API restarts.

### Run Subsets

The `SUBSET` environment variable controls which views to rebuild:

| SUBSET | Views | CronJob schedule |
|--------|-------|-----------------|
| `hot` | `projectInfo`, `projectStatsFull`, `organizations`, `contactDetails` | Every 30 min (`*/30 * * * *`) |
| `cold` | All other views (timestamp-tracked or fixed-window) | Daily at 2 AM UTC (`0 2 * * *`) |
| `all` | Everything | On-demand only |

### Distributed Run Lock

A MongoDB document in the `_system_locks` collection prevents concurrent runs. Lock acquisition is **atomic** via `findOneAndUpdate` — only one pod wins even under simultaneous CronJob starts (E11000 duplicate key on the losing pod returns false immediately):

```json
{
  "_id": "mat_view_hot",
  "running": false,
  "startedAt": "2026-05-05T12:00:00Z",
  "hostname": "eagle-cron-hot-abc123-pod",
  "lastRun": {
    "completedAt": "2026-05-05T12:00:18Z",
    "durationMs": 18437,
    "succeeded": ["projectInfo", "projectStatsFull", "organizations", "contactDetails"],
    "failed": []
  }
}
```

- Lock expires after **60 minutes** (stale threshold) — protects against crashed pods
- `forceRelease` breaks a stale lock immediately
- `lastRun` is written on every completion (success or failure)

### Management Endpoints

Both endpoints require a Keycloak Bearer token.

**GET `/api/materialized-views/status`** — Returns lock state + `lastRun` for each subset:

```json
{
  "hot":  { "locked": false, "lastRun": { "completedAt": "...", "durationMs": 34210, "succeeded": [...], "failed": [] } },
  "cold": { "locked": false, "lastRun": { ... } },
  "all":  { "locked": false, "lastRun": null }
}
```

**POST `/api/materialized-views/refresh`** — Trigger a manual rebuild:

```json
{ "subset": "hot", "force": false }
```

Set `force: true` to override a stuck lock. Returns `202 Accepted` immediately; run happens in background.

### bulkWrite Pattern

Each report file writes results with `replaceOne + upsert`:

```js
await collection.bulkWrite(
  docs.map(doc => ({
    replaceOne: {
      filter: { _id: doc._id },
      replacement: doc,
      upsert: true
    }
  }))
);
```

This eliminates the duplicate-document growth that occurred with the previous `insertMany` pattern.

### MongoDB Indexes (audit collection)

Two indexes support the cold view aggregations over the 41M-document `audit` collection:

| Index | Fields |
|-------|--------|
| `objId_1` | `{ objId: 1 }` |
| `action_1_objId_1` | `{ action: 1, objId: 1 }` |

Apply to a new environment:

```js
db.audit.createIndex({ objId: 1 });
db.audit.createIndex({ action: 1, objId: 1 });
```

### Troubleshooting

**Stuck lock** — run is in progress but pod crashed:

```bash
# Check lock state
curl -H "Authorization: Bearer $TOKEN" https://.../api/materialized-views/status

# Force release and re-run
curl -X POST -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"subset":"hot","force":true}' \
  https://.../api/materialized-views/refresh
```

**Worker not starting** — check CronJob logs:

```bash
oc get cronjobs -n 6cdc9e-dev
oc create job matview-hot-manual --from=cronjob/eagle-cron-hot -n 6cdc9e-dev
oc logs -l job-name=matview-hot-manual -n 6cdc9e-dev -f
```

Expected first log line: `[matview-worker] starting: subset=hot`

**Worker cannot connect to MongoDB (timeout)** — NetworkPolicy on `eagle-api-mongodb` only allows ingress from pods with label `role: api-eagle-epic`. CronJob pod template must include this label. Verify:

```bash
oc get cronjob eagle-cron-hot -n 6cdc9e-dev -o jsonpath='{.spec.jobTemplate.spec.template.metadata.labels}'
# Must contain: {"app":"eagle-cron-hot","role":"api-eagle-epic"}
```

## Search Endpoint — Access Control and Pagination

The `/api/public/search` and `/api/search` endpoints (routed through `api/controllers/search.js → executeQuery`) enforce two independent security controls: document-level ACL and role-aware pagination caps.

### Document ACL (`read[]` array)

Every MongoDB document has a `read` array listing the roles permitted to see it:

| `read` value | Visible to |
|---|---|
| `['public']` | Everyone (unauthenticated + staff) |
| `['sysadmin', 'staff']` | Staff and sysadmin only |
| `['sysadmin']` | Sysadmin only |

Enforcement is done at query time in `api/aggregators/searchAggregator.js` via a MongoDB `$redact` stage:

```js
$redact: {
  $cond: {
    if: {
      $and: [
        { $cond: { if: '$read', then: true, else: false } },
        {
          $anyElementTrue: {
            $map: {
              input: '$read',
              as: 'fieldTag',
              in: { $setIsSubset: [['$$fieldTag'], rolesWithPublic] }
            }
          }
        }
      ]
    },
    then: '$$KEEP',
    else: { $cond: { if: '$read', then: '$$PRUNE', else: '$$DESCEND' } }
  }
}
```

`rolesWithPublic` is the caller's Keycloak roles merged with `['public']`. `$$PRUNE` removes the document from results; `$$DESCEND` recurses into sub-documents (for documents that have no `read` field at all).

### Detecting Real vs. Synthetic Authentication

**Critical subtlety**: `api/middleware/swagger-security.js` always sets `auth_payload` on `req.swagger.params` — even for unauthenticated public routes. It injects a synthetic payload `{ realm_access: { roles: ['public'] }, preferred_username: 'public' }` so downstream controllers always have something to read.

This means checking `!!auth_payload` to determine whether a user is logged in **always returns `true`** and cannot be used as an auth signal.

The correct check (in `executeQuery`):

```js
const roles = args.swagger.params.auth_payload.realm_access.roles;
// Synthetic public payload has exactly ['public'].
// Real Keycloak tokens always have additional roles.
const isAuthenticated = !(roles.length === 1 && roles[0] === 'public');
```

### Pagination Caps (PUBLIC-49)

To prevent bulk data extraction, page size is capped by caller role:

| Caller | `pageSize` cap | Default |
|---|---|---|
| Public (unauthenticated) | 100 | 25 |
| Authenticated (staff/sysadmin) | 1000 | 25 |
| `dataset=List` (any caller) | 500 | 25 |

Negative `pageSize` values are rejected immediately with `HTTP 400 {"message":"pageSize must be a positive integer"}` before the aggregation runs.

Constants are defined at module level in `api/controllers/search.js`:

```js
const PAGE_SIZE_DEFAULT  = 25;
const PAGE_SIZE_MAX_PUBLIC = 100;
const PAGE_SIZE_MAX_AUTH   = 1000;
const PAGE_SIZE_MAX_LIST   = 500;
```

### Smoke Tests

`test/smoke/read-access-control.test.js` verifies these controls against a live environment:

- Public results contain only `read: ['public']` documents
- Staff results contain only `read` arrays that include `'public'` or `'staff'`
- `pageSize=999` from an unauthenticated caller returns ≤ 100 results
- `pageSize=-1` returns HTTP 400 for both public and authenticated callers

Run without a token (public tests only):

```bash
npx mocha test/smoke/read-access-control.test.js --timeout 30000
```

Run full suite including staff role isolation tests:

```bash
SMOKE_TEST_TOKEN=<staff-bearer-token> npx mocha test/smoke/read-access-control.test.js --timeout 30000
```

### List Collection Architecture & Metadata (PUBLIC-125)

The EAGLE platform uses a central `List` collection (`_schemaName: 'List'`) in MongoDB to maintain UI dropdown options, status codes, and regulatory metadata.

**Key Design Principles**:
- **Normalized References**: Relational entities in `Project` (such as `eacDecision`, `CEAAInvolvement`, `currentPhaseName`, and `applicableRegulation`) store MongoDB `ObjectId` references pointing to documents in the `List` collection rather than hardcoded string values.
- **Dynamic Metadata Storage**: Fields like `item` on a `List` document hold metadata associated with the option (for example, the regulatory agency URL `https://www.bc-er.ca/data-reports/data-centre/` stored on the `applicableRegulations` list item).
- **Aggregation Lookups**: Backend aggregators (`api/helpers/aggregators.js`) perform `$lookup` and `$unwind` pipeline stages to populate `List` item objects when returning project details to frontends.
- **Form Data & Validation**: Admin forms (`eagle-admin`) load lists lazily via `ConfigService` (`dataset=List`), dynamically render selection options, and require selection of dependent fields (e.g. `applicableRegulation` when `eacDecision` is "Regulatory Transfer").
- **Public Display**: Public frontends (`eagle-public`) display the resolved `List` item properties (`applicableRegulation.name`, `applicableRegulation.item`) dynamically without hardcoded URLs.

## Related Pages

- [[Configuration Management|Configuration-Management]] - ConfigService pattern and environment variables
- [[Analytics Architecture|Analytics-Architecture]] - Penguin Analytics integration
- [[API Deployment|API-Deployment]] - Deployment workflows for eagle-api
- [[Helm Charts]] - Helm chart configuration
