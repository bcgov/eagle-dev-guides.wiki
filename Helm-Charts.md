# Helm Charts

Reference for the Helm charts that deploy Eagle to OpenShift: `eagle-public`, `eagle-admin`,
`eagle-api` and `rproxy` (in the `eao-nginx` repo). Each chart lives under `helm/<name>/` in its own
repo, with one values file per environment.

On test and prod, eagle-admin is served from Azure storage, not from its chart; see
[[Front Door Per-App Split|Front-Door-Per-App-Split]]. Dev serves it from the chart.

eagle-demi has no Helm chart. It runs on Azure — Functions, App Service and Cosmos DB — see
[[Eagle DEMI|Eagle-DEMI]].

## Chart structure

```
helm/<app>/
├── Chart.yaml
├── values.yaml         # defaults
├── values-dev.yaml     # per-environment overrides
├── values-test.yaml
├── values-prod.yaml
└── templates/
    ├── _helpers.tpl
    ├── deployment.yaml
    ├── service.yaml
    ├── route.yaml
    ├── pdb.yaml
    └── hpa.yaml        # eagle-public, eagle-api
```

`eagle-public` adds `networkpolicy.yaml`. `eagle-api` adds `configmap.yaml`, `cronjob.yaml`,
`migration-job.yaml`, `pvc.yaml` and the MongoDB deployment, service, PVC and backup CronJob.

## Values

### Defaults

```yaml
image:
  repository: image-registry.openshift-image-registry.svc:5000/6cdc9e-tools/eagle-public
  tag: latest
  pullPolicy: Always

replicaCount: 1

resources:
  limits:   { cpu: 250m, memory: 256Mi }
  requests: { cpu: 50m,  memory: 128Mi }

service:
  type: ClusterIP
  port: 8080

route:
  enabled: false          # off by default; dev and test opt in, prod never does
  host: ""                # set per environment
  tls:
    termination: edge
    insecureEdgeTerminationPolicy: Redirect

probes:
  liveness:  { path: /health, initialDelaySeconds: 10, periodSeconds: 30 }
  readiness: { path: /health, initialDelaySeconds: 5,  periodSeconds: 10 }
```

eagle-api probes `/api/health` and serves on port 3000.

### Per environment

| | Dev | Test | Prod |
|---|---|---|---|
| `image.tag` | `dev` | `test` | `prod` |
| `route.enabled` | `true` | `true` | `false` |
| `route.host` | `eagle-dev.apps.silver.devops.gov.bc.ca` | `eagle-test.apps.silver.devops.gov.bc.ca` | absent |
| Autoscaling | off | off | on, 3–6 replicas at 70% CPU |

The dev and test Routes point at the `rproxy` Service on `8080-tcp`, not at the app's own Service:
`eagle-public` at `path: /`, `eagle-admin` at `/admin/`, `eagle-api` at `/api`. Prod renders no Route
from any chart — see below.

`eagle-api` and `eagle-admin` also render a second Route in dev and test (`directRoute.enabled`),
pointing straight at the chart's own Service instead of through `rproxy`, so Azure Front Door can
reach each app directly. `eagle-admin`'s direct Route carries no `path`: the container's own nginx
already serves `/admin/`. On test and prod, Front Door routes `/admin/` to storage, so nothing sends
traffic to the direct Route there.

| | Dev | Test |
|---|---|---|
| `eagle-api` `directRoute.host` | `eagle-api-6cdc9e-dev.apps.silver.devops.gov.bc.ca` | `eagle-api-6cdc9e-test.apps.silver.devops.gov.bc.ca` |
| `eagle-admin` `directRoute.host` | `eagle-admin-6cdc9e-dev.apps.silver.devops.gov.bc.ca` | `eagle-admin-6cdc9e-test.apps.silver.devops.gov.bc.ca` |

Prod does not set `directRoute` for either chart — it stays disabled, same as `route`.

MongoDB ships inside the eagle-api chart and is enabled in all three environments:

```yaml
mongodb:
  enabled: true
  existingSecret: eagle-api-mongodb
  persistence:
    existingClaim: eagle-api-mongodb-data
  wiredTigerCacheSizeGB: 1.0        # explicit; leaves room for connections and threads
```

Its health probes use `tcpSocket`, not `exec`, so failed checks cannot leave zombie processes.

## Why prod renders no Route

`eagle-api`, `eagle-admin` and `eagle-public` all set `route.enabled: false` in `values-prod.yaml`,
and the chart default is off so prod does not have to remember to opt out. Two independent reasons.

