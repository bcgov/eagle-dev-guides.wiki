# Architecture Overview

How the EPIC components fit together, and what a request touches on its way through.

## System components

```mermaid
flowchart TB
    subgraph Users[" "]
        direction LR
        User["Public user"]
        Staff["EAO staff"]
    end

    subgraph OpenShift["OpenShift 6cdc9e-*"]
        Public["eagle-public<br/>Angular (prod) or React (next)"]
        Admin["eagle-admin<br/>Angular SPA"]
        API["eagle-api<br/>Express"]
        Mongo[("MongoDB")]
        Matview["matview CronJobs<br/>hot 30m, cold 02:00"]
    end

    subgraph Azure["Azure"]
        AFD["Front Door<br/>eagle-public static site"]
        AdminStatic["Storage static site<br/>eagle-admin (test, prod)"]
        DEMI["demi-api"]
        Cosmos[("Cosmos DB for NoSQL")]
        AISearch[("Azure AI Search<br/>demi-search-*")]
        Notify["eagle-notify<br/>Function App, Cosmos,<br/>assets store (storage static website)"]
    end

    subgraph External["External"]
        Keycloak["BC Gov Keycloak<br/>realm eao-epic"]
        Store[("NRS object store")]
        Engage["ENGAGE met-api<br/>c72cba-*"]
    end

    User --> AFD
    Staff --> AFD

    AFD -->|"/admin"| Admin
    AFD -->|"/api, /eguide"| API
    AFD -->|"/analytics"| APIM["demi-apim-&lt;env&gt;"]
    AFD -->|"/demi-search/search"| DEMI
    AFD -->|"/demi-projects/{id}"| DEMI

    Admin -.->|"/api/config"| API
    Public -.->|"/demi-search/config"| DEMI
    Admin & Public -.->|"/demi/api reads"| AFD
    AFD -.->|"/demi/api reads"| DEMI
    Public & Admin -.->|events| APIM
    Staff -.->|OIDC login| Keycloak
    Admin & API -.->|token validation| Keycloak
    Engage -.->|comment period push| DEMI

    API --> Mongo
    Matview --> Mongo
    API -.->|"PUT /api/eagle/*"| DEMI
    DEMI -.->|"POST /api/events"| Notify
    Engage -.->|"POST /api/messages"| Notify
    DEMI --> Cosmos
    DEMI --> AISearch
    DEMI --> Store
    APIM --> Analytics["analytics-api-fc-&lt;env&gt;"]
```

eagle-notify, the email subscription service, is described in [[Eagle Notify|Eagle-Notify]]. ENGAGE
sends its transactional email through it with `POST /api/messages`.

## Components

### Front Door

Azure Front Door is the edge for `projects.eao.gov.bc.ca` on test and prod. It routes by URL path:

| Path | Origin |
|------|--------|
| `/` | eagle-public static site (Storage) |
| `/admin` | eagle-admin static site (Storage) |
| `/api`, `/api/config`, `/eguide` | eagle-api |
| `/analytics`, `/api/usage/`, `/api/analytics` | `demi-apim-<env>` (eagle-analytics) |
| `/demi-search/*`, `/demi-projects/*`, `/s/*` | `demi-apim-<env>` (demi-api) |
| `/demi/api/*` | `demi-apim-<env>` (demi-api), rewritten to `/api/*` |

Route, rewrite and rate-limit detail is in
[[Front Door Per-App Split|Front-Door-Per-App-Split]] and
[[Reverse Proxy Configuration|Reverse-Proxy-Configuration]] (where each retired nginx function
lives).

Dev has no Front Door of its own. The dev host `eagle-dev.apps.silver.devops.gov.bc.ca` uses
OpenShift Routes: `/api` to eagle-api, and `/` to the `rproxy` nginx proxy. rproxy passes `/` to the
Front Door test beta site. Dev has no admin app.

### eagle-public

Public interface for viewing environmental assessments: project search,
and document viewing. The prod line is Angular 21 on Node.js 24, the next line is React. It has two release lines, see [[Eagle Public Release Lines|Eagle-Public-Release-Lines]].

