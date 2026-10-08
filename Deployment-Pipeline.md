# Deployment Pipeline

CI/CD for the OpenShift-hosted repo `eagle-api`, the retired `eao-nginx` (rproxy), and
a summary of the Azure-hosted repos (`eagle-public`, `eagle-admin`). Rollbacks: [[Rollback Procedures|Rollback-Procedures]]. Chart
details: [[Helm Charts|Helm-Charts]].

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
| `eao-nginx` (rproxy) | `master` | Helm Deployment, pinned to 0 replicas on `master` (retired) | nginx 1.27-alpine |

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

Prod charts render no Route. `route.enabled: false` in every `values-prod.yaml`; `prod-external`
(`projects.eao.gov.bc.ca`, Entrust certificate) and `Route/eagle-api` exist outside Helm. Turning
`route.enabled` on in prod makes `helm upgrade` fail with `invalid ownership metadata`.

The OpenShift login retries 10 times; `dial tcp 142.34.194.119:6443: i/o timeout` from GitHub
runners is transient. `gh run rerun <id> --failed` fixes it. In eao-nginx the `Tag Image for Prod`
job runs before the deploy job and `deploy/rproxy` has an image trigger on `rproxy:prod`, so a
failed deploy job can still have rolled the image.

The `eao-nginx` prod chart is retired. `helm/rproxy/values-prod.yaml` on `master` has `replicaCount: 0`.
Tags `v2.7.38`, `v2.7.39` and `v2.7.40` still have `replicaCount: 2`. `Deploy to Prod` checks out the
tag it is given, so running it for an existing tag scales prod rproxy back up. Do not run it.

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

`eagle-api` pushes every write to DEMI (Cosmos) through `api/helpers/demiPush.js`. If a release
changes the shape of what that helper sends — a new resolved field, a renamed field, a new kind —
documents already stored in DEMI keep the old shape until re-pushed. DEMI's AI Search data source
reads the new field path, so old documents show as empty on the public site until they are
re-pushed.

A migration that changes a mirrored record needs a re-push too. Its `DEMI:` note rule is in
eagle-api `migrations/README.md`; see [[Eagle push contract|Eagle-DEMI]].

After deploying an eagle-api tag that changes `demiPush.js`, re-push the affected kinds on that
environment. Kinds: `project`, `document`, `commentPeriod`, `comment`, `organization`,
`projectNotification`.

> **Warning: every push sends Eagle's `read`.** Each kind, not only projects, rebuilds the row's
> access from Eagle's `read`, and a project push also re-cascades its documents. A narrowed or
> taken-down project or document keeps its DEMI level through a push (`levelHeldAt`). Other kinds
> do not. Every live run takes an `--ids-file`, and the script refuses a live project run without
> one.

`recentActivity` is not re-pushed on prod: DEMI's 7-day notify window (#448) is not deployed there,
so a pushed Update emails subscribers for every published, unclaimed update. Skip this kind on
prod. See eagle-api `migrations/README.md`.

Run from the eagle-api pod of the environment. `LOG_LEVEL=info` is required in prod: prod pods run
`LOG_LEVEL=error`, and the script prints nothing at that level.

1. Build the id files, one per run below. `--ids-file` takes 24-character Mongo ids, separated by
   newlines, spaces, or commas.
   The project file holds only the projects that need the changed shape. From every file, projects
   and children alike, remove:
   - ids of kinds other than `project` and `document` with a `record.takedown` or `record.narrow`
     row in the DEMI audit log;
   - ids that are both a hidden notification in DEMI and a Track project id;
   - documents and comments whose parent is a project notification: DEMI does not limit a
     notification's children to what the notification allows.
2. Dry run each command below with the same kinds and `--ids-file`, without `--live`. It prints the
   count and sends nothing:
   ```
   LOG_LEVEL=info node scripts/demi-repush.js --kind project --concurrency 1 --ids-file /tmp/project-ids.txt
   ```
3. Projects, on their own and one at a time:
   ```
   LOG_LEVEL=info node scripts/demi-repush.js --kind project --concurrency 1 --ids-file /tmp/project-ids.txt --state /tmp/repush-project.json --live --rate 60
   ```
   The script only runs projects at `--concurrency 1`. A project push makes DEMI update every
   document under it, which can take longer than eagle-api's 10 s limit per attempt. eagle-api then
   retries, and the retry starts a second update of the same project while the first is still
   running.
4. Notifications, then documents:
   ```
   LOG_LEVEL=info node scripts/demi-repush.js --kinds projectNotification,document --ids-file /tmp/notification-document-ids.txt --state /tmp/repush-nd.json --live --rate 60
   ```
