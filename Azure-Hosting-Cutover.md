# Azure hosting — eagle-public

Reference page for the Azure Front Door edge, repo `digitalspace/eagle-edge`. Both estates serve the
eagle-public Angular bundle from Front Door. The two estates differ in how the API, admin and DEMI
traffic reaches its backend:

- **Test** (`test.projects.eao.gov.bc.ca`, profile `eagle-edge-test`): Front Door holds a separate
  origin group per app and talks to eagle-api, eagle-admin and DEMI directly. rproxy is not in the
  path for app traffic.
- **Prod** (`projects.eao.gov.bc.ca`, profile `eagle-edge-prod`): rproxy (eao-nginx) still sits in
  front. `/api`, `/api/config`, `/admin/`, `/analytics` and `/eagle-search/` reach their in-cluster
  upstreams through it. The public hostname resolves to the OpenShift router, not to Front Door;
  `route/prod-external` terminates TLS with its own certificate.

Test also hosts DEMI's frontend and admin endpoints on the same profile.

Not the same thing as the search backend move; see [[Eagle Search|Eagle-Search]] for that.

## Request path

Prod:

```
browser → router → route/prod-external → rproxy → location / → https://eagle-public-prod-aafug4ahavgzbvh9.a01.azurefd.net
                                                 → location /api, /admin/, /analytics, /eagle-search/ → in-cluster services
```

`www.projects.eao.gov.bc.ca` has its own certificate-bearing Route to rproxy and behaves the same.

Test:

```
browser → Front Door (eagle-edge-test) → route eagle-api  → eagle-api-6cdc9e-test.apps.silver.devops.gov.bc.ca
                                        → route admin      → eagle-admin-6cdc9e-test.apps.silver.devops.gov.bc.ca
                                        → route demi/demi-cached, usage, analytics → demi-apim-test.azure-api.net
                                        → route default    → storage static website (eagle-public bundle)
```

`eagle-test.apps.silver.devops.gov.bc.ca`, the OpenShift host that used to front test app traffic
through rproxy, is not in this path. See [[Front Door per-app split|Front-Door-Per-App-Split]].

## Two profiles

One Bicep template, `azure/main.bicep`, deploys a differently-shaped profile per estate.

