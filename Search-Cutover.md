# Search cutover — running record

**Status: CUT OVER 2026-08-21 06:10:51Z.** Public search on `projects.eao.gov.bc.ca` is served by
**eagle-search against DEMI's index** (`demi-search-prod`). Rollback is one Mongo field and ~40
seconds — see *Rolling back*.

**The `eagle-search` repo is archived** (2026-08-25) — its scripts and estate facts are preserved in
[[Eagle Search Archive|Eagle-Search-Archive]]; the tool paths cited below are historical.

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
| 0b · typesense sweep | **workloads gone** | 2026-08-21: releases + 6 PVCs (60Gi) removed; secrets remain, dev's is load-bearing |
| 1a · rehearse cross-service grant | **done** | 404 not 403 — see below |
| 1b · stand up `demi-search-prod` | **done** | `rg-demi-prod` created 2026-08-20 — see below |
| 1c · deploy to prod | **done** | `v0.2.0` on both halves, 2026-08-20 — see below |
| 1d · repoint prod, refill | **done** | prod queries `demi-search-prod`, 368 / 62,474 / 0, 2026-08-20 |
| 2 · backfill chunk corpus | **done** | 1,128,733 chunks, 0 orphans, 2026-08-20 |
| 3 · leak-suite gate | **done, 9 of 9** | 7 pass / 0 fail against PROD (exit 0); cases 8 and 9 run by hand, 2026-08-20 |
| prod deploy 1 · eagle-api | **part done** | `v2.10.64` image live; helm blocked on the Route, Config seeded by hand |
| prod deploy 2 · eao-nginx | **done** | `v2.7.12`, 2026-08-20 — `/api/config` now from eagle-api, `/eagle-search/` open |
| prod deploy 3 · eagle-public | **done** | `v2.7.28`, 2026-08-20 — `v2.7.27` was withdrawn, see below |
| flip | **DONE 2026-08-21 06:10:51Z** | `SEARCH_API_PATH: /eagle-search`; verified live, see below |
| Azure preview | **live** | dark endpoint pinned to eagle-search, prod data — see below |

## Production, as measured

Anonymous, through `eagle-search-api-prod`:

| dataset | prod | eagle-api prod |
|---|---|---|
| Project | 358 | 358 |
| Document | 61,582 | 61,606 |
| DocumentChunk | **323,090** anonymous of 1,128,733 indexed | n/a — eagle-api rejects the dataset |

The 24-document gap is **correct** — eagle-search withholds public documents whose parent project is
not public, a cascade eagle-api does not have. Lower is right; higher would be a stop-ship.

Chunks were zero until the 2026-08-20 backfill; there is still no extractor in prod, so the corpus
came from DEMI's Cosmos rather than being produced there. The raw index total and the anonymous
total are two different measurements — 1,128,733 is what is stored, 323,090 is what an anonymous
caller can see — and confusing them once produced a "drift" report that was not drift.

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

## Two findings that shaped phase 1d

Both came out of the rehearsal, and the plan was wrong about both. Both held on the real run.

**1. An app-setting change does not take effect until the app is restarted.** `SEARCH_ENDPOINT` was
changed and ARM showed the new value immediately, but the app served the *old* endpoint's data for
over two minutes. `config()` reads `process.env` per call, which is not enough — the running worker
holds a stale environment until it is restarted.

**2. After a restart there is a ~60-second window where the app lies.** Reproducible:

| window | rehearsal (test) | real run (prod) |
|---|---|---|
| first seconds | the **old** worker still answers, with old data | old endpoint at t=10s |
| middle | nothing at all — HTTP 000, not an error | HTTP 000 from t=20s to t=80s |
| after | new configuration in effect by ~60s | new endpoint at **t=90s** |

Prod's dead window was **~70 seconds**, longer than test's. Budget for it rather than for the number
above: a fixed 60-second sleep would have measured the old service and called it success.

`/health` returns 200 throughout, because it is local and never touches the network. **It is not a
readiness signal for search.**

This was caught by a control experiment — setting `SEARCH_ENDPOINT` to a deliberately nonexistent
service and still getting results back, which proved the reads were stale. Two earlier readings of
"it works" were wrong.

**So phase 1d was:** scale the worker to 0 → change the setting → **restart explicitly** → wait out the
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

## 1c — done

`v0.2.0` is on both halves of production as of 2026-08-20.

**Worker**, by dispatch: `:prod` moved off `sha256:34249027…` (v0.1.0) to the digest verified on test,
`sha256:67459d98…`. The workflow recorded the previous digest first, so the rollback is one `oc tag`.
The log shows what matters — `Resuming change stream from the stored token`, not a full re-sync — and
the pod is 1/1 with 0 restarts.

**Service**, by hand: there is no prod API workflow and no `eagle-search-cicd-prod` identity to build
one on, so it is `az webapp deploy` with a zip built from `main`. The zip must carry `node_modules`
**and** `azure/search/indexes` — `service/query.js` reads the index definitions at module load, so a
package without them does not degrade, it fails to start.

Counts unchanged either side: **358 / 61,581 / 0**, and prod `/api/config` still has no
`SEARCH_API_PATH`.

### What it ships, and why prod wanted it

- **The deployed worker could lose a change silently.** On an ingest failure the old code logged,
  carried on, and the *next* success wrote a later resume token over the failed one. That event was
  gone and the index drifted from Mongo with nothing to show it. `v0.2.0` freezes the token at the
  failure. An App Service restart — which is what 1d does — is the trigger.
- **The ACL refusal.** `resync.js` refuses to widen a chunk's audience from a stale parent and deletes
  instead. Inert while prod holds 0 chunks; load-bearing the moment phase 2 pushes a corpus in.
- **Liveness and drift.** Prod could not tell a wedged change stream from a healthy one, nor notice a
  hard delete that landed while the worker was down.
- **`/health` now names the search service it is talking to.** Index names are identical on every
  estate, so the payload could not previously distinguish production's service from one it had been
  repointed away from. Prod currently reports `eagle-search-prod`; after 1d it must report
  `demi-search-prod`. That is the cutover's verification, and it did not exist this morning.

### Two things worth knowing for next time

**The prod worker workflow failed once on a network timeout, not a credential.**
`dial tcp 142.34.194.119:6443: i/o timeout`, ten attempts, from a GitHub-hosted runner — while the
same API answered in 53 ms from here. It failed at the login gate, so the tag never moved and every
later step skipped; a straight retry went green. Read the failing step before assuming a token
expired.

