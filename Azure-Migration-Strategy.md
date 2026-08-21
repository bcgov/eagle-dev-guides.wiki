# Azure migration strategy

Where EPIC is going: eagle-public on Azure first, eventually the rest of Eagle, and eventually DEMI
serving the API that `eagle-api` serves today. This page is the sequencing and the constraints. For
the mechanics of the first step see [[Azure-Hosting-Cutover]]; for what DEMI is see [[Eagle-DEMI]].

## The one fact that sets the order

**`rg-demi-prod` contains a search service and nothing else** — `demi-search-prod` plus its private
endpoint. Measured 2026-08-21 against subscription `c4b0a8-prod` (`be5924ac`).

Everything else DEMI needs to *be* an API lives only in `c4b0a8-test`: `demi-api-test` (Functions),
`demi-cosmos-test`, `demi-foundry-test`, two storage accounts, the EventGrid system topics that
drive ingest, and the whole observability stack — 20 resources.

So "Eagle uses DEMI as its API" is not a near-term step and cannot be sequenced as though it were.
It is blocked on building a prod DEMI estate that does not exist.

## What follows: do not migrate eagle-api to Azure

If DEMI is going to replace `eagle-api`, porting Express + MongoDB onto Container Apps is work you
delete later. Leave `eagle-api` on OpenShift behind rproxy and let DEMI absorb its surface endpoint
by endpoint, once there is a prod estate to absorb it into.

The corollary matters just as much: **the static frontends do not have to wait for any of that.**
They are bundles on a CDN, they already work, and they are independent of where the API lives.

## Order

1. **eagle-public hosting cutover.** Technically complete and proven — CI publishes the bundle,
   purges the edge and smoke-tests it. Blocked only on business sign-off. See
   [[Azure-Hosting-Cutover]].
2. **eagle-admin.** Same static-bundle pattern, smaller blast radius, internal audience. The gotcha
   is Keycloak: a new origin needs its `redirect_uri` and `webOrigins` registered before the flip,
   not after.
3. **Build the DEMI prod estate.** The long pole — Cosmos, Functions, storage, ingest, EventGrid,
   observability. Nothing downstream of here can start until it exists.
4. **Move API surface to DEMI incrementally**, read paths first, each one a single rproxy upstream
   switch so it is revertible on its own.
5. **rproxy last.** It is the seam that makes every step above reversible. It only disappears once
   nothing behind it runs on OpenShift, at which point Front Door rules take over its routing.

## Why rproxy is the instrument, every time

The public hostname never moves. Each cutover is one upstream value in one ConfigMap, revertible in
a rollout — no DNS TTL to wait out, no certificate to re-issue. That is what made the search cutover
(2026-08-21) low-risk, and it is why rproxy is the last thing to move rather than the first.

## The part that is not a migration

Two things get called "moving eagle-api to DEMI" and are actually rewrites:

- **Cosmos NoSQL is not MongoDB.** Eagle's read model leans on aggregation pipelines —
  `addProjectLookupAggrs` in `api/helpers/aggregators.js` runs `$lookup`/`$unwind` against the
  `List` collection to populate `ObjectId` references such as `applicableRegulation`. There is no
  equivalent to port; it is redesigned around Cosmos's access patterns or it is denormalised at
  write time.
- **The write paths need a home first.** ENGAGE pushes comment periods into `eagle-api`
  (`POST`/`PUT`/`DELETE /api/commentperiod`) under a Keycloak service account. `eagle-api` cannot
  retire until those writes land somewhere, and DEMI has no equivalent surface today.

Scope both honestly before anyone calls step 4 a migration.

## Constraints that apply to every step

- **Azure has no dev.** Test (staging) and prod only. Two workflows per repo: test cuts a semantic
  tag and a draft release; prod deploys that tag and flips the draft to published.
- **Azure Static Web Apps is ruled out.** The Resource-Locations policy on `bcgov-managed-lz-live`
  has no region in common with the `staticSites` region list. Storage `$web` behind Front Door is
  the pattern instead.
- **Detection has to be built, not inherited.** Once `location /` points at Front Door, rproxy stays
  healthy when the Azure side fails — its readiness probe and `/nginx_status` are green because
  nginx is fine and only the upstream is gone. The whole site can 502 with nothing in OpenShift
  noticing. An external check on `https://projects.eao.gov.bc.ca/` matching **content, not status**
  is required before the flip. Where it runs is an operational decision, not a technical one.

## Related

- [[Azure-Hosting-Cutover]] — the eagle-public flip, its five preconditions and its runbook
- [[Search-Cutover]] — the search read path moving to Azure AI Search, the pattern proven first
- [[Eagle-DEMI]] — what DEMI is and does
- [[Architecture-Overview]] — the current, OpenShift-centred picture
