# Rollback Procedures

How to roll a deployment back in test or production. Every repo follows the same tag-based
pipeline (see [[Deployment Pipeline|Deployment-Pipeline]]); eao-nginx has one extra rule.

## eagle-public

eagle-public has no pods and no Helm release. Re-run the Azure deploy workflow with the previous
good tag; it rebuilds, publishes to `$web` and purges the Front Door edge.

```bash
gh release list --repo bcgov/eagle-public --limit 10
gh workflow run "Deploy eagle-public to Azure production (LIVE SITE)" --repo bcgov/eagle-public -f version=v2.7.31
```

The methods below are for the OpenShift repos.

## Method 1: redeploy an earlier tag

`Deploy to Test` and `Deploy to Prod` accept any existing version tag. Both check out the repo at
that tag, so the Helm chart and values match the image.

1. Find the version:
   ```bash
   gh release list --repo bcgov/eagle-api --limit 10
   git tag --list 'v*' --sort=-version:refname | head
   ```
2. Run the workflow with that version:
   ```bash
   gh workflow run "Deploy to Prod" --repo bcgov/eagle-api -f version=v2.10.61
   ```
3. Check pods and the site.

What the workflows do with an existing tag:

| Step | Deploy to Test | Deploy to Prod |
|---|---|---|
| Validate `vN.N.N` | yes | yes |
| Git tag missing | creates tag on `develop` HEAD + draft release | fails: deploy to test first |
| Image `<version>` missing | tags it from `ci-latest` | fails |
| Tag `test` / `prod` | `<version>` → `test` | `<version>` → `prod` |
| Helm | `helm upgrade --install` from the tag with `values-test.yaml` | same with `values-prod.yaml` |
| Release | draft | marked published |

An image tag exists only for versions that went through `Deploy to Test`. To go back to a version
that has no image, run `Deploy to Test` with that tag first.

```mermaid
flowchart LR
    A[version=v1.1.0] --> B{Git tag exists?}
    B -->|Yes| C[Verify image v1.1.0]
    C --> D[Tag v1.1.0 → prod]
    D --> E[helm upgrade at tag]
```

## Method 2: `helm rollback`

Fastest for "the previous release worked". Rolls back the whole release, image and values.

```bash
helm history eagle-admin -n 6cdc9e-test
helm rollback eagle-admin -n 6cdc9e-test        # previous revision
helm rollback eagle-admin 3 -n 6cdc9e-test      # specific revision
helm status eagle-admin -n 6cdc9e-test
oc get pods -n 6cdc9e-test -l app.kubernetes.io/name=eagle-admin -o jsonpath='{.items[0].spec.containers[0].image}'
```

Ten revisions are retained. The next workflow run overwrites the rollback, so also redeploy the
right tag or fix forward.

## eao-nginx: the Front Door root

Prod rproxy proxies `location /` to Azure Front Door (see
[[Azure Hosting|Azure-Hosting-Cutover]]). The `NGINX__EPIC__PROXY__ROOT` env var picks the
origin. There is no in-cluster eagle-public to fall back to: the OpenShift deployment is scaled to
0 and the repo carries no chart. If Front Door is down, fix or redeploy the Azure side.

Tags `v2.7.7`–`v2.7.12` expand `HTTP_BASIC2`, `USERNAME2`, `PASSWORD2` and
`NGINX__EPIC__PROXY__PUBLIC` in `deployment.yaml`. Removing those values breaks a rollback to
those tags with `[emerg] unexpected "}"`.

## Dev

Dev deploys `ci-latest` on every push to `develop`, so there is no tagged history. Push a fix, or
deploy a tag by hand:

```bash
helm upgrade --install eagle-admin ./helm/eagle-admin -n 6cdc9e-dev \
  -f ./helm/eagle-admin/values-dev.yaml --set image.tag=v1.1.0 --wait
```

## Checklist for a production incident

1. Confirm what is broken: site, API, admin, search, or data.
2. Pick the last good version from `gh release list`.
3. Roll back with Method 1 (or the eao-nginx env var if the frontend origin is the problem).
4. Verify: `https://projects.eao.gov.bc.ca/`, `/api/health`, `oc get pods -n 6cdc9e-prod`.
5. Record what happened and which version is live.

## Finding versions and images

```bash
gh release view v2.10.61 --repo bcgov/eagle-api
git log v2.10.60..v2.10.61 --oneline
oc get imagestreamtag -n 6cdc9e-tools | grep eagle-api
oc describe imagestreamtag eagle-api:v2.10.61 -n 6cdc9e-tools | grep Created
```

## Related

- [[Deployment Pipeline|Deployment-Pipeline]]
- [[Helm Charts|Helm-Charts]]
- [[Troubleshooting]]
