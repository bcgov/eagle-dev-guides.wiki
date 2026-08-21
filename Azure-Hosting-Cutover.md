# Azure hosting cutover — eagle-public

**Status: NOT STARTED. Needs business approval.** `projects.eao.gov.bc.ca` is served by three
eagle-public pods in `6cdc9e-prod`. This page is what a four-agent read-only investigation
(2026-08-21) found about moving that to the Azure Front Door estate — **21 blockers**, several of
which are invisible from the change itself.

Not to be confused with the [[Search Cutover|Search-Cutover]], which moved the search *backend* and
is done. This moves who serves the HTML.

## The instrument

```
today:  router → route/prod-external → rproxy → location / → http://eagle-public:8080   (pods)
after:  router → route/prod-external → rproxy → location / → https://eagle-public-prod-….azurefd.net
```

DNS never moves; the public hostname keeps resolving to the OpenShift router. Rollback is redeploying
the previous rproxy tag, with no propagation to wait out. That much is genuinely simple. The rest is
not.

## Five things that must be true before the flip

### 1. `$web` holds the wrong bundle

It currently holds a hand-built smoke artefact from the search-cutover session
(`configEndpoint = false`, `SEARCH_API_PATH` frozen in). It is not merely stale — **Azure is serving a
different build than production**: `main-N4HVSXEQ.js` on Front Door vs `main-R2IVE2DY.js` on the pods.

Republish from CI. **But the asset hashes cannot be made to match, and chasing that is a trap.** The
workflow's ancestry guard requires all of `origin/develop`, and develop carries dependency bumps the
production release line does not:

```
origin/release/prod-search-no-public124   @angular/core 21.0.8    ← what prod runs
origin/azure-prod-preview / develop       @angular/core 21.2.20
```

Different Angular, different bundle, different hash — prod serves `main-R2IVE2DY.js` at 970,003
bytes against 979,515 locally. What *can* be verified, and is the real check, is that the
**application source** matches: `git diff origin/release/prod-search-no-public124 <branch> -- src/`
shows only comments and inert config lines, and `styles-*`, `scripts-*`, `polyfills-*` hashes already
match production.

### 2. The blobs carry no `Cache-Control`, and that breaks rollback

| file | pod sends today | Front Door sends |
|---|---|---|
| `index.html`, `env.js` | `no-cache, no-store, must-revalidate` | **nothing** |
| `*-[hash].js` / `.css` | `max-age=31536000, public, immutable` | **nothing** |

Two regressions at once. The shell becomes eligible for browser heuristic caching, so a deploy can
strand users on a stale shell with stale runtime config — and **a rollback would not reach browsers
that already cached the Azure index**. Separately, year-long immutable asset caching is lost, so every
visit revalidates every bundle.

**CORRECTION, 2026-08-21.** An earlier version of this page called the workflow's `$nostore` batch a
live bug. That was wrong, and the mistake is instructive. The headers were stripped by a **hand
`az storage blob upload-batch` of a smoke bundle at 01:21:35Z** that passed no
`--content-cache-control`. Evidence: 46 of 48 blobs carry that timestamp and `cacheControl: None`;
the only two with headers are CI blobs from 08-17 — and both are `main-*.js`, an `$immutable`-class
file whose content-hashed name the hand upload did not reuse. That coincidence is the whole reason it
looked like `$immutable` landed and `$nostore` did not. The last CI run's log shows the `$nostore`
batch uploading `1/1: "index.html"` and succeeding.

**The real lesson is not about the batch.** `az storage blob upload-batch` exits 0 when a file fails
its precondition, and nothing read the result back, so a silent header loss looked like a workflow
defect for a day. The workflow now asserts Cache-Control by querying the **blob** afterwards, which
no cache can answer for. Any manual upload to `$web` must pass `--content-cache-control` or it
silently undoes this.

### 3. `location /public` will white-screen

`NGINX__EPIC__PROXY__PUBLIC` still points at `http://eagle-public:8080`. Changing `ROOT` alone leaves
that block serving from a pod whose assets now come from Azure. Decide its fate — repoint or delete —
**in the same change**. Same question for `location /lib`.

### 4. The nginx work exists but the branch is stale

`origin/feat/root-external-https-upstream` carries the right directives for `/` and `/lib`, but is
**5 commits behind master and its values-file diff reverts merged work**. Rebase and keep only the
`conf.d/server.conf.tmpl` hunks.

### 5. Security headers regress at the instant of the flip

