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

## eagle-admin on test and prod

Test and prod serve `/admin/` from a storage static website. The OpenShift `eagle-admin`
Deployments in `6cdc9e-test` and `6cdc9e-prod` still exist, but Front Door does not route to them,
so `helm rollback` there does not change what users see.

To return to an earlier tag, run `Deploy to Azure Test` or `Deploy to Azure Production` with that
tag as `version` ([[Deployment Pipeline|Deployment-Pipeline]]).

### Test: serve `/admin/` from OpenShift

The `eagle-admin` Deployment in `6cdc9e-test` has 0 replicas (measured 2026-10-02); scale it up
first. Then either:

1. Set `adminOrigin = 'openshift'` in `azure/main.test.bicepparam` in `eagle-edge` and deploy. The
   route goes back to `og-eagle-admin`. This is the complete rollback.
2. Before that deploy, point the route back by hand on both test endpoints, as in the "eagle-admin
   static origin" section of the `eagle-edge` README:

   ```bash
   for ep in eagle-public-test eagle-public-next-test; do
     az afd route update -g c4b0a8-test-rg --subscription <test subscription id> \
       --profile-name eagle-edge-test --endpoint-name "$ep" -n admin --origin-group og-eagle-admin \
       --cache-configuration null
   done
   ```

   Change the param file as well. The next deploy from `main` otherwise points the route back at
   storage.

### Prod: serve `/admin/` from OpenShift

1. Point the route back at the OpenShift origin group:

   ```bash
   az afd route update -g rg-eagle-public-prod --profile-name eagle-edge-prod \
     --endpoint-name eagle-public-prod -n admin --origin-group og-eagle-admin \
     --cache-configuration null
   ```

2. Set `adminOrigin = 'openshift'` in `azure/main.prod.bicepparam` in `eagle-edge` and deploy by
   tag. A deploy from the old param file points the route at storage again.

The switch takes about 20 minutes to reach every edge location. During that time users can get 404
for hashed assets, because the two origins carry different builds. Check that the `eagle-admin`
Deployment in `6cdc9e-prod` has running pods before the switch.

Dev serves eagle-admin from OpenShift and uses the methods below.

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
helm history eagle-api -n 6cdc9e-test
helm rollback eagle-api -n 6cdc9e-test        # previous revision
helm rollback eagle-api 3 -n 6cdc9e-test      # specific revision
helm status eagle-api -n 6cdc9e-test
oc get pods -n 6cdc9e-test -l app.kubernetes.io/name=eagle-api -o jsonpath='{.items[0].spec.containers[0].image}'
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
