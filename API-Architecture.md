# API Architecture

Reference for eagle-api: how requests reach it, what it enforces, and the MongoDB patterns it
depends on. For the platform-wide picture see [[Architecture Overview|Architecture-Overview]].

**Technology**: Node.js, Express, MongoDB with Mongoose. Port 3000.
**Repository**: [bcgov/eagle-api](https://github.com/bcgov/eagle-api)

Surfaces:

- `/api/public/*` — unauthenticated reads
- `/api/*` — protected operations, Keycloak JWT
- `/api/config` — runtime configuration for the frontends
- `/api/docs` — Swagger UI

Routes are declared in `api/swagger/swagger.yaml`. An auto-wired router reads that file, registers
one Express route per operation, populates `req.swagger.params`, enforces Bearer auth, and calls the
matching controller.

## How requests reach eagle-api

Nothing bypasses rproxy. Every OpenShift Route in dev and test — `eagle-public` at `/`,
`eagle-admin` at `/admin/`, `eagle-api` at `/api` — targets the `rproxy` Service on `8080-tcp`.
rproxy then proxies to the right backend. On test and prod, Front Door serves `/admin/` from a storage
static website and calls `/api/*` on the `eagle-api` Route directly; see
[[Front Door Per-App Split|Front-Door-Per-App-Split]].

```mermaid
graph LR
    Browser --> Route["OpenShift Route<br/>→ rproxy:8080-tcp"]
    Route --> RProxy["rproxy (nginx)"]
    RProxy -->|"location /api"| API["eagle-api:3000"]
    RProxy -->|"location /admin/"| Admin["eagle-admin:8080"]
    RProxy -->|"location /"| Public["eagle-public:8080"]
    RProxy -->|"location /analytics"| PA["demi-apim-&lt;env&gt; (eagle-analytics)"]
    API --> Mongo[(MongoDB)]

    style Route fill:#e1f5ff
    style RProxy fill:#f3e5f5
    style API fill:#fff4e6
    style Mongo fill:#e8f5e9
```

Consequences worth knowing when debugging:

- A 503 on `/api/config` with all paths showing "Application is not available" is an rproxy
  problem, not an eagle-api problem.
- Several `/api` sub-paths have exact-match location blocks in eao-nginx that beat the general
  `location /api`. `location = /api/config` is one. Editing eagle-api alone will not change what
  those paths return.

Location blocks and caching rules live in [[Reverse Proxy Configuration|Reverse-Proxy-Configuration]].

## Rate limiting

eagle-api applies one sliding-window limiter with `express-rate-limit`. `trust proxy` is set to
`loopback, linklocal, uniquelocal`, so only in-cluster hops are trusted. Behind Front Door the
limiter keys on `X-Azure-SocketIP` when `X-Azure-FDID` matches env `FRONT_DOOR_ID` (Secret
`eagle-api-front-door`, helm `secrets.frontDoorId`); unset, it keys on `req.ip`.

| Setting | Value |
|---|---|
| Window | 60 s |
| Limit | 200 requests per IP |
| Scope | `app.use('/api', …)` — every `/api` route |
| Headers | IETF draft-7 `RateLimit-*`; legacy `X-RateLimit-*` suppressed |

`/api/health` is registered before the limiter, so probes are not counted.

nginx applies its own `limit_req` and `limit_conn` zones in front of this. A 429 can come from
either layer.

## Search backend selection

`SEARCH_API_PATH` decides where Project, Document and DocumentChunk searches are served from
(`api/controllers/search.js`). Set, they route to the external search service. Empty, they fall back
to eagle-api's own MongoDB queries.

The empty value is the kill switch, which is why the MongoDB fallback path must keep working. See
[[Eagle Search|Eagle-Search]].

## Search access control

`/api/public/search` and `/api/search` both route through `executeQuery` and enforce two independent
controls.

### Document ACL

Every document carries a `read` array of the roles allowed to see it.

| `read` value | Visible to |
|---|---|
| `['public']` | Everyone |
| `['sysadmin', 'staff']` | Staff and sysadmin |
| `['sysadmin']` | Sysadmin |

`api/aggregators/searchAggregator.js` enforces it at query time with a `$redact` stage against the
caller's Keycloak roles merged with `['public']`. A document whose `read` array shares no member
with that set is pruned. A document with no `read` field at all descends into sub-documents rather
than being dropped.

### Anonymous reads on protected routes

A route that declares `security: - Bearer: []` in `swagger.yaml` rejects an unauthenticated request,
with two exceptions: anything under `/public`, and an operation that also declares
`x-anonymous-read: true`. `api/helpers/auth.js` decides on that declaration.

eagle-public runs entirely without a token against `API_PATH` of `/api`, not `/api/public`. Two other
callers cannot send one either: eagle-admin opens documents with `window.open`, and the DEMI admin
panel reads eagle-api across an origin it deliberately withholds its token from. These operations
carry the flag:

| Operation | Why |
|---|---|
| `GET /search` | Search screens, and the `List` lookup at startup |
| `GET /project`, `GET /project/{projId}`, `GET /project/{projId}/pin` | Project pages |
| `GET /document`, `GET /document/{docId}`, `GET /document/{docId}/download` | Document lists and downloads |
| `GET /document/{docId}/fetch`, `GET /document/{docId}/fetch/{filename}` | eagle-admin opens these with `window.open`, which cannot attach a bearer |
| `GET /commentperiod`, `GET /commentperiod/{commentPeriodId}` | Comment period pages |
| `GET /organization` | Proponent names |
| `GET /materialized-views/status` | DEMI admin's Uptime screen — the one entry eagle-public does not call |

The flag changes nothing when a token is sent: it is still verified, and `x-security-scopes` still
applies, so staff get their elevated results on the same route. It only decides what happens when no
token is sent at all.

`test/helpers/anonymousRead.test.js` asserts the list against the real `swagger.yaml`, so adding an
operation to it fails the build until the list is updated too.

### Telling real auth from synthetic

`api/middleware/swagger-security.js` always sets `auth_payload` on `req.swagger.params`, including
on unauthenticated public routes, where it injects
`{ realm_access: { roles: ['public'] }, preferred_username: 'public' }` so controllers always have
something to read.

Checking `!!auth_payload` therefore always returns true and is useless as an auth signal. Check the
roles instead — the synthetic payload has exactly `['public']`, and a real token always carries more:

```js
const isAuthenticated = !(roles.length === 1 && roles[0] === 'public');
```

### Pagination caps

Page size is capped to limit bulk extraction. Default is 25.

| Caller and dataset | Cap |
|---|---|
| `dataset=List`, any caller | 500 |
| Unauthenticated, `dataset=Document` | 100 |
| Everything else | 1000 |

A negative `pageSize` is rejected with `400 {"message":"pageSize must be a positive integer"}`
before the aggregation runs. Constants are at module level in `api/controllers/search.js`.

`test/smoke/read-access-control.test.js` in eagle-api exercises these controls against a live
environment.

## MongoDB query patterns

### Collation is mandatory

Every eagle-api query uses `.collation({ locale: 'en', strength: 2 })` for case-insensitive
matching. Any index on the `epic` collection must be created with the same collation, or MongoDB
ignores it and falls back to a full collection scan.

Migration `20260408000000-addCollatedIndexes` creates four, all collated:

| Index | Fields | Covers |
|---|---|---|
| `idx_schemaName_en` | `{_schemaName:1}` | All schema-filtered queries |
| `idx_document_by_project` | `{_schemaName:1, project:1}` | Document and CommentPeriod lists |
| `idx_comment_by_period` | `{_schemaName:1, period:1}` | Comments by period |
| `idx_recentActivity_active_pinned_date` | `{_schemaName:1, active:1, pinned:-1, dateAdded:-1}` | Homepage recent activity |

### Put $limit before $lookup for small results

`Utils.runDataQuery()`, the generic aggregation builder, runs `$lookup` stages before `$sort` and
`$limit`. That is correct for paginated lists but wasteful for endpoints that return a small fixed
number of rows: every joined document is processed before pagination discards nearly all of them.

If an endpoint needs a handful of results out of thousands, write a custom pipeline that sorts and
limits first.

```
✅  $match → $sort → $limit(4) → $lookup → $lookup
❌  $match → $lookup(all rows) → $sort → $limit(4)
```

`api/controllers/recentActivity.js` is the reference implementation.

This order only holds when the sort field is already on the row, or the row's own id can stand in
for it.

A Project sort on a joined field — `proponent`, `currentPhaseName`, `eacDecision`,
`CEAAInvolvement`, `applicableRegulation` — and a RecentActivity sort on `project.*` still run the
join first: `searchCollection` in `api/controllers/search.js` detects the sort and reorders the
`$lookup`/`$unwind` stages ahead of `$sort`/`$skip`/`$limit` for that request only.

A Document sort on `type`, `milestone` or `project.*` does not join first. `withSortRanks` in
`api/aggregators/documentAggregator.js` fetches every List item (for `type`/`milestone`) or every
Project (for `project.*`) once, case-insensitively by name, and ranks each row with
`$indexOfArray` against that list — a row whose id is not in the list ranks lowest. It sorts and
pages on the rank, then runs the join on the page only.

Every `$sort` stage in both paths carries an `_id` tiebreak (`withIdTiebreak`, exported from both
`api/helpers/aggregators.js` and `api/helpers/utils.js`), so a page cannot repeat or skip a row
when the sort field ties. A request with no `sortBy` still gets a `$sort` on `_id` alone, for the
same reason.

## Materialized views

Expensive aggregations are pre-computed on a schedule and cached in the `materialized_views`
collection. Frontends read that collection rather than aggregating across millions of documents.

```
CronJob (eagle-api image)
  └─ worker/matview-worker.js
       └─ direct MongoDB connection, no HTTP
            └─ api/materialized_views/updateViews.js
                 └─ report files in api/materialized_views/reports/
                      → bulkWrite (replaceOne + upsert) into materialized_views
```

The CronJob runs the worker directly. Rebuilds never consume API server resources and are unaffected
by API restarts.

### Subsets

The `SUBSET` environment variable selects what to rebuild.

| SUBSET | Views | Schedule |
|---|---|---|
| `hot` | `projectInfo`, `projectStatsFull`, `organizations`, `contactDetails` | `*/30 * * * *` |
| `cold` | Everything else | `0 2 * * *` |
| `all` | Both | On demand |

### Run lock

A document in `_system_locks` prevents concurrent runs. Acquisition is atomic through
`findOneAndUpdate`, so only one pod wins even when CronJobs start simultaneously; the loser gets a
duplicate-key error and returns immediately.

The lock goes stale after 60 minutes, which covers a crashed pod. `forceRelease` breaks it
immediately. A `lastRun` record is written on every completion, success or failure, holding
`completedAt`, `durationMs`, `succeeded[]`, and `failed[]`.

### Management endpoints

Both need a Keycloak Bearer token.

- `GET /api/materialized-views/status` — lock state and `lastRun` per subset
- `POST /api/materialized-views/refresh` with `{ "subset": "hot", "force": false }` — returns `202`
  and rebuilds in the background; `force: true` overrides a stuck lock

### Writes

Each report writes with `replaceOne` and `upsert` inside a single `bulkWrite`, so a rerun replaces
rows rather than appending duplicates.

### Indexes on the audit collection

Cold-view aggregations scan the `audit` collection and need two indexes:

```js
db.audit.createIndex({ objId: 1 });
db.audit.createIndex({ action: 1, objId: 1 });
```

Create both when standing up a new environment.

## The List collection

`_schemaName: 'List'` documents define dropdown options, status codes, and regulatory metadata.
Project fields such as `eacDecision`, `CEAAInvolvement`, `currentPhaseName`, and
`applicableRegulation` store `ObjectId` references into it rather than strings. Option metadata,
such as a regulator's URL, lives in the list item's `item` field.

`addProjectLookupAggrs` in `api/helpers/aggregators.js` runs the `$lookup` and `$unwind` stages that
resolve these references before a project is returned. Frontends read the resolved properties, for
example `applicableRegulation.name` and `applicableRegulation.item`, and hard-code none of them.

Schemas are in [[Project Data Models|Project-Data-Models]].

## Logging

eagle-api logs through winston: `require('winston').loggers.get('default')`. New code paths use it.
Never `console.log`.

## Related pages

- [[Architecture Overview|Architecture-Overview]]
- [[Reverse Proxy Configuration|Reverse-Proxy-Configuration]]
- [[Configuration Management|Configuration-Management]]
- [[Analytics Architecture|Analytics-Architecture]]
- [[Async Jobs|Async-Jobs]]