**`az` does not hold a subscription across calls here.** A deploy aimed at prod came back
`ResourceGroupNotFound` because the context had drifted back to test. Pass `--subscription`
explicitly on anything touching prod.

## 1d — done

Production's search API queries `demi-search-prod` as of 2026-08-20. **Nothing user-facing changed:**
prod `/api/config` still has no `SEARCH_API_PATH`, so eagle-api/Mongo still serves public search.
This was an internal repoint of an API nothing calls yet.

Order, and why each step sits where it does:

| # | step | why |
|---|---|---|
| 1 | `oc scale deploy/eagle-search-sync --replicas=0` | see the ACL note below |
| 2 | grant Search Service Contributor, **scoped to the service** | the standing grant cannot create an index |
| 3 | `az webapp config appsettings set SEARCH_ENDPOINT=…` + **explicit restart** | the CLI merges one key; ARM would rewrite `INGEST_KEY` |
| 4 | wait out the dead window, gate on `/health` | ~70s here; a timer would have lied |
| 5 | `POST /admin/apply-indexes` | 200 `{"applied":3,"failed":0}` |
| 6 | revoke the elevated grant | back to `Search Index Data Contributor` alone |
| 7 | `oc create job --from=cronjob/eagle-search-reindex` | full sync, 109s, `read 62474, written 62474, failed 0` |
| 8 | scale the worker back to **1** | last, not before the refill |

**The worker stays at 0 for the whole refill, not just for the setting change.** `worker/full-sync.js`
builds `projectLookup` once, before the schema loop, and every document is stamped from that frozen
snapshot. With the worker live, a change-stream unpublish can narrow a project's ACL *while* the
refill is re-widening it from the snapshot — and the event is already consumed, so nothing corrects
it. At 0 the unpublish waits in the resume token and replays **after** the refill, on top. The
earlier plan had the worker restarted before the reindex; that was wrong.

Counts either side, and the distinction that matters:

| view | before | after |
|---|---|---|
| raw index totals (`/admin/index-stats`) | 368 / 62,474 / 0 | **368 / 62,474 / 0** |
| anonymous through the API | 358 / 61,581 / 0 | **358 / 61,581 / 0** |

Those are two different measurements, not drift. The index holds non-public rows and filters them at
query time on `read[]`; the anonymous view is what survives that filter. Comparing one against the
other reads as a 10-project discrepancy that does not exist.

Right after step 5 the stats read **0 / 0 / 0** — proof the API was talking to the new, empty service
rather than returning a stale read of the old one. That check exists only because `/health` and
`/admin/index-stats` were taught to name their endpoint in `v0.2.0`.

`azure/main.searchprod.bicepparam` moved in the same change, so the next ARM deployment cannot
silently revert production search to `eagle-search-prod`.

### Two corrections to the plan

- **The admin header is `x-ingest-key`**, not `x-api-key` — `service/helpers/api-key.js`. The wrong
  header returns `401 {"error":"unauthorised"}`, which reads exactly like a bad key.
- Reading `INGEST_KEY` back from the live app settings is a **read**, never a regeneration.
  Re-running the `openssl` line would rotate the key out from under the worker's secret.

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
that reads `INGEST_KEY` back from OpenShift instead of blanking it. (That script is archived with
eagle-search; the infra deploy path is now `eagle-edge/scripts/deploy-infra.sh`.)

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

## 2 — done

Prod's chunk index went from 0 to **1,128,733** on 2026-08-20. `export-chunks-to-eagle.js` read
DEMI's Cosmos `chunks` container from inside `demi-api-test` and pushed to prod's ingest endpoint:

```
done in 60.3 min — read 1128733, written 1128733, orphans 0, failed 0, ~77504 RU, 18726 chunks/min
```

**Exact parity, and no orphans.** That number was the gate: `service/stamp.js` re-stamps each chunk's
`read[]` from its parent in `eagle-documents` and SKIPS any chunk whose parent is missing, so the
open question — whether a corpus extracted against Eagle *test* would find its parents in *prod* —
could only be answered by running it. Every chunk found one.

Prod now reads 368 / 62,474 / 1,128,733, and an anonymous search for "environmental assessment"
returns 323,090 passages, every hit `read: ['public']`. **No extraction and no OCR ran** — the text
was extracted once into Cosmos and this was a copy.

### What it cost, and what the plan got wrong

| | planned | actual |
|---|---|---|
| Rate | ~5,000 chunks/min (from the first trial) | **18,726/min** sustained |
| Duration | ~3.8 h | **60.3 min** |
| Cosmos | serverless, per-RU | ~77,504 RU for the whole scan |

Three things the plan did not have:

- **`IDENTITY_ENDPOINT` and `IDENTITY_HEADER` must be exported from `/proc/1/environ` too.** App
  Service serves managed identity through those two variables; without them `@azure/identity` falls
  through to IMDS and fails with five `CredentialUnavailableError` lines about VS Code, the Azure CLI
  and PowerShell — none of which is the problem.
- **`alwaysOn` was `false` on `demi-api-test`.** App Service unloads an idle app after ~20 minutes
  and recycles the container, which would have killed the detached run partway through. Turned on
  before starting.
- **The admin header is `x-ingest-key`,** not `x-api-key`. The wrong one returns
  `401 {"error":"unauthorised"}`, indistinguishable from a bad key.

The `--dump` backup ran in the same read pass: `/home/backups/chunks-20260820.jsonl`, **3.63 GB**.
It is still on the container, which means it is in transit rather than backed up — Cosmos is on an
8-hour periodic backup and this corpus is the only extracted copy of the text.

## How far DEMI already is — measured 2026-08-20

Taken to answer one question: keep investing in eagle-search, or move to DEMI? Measured against the
live `demi-api-test` rather than reasoned from the repo.

| | DEMI holds | read from |
|---|---|---|
| Projects | **382**, every one `sourceSystem: track`; **354 carry `eagleId`** | `GET /api/projects?pageSize=1000` |
| Documents | all `sourceSystem: eagle`, every one carrying `eagleId` | `GET /api/documents` |
| Chunks | **1,128,733** | `export-chunks-to-eagle.js --count` |
| Indexes | `demi-projects`, `demi-documents`, `demi-chunks`, each with a `read[]` field | `eagle-demi/azure/search/indexes/` |
| Search API | `GET /api/search`, ACL-filtered, emits `[{ searchResults, count }]` | `eagle-demi/src/controllers/search.js` |

So the overlap with eagle-search's 3,735 lines is large, and "DEMI would need building" is wrong.
**Four things it does not have**, and the first is the one that decides the timing:

