# Eagle DEMI Re-Push and Backfill

How to resend Eagle records to DEMI, undo the retired staff read rule on stored rows, and check
DEMI against eagle-api. Background: [[Eagle DEMI|Eagle-DEMI]].

## Re-push records from eagle-api

The push sweep re-sends rows flagged `demiPushPending` on its own (see [[Eagle DEMI Push Sweep|Eagle-DEMI-Push-Sweep]]). Use this script for rows with no flag, such as a backfill or a DEMI reseed. The script does not touch the pending fields: a flagged row it re-sends stays flagged until the sweep clears it, and a failed re-push does not flag the row.

Every push sends Eagle's `read` and rebuilds the row's access from it. A project push also re-cascades its documents.

A DEMI-side narrowing or takedown of a project or document survives a re-push (`levelHeldAt`). Other kinds are not held: remove their taken-down and narrowed ids from the id file. Projects and documents go by `--ids-file`, because of volume, and the script refuses a live project run without one.

Kinds are singular camelCase: `project`, `document`, `commentPeriod`, `comment`, `organization`,
`projectNotification`, `recentActivity`, `user`, `group`, `inspection`, `inspectionElement`,
`inspectionItem`.

1. Open a shell in an eagle-api pod for the target environment. On prod, set `LOG_LEVEL=info` in
   that shell. The prod pod runs at `error`, which hides the progress lines.
2. Dry run (the default) and read the counts:

   ```bash
   node scripts/demi-repush.js --kind commentPeriod
   ```

3. Run it live:

   ```bash
   node scripts/demi-repush.js --kind commentPeriod --live --state /tmp/repush.json
   ```

   For projects or documents, add `--ids-file <file>`. For projects, add `--concurrency 1` too.

| Flag | Use |
|------|-----|
| `--kind <name>`, `--kinds <a,b>` | One kind, or several run in order |
| `--ids-file <path>` | Only these 24-character Mongo ids, separated by newlines, spaces or commas |
| `--live` | Push. Without it nothing is pushed |
| `--concurrency N` | Pushes in flight. Default 4 |
| `--rate N` | HTTP calls a minute, retries included. Default 150. The subscription allows 300, shared with the live pods |
| `--state <path>` | Checkpoint file. A rerun resumes after it |
| `--continue-on-failure` | With several kinds, go on after a kind had failures |

Exit codes: 0 all pushed, 1 run failed, 2 bad arguments or DEMI not configured, 3 DEMI refused some
records.

The `--state` file records `lastId`, the last record read, whether it landed or failed. A rerun with
the same `--state` starts after it. Ids DEMI refused collect in `failedIds`, and a resume skips
them. To retry them, put them in an `--ids-file` and give a separate `--state` path: a run over a
different id list starts its state file over.

The script reads a kind through a cursor, 100 records per batch. If Mongo drops the cursor
(`CursorNotFound`), the script reopens it after the last `_id` read, up to 3 times in a row.

## Re-push after a push-shape change

`eagle-api` pushes every write to DEMI through `api/helpers/demiPush.js`. A release that changes what that helper sends (an added resolved field, a renamed field, an added kind) leaves stored DEMI documents in the old shape until they are re-pushed. DEMI's AI Search data source reads the new field path, so old documents show as empty on the public site.

