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
        Route["Route"]
        RProxy["eao-nginx (rproxy)"]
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

    User --> Route
    Staff --> Route
    Route --> RProxy

    RProxy -->|"/ in test and prod"| AFD
    RProxy -->|"/ in dev"| Public
    AFD -->|"/admin/ in test and prod"| AdminStatic
    RProxy -->|"/api, /eguide"| API
    RProxy -->|"/analytics"| APIM["demi-apim-&lt;env&gt;"]
    RProxy -->|"/demi-search/search"| DEMI
    RProxy -->|"/demi-projects/{id}"| DEMI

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

### eao-nginx

The `rproxy` service is the edge for every environment hostname. It routes by URL path:

| Path | Upstream |
|------|----------|
| `/` | Azure Front Door in test and prod, the in-cluster `eagle-public` Service in dev |
| `/admin/` | Front Door serves it from storage on test and prod; rproxy is not used. Dev has no admin app |
| `/api`, `/api/config` | eagle-api |
| `/eguide` | eagle-api |
| `/analytics` | `demi-apim-<env>` (eagle-analytics) |
| `/eagle-search/` | none; `localhost:9999` sentinel, 502 |
| `/demi-search/search` | demi-api, for the Angular eagle-public line only; the React line does not call it |
| `/demi-projects/<id>` | demi-api, as `/api/projects/<id>` |

Upstreams come from `NGINX__EPIC__PROXY__*` environment variables set per environment in
`helm/rproxy/values-{dev,test,prod}.yaml`. An unset variable renders a `http://localhost:9999`
sentinel, so dev has no search upstream and falls back to eagle-api's Mongo search.

`/demi/api/*` is not an rproxy location. Front Door serves it on the `demi` route and rewrites it to
APIM's `/api/*`; see [[Front Door Per-App Split|Front-Door-Per-App-Split]].

`/demi-search/search` is an exact-match location and `/demi-projects/<id>` a regex that admits a
24-character hex id only. A prefix match would publish demi-api's whole route table anonymously on a
gov.bc.ca origin.

Repository: [bcgov/eao-nginx](https://github.com/bcgov/eao-nginx). Config template
`conf.d/server.conf.tmpl`. Details in [[Reverse Proxy|Reverse-Proxy-Configuration]].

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
    participant RProxy as eao-nginx
    participant Public as eagle-public
    participant DEMI as demi-api

    User->>RProxy: GET /p/project-123
    RProxy->>Public: GET /p/project-123
    Public-->>User: Angular SPA

    User->>RProxy: GET /demi-search/config
    RProxy->>DEMI: GET /config/public
    DEMI-->>User: Runtime configuration

    User->>RProxy: GET /demi-projects/project-123
    RProxy->>DEMI: GET /demi-projects/project-123
    DEMI-->>User: Project JSON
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