1. **No live feed from Eagle's Mongo.** `eagle-api` holds no DEMI integration — only a
   `demiReviewStatus` field on the document model (`api/helpers/models/document.js:60`). DEMI's
   corpus is a one-time load, and its indexers pull *Cosmos* every five minutes, not Eagle. Closing
   this is the DFL source-of-truth decision, not a bolt-on.
2. **No `constrainToProject`.** eagle-search intersects a document's `read[]` with its parent
   project's. DEMI has no equivalent, and that double gate is the property this cutover was built
   around.
3. **A different project id space.** DEMI keys projects by Track id (`"1"`, `trackProjectId: 1`) with
   `eagleId` as the join. 28 of 382 carry no `eagleId`, so the mapping is not total in either
   direction.
4. **A different envelope.** DEMI emits `count`; eagle-public reads `meta[0].searchResultsTotal`
   (`eagle-public/src/app/services/api.ts:41`). Small, but it sits on the public path.

**What this means for eagle-search.** Finish the cutover; start nothing new there. The ~1,030-line
Mongo change-stream worker exists only because Eagle's Mongo is source of truth today and dies with
that assumption. What ports is the ACL half — `stamp.js`, `resync.js`, `constrainToProject` — a few
hundred lines. Retiring eagle-search is then a move, not a rebuild.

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

Two layers, and they are independent.

**The 1d repoint** rolls back to `eagle-search-prod` with one app setting plus a restart — that
service is still standing, still holds 368 / 62,474, and is deliberately kept as the rollback target
until the public flip:

```bash
az webapp config appsettings set -g rg-eagle-search-prod -n eagle-search-api-prod \
  --subscription be5924ac-1083-4a1b-be92-7b444882cfd9 \
  --settings SEARCH_ENDPOINT=https://eagle-search-prod.search.windows.net
az webapp restart -g rg-eagle-search-prod -n eagle-search-api-prod --subscription be5924ac-…
```

Allow the ~70-second dead window before believing anything it says, and revert
`main.searchprod.bicepparam` in the same change.

**The flip itself** has not happened, so for anything a member of the public can see, the rollback is
that **nothing in production has changed**. After the flip it is one Mongo field with no deploy
either way:

```js
db.epic.updateOne({ _schemaName: 'Config' }, { $set: { SEARCH_API_PATH: '' } })   // off
```

Empty means eagle-api/Mongo serves Project and Document search again. Propagation is bounded by the
`/api/config` cache and the browser's 60s `max-age` — roughly two minutes.

One caveat worth knowing: **`values-prod.yaml` gaining `search:` makes `/eagle-search/` reachable
anonymously, whether or not the Mongo field is set.** The kill switch governs whether eagle-public
*calls* the path, not whether it is *open*. That is gated by the rproxy image — `v2.7.10`, deployed
today, has no such location — so the exposure begins with `v2.7.11+`.

## Prod gate + tag, 2026-08-20

