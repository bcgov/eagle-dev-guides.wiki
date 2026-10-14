# Analytics Architecture

How EPIC captures product and audit events. The service is
[eagle-analytics](https://github.com/digitalspace/eagle-analytics), a serverless Azure Functions app
that receives events from the frontends and from server-side apps, stores them in Log Analytics, and
serves the dashboard screens in eagle-demi-admin.

## Flow

```mermaid
flowchart LR
    Public["eagle-public<br/>analytics client"] -->|"Front Door"| APIM
    Admin["eagle-admin<br/>analytics client"] -->|"Front Door (test, prod)"| APIM
    API["eagle-api<br/>server events"] --> APIM
    DEMI["eagle-demi<br/>auditEvent()"] --> DCR
    APIM["demi-apim-&lt;env&gt;<br/>/analytics"] --> Func
    Func["analytics-api-fc-&lt;env&gt;"] --> DCR["Direct DCR"]
    DCR --> WS[("analytics-logs-&lt;env&gt;")]
    WS --> Events["EagleEvents_CL"]
    WS --> Daily["EagleEventsDaily_CL"]
    WS --> Audit["EagleAudit_CL"]
    Func --> Tables[("Table Storage<br/>dashboards")]
    Admin2["eagle-demi-admin<br/>Analytics Explorer"] -->|"query"| Func
```

eagle-public and eagle-admin carry the same client package, `@digitalspace/eagle-analytics-client`. It
batches events, sends them on a beacon when a tab closes, and posts to `/analytics`. eagle-public
reaches that path through Azure Front Door. eagle-admin calls `/api/usage/*` and `/analytics` with relative paths on its own host: the request goes through Front Door. It lands on `demi-apim-<env>`, which rate-limits ingest and forwards to the Function
`analytics-api-fc-<env>`.

Both eagle-public release lines vendor the client (see [[Eagle Public Release
Lines|Eagle-Public-Release-Lines]] for what "line" means). The Angular `develop` line carries it from
the branch `feat/develop-eagle-analytics`; the React `react` line carries it with the penguin-analytics
dual-write removed. Both stay anonymous — neither calls the client's `identify()` — and both run with
`enhancedTracking` on and `trafficTracking` off. Both read `EAGLE_ANALYTICS_URL` from `/api/config`
(value `/api/usage` on every environment); Front Door routes that path to the gateway and rewrites
it to `/analytics/`. See [[Front Door Per-App Split|Front-Door-Per-App-Split]].

The Function checks the request's `Origin` header against `ALLOWED_ORIGINS` (bicep param
`allowedOrigins`, set in `azure/main.test.bicepparam`) and returns 403 for a host not on the list.
Every frontend host that posts events, including the eagle-public `react` line's Azure site, must be
added there, and the infra redeployed by hand with `scripts/deploy-infra.sh test` before that host's
events are accepted.

eagle-api posts server-side events and staff audit rows through the same gateway, on two separate
APIM APIs: an anonymous one for events, a keyed one for audit. Server rows carry no session id — they
come from a pod handling a request, not a browser tab — and the user id, where one is attached, is
the caller's Keycloak `sub`. Audit rows come only from `recordAction()` calls that pass the request's
`args` through, which today is the project, document and comment period write handlers; every other
controller's `recordAction()` call still writes eagle-api's own Mongo `Audit` collection but does not
reach eagle-analytics.

eagle-demi posts staff audit rows straight to the Direct data collection rule, bypassing the
Function, using its own managed identity.

The Function writes events into `EagleEvents_CL` and audit rows into `EagleAudit_CL`, both in the
`analytics-logs-<env>` Log Analytics workspace. A summary rule rolls `EagleEvents_CL` into
`EagleEventsDaily_CL` every 24 hours. The same Function answers query requests from
eagle-demi-admin's Analytics Explorer screens, compiling a JSON builder request into KQL rather than
accepting KQL from the browser. Saved dashboards are entities in Table Storage, not a database.

Full schema, endpoints and limits: [eagle-analytics
`docs/EVENT-SCHEMA.md`](https://github.com/digitalspace/eagle-analytics/blob/main/docs/EVENT-SCHEMA.md).

## Privacy

- No cookies, no consent banner. The session id lives in `sessionStorage`, so it is per browser tab
  and gone when the tab closes.
- No IP address is stored on product events. The caller's address resolves country, region and city
  once, in memory, and is then dropped.
- User id (the Keycloak `sub`) is attached to events from the two admin apps — eagle-admin and
  eagle-demi-admin — to eagle-api server events made on an authenticated request (a signed-in
  document download, for example), and to every audit row, which exists to be attributable.
  Anonymous events, such as a public document download, carry no user id.
- Retention: 400 days for raw events (`EagleEvents_CL`), 730 days for the daily rollup
  (`EagleEventsDaily_CL`), 2556 days (seven years) for audit rows (`EagleAudit_CL`).
- eagle-public sends the typed search term with the `Search Executed` event, stored as
  `Detail.search_term`. It is kept as typed so staff can see what visitors search for. The public
  search box takes no login and no personal fields, so the term is not linked to a person, and the
  session id stays per tab and is never reused. Search terms follow the same 400 day raw and 730 day
  daily retention as other events.

## Configuration

eagle-public and eagle-admin read one key from `/api/config`, backed by the single
`_schemaName: 'Config'` document in eagle-api's MongoDB — see [[Configuration
Management|Configuration-Management]].

| Key | Effect |
|---|---|
| `EAGLE_ANALYTICS_URL` | Base path the client posts events to; `/api/usage` |

eagle-api, which posts its own events and audit rows straight to the analytics APIM gateway rather
than through Front Door, takes three settings from its own environment rather than from Mongo:
`ANALYTICS_API_URL` (the anonymous events API), `ANALYTICS_AUDIT_URL` (the keyed audit API) and
`ANALYTICS_API_KEY` (the APIM subscription key for the audit API, read from the OpenShift secret
`eagle-api-analytics`). `ANALYTICS_API_KEY` is optional: without it, events keep sending and only
audit rows go dark.

## Querying

Staff query through the Analytics Explorer and Dashboards screens in eagle-demi-admin, which build a
request from measure, dimension and filter pickers and never accept typed KQL. For anything the
builder cannot express, query the workspace directly.

The builder can optionally union in eagle-demi's own events, read cross-workspace from
`DemiEventsHourly_CL`, not the raw `DemiEvents_CL`: the raw table is on the Auxiliary plan, which
answers an interactive query with no rows, while the hourly rollup is on the Analytics plan and
carries pre-summed events and users.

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

## Retired: penguin-analytics

eagle-analytics replaces penguin-analytics (an Express API on TimescaleDB with Metabase for
dashboards) for eagle-public, eagle-admin, eagle-api and eagle-demi. penguin-analytics is
uninstalled from `6cdc9e-dev`, `6cdc9e-test` and `6cdc9e-prod`, along with the standalone `metabase`
Helm release in `6cdc9e-prod`. Final `pg_dump` files sit on the ops box under
`/root/backups/penguin/`.

epic-engage keeps its own copy of penguin-analytics in `c72cba-*`, including the GC Notify webhook.
That copy belongs to the Engage team and is out of scope here.

## Related pages

- [[API Architecture|API-Architecture]]
- [[Configuration Management|Configuration-Management]]
- [[Local Development|Local-Development]]
- [[Troubleshooting]]
