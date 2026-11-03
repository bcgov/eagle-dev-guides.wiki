# Eagle Documentation

Central documentation for the Eagle (EPIC) repositories. Eagle is the Environmental Assessment Office's (EAO) public system for publishing environmental assessment information in British Columbia.

## Architecture

See [[Architecture Overview|Architecture-Overview]] for the components, the request flow and the diagram. Repository links are in the sidebar.

## Environments

| Environment | Public | Admin |
|-------------|--------|-------|
| Dev | [eagle-dev.apps.silver.devops.gov.bc.ca](https://eagle-dev.apps.silver.devops.gov.bc.ca) | - |
| Test | [test.projects.eao.gov.bc.ca](https://test.projects.eao.gov.bc.ca) | [/admin/](https://test.projects.eao.gov.bc.ca/admin/) |
| Prod | [projects.eao.gov.bc.ca](https://projects.eao.gov.bc.ca) | [/admin/](https://projects.eao.gov.bc.ca/admin/) |

## Documentation

### Operations
- [[Deployment Pipeline|Deployment-Pipeline]] - CI/CD workflows, triggers, promotion
- [[Helm Charts|Helm-Charts]] - OpenShift deployment configuration
- [[Reverse Proxy|Reverse-Proxy-Configuration]] - where each retired rproxy function lives
- [[Rollback Procedures|Rollback-Procedures]] - Rolling back a release
- [[Eagle Public Release Lines|Eagle-Public-Release-Lines]] - When a change needs its own branch and preview URL, and how to ship it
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
- [[Extended Project Pages|Extended-Project-Pages]] - Project pages drawn from a content file: config key, tabs, blocks, validation (react line)
- [[ENGAGE–EAGLE Integration|ENGAGE-EAGLE-Integration]] - Comment period sync
- [[BCGW Project Export|BCGW-Project-Export]] - CSV of published projects that DataBC pulls
- [[Eagle Search|Eagle-Search]] - Search backend by environment
- [[Eagle DEMI|Eagle-DEMI]] - Central data store, Cosmos DB, AI Search
- [[Eagle DEMI Push Sweep|Eagle-DEMI-Push-Sweep]] - Sweep of failed pushes, delete tombstones
- [[Eagle DEMI Re-Push and Backfill|Eagle-DEMI-Re-Push-And-Backfill]] - Re-push from eagle-api, reverse read backfill, parity check
- [[Eagle Notify|Eagle-Notify]] - Email subscriptions, campaigns, daily digest
- [[Project Data Models|Project-Data-Models]] - Track, Eagle and DEMI project schemas
- [[Async Jobs API|Async-Jobs]] - Background jobs

### Configuration
- [[Configuration Management|Configuration-Management]] - `/api/config` and environment settings
- [[Keycloak Configuration|Keycloak-Configuration]] - Authentication
- [[Local Development|Local-Development]] - Development environment setup
- [[Frontend Environment Targets|Frontend-Environment-Targets]] - Which hosts the dev servers proxy to, set in `.env.local`

### Help
- [[Troubleshooting]] - Symptoms, causes, fixes

## Quick Links

- OpenShift console: [console.apps.silver.devops.gov.bc.ca](https://console.apps.silver.devops.gov.bc.ca)
- Namespaces: `6cdc9e-dev` / `6cdc9e-test` / `6cdc9e-prod` / `6cdc9e-tools`
- Image registry: `image-registry.apps.silver.devops.gov.bc.ca`
- Deployed versions: read from the `Deploy to Prod` workflow runs in each repo
