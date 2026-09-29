# Eagle Documentation

Central documentation for the Eagle (EPIC) repositories. Eagle is the Environmental Assessment Office's (EAO) public system for publishing environmental assessment information in British Columbia.

## Repositories

| Repository | Description | Links |
|------------|-------------|-------|
| [eagle-public](https://github.com/bcgov/eagle-public) | Public Angular application | [Dev](https://eagle-dev.apps.silver.devops.gov.bc.ca) · [Test](https://eagle-test.apps.silver.devops.gov.bc.ca) · [Prod](https://projects.eao.gov.bc.ca) |
| [eagle-admin](https://github.com/bcgov/eagle-admin) | Admin Angular application | [Test](https://test.projects.eao.gov.bc.ca/admin/) · [Prod](https://projects.eao.gov.bc.ca/admin/) |
| [eagle-api](https://github.com/bcgov/eagle-api) | Node.js REST API | [Dev](https://eagle-dev.apps.silver.devops.gov.bc.ca/api/) · [Test](https://eagle-test.apps.silver.devops.gov.bc.ca/api/) · [Prod](https://projects.eao.gov.bc.ca/api/) |
| [eao-nginx](https://github.com/bcgov/eao-nginx) | Reverse proxy (rproxy), retired; dev still runs it | - |
| [eagle-analytics](https://github.com/digitalspace/eagle-analytics) | Product analytics and audit events (Azure) | - |
| [eagle-demi](https://github.com/digitalspace/eagle-demi) | Central data store and search (Azure) | - |
| [eagle-notify](https://github.com/digitalspace/eagle-notify) | Email subscriptions and campaigns (Azure) | - |
| [eagle-edge](https://github.com/digitalspace/eagle-edge) | Azure Front Door and observability (Bicep) | - |
| [eagle-search](https://github.com/digitalspace/eagle-search) | Archived and retired; search is served by DEMI | - |
| [eagle-helper-pods](https://github.com/bcgov/eagle-helper-pods) | OpenShift helper scripts and functional tests | - |

## System Architecture

```mermaid
flowchart LR
    User["User"] --> Edge["Azure Front Door<br/>eagle-public bundle"]
    Edge --> Admin["eagle-admin"]
    Edge --> API["eagle-api"]
    Edge --> Analytics["demi-apim-&lt;env&gt;"]
    Edge --> DEMI["DEMI search"]
    API --> MongoDB[("MongoDB")]
    API -->|push on write| DEMI
    Analytics --> TimescaleDB[("TimescaleDB")]
```

Front Door holds a separate origin group per app on both test and prod; see
[[Azure Hosting|Azure-Hosting-Cutover]].

See [[Architecture Overview|Architecture-Overview]] for the full diagram, including authentication and data flows.

## Documentation

### Operations
- [[Deployment Pipeline|Deployment-Pipeline]] - CI/CD workflows, triggers, promotion
- [[Helm Charts|Helm-Charts]] - OpenShift deployment configuration
- [[Reverse Proxy|Reverse-Proxy-Configuration]] - where each retired rproxy function lives
- [[Rollback Procedures|Rollback-Procedures]] - Rolling back a release
- [[Eagle Public Release Lines|Eagle-Public-Release-Lines]] - When a change needs its own branch and preview URL, and how to ship it
- [[Azure Migration Strategy|Azure-Migration-Strategy]] - What runs on Azure and in what order
- [[Azure Hosting|Azure-Hosting-Cutover]] - eagle-public on Front Door
- [[Front Door Per-App Split|Front-Door-Per-App-Split]] - per-app origin groups
- [[Front Door Ban Ladder|Front-Door-Ban-Ladder]] - socket-address ban rules for document downloads
- [[Error Logging|Error-Logging]] - Application Insights, connecting a product, querying errors
- [[Eagle Search Archive|Eagle-Search-Archive]] - Frozen eagle-search estate and rollback
- [[Secrets Management|Secrets-Management]] - Key Vault, secret-sync, adding and rotating a secret

### Architecture
- [[Architecture Overview|Architecture-Overview]] - Components and request flow
- [[API Architecture|API-Architecture]] - eagle-api structure
- [[Analytics Architecture|Analytics-Architecture]] - eagle-analytics
- [[Angular Patterns|Angular-Patterns]] - Signals, loading state, RxJS, shared components
- [[Eagle Public Page Layout|Eagle-Public-Page-Layout]] - Page container, shared masthead band, breadcrumbs (react line)
- [[Eagle Public Adding A Page|Eagle-Public-Adding-A-Page]] - Steps for wiring a new page into the shared layout (react line)
- [[Extended Project Pages|Extended-Project-Pages]] - Project pages drawn from a content file: config key, tabs, blocks, validation (react line)
- [[ENGAGE–EAGLE Integration|ENGAGE-EAGLE-Integration]] - Comment period sync
- [[BCGW Project Export|BCGW-Project-Export]] - CSV of published projects that DataBC pulls
- [[Eagle Search|Eagle-Search]] - Search backend by environment
- [[Document Content Search|Document-Content-Search]] - Full-text search over document content
- [[Eagle DEMI|Eagle-DEMI]] - Central data store, Cosmos DB, AI Search
- [[Eagle DEMI Push Sweep|Eagle-DEMI-Push-Sweep]] - Sweep of failed pushes, delete tombstones
- [[Eagle DEMI Re-Push and Backfill|Eagle-DEMI-Re-Push-And-Backfill]] - Re-push from eagle-api, reverse read backfill, parity check
- [[Eagle Notify|Eagle-Notify]] - Email subscriptions, campaigns, daily digest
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
