# Deployment Pipeline

CI/CD for the OpenShift-hosted repo `eagle-api` and a summary of the Azure-hosted ones
(`eagle-public` and `eagle-admin` among them). The EPIC.track web frontend on test is published to
both OpenShift and Azure. Rollbacks: [[Rollback Procedures|Rollback-Procedures]]; chart details:
[[Helm Charts|Helm-Charts]].

## Quick reference

Test and prod deploy from a semantic version tag (`v1.2.3`). Do not create tags by hand; `Deploy
to Test` creates them.

```bash
gh workflow run "Deploy to Test" --repo bcgov/eagle-api -f version=v2.10.66
gh workflow run "Deploy to Prod" --repo bcgov/eagle-api -f version=v2.10.66
```


## Repositories

| Repository | Default branch | Deploys as | Runtime |
|---|---|---|---|
| `eagle-public` | `develop` | Azure Storage `$web` behind Front Door (below); no OpenShift artifacts | Node 24, Vitest |
| `eagle-admin` | `develop` | Azure Storage `$web/admin/` behind Front Door on test and prod (below); no OpenShift deploy, no dev app | Node 24, Karma |
| `eagle-api` | `develop` | Helm Deployment (+ MongoDB Deployment, cronjobs) | Node 24, Mocha |

## Workflows

### PR Checks (`pr.yaml`)

Trigger: pull request. Jobs: install, lint, test, build. All must pass before merge.

### Deploy to Dev (`deploy-to-dev.yaml`)

Trigger: push to the default branch, or `workflow_dispatch`.

| Job | What it does |
|---|---|
| Install / Lint / Test / Build | as PR Checks |
| Scan | Trivy on the built image; `exit-code: 1` on CRITICAL or HIGH, `ignore-unfixed: true` |
| Push | image tags `dev`, `ci-latest`, `<short sha>` in `6cdc9e-tools` |
| Deploy | `helm upgrade --install` with `values-dev.yaml`, then `oc rollout restart` |
| Smoke test (eagle-api) | `curl -k` on `/api/health`, then `yarn test:smoke` with `NODE_TLS_REJECT_UNAUTHORIZED=0` |

### Deploy to Test (`deploy-to-test.yaml`)

Trigger: `workflow_dispatch`, input `version`. Concurrency group `deploy-test`.

1. Validate `^v[0-9]+\.[0-9]+\.[0-9]+$`.
2. If the git tag is missing, create it on the default branch HEAD and a draft GitHub Release.
3. Check out the repo at the tag.
4. If image `<version>` is missing in `6cdc9e-tools`, tag it from the image of the checked-out commit (`<short sha>`). The run fails if that image is not built.
5. Tag `<version>` → `test`.
6. `helm upgrade --install` with `values-test.yaml`.
7. Smoke test (eagle-api).

Step 4 means the release image is the build of the tagged commit. If `Deploy to Dev` has not finished
for that commit, step 4 fails; wait for it to finish and re-run.

Existing tag + existing image = rollback mode: steps 2 and 4 skip.

### Deploy to Prod (`deploy-to-prod.yaml`)

Trigger: `workflow_dispatch`, input `version`. Concurrency group `deploy-prod`.

1. Validate the format and that the git tag exists (fails: "deploy to test first").
2. Check out at the tag.
3. Verify image `<version>` exists (fails otherwise).
4. Tag `<version>` → `prod`.
5. `helm upgrade --install` with `values-prod.yaml`.
6. Smoke test, then publish the draft release (`gh release edit --draft=false`).

Prod charts render no Route. `route.enabled: false` in every `values-prod.yaml`.

The OpenShift login retries 10 times; `dial tcp 142.34.194.119:6443: i/o timeout` from GitHub
runners is transient. `gh run rerun <id> --failed` fixes it.

The `eao-nginx` prod chart is retired and prod has no rproxy release. `Deploy to Prod` in `eao-nginx` runs
`helm upgrade --install`, so running it recreates the release. Do not run it.

```mermaid
flowchart LR
    subgraph Dev
        A[Build] --> B[dev]
        A --> C[ci-latest]
        A --> D[sha]
    end
    subgraph Test
        D --> E[v1.2.3]
        E --> F[test]
    end
    subgraph Prod
        E --> G[prod]
    end
```

