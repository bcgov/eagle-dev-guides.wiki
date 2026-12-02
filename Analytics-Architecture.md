# Analytics Architecture

How EPIC captures product and audit events. The service is
[eagle-analytics](https://github.com/digitalspace/eagle-analytics), a serverless Azure Functions app.
It receives events from the frontends and server-side apps, stores them in Log Analytics and serves
the staff query API. The staff dashboard UI is retired; EPIC.centre 2 (planned) will host it.

## Flow

Events reach Log Analytics through the gateway and the Function.

```mermaid
flowchart LR
    Public["eagle-public"] & Admin["eagle-admin"] -->|Front&nbsp;Door| APIM["demi-apim"]
    API["eagle-api"] --> APIM
    APIM --> Func["Function"]
    DEMI["eagle-demi"] --> DCR["Direct<br/>DCR"]
    Func --> DCR
    DCR --> WS[("Log<br/>Analytics")]
```

Dashboards read through the same Function.

```mermaid
flowchart LR
    Explorer["Staff dashboards (EPIC.centre 2, planned)"] -->|query| Func["Function"]
    Func --> WS[("Log Analytics")]
    Func --> Tables[("Table Storage")]
```

eagle-public and eagle-admin carry the same client package, `@digitalspace/eagle-analytics-client`. It
batches events, sends them on a beacon when a tab closes, and posts to `/analytics`. eagle-public
and eagle-admin reach that path through Azure Front Door (routes `usage` and `analytics`, see
[[Front Door Per-App Split|Front-Door-Per-App-Split]]). Both land on `demi-apim-<env>`, which
rate-limits ingest and forwards to the Function `analytics-api-fc-<env>`.

Both eagle-public release lines (see [[Eagle Public Release Lines|Eagle-Public-Release-Lines]]) vendor
the client. Both stay anonymous: neither calls `identify()`.

The Angular `develop` line runs with `enhancedTracking` on and `trafficTracking` off. The React `react`
line reads both from `ANALYTICS_ENHANCED_TRACKING` and `ANALYTICS_TRAFFIC_TRACKING`, which default to
false.

Both lines read `EAGLE_ANALYTICS_URL` from `/api/config` (value `/api/usage` on every environment).
Front Door routes that path to the gateway and rewrites it to `/analytics/`. See
[[Front Door Per-App Split|Front-Door-Per-App-Split]].

The Function checks the request's `Origin` header against `ALLOWED_ORIGINS` (bicep param
`allowedOrigins`, set in `azure/main.test.bicepparam`) and returns 403 for a host not on the list.
Every frontend host that posts events must be on it, including the eagle-public `react` line's Azure
site. After adding a host, deploy the infrastructure to test through the `infra.yaml` workflow; events
are accepted only after that. A pull request that changes `azure/**` runs a what-if on test, and a
push to `main` applies it. The eagle-analytics README, "Deploy", owns the trigger table and the prod
steps.

eagle-api posts server-side events and staff audit rows through the same gateway, on two separate
APIM APIs: an anonymous one for events, a keyed one for audit. Server rows carry no session id,
because they come from a pod handling a request, not a browser tab. The user id, where one is
attached, is the caller's Keycloak `sub`.

Audit rows come only from `recordAction()` calls that pass the request's `args` through. These are
the project, document and comment period write handlers. Every other controller's `recordAction()`
call writes eagle-api's own Mongo `Audit` collection but does not reach eagle-analytics.

eagle-demi posts staff audit rows straight to the Direct data collection rule, bypassing the
Function, using its own managed identity.

The Function writes events into `EagleEvents_CL` and audit rows into `EagleAudit_CL`, both in the
`analytics-logs-<env>` Log Analytics workspace. A summary rule rolls `EagleEvents_CL` into
`EagleEventsDaily_CL` every 24 hours. The same Function answers query requests from
staff dashboards, compiling a JSON builder request into KQL rather than
accepting KQL from the browser. Saved dashboards are entities in Table Storage, not a database.