**The certificate.** `prod-external` already serves `projects.eao.gov.bc.ca` through rproxy and holds
the Entrust certificate for it. These chart templates set no `tls.certificate`. A second Route for
the same host is admitted — `path: /` or `/admin/` differs from `prod-external`'s empty path as a
string — and the public site's HTTPS can then be served with the router's default certificate.

**Ownership.** `6cdc9e-prod` holds a `Route/eagle-api` with no `meta.helm.sh/release-name`
annotation, so Helm refuses to import it:

```
Error: UPGRADE FAILED: Unable to continue with update: Route "eagle-api" in namespace
"6cdc9e-prod" exists and cannot be imported into the current release: invalid ownership metadata
```

That failure is half-silent, which is the part worth remembering. These Deployments carry an
OpenShift image trigger:

```
image.openshift.io/triggers: [{"from":{"kind":"ImageStreamTag","name":"<app>:prod", ...}}]
```

so the workflow's `oc tag <app>:<version> <app>:prod` rolls production onto the tagged image even when
`helm upgrade` aborts. The run reports failure and production changed anyway — and because the chart
never applied, its `pre-upgrade` migration hook never ran either.

**After a failed prod deploy, check the Deployment's image and any hook Jobs, not the workflow's
exit code.**

`host` and `path` are absent from the prod values too, not just `enabled`. Leaving them behind would
mean flipping one key silently re-creates the certless Route; re-enabling has to be a deliberate act
that supplies a host and a certificate.

## Operations

```bash
# Install or upgrade
helm upgrade --install eagle-public ./helm/eagle-public \
  --namespace 6cdc9e-dev \
  --values ./helm/eagle-public/values-dev.yaml \
  --set image.tag=dev \
  --wait --timeout=5m

# Preview
helm upgrade --install eagle-public ./helm/eagle-public \
  --namespace 6cdc9e-dev --values ./helm/eagle-public/values-dev.yaml \
  --dry-run --debug

helm list -n 6cdc9e-dev
helm status eagle-public -n 6cdc9e-dev
helm get values eagle-public -n 6cdc9e-dev
helm history eagle-public -n 6cdc9e-dev
helm rollback eagle-public -n 6cdc9e-dev        # or: helm rollback eagle-public 3 -n 6cdc9e-dev
```

## Adopting existing resources

A Service or Route that exists outside Helm blocks the first install:

```
Error: Unable to continue with install: Service "eagle-admin" in namespace
"6cdc9e-dev" exists and cannot be imported into the current release:
invalid ownership metadata; label validation error: missing key
"app.kubernetes.io/managed-by": must be set to "Helm"
```

Annotate and label it, then install:

```bash
oc annotate service eagle-admin -n 6cdc9e-dev \
  meta.helm.sh/release-name=eagle-admin \
  meta.helm.sh/release-namespace=6cdc9e-dev --overwrite

oc label service eagle-admin -n 6cdc9e-dev \
  app.kubernetes.io/managed-by=Helm \
  app.kubernetes.io/name=eagle-admin \
  app.kubernetes.io/instance=eagle-admin --overwrite
```

Repeat for the Route if one exists. Delete any legacy `DeploymentConfig` once the Helm deploy is
verified.

## Differences between the apps

| | eagle-public | eagle-admin | eagle-api |
|---|---|---|---|
| Port | 8080 (nginx) | 8080 (nginx) | 3000 (Node.js) |
| Route path (dev, test) | `/` | `/admin/` | `/api` |
| Route target Service | `rproxy` | `rproxy` | `rproxy` |
| Node | 24.x | 24.x | 24.x |
| Secrets | none — runtime config | none — runtime config | MongoDB, MinIO, CHES/GETOK |
| Extras | NetworkPolicy, HPA | env.js ConfigMap in prod | MongoDB, CronJobs, migration hook |

eagle-api pulls its secrets by reference, never by value:

```yaml
env:
  - name: MONGODB_USERNAME
    valueFrom:
      secretKeyRef: { name: eagle-api-mongodb, key: MONGODB_USER }
  - name: MINIO_ACCESS_KEY
    valueFrom:
      secretKeyRef: { name: nr-object-store-credential, key: user_account }
```

## Database migrations