| Tag | Created by | Mutable |
|---|---|---|
| `dev`, `ci-latest`, `<sha>` | Deploy to Dev | `dev` and `ci-latest` yes, `<sha>` no |
| `v1.2.3` | Deploy to Test | no |
| `test` | Deploy to Test | yes |
| `prod` | Deploy to Prod | yes |

## DEMI re-push after a push-shape change

After an eagle-api tag changes `api/helpers/demiPush.js`, re-push the affected kinds on that
environment. Steps: [[Eagle DEMI Re-Push and Backfill|Eagle-DEMI-Re-Push-And-Backfill#re-push-after-a-push-shape-change]].

## Azure-hosted deploys

These deploys use no image, no registry and no `oc`, except the EPIC.track web publish (below).
They sign in with OIDC federated credentials into a user-assigned identity. Staging runs in
`c4b0a8-test` (`-test` resource names), prod in `c4b0a8-prod`, and there is no Azure dev.

| Repository | Staging | Prod |
|---|---|---|
| `eagle-public` | `Deploy eagle-public to Azure staging`, dispatch with `version`; the `react` branch workflow also takes `target` (`test` or `next`) | `Deploy eagle-public to Azure production (LIVE SITE)`, dispatch with `version`, environment `azure-prod` approval, concurrency `deploy-azure-prod` |
| `eagle-demi` | `Deploy DEMI API to Azure staging` and `Deploy DEMI Frontend to Azure staging`, push to `main` (path-filtered); `Tag and draft release` cuts a tag per push | `Deploy DEMI to Azure production`, dispatch with a tag; publishes the draft after a green deploy |
| `eagle-admin` | `Deploy to Azure Test`, dispatch with `version` and `smoke`, environment `azure-test` | `Deploy to Azure Production` (`deploy-azure-prod.yaml`), dispatch with `version`, environment `azure-prod` |
| `EPIC.track` (web) | `Deploy web to Azure test`, starts after each `Deploy to Test` and mirrors image `epictrack-web:test`, environment `azure-test` | none; prod stays on OpenShift |
| `eagle-edge` | `Deploy edge`, what-if on pull request, deploy on push to `main` | `Deploy edge`, `gh workflow run deploy.yaml --ref vX.Y.Z`, environment `prod` (`v*` tags only, no reviewer gate), concurrency `deploy-prod` |
| `eagle-search` | archived; see [[Eagle Search Archive|Eagle-Search-Archive]] | frozen |

Prod users are served the Azure bundle through Front Door. See [[Azure Hosting|Azure-Hosting-Cutover]].

### EPIC.track web on Azure test

Track test serves the web frontend from OpenShift and from Azure. The OpenShift workflows are
unchanged. Dev and prod are OpenShift only.

`Deploy web to Azure test` (`bcgov/EPIC.track`, `.github/workflows/deploy-web-azure-test.yml`) starts
when `Deploy to Test` finishes and its `deployment` job succeeded. You can also run it by hand.

1. Read the digest of `epictrack-web:test` and copy the static files out of that image. Nothing is rebuilt.
2. Copy `config.js` from the test ConfigMap `epictrack-web` and set `VITE_APP_URL` to the Azure host.
3. Upload to storage account `trackwebtestvymaysch2agd` under `$web/track/`, plus a root `index.html` copy.
4. Check that `index.html` on Azure matches the OpenShift copy.

The job runs in GitHub environment `azure-test` (branch `develop` only) and signs in through OIDC as
identity `track-web-cicd-test`. The Azure side is the `track-web` entry in `sites` of eagle-edge, on
Front Door profile `eagle-edge-test`.

| Copy | Test URL |
|---|---|
| OpenShift | `https://eao-test.apps.gold.devops.gov.bc.ca/track/` |
| Azure | `https://track-web-test-h0b6g5fgeahcdedx.a02.azurefd.net/track/` |

Variables, secrets and the manual run are in the
[EPIC.track README](https://github.com/bcgov/EPIC.track#deploy).

### eagle-public release lines

eagle-public has a release line (`develop`, Angular, no dev deployment) and, when a change can't
ship behind a flag, a next line (`react`, tags `v3.0.0-beta.N`). Releasing the `develop` line,
each step a manual dispatch:

```bash
gh workflow run "Create Release Tag" --repo bcgov/eagle-public --ref develop -f version=vX.Y.Z
gh workflow run "Deploy eagle-public to Azure staging" --repo bcgov/eagle-public --ref vX.Y.Z -f version=vX.Y.Z
gh workflow run "Deploy eagle-public to Azure production (LIVE SITE)" --repo bcgov/eagle-public --ref vX.Y.Z -f version=vX.Y.Z
```

Cutting and publishing a next-line tag:

```bash
gh workflow run "Create Release Tag" --repo bcgov/eagle-public --ref react -f version=v3.0.0-beta.1
gh workflow run "Deploy eagle-public to Azure staging" --repo bcgov/eagle-public --ref v3.0.0-beta.1 -f version=v3.0.0-beta.1 -f target=next
```

See [[Eagle Public Release Lines|Eagle-Public-Release-Lines]].

### eagle-admin on Azure test and prod

Test serves eagle-admin from the storage static website `eagleadmtestvymaysch2agd`
(resource group `c4b0a8-test-rg`) behind Front Door profile `eagle-edge-test`. Prod serves it from
`eagleadmprodrhj3zycszo6j` (resource group `rg-eagle-public-prod`) behind profile `eagle-edge-prod`.
Origin and rule details: [[Front Door Per-App Split|Front-Door-Per-App-Split]].

1. Cut the tag. Run `Create Release Tag` (`release.yaml`) with `version`. It creates the tag and a
   draft release if they are missing. 

   ```bash
   gh workflow run "Create Release Tag" --repo bcgov/eagle-admin -f version=v2.5.31
   ```

2. Deploy the tag. `Deploy to Azure Test` (`deploy-azure-test.yaml`) takes the exact tag as
   `version`. `smoke` runs the checks after the upload.

   ```bash
   gh workflow run "Deploy to Azure Test" --repo bcgov/eagle-admin -f version=v2.5.31
   gh workflow run "Deploy to Azure Test" --repo bcgov/eagle-admin -f version=v2.5.31 -f smoke=false
   ```

The run has a build job and a deploy job, in environment `azure-test`. The deploy job signs in
through OIDC as identity `eagle-admin-cicd-test`. `scripts/azure-static.sh` uploads `dist/admin` to
`$web/admin/`:

| Files | `Cache-Control` |
|---|---|
| Hashed js, css, fonts | `public, max-age=31536000, immutable` |
| Other unhashed files | `no-cache` |
| html, json, `env.js` | `no-cache, no-store, must-revalidate` |

`env.js` uploads last. The build stamps it with `configEndpoint = true` and `ENVIRONMENT`. Runtime
settings still come from `/api/config`.

Prod uses `Deploy to Azure Production` (`deploy-azure-prod.yaml`). It has the same shape, runs in
environment `azure-prod` as identity `eagle-admin-cicd-prod`, and purges `/admin/*` on Front Door
after the upload. Run it with a tag verified on test. Set `smoke=false` only for a first upload
before the route points at storage.

```bash
gh workflow run deploy-azure-prod.yaml -R bcgov/eagle-admin -f version=v2.5.31
```

Roll back test or prod: [[Rollback Procedures|Rollback-Procedures]].

`eagle-admin` deploys only through `release.yaml` and the two Azure workflows.

## Environment URLs

| Environment | Public | Admin | API |
|---|---|---|---|
| Dev | https://eagle-dev.apps.silver.devops.gov.bc.ca | — | https://eagle-dev.apps.silver.devops.gov.bc.ca/api/ |
| Test | https://test.projects.eao.gov.bc.ca | https://test.projects.eao.gov.bc.ca/admin/ | https://eagle-test.apps.silver.devops.gov.bc.ca/api/ and https://test.projects.eao.gov.bc.ca/api/ |
| Prod | https://projects.eao.gov.bc.ca | https://projects.eao.gov.bc.ca/admin/ | https://projects.eao.gov.bc.ca/api/ |

## Troubleshooting

- **Trivy fails**: see [[Troubleshooting]]. To accept a finding, add a justified entry to
  `.trivyignore`.
- **Deployment not found**: `helm upgrade --install` recreates it. Secrets must exist in the
  namespace first ([[Helm Charts|Helm-Charts]]).
- **Smoke test HTTP code `000`**: runner cannot validate the cluster's private CA. Workflows use
  `curl -k` and `NODE_TLS_REJECT_UNAUTHORIZED=0` for this reason.

## Related

- [[Helm Charts|Helm-Charts]]
- [[Rollback Procedures|Rollback-Procedures]]
- [[Architecture Overview|Architecture-Overview]]