**THE GATE IS GREEN: 7 pass, 0 fail, 2 skip — exit 0.** The read-only pass ran first (6 pass, exit 2
on case 7's skip), then case 7 with `--ingest`. Both enumerations ran to completion, so the fixture
is sound:

```
diff: api 61606/61606, search 61582/61582, api-only 24, search-only 0
```

The 24-document gap is exactly the public-document-under-a-non-public-project set — what
`constrainToProject` withholds and eagle-api has no cascade for — and it is the fixture cases 1, 3
and 7 need, which is why nothing is seeded. Report kept with the run; the withheld ids replay with
`--withheld` instead of re-enumerating 560 pages.

**Case 7 — `PASS`, "control queryable, probe withheld (parent 5919e61d0d3a4f001dbcfbf5)".** It pushes
two chunks that both claim `read: ['public']`, one under a public parent and one under a withheld
one, and asserts only the first becomes anonymously queryable. That is the invariant the whole
design rests on: an ingest client cannot talk its way past its parent's ACL. Its cleanup was verified
independently rather than trusted — an anonymous search for the marker, the probe text and the probe
id all return zero rows, and the control chunk sat under a *public* parent, so it would have shown up
had the delete failed.

Cases 8 and 9 are excluded from the exit code (`check-acl.js:588` — archived; the gate is now
`eagle-demi/src/scripts/probe-acl.js`) so that exit 0 stays reachable —
they cannot be done anonymously. **Both have now been run by hand; see below. The suite is 9 of 9.**

**eao-nginx `v2.7.11` was the wrong tag for prod, and this is the trap to remember.** The prod search
upstream landed on `master` in `58d8cd3`, *after* `v2.7.11` was cut:

```
v2.7.11  helm/rproxy/values-prod.yaml  →  no `search:` key
master   helm/rproxy/values-prod.yaml  →  search: "https://eagle-search-api-prod.azurewebsites.net"
```

`values.yaml:44` defaults it to `""`, which the deployment substitutes with an unreachable sentinel,
so `v2.7.11` in prod would render `location ^~ /eagle-search/` pointing at nothing and 502 every
search the moment the flip was made. The prod workflow checks out the tag ref and helm-upgrades from
it, so a tag is the only place this can be fixed. **`v2.7.12` cut off `master` at `848d8ad`,
deployed to test, verified.** Deploy that to prod, never `v2.7.11`.

Test after `v2.7.12` — `/api/config` now serves 15 keys from eagle-api's Mongo `Config` document,
with `SEARCH_API_PATH: /eagle-search`, and the browser check passes:

```
139 requests, 6 search calls, 54 highlight marks
   eagle-api    List
   eagle-search Document / DocumentChunk / Project
```

Four ConfigMap keys are gone from that payload and are not coming back: `API_LOCATION`,
`KEYCLOAK_CLIENT_ID`, `ENGAGE_API_URL`, `TYPESENSE_ENABLED`. Checked against the deployed frontends
rather than assumed — eagle-admin preserves `KEYCLOAK_CLIENT_ID` from its own `env.js` and never
reads `API_LOCATION` directly; the other two have no consumer in either frontend at any deployed
version. Prod's payload will lose the same four at the rproxy deploy.

The two gates lived in `eagle-search/scripts/`: `check-acl.js` for the service, and
`check-frontend.py`, which drives a deployed eagle-public in a real browser and fails if the
`AZURE_DATASETS` three go anywhere but `--expect`. `--expect eagle-api` is the pre-flip assertion and
`--expect eagle-search` the post-flip one. **Both are archived with the repo**: the ACL gate is now
`eagle-demi/src/scripts/probe-acl.js`, and the frontend gate has no successor script — load the app
in a browser on the AFD host and watch where the search calls go.

## PUBLIC-124/125 hold, and the ci-latest trap — 2026-08-20

PUBLIC-124 (the `/search/content` UI) and PUBLIC-125 (the applicableRegulation link and its API
refactor) are not cleared for production, and both sit inside the tags the cutover needed. The
cutover work itself is untouched by the hold — the routing commit `9a463e61` is the *first* commit on
the eagle-public feature branch, before any content-search work, and already sets
`AZURE_DATASETS = {Project, Document, DocumentChunk}`. So the answer was two trimmed release tags,
not a delay.

| tag | branch | how |
|---|---|---|
| `eagle-api v2.10.64` | `release/prod-config-no-public125` | `v2.10.63` with `d702269` and `ee5eca5` reverted — four files, 107 deletions |
| `eagle-public v2.7.27` | `release/prod-search-no-public124` | five cherry-picks onto `6b929939` (= `v2.7.25` minus `b27ef293`) |

Both revert cleanly because those two eagle-api commits are the only ones in `v2.10.61..v2.10.63`
touching `aggregators.js`, `projectDAO.js`, `project.js` or the regulations migration. eagle-public's
two `src/env.js` conflicts resolved to the incoming side, and the result is byte-identical to
`v2.7.26`'s `env.js`.

**THE TRAP, and it nearly shipped the held features to production. `Deploy to Test` does not build
anything.** In both repos it runs `oc tag <image>:ci-latest <image>:<version>`, and `ci-latest` is
produced only by `Deploy to Dev`, from `develop`. Running it against a release branch produces a git
tag on the right commit and an **image built from `develop`** — `eagle-public:v2.7.27` resolved to the
same digest as `ci-latest`, a build made after the last develop merge, content search included. The
workflow reports success either way.

Nothing in the pipeline catches this. What caught it was grepping the bundle the pod actually serves:

```bash
oc exec -n 6cdc9e-test <eagle-public pod> -- grep -rl "content-search" /tmp/app/dist/eagle-public/browser
```

The document root is `/tmp/app/dist/eagle-public/browser`, not `/usr/share/nginx/html` — that path
holds the stock nginx welcome page and looking there suggests, wrongly, that the app is missing.

The fix, and the recipe for any future release branch:

1. `gh workflow run "Deploy to Dev" --ref <release branch>` — the only workflow that builds. It also
   deploys dev and moves the shared `ci-latest` pointer.
2. `oc delete istag <image>:<version> -n 6cdc9e-tools` — `Deploy to Test` skips retagging when the
   version tag already exists ("using existing image"), so the wrong one must go first.
3. Re-run `Deploy to Test` for the same version.
4. Verify by reading the artifact, never the workflow's exit code.
5. Afterwards, re-run `Deploy to Dev` on `develop` to put `ci-latest` back.

Verified on test after the fix — routing present, held features absent, and the browser check passing
with the shape a build without `/search/content` should have:

```
DocumentChunk 1   getSearchApiPath 2   content-search 0     (served bundle)

138 requests, 4 search calls, 0 highlight marks
   eagle-api    List
   eagle-search Document / Project           PASS
```

Four calls and zero marks, not six and 54: nothing queries DocumentChunk when the content page does
not exist. Test's `/api/config` still serves 15 keys from Mongo with `SEARCH_API_PATH: /eagle-search`.

**Prod will run a trimmed line until PUBLIC-124/125 clear.** Do not "catch prod up" to test's tags —
`v2.10.63` and `v2.7.26` carry the held work, as do eagle-admin `v2.5.18` and `v2.5.19`.

## Prod deploy 1 of 3: eagle-api v2.10.64 — 2026-08-20

**The image is live; the Helm upgrade is not.** Two things this teaches about prod deploys here.

`helm upgrade` aborted before applying anything:

```
Error: UPGRADE FAILED: Unable to continue with update: Route "eagle-api" in namespace
"6cdc9e-prod" exists and cannot be imported into the current release: invalid ownership
metadata; annotation validation error: missing key "meta.helm.sh/release-name"
```

`c6d4c71 feat(helm): enable rproxy route delegation` flipped eagle-api's prod values from
`route.enabled: false` to `true` (host `projects.eao.gov.bc.ca`, path `/api`). Prod already has a
Route named `eagle-api` — host `eagle-prod.apps.silver.devops.gov.bc.ca`, carrying the **rproxy**
release's labels — so Helm refuses to adopt it. Letting it adopt would rewrite that route's host and
drop its haproxy timeout and rate-limit annotations, which is a live routing change and not
something to do mid-cutover. eao-nginx's own `values-prod.yaml` has `route.enabled: false`
("Route already exists, managed separately"), so nothing is fighting over it; the drift is simply
that prod has always run with the eagle-api chart's route disabled.

**And yet prod rolled to v2.10.64 anyway**, because the Deployment carries an OpenShift image
trigger:

```
image.openshift.io/triggers: [{"from":{"kind":"ImageStreamTag","name":"eagle-api:prod", ...}}]
```

The workflow's `oc tag eagle-api:v2.10.64 eagle-api:prod` step fires that trigger, so the rollout
happens whether or not Helm succeeds. A failed prod deploy here does **not** mean prod is unchanged —
check the Deployment's image, not the workflow's exit code. Helm's release history still ends at
`v60` (2026-07-22).

The consequence that mattered: the chart's `pre-upgrade` migration hook never ran, so the Config
document was not seeded. Run by hand in a prod pod instead:

```bash
oc exec -n 6cdc9e-prod <eagle-api pod> -- node run_migration.js
  changelog already has 63 entries — skipping seed.
  Inserted Config document for 'prod' (API_HOSTNAME=projects.eao.gov.bc.ca)
  MIGRATED UP: 20260813000000-seed-config.js
```

Exactly one migration was pending — confirmed beforehand by diffing the image's `migrations/`
against prod's `changelog` collection. `20260722030500-sync-project-status-with-phase.js` had
already been applied, and `20260724213000-addApplicableRegulations.js` is absent from this image
because the PUBLIC-125 revert removed it.

**The payload diff, which is the gate on deploying rproxy v2.7.12** — the seed migration's own
comment says to compare before the `location = /api/config` block goes away:

```
eagle-api keys: 15   ConfigMap keys: 18
DROPPED:  API_LOCATION, ENGAGE_API_URL, KEYCLOAK_CLIENT_ID, TYPESENSE_ENABLED
ADDED:    SEARCH_API_PATH ('')
DIFFERING VALUES: none — every shared key matches
```

All four dropped keys were checked against the deployed frontends: eagle-admin preserves
`KEYCLOAK_CLIENT_ID` from its own `env.js` and never reads `API_LOCATION` directly; the other two
have no consumer in either frontend at any deployed version.

Left undone on purpose: the Helm release stays stale and `route.enabled` stays drifted. Fixing it
means `route: enabled: false` in `values-prod.yaml` and a new tag — worth doing with the next
eagle-api release, not during the cutover.

## Prod deploy 2 of 3: eao-nginx v2.7.12 — 2026-08-20

Clean. No crashloop, no stalled rollout, `/api/config` answered 200 at every sample through the
rollout, and prod now runs `v2.7.12` (digest `97ce0142`, the same image test has).

**The window that made this risky was closed by one command beforehand.** `oc tag` runs in an earlier
job than `helm upgrade`, and the Deployment has an image trigger on `rproxy:prod` — so the new image
would have started before Helm added the variable its template needs:

```
live prod env before:  NGINX__EPIC__PROXY__SEARCH  — absent
v2.7.12 template:      proxy_pass ${NGINX__EPIC__PROXY__SEARCH}/api/;
```

which is `[emerg]` and a CrashLoopBackOff. Pre-setting it makes the window a non-event:

```bash
oc set env deploy/rproxy -n 6cdc9e-prod \
  NGINX__EPIC__PROXY__SEARCH=https://eagle-search-api-prod.azurewebsites.net
```

Helm overwrote it with the identical value minutes later. Worth doing on any future rproxy deploy
that introduces a new `NGINX__*` variable. (Even without it prod would have survived —
`maxUnavailable: 25%` of 2 replicas floors to zero unavailable, so old pods keep serving a
crashlooping new one — but the rollout would have stalled and paged someone.)

### Verified

**`/api/config` moved and did not drift.** 15 keys, byte-identical to what the eagle-api pod serves
on `localhost:3000`, four ConfigMap-only keys gone, **no value differs on any shared key**:

```
dropped: API_LOCATION, ENGAGE_API_URL, KEYCLOAK_CLIENT_ID, TYPESENSE_ENABLED
drift on shared keys: none          SEARCH_API_PATH: ''
```

**eagle-admin still boots**, which is what the dropped `KEYCLOAK_CLIENT_ID` put at risk. Loaded in a
real browser: it fetched `/api/config` → 200 and redirected to Keycloak with
`client_id=eagle-admin-console`, preserved from its own `env.js` exactly as the seed migration's
comment predicted. The one console error is `p.typekit.net/p.gif`, a third-party font pixel.

**`/eagle-search/` is open and correct.** `dataset=Project` returns 358 through the proxy, and a
100-row anonymous chunk query returns **0 rows without `public` in `read[]`**.

Note the shape of a chunk ACL, because a stricter assertion looks like a leak and is not one:

```
read: ['public', 'project-team', 'project-proponent', 'project-system-admin', 'project-admin', 'system-eao']
```

The invariant is `'public' ∈ read[]`, **not** `read == ['public']`.

**Nothing moved early.** The shipped prod bundle (`v2.7.23`) still routes every dataset to eagle-api:

```
138 requests, 4 search calls, 0 highlight marks
   eagle-api  Document / Project / List        PASS (--expect eagle-api)
```

Rollback if ever needed is `Deploy to Prod -f version=v2.7.10`, which restores the ConfigMap alias
and removes the `/eagle-search/` location in one move.

## Prod deploy 3 of 3: eagle-public v2.7.28 — 2026-08-20

`v2.7.27` was **not** deployed. Its chart would have created a second Route for
`projects.eao.gov.bc.ca`, and the difference that matters is the certificate:

| | `prod-external` (live) | what the chart renders |
|---|---|---|
| host | `projects.eao.gov.bc.ca` | same |
| path | none | `/` — matches every request |
| tls | edge, **Entrust cert + key** | edge, **no certificate at all** |
| to | `rproxy:8080-tcp` | `rproxy:8080-tcp` |

Host+path differ as strings, so both would be admitted, and the public site's HTTPS could then be
served by the router's default certificate. `6b929939` enabled this in prod (`route.enabled: true`,
`path: "/"`); `v2.7.23`, which prod had been running, has `enabled: false  # Route 'prod-external'
already exists`.

