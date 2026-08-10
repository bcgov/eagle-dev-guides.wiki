# Eagle Documentation

Welcome to the Eagle (EPIC) documentation wiki. This is the central documentation hub for all Eagle repositories.

## What is Eagle?

Eagle is the Environmental Assessment Office's (EAO) **EPIC** system - a public-facing application for managing and publishing environmental assessment information in British Columbia.

## Repositories

| Repository | Description | Links |
|------------|-------------|-------|
| [eagle-public](https://github.com/bcgov/eagle-public) | Public-facing Angular application | [Dev](https://eagle-dev.apps.silver.devops.gov.bc.ca) · [Test](https://eagle-test.apps.silver.devops.gov.bc.ca) · [Prod](https://projects.eao.gov.bc.ca) |
| [eagle-admin](https://github.com/bcgov/eagle-admin) | Admin Angular application | [Dev](https://eagle-dev.apps.silver.devops.gov.bc.ca/admin/) · [Test](https://eagle-test.apps.silver.devops.gov.bc.ca/admin/) · [Prod](https://projects.eao.gov.bc.ca/admin/) |
| [eagle-api](https://github.com/bcgov/eagle-api) | Node.js REST API backend | [Dev](https://eagle-dev.apps.silver.devops.gov.bc.ca/api/) · [Test](https://eagle-test.apps.silver.devops.gov.bc.ca/api/) · [Prod](https://projects.eao.gov.bc.ca/api/) |
| [eagle-helper-pods](https://github.com/bcgov/eagle-helper-pods) | OpenShift helper scripts and tools | - |
| [eao-nginx](https://github.com/bcgov/eao-nginx) | Reverse proxy (rproxy) configuration | - |
| [penguin-analytics](https://github.com/bcgov/penguin-analytics) | Analytics service with Metabase | - |

## System Architecture

```mermaid
flowchart LR
    User["👤 User"] --> Route["🌐 Route"]
    Route --> RProxy["eao-nginx"]
    
    RProxy -->|"/"|Public["eagle-public"]
    RProxy -->|"/admin/"|Admin["eagle-admin"]
    RProxy -->|"/api/"|API["eagle-api"]
    RProxy -->|"/analytics"|Analytics["penguin-analytics"]
    
    API --> MongoDB[("MongoDB")]
    Analytics --> TimescaleDB[("TimescaleDB")]
```

> **See [[Architecture Overview|Architecture-Overview]]** for the complete system diagram including authentication, data flows, and deployment details.

## Documentation

### Operations & Deployment
- [[Deployment Pipeline|Deployment-Pipeline]] - CI/CD workflow, triggers, and promotion process
- [[Helm Charts|Helm-Charts]] - Kubernetes deployment configuration
- [[Rollback Procedures|Rollback-Procedures]] - How to rollback to previous versions

### Architecture & Development
- [[Architecture Overview|Architecture-Overview]] - System components and request flow
- [[Angular Patterns|Angular-Patterns]] - Signals, loading state, RxJS, reused components
- [[Project Data Models|Project-Data-Models]] - Track, Eagle and DEMI project schemas
- [[Eagle Search|Eagle-Search]] - Azure AI Search backend, replaces Typesense, adds content search
- [[Local Development|Local-Development]] - Setting up your development environment

### Troubleshooting
- [[Troubleshooting]] - Common issues and solutions

## Quick Links

- **OpenShift Console**: [console.apps.silver.devops.gov.bc.ca](https://console.apps.silver.devops.gov.bc.ca)
- **Namespace**: `6cdc9e-dev` / `6cdc9e-test` / `6cdc9e-prod` / `6cdc9e-tools`
- **Image Registry**: `image-registry.apps.silver.devops.gov.bc.ca`

## Stable Production Versions

As of current deployment:
- `eagle-api`: v2.10.42
- `eao-nginx`: v2.7.8
- `eagle-admin`: v2.5.7
