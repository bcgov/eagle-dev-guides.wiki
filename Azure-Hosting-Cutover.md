# Azure hosting cutover — eagle-public

**Status: DONE — cut over 2026-08-21 23:43 UTC (16:43 PDT).** `projects.eao.gov.bc.ca` now serves
its Angular bundle from Azure Front Door. eao-nginx `v2.7.14`, run `32537298295`. This page is the
runbook that was followed and the record of what it cost.

**What is live:** `nginx.epic.proxy.root` = `https://eagle-public-prod-aafug4ahavgzbvh9.a01.azurefd.net`.
rproxy still fronts everything, so `/api`, `/api/config`, `/admin/` and `/eagle-search/` are
unchanged and same-origin. Verified immediately after: all six paths 200, deep link 200,
`x-azure-ref` on the apex **and** on `www.projects.eao.gov.bc.ca`, shell `no-store`, hashed bundle
`immutable`, `/api/config` still 15 keys.

**Two things to know now that it is live:**

- **Rollback is `oc set env`, not a tag redeploy** — see the Rollback section, which was wrong on
  this page until 2026-08-21.
- **The site is now watched, but nothing is alerted.** The whole-site 502 mode described below went
  undetected from the flip until 2026-08-22, when the availability test was finally deployed by hand.
  It probes `https://projects.eao.gov.bc.ca/` every 300 seconds from five North American locations
  and fails when the response body does not contain `<app-root>`. There is deliberately **no action
  group and no metric alert** — `availabilityAlertEmail` is empty — so results are recorded and
  nobody is told. Turning alerting on is one repository variable and one redeploy; see
  the **Availability monitoring** section below.

Not to be confused with the [[Search Cutover|Search-Cutover]], which moved the search *backend* and
is done. This moves who serves the HTML.

> **This page was substantially wrong until 2026-08-21.** A second investigation that day found that
> most of the blockers listed here had been closed, that two statements would have caused an outage
> if followed, and that production had moved on from what several repo comments still described.
> Corrections are marked inline. If you are reading a cached copy, re-read the rollback section.

## The instrument

```
today:  router → route/prod-external → rproxy → location / → http://eagle-public:8080   (pods)
after:  router → route/prod-external → rproxy → location / → https://eagle-public-prod-aafug4ahavgzbvh9.a01.azurefd.net
```

DNS never moves. The public hostname keeps resolving to the OpenShift router, `route/prod-external`
keeps terminating TLS with its own certificate, and no Helm operation in the cutover can touch that
object. There is no propagation to wait out and no certificate to re-issue.

### The hostname, and the typo that hides

`eagle-public-prod-aafug4ahavgzbvh9.a01.azurefd.net` — **zone code `a01`**. Azure's documentation
uses `z01` in its examples and the two test-estate endpoints are `a02`; the code is assigned per
profile and must be read from Azure, never composed by hand.

A `z01` typo is worse than a broken hostname, because it is not broken. It resolves —
`150.171.110.146`, via the `*.z01.azurefd.net` Traffic Manager wildcard — completes TLS, and returns
a 404 page. Since nginx resolves `proxy_pass` once at config load, that 404s every page on the site
while `/nginx_status` and the readiness probe both stay green.

## What is already done

Four of the five blockers this page originally listed are closed. Recorded here because the closures
are not obvious from the diffs.

### `$web` holds the right bundle — CLOSED

It no longer holds the hand-built smoke artefact. Run `32506947684` (2026-08-21T17:12Z, commit
`e06d5839`) published a CI build; `index.html`, `env.js` and `main-B5FTTDT6.js` all carry that run's
timestamps.

**The asset hashes still do not match the pods, and chasing that is a trap.** `yarn.lock` resolves
196 packages differently between `v2.7.28` and `azure-prod-preview` (Angular 21.0.8 vs 21.0.9), so
the bundle hash differs by construction. What matters is that the **application source** matches:
`git diff v2.7.28 origin/azure-prod-preview -- src/` is two files, and every hunk is comment prose or
the two vestigial `PREVIEW_GATE*` globals that nothing reads. No feature ships and none is withdrawn.
Treat the flip as a release of a different build, not as a copy of the running one.

