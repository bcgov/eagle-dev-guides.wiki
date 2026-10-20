# Troubleshooting

Symptom, cause, fix. Namespaces are `6cdc9e-dev`, `6cdc9e-test`, `6cdc9e-prod`; `{env}` below stands
for one of them.

## Edge and routing

Test and prod are served by Azure Front Door; see
[[Front Door Per-App Split|Front-Door-Per-App-Split]] for routes and origins. Dev has no Front
Door of its own and no eagle-admin. On `eagle-dev.apps.silver.devops.gov.bc.ca`, Route `eagle-api`
goes straight to the Service, and Route `eagle-public` sends `/` to rproxy, which proxies to the
Front Door test beta site.

### /api/config returns 503 or "Application is not available"

Check the OpenShift Route and the eagle-api pods:

```bash
oc get route eagle-api -n 6cdc9e-{env} -o jsonpath='{.spec.to.name} {.spec.port.targetPort}'
# expected: eagle-api 3000-tcp
oc get pods -n 6cdc9e-{env} | grep eagle-api
oc get endpoints eagle-api -n 6cdc9e-{env}
```

If the Route target is wrong, patch the port:

```bash
oc patch route eagle-api -n 6cdc9e-{env} --type=json \
  -p='[{"op":"replace","path":"/spec/port/targetPort","value":"3000-tcp"}]'
```

On test and prod, Front Door reaches eagle-api through Route `eagle-api-direct`, host
`eagle-api-6cdc9e-<env>.apps.silver.devops.gov.bc.ca`, and probes `GET /api/config`. If the Route answers but the public hostname does
not, check the Front Door origin group `og-eagle-api`.

### /admin redirects to localhost or shows port 8080

The redirect from `/admin` to `/admin/` is the Front Door rule `adminslash` in rule set
`rulesadmin`. If `/admin` leaks the internal port, check that rule.

## eagle-api

### Migration job fails or Helm upgrade hangs

