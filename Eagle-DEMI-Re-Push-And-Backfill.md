# Eagle DEMI Re-Push and Backfill

How to resend Eagle records to DEMI, undo the retired staff read rule on stored rows, and check
DEMI against eagle-api. Background: [[Eagle DEMI|Eagle-DEMI]].

## Re-push records from eagle-api

A DEMI-side narrowing or takedown survives a re-push (`levelHeldAt`), so a whole-kind re-push is
safe for every kind. Projects and documents still go by `--ids-file`, because of volume. A live
project run requires it.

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
| `--ids-file <path>` | Only these 24-character ids |
| `--live` | Push. Without it nothing is pushed |
| `--concurrency N` | Pushes in flight. Default 4 |
| `--rate N` | HTTP calls a minute. Default 150. The subscription allows 300, shared with the live pods |
| `--state <path>` | Checkpoint file. A rerun resumes after it |
| `--continue-on-failure` | With several kinds, go on after a kind had failures |

Exit codes: 0 all pushed, 1 run failed, 2 bad arguments or DEMI not configured, 3 DEMI refused some
records.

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