### The blobs carry correct `Cache-Control` — CLOSED

| file | pod sends | Front Door sends |
|---|---|---|
| `index.html`, `env.js` | `no-cache, no-store, must-revalidate` | `no-cache, no-store, must-revalidate` |
| `*-[hash].js` / `.css` | `max-age=31536000, public, immutable` | `public, max-age=31536000, immutable` |

Measured on the live endpoint. AFD reports `x-cache: PRIVATE_NOSTORE` on the shell and
`x-cache: TCP_HIT` on hashed bundles.

**CORRECTION, 2026-08-21.** An earlier version of this page called the workflow's `$nostore` batch a
live bug. That was wrong, and the mistake is instructive. The headers were stripped by a **hand
`az storage blob upload-batch` of a smoke bundle** that passed no `--content-cache-control`.
`az storage blob upload-batch` exits 0 when a file fails its precondition, and nothing read the
result back, so a silent header loss looked like a workflow defect for a day. The workflow now
asserts Cache-Control by querying the **blob** afterwards, which no cache can answer for. Any manual
upload to `$web` must pass `--content-cache-control` or it silently undoes this.

### `location /public` and `location /lib` — CLOSED, by deletion

Both blocks are gone as of eao-nginx commit `5971894` (PR #36). All three paths returned a
byte-identical Angular shell (md5 `0f0e86926b29`, measured on prod), so they now reach `location /`
instead — same upstream, same URI, same response body. One behaviour change, **in dev and test
only**: `/lib` was anonymously reachable because the old block carried no `${HTTP_BASIC}`, and it now
inherits `location /`'s basic auth. Production has basic auth disabled, so nothing changes there.

### The nginx work is merged — CLOSED, but see the gap below

`origin/feat/root-external-https-upstream` was rebased and merged as `5971894`. `master` is now
`v2.7.12` plus that one commit.

### Security headers do not regress — CLOSED

They do stop coming from the pod's nginx (`eagle-public/Dockerfile`) and start coming from the Front
Door `securityheaders` rule, but the values were reconciled. Measured header-for-header, the only
difference is that the AFD policy **adds** `base-uri 'self'`, which the pod policy lacks. That is a
tightening, and it is compatible with `index.html`'s `<base href="/">`. `frame-ancestors 'none'` and
`X-Frame-Options: DENY` are unchanged, so nothing that frames the site today breaks.

Worth naming in the change record anyway: the header's *owner* changes even though its value barely
does.

## The gap that is still open

**No released tag contains `5971894`.** `git tag --contains 5971894` is empty, and
`deploy-to-prod.yaml` only accepts `vN.N.N`. Repointing `ROOT` on the currently-deployed `v2.7.12`
image would:

- open the HTTPS upstream **with no SNI** — Front Door answers with a `*.azureedge.net` certificate,
  which passes only because `proxy_ssl_verify` is also off; and
- leave `location /public` proxying to `NGINX__EPIC__PROXY__PUBLIC` (the OpenShift pod, which the
  cutover does not repoint), serving two different shells with mismatched asset hashes on one site.

So `v2.7.13` must be cut from `master` and deployed **before** the values change, not with it.

## The nginx directives, and why they are a set

```nginx
location / {
  proxy_pass ${NGINX__EPIC__PROXY__ROOT};        # must be https://, never http://
  proxy_ssl_server_name on;                      # without SNI, AFD serves *.azureedge.net
  # If enabling verification — all three or none:
  # proxy_ssl_verify on;
  # proxy_ssl_trusted_certificate /etc/ssl/certs/ca-certificates.crt;
  # proxy_ssl_verify_depth 3;                    # AFD chain: leaf + 2 intermediates + root
}
```

Measured on nginx 1.27-alpine, the version prod runs: `verify on` at nginx's **default depth of 1**
→ **502**, `upstream SSL certificate verify error (19: self-signed certificate in certificate
chain)`. Depth 3 → 200. Verification stays off at cutover; turning it on is its own change.

`ROOT` must be `https://`. The AFD route has `httpsRedirect` enabled, so an `http://` value would
emit a 307 to the azurefd hostname that reaches the browser and takes the public off
`projects.eao.gov.bc.ca` entirely.

### Never set `Host $host`

Nothing sets a `Host` header today, so nginx sends `$proxy_host` — the AFD hostname, which is what
Front Door routes on. Measured:

```
Host: projects.eao.gov.bc.ca            → 421 Misdirected Request
Host: eagle-public-prod-….azurefd.net   → 200
```

`proxy_set_header Host $host` is the reflex fix someone applies during an incident, and it is a
guaranteed outage. It only becomes correct once `projects.eao.gov.bc.ca` is attached to the endpoint
as a custom domain. **A 421 during the window means someone did this.**

## The risk with no fix, only a runbook

**nginx resolves the upstream name once, at config load.** There is no `resolver` anywhere, and
`proxy_pass` holds a literal name rather than a variable, so nginx never re-resolves. The Front Door
hostname sits behind Azure Traffic Manager on a **10-second TTL**.

If that address moves, **the entire public site 502s** — not one endpoint — with no self-healing.
Neither `/nginx_status` nor the readiness probe notices, because rproxy itself is healthy. Recovery
is `oc rollout restart deploy/rproxy`.

The host also has an **AAAA record** the cluster cannot reach, and nginx round-robins every address
resolved at startup, so expect `connect() to [2603:…]:443 failed (101: Network unreachable)` in the
error log, each retried to v4. Noise, not an outage.

**CORRECTION, 2026-08-21.** This page previously claimed `proxy_cache globalcache` on that block
"becomes dead weight" because "Front Door sends no Cache-Control". Both halves are now false. AFD
delegates caching to the origin, the origin sets headers correctly (see the table above), and nginx
has no `proxy_cache_valid` — so nginx caches exactly what the origin marks cacheable and refuses the
`no-store` shell. Staleness window for `index.html` after a deploy: **zero, at both layers**. Nobody
needs to purge nginx.

### Nothing detects any of this

Both rproxy probes hit `/nginx_status`, which is `stub_status on` and never touches an upstream.
There is no ServiceMonitor, no synthetic check and no uptime monitor in either repository or the
Azure subscription. The cutover creates a whole-site outage mode whose only current detection is a
member of the public phoning in.

The fix was written and then reverted as premature (`c4d6dd10`, `azure/modules/availability.bicep`,
175 lines) — reasoning that is now spent. Restore it, point it at the **public** hostname so it
records a pre-cutover baseline, and match on *content*, not just status. Note it cannot ship through
CI until the infra workflow's RBAC is fixed (below).

## Things that appear in no other document

- **No upstream keepalive.** `location /` never sets `proxy_http_version 1.1` and there is no
  keepalive pool. This costs nothing today against a plaintext ClusterIP; against an HTTPS origin it
  becomes a full TLS handshake per request, per asset, per user.
- **Capacity inverts.** The static-asset path moves off an autoscaled 3–6 pod deployment onto two
  fixed 250m-CPU proxies with `autoscaling.enabled: false` and no PodDisruptionBudget — while adding
  the handshake above. No metrics are scraped from rproxy, so there is no baseline. This is the most
  likely day-one surprise.
- **`assets/*` ships `no-cache`** (3.2 MB, not content-hashed because `angular.json` sets
  `outputHashing: 'bundles'`), so neither AFD nor nginx caches it and every request traverses to
  Azure. Latency and egress, not correctness.
- **Angular routes containing a dot return 404.** The AFD `spafallback` rule is extension-keyed
  (`UrlFileExtension LessThanOrEqual 0`), so a dotted path gets no rewrite. The page still boots —
  only the status differs — but it breaks crawlers, SEO, and any status-only uptime check.
- **`www.projects.eao.gov.bc.ca`** has its own certificate-bearing Route to rproxy and follows the
  flip automatically. It appears in no plan, no values file and no verification list.
- **The OpenShift `Deploy to Prod` pipeline stays runnable** afterwards, gated by nobody, and will
  produce a green run that changes nothing a user sees. Meanwhile the pipeline that *does* matter is
  gated on one named reviewer and has no button — `deploy-azure-prod.yaml` has no `workflow_dispatch`
  by design, so an empty commit is how you re-run it.
- **The infra workflow cannot preview or apply, and the obvious fix does not exist.**
  `deploy-azure-infra-prod.yaml` fails on every push with `AuthorizationFailed`; the CI identity has
  no resource-group-scoped role at all. Granting it Contributor is not possible: an ABAC condition on
  the `c4b0a8` management group's Owner assignment denies assigning six role-definition GUIDs by
  name — Owner, Contributor, User Access Administrator, RBAC Administrator and two custom roles. That
  is a landing-zone guardrail against privilege escalation, measured 2026-08-22. See
  **Availability monitoring** below for what to do instead.

## Sequence

1. **Cut eao-nginx `v2.7.13` from `master` with `ROOT` unchanged.** Deploy test, then prod. This
   lands `5971894` while `root` still points at the in-cluster Service, so every `proxy_ssl_*`
   directive stays inert and hosting does not move. Keeping it separate makes the flip a one-line
   diff and makes any `v2.7.13` misbehaviour unambiguous.

   Do **not** clean up `HTTP_BASIC2`, `USERNAME2`, `PASSWORD2` or `NGINX__EPIC__PROXY__PUBLIC` from
   `deployment.yaml`. Every tag `v2.7.7`–`v2.7.12` still expands them, and envsubst leaves an unset
   variable literal, which nginx rejects with `[emerg] unexpected "}"`. They are what keeps rollback
   possible.

2. **Restore the availability test and deploy it against the public hostname**, so the baseline is
   recorded on the OpenShift path. Blocked on the infra RBAC grant, or run the deployment by hand.
   *This did not happen before the flip.* It was deployed by hand on 2026-08-22, so no pre-cutover
   baseline exists and the first recorded data is already Front Door serving the site.

3. **Rehearse on test.** Point test's `nginx.epic.proxy.root` at an Azure origin and exercise the
   full surface. Test's rproxy has `httpBasic.enabled: true`, so the rehearsal is not publicly
   reachable.

   Caveat: the test estate's bundle bakes **absolute** `API_PATH` / `SEARCH_API_PATH` /
   `ANALYTICS_API_URL`, so pointing at it as-is rehearses the plumbing but never exercises
   `/api/config`, relative `/api`, or the CSP's `connect-src 'self'` — the three things the prod
   design rests on. Publish a prod-shaped bundle to the test estate first, or point test's root at
   the prod endpoint.

4. **Republish the prod bundle from CI** and confirm the origin headers. `deploy-azure-prod.yaml` has
   no `workflow_dispatch`, so an empty commit to `azure-prod-preview` is the trigger. The AFD purge
   is asynchronous — the command returning is not the purge completing — and the smoke test budgets
   20 minutes for the edge to catch up.

5. **The flip.** Change `nginx.epic.proxy.root` in `helm/rproxy/values-prod.yaml` to
   `https://eagle-public-prod-aafug4ahavgzbvh9.a01.azurefd.net` (no trailing path), merge to
   `master`, run eao-nginx **Deploy to Prod** at `v2.7.13`.

6. **Hold.** Do not touch the eagle-public Deployment and do not delete the OpenShift pipeline yet.

### What actually happened on the day

- Steps 1 and 5 were the only ones executed. `v2.7.13` shipped `5971894` with `root` unchanged and
  was verified on test and prod; `v2.7.14` carried the one-line `root` change and was the flip.
- **The first `Deploy to Prod` failed** on `dial tcp 142.34.194.119:6443: i/o timeout` — ten login
  attempts over seven minutes, the Silver API unreachable from GitHub's runners. This happens
  periodically and is not a signal about the change. `gh run rerun <id> --failed` succeeded.
- That failure exposed a real hazard worth remembering: **`Tag Image for Prod` runs and succeeds
  before the deploy job**, and `deploy/rproxy` carries an image trigger on `rproxy:prod`, so the
  image can roll while Helm never applies. It was benign here only because `git diff v2.7.13
  v2.7.14` touches nothing the image contains — values and workflow only. Check that before
  assuming a failed deploy left nothing behind.
- Steps 2, 3 and 4 were NOT done at the time. There was no test-side rehearsal, and the bundle live
  on `$web` is still the one from run `32506947684` rather than a fresh republish. The availability
  test was shipped the following day — see **Availability monitoring** below.

### The flash on first load is not Front Door

Measured after the cutover, because it was the first thing anyone noticed. `src/index.html` is
byte-identical between `v2.7.28` (what the pods served) and the Azure branch — `git diff` on that
file is empty. The sequence is: the browser paints `--bc-gray-light` (`#f7f8fa`) from the inline
critical CSS, `<app-root></app-root>` is empty with no SSR and no splash, then `env.js` (blocking,
in `<head>`) → polyfills → `main-*.js` (980 KB) → Angular boots → `ConfigService.init()` **awaits**
`/api/config` → first render. `styles-*.css` is deliberately deferred with
`media="print" onload="this.media='all'"`, so full styling swaps in after first paint.

Front Door adds no measurable latency to it: shell TTFB through rproxy measured 0.384-0.415s against
0.416-0.424s hitting the AFD endpoint directly. The one Azure-specific difference is `assets/*`
shipping `no-cache`, so the BCSans fonts re-fetch — but they are preloaded with `font-display: swap`,
which is a font swap rather than a blank screen.

## Verification

- `curl -sI https://projects.eao.gov.bc.ca/` → 200 **carrying `x-azure-ref`**, and not a 301.
- `index.html` returns `no-store`; a hashed asset returns `immutable`.
- `/api/config` still 200 from eagle-api, still 15 keys.
- Deep links load. SPA fallback moves from nginx `try_files` to Front Door's extension-keyed
  `spafallback` rule — **an Angular route containing a dot is the shape most likely to differ**, and
  will return 404 on a page that renders.
- `/admin/`, `/api/`, `/eagle-search/` and the TLS certificate all unchanged. `/public` and `/lib` no
  longer exist as separate blocks — they resolve through `location /` and return the same body.
- `www.projects.eao.gov.bc.ca` behaves identically. It follows the flip automatically and is easy to
  forget.

## Availability monitoring

Deployed 2026-08-22, by hand, one day after the flip. Nothing watched the site in between.

**What it is.** `azure/modules/availability.bicep` in `bcgov/eagle-public` creates three resources in
`rg-eagle-public-prod`: a Log Analytics workspace (`eagle-public-logs-prod`), a workspace-based
Application Insights component (`eagle-public-insights-prod`), and a standard availability test
(`eagle-public-availability-prod`). The test issues one HTTP GET to
`https://projects.eao.gov.bc.ca/` every 300 seconds from five North American probe locations — there
is no Canadian location, so West US is the closest — and fails when the response body does not
contain `<app-root>`.

**Why the content check and not a status check.** rproxy answers even when its upstream is gone. A
status-only check passes while the site is unusable, which is precisely the failure mode the cutover
created. The target is the public hostname rather than the `*.azurefd.net` endpoint for the same
reason: checking the endpoint would pass while the name users type was broken.

**What it honestly proves.** The shell was served from a working origin through a working edge. It
runs no JavaScript, so it does not prove the application boots, that `/api/config` resolved, or that
any data rendered. That is still the difference between "the site is gone" and "the site is up".

**Alerting is OFF, deliberately.** `availabilityAlertEmail` is empty, and the module's
`if (!empty(alertEmail))` guards drop the action group and the metric alert, so results are recorded
and nobody is notified. This is a supported state, not a broken deploy — but it means an empty
availability blade is the only symptom of anything going wrong with the test itself. To turn
alerting on:

    gh variable set AVAILABILITY_ALERT_EMAIL --repo bcgov/eagle-public --body '<address>'

then redeploy. A shared mailbox beats a personal address for a severity-1 alert.

**Public ingestion had to be opened first.** The component shipped with
`publicNetworkAccessForIngestion: 'Disabled'`, written to prevent surprise telemetry. That setting
admits only networks joined to an Azure Monitor Private Link Scope, and there is no AMPLS here — so
it blocked the availability probe fleet, which writes over the public internet, and it would have
failed silently. Flipped to `'Enabled'` in eagle-public `93f79da2`; results appeared within five
minutes.

**It has been proven able to go red.** Green checks that have never failed prove nothing. The
`ContentMatch` was PUT to a string the page does not contain; all five locations failed within eight
seconds with `The required text '...' did not appear in the response.`, and re-running
`az deployment group create` restored them to passing. Restore from the template, never by hand-
PATCHing the value back — the template is the source of truth.

**Deploying and previewing it.** CI cannot. `deploy-azure-infra-prod.yaml` fails on every push with
`AuthorizationFailed`, because the CI identity holds only resource-scoped grants and
`az deployment group what-if` needs `Microsoft.Resources/deployments/whatIf/action` at group scope.
Contributor cannot be granted to fix that — see the ABAC condition described above. The honest fix is
a custom role carrying `*/read` plus that one action, scoped to the group;
`Microsoft.Authorization/roleDefinitions/write` is not on the deny-list, so it is creatable today.
Until it exists, run the preview and the apply by hand:

    az deployment group what-if -g rg-eagle-public-prod \
      -f azure/main.publicprod.bicep -p azure/main.publicprod.bicepparam
    az deployment group create -g rg-eagle-public-prod \
      -f azure/main.publicprod.bicep -p azure/main.publicprod.bicepparam

**One `Modify` in that what-if is an artifact, and it lands on the live site's origin.**
`originGroups/og-eagle-public/origins/storage` always reports `hostName` and `originHostHeader`
changing to an unevaluated `[replace(replace(reference(...)))]` expression. What-if cannot resolve a
runtime `reference()`. The real value is `eaglepubprodrhj3zycszo6j.z9.web.core.windows.net` and it
does not change. Expect it every time — and do not let it train anyone to skim the delta.

**What still has no detection.** Both rproxy probes hit `/nginx_status`, which never touches an
upstream, so OpenShift still notices nothing when the site is down. That is by design: a readiness
probe that reached through to Front Door would make rproxy unready during a Front Door outage,
taking `/api`, `/admin/` and `/eagle-search/` down with the frontend. Watching from outside is the
right place for this check.

## Rollback

**CORRECTION, 2026-08-21. The rollback this page previously documented does not work.** It said
"redeploy `v2.7.12`". The deploy job's `actions/checkout` step has **no `ref:`**, so the Helm *chart*
renders from `master` HEAD while `--set image.tag=prod` selects the tagged *image*. Redeploying an
older tag therefore rolls the image back and **leaves the Front Door value in place** — which is the
one combination that is actively broken: an HTTPS upstream with no SNI, and `location /public`
resurrected pointing at the pods.

Correct rollback, fastest first:

1. **`oc set env deploy/rproxy NGINX__EPIC__PROXY__ROOT=http://eagle-public:8080 -n 6cdc9e-prod`.**
   It is a plain env var sourced from values — not a ConfigMap, not a Secret — with 2 replicas and a
   surge-first rolling update, so this is **30–60 seconds** and needs no CI, no GitHub and no Azure.
   Blast radius is one field affecting `location /`; every other block keeps its in-cluster upstream.

   Its cost is Helm drift: the next `helm upgrade` from **any** rproxy deploy, even an unrelated
   eguide password change, silently re-applies the Front Door value. Revert `values-prod.yaml` on
   `master` in the same window.

2. **`helm rollback rproxy <previous revision>`** — 2–3 minutes, 10 revisions retained. Works
   cleanly for this release, but its blast radius is the whole release, not just `ROOT`.

The pods keep running throughout. **Do not scale down `deploy/eagle-public`** until the Azure path
has held for weeks — the env-var rollback only works while that Service has endpoints, and scaling to
zero turns 30 seconds into a rebuild.