| | Test | Prod |
|---|---|---|
| Resource group | `c4b0a8-test-rg` | `rg-eagle-public-prod` |
| Subscription | `7897ceb1-…` | `be5924ac-1083-4a1b-be92-7b444882cfd9` |
| Front Door profile | `eagle-edge-test` | `eagle-edge-prod` |
| eagle-public endpoint | `eagle-public-test-dbg8ghh8gjd0bscx.a02.azurefd.net` | `eagle-public-prod-aafug4ahavgzbvh9.a01.azurefd.net` |
| Storage (`$web`) | `eaglepubtestvymaysch2agd` | `eaglepubprodrhj3zycszo6j` (`.z9.web.core.windows.net`) |
| Also on this profile | DEMI frontend + DEMI admin endpoints (own storage, own CSP) | nothing else |
| Backend origin | per-app: `eagle-api-6cdc9e-test...`, `eagle-admin-6cdc9e-test...`, `demi-apim-test.azure-api.net` — see [[Front Door Per-App Split\|Front-Door-Per-App-Split]] | pass-through: `epic-6cdc9e-prod.apps.silver.devops.gov.bc.ca` (rproxy's Route) |
| Custom domains | `test.projects.eao.gov.bc.ca`, `www.test.projects.eao.gov.bc.ca` | `projects.eao.gov.bc.ca`, `www.projects.eao.gov.bc.ca` |
| WAF / security policy | `eagleedgetestwaf` / `sp-test` | `eagleedgeprodwaf` / `sp-prod` |
| Shared identity, Log Analytics, App Insights | `eagle-search-identity-test`, `eagle-search-logs-test`, `eagle-search-insights-test` (misnamed, shared with demi-api and eagle-search-api — never rename) | none (another subscription); prod's own Log Analytics/App Insights pair belongs to the availability test |

Endpoint hostnames are `<name>-<hash>.<zone>.azurefd.net` with both the hash and the zone assigned
by Azure at deploy time — this profile came back `a02`/`a01`, not a `z01` you might expect from
older docs. Read them from the `edgeEndpointHostNames` deployment output or `epic_azure_status`,
never compose one. A wrong zone code still resolves through that zone's wildcard and returns 404 for
every page while `/nginx_status` and the readiness probe stay green.

## Prod: `og-eagle-backend` / `api-passthrough`

Prod still routes app traffic through rproxy. One origin group, one route:

| Origin group | Route | Pattern | Origin |
|---|---|---|---|
| `og-eagle-backend` | `api-passthrough` | `/api`, `/api/*`, `/analytics`, `/analytics/*`, `/admin`, `/admin/*`, `/eguide`, `/eguide/*`, `/demi-search/search`, `/demi-search/bulk-downloads`, `/demi-search/bulk-downloads/*`, `/demi-projects/*`, `/s/*` | The OpenShift Route above (rproxy's Service) |

A pattern is claimed only where rproxy has a matching location: `/demi-search/search`,
`/demi-search/bulk-downloads*`, `/demi-projects/*` and `/s/*`, never the bare `/demi-search/*`
prefix. A path Front Door claims but rproxy does not serve loops rproxy → Front Door → rproxy back
to itself.

The `api-passthrough` route exists for requests that reach the Front Door endpoint directly rather
than through rproxy: rproxy is in front of Front Door on prod, so live traffic for these paths still
resolves at rproxy without touching this route. It carries its own rule set, `rulesbackend`, never
the site's rule set — that one's SPA fallback would rewrite an extensionless `/api/config` to
`/index.html`.

Health probe on `og-eagle-backend`: `GET /healthz` over HTTPS, every 120s. eao-nginx (v2.7.38 and
later) answers `/healthz` itself with `200 ok` and does not log it; the request never reaches
eagle-api or Mongo, so origin health never depends on eagle-api or any upstream. eao-nginx prod must
be at v2.7.38 or later before the eagle-edge prod deploy that carries this probe path takes effect
(eagle-edge PR #30).

Origin response timeout is 240s, profile-wide (Front Door's maximum) — nginx allows 120s on `/api`,
so a shorter profile value would 504 a slow aggregation before nginx would.

## `rulesbackend` rule set (prod)

Runs in order, on the `api-passthrough` route only:

| # | Name | Match (on `UrlPath`) | Action |
|---|---|---|---|
| 1 | `adminslash` | `= /admin` | 301 redirect to `/admin/` |
| 2 | `ssdfactsheet` | one PRGT fact-sheet document id | 301 redirect to the file on www2.gov.bc.ca |
| 3 | `projectsalias` | `= /api/v2/projects` | rewrite to `/api/public/project` |
| 4 | `projectsaliasprefix` | begins with `/api/v2/projects/` | rewrite to `/api/public/project/`, preserving the remainder |
| 5 | `analyticsalias` | `= /api/analytics` | rewrite to `/analytics` |
| 6 | `stripauthsearch` | begins with `/demi-search/` | delete the `Authorization` header |
| 7 | `stripauthshortlink` | begins with `/s/` | delete the `Authorization` header |
| 8 | `cacheconfig` | `= /api/config` | cache 30s, `IgnoreQueryString` |
| 9 | `bypasscacheauth` | request carries an `Authorization` header | no caching |

Rules 6–7 exist because dev and test forward a shared basic-auth credential on every request; passed
through to demi-api on Azure App Service it trips a forged-credential check there.

Rule 8's 30s cache is inert in practice: eagle-api sends `Cache-Control: no-store` on `/api/config`,
which wins. Rule 9 must run after rule 8 — two rules that both override the route configuration
resolve to whichever ran later, so an admin's authenticated `/api/config` request must not be served
another user's cached response.

Every match condition uses `UrlPath`, not `RequestUri` — a `RequestUri` match evaluates against the
whole URL including scheme and host, so `Equal '/admin'` would match nothing.

Gotcha: any rule that acts with `RouteConfigurationOverride` (rules 8–9) must set
`originGroupOverride` explicitly. Without it Front Door forwards the request to the endpoint's
default origin (storage), not `og-eagle-backend` — `/api/config` would 404 from blob storage instead
of reaching eagle-api.

## Custom domains and WAF

Both estates declare their public hostnames as Front Door custom domains with a managed TLS
certificate (TLS 1.2 minimum). Each stays state `Pending`, and serves no traffic, until its
`_dnsauth` TXT record exists in Province DNS and the hostname's own DNS record points at the
endpoint — declaring a domain moves nothing on its own. Public DNS for both hostnames still resolves
to the OpenShift router; rproxy is the edge the browser actually reaches, and rproxy proxies `/` on
to the Front Door endpoint.

A WAF policy (`Standard_AzureFrontDoor` SKU, custom rules only, no managed rule set) attaches to the
custom domains, not to the `*.azurefd.net` endpoint — while rproxy sits in front, the WAF would see
the OpenShift router's address as the client for every request and rate-limit the whole site as one
caller. Three rate-limit rules, keyed on socket address, 1-minute window, `Prevention` mode:

| Rule | Path prefix | Threshold / min |
|---|---|---|
| `search` | `/demi-search/` | 600 |
| `analytics` | `/analytics` | 1200 |
| `general` | `/api/` | 1800 |

## Rule set propagation

A rule set change reaches Front Door's edge PoPs after the ARM deployment reports `Succeeded`, up to
~3 minutes later (measured 2026-08-15 at 75s and 2m36s on two separate deploys). A single check
right after a deploy proves nothing; poll. Until the rules land, a deep link falls through to
storage's 404 document — same bytes, 404 status:

```bash
curl -o /dev/null -w '%{http_code}' https://<endpoint>/projects/deadbeef   # want 200
```

Purge fixes neither this nor the App Service CORS window described in the eagle-edge README — both
are config lag, not cached content.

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

A merge to `main` deploys test. Prod deploys only from a `v*` tag:
`gh workflow run deploy.yaml --ref vX.Y.Z -R digitalspace/eagle-edge`. Read
`./scripts/deploy-infra.sh prod` (what-if) locally first. See [[Deployment Pipeline|Deployment-Pipeline]].

An incremental deploy never deletes a route or rule set that a param change stops declaring — it
keeps holding the patterns the new routes claim. Delete it by hand first with
`az afd route delete` / `az afd rule delete`, then deploy.

- An ABAC condition on the `c4b0a8` management group Owner assignment denies
  `roleAssignments/write` for Owner, Contributor, User Access Administrator, RBAC Administrator and
  two custom roles. Nobody in the subscription can grant Contributor to the CI identity.
  `roleDefinitions/write` is not denied; CI identity `eagle-edge-cicd-prod` holds custom role
  `eagle-edge-deployer-prod`, created by `scripts/bootstrap-cicd.sh prod` in `eagle-edge`.
- What-if always reports one `Modify` on `originGroups/og-eagle-public/origins/storage`:
  `hostName` and `originHostHeader` "change" to an unevaluated `reference()` expression. What-if
  cannot resolve runtime `reference()`. The real value does not change.

## The nginx side (prod)

Applies to prod only; test's rproxy is scaled to 0, see § rproxy retirement (test).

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

Prod: see [[Rollback Procedures|Rollback-Procedures]] § eao-nginx. Short form:
`oc set env deploy/rproxy NGINX__EPIC__PROXY__ROOT=http://eagle-public:8080 -n 6cdc9e-prod`, then
revert `values-prod.yaml` on `master`. `deploy/eagle-public` stays at 3 replicas so the in-cluster
Service keeps endpoints.

Test: `oc scale deploy rproxy -n 6cdc9e-test --replicas=2` restores rproxy; see
[[Front Door Per-App Split|Front-Door-Per-App-Split]] for reverting the edge routes.

## Related

- [[Front Door Per-App Split|Front-Door-Per-App-Split]]
- [[Azure Migration Strategy|Azure-Migration-Strategy]]
- [[Reverse Proxy|Reverse-Proxy-Configuration]]
- [[Deployment Pipeline|Deployment-Pipeline]]
- [[Configuration Management|Configuration-Management]] — `/api/config`, including the dev/test
  access gate this edge does not enforce
