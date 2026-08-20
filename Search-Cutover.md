# Search cutover — running record

**Status: in progress. Nothing user-visible has changed in production.** Prod still serves search
from eagle-api/Mongo; the kill switch is empty and the Azure path is not reachable there.

What this tracks: moving EPIC's search onto **DEMI's Azure AI Search**, with `eagle-search` as the
query and ingest layer, and DEMI supplying the extracted document text. For how search works today
see [[Eagle Search|Eagle-Search]]; this page is the state of the move.

Update this page as steps land. It is the answer to "where did we get to".

---

## Where things stand

| Phase | State | Evidence |
|---|---|---|
| Code merged | **done** | 8 PRs — eagle-search #17 #18 #16 · eagle-demi #114 #115 · eao-nginx #33 #34 · eagle-public #797 |
| 0 · test exercises the path | **done** | `/api/config` → `/eagle-search`; proxied search 200 |
| 0b · typesense sweep | **part done** | docs and skills done; live objects outstanding |
| 1a · rehearse cross-service grant | **done** | 404 not 403 — see below |
| 1b · stand up `demi-search-prod` | **done** | `rg-demi-prod` created 2026-08-20 — see below |
| 1c · deploy to prod | **in progress** | `v0.2.0` tagged; blocked on one `oc tag` — see below |
| 1d · repoint prod, refill | not started | Daniel's |
| 2 · backfill chunk corpus | not started | prod holds **0 chunks** today |
| 3 · leak-suite gate | **rehearsed** | 6 pass / 0 fail / 3 skip against test, 2026-08-20 |
| flip | **not this round** | deliberately out of scope |

## Production, as measured

Anonymous, through `eagle-search-api-prod`:

| dataset | prod | eagle-api prod |
|---|---|---|
| Project | 358 | 358 |
| Document | 61,581 | 61,605 |
| DocumentChunk | **0** | n/a |

The 24-document gap is **correct** — eagle-search withholds public documents whose parent project is
not public, a cascade eagle-api does not have. Lower is right; higher would be a stop-ship.

The zero is the whole point of the cutover. There is no extractor in prod, so document-content search
does not exist there yet.

**Prod is running 2026-08-18 code.** The App Service has exactly one deployment ever (`OneDeploy`,
2026-08-18T21:01Z) and the worker is on `v0.1.0` = `04e3fdf`. Every #17 fix is inert in production.

## Done

**Merged, and what actually deployed.** eagle-search deploys to *staging* on every push to `main`, so
#17's fixes are already live in test — both jobs green. eagle-demi's staging deploy is path-filtered
and matched nothing, and eao-nginx's prod deploy is dispatch-only. So: test moved, prod did not.

**Test now exercises the path.** It had been dark and nobody noticed: `cm/rproxy-config` said
`SEARCH_API_PATH: "/eagle-search"` while `/api/config` — served by eagle-api from Mongo since
v2.10.63 — returned `""`. Nothing compares the two. The live switch is the Mongo `Config` document.

**The cross-service grant works.** This was the one thing in phase 1 that had never been done
anywhere in the estate: can eagle-search's App Service authenticate to a search service owned by a
different team's identity? Rehearsed in test by granting `eagle-search-identity-test` Search Index
Data Contributor on `demi-search-test` and repointing. The answer, from the service log:

```
HTTP 404 {"error":{"code":"","message":"The index 'eagle-projects' for service 'demi-search-test' was not found."}}
```

**404, not 403** — authenticated, then failed on a missing index, which is expected because
`demi-search-test` holds no `eagle-*` indexes. Reverted afterwards and the rehearsal grant removed.

**Typesense docs.** The `eagle-typesense` skill was still written in the present tense and loaded into
every agent in the workspace — deleted, both copies. `CLAUDE.md` and `.agents/AGENTS.md` corrected
where they disagreed with each other and with the code. [[Local Development|Local-Development]]'s
search section is rewritten: it had been telling developers to `docker compose` a Typesense container
and port-forward a Service that no longer exists.

## Two findings that change how phase 1d must be done

Both came out of the rehearsal, and the plan was wrong about both.

**1. An app-setting change does not take effect until the app is restarted.** `SEARCH_ENDPOINT` was
changed and ARM showed the new value immediately, but the app served the *old* endpoint's data for
over two minutes. `config()` reads `process.env` per call, which is not enough — the running worker
holds a stale environment until it is restarted.

**2. After a restart there is a ~60-second window where the app lies.** Reproducible:

| window | behaviour |
|---|---|
| 0–20s | the **old** worker still answers, with old data |
| ~20–40s | nothing at all — HTTP 000, not an error |
| ~40–60s | new configuration in effect |