**`v2.7.28` puts it back to `false` for prod only**, with the reasoning in the values file so the
next person does not "fix" prod to match dev and test. Those two keep their routes — their hosts are
`*.apps.silver` names the router's wildcard covers, which is why the setting is fine there and wrong
here. Confirmed by rendering the chart rather than by reading the values:

```
prod: Deployment, HPA, 2 NetworkPolicy, PDB, Service — Route count: 0
dev:  Route count: 1        test: Route count: 1
```

The rest of the pre-flight was clean and is worth repeating on any eagle-public deploy:
`deploy/svc/hpa/pdb` are all Helm-owned by the `eagle-public` release, and **both NetworkPolicies
already exist and are owned too** — `eagle-public-allow-to-rproxy` selects *rproxy's* pods
(`role: rproxy-eagle-epic`), so had it been new it would have switched them from allow-all ingress
to allow-only-eagle-public and cut off the OpenShift router.

### Verified

- prod runs digest `62d452f5` — the release-branch build, tagged `v2.7.28`, same image test has
- served bundle: `DocumentChunk 1`, `getSearchApiPath 2`, `content-search 0`, `applicableRegulation 0`
- **no `eagle-public` Route exists** in `6cdc9e-prod`; only `prod-external` and `www-prod-external`
- the public site still presents the Entrust certificate, `CN = projects.eao.gov.bc.ca`, valid to
  2027-01-07 — the thing the withdrawal protected
- site and `/api/config` answered 200 at every sample through the rollout
- `check-frontend.py --expect eagle-api` **PASS** (script since archived; repeat it with a browser
  on the AFD host): every dataset still goes to eagle-api, because
  `SEARCH_API_PATH` is still `''`

**All three deploys are done. The only step left is the flip**, and it is one Mongo field.

## The Azure preview business is testing on — 2026-08-20

**https://eagle-public-prod-aafug4ahavgzbvh9.a01.azurefd.net**

This is the dark Azure estate, wired up so business can evaluate DEMI-backed search **before** the
prod flip. Real production data, real DEMI index, and `projects.eao.gov.bc.ca` stays on Mongo
throughout. Verified by driving it, not by asserting it:

```
caribuu (misspelled) -> 1 result      caribou -> 3      site c -> 43
search calls go to /eagle-search/search ; dataset=List stays on /api/search ; 0 console errors
```