5. Comment periods, then comments:
   ```
   LOG_LEVEL=info node scripts/demi-repush.js --kinds commentPeriod,comment --ids-file /tmp/period-comment-ids.txt --state /tmp/repush-pc.json --live --rate 60
   ```

`--kinds` runs kinds in the order given and stops after a kind with failures, because the children of
a failed parent would all be refused. With `--kinds`, `--state` becomes one file per kind
(`/tmp/repush-nd.projectNotification.json`). A rerun with the same command resumes where it stopped.

`--rate` caps HTTP calls per minute, retries included. The APIM subscription allows 300 calls a
minute and the live pods share it without any pacing of their own. Prod live traffic has not been
measured, so start low (`--rate 60`), watch for `429` responses (`push-dropped ... rejected 429`
lines, or APIM metrics), and raise the rate only while none appear.

A push that never lands logs a `push-dropped` line. The eagle-api `migrations/README.md` shows how to
turn those lines into an `--ids-file` for a rerun; remove the step 1 ids from it first.

The DEMI indexer picks up re-pushed rows on its 5 minute schedule; no manual reset needed.

Verify: `GET https://<public host>/demi-projects/<id>` returns resolved objects, not bare id
strings, and DEMI `GET /health/search-data` returns `200`.

## Azure-hosted deploys

No image, no registry, no `oc`. OIDC federated credentials into a user-assigned identity. Two
stages: staging in `c4b0a8-test` (`-test` resource names), prod in `c4b0a8-prod`. There is no
Azure dev.

| Repository | Staging | Prod |
|---|---|---|
| `eagle-public` | `Deploy eagle-public to Azure staging`, dispatch with `version`; the `react` branch workflow also takes `target` (`test` or `next`) | `Deploy eagle-public to Azure production (LIVE SITE)`, dispatch with `version`, environment `azure-prod` approval, concurrency `deploy-azure-prod` |
| `eagle-demi` | `Deploy DEMI API to Azure staging` and `Deploy DEMI Frontend to Azure staging`, push to `main` (path-filtered); `Tag and draft release` cuts a tag per push | `Deploy DEMI to Azure production`, dispatch with a tag; publishes the draft after a green deploy |
| `eagle-admin` | `Deploy to Azure Test`, dispatch with `version` and `smoke`, environment `azure-test` | `Deploy to Azure Production` (`deploy-azure-prod.yaml`), dispatch with `version`, environment `azure-prod` |
| `eagle-edge` | `Deploy edge`, what-if on pull request, deploy on push to `main` | `Deploy edge`, `gh workflow run deploy.yaml --ref vX.Y.Z`, environment `prod` (`v*` tags only, no reviewer gate), concurrency `deploy-prod` |
| `eagle-search` | archived; see [[Eagle Search Archive|Eagle-Search-Archive]] | frozen |

Front Door sends prod traffic straight to the per-app origins; rproxy is not in the path. See [[Azure Hosting|Azure-Hosting-Cutover]].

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

The OpenShift deploy workflows (`deploy-to-dev.yaml`, `deploy-to-test.yaml`,
`deploy-to-prod.yaml`), `helm/eagle-admin/` and the `Dockerfile` are retired and removed from
`eagle-admin`. The repo deploys only through `release.yaml` and the two Azure workflows.

## Environment URLs

| Environment | Public | Admin | API |
|---|---|---|---|
| Dev | https://eagle-dev.apps.silver.devops.gov.bc.ca | none | `/api/` |
| Test | https://eagle-test.apps.silver.devops.gov.bc.ca | https://test.projects.eao.gov.bc.ca/admin/ | `/api/` |
| Prod | https://projects.eao.gov.bc.ca | https://projects.eao.gov.bc.ca/admin/ | `/api/` |

## Troubleshooting

- **Trivy fails**: patch the base image or dependency, add `apk upgrade --no-cache` in the
  Dockerfile, or add a justified entry to `.trivyignore`.
- **Deployment not found**: `helm upgrade --install` recreates it. Secrets must exist in the
  namespace first ([[Helm Charts|Helm-Charts]]).
- **Version tag already exists**: rollback mode, expected.
- **Smoke test HTTP code `000`**: runner cannot validate the cluster's private CA. Workflows use
  `curl -k` and `NODE_TLS_REJECT_UNAUTHORIZED=0` for this reason.

## Related

- [[Helm Charts|Helm-Charts]]
- [[Rollback Procedures|Rollback-Procedures]]
- [[Architecture Overview|Architecture-Overview]]
