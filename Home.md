# Eagle Documentation

Welcome to the Eagle (EPIC) documentation wiki. This is the central documentation hub for all Eagle repositories.

## 🦅 What is Eagle?

Eagle is the Environmental Assessment Office's (EAO) **EPIC** system - a public-facing application for managing and publishing environmental assessment information in British Columbia.

## 📦 Repositories

| Repository | Description | Links |
|------------|-------------|-------|
| [eagle-public](https://github.com/bcgov/eagle-public) | Public-facing Angular application | [Dev](https://eagle-dev.apps.silver.devops.gov.bc.ca) · [Test](https://eagle-test.apps.silver.devops.gov.bc.ca) · [Prod](https://projects.eao.gov.bc.ca) |
| [eagle-admin](https://github.com/bcgov/eagle-admin) | Admin Angular application | [Dev](https://eagle-dev.apps.silver.devops.gov.bc.ca/admin/) · [Test](https://eagle-test.apps.silver.devops.gov.bc.ca/admin/) · [Prod](https://projects.eao.gov.bc.ca/admin/) |
| [eagle-api](https://github.com/bcgov/eagle-api) | Node.js REST API backend | [Dev](https://eagle-dev.apps.silver.devops.gov.bc.ca/api/) · [Test](https://eagle-test.apps.silver.devops.gov.bc.ca/api/) · [Prod](https://projects.eao.gov.bc.ca/api/) |
| [eagle-helper-pods](https://github.com/bcgov/eagle-helper-pods) | OpenShift helper scripts and tools | - |
| [eao-nginx](https://github.com/bcgov/eao-nginx) | Reverse proxy (rproxy) configuration | - |
| [penguin-analytics](https://github.com/bcgov/penguin-analytics) | Analytics service with Metabase | - |

## 🏗️ System Architecture

```mermaid
flowchart TB
    subgraph Internet
        User[👤 User]
    end
    
    subgraph OpenShift["OpenShift Cluster"]
        subgraph Routes["Routes"]
            Route[projects.eao.gov.bc.ca<br/>eagle-*.apps.silver...]
        end
        
        subgraph Services["Application Services"]
            RProxy[eao-nginx<br/>Reverse Proxy]
            Public[eagle-public<br/>Angular SPA]
            Admin[eagle-admin<br/>Angular SPA]
            API[eagle-api<br/>Node.js API]
        end
        
        subgraph Data["Data Layer"]
            MongoDB[(MongoDB)]
            Analytics[penguin-analytics]
            Metabase[Metabase]
        end
    end
    
    User --> Route
    Route --> RProxy
    RProxy -->|"/"| Public
    RProxy -->|"/admin/"| Admin
    RProxy -->|"/api/"| API
    Public -.->|"GET /api/public/config"| API
    Admin -.->|"GET /api/config"| API
    API --> MongoDB
    Analytics --> MongoDB
    Analytics --> Metabase
```

## 📚 Documentation

### Operations & Deployment
- [[Deployment Pipeline|Deployment-Pipeline]] - CI/CD workflow, triggers, and promotion process
- [[Helm Charts|Helm-Charts]] - Kubernetes deployment configuration
- [[Rollback Procedures|Rollback-Procedures]] - How to rollback to previous versions

### Architecture & Development
- [[Architecture Overview|Architecture-Overview]] - System components and request flow
- [[Local Development|Local-Development]] - Setting up your development environment

### Troubleshooting
- [[Troubleshooting]] - Common issues and solutions

## 🔧 Quick Links

- **OpenShift Console**: [console.apps.silver.devops.gov.bc.ca](https://console.apps.silver.devops.gov.bc.ca)
- **Namespace**: `6cdc9e-dev` / `6cdc9e-test` / `6cdc9e-prod` / `6cdc9e-tools`
- **Image Registry**: `image-registry.apps.silver.devops.gov.bc.ca`

## 🤝 Contributing

1. Fork the repository you want to contribute to
2. Create a feature branch from `develop`
3. Make your changes and ensure tests pass
4. Submit a pull request

For documentation updates, edit this wiki directly or submit changes to the [eagle-dev-guides](https://github.com/bcgov/eagle-dev-guides) repository.

## 📞 Support

- **Team Channel**: Rocket.Chat `#falcon-general`
- **Code Owners**: @tom0827, @Ckoelewyn, @tolkamps1, @danieltruong