`caribuu` returning anything is the point — Mongo returns nothing for it. That single query is the
clearest demo of what the cutover buys.

### What had to change to make it work

The estate was built to sit BEHIND rproxy, so its bundle uses relative `/api`, `/analytics` and
`/admin/` and Front Door served static files only. Standalone, every API call fell through to the
`default` route's `spafallback` rule — which rewrites any extension-less URL to `/index.html` — so
`/api/config` came back as HTML and Angular died on `Unexpected token '<'`.

**1. A passthrough route on the Front Door profile** (`eagle-edge-prod` / endpoint
`eagle-public-prod`, `rg-eagle-public-prod`):

```
origin group og-eagle-backend -> projects.eao.gov.bc.ca, originHostHeader projects.eao.gov.bc.ca
route api-passthrough -> /api  /api/*  /analytics  /analytics/*  /eagle-search  /eagle-search/*
  caching disabled, HttpsOnly, linked to the default domain
```

Same-origin from the browser, so no CORS and the CSP's `connect-src 'self'` still holds. **The exact
paths matter**: `/analytics/*` alone does not match a POST to `/analytics`, which fell through to the
static origin and returned **405** on every analytics event. Add both forms for every path.

Front Door propagation took **~20 minutes**, and during it the endpoint flapped between old and new
config. Do not diagnose a Front Door route in the first half hour.

**2. A bundle with the search path baked in.** Even with the route working, the published bundle has
`configEndpoint = true` and fetches `/api/config`, which returns prod's `SEARCH_API_PATH: ''` — the
kill switch — so it would use eagle-api. Rebuilt from `release/prod-search-no-public124` (the exact
code running in prod) with two lines changed:

```js
window.__env.configEndpoint  = false;   // do not fetch /api/config; it hands back the kill switch
window.__env.SEARCH_API_PATH = '/eagle-search';
```

**This endpoint is therefore PINNED.** It does not follow prod's kill switch: flipping prod will not
change it, and rolling prod back will not turn it off.

#### `configEndpoint = false` silently drops five config values — transcribe all fifteen

Two lines were not enough, and the symptom took a day to notice: the preview rendered the
**"This is the prod environment. The content you are viewing is not final and subject to change"**
banner, on a page serving real production data.

`src/env.js` defines **10** keys. Prod's `/api/config` supplies **15**. The five it never defines —
`BANNER_COLOUR`, `LOG_LEVEL`, `SHOW_SURVEY_BANNER`, `SURVEY_URL`, and the `KEYCLOAK_*` trio — only
ever arrive at runtime, so switching the fetch off leaves them `undefined`. At least one has a
fallback that changes visible behaviour rather than failing loudly
(`src/app/header/header.component.ts:29`):

```ts
bannerColour = computed(() => this.configService.config().BANNER_COLOUR ?? 'red');
showBanner   = computed(() => env === 'local' || (!!env && hasValidColor));
```

Prod sends `BANNER_COLOUR: ''`, which is falsy and hides the banner. `undefined ?? 'red'` is a valid
colour, so it shows. `LOG_LEVEL` was likewise sitting at its dev value and the Keycloak trio was
absent entirely.

**Any build with `configEndpoint = false` must transcribe the whole payload, not the keys you think
matter.** Fetch `/api/config` from the target environment and diff it key-by-key against the built
`dist/eagle-public/browser/env.js` before publishing — all 15 must match, with only the deliberate
difference left over. Corrected 2026-08-21; verified 0 `.env-banner` elements and `caribuu` still
returning 1 result through `/eagle-search/`.

**Purging Front Door is not instant.** `az afd endpoint purge --content-paths '/*'` took ~20 minutes
to reach the edge; storage held the corrected `env.js` immediately. Check the origin blob before
concluding an upload failed.

Publishing needs `Storage Blob Data Contributor` on `eaglepubprodrhj3zycszo6j` —
`allowSharedKeyAccess: false`, so there is no account-key path and only CI's service principal held
the role. A user grant at storage-account scope was added for the upload.

### Teardown checklist, once business has decided

1. Republish the stock bundle (CI: push to `azure-prod-preview`) or re-upload one built with
   `configEndpoint = true`, so the estate goes genuinely dark again.
2. `az afd route delete ... --route-name api-passthrough` and
   `az afd origin-group delete ... --origin-group-name og-eagle-backend`.
3. Remove the `Storage Blob Data Contributor` assignment on `eaglepubprodrhj3zycszo6j`.

None of this is in `eagle-search/azure/main.publicprod.bicep`, which still documents an `/api/*`
route as "deliberately absent". That remains the intended end state — this is scaffolding.

## Cleanup while business evaluates — 2026-08-20

**The route landmine, fixed on both mainlines.** eagle-api's prod deploy failed on a Route the chart
wanted to own, and the same setting was still on both `develop` branches: the next person to deploy
either app to prod would hit a failed `helm upgrade` while the OpenShift image trigger rolled the
image anyway. **All three merged 2026-08-21**: eagle-api #847 (`aedd51985`), eagle-public #799 (`43fc30252`),
eagle-admin #923 (`896fd15ac`). eagle-admin was the sibling a review caught — fixing two of three
would have left the third rendering a certless route for `projects.eao.gov.bc.ca` with `path:
"/admin/"`.

Final shape in all three charts, verified by rendering rather than reading:

```
prod Route count: 0        dev: 1        test: 1
--set route.enabled=true on values-prod.yaml -> no host line (router assigns a generated name)
```

The base default is now **off**, so prod does not have to remember to opt out, and `host`/`path` are
gone from the prod values so re-enabling cannot silently re-create the route. The full reasoning
lives in [[Helm Charts|Helm-Charts]] under *Why prod renders no Route* — including the part that
matters most: **a failed prod deploy still rolls the image**, because the Deployment carries an
OpenShift image trigger.

**Typesense workloads and storage are gone, 2026-08-21.** First scaled to zero, then removed. Nothing
read it — the running prod nginx config contains **0** occurrences of `typesense`, eagle-api
`v2.10.64` dropped the integration, and eagle-admin `v2.5.17` mentions it only in comments.

```
helm uninstall typesense -n 6cdc9e-prod     # StatefulSet, sync Deployment, 2 Services, ConfigMap
oc delete pvc data-eagle-typesense-{0,1,2} -n 6cdc9e-prod
oc delete pvc data-eagle-typesense-0 eagle-typesense-data -n 6cdc9e-dev
oc delete pvc eagle-typesense-data -n 6cdc9e-test
```

