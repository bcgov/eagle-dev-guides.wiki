# Eagle Documentation

Central documentation for the Eagle (EPIC) repositories. Eagle is the Environmental Assessment Office's (EAO) public system for publishing environmental assessment information in British Columbia.

## Repositories

| Repository | Description | Links |
|------------|-------------|-------|
| [eagle-public](https://github.com/bcgov/eagle-public) | Public Angular application | [Dev](https://eagle-dev.apps.silver.devops.gov.bc.ca) · [Test](https://eagle-test.apps.silver.devops.gov.bc.ca) · [Prod](https://projects.eao.gov.bc.ca) |
| [eagle-admin](https://github.com/bcgov/eagle-admin) | Admin Angular application | [Dev](https://eagle-dev.apps.silver.devops.gov.bc.ca/admin/) · [Test](https://eagle-test.apps.silver.devops.gov.bc.ca/admin/) · [Prod](https://projects.eao.gov.bc.ca/admin/) |
| [eagle-api](https://github.com/bcgov/eagle-api) | Node.js REST API | [Dev](https://eagle-dev.apps.silver.devops.gov.bc.ca/api/) · [Test](https://eagle-test.apps.silver.devops.gov.bc.ca/api/) · [Prod](https://projects.eao.gov.bc.ca/api/) |
| [eao-nginx](https://github.com/bcgov/eao-nginx) | Reverse proxy (rproxy) | - |
| [eagle-analytics](https://github.com/digitalspace/eagle-analytics) | Product analytics and audit events (Azure) | - |
| [eagle-demi](https://github.com/digitalspace/eagle-demi) | Central data store and search (Azure) | - |
| [eagle-edge](https://github.com/digitalspace/eagle-edge) | Azure Front Door and observability (Bicep) | - |
| [eagle-search](https://github.com/digitalspace/eagle-search) | Archived and retired; search is served by DEMI | - |
| [eagle-helper-pods](https://github.com/bcgov/eagle-helper-pods) | OpenShift helper scripts and functional tests | - |

## System Architecture

```mermaid
flowchart LR
    User["User"] --> Edge["Azure Front Door<br/>eagle-public bundle"]
    Edge -->|"prod only, being retired"| RProxy["eao-nginx"]
    RProxy --> Admin["eagle-admin"]
    RProxy --> API["eagle-api"]
    RProxy --> Analytics["demi-apim-&lt;env&gt;"]
    RProxy --> DEMI["DEMI search"]
    Edge -->|"test"| Admin
    Edge -->|"test"| API
    Edge -->|"test"| Analytics
    Edge -->|"test"| DEMI
    API --> MongoDB[("MongoDB")]
    API -->|push on write| DEMI
    Analytics --> TimescaleDB[("TimescaleDB")]
```

Test and prod differ in how Front Door reaches the app backends; see
[[Azure Hosting|Azure-Hosting-Cutover]].

See [[Architecture Overview|Architecture-Overview]] for the full diagram, including authentication and data flows.

## Documentation

### Operations
- [[Deployment Pipeline|Deployment-Pipeline]] - CI/CD workflows, triggers, promotion
- [[Helm Charts|Helm-Charts]] - OpenShift deployment configuration
- [[Reverse Proxy|Reverse-Proxy-Configuration]] - rproxy paths and upstreams
- [[Rollback Procedures|Rollback-Procedures]] - Rolling back a release
- [[Eagle Public Release Lines|Eagle-Public-Release-Lines]] - When a change needs its own branch and preview URL, and how to ship it
- [[Azure Migration Strategy|Azure-Migration-Strategy]] - What runs on Azure and in what order
- [[Azure Hosting|Azure-Hosting-Cutover]] - eagle-public on Front Door
- [[Front Door Per-App Split|Front-Door-Per-App-Split]] - test's per-app origin groups, rproxy retirement on test
- [[Error Logging|Error-Logging]] - Application Insights, connecting a product, querying errors
- [[Eagle Search Archive|Eagle-Search-Archive]] - Frozen eagle-search estate and rollback
- [[Secrets Management|Secrets-Management]] - Key Vault, secret-sync, adding and rotating a secret

### Architecture
- [[Architecture Overview|Architecture-Overview]] - Components and request flow
- [[API Architecture|API-Architecture]] - eagle-api structure
- [[Analytics Architecture|Analytics-Architecture]] - eagle-analytics
- [[Angular Patterns|Angular-Patterns]] - Signals, loading state, RxJS, shared components
- [[ENGAGE–EAGLE Integration|ENGAGE-EAGLE-Integration]] - Comment period sync
- [[BCGW Project Export|BCGW-Project-Export]] - CSV of published projects that DataBC pulls
- [[Eagle Search|Eagle-Search]] - Search backend by environment
- [[Document Content Search|Document-Content-Search]] - Full-text search over document content
- [[Eagle DEMI|Eagle-DEMI]] - Central data store, Cosmos DB, AI Search
- [[Project Data Models|Project-Data-Models]] - Track, Eagle and DEMI project schemas
- [[Async Jobs API|Async-Jobs]] - Background jobs
- [[Bulk Document Download|Bulk-Document-Download]] - ADR, proposed

### Configuration
- [[Configuration Management|Configuration-Management]] - `/api/config` and environment settings
- [[Keycloak Configuration|Keycloak-Configuration]] - Authentication
- [[Local Development|Local-Development]] - Development environment setup

### Help
- [[Troubleshooting]] - Symptoms, causes, fixes

## Quick Links

- OpenShift console: [console.apps.silver.devops.gov.bc.ca](https://console.apps.silver.devops.gov.bc.ca)
- Namespaces: `6cdc9e-dev` / `6cdc9e-test` / `6cdc9e-prod` / `6cdc9e-tools`
- Image registry: `image-registry.apps.silver.devops.gov.bc.ca`
- Deployed versions: read from the `Deploy to Prod` workflow runs in each repo
