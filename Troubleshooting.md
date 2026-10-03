# Troubleshooting

Symptom, cause, fix. Namespaces are `6cdc9e-dev`, `6cdc9e-test`, `6cdc9e-prod`; `{env}` below stands
for one of them.

## Reverse proxy and routing

### /api/config returns 503, every path shows "Application is not available"

rproxy has lost its templated nginx config. The eao-nginx image builds location blocks from
environment variables such as `${NGINX__EPIC__PROXY__API}`; if substitution did not run, nginx
serves its default config and nothing routes.

```bash
POD=$(oc get pod -n 6cdc9e-{env} -l app.kubernetes.io/name=rproxy -o name | head -1)
oc exec -n 6cdc9e-{env} $POD -- grep -c "location /api" /etc/nginx/conf.d/*.conf   # 0 means missing
oc exec -n 6cdc9e-{env} $POD -- env | grep NGINX__EPIC
oc exec -n 6cdc9e-{env} $POD -- curl -s http://eagle-api:3000/api/config | head -c 200
```

If the API answers directly but nginx has no `/api` block, restart rproxy so the entrypoint
re-renders the template:

```bash
oc rollout restart deploy/rproxy -n 6cdc9e-{env}
oc rollout status deploy/rproxy -n 6cdc9e-{env}
```

If the config is still missing after the restart, the image or its Helm values are wrong. See
[[Reverse Proxy Configuration|Reverse-Proxy-Configuration]].

### /api/config returns 503 but rproxy works from inside the cluster

The OpenShift Route targets the wrong port. Every EPIC route points at the `rproxy` Service on
`8080-tcp`, including `eagle-api` — nothing routes straight to `eagle-api:3000`.

```bash
oc get route eagle-api -n 6cdc9e-{env} -o jsonpath='{.spec.to.name} {.spec.port.targetPort}'
# expected: rproxy 8080-tcp
```

Fix:

```bash
oc patch route eagle-api -n 6cdc9e-{env} --type=json \
  -p='[{"op":"replace","path":"/spec/port/targetPort","value":"8080-tcp"}]'
```

### API returns 502 Bad Gateway

rproxy has cached an old Service IP for eagle-api. This happens after the eagle-api Service is
deleted and recreated, such as by a Helm uninstall and reinstall.

```bash
oc get svc eagle-api -n 6cdc9e-{env} -o jsonpath='{.spec.clusterIP}'
POD=$(oc get pod -n 6cdc9e-{env} -l app.kubernetes.io/name=rproxy -o name | head -1)
oc exec -n 6cdc9e-{env} $POD -- env | grep EAGLE_API_SERVICE_HOST
```

If the two differ, restart rproxy: `oc rollout restart deploy/rproxy -n 6cdc9e-{env}`. Always
restart rproxy after recreating an eagle-api Helm release.

### 504 Gateway Timeout on /admin/ only

Dev only; test and prod serve `/admin/` from storage. The root path and `/api` work, `/admin/`
times out. NetworkPolicy
`eagle-epic-allow-proxy-to-admin-frontend` only admits pods labelled `role=rproxy-eagle-epic`, and
the rproxy pods are missing that label.

```bash
oc get pods -l app.kubernetes.io/name=rproxy -n 6cdc9e-{env} --show-labels | grep role=
oc exec deploy/rproxy -n 6cdc9e-{env} -- wget -qO- --timeout=5 http://eagle-admin:8080/admin/ | head -5
```

Fix in the rproxy Helm values, then redeploy:

```yaml
podLabels:
  role: "rproxy-eagle-epic"
  app: "eagle-epic"
```

### /admin redirects to localhost or shows port 8080

Dev only. On test and prod the Front Door rule `adminslash` returns the 301. nginx's default
trailing-slash redirect leaks the internal port. The template needs an explicit block:

```nginx
location = /admin {
    return 301 $scheme://$host/admin/;
}
```

Use `$host`, never `$http_host`. `envsubst` doubles the `http_` prefix, turning `$http_host` into
the invalid `$http_http_host`.

## eagle-api

### Migration job fails or Helm upgrade hangs

Migrations are disabled by default — the existing set has already run everywhere. This only applies
when `migrations.enabled=true`.

```bash
oc get jobs -n 6cdc9e-{env} -l app.kubernetes.io/component=migration
oc logs -n 6cdc9e-{env} -l app.kubernetes.io/component=migration
```

Usual causes: MongoDB unreachable (check `MONGODB_SERVICE_HOST` and the MongoDB pod), a JavaScript
error in the new migration, or two migrations sharing a timestamp.

Delete the failed job before retrying, then set `migrations.enabled=false` once it succeeds:

```bash
oc delete job -n 6cdc9e-{env} -l app.kubernetes.io/component=migration
```

### Document upload reports "File failed virus check" for a clean file

```bash
oc logs deploy/eagle-api -n 6cdc9e-{env} --tail=100 | grep -i "clam\|virus\|scan"
```

Three causes:

- Empty or corrupted PDF. ClamAV flags these. Retry with a file that has real content.
- ClamAV unreachable. Check `CLAMAV_SERVICE_HOST=clamav` and `CLAMAV_SERVICE_PORT=3310` in the
  eagle-api ConfigMap.
- `Malformed Response[UNKNOWN COMMAND]`. The old `clamav.js` library speaks the STREAM protocol,
  which ClamAV 1.0 removed. eagle-api uses the `clamscan` library, which speaks INSTREAM. Seeing
  this means an old image is deployed.

### Materialized view worker cannot reach MongoDB

The CronJob pod times out connecting. NetworkPolicy on `eagle-api-mongodb` only admits pods labelled
`role: api-eagle-epic`, and the CronJob pod template must carry it.

```bash
oc get cronjob eagle-cron-hot -n 6cdc9e-{env} \
  -o jsonpath='{.spec.jobTemplate.spec.template.metadata.labels}'
# must contain "role":"api-eagle-epic"
```

Run one manually to reproduce. The first log line is `[matview-worker] starting: subset=hot`.

```bash
oc create job matview-hot-manual --from=cronjob/eagle-cron-hot -n 6cdc9e-{env}
oc logs -l job-name=matview-hot-manual -n 6cdc9e-{env} -f
```

### Materialized view rebuild is stuck

A pod crashed while holding the run lock. The lock self-clears after 60 minutes; to break it immediately,
refresh with `force`.

```bash
curl -H "Authorization: Bearer $TOKEN" https://.../api/materialized-views/status

curl -X POST -H "Authorization: Bearer $TOKEN" -H "Content-Type: application/json" \
  -d '{"subset":"hot","force":true}' https://.../api/materialized-views/refresh
```

## MongoDB

### Zombie mongo processes accumulate

`exec`-based health probes spawn a mongo shell per check and leave defunct processes behind.

```bash
oc exec <mongodb-pod> -n 6cdc9e-{env} -- ps aux | grep defunct
```

Use a `tcpSocket` probe instead:

```yaml
readinessProbe:
  tcpSocket:
    port: 27017
  initialDelaySeconds: 5
```

### Backup CronJob times out connecting to MongoDB

`dial tcp <ip>:27017: i/o timeout`. The deny-by-default NetworkPolicy blocks pod-to-pod traffic;
`eagle-epic-allow-services-to-database` admits only `role: api-eagle-epic`, `role: backup`, and
`role: database-mongo-migration`. The backup pod is missing its label.

```yaml
# mongodb-backup-cronjob.yaml
spec:
  jobTemplate:
    spec:
      template:
        metadata:
          labels:
            role: backup
```

```bash
oc get cronjob eagle-api-mongodb-backup -n 6cdc9e-{env} \
  -o jsonpath='{.spec.jobTemplate.spec.template.metadata.labels}'
```

## Retired services

penguin-analytics and the standalone `metabase` Helm release are uninstalled from
`6cdc9e-dev`, `6cdc9e-test` and `6cdc9e-prod`. eagle-analytics replaces both — see [[Analytics
Architecture|Analytics-Architecture]]. Final `pg_dump` files for penguin's database and Metabase's
own Postgres sit on the ops box under `/root/backups/penguin/`. epic-engage keeps its own copy of
penguin-analytics, including the GC Notify webhook; that copy belongs to the Engage team.

## Frontends

### Every staff user lands on "Email for access"

All IDIR users hit `/not-authorized` straight after Keycloak login. JWTs arrive without
`realm_access.roles`, so `isAuthorized()` in `keycloak.service.ts` returns false for everyone. BC
Government CSS does not include `roles` in the realm's default client scopes, so eagle-admin has to
ask for it.

Check that `init()` in `eagle-admin/src/app/services/keycloak.service.ts` still passes
`scope: 'openid roles'`. See [[Keycloak Configuration|Keycloak-Configuration]].

### eagle-admin shows "eao-epic - Client not found"

eagle-admin is using `eagle-api-console` instead of `eagle-admin-console`. On test and prod, read the served
file: `curl -s https://<host>/admin/env.js`. The ConfigMap check below applies only when prod
`/admin/` is routed back to OpenShift.

```bash
oc get configmap eagle-admin-env-js -n 6cdc9e-{env} -o jsonpath='{.data.env\.js}'
# expected: KEYCLOAK_CLIENT_ID = 'eagle-admin-console'
```

