# Deployment Pipeline

This document describes the CI/CD pipeline used by Eagle applications for building, testing, and deploying to OpenShift.

## Quick Reference

**Deploy to Test/Prod requires semantic version tag** (`v1.2.3` format):

```bash
# Check existing tags
git ls-remote --tags origin | grep -E 'v[0-9]+\.[0-9]+\.[0-9]+$' | tail -3

# Deploy to test (workflow creates Git tag and GitHub release automatically)
gh workflow run "Deploy to Test" --repo bcgov/eagle-api -f version=v2.1.1

# Deploy to prod (same version)
gh workflow run "Deploy to Prod" --repo bcgov/eagle-api -f version=v2.1.1
```

**IMPORTANT**: Do NOT create Git tags manually. The "Deploy to Test" workflow creates them automatically if they don't exist.

## Repository Deployment Differences

All Eagle repositories now use a consistent deployment pattern:

| Repository | Deployment Type | Managed By | Workflow Pattern |
|------------|----------------|------------|------------------|
| **eagle-public** | Deployment | Helm | Build → Scan → Push → Helm upgrade |
| **eagle-admin** | Deployment | Helm | Build → Scan → Push → Helm upgrade |
| **eagle-api** | Deployment | Helm | Build → Scan → Push → Helm upgrade |
| **eao-nginx (rproxy)** | Deployment | Helm | Build → Scan → Push → Helm upgrade |

**Note**: eagle-api (Feb 2026) and eao-nginx (Feb 2026) were migrated from DeploymentConfig + S2I builds to the modern Helm + Dockerfile pattern.

### Repository-Specific Details

**eagle-api**:
- **Node Version**: Node 24 (eagle-public also uses Node 24)
- **Test Framework**: Mocha (eagle-public uses Vitest, eagle-admin uses Karma)
- **Dependencies**: Modern packages - axios ^1.8.2, bcryptjs, jwks-rsa ^3.2.2, sharp ~0.33.5

