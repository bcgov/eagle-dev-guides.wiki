# Azure hosting — eagle-public

Reference page. `projects.eao.gov.bc.ca` serves the eagle-public Angular bundle from Azure Front
Door. rproxy (eao-nginx) stays in front, so `/api`, `/api/config`, `/admin/`, `/analytics` and
`/eagle-search/` keep their in-cluster upstreams and stay same-origin. The public hostname resolves
to the OpenShift router, not to Front Door; `route/prod-external` terminates TLS with its own
certificate.

Not the same thing as the search backend move; see [[Eagle Search|Eagle-Search]] for that.

## Request path

```
browser → router → route/prod-external → rproxy → location / → https://eagle-public-prod-aafug4ahavgzbvh9.a01.azurefd.net
                                                 → location /api, /admin/, /analytics, /eagle-search/ → in-cluster services
```

`www.projects.eao.gov.bc.ca` has its own certificate-bearing Route to rproxy and behaves the same.

## Resources

Resource group `rg-eagle-public-prod`, subscription `c4b0a8-prod` (`be5924ac-1083-4a1b-be92-7b444882cfd9`). Bicep lives in
`digitalspace/eagle-edge` (`azure/main.bicep`, `main.prod.bicepparam`), not in eagle-public.

| Resource | Name |
|---|---|
| Front Door profile | `eagle-edge-prod` |
| Endpoint | `eagle-public-prod-aafug4ahavgzbvh9.a01.azurefd.net` |
| Origin group `og-eagle-public` | route `default`, `/*` → storage `$web` |
| Origin group `og-eagle-backend` | route `api-passthrough`, `/api`, `/analytics`, `/eagle-search` → `projects.eao.gov.bc.ca`, no rule set |
| Storage (`$web`) | `eaglepubprodrhj3zycszo6j` (`eaglepubprodrhj3zycszo6j.z9.web.core.windows.net`) |
| Identity | `eagle-public-cicd-prod`, created by hand; the publish workflow federates into it |
| Log Analytics | `eagle-public-logs-prod` |
| Application Insights | `eagle-public-insights-prod` |
| Web test | `eagle-public-availability-prod` |

The endpoint zone code is `a01`. It is assigned per profile. Read it from Azure
(`epic_azure_status` or `az afd endpoint show`), never compose it. A `z01` typo still resolves
through the `*.z01.azurefd.net` wildcard and returns 404 for every page while `/nginx_status` and
the readiness probe stay green.

## Publishing the bundle

Workflow `Deploy eagle-public to Azure production (LIVE SITE)` (`deploy-azure-prod.yaml` on
`develop`), `workflow_dispatch` with a `version` tag verified on test:

```bash
gh workflow run "Deploy eagle-public to Azure production (LIVE SITE)" --repo bcgov/eagle-public -f version=v2.7.28
```

It builds from the tag, uploads to `$web`, purges the edge, then smoke-tests. Environment
`azure-prod` gates the run on a reviewer. Concurrency group `deploy-azure-prod`,
`cancel-in-progress: false`.

Staging is `Deploy eagle-public to Azure staging` (`deploy-azure-staging.yaml`), same input, target
`c4b0a8-test-rg` endpoint `eagle-public-test-dbg8ghh8gjd0bscx.a02.azurefd.net`.

Headers as served:

| File | `Cache-Control` |
|---|---|
| `index.html`, `env.js` | `no-cache, no-store, must-revalidate` |
| `*-[hash].js`, `*.css` | `public, max-age=31536000, immutable` |
| `assets/*` | `no-cache` (not content-hashed; `angular.json` sets `outputHashing: 'bundles'`) |

The workflow asserts `Cache-Control` by reading the blob back. A manual
`az storage blob upload-batch` must pass `--content-cache-control` or it silently strips the
header; the command exits 0 on precondition failures.

A stuck run: with `cancel-in-progress: false`, a run left in `waiting` (environment approval never
given) blocks every later run in the group. Later runs sit in `pending` with
`pending_deployments` empty. Cancel the stale `waiting` run. `pending` = queued behind concurrency;
`waiting` = approval gate.

```bash
gh api "repos/bcgov/eagle-public/actions/workflows/335990413/runs?per_page=20" --jq '.workflow_runs[] | "\(.id) \(.status)"'
```

Security headers come from the Front Door `securityheaders` rule set, not from the pod nginx. The
AFD CSP adds `base-uri 'self'`; `frame-ancestors 'none'` and `X-Frame-Options: DENY` match the pod
policy.

## Deploying the edge (Bicep)

From `eagle-edge`: read `./scripts/deploy-infra.sh prod` (what-if) locally, then dispatch
`Deploy edge` on the tag: `gh workflow run deploy.yaml --ref vX.Y.Z -R digitalspace/eagle-edge`. See [[Deployment Pipeline|Deployment-Pipeline]].