`/health` returns 200 throughout, because it is local and never touches the network. **It is not a
readiness signal for search.**

This was caught by a control experiment — setting `SEARCH_ENDPOINT` to a deliberately nonexistent
service and still getting results back, which proved the reads were stale. Two earlier readings of
"it works" were wrong.

**So phase 1d is:** scale the worker to 0 → change the setting → **restart explicitly** → wait for the
000 transition → verify. Verification inside the first minute is meaningless, and would show the old
counts and read as success.

## 1b — `demi-search-prod` exists

Deployed 2026-08-20 into a new `rg-demi-prod` in `c4b0a8-prod`, from
`eagle-demi/azure/modules/ai-search.bicep` with `azure/ai-search.prod.bicepparam`. **The module
directly, never `azure/main.bicep`** — that root template stands up Cosmos, Foundry, an App Service
and the static site unconditionally.

`what-if` showed three creates and nothing else, and that is what landed:

| resource | state |
|---|---|
| `demi-search-prod` | `basic`, 1 replica, 1 partition, `publicNetworkAccess: Disabled`, `disableLocalAuth: true`, `semanticSearch: disabled` |
| `pe-demi-search-prod` | **Approved**, 10.46.50.38, in the existing `c4b0a8-prod-cond-ext-pe-subnet` |
| role assignment | **Search Index Data Contributor** for `20211fb1-…` (`eagle-search-identity-prod`) |

