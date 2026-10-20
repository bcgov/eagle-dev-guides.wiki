# Helm Charts

Reference for the `eagle-api` Helm chart, the one chart that deploys Eagle to OpenShift. It lives
under `helm/eagle-api/` in the `eagle-api` repo, with one values file per environment.

eagle-public, eagle-admin and eagle-demi have no Helm chart. eagle-public and eagle-admin are
static sites on Azure storage behind Front Door; see [[Azure Hosting|Azure-Hosting-Cutover]].
eagle-demi runs on Azure — Functions, App Service and Cosmos DB — see
[[Eagle DEMI|Eagle-DEMI]].

## Chart structure

```
helm/eagle-api/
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
    ├── hpa.yaml
    ├── configmap.yaml
    ├── cronjob.yaml
    ├── migration-job.yaml
    ├── pvc.yaml
    └── mongodb-*.yaml  # MongoDB deployment, service, PVC and backup CronJob
```

## Values

### Defaults

```yaml
service:
  type: ClusterIP
  port: 3000

route:
  enabled: false          # off by default; dev and test opt in, prod never does
  host: ""                # set per environment
  path: "/api"
  targetPort: "3000-tcp"
  serviceName: "eagle-api"

directRoute:
  enabled: false
  host: ""                # set per environment
```

eagle-api probes `/api/health` and serves on port 3000.

### Per environment

| | Dev | Test | Prod |
|---|---|---|---|
| `route.enabled` | `true` | `true` | `false` |
| `route.host` | `eagle-dev.apps.silver.devops.gov.bc.ca` | `eagle-test.apps.silver.devops.gov.bc.ca` | absent |
| `directRoute.enabled` | `true` | `true` | `true` |
| `directRoute.host` | `eagle-api-6cdc9e-dev.apps.silver.devops.gov.bc.ca` | `eagle-api-6cdc9e-test.apps.silver.devops.gov.bc.ca` | `eagle-api-6cdc9e-prod.apps.silver.devops.gov.bc.ca` |
| Autoscaling | off | off | on, 3–6 replicas at 70% CPU |

The `route` Route is named `eagle-api`, has `path: /api` and points at the `eagle-api` Service on
`3000-tcp`. It gives dev and test a console link. The `directRoute` Route is named
`eagle-api-direct`, has no path, and gives Azure Front Door a host to reach eagle-api directly.
Prod renders no `route` Route; see below.

MongoDB ships inside the eagle-api chart and is enabled in all three environments. The chart reads
credentials from Secret `eagle-api-mongodb`. `wiredTigerCacheSizeGB` is 1.0 on test, 1.5 on prod and
unset on dev. Its health probes use `tcpSocket`, not `exec`, so failed checks cannot leave zombie
processes.

## Why prod renders no Route

`values-prod.yaml` sets `route.enabled: false`, and the chart default is also off, so prod does not have to opt out. Two independent reasons apply.

**The certificate.** `prod-external` holds the Entrust certificate for `projects.eao.gov.bc.ca`. These chart templates set no `tls.certificate`. A second Route for
the same host is admitted — `path: /api` differs from `prod-external`'s empty path as a
string — and the public site's HTTPS can then be served with the router's default certificate.

**Ownership.** `6cdc9e-prod` holds a `Route/eagle-api` with no `meta.helm.sh/release-name`
annotation, so Helm refuses to import it:

```
Error: UPGRADE FAILED: Unable to continue with update: Route "eagle-api" in namespace
"6cdc9e-prod" exists and cannot be imported into the current release: invalid ownership metadata
```

The failure is half-silent. The Deployments carry an OpenShift image trigger:

```
image.openshift.io/triggers: [{"from":{"kind":"ImageStreamTag","name":"eagle-api:prod", ...}}]
```

so the workflow's `oc tag eagle-api:<version> eagle-api:prod` rolls production onto the tagged image even when
`helm upgrade` aborts. The run reports failure while production changes, and the `pre-upgrade`
migration hook never runs because the chart never applied.

**After a failed prod deploy, check the Deployment's image and any hook Jobs, not the workflow's
exit code.**

`host` and `path` are also absent from the prod values. Leaving them would let one flipped key re-create the certless Route, so re-enabling must supply a host and a certificate.

## Operations

```bash
# Install or upgrade
helm upgrade --install eagle-api ./helm/eagle-api \
  --namespace 6cdc9e-dev \
  --values ./helm/eagle-api/values-dev.yaml \
  --set image.tag=dev \
  --wait --timeout=5m

# Preview
helm upgrade --install eagle-api ./helm/eagle-api \
  --namespace 6cdc9e-dev --values ./helm/eagle-api/values-dev.yaml \
  --dry-run --debug

helm list -n 6cdc9e-dev
helm status eagle-api -n 6cdc9e-dev
helm get values eagle-api -n 6cdc9e-dev
helm history eagle-api -n 6cdc9e-dev
helm rollback eagle-api -n 6cdc9e-dev        # or: helm rollback eagle-api 3 -n 6cdc9e-dev
```

## Adopting existing resources

A Service or Route that exists outside Helm blocks the first install with an "invalid ownership
metadata" error. The annotate and label fix is in
[[Helm cannot import an existing Service or Route|Troubleshooting#helm-cannot-import-an-existing-service-or-route]].
Delete any legacy `DeploymentConfig` once the Helm deploy is verified.

## Secrets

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

**Helm pre-upgrade hook** runs on every `helm upgrade`, because `migrations.enabled` defaults to
`true` in `values.yaml`. `migrations.image.tag` is unset, so the Job runs the app's `image.tag` and
applies the migrations that ship with the code being deployed. Pass `--set migrations.enabled=false`
to skip it.

The Job deletes itself on success. On failure the pods stay in Error and the upgrade is blocked.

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
| Image | same repository as the API, tag from `migrations.image.tag`, else `image.tag` |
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

`oc` commands for pods, image pulls and quota: [[Deployments|Troubleshooting#deployments]].

## Related Documentation

- [[Deployment Pipeline|Deployment-Pipeline]] — CI/CD workflows
- [[Rollback Procedures|Rollback-Procedures]] — rolling a deployment back
- [[Front Door Per-App Split|Front-Door-Per-App-Split]] — Front Door routes and origins
- [[Architecture Overview|Architecture-Overview]] — system architecture
