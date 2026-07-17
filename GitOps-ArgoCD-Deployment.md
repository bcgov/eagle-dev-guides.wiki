# GitOps & ArgoCD Deployment Guide

This document describes how the EPIC platform uses **GitOps** and **ArgoCD (Red Hat OpenShift GitOps)** for deployments in OpenShift Silver.

This replaces the traditional push-based deployment model, eliminating network connection timeouts (`i/o timeout` on port `6443`) from public GitHub-hosted runners and avoiding the security risks of self-hosted runners.

---

## Configuration Location

All ArgoCD manifests, environment value overrides, and bootstrapping configurations are stored centrally in the **`eagle-helper-pods`** repository under the `argocd/` directory.

### Repository Layout
```
eagle-helper-pods/argocd/
├── bootstrap/
│   └── app-of-apps.yaml            # Bootstrap Application (Application-of-Applications)
├── apps/
│   ├── eagle-api.yaml              # ArgoCD App definition for eagle-api
│   ├── eagle-public.yaml           # ArgoCD App definition for eagle-public
│   ├── eagle-admin.yaml            # ArgoCD App definition for eagle-admin
│   └── eao-nginx.yaml              # ArgoCD App definition for eao-nginx
└── environments/
    ├── dev/
    │   ├── values-eagle-api.yaml   # Dev overrides (e.g. image tag updated by CI)
    │   ├── values-eagle-public.yaml
    │   ├── values-eagle-admin.yaml
    │   └── values-eao-nginx.yaml
    ├── test/
    │   └── values-eagle-api.yaml   # Test environment overrides
    └── prod/
        └── values-eagle-api.yaml   # Prod environment overrides
```

---

## How It Works: The Pull Model

Instead of GitHub Actions pushing changes using `oc login` and `helm`, the deployment works as follows:

```mermaid
sequenceDiagram
    participant Dev as Developer
    participant GHA as GitHub Actions
    participant Registry as OpenShift Registry
    participant GitOpsRepo as eagle-helper-pods (Git)
    participant ArgoCD as ArgoCD Operator (Cluster)
    participant OpenShift as OpenShift Pods

    Dev->>GHA: Git Push (develop branch)
    activate GHA
    GHA->>GHA: Run Unit Tests & Security Scans
    GHA->>Registry: Build & Push Image (tagged: short-SHA)
    GHA->>GitOpsRepo: Update image.tag in values-eagle-api.yaml (using GITOPS_DEPLOY_KEY)
    deactivate GHA

    ArgoCD->>GitOpsRepo: Poll repository changes (every 3 min)
    GitOpsRepo-->>ArgoCD: Return new image tag override (short-SHA)
    ArgoCD->>OpenShift: Update Deployment Manifest (Injects VERSION env var)
    OpenShift->>OpenShift: Rolling restart to boot new container version
    
    activate GHA
    GHA->>OpenShift: Active Version Verification (Polls /api/health)
    OpenShift-->>GHA: Return JSON (version matches short-SHA)
    GHA-->>Dev: Pipeline turns Green (Succeeded!)
    deactivate GHA
```

1. **Continuous Integration (CI)**:
   * GitHub Actions runs tests, linters, and Trivy scans on every merge to `develop`.
   * It builds and pushes the Docker image to the internal OpenShift registry using standard port `443` and the non-personal `github-cicd` service account token.
   * Instead of deploying directly, the CI workflow commits the new image tag to the corresponding values file in `eagle-helper-pods` (e.g., `argocd/environments/dev/values-eagle-api.yaml`) using the secure, repository-scoped **`GITOPS_DEPLOY_KEY` SSH Deploy Key**.
2. **Continuous Delivery (CD)**:
   * **ArgoCD** running inside the OpenShift cluster polls the `eagle-helper-pods` repository.
   * When it detects the image tag commit, it pulls the Helm chart, applies the new tag override, and updates the `Deployment` configuration in the cluster.
   * OpenShift performs a zero-downtime rolling update.

---

## Active Version Verification (AVV)

To prevent the common GitOps pitfall where a pipeline reports success while the cluster rollout is actually failing or stuck, we have implemented **Active Version Verification (AVV)**:

* **Endpoint Mapping**: The `/api/health` endpoint in `app.js` returns a JSON object containing the running version:
  ```json
  {
    "status": "ok",
    "version": "1cc2246"
  }
  ```
* **Helm Manifest Integration**: The `VERSION` environment variable is dynamically injected into the container spec in `/templates/deployment.yaml` using `.Values.image.tag`.
* **GHA Smoke Test Polling**: The `Smoke Test Dev` job on GitHub Actions queries `/api/health`, parses the response using `jq`, and asserts that the returned version matches the exact git short-SHA of the current build.
* **Failure Guard**: If the API returns a mismatch (e.g. old code version or `unknown`) or times out, the pipeline **automatically fails**, ensuring full transparency and preventing silent synchronization issues.

---

## Setup & Bootstrapping

EPIC uses the BC Government's cluster-wide **`gitops-shared`** ArgoCD instance (running in the `openshift-bcgov-gitops-shared` namespace). 

### Step 1: Pre-requisites (Platform Team Request)
Before bootstrapping the application, you must request that the DevOps Platform Team provision an AppProject for your team:
* **AppProject Name**: `6cdc9e` (matches the license plate prefix)
* **Namespace Privileges**: Grant rolebindings permitting the shared operator to manage resources inside `6cdc9e-tools`, `6cdc9e-dev`, `6cdc9e-test`, and `6cdc9e-prod`.

### Step 2: Apply the Bootstrap App (App-of-Apps)
Deploy the bootstrap manifest directly into the `6cdc9e-tools` namespace. The platform's shared ArgoCD will instantly detect it and begin deploying all sub-components:

```bash
oc apply -f argocd/bootstrap/app-of-apps.yaml -n 6cdc9e-tools
```

---

## Image Promotion Strategy

Promotions are managed declaratively using Git commits and Pull Requests rather than running distinct push-based deployment scripts with sensitive credentials.

### Promoting to Dev (Automated)
The Dev pipeline automatically updates the tag override file `argocd/environments/dev/values-[app-name].yaml`. ArgoCD detects and syncs the changes automatically.

### Promoting to Test / Prod (Declarative PRs)
To promote a verified release (e.g., `v2.10.42`) to Test or Prod:

1. Create a branch in `eagle-helper-pods`.
2. Update the tag in the environment override values file:
   * For Test: `argocd/environments/test/values-[app-name].yaml`
   * For Prod: `argocd/environments/prod/values-[app-name].yaml`
3. Submit a Pull Request.
4. Once reviewed and merged, ArgoCD automatically triggers a zero-downtime rolling update in the target namespace.