**Six PVCs, 60Gi reclaimed** — and the footprint was twice what prod alone suggested. Dev and test
were each carrying orphan PVCs with no workload and no helm release attached; they only surfaced on
an inventory across all namespaces. Check every namespace before calling a sweep done. Nothing
mounted any of the six, verified before deleting. Prod healthy after: site 200, `/api/config` 200,
358 projects.

Irreversible, as expected: the index data is gone. It was rebuildable from Mongo only by redeploying
typesense, which is the thing being removed.

**Test never had a typesense helm release.** A label search for `typesense` matched
`eagle-public-feat-typesense-angular21` — a branch preview of *eagle-public*, not typesense infra.
Match on the release name, not a substring.

### What is still there — secrets, and one of them is load-bearing

The teardown removed workloads and storage. **It did not remove the credentials**, and one cannot
simply be deleted:

| namespace | remains |
|---|---|
| dev, test, prod | `secret/typesense-api-key` (Opaque), and `TYPESENSE_SEARCH_KEY` in `cm/rproxy-config` |
| all three | the ConfigMap's `last-applied-configuration` annotation holds further plaintext keys that deleting the data key does not remove |
| test | two `sh.helm.release.v1.eagle-public-feat-typesense-angular21.*` secrets — the branch preview's, not typesense's |

**`secret/typesense-api-key` in dev is load-bearing.** `eagle-api-dev` and `eagle-demi-api` both hold
`secretKeyRef`s into it. The values are dead but the refs gate pod start, so deleting the secret
wedges the next rollout of either. Removing the refs first has no clean path: `eagle-api-dev` is
ArgoCD-managed from a source outside `/root/repos`, and `eagle-demi`'s release is `failed` with no
chart in the repo. Test and prod have no such refs, so their copies can go whenever.

**Dev and test restored to the mainline builds** (`v2.10.63` / `v2.7.26`), so PUBLIC-124 and
PUBLIC-125 are reviewable again in the environments that are meant to show them. This also puts
`ci-latest` back on `develop` in both repos — while it pointed at the release branches, any
`Deploy to Test` would have tagged the wrong image.

**`alwaysOn` back to `false`** on `demi-api-test`.

## The last two cases, run by hand — 2026-08-20

`check-acl.js` (archived; now `eagle-demi/src/scripts/probe-acl.js`) holds cases 8 and 9 in `MANUAL`
because neither can be done anonymously. Both are now
done, so **nothing in the leak suite is unproven**.

### Case 8 — unpublish/republish round-trip (test)

Run against test, not prod: it writes, and the cascade it exercises is code
(`constrainToProject`, the change-stream re-stamp), which is identical in both estates. Fixture
chosen for blast radius — `Crowsnest Co-generation Plant` (`58850ffcaaecd9001b80954f`), the smallest
published project on test with exactly **one** document.

```
baseline                                     1 document visible anonymously
PUT /api/project/<id>/unpublish   -> 200
  t+1s  visible=1
  t+6s  visible=0                            <- child withheld ~6 seconds after the parent changed
PUT /api/project/<id>/publish     -> 200
  project=1  documents=1                     <- fully restored
```

**This is the invariant the ACL design rests on.** There is no `projectIsPublished` field for a
document query to key on; a document is withheld because the change stream re-stamped it from its
parent. Six seconds, and reversible. Test is back exactly as it was.

### Case 9 — a ProjectNotification-parented document must be RETURNED (prod)

The positive half, and read-only, so it ran straight against production. ProjectNotifications are
parents (`worker/transform.js:150`) but are written to **no index**, so the risk is the cascade
over-withholding documents whose parent it cannot find.

```
notification-parented docs eagle-api serves : 80   (all 17 prod ProjectNotifications)
of those, eagle-search returns anonymously  : 80
withheld                                    : 0
```

Not a vacuous pass: the id filter was confirmed applied — never more rows returned than ids asked
for, which is the tell that `buildFilter` dropped the key and answered with the unfiltered corpus.

An eagle-admin token is enough for case 8; **eagle-admin access tokens live 5 minutes**, which is
not enough for unpublish → cascade → verify → republish unless the fixture is tiny. Pick a
one-document project, or plan on a second token for the republish.

## "Is eagle-search redundant now that DEMI supplies the data?" — asked 2026-08-21

One name, three things. Only one of them is dead weight.

| | what it is | redundant? |
|---|---|---|
| `eagle-search-prod` | an Azure AI Search **service**, Basic, 1 replica / 1 partition, still `running` | **Yes.** Frozen 2026-08-18, stale data, serves nothing. ~100 CAD/month as a rollback target. Delete on its trigger: **14 days of non-empty prod `SEARCH_API_PATH`.** |
| `eagle-search-api-prod` | the query + ingest **API**. Holds no data; queries `demi-search-prod` | **No.** It is the anonymous ACL gate. |
| `eagle-search-sync` (`6cdc9e-prod`) | the Mongo → index **worker** | **No.** It is what makes eagle-admin edits reach the index. |

**The API is the gate.** `service/query.js:206` — `read/any(r: search.in(r, 'public', ','))` — applied
to every caller, because every caller is anonymous. DEMI's API has anonymous public routes too
(`src/middleware/passiveAuth.js`, `VISIBILITY`), but **they read Cosmos**, DEMI's own registry.
Eagle's public search reads the `eagle-*` indexes, which carry Eagle's Mongo data and Eagle's ACLs.
Different dataset, different gate. Repointing eagle-public at demi-api is a re-platform of what
"public" means, not a teardown.

It is also load-bearing for a second reason: eagle-public's CSP is
`connect-src 'self' https://*.gov.bc.ca`, so the browser cannot reach `*.azurewebsites.net` at all.
Same-origin through rproxy is why this layer exists.

**The worker is the cascade.** It is the only thing carrying admin's Mongo edits into the index —
measured at **6 seconds** for an unpublish to withhold a child document. DEMI's indexers pull from
Cosmos every five minutes and know nothing about Eagle's Mongo. Remove the worker and publish /
unpublish silently stops reaching public search.

**When the worker does become redundant:** at the DEMI source-of-truth move, when Eagle stops being
written by admin. Even then only the Mongo half goes — `stamp.js`, `resync.js` and
`constrainToProject` port to whatever writes the index next.

**On the name.** The repo is called `eagle-search` and owns no search service; that is history, not
architecture. Renaming it is its own job — `SEARCH_API_PATH` values, rproxy's
`NGINX__EPIC__PROXY__SEARCH`, the bicep, CI workflow names, every wiki page — and worth doing
deliberately after the flip if the name keeps causing this question.