A migration that changes a mirrored record needs a re-push too. Its `DEMI:` note rule is in eagle-api `migrations/README.md`; see [[Eagle DEMI|Eagle-DEMI#migrations]].

After deploying an eagle-api tag that changes `demiPush.js`, re-push the affected kinds on that
environment: `project`, `document`, `commentPeriod`, `comment`, `organization`,
`projectNotification`. Do not re-push `recentActivity` on prod: a pushed Update emails subscribers for
every published, unclaimed update unless DEMI includes the 7-day notify window (#448). The state of
#448 is in eagle-api `migrations/README.md`.

Run from the eagle-api pod, with `LOG_LEVEL=info` set as in step 1 above.

1. Build the id files, one per run below. The project file holds only the projects that need the
   changed shape. From every file, projects and children alike, remove:
   - ids of kinds other than `project` and `document` with a `record.takedown` or `record.narrow`
     row in the DEMI audit log;
   - ids that are both a hidden notification in DEMI and a Track project id;
   - documents and comments whose parent is a project notification: DEMI does not limit a
     notification's children to what the notification allows.
2. Dry run each command below with the same kinds and `--ids-file`, without `--live`. It prints the
   count and sends nothing:

   ```bash
   node scripts/demi-repush.js --kind project --concurrency 1 --ids-file /tmp/project-ids.txt
   ```

3. Projects, on their own and one at a time:

   ```bash
   node scripts/demi-repush.js --kind project --concurrency 1 --ids-file /tmp/project-ids.txt --state /tmp/repush-project.json --live --rate 60
   ```

   The script only runs projects at `--concurrency 1`. A project push makes DEMI update every
   document under it, which can outlast eagle-api's 10 s limit per attempt. The retry then starts
   a second update of the same project while the first still runs.
4. Notifications, then documents:

   ```bash
   node scripts/demi-repush.js --kinds projectNotification,document --ids-file /tmp/notification-document-ids.txt --state /tmp/repush-nd.json --live --rate 60
   ```

5. Comment periods, then comments:

   ```bash
   node scripts/demi-repush.js --kinds commentPeriod,comment --ids-file /tmp/period-comment-ids.txt --state /tmp/repush-pc.json --live --rate 60
   ```

`--kinds` runs kinds in the order given and stops after a kind with failures, because the children of
a failed parent would all be refused. With `--kinds`, `--state` becomes one file per kind
(`/tmp/repush-nd.projectNotification.json`). A rerun with the same command resumes where it stopped.

The live pods share the 300-call limit without pacing of their own. Start at `--rate 60`, watch for
`429` responses (`push-dropped ... rejected 429` lines, or APIM metrics), and raise the rate only
while none appear.

A push that never lands logs a `push-dropped` line. eagle-api `migrations/README.md` shows how to
turn those lines into an `--ids-file` for a rerun; remove the step 1 ids from it first.

The DEMI indexer picks up re-pushed rows on its 5 minute schedule. Verify with
`GET https://<public host>/demi-projects/<id>`, which returns resolved objects, not bare id strings,
and DEMI `GET /health/search-data`, which returns `200`.

## Reverse the staff read rule on stored rows

`backfill-eagle-ladder.js --reverse` rewrites rows that carry the `staff` token the retired
Eagle-mirror rule added. It changes a row only when the stored `read[]` is exactly what that rule
and the old cap give for the same Eagle read and parent. Held rows, sealed rows and rows that differ
are left alone.

The script exits 2 and writes nothing while `src/helpers/eagle-acl.js` in the build still exports
`withEagleStaff` or `seedAcl`.

1. Deploy a DEMI build without that rule.
2. Dry run on the devbox and read the per-container counts:

   ```bash
   scripts/demi-devbox.sh run --env test -- 'git pull && yarn install && node src/scripts/backfill-eagle-ladder.js --reverse'
   ```

3. Run it live:

   ```bash
   scripts/demi-devbox.sh run --env test -- 'git pull && yarn install && node src/scripts/backfill-eagle-ladder.js --reverse --live'
   ```

4. If a container reports `stale`, run step 3 again. A `failed` count makes the script exit 1.

## Check parity with eagle-api

`src/scripts/parity-eagle.js` replays eagle-api reads against eagle-api and DEMI with one identity
and diffs the rows. It needs only a bearer token, read from the variable `--token-env` names.

| Flag | Use |
|------|-----|
| `--identity` | `anonymous`, `staff` or `sysadmin` |
| `--token-env <VAR>` | Variable holding the bearer token |
| `--known-ids <file>` | Ids already explained. Repeatable |
| `--emit-ids <file>` | Write the ids of rows in a known class |
| `--only <read>` | One read |
| `--max-pages <n>` | Stop after n pages |
| `--download-sample <n>` | Compare n downloaded files |

`src/scripts/parity-map.js` groups known differences into the classes `schema-default-false`,
`seeded-from-prod`, `ladder-above-public`, `display-name-from-file-name` and
`orphan-parent-missing-in-eagle`. Any other difference counts as unexplained and exits 1.
