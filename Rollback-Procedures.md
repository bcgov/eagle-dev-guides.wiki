# Rollback Procedures

How to roll a deployment back in test or production. Every repo follows the same tag-based
pipeline (see [[Deployment Pipeline|Deployment-Pipeline]]). The Front Door edge has its own
section.

## eagle-public

eagle-public has no pods and no Helm release. Re-run the Azure deploy workflow with the previous
good tag; it rebuilds, publishes to `$web` and purges the Front Door edge.

```bash
gh release list --repo bcgov/eagle-public --limit 10
gh workflow run "Deploy eagle-public to Azure production (LIVE SITE)" --repo bcgov/eagle-public -f version=v2.7.31
```

## eagle-admin on test and prod

Test and prod serve `/admin/` from a storage static website. The OpenShift `eagle-admin` hosting
is retired: the Helm release, Deployment, Service and Routes in `6cdc9e-dev` and `6cdc9e-test`
are removed, and dev has no admin app. Prod keeps Deployment `eagle-admin` (0 replicas), Service,
Route `eagle-admin-direct`, ConfigMap `eagle-admin-env-js` and the `6cdc9e-tools` image streams and
build configs, for the rollback below only. `helm rollback` does not apply.

To return to an earlier tag, run `Deploy to Azure Test` or `Deploy to Azure Production` with that
tag as `version` ([[Deployment Pipeline|Deployment-Pipeline]]).

### Prod: serve `/admin/` from OpenShift

Test has no OpenShift fallback; its objects are removed. Use the tag redeploy above.

1. Scale the Deployment up and wait for the rollout:

   ```bash
   oc scale deploy/eagle-admin -n 6cdc9e-prod --replicas=2
   oc rollout status deploy/eagle-admin -n 6cdc9e-prod
   ```

2. Set `adminOrigin = 'openshift'` in `azure/main.prod.bicepparam` in `eagle-edge` and deploy by
   tag. A deploy from the old param file points the route at storage again.

The switch takes about 20 minutes to reach every edge location. During that time users can get 404
for hashed assets, because the two origins carry different builds.

The methods below are for the other OpenShift repos.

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
| Image `<version>` missing | tags it from the `<short sha>` image of the tag's commit; fails if that image is not built | fails |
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

## Front Door edge

Front Door routes each app straight to its origin; the `rproxy` proxy is retired (see
[[Reverse Proxy Configuration|Reverse-Proxy-Configuration]]). There is no in-cluster eagle-public
to fall back to. If Front Door is down, fix or redeploy the Azure side.

To put rproxy back in the path:

1. Prod keeps the `rproxy` Deployment at 0 replicas. Scale it up:
   `oc scale deploy rproxy -n 6cdc9e-prod --replicas=2`.
2. Test has no `rproxy` release. Restore it in `6cdc9e-test` with `helm rollback rproxy 59`.
3. Where the Deployment is deleted, redeploy the `eao-nginx` chart from the archived repo.
4. Revert the edge routes as described in the `eagle-edge` README. Scaling rproxy up does not
   move Front Door traffic. See also [[Front Door Per-App Split|Front-Door-Per-App-Split]].

DNS rollback for `projects.eao.gov.bc.ca` is the A record `142.34.194.118`. It works only while
the prod-external Route and its Entrust certificate exist.

## Dev

Dev deploys `ci-latest` on every push to `develop`, so there is no tagged history. Push a fix, or
redeploy a tag with the repo's Helm chart.

## Checklist for a production incident

1. Confirm what is broken: site, API, admin, search, or data.
2. Pick the last good version from `gh release list`.
3. Roll back with Method 1.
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