eagle-api uses [migrate-mongo](https://github.com/seppevs/migrate-mongo) v14. Migration files live in
`migrations/` and applied ones are recorded in the `changelog` collection.

`run_migration.js` sets up the connection and runs everything pending. It uses a dynamic
`await import('migrate-mongo')` because v14 is ESM-only. It reads the same environment variables as
the API Deployment: `MONGODB_USERNAME`, `MONGODB_PASSWORD`, `MONGODB_SERVICE_HOST`,
`MONGODB_DATABASE` and `MONGODB_AUTHSOURCE` (defaults to `admin`).

### Running them

**Helm pre-upgrade hook** — preferred for deployments. Off by default; turn it on for a release that
carries unapplied migrations, and always pin the migration image to the same tag as the app:

```bash
helm upgrade --install eagle-api ./helm/eagle-api \
  --namespace 6cdc9e-dev \
  --values ./helm/eagle-api/values-dev.yaml \
  --set image.tag=dev \
  --set migrations.enabled=true \
  --set migrations.image.tag=dev \
  --wait --timeout=10m
```

The Job deletes itself on success. On failure the pods stay in Error and the upgrade is blocked.
`migrations.image.tag` falls back to `image.tag` when unset, and the chart default pins an old
release — set it explicitly rather than relying on either.

**`oc exec` on the API pod** — simplest for a one-off. The running pod already has MongoDB network
access and credentials:

```bash
oc exec -n 6cdc9e-prod deploy/eagle-api -- node run_migration.js
```

**Locally** — no credentials needed against `yarn db:up`:

```bash
cd eagle-api && yarn migrate
```

### The migration Job

Defined in `helm/eagle-api/templates/migration-job.yaml`.

| Setting | Value |
|---------|-------|
| Hook | `pre-upgrade`, weight `-5` |
| Image | same repository as the API, tag from `migrations.image.tag` |
| Command | `node run_migration.js` |
| Pod label | `role: api-eagle-epic` — the `eagle-epic-allow-services-to-database` NetworkPolicy needs it to reach MongoDB on 27017 |
| Env | `envFrom` the API's ConfigMap, plus MongoDB credentials from the Secret |
| Cleanup | `hook-delete-policy: before-hook-creation,hook-succeeded` |
| Retries | `backoffLimit: 3` |
| TTL | `ttlSecondsAfterFinished: 300` |

### Writing one

Name the file with a `YYYYMMDDHHMMSS-` prefix. `up()` and `down()` receive a connected `Db` — do not
open or close connections yourself.

```javascript
'use strict';

exports.up = async function (db) {
  await db.collection('epic').createIndex(
    { _schemaName: 1, myField: 1 },
    { name: 'idx_my_new_index', collation: { locale: 'en', strength: 2 } }
  );
};

exports.down = async function (db) {
  await db.collection('epic').dropIndex('idx_my_new_index').catch(() => {});
};
```

Every index needs `collation: { locale: 'en', strength: 2 }` — see
[[API Architecture|API-Architecture#mongodb-query-patterns]].

### When migrations go wrong

| Problem | Cause | Fix |
|---------|-------|-----|
| `Server selection timed out` | Migration pod missing the `role: api-eagle-epic` label | Fix the chart, or run `oc exec deploy/eagle-api -- node run_migration.js` |
| `Cannot find module 'run_migration.js'` | Image tag predates the file | Set `--set migrations.image.tag=` to match the deployed image |
| `Authentication failed` | Wrong env vars, or missing auth source | Check the Secret; `run_migration.js` defaults `authSource` to `admin` |
| Helm stuck in `pending-upgrade` | Failed hook blocks later upgrades | `oc delete job eagle-api-migration-<revision> -n 6cdc9e-<env>`, then `helm rollback eagle-api <last-good-revision> -n 6cdc9e-<env>` |
| "Migration already applied" | Recorded in `changelog` | Normal — already-applied migrations are skipped |

## Troubleshooting

```bash
# Pods
oc get pods -n 6cdc9e-dev -l app.kubernetes.io/name=eagle-public
oc logs -n 6cdc9e-dev deployment/eagle-public
oc describe pod -n 6cdc9e-dev -l app.kubernetes.io/name=eagle-public

# Image pull failures
oc get imagestreamtag -n 6cdc9e-tools eagle-public:dev
oc get secrets -n 6cdc9e-dev | grep pull

# Quota
oc describe quota -n 6cdc9e-dev
oc describe limitrange -n 6cdc9e-dev
```

## Related Documentation

- [[Deployment Pipeline|Deployment-Pipeline]] — CI/CD workflows
- [[Rollback Procedures|Rollback-Procedures]] — rolling a deployment back
- [[Reverse Proxy Configuration|Reverse-Proxy-Configuration]] — the rproxy chart and routing
- [[Architecture Overview|Architecture-Overview]] — system architecture