The Angular prod line (`develop`, tags v2.7.x) fetches runtime configuration from
`/demi-search/config` when the deploy build has set `configEndpoint = true`. Every read goes to DEMI
through `SEARCH_API_PATH` (`/demi-search` when empty); there is no eagle-api fallback. See
[[Eagle Search|Eagle-Search]].

The React line (`react`) reads DEMI's native routes under `DEMI_API_PATH` (`/demi/api` when empty):
`/projects`, `/documents`, `/updates`, `/notifications`, `/comment-periods`, `/comments`,
`/lists`, `/organizations` and `/counts`. The React line also calls `/demi-search` for:
runtime configuration at boot (`/demi-search/config`),
recent uploads (`/documents/recent-uploads`), document downloads and the test-site gate (`/gate`).
The home feed calls `GET /demi/api/updates/feed?limit=5&type=News`. It returns updates, project decisions and notification decisions. Each row has a `kind` (`updates`, `projects` or `notifications`) and a `feedDate`. The Angular line loads its home feed with `/search?dataset=RecentActivity&top=true`.
Document links point at `/documents/<id>/download?redirect=1`. The download button and the bulk
download panel post `/bulk-downloads`; the button falls back to the link URL.

In test and prod the bundle is served from Azure Storage behind Front Door. See
[[Azure Hosting Cutover|Azure-Hosting-Cutover]].

### eagle-admin

Angular 22 on Node.js 24. Staff portal for projects, documents and users. Fetches runtime
configuration from `/api/config`. Comment periods that ENGAGE owns are read-only here.

Every list and detail read goes to DEMI's native routes under `DEMI_API_PATH` (`/demi/api` when
empty), through `DemiApiService`. Writes go to eagle-api, which pushes them to DEMI. The eagle-api reads that
remain are `/api/config`, the project load for the edit form, the full-project resolver on the project
detail and archived detail pages (`search?dataset=Project&...&projectLegislation=all`) and document fetch (`/api/document/<id>/fetch/<name>`, used to
open documents and by the update image picker).

Test and prod serve it from an Azure storage static website behind
Front Door. Dev has no admin app; the OpenShift hosting is retired. See [[Azure Hosting Cutover|Azure-Hosting-Cutover]].

### eagle-api

Express on Node.js 24, backed by MongoDB. All models share one `epic` collection and are
discriminated by `_schemaName`.

Endpoints eagle-api serves to eagle-admin and other callers:

| Endpoint | Purpose |
|----------|---------|
| `GET /api/config` | Runtime configuration, unauthenticated, no secrets |
| `GET /api/public/project`, `/api/public/project/{projId}` | Public project data |
| `GET /api/public/document`, `/api/public/document/{docId}` | Public document metadata |
| `GET /api/public/search` | MongoDB-backed search |

Two CronJobs reuse the eagle-api image and connect straight to MongoDB to refresh materialized
views: `eagle-cron-hot` every 30 minutes and `eagle-cron-cold` at 02:00.

On every project, document and update write, eagle-api pushes the raw record to DEMI with
`PUT /api/eagle/{projects,documents,updates}/{eagleId}` and an `X-Api-Key` header. The write
waits for the push: two attempts, 10-second timeout. A failed push still answers `200`, with
`mirrored: false`, and a sweep retries it (see `Eagle-DEMI`, Write response). The push is disabled
unless both `DEMI_API_BASE` and `DEMI_APIM_KEY` are set, which is the case in test only.

### DEMI

`demi-api` on Azure App Service with Cosmos DB for NoSQL and Azure AI Search. DEMI is EPIC's
central data store for projects, documents, updates and chunks. DEMI's sync-out worker writes
ENGAGE-owned comment periods into Eagle through eagle-api's API; nothing writes Eagle's MongoDB
directly. See [[Eagle DEMI|Eagle-DEMI]].