They stop coming from the pod's nginx (`eagle-public/Dockerfile`) and start coming from the Front Door
`securityheaders` rule. **Permissions-Policy loses 4 of its 7 directives, and CSP gains
`https://unpkg.com` in `connect-src`.** Edit the rule to the pod's values *before* the flip.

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
chain)`. Depth 3 → 200.

It returns 200 today without SNI only because `proxy_ssl_verify` is also off, so nobody checks the
mismatched name. That stops being true the day verification is enabled or a custom domain is attached.

### Never set `Host $host`

Nothing sets a `Host` header today, so nginx sends `$proxy_host` — the AFD hostname, which is what
Front Door requires. Measured:

```
Host: projects.eao.gov.bc.ca            → 421 Misdirected Request
Host: eagle-public-prod-….azurefd.net   → 200
```

`proxy_set_header Host $host` is the reflex fix someone applies during an incident, and it is a
guaranteed outage. It only becomes correct once `projects.eao.gov.bc.ca` is attached to the endpoint
as a custom domain.

## The risk with no fix, only a runbook

**nginx resolves the upstream name once, at config load.** There is no `resolver` anywhere, and
`proxy_pass` holds a literal name rather than a variable, so nginx never re-resolves. The Front Door
hostname sits behind Azure Traffic Manager on a **10-second TTL**:

```
eagle-public-prod-….azurefd.net.  34  CNAME  mr-a01.tm-azurefd.net.
mr-a01.tm-azurefd.net.            10  A      150.171.110.145
```

If that address moves, **the entire public site 502s** — not one endpoint — with no self-healing.
Neither `/nginx_status` nor the readiness probe notices, because rproxy itself is healthy. Recovery is
`oc rollout restart deploy/rproxy`.

Two consequences of the same root:

- The host also has an **AAAA record**, and nginx round-robins every address resolved at startup, so
  some requests attempt IPv6 the cluster may not reach — observed as
  `connect() to [2603:…]:443 failed (101: Network unreachable)`, retried to v4. Confirm IPv6 egress
  from an rproxy pod before the window.
- **`proxy_cache globalcache` on that block becomes dead weight.** Front Door sends no
  `Cache-Control`, so nginx caches nothing — and there is no `proxy_cache_use_stale` safety net,
  unlike `location = /api/config`, which was given one deliberately.

**Nothing currently detects this failure.** Put an external synthetic check on
`https://projects.eao.gov.bc.ca/` that matches *content*, not just status, before the flip.

## Sequence

1. Rebase `azure-prod-preview` onto the release line so CI publishes a bundle matching prod. Its
   ancestry guard currently **fails** — merge `origin/develop` **into** the branch, never the reverse.
2. Publish via CI; fix the `$nostore` cache-header batch; verify `env.js` has `configEndpoint = true`,
   no baked `SEARCH_API_PATH`, and matching asset hashes.
3. Fix the Front Door `securityheaders` rule to the pod's header values.
4. Add blob publish + `az afd endpoint purge` to the deploy workflow — **no pipeline does either
   today**, so updating the blob alone does not publish. *(Done and proven end-to-end on
   2026-08-21: run 32506947684, purge and smoke both green.)*

   **The CI identity needs `CDN Profile Contributor`, not `CDN Endpoint Contributor`.** The latter
   grants `Microsoft.Cdn/profiles/endpoints/*` — *classic* CDN. Front Door Standard purges through
   `Microsoft.Cdn/profiles/afdEndpoints/purge/action`, a different resource type, so that role fails
   at **any** scope and the error says only `AuthorizationFailed` over the endpoint's resource ID.
   That message reads like a scope problem and is not one: re-granting the same role at profile
   scope fails identically. No built-in role is narrower for an AFD purge, so scope the profile
   contributor assignment to the single profile. Grant on `eagle-edge-prod` is
   `6f95d867-6959-4205-87fd-c05de9f2ddea`.
5. Cut eao-nginx `v2.7.13` from the rebased branch with `ROOT` and `PUBLIC` both resolved. Test first.
6. Delete the `api-passthrough` route and `og-eagle-backend` origin group — dead config afterwards,
   and it stops a 120s health probe pointed at prod.

## Verification

- `curl -sI https://projects.eao.gov.bc.ca/` → 200 **carrying `x-azure-ref`**, and not a 301.
- `index.html` returns `no-store`; a hashed asset returns `immutable`.
- `/api/config` still 200 from eagle-api; `check-frontend.py --expect eagle-search` still passes.
- Deep links load. SPA fallback moves from nginx `try_files` to Front Door's extension-keyed
  `spafallback` rule — **an Angular route containing a dot is the shape most likely to differ.**
- `/admin/`, `/public`, `/lib` and the TLS certificate all unchanged.
- **Rollback:** redeploy `v2.7.12`. The pods keep running throughout; do not scale them down until the
  Azure path has held for weeks.
