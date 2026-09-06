# Analytics Architecture

How EPIC captures product and audit events. The service is
[eagle-analytics](https://github.com/digitalspace/eagle-analytics), a serverless Azure Functions app
that receives events from the frontends and from server-side apps, stores them in Log Analytics, and
serves the dashboard screens in eagle-demi-admin.

## Flow

```mermaid
flowchart LR
    Public["eagle-public<br/>analytics client"] -->|"Front Door"| APIM
    Admin["eagle-admin<br/>analytics client"] -->|"rproxy"| APIM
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
reaches that path through Azure Front Door; eagle-admin, which stays on OpenShift, reaches it through
rproxy. Both land on `demi-apim-<env>`, which rate-limits ingest and forwards to the Function
`analytics-api-fc-<env>`.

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

## Configuration

eagle-public and eagle-admin read four keys from `/api/config`, backed by the single
`_schemaName: 'Config'` document in eagle-api's MongoDB — see [[Configuration
Management|Configuration-Management]].

| Key | Effect |
|---|---|
| `ANALYTICS_API_URL` | Base path the client posts events to; `/analytics` |
| `ANALYTICS_ENHANCED_TRACKING` | Sends full browser context (screen, device, timezone) instead of path and title only |
| `ANALYTICS_TRAFFIC_TRACKING` | Adds UTM parameters, referrer and derived traffic channel to `Page Viewed` |
| `ANALYTICS_DEBUG` | Logs outgoing events to the browser console |

eagle-api, which posts its own events and audit rows through the analytics APIM gateway rather than
through rproxy, takes three settings from its own environment rather than from Mongo:
`ANALYTICS_API_URL` (the anonymous events API), `ANALYTICS_AUDIT_URL` (the keyed audit API) and
`ANALYTICS_API_KEY` (the APIM subscription key for the audit API, read from the OpenShift secret
`eagle-api-analytics`). `ANALYTICS_API_KEY` is optional: without it, events keep sending and only
audit rows go dark.

## Querying

Staff query through the Analytics Explorer and Dashboards screens in eagle-demi-admin, which build a
request from measure, dimension and filter pickers and never accept typed KQL. For anything the
builder cannot express, query the workspace directly.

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

## Migration status

eagle-analytics is built and not yet deployed to any environment (checked 2026-09-06). It replaces
[penguin-analytics](https://github.com/digitalspace/penguin-analytics) for eagle-public, eagle-admin,
eagle-api and eagle-demi. Cutover happens one app at a time by changing `ANALYTICS_API_URL` in eagle-api's
`Config` document, after a week of dual-write on test to compare event counts. Full steps: [eagle-analytics
`docs/MIGRATION.md`](https://github.com/digitalspace/eagle-analytics/blob/main/docs/MIGRATION.md).

epic-engage and the GC Notify webhook stay on penguin-analytics; nobody has decided to move them.

### Previous system

penguin-analytics is an Express API on TimescaleDB with Metabase for dashboards, running on
OpenShift. It still serves epic-engage and the GC Notify webhook. Its own docs are in the
[penguin-analytics wiki](https://github.com/digitalspace/penguin-analytics/wiki).

## Related pages

- [[API Architecture|API-Architecture]]
- [[Configuration Management|Configuration-Management]]
- [[Local Development|Local-Development]]
- [[Troubleshooting]]