**eao-nginx (rproxy)**:
- **Base Image**: nginx:1.27-alpine (routes to eagle-public, eagle-admin, eagle-api, penguin-analytics)
- See [eao-nginx README](https://github.com/bcgov/eao-nginx) for configuration details

## Pipeline Overview (eagle-public / eagle-admin / eagle-api)

```mermaid
flowchart TD
    subgraph PR["Pull Request Phase"]
        A[Push to feature branch] --> B[PR Checks Workflow]
        B --> C{Lint}
        B --> D{Test}
        B --> E{Build}
        C & D & E -->|All Pass| F[Ready for Review]
    end
    
    subgraph Dev["Deploy to Dev"]
        G[Merge to develop] --> H[Install Dependencies]
        H --> I[Lint + Test + Build]
        I --> J[🔒 Trivy Security Scan]
        J -->|CRITICAL/HIGH found| X[❌ Deployment Blocked]
        J -->|Clean| K[Push to Registry]
        K --> L[Helm Deploy to Dev]
        L --> M[Tag: dev, ci-latest, SHA]
    end
    
    subgraph Test["Deploy to Test"]
        N[Manual Trigger] --> O[Input Version: v1.2.3]
        O --> P{Git Tag Exists?}
        P -->|No| Q[Create Git Tag]
        Q --> R[Create GitHub Release]
        R --> S[Tag ci-latest → v1.2.3]
        P -->|Yes| T[Verify Image Exists]
        S --> U[Tag v1.2.3 → test]
        T --> U
        U --> V[Helm Upgrade]
    end
    
    subgraph Prod["Deploy to Prod"]
        W[Manual Trigger] --> Y[Input Version: v1.2.3]
        Y --> Z[Verify Git Tag Exists]
        Z --> AA[Verify Image Tag Exists]
        AA --> AB[Tag v1.2.3 → prod]
        AB --> AC[Rollout Restart]
    end
    
    F -.->|Merge| G
    M -.->|Manual| N
    V -.->|Manual| W
```

## Workflow Details

### 1. PR Checks (`pr.yaml`)

**Trigger**: Pull request to `develop` branch

| Job | Purpose | Node Version |
|-----|---------|--------------|
| Install | Cache dependencies | 24.x (eagle-public), 22.x (eagle-admin/api) |
| Lint | ESLint code quality | 24.x (eagle-public), 22.x (eagle-admin/api) |
| Test | Unit tests: Vitest (eagle-public), Karma (eagle-admin), Mocha (eagle-api) | 24.x (eagle-public), 22.x (eagle-admin/api) |
| Build | Production build | 24.x (eagle-public), 22.x (eagle-admin/api) |

All jobs must pass before merge is allowed.

### 2. Deploy to Dev (`deploy-to-dev.yaml`)

**Trigger**: Push to `develop` branch (or manual dispatch)

```mermaid
flowchart LR
    subgraph Jobs
        Install --> Lint & Test & Build
        Lint & Test & Build --> Scan
        Scan --> Push
        Push --> Deploy
    end
```

| Job | Description |
|-----|-------------|
| **Install** | Install and cache yarn dependencies |
| **Lint** | Run ESLint |
| **Test** | Run unit tests |
| **Build** | Build production bundle |
| **Scan** | 🔒 Trivy vulnerability scan (blocks on CRITICAL/HIGH) |
| **Push** | Push image with tags: `dev`, `ci-latest`, `{SHA}` |
| **Deploy** | Helm upgrade to dev namespace + tag images in ImageStream |

#### Security Scanning

The Trivy scan step blocks deployment if CRITICAL or HIGH severity vulnerabilities are found:

```yaml
- name: Run Trivy vulnerability scanner
  uses: aquasecurity/trivy-action@master
  with:
    image-ref: ${{ env.IMAGE_NAME }}:${{ steps.short-sha.outputs.SHA }}
    exit-code: '1'
    ignore-unfixed: true
    severity: 'CRITICAL,HIGH'
```

#### GitHub Container Registry (GHCR) Integration

Modernized repos (such as `eagle-api`, `eagle-public`, `eagle-admin`, and `eao-nginx`) leverage GitHub Container Registry (`ghcr.io`) for secure container package storage and background pull import inside OpenShift:

1. **GitHub Runner Compilation**: The GHA workflow builds and scans the container image inside the GitHub Actions runner.
2. **Registry Login**: It authenticates with `ghcr.io` using the highly privileged Personal Access Token `secrets.GH_CR_TOKEN` (replacing the default `secrets.GITHUB_TOKEN` which lacks cross-repository write access).
3. **Push to GHCR**: It pushes the image with tags `dev`, `ci-latest`, and `{SHA}` to GHCR.
4. **Scheduled OpenShift Import**: Inside the `6cdc9e-tools` namespace, the local OpenShift `ImageStream` tracks the remote GHCR repository dynamically using the `--scheduled` controller option for both `dev` and `ci-latest` tags:
   ```bash
   oc tag ghcr.io/${{ github.repository }}:dev ${IMAGE_NAME}:dev --reference-policy=local --scheduled
   oc tag ghcr.io/${{ github.repository }}:ci-latest ${IMAGE_NAME}:ci-latest --reference-policy=local --scheduled
   ```
   Setting both tags to track GHCR with the `--scheduled` flag is CRITICAL to ensure that background OpenShift controllers keep local ImageStreamTags synchronized, preventing test deployments (which tag from `ci-latest`) from deploying stale images.
5. **Authentication Handling (Public vs. Private Repos)**:
   - **Public Packages (`eagle-public`, `eagle-admin`, `eao-nginx`)**: OpenShift automatically imports and synchronizes layers without exposing secrets.
   - **Private Packages (`eagle-api`)**: Because `eagle-api` is private, background imports require pull credentials. The "Deploy to Dev" workflow automatically creates a pull secret named `ghcr-pull-secret` in the `6cdc9e-tools` namespace and links it to the `builder` and `default` service accounts:
     ```bash
     oc create secret docker-registry ghcr-pull-secret ...
     oc secrets link builder ghcr-pull-secret --for=pull
     oc secrets link default ghcr-pull-secret --for=pull
     ```
     This allows OpenShift's background controller to safely and automatically authenticate and pull private images without manual overhead.

#### Synchronous GHA ImageStream Import Verification (Failure Visibility)

To prevent the GHA pipeline from falsely reporting "success" while OpenShift's background image-importer fails asynchronously (such as due to private package authorization issues), the workflows implement synchronous verification:

1. **Explicit Import Trigger**: Workflows run `oc import-image` immediately after tagging to force OpenShift background controllers to start processing the image pull.
2. **Verification Loop**: The GHA workflow executes a validation loop (up to 120 seconds, checking every 5 seconds) querying the `ImageStreamTag` JSON structure:
   - It extracts the `conditions` status for the `ImportSuccess` condition.
   - If the status is `True`, the pipeline proceeds to deployment.
   - If the status is `False` and contains a non-empty error message (such as `unauthorized`, `not found`, or `failed`), the GHA pipeline immediately fails the run and prints the error message in the logs.
   - This verification check is implemented in **Dev (import validation)**, **Test (validation of version/ci-latest tags)**, and **Prod (validation of version tag before deployment)** across all key services to guarantee absolute pipeline determinism.

### 3. Deploy to Test (`deploy-to-test.yaml`)

**Trigger**: Manual workflow dispatch with version input

**Input Required**:
- `version`: Semantic version tag (e.g., `v1.2.3`)

#### Workflow Logic

```mermaid
flowchart TD
    A[Input: v1.2.3] --> B{Validate Format}
    B -->|Invalid| X[❌ Error: Must be v#.#.#]
    B -->|Valid| C{Check if Tag Exists}
    C -->|New Version| D[Create Git Tag]
    D --> E[Create GitHub Release]
    E --> F[Tag ci-latest → v1.2.3]
    C -->|Existing Version| G[Verify Image Exists]
    G -->|Not Found| Y[❌ Error: Image missing]
    G -->|Found| H[Rollback Mode]
    F --> I[Tag v1.2.3 → test]
    H --> I
    I --> J[Helm Upgrade to Test]
```

**New Deployment Flow**:
1. Validates version format (`v1.2.3`)
2. Creates Git tag on current `develop` HEAD
3. Creates GitHub Release with auto-generated notes
4. Tags `ci-latest` image as `v1.2.3`
5. Tags `v1.2.3` as `test`
6. Installs Helm
7. Runs `helm upgrade --install` with `values-test.yaml`
8. Updates deployment configuration and pulls new image

**Rollback Flow** (existing version):
1. Validates version format
2. Detects tag already exists
3. Verifies image tag exists in registry
4. Tags existing `v1.2.3` as `test`
5. Installs Helm
6. Runs `helm upgrade --install` to ensure correct configuration
7. Deploys existing version

**Why Helm in Test Workflow?**

Unlike dev (which runs Helm on every merge), test deployments are infrequent. Using Helm ensures:
- **Reproducibility**: Deployment can be fully recreated if deleted
- **Configuration Consistency**: Environment-specific values always applied
- **Self-healing**: Corrects any manual configuration drift

This is especially important for eagle-api which has complex secret references that differ between environments.

### 4. Deploy to Prod (`deploy-to-prod.yaml`)

**Trigger**: Manual workflow dispatch with version input

**Input Required**:
- `version`: Semantic version tag (e.g., `v1.2.3`)

#### Requirements
- Git tag must exist (created during test deployment)
- Image tag must exist in registry

```mermaid
flowchart TD
    A[Input: v1.2.3] --> B{Validate Format}
    B -->|Invalid| X[❌ Error]
    B -->|Valid| C{Git Tag Exists?}
    C -->|No| Y[❌ Error: Deploy to test first]
    C -->|Yes| D{Image Tag Exists?}
    D -->|No| Z[❌ Error: Image not found]
    D -->|Yes| E[Tag v1.2.3 → prod]
    E --> F[Rollout Restart]
```

## Image Tagging Strategy

```mermaid
flowchart LR
    subgraph "Dev Deploy"
        A[Build] --> B[dev]
        A --> C[ci-latest]
        A --> D[abc1234]
    end
    
    subgraph "Test Deploy"
        C --> E[v1.2.3]
        E --> F[test]
    end
    
    subgraph "Prod Deploy"
        E --> G[prod]
    end
```

| Tag | When Created | Mutable | Purpose |
|-----|--------------|---------|---------|
| `dev` | Every dev deploy | Yes | Latest dev build |
| `ci-latest` | Every dev deploy | Yes | Promotion candidate |
| `{SHA}` | Every dev deploy | No | Audit trail |
| `v1.2.3` | Test deploy (new) | No | Release version |
| `test` | Every test deploy | Yes | Current test image |
| `prod` | Every prod deploy | Yes | Current prod image |

## Environment URLs

| Environment | Public | Admin | API |
|-------------|--------|-------|-----|
| **Dev** | [eagle-dev.apps.silver...](https://eagle-dev.apps.silver.devops.gov.bc.ca) | [/admin/](https://eagle-dev.apps.silver.devops.gov.bc.ca/admin/) | [/api/](https://eagle-dev.apps.silver.devops.gov.bc.ca/api/) |
| **Test** | [eagle-test.apps.silver...](https://eagle-test.apps.silver.devops.gov.bc.ca) | [/admin/](https://eagle-test.apps.silver.devops.gov.bc.ca/admin/) | [/api/](https://eagle-test.apps.silver.devops.gov.bc.ca/api/) |
| **Prod** | [projects.eao.gov.bc.ca](https://projects.eao.gov.bc.ca) | [/admin/](https://projects.eao.gov.bc.ca/admin/) | [/api/](https://projects.eao.gov.bc.ca/api/) |

## Running Workflows

### Deploy to Dev
Automatic on merge to `develop`, or manual:
1. Go to **Actions** → **Deploy to Dev**
2. Click **Run workflow**
3. Select branch (usually `develop`)

### Deploy to Test
1. Go to **Actions** → **Deploy to Test**
2. Click **Run workflow**
3. Enter version (e.g., `v1.2.3`)
4. Click **Run workflow**

### Deploy to Prod
1. Go to **Actions** → **Deploy to Prod**
2. Click **Run workflow**
3. Enter same version deployed to test (e.g., `v1.2.3`)
4. Click **Run workflow**

## Troubleshooting

### Trivy Scan Failing
The build is blocked due to security vulnerabilities. Options:
1. Update base image or dependencies to patch vulnerabilities
2. Add `apk upgrade --no-cache` in Dockerfile to get latest patches
3. Review vulnerabilities - if false positives, update `.trivyignore`

### Deploy Failing - Deployment Not Found
Test workflows now use `helm upgrade --install` which will automatically create the deployment if it doesn't exist. This ensures reproducibility - if the deployment is accidentally deleted, the next workflow run will recreate it with the correct configuration.

For first-time setup:
1. Ensure required secrets exist in the namespace (see [[Helm Charts|Helm-Charts]])
2. Run the deploy-to-test workflow with a version tag
3. Helm will create all resources (Deployment, Service, Route, ConfigMap, PVC)

### Version Tag Already Exists
This is normal for rollbacks. The workflow will:
1. Skip release creation
2. Verify the image tag exists
3. Deploy the existing version

### Smoke Test Job Fails (API returned 000)
If the runner logs connection timeouts or SSL handshake errors (HTTP code `000`), it is due to untrusted private CA certificates used in the non-production cluster routes.
* **Readiness Check**: The workflows use `curl -k` (insecure) to query `/api/health` without validation.
* **Mocha Smoke Tests**: Runs with `NODE_TLS_REJECT_UNAUTHORIZED: '0'` env variable set to ignore certificate rejection.

## Related Documentation

- [[Helm Charts|Helm-Charts]] - Kubernetes deployment configuration
- [[Rollback Procedures|Rollback-Procedures]] - Step-by-step rollback guide
- [[Architecture Overview|Architecture-Overview]] - System architecture
