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
    └── dev/
        ├── values-eagle-api.yaml   # Dev overrides (e.g. image tag updated by CI)
        ├── values-eagle-public.yaml
        ├── values-eagle-admin.yaml
        └── values-eao-nginx.yaml
```

---

## How It Works: The Pull Model

Instead of GitHub Actions pushing changes using `oc login` and `helm`, the deployment works as follows:

1. **Continuous Integration (CI)**:
   * GitHub Actions runs tests, linters, and Trivy scans on every merge to `develop`.
   * It builds and pushes the Docker image to a container registry (e.g., GHCR or Quay) tagged with the git short commit SHA.
   * Instead of deploying, the CI workflow commits the new image tag to the corresponding values file in `eagle-helper-pods` (e.g., `argocd/environments/dev/values-eagle-api.yaml`).
2. **Continuous Delivery (CD)**:
   * **ArgoCD** running inside the OpenShift cluster polls the `eagle-helper-pods` repository.
   * When it detects the image tag commit, it automatically pulls the chart from the app repo, applies the new tag override, and deploys it internally.

---

## Setup & Bootstrapping

EPIC uses the BC Government's cluster-wide **`gitops-shared`** ArgoCD instance (running in the `openshift-bcgov-gitops-shared` namespace). 

Because the platform team has already pre-configured rolebindings (`gitops-shared_6cdc9e-tools`, `gitops-shared_6cdc9e-test`, etc.) and granted them permission to manage resources inside our namespaces, **no manual ArgoCD operator installation is required!**

### Step 1: Verify the DevOps Service Account
GitHub Actions automation does not authenticate as an individual developer account. All GitHub Actions integration runs under the dedicated OpenShift service account:
* **Service Account**: `github-cicd` (located in the `6cdc9e-tools` namespace)
* **Cluster Role Binding**: `epic-github-cicd` (binds `github-cicd` to `Role/epic-github-deployer` in our namespaces)

### Step 2: Apply the Bootstrap App (App-of-Apps)
Deploy the bootstrap manifest directly into the `6cdc9e-tools` namespace. The platform's shared ArgoCD will instantly detect it and begin deploying all sub-components:

```bash
oc apply -f argocd/bootstrap/app-of-apps.yaml -n 6cdc9e-tools
```

---

## Image Promotion Strategy

Promotions are managed declaratively using Git commits and Pull Requests rather than running distinct GitHub Action scripts with API keys.

### Promoting to Dev (Automated)
CI automatically commits the short SHA to `argocd/environments/dev/values-[app-name].yaml`. ArgoCD detects and syncs automatically.

### Promoting to Test / Prod (Declarative PRs)
To deploy a specific version (e.g., `v2.10.42`) to Test or Prod:
1. Create a branch in `eagle-helper-pods`.
2. Update the tag in the environment override values file:
   * For Test: `argocd/environments/test/values-[app-name].yaml`
   * For Prod: `argocd/environments/prod/values-[app-name].yaml`
3. Submit a Pull Request.
4. Once merged, ArgoCD automatically pulls the change and triggers a zero-downtime rolling update in the respective namespace.