All five Cost Management tags are on the group and on both resources. The param file had passed
`tags = {}`, which no policy would have caught — `c4b0a8-prod` has four assignments, all Defender —
so it would have landed untagged on a bill DEMI shares (eagle-demi#115).

**It holds no index and no data, and nothing points at it.** `eagle-search-api-prod` still queries
`eagle-search-prod`. The Basic meter (~100 CAD/month, fixed) runs from creation regardless.

**Private DNS arrived on its own, ~8 minutes later.** The landing zone attaches the zone group by
policy, not by template, and the deployment returns before it happens — so for those eight minutes
the endpoint existed and its name did not resolve, which in 1d would have looked like a
name-resolution failure rather than the timing artefact it is. It is now present as
`deployedByPolicy`, with an A record for 10.46.50.38 in the central DNS subscription's
`privatelink.search.windows.net`. Worth re-checking after any future endpoint is created:

```bash
az network private-endpoint dns-zone-group list -g rg-demi-prod --endpoint-name pe-demi-search-prod
```

### Why DEMI gets a second environment at all

DEMI is a single thing today — **24 resources, all in `c4b0a8-test`**, none in dev, prod or tools.
Pointing prod Eagle at the existing `demi-search-test` is not available: it is
`publicNetworkAccess: Disabled`, reachable only through a private endpoint in
`c4b0a8-test-vwan-spoke`, while `eagle-search-api-prod` is VNet-integrated into
`c4b0a8-prod-vwan-spoke` — a different VNet in a different subscription. Bridging them means peering
the test and prod landing zones. And Azure AI Search cannot be moved between subscriptions, so
"promote the existing one" is create-new-and-populate either way.

## 1c — what it ships, and the one blocked command

`v0.2.0` is tagged at `729c93a`, and the image built from it has been verified on test as digest
`sha256:67459d98…`. What is in it, and why prod wants it:

- **The worker can currently lose a change silently.** On an ingest failure the deployed code logs,
  carries on, and the *next* success writes a later resume token over the failed one. That event is
  gone and the index drifts from Mongo with nothing to show it. `v0.2.0` freezes the token at the
  failure instead. An App Service restart — which is exactly what 1d does — is the trigger.
- **The service's ACL refusal is missing.** `resync.js` now refuses to widen a chunk's audience from
  a stale parent and deletes instead. Inert while prod holds 0 chunks; load-bearing the moment
  phase 2 pushes a corpus in.
- **Prod cannot tell a wedged change stream from a healthy one**, and cannot notice a hard delete
  that landed while the worker was down. `v0.2.0` adds the liveness probe and the nightly drift
  check.

So 1c does not make anything work today — it is what makes 1d, 2 and 3 mean anything. Phase 3 run
against the deployed prod service would otherwise be grading code that is not being shipped.

**One command needs a human credential.** The image is promoted, never rebuilt, and creating the
versioned tag in `6cdc9e-tools` is a deliberate release step:

```bash
digest=$(oc get istag eagle-search:test -n 6cdc9e-test -o jsonpath='{.image.metadata.name}')
oc tag 6cdc9e-test/eagle-search@$digest 6cdc9e-tools/eagle-search:v0.2.0
```

Never `:test` itself — it floats, and resolving it at release time ships whatever landed on `main`
since the version was verified. After that the worker deploys by dispatch
(`Deploy eagle-search worker to prod -f version=v0.2.0`), and the service by hand, in that order:
the worker's token freeze is what protects the App Service restart that follows it.

The service has no prod workflow and there is no `eagle-search-cicd-prod` identity to build one on,
so it is a hand-run `az webapp deploy`. The zip must carry `node_modules` **and**
`azure/search/indexes` — `service/query.js` reads the index definitions at module load, so a package
without them does not degrade, it fails to start.

## Pre-flight on the repoint — four guards 1d needs

Run adversarially against the code and the live Azure state before touching anything. **The repoint
itself is safe as planned** — the network path is not new (both private endpoints sit in the *same*
subnet of the same VNet, and the app integrates outbound into that VNet), and the two services match
exactly on tier, replicas, partitions, `publicNetworkAccess`, `disableLocalAuth` and
`semanticSearch`. Four things came out of it that the runbook did not have:

**1. Scale the worker to 0 for the whole window — this is the one that can corrupt the refill.**
`worker/full-sync.js:188` builds `projectLookup` **once**, before the schema loop at `:193`, and
`transform.js:190` intersects every document against that frozen snapshot. Unpublish a project early
in a ~98-second refill and every one of its documents — Site C alone is ~20k — is written back with
the pre-unpublish ACL for the rest of the run. `worker/index.js` rebuilds the lookup per event
precisely to avoid this; full-sync does not. The same scale-down also covers the window between the
restart and `apply-indexes`, when the change stream is pushing into a search service that has no
indexes at all: those pushes fail and freeze the resume token, which is correct but needs a pod
restart afterwards or the token stops advancing.

**2. Suspend the nightly reindex.** `values-prod.yaml:24` — `30 2 * * *`. The manual refill runs as a
standalone Job, which the CronJob's `concurrencyPolicy: Forbid` does not govern, so the nightly can
fire on top of it: two concurrent full syncs, both `mergeOrUpload`, both with independently frozen
project lookups. Or simply do not start 1d after 01:00.

**3. Scope the temporary grant to the service, not the group.** `Search Index Data Contributor`
cannot create an index, so `PUT /indexes/{name}` against the *wrong* service 403s — and a 403 is not
retried, so `apply-indexes` returns 207 `{applied:0,failed:3}`. That makes the step self-verifying:
success is only reachable on the service the elevation was made on. A grant at resource-group or
subscription scope covers **both** services and throws that property away.

**4. `SEARCH_ENDPOINT` had to stop being a derived value** — eagle-search#19, merged into the same
change as the repoint. The template wired it to its own search service, so any later redeploy would
silently move production back; and because ingest rides the same setting, reads and writes move
together, so the abandoned service keeps filling and looks healthy while the live one stops receiving
writes. `/health` cannot tell them apart — it reports index names, and both carry the same three.

After `apply-indexes`, `GET /admin/index-stats` must read **0 / 0 / 0**. Reading 358 / 61,581 means
the app is still talking to the old service.

## Leak suite, rehearsed against test

Run 2026-08-20 against `eagle-search-api-test` with `--diff`: **6 pass, 0 fail, 3 skip.**

This is worth more than it was a day ago, because test's index refilled properly on the 02:00
nightly reindex — 346 projects, 55,822 documents, **1,128,253 chunks**. Earlier figures in this page
(3 / 809 / 28,607) were taken while the index was in a partial state around the 1a rehearsal, and
should not be compared against.

What it proved: 23 ids that eagle-api serves anonymously and eagle-search withholds — the
public-document-under-a-non-public-project set — none returned; no snippet or `<mark>` for a
non-public parent, **with the positive control returning one**, so the case can fail; every returned
document carries a `projectId` and a visible parent.

The three skips: case 7 needs `--ingest` with the key (I am not able to read the secret), and cases
8 and 9 are the two that need a human — an unpublish/republish round-trip on a throwaway project,
and a `ProjectNotification`-parented document being returned. They do not affect the exit code but
they are unproven until someone does them.

## Merged, 2026-08-20

All five landed, in the order that mattered — the dev-server proxy rule before the CORS origin was
dropped, or a developer would have had neither route to search.

| PR | what |
|---|---|
| bcgov/eagle-public#797 | dev server proxies `/eagle-search`, so local search stops 404ing |
| digitalspace/eagle-search#18 | drops `http://localhost:4200` from the test CORS allowlist **and** empties `main.bicep`'s default, which would otherwise have reinstated it on any hand deploy that omitted the param file |
| bcgov/eao-nginx#34 | drops the inert `config.searchApiPath` from test values |
| digitalspace/eagle-demi#115 | tags the prod search resources — `tags = {}` would have landed them unattributable |
| digitalspace/eagle-search#16 | cutover pre-flight: delete-drift detection, worker liveness, `healthCheckPath` |

Neither the eao-nginx nor the eagle-search infrastructure change takes effect on merge: `Deploy to
Test` is dispatch-only, and the CORS change needs `./scripts/deploy-infra.sh test` — the guarded path
that reads `INGEST_KEY` back from OpenShift instead of blanking it.

## Typesense — what is left

Docs are done. Live objects are not:

- `secret/typesense-api-key` and the plaintext `TYPESENSE_SEARCH_KEY` in `cm/rproxy-config`, **in
  both test and dev**. The ConfigMap's `last-applied-configuration` annotation holds **two more**
  plaintext keys that deleting the data key does not remove.
- **Three** bound 10Gi PVCs — two in dev, one in test — all unmounted. Deleting releases the PV and
  the index is gone; it is rebuildable from Mongo and nothing reads it, but it is the one genuinely
  irreversible item.
- **The dev secret is load-bearing.** `eagle-api-dev` and `eagle-demi-api` both hold `secretKeyRef`s
  into it. The values are dead but the refs gate pod start, so deleting it wedges the next rollout.
  Neither has a clean path to removing the refs: `eagle-api-dev` is ArgoCD-managed from a source not
  in `/root/repos`, and `eagle-demi`'s release is in `failed` status with no chart in the repo.
- **Prod, unchecked**: `eagle-search/helm/eagle-search/values-prod.yaml` schedules around
  `eagle-typesense-reindex` and `eagle-typesense-cleanup`, implying prod cronjobs may still exist.
- Instruction files in eagle-api, eagle-public and eao-nginx still document classes, endpoints and
  env vars that no longer exist, each mirrored into two skill directories.
- `eagle-typesense`'s three deploy workflows would reinstall the release. Inert while the repo is
  archived; **un-archiving re-arms them.**

## Decisions taken

- **Scope this round stops before the flip.** Prod keeps serving from eagle-api.
- **Daniel pulls the trigger on production deploys**; I prepare them to one command. Prod OpenShift
  is barred to the automation contexts, and the `oc tag` promotion into `6cdc9e-tools` is `Forbidden`
  to them outright.
- **Both preview environments stay** — `eagle-public-feat-typesense-angular21` and
  `eagle-public-hotfix-pcp-engage` are review environments for *unmerged* branches, not leftovers.
  Note the first contains **no Typesense at all**; the name is vestigial, and its top commit is
  "restore missing commenting logic", worth checking against `develop` before it is ever torn down.
- **DEMI's URL will be `demi.eao.gov.bc.ca` served by rproxy**, not Front Door — everything moves to
  Azure eventually, but not yet. DNS and an Entrust OV certificate are the long-lead items.
- **eagle-search is eventually retired into demi-api**, after the cutover. The largest gap is that
  DEMI has no change stream at all.

## Rolling back

At every point before the flip, the rollback is that **nothing in production has changed**. After the
flip it is one Mongo field with no deploy either way:

```js
db.epic.updateOne({ _schemaName: 'Config' }, { $set: { SEARCH_API_PATH: '' } })   // off
```

Empty means eagle-api/Mongo serves Project and Document search again. Propagation is bounded by the
`/api/config` cache and the browser's 60s `max-age` — roughly two minutes.

One caveat worth knowing: **`values-prod.yaml` gaining `search:` makes `/eagle-search/` reachable
anonymously, whether or not the Mongo field is set.** The kill switch governs whether eagle-public
*calls* the path, not whether it is *open*. That is gated by the rproxy image — `v2.7.10`, deployed
today, has no such location — so the exposure begins with `v2.7.11+`.

## Open

- `az login` before prod work: the Graph token expires on a 12-hour conditional-access window while
  ARM keeps working, which reads as a permissions problem and is not one. Currently valid — role
  assignments list back at scope.
- **OpenShift prod needs a human login.** The `daniel.t.truong` contexts are expired
  (`Unauthorized`). A `6cdc9e-tools:github-cicd` ServiceAccount context can write imagestreamtags and
  patch prod deployments, but prod is not its job. One `oc tag` is all that stands between here and
  the worker deploy.
- Running the leak suite's `--diff` against `projects.eao.gov.bc.ca` costs ~560 read-only GETs
  against the live public site.
- Whether prod still runs typesense cronjobs — needs prod cluster access.
- Whether the private DNS zone group lands on `pe-demi-search-prod` by itself. If policy remediation
  has not attached one within an hour, it needs chasing with the platform team — the zone lives in a
  DNS subscription this one cannot read, so it cannot be created here.