Full schema, endpoints and limits: [eagle-analytics
`docs/EVENT-SCHEMA.md`](https://github.com/digitalspace/eagle-analytics/blob/main/docs/EVENT-SCHEMA.md).

## Privacy

- No cookies, no consent banner. The session id lives in `sessionStorage`, so it is per browser tab
  and gone when the tab closes.
- No IP address is stored on product events. The caller's address resolves country, region and city
  once, in memory, and is then dropped.
- The Keycloak `sub` user id is attached to events from the staff app eagle-admin.
- It also goes on eagle-api server events made on an authenticated request, such as a signed-in document download.
- Every audit row carries it, because audit rows exist to be attributable.
- Anonymous events, such as a public document download, carry no user id.
- Retention: 400 days for raw events (`EagleEvents_CL`), 730 days for the daily rollup
  (`EagleEventsDaily_CL`), 2556 days (seven years) for audit rows (`EagleAudit_CL`).
- eagle-public sends the typed search term with the `Search Executed` event, stored as
  `Detail.search_term`. It is kept as typed so staff can see what visitors search for.
- The public search box takes no login and no personal fields, so the term is not linked to a
  person. The session id stays per tab and is never reused.
- Search terms follow the same 400 day raw and 730 day daily retention as other events.

## Configuration

eagle-public and eagle-admin read one key from `/api/config`, backed by the single
`_schemaName: 'Config'` document in eagle-api's MongoDB — see [[Configuration
Management|Configuration-Management]].

| Key | Effect |
|---|---|
| `EAGLE_ANALYTICS_URL` | Base path the client posts events to; `/api/usage` |

eagle-api posts its own events and audit rows straight to the analytics APIM gateway, not through
Front Door. It takes three settings from its own environment, not from Mongo.

| Setting | Meaning |
|---|---|
| `ANALYTICS_API_URL` | The anonymous events API |
| `ANALYTICS_AUDIT_URL` | The keyed audit API |
| `ANALYTICS_API_KEY` | The APIM subscription key for the audit API, read from the OpenShift secret `eagle-api-analytics`. Optional: without it, events keep sending and only audit rows go dark |

## Querying

The query API serves the staff dashboards. The Analytics Explorer and Dashboards screens are retired,
and EPIC.centre 2 (planned) will host them. A client builds a request from measure, dimension and
filter pickers and never sends typed KQL. For anything
the builder cannot express, query the workspace directly.

The builder can optionally union in eagle-demi's own events. It reads them cross-workspace from
`DemiEventsHourly_CL`, not the raw `DemiEvents_CL`. The raw table is on the Auxiliary plan and
answers an interactive query with no rows; the hourly rollup is on the Analytics plan.

```kql
EagleEvents_CL
| where TimeGenerated > ago(7d) and SourceApp == "eagle-public"
| summarize Events = count(), Sessions = dcount(SessionId) by EventName
| order by Events desc
```

```kql
EagleAudit_CL
| where TimeGenerated > ago(30d)
| summarize count() by ActorName, Action
| order by count_ desc
```

Endpoint and auth reference: [eagle-analytics
`README.md`](https://github.com/digitalspace/eagle-analytics/blob/main/README.md).

## penguin-analytics backups

Final `pg_dump` files of penguin-analytics (an Express API on TimescaleDB with Metabase for
dashboards) sit on the ops box under `/root/backups/penguin/`. It is uninstalled from `6cdc9e-dev`,
`6cdc9e-test` and `6cdc9e-prod`, along with the standalone `metabase` Helm release in `6cdc9e-prod`.

epic-engage keeps its own copy of penguin-analytics in `c72cba-*`, including the GC Notify webhook.
That copy belongs to the Engage team and is out of scope here.

## Related pages

- [[API Architecture|API-Architecture]]
- [[Configuration Management|Configuration-Management]]
- [[Local Development|Local-Development]]
- [[Troubleshooting]]