## Timeboxed flip on production — 2026-08-21, 68 seconds

**Not the cutover.** A deliberate flip-validate-revert on production to prove the one thing the Azure
preview cannot: that production's *own* bundle, reading real `/api/config`, switches backends when
the Mongo field changes — and switches back. The preview is pinned and never reads config, so it
says nothing about either direction. **The 14-day `eagle-search-prod` deletion clock did not start
here.**

```
06:04:24Z  db.epic.updateOne({_schemaName:'Config'}, {$set:{SEARCH_API_PATH:'/eagle-search'}})
06:05:02Z  /api/config serving it                                    (38s)
06:05:51Z  reverted to ''
06:06:10Z  /api/config back to empty                                 (19s)
```

**Propagation is ~40 seconds, not the two minutes previously assumed here.** `location =
/api/config` sets `proxy_cache globalcache`, but there is **no `proxy_cache_valid`** anywhere in
`nginx.conf` or the template, and eagle-api answers `cache-control: private` — so nginx never stores
it. Only the browser caches, `max-age=60`, and a fresh page load sees the change at once.

### While flipped

| check | result |
|---|---|
| production's bundle switched | **PASS** — Document + Project on eagle-search, `dataset=List` still eagle-api |
| `caribuu` — Mongo returns nothing for the misspelling | **1 result** |
| `site c` | **43** via eagle-search vs **1** via Mongo |
| ACL gate on the live public path | 100 chunk rows, **0** lacking `public` in `read[]` |
| `/api/config`, eagle-admin console | 200 / 200 |

### The revert, verified rather than assumed

A timeboxed test is only safe if the revert is proven, so it got the same rigour as the flip:

- `/api/config` **byte-identical** to the capture taken before the flip — all 15 keys, diffed
  programmatically, zero differences.
- `check-frontend.py --base https://projects.eao.gov.bc.ca --expect eagle-api` **PASS** (script since
  archived — the equivalent check is a browser on the AFD host).
- `site c` back to **1**; `caribuu` back to **0**.

One thing to know for the real flip: eagle-api answers a zero-match search with
`[{"searchResults":[],"meta":[]}]` — an **empty** `meta` array. Any check that reads
`meta[0].searchResultsTotal` throws `IndexError` on no results rather than reporting zero. eagle-search
returns a populated `meta` either way. Do not read that exception as an outage.

### What this leaves

The flip mechanism is proven end to end in both directions on production, in about a minute each
way. What remains before the real cutover is business sign-off — nothing technical.

## THE CUTOVER — 2026-08-21 06:10:51Z

```javascript
db.epic.updateOne({ _schemaName: 'Config' }, { $set: { SEARCH_API_PATH: '/eagle-search' } })
```

Live within seconds; `/api/config` served the new value at the first poll. Preceded by a
flip-validate-revert rehearsal at 06:04:24Z–06:06:10Z (68 seconds) which proved both directions,
including a byte-identical revert.

### Verified after the flip

```
browser, production's own bundle:  PASS — Document + Project on eagle-search, dataset=List on eagle-api
site c        43        caribuu   1        caribou  3        environmental assessment  35
ACL gate:     100 anonymous chunk rows, 0 lacking `public` in read[]
site 200      /admin/ 200
```

`caribuu` is the one to show people: a misspelling that returned **nothing** on Mongo and returns a
result now. `site c` going 1 → 43 is the same mechanism seen from the other side — BM25 matching
every token loosely. **Judge the top few hits, not the totals**; the counts changing is expected and
will generate "search is broken" reports from anyone comparing numbers.

### What the flip did NOT change

- **Document content search does not exist in production.** Prod runs the trimmed `v2.7.28` without
  the PUBLIC-124 content tab. `DocumentChunk` is routed but nothing queries it.
- **`dataset=List`** still goes to eagle-api, by design (`ApiService.AZURE_DATASETS`).
- **The Azure preview** is pinned and unaffected — it never reads `/api/config`.

### Consequences that start now

1. **The 14-day clock for deleting `eagle-search-prod` starts today** — deletable ~**2026-09-04**,
   provided `SEARCH_API_PATH` stays non-empty. It is a Basic search service, ~100 CAD/month, frozen
   since 2026-08-18 and serving nothing.
2. **The Azure preview is now redundant.** It existed to show DEMI-backed search without flipping;
   production does that itself. Tear it down per the checklist above.
3. **Business had not signed off at flip time.** They were evaluating on the preview. They will now
   see the new behaviour on the real site.

### Rollback

One field, ~40 seconds, no deploy:

```javascript
db.epic.updateOne({ _schemaName: 'Config' }, { $set: { SEARCH_API_PATH: '' } })
```

Rehearsed at 06:05:51Z and verified byte-identical against a pre-flip capture of all 15 config keys.

## Open

- `az login` before prod work: the Graph token expires on a 12-hour conditional-access window while
  ARM keeps working, which reads as a permissions problem and is not one. Currently valid — role
  assignments list back at scope.
- ~~Cases 8 and 9 of the leak suite~~ — **done 2026-08-20**, see "The last two cases" above.
- **Typesense secrets survive the teardown.** `secret/typesense-api-key` and the plaintext
  `TYPESENSE_SEARCH_KEY` in `cm/rproxy-config` remain in all three namespaces. Dev's secret is
  load-bearing — `eagle-api-dev` and `eagle-demi-api` hold `secretKeyRef`s that gate pod start.
- **`eagle-public-feat-typesense-angular21` — KEEP.** A branch preview in `6cdc9e-test`
  (Deployment, Service, Route, own helm release), not typesense infra despite the name. Deliberately
  left running: it carries UI work that may still be wanted. The source is safe on
  `origin/feat/typesense-angular21` (`3472fd9c`) — 207 lines over `develop` in
  `project-notifications-table-rows.component.{css,html}` — so the branch, not the pod, is what
  matters if the estate is ever swept. Removal is a hand `helm uninstall <release> -n 6cdc9e-test`
  — the `teardown-branch-preview` workflow was retired 2026-08-25 (eagle-public #806); nothing in
  OpenShift is deleted until Daniel says so.
- **The Azure preview is scaffolding and must be torn down** once business decides — see its
  teardown checklist above. Front Door route, the pinned bundle, and the storage role grant.
- **PUBLIC-124/125 are held**, so prod runs a trimmed line: eagle-api `v2.10.64`, eagle-public
  `v2.7.28`. Do not "catch prod up" to `v2.10.63` / `v2.7.26`, and do not deploy eagle-admin past
  `v2.5.17`.
