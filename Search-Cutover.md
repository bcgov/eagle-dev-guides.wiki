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
| Code merged | **done** | eagle-search#17 `93226d1` · eagle-demi#114 `4dc685f` · eao-nginx#33 `58d8cd3` |
| 0 · test exercises the path | **done** | `/api/config` → `/eagle-search`; proxied search 200; 3 / 809 / 28,607 |
| 0b · typesense sweep | **part done** | docs and skills done; live objects outstanding |
| 1a · rehearse cross-service grant | **done** | 404 not 403 — see below |
| 1b · stand up `demi-search-prod` | **next** | `rg-demi-prod` does not exist yet |
| 1c · deploy #17 to prod | not started | Daniel's — service and worker ship differently |
| 1d · repoint prod, refill | not started | Daniel's |
| 2 · backfill chunk corpus | not started | prod holds **0 chunks** today |
| 3 · leak-suite gate | not started | exits 2 against prod today, for want of fixtures |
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

## Next: 1b, stand up `demi-search-prod`

New `rg-demi-prod` in `c4b0a8-prod`, from `eagle-demi/azure/modules/ai-search.bicep` with the
committed `azure/ai-search.prod.bicepparam`. **Deploy the module directly** — never
`azure/main.bicep`, which stands up Cosmos, Foundry, an App Service and the static site
unconditionally.

Additive: nothing references it until 1d, so it changes no behaviour.

### Why DEMI gets a second environment at all

DEMI is a single thing today — **24 resources, all in `c4b0a8-test`**, none in dev, prod or tools.
Pointing prod Eagle at the existing `demi-search-test` is not available: it is
`publicNetworkAccess: Disabled`, reachable only through a private endpoint in
`c4b0a8-test-vwan-spoke`, while `eagle-search-api-prod` is VNet-integrated into
`c4b0a8-prod-vwan-spoke` — a different VNet in a different subscription. Bridging them means peering
the test and prod landing zones. And Azure AI Search cannot be moved between subscriptions, so
"promote the existing one" is create-new-and-populate either way.

## Waiting to be pushed

| repo | branch | what |
|---|---|---|
| `eao-nginx` | `fix/drop-stale-test-search-path` | drops the inert `config.searchApiPath` from test values |
| `eagle-search` | `fix/drop-localhost-cors-origin` | drops `http://localhost:4200` from the test CORS allowlist |
| `eagle-public` | `fix/proxy-eagle-search` | dev server proxies `/eagle-search`, so local search stops 404ing |

Neither of the first two takes effect on merge: `Deploy to Test` is dispatch-only, and the CORS
change needs `./scripts/deploy-infra.sh test` — the guarded path that reads `INGEST_KEY` back from
OpenShift instead of blanking it.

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
  ARM keeps working, which reads as a permissions problem and is not one.
- Running the leak suite's `--diff` against `projects.eao.gov.bc.ca` costs ~560 read-only GETs
  against the live public site.
- Whether prod still runs typesense cronjobs — needs prod cluster access.