The ConfigMap should hold only `configEndpoint` and `KEYCLOAK_CLIENT_ID`. Recreate it and restart
the pod if it is wrong. Format is in [[Keycloak Configuration|Keycloak-Configuration]].

### Blank page

Check the browser console first, then whether `/api/public/config` returns data, then whether nginx
is serving the bundle. The usual causes are a failing config endpoint, an Angular base href that
does not match the route path, or a JavaScript error.

### GET /api/public/config — ERR_CONNECTION_REFUSED

```bash
oc get pods -n 6cdc9e-{env} | grep eagle-api
oc exec -n 6cdc9e-{env} deploy/eagle-public -- curl -s http://eagle-api:3000/api/
```

Either eagle-api is down, its Service has no endpoints, or rproxy is not routing `/api`.

### Config loads but the values are wrong

```bash
oc exec -n 6cdc9e-{env} deploy/eagle-public -- \
  cat /tmp/app/dist/eagle-public/browser/env.js | head -5   # configEndpoint must be true
curl -s https://eagle-{env}.apps.silver.devops.gov.bc.ca/api/public/config | jq
```

Config precedence and the `env.js` caching trap are in
[[Configuration Management|Configuration-Management]].

### Loading spinner never clears

The data loaded, the loading signal is false, the spinner stays. The template reads the signal
without calling it: `@if (loading)` tests whether the function exists, which is always true.

```html
@if (loading()) { <spinner /> }
```

The same applies to `computed()` and `toSignal()`. See [[Angular Patterns|Angular-Patterns]].

### Activity or update text loses its formatting

Entries pasted from Microsoft Word into the TinyMCE editor render with no paragraph breaks, or with
large invisible whitespace. Word Desktop injects `class="MsoNormal"`, `mso-*` CSS, and inline font
styles; Word Online injects nested `<div class="OutlineElement SCXW*">` wrappers with heavy inline
styles.

Two layers strip this: a `paste_preprocess` hook in eagle-admin cleans content on paste, and
`sanitizeWordHtml()` in `eagle-public/src/app/shared/utils/word-html-sanitizer.ts` cleans it again at
render time.

For a pattern that still gets through, add it to the regex chain in `word-html-sanitizer.ts` and a
case to `word-html-sanitizer.spec.ts`.

## Deployments

### Trivy scan blocks the deploy

The image has CRITICAL or HIGH vulnerabilities. Read the scan output for the package, then update
the base image or add `RUN apk upgrade --no-cache` to the Dockerfile and push.

### Helm cannot import an existing Service or Route

```
Error: Unable to continue with install: Service "eagle-admin" exists and cannot be imported
into the current release: invalid ownership metadata
```

The resource predates the Helm release and carries no ownership metadata. Add it, then retry the
upgrade. Repeat for each resource named in the error.

```bash
oc annotate service eagle-admin -n 6cdc9e-{env} \
  meta.helm.sh/release-name=eagle-admin \
  meta.helm.sh/release-namespace=6cdc9e-{env} --overwrite
oc label service eagle-admin -n 6cdc9e-{env} \
  app.kubernetes.io/managed-by=Helm \
  app.kubernetes.io/name=eagle-admin \
  app.kubernetes.io/instance=eagle-admin --overwrite
```

One exception: `Route/eagle-api` in prod is owned by nothing Helm recognises and must be left alone.
Do not "fix" prod to match dev and test.

### ImagePullBackOff or ErrImagePull

Check, in order, that the tag exists, that the deployment references the repository you expect, and
that the pull secret is present.

```bash
oc get imagestreamtag eagle-public:v1.2.3 -n 6cdc9e-tools
oc get deployment eagle-public -n 6cdc9e-{env} \
  -o jsonpath='{.spec.template.spec.containers[0].image}'
oc get secret -n 6cdc9e-{env} | grep pull
```

### Pods CrashLoopBackOff

```bash
oc logs -n 6cdc9e-{env} deployment/<name> --previous
oc describe pod -n 6cdc9e-{env} -l app.kubernetes.io/name=<name>
```

Usually a missing environment variable, a health check pointing at the wrong path or firing too
early, or OOMKilled against a low memory limit.

### Release job skipped, "Tag already exists"

Expected. The workflow detects an existing version and enters rollback mode instead of cutting a new
release. See [[Rollback Procedures|Rollback-Procedures]].

## Related pages

- [[Deployment Pipeline|Deployment-Pipeline]]
- [[Helm Charts|Helm-Charts]]
- [[Rollback Procedures|Rollback-Procedures]]
- [[Architecture Overview|Architecture-Overview]]