The `pre-upgrade` migration Job runs on every deploy, because the chart sets `migrations.enabled: true`
by default. See [[Helm Charts|Helm-Charts#database-migrations]].

```bash
oc get jobs -n 6cdc9e-{env} -l app.kubernetes.io/component=migration
oc logs -n 6cdc9e-{env} -l app.kubernetes.io/component=migration
```

Usual causes: MongoDB unreachable (check `MONGODB_SERVICE_HOST` and the MongoDB pod), a JavaScript
error in the new migration, or two migrations sharing a timestamp.

Delete the failed job before retrying:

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

A pod crashed while holding the run lock. No route releases the lock. It clears itself: a run
started 60 minutes or more after the crashed run took the lock takes it over. Check the lock state:

```bash
curl -H "Authorization: Bearer $TOKEN" https://.../api/materialized-views/status
```

`running` and `stale` show whether the lock is held and expired.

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
file: `curl -s https://<host>/admin/env.js`. The ConfigMap check below applies only after a prod
rollback to OpenShift ([[Rollback Procedures|Rollback-Procedures]]).

```bash
curl -s https://test.projects.eao.gov.bc.ca/admin/env.js | grep KEYCLOAK_CLIENT_ID
# expected: window.__env.KEYCLOAK_CLIENT_ID = 'eagle-admin-console';
```

The Azure deploy workflow stamps `env.js` and `scripts/azure-static.sh verify` fails the build if
the client ID is missing. Redeploy the tag if the served file is wrong. Format is in
[[Keycloak Configuration|Keycloak-Configuration]].

### Public site shows "EPIC is temporarily unavailable"

The site fetches `/demi-search/config` up to 3 times at startup, then shows this page. It has no
fallback to `env.js` or `/api/config`. Read the endpoint:

```bash
curl -s -o /dev/null -w '%{http_code}\n' https://<host>/demi-search/config
```

Either eagle-api is down, its Service has no endpoints, or the Route or Front Door origin for `/api` is wrong (see "Edge and routing" above).

### Config not updating

1. Check you are editing the `Config` document in the right namespace's MongoDB. OpenShift
   ConfigMaps do not feed `/api/config`.
2. Wait up to two minutes for the `max-age=60` caches, then hard refresh (Ctrl+Shift+R) to bypass the
   browser copy.

### Did config reach the app?

In eagle-public the fetch fails silently, so a rendered page is not evidence. Check for a key only
the server sends. `LOG_LEVEL` is uppercase in the payload and appears in no `env.js`:

```javascript
// browser console
'LOG_LEVEL' in window.__configService.config()   // true = the merge ran
```

`ENVIRONMENT` is a poor check: several build pipelines bake it in, so it reads the same either way.

In eagle-admin a failed fetch fails the boot, so a rendered console is itself the evidence. When it
fails there is no `window.__configService` to inspect, only the alert sentence and the error in the
browser console. See
[[Configuration Management|Configuration-Management#the-two-frontends-handle-failure-differently]].

### env.js caching

`env.js` is runtime config served as a static `.js` file. Under the general `.js` rule it is cached
for a year (`max-age=31536000, immutable`), so clients keep old values across deployments.

eagle-public carries a no-cache block for it in its nginx config:

```nginx
# eagle-public — served at the root, so the request path is /env.js
location = /env.js {
    expires -1;
    add_header Cache-Control "no-cache, no-store, must-revalidate";
}
```

`/admin/env.js` is a blob in `$web/admin/` on test and prod. The upload sets
`no-cache, no-store, must-revalidate` on it ([[Deployment Pipeline|Deployment-Pipeline]]). eagle-admin
has no nginx config; its `Dockerfile` is retired.

```bash
curl -sI https://<host>/admin/env.js   # no-store correct; max-age=31536000 means the upload headers are wrong
```

### Public site is blank or a list is empty

Check the browser console, then the Network tab. Every read goes to `/demi-search/search` or
`/demi-projects/<id>`; the site makes no request to eagle-api. The only `/api/` call is the
analytics post `/api/usage/events`. A 404 on a long `docIds` query means the query string passed
about 1900 characters; ids are sent 50 per request.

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
Error: Unable to continue with install: Service "eagle-api" exists and cannot be imported
into the current release: invalid ownership metadata
```

The resource predates the Helm release and carries no ownership metadata. Add it, then retry the
upgrade. Repeat for each resource named in the error.

```bash
oc annotate service eagle-api -n 6cdc9e-{env} \
  meta.helm.sh/release-name=eagle-api \
  meta.helm.sh/release-namespace=6cdc9e-{env} --overwrite
oc label service eagle-api -n 6cdc9e-{env} \
  app.kubernetes.io/managed-by=Helm \
  app.kubernetes.io/name=eagle-api \
  app.kubernetes.io/instance=eagle-api --overwrite
```

One exception: `Route/eagle-api` in prod is owned by nothing Helm recognises and must be left alone.
Do not "fix" prod to match dev and test.

### ImagePullBackOff or ErrImagePull

Check, in order, that the tag exists, that the deployment references the repository you expect, and
that the pull secret is present.

```bash
oc get imagestreamtag eagle-api:v1.2.3 -n 6cdc9e-tools
oc get deployment eagle-api -n 6cdc9e-{env} \
  -o jsonpath='{.spec.template.spec.containers[0].image}'
oc get secret -n 6cdc9e-{env} | grep pull
```

### Pods CrashLoopBackOff

```bash
oc get pods -n 6cdc9e-{env} -l app.kubernetes.io/name=<name>
oc logs -n 6cdc9e-{env} deployment/<name> --previous
oc describe pod -n 6cdc9e-{env} -l app.kubernetes.io/name=<name>
```

Usually a missing environment variable, a health check pointing at the wrong path or firing too
early, or OOMKilled against a low memory limit.

### Pods are not created or stay Pending

Check the namespace quota and limit range:

```bash
oc describe quota -n 6cdc9e-{env}
oc describe limitrange -n 6cdc9e-{env}
```

### Release job skipped, "Tag already exists"

Expected. The workflow detects an existing version and enters rollback mode instead of cutting a new
release. See [[Rollback Procedures|Rollback-Procedures]].

## Related pages

- [[Deployment Pipeline|Deployment-Pipeline]]
- [[Helm Charts|Helm-Charts]]
- [[Rollback Procedures|Rollback-Procedures]]
- [[Architecture Overview|Architecture-Overview]]