- An ABAC condition on the `c4b0a8` management group Owner assignment denies
  `roleAssignments/write` for Owner, Contributor, User Access Administrator, RBAC Administrator and
  two custom roles. Nobody in the subscription can grant Contributor to the CI identity.
  `roleDefinitions/write` is not denied; CI identity `eagle-edge-cicd-prod` holds custom role
  `eagle-edge-deployer-prod`, created by `scripts/bootstrap-cicd.sh prod` in `eagle-edge`.
- What-if always reports one `Modify` on `originGroups/og-eagle-public/origins/storage`:
  `hostName` and `originHostHeader` "change" to an unevaluated `reference()` expression. What-if
  cannot resolve runtime `reference()`. The real value does not change.

## The nginx side

`eao-nginx/conf.d/server.conf.tmpl`, `location /`; `NGINX__EPIC__PROXY__ROOT` from
`helm/rproxy/values-prod.yaml` `nginx.epic.proxy.root`.

```nginx
location / {
  proxy_pass ${NGINX__EPIC__PROXY__ROOT};   # https://, never http://
  proxy_ssl_server_name on;                 # without SNI Front Door answers with a *.azureedge.net certificate
  # verification off; turning it on needs all three:
  # proxy_ssl_verify on;
  # proxy_ssl_trusted_certificate /etc/ssl/certs/ca-certificates.crt;
  # proxy_ssl_verify_depth 3;               # depth 1 (nginx default) gives 502 "self-signed certificate in certificate chain"
}
```

- `ROOT` must be `https://`. The AFD route has `httpsRedirect` on, so an `http://` value emits a
  307 to the azurefd hostname that reaches the browser.
- Never add `proxy_set_header Host $host`. Front Door routes on the endpoint hostname (what
  `$proxy_host` sends). `Host: projects.eao.gov.bc.ca` returns `421 Misdirected Request`. A 421
  means someone did this.
- nginx resolves the upstream name once at config load (no `resolver`, literal `proxy_pass`). The
  Front Door hostname sits behind Traffic Manager with a 10 s TTL. If the address moves the whole
  site 502s until `oc rollout restart deploy/rproxy -n 6cdc9e-prod`. `/nginx_status` and the
  readiness probe do not notice.
- The host has an AAAA record the cluster cannot reach. `connect() to [2603:…]:443 failed (101:
  Network unreachable)` in the error log is noise; nginx retries v4.
- `location /` sets no `proxy_http_version 1.1` and no keepalive pool: one TLS handshake per
  request to Front Door. rproxy runs 2 fixed replicas (`autoscaling.enabled: false`, 250m CPU).
- SPA fallback is the AFD `spafallback` rule, keyed on `UrlFileExtension LessThanOrEqual 0`. An
  Angular route containing a dot returns 404 with a page that still renders. Status-only checks and
  crawlers see the 404.

## Availability monitoring

`eagle-public-availability-prod` GETs `https://projects.eao.gov.bc.ca/` every 300 s from five North
American locations and fails when the body lacks `<app-root>`. It targets the public hostname, not
the AFD endpoint, and checks content because rproxy answers 200 with a broken upstream. It runs no
JavaScript, so it proves the shell is served, not that the app boots.

Alerting is off: `availabilityAlertEmail` is empty (`main.prod.bicepparam` reads
`AVAILABILITY_ALERT_EMAIL` from the deploying shell), so no action group and no metric alert exist.
Results are recorded and nobody is notified. To turn it on, export `AVAILABILITY_ALERT_EMAIL` and
redeploy the edge. Restore any hand-edited test setting by redeploying the template, not by PATCH.

`publicNetworkAccessForIngestion` on the Insights component must stay `Enabled`. The probe fleet
writes over the public internet and there is no AMPLS; `Disabled` fails silently.

Both rproxy probes hit `/nginx_status`, which never touches an upstream. That is deliberate: a probe
that reached Front Door would take `/api` and `/admin/` down with a Front Door outage. Outside-in
monitoring is the detection.

## Verifying the live site

- `curl -sI https://projects.eao.gov.bc.ca/` → 200 with `x-azure-ref`, not a 301.
- `index.html` → `no-store`; a hashed asset → `immutable`; AFD `x-cache: TCP_HIT` on hashed assets.
- `/api/config` → 200 from eagle-api.
- A deep link → 200; a dotted route → 404 (expected).
- `www.projects.eao.gov.bc.ca` → same as apex.

## Rollback

See [[Rollback Procedures|Rollback-Procedures]] § eao-nginx. Short form:
`oc set env deploy/rproxy NGINX__EPIC__PROXY__ROOT=http://eagle-public:8080 -n 6cdc9e-prod`, then
revert `values-prod.yaml` on `master`. `deploy/eagle-public` stays at 3 replicas so the in-cluster
Service keeps endpoints.

## Related

- [[Azure Migration Strategy|Azure-Migration-Strategy]]
- [[Reverse Proxy|Reverse-Proxy-Configuration]]
- [[Deployment Pipeline|Deployment-Pipeline]]