When an update (`RecentActivity`) it holds becomes published, demi-api pushes the event to
[[eagle-notify|Eagle-Notify]] with `POST /api/events` and an `x-functions-key` header. See
[[Eagle DEMI|Eagle-DEMI]] for the payload shape and retry behaviour.

### eagle-analytics

Azure Functions app behind `demi-apim-<env>` at `/analytics`. Receives batched events from
eagle-public, eagle-admin and eagle-api, writes them to Log Analytics, and serves the query API
behind the dashboard screens in eagle-demi-admin.

See [[Analytics Architecture|Analytics-Architecture]].

### Keycloak

BC Gov Common Hosted Single Sign-On, realm `eao-epic`, OpenID Connect. Client `eagle-admin-console`
for eagle-admin user login, `eagle-api-console` for eagle-api token validation.

| Environment | URL |
|-------------|-----|
| Dev | `https://dev.loginproxy.gov.bc.ca/auth` |
| Test | `https://test.loginproxy.gov.bc.ca/auth` |
| Prod | `https://loginproxy.gov.bc.ca/auth` |

See [[Keycloak Configuration|Keycloak-Configuration]].

### ENGAGE

ENGAGE (`epic-engage`, `c72cba-*`) pushes engagements to DEMI as comment periods. DEMI owns those
rows and its sync-out writes them into Eagle with `isMet: true`. Flow: ENGAGE to DEMI to Eagle.
EAGLE never calls ENGAGE. See [[ENGAGE–EAGLE Integration|ENGAGE-EAGLE-Integration]].

## Request flow

```mermaid
sequenceDiagram
    participant User
    participant Edge as Front Door
    participant Public as eagle-public
    participant DEMI as demi-api

    User->>Edge: GET /p/project-123
    Edge->>Public: GET /p/project-123
    Public-->>User: Angular SPA

    User->>Edge: GET /api/config
    Edge->>API: GET /api/config
    API-->>User: Runtime configuration

    User->>Edge: GET /api/public/project/project-123
    Edge->>API: GET /api/public/project/project-123
    API->>DB: Query project
    DB-->>API: Project document
    API-->>User: Project JSON
```

## Runtime configuration

eagle-admin and eagle-public read their configuration at runtime, so a configuration change needs no rebuild.

1. The Dockerfile sets `configEndpoint = true` in `env.js`.
2. The browser loads the Angular app.
3. eagle-admin fetches `/api/config`; eagle-public fetches `/demi-search/config`.
4. eagle-api answers from the `Config` document in MongoDB. DEMI serves a mirror of it.
5. The app merges the response over its built-in defaults and renders.

See [[Configuration Management|Configuration-Management]].

## Namespaces

| Namespace | Purpose |
|-----------|---------|
| `6cdc9e-tools` | Image registry and build artifacts |
| `6cdc9e-dev` | Development |
| `6cdc9e-test` | Test and UAT |
| `6cdc9e-prod` | Production |

Image tags and promotion are covered in [[Deployment Pipeline|Deployment-Pipeline]].

## Security

- TLS terminates at the OpenShift Route.
- Staff authenticate against Keycloak with IDIR; eagle-api validates the JWT against the realm JWKS.
- eagle-api gates every read on a `read[]` array on the document. `'public'` in that array is what
  makes a record publicly visible.
- The eagle-api to DEMI push authenticates with a registry API key, sent as `X-Api-Key`.
- The demi-api to [[eagle-notify|Eagle-Notify]] push authenticates with a function key scoped to one function, sent
  as `x-functions-key`.
- The ENGAGE to eagle-notify send uses a Keycloak service-account bearer token. eagle-notify accepts only
  the (client, user) pair listed in `SEND_CLIENTS`.
- Trivy scans container images for CRITICAL and HIGH vulnerabilities.

## Related

- [[Deployment Pipeline|Deployment-Pipeline]]
- [[Helm Charts|Helm-Charts]]
- [[API Architecture|API-Architecture]]
- [[Eagle Search|Eagle-Search]]
- [[Document Content Search|Document-Content-Search]]
- [[Local Development|Local-Development]]
