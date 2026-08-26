# Analytics Architecture

How EPIC integrates with [Penguin Analytics](https://github.com/digitalspace/penguin-analytics), the
separate service that captures user interaction events. This page covers the EPIC side. The
[Penguin Analytics wiki](https://github.com/digitalspace/penguin-analytics/wiki) covers the service
itself.

## Integration

```mermaid
graph TB
    User["eagle-admin / eagle-public"]
    Rproxy["rproxy (nginx)"]
    EagleAPI["eagle-api :3000<br/>MongoDB"]
    Analytics["penguin-analytics-api :3000<br/>TimescaleDB"]
    Metabase["Metabase"]

    User -->|"/api/*"| Rproxy
    User -->|"/analytics"| Rproxy
    Rproxy -->|proxy_pass| EagleAPI
    Rproxy -->|proxy_pass| Analytics
    Analytics -->|SQL| Metabase

    style User fill:#e3f2fd
    style Rproxy fill:#f3e5f5
    style EagleAPI fill:#fff4e6
    style Analytics fill:#e8f5e9
    style Metabase fill:#fce4ec
```

In local development `proxy.conf.js` routes both `/api` and `/analytics` to eagle-api, which has an
`/analytics` Express route that proxies to penguin-analytics at `ANALYTICS_SERVICE_URL` (default
`http://localhost:3001`).

Both `/analytics` and `/api/analytics` reach penguin-analytics through rproxy. The second path
exists because older cached copies of `env.js` point at it.

## Why /analytics is separate from /api

Penguin Analytics is a different repository, a different database, and a different deployment
lifecycle. Four properties follow from that and are worth stating.

Analytics endpoints are anonymous. eagle-public sends no user identification at all; eagle-admin
sends an anonymized GUID in the event body, not a JWT header. A separate path makes it obvious that
no auth headers belong there.

Analytics is write-heavy. TimescaleDB is built for high-rate inserts, automatic partitioning, and
compression; MongoDB holds EPIC project data and is not a time-series store. The two scale on
different signals, and an analytics outage must not take the API down with it.

A same-origin `/analytics` path avoids a CORS preflight on every event and is less likely to be
blocked by ad blockers than a third-party host.

| | `/api` | `/analytics` |
|---|---|---|
| Service | eagle-api | penguin-analytics-api |
| Database | MongoDB | TimescaleDB (PostgreSQL) |
| Auth | Keycloak JWT on protected routes | None |
| Traffic shape | Read/write CRUD | Write-heavy ingest |
| Retention | Permanent | Compressed after 7 days |

## Frontend configuration

Both frontends read analytics settings from `/api/config`. The values live in the single
`_schemaName: 'Config'` document in MongoDB — see [[Configuration Management|Configuration-Management]].

| Key | Effect |
|---|---|
| `ANALYTICS_API_URL` | Where events are posted; `/analytics` |
| `ANALYTICS_TRAFFIC_TRACKING` | UTM parameters, referrer, derived traffic channel |
| `ANALYTICS_ENHANCED_TRACKING` | Browser context: screen, device, network, timezone |
| `ANALYTICS_DEBUG` | Console logging of outgoing events |

Traffic source data is captured on first visit and persisted in localStorage by
`@analytics/original-source-plugin`. The derived `traffic_channel` is one of `chatbot`, `direct`,
`email`, `internal`, `referral`, `search`, `social`, `other`.

eagle-admin calls `identify(user.guid, …)` after Keycloak login and `reset()` on logout. It respects
`ANALYTICS_TRAFFIC_TRACKING` but always sends full browser context, because it is an authenticated
staff application where usage tracking is expected. eagle-public follows
`ANALYTICS_ENHANCED_TRACKING`.

## Events

| Event | Trigger | Key properties |
|---|---|---|
| `User Identified` | Login (eagle-admin) | `traits.username`, `traits.roles[]` |
| `Page Viewed` | Route navigation | `page_name`, `path`, `url` |
| `Button Clicked` | Button click | `button_text`, `section` |
| `Link Clicked` | Link click | `link_url`, `link_text` |
| `User Active` | Heartbeat | `is_active`, `seconds_since_activity` |
| `Session Ended` | Logout (eagle-admin) | `session_end` |

The two apps heartbeat differently, and the difference matters for ingest volume:

| App | Interval | Idle behaviour |
|---|---|---|
| eagle-public | 30 s | Always sends; `is_active` is false when the last interaction is over 60 s old |
| eagle-admin | 120 s | Skips the send entirely when idle over 5 minutes |

`Page Viewed` carries traffic source properties when `ANALYTICS_TRAFFIC_TRACKING` is on:
`traffic_channel`, `traffic_source`, `traffic_medium`, `traffic_campaign`, `traffic_content`,
`traffic_term`.

Full event schemas live in the
[Penguin Analytics event schema](https://github.com/digitalspace/penguin-analytics/wiki/Event-Schema).

## Privacy tiers

Collection is gated in two independent places.

```mermaid
flowchart TB
    subgraph Client["Browser"]
        Config[Read /api/config]
        Flag1{ANALYTICS_ENHANCED_TRACKING}
        Enhanced[Full browser context]
        Minimal[Path and title only]
    end

    subgraph Server["penguin-analytics"]
        Receive[Receive event]
        Flag2{GEO_ENRICHMENT_ENABLED}
        Enrich[Add country, city, ISP]
        Store[(TimescaleDB)]
    end

    Config --> Flag1
    Flag1 -->|true| Enhanced
    Flag1 -->|false| Minimal
    Enhanced --> Receive
    Minimal --> Receive
    Receive --> Flag2
    Flag2 -->|true| Enrich
    Flag2 -->|false| Store
    Enrich --> Store

    style Client fill:#e3f2fd
    style Server fill:#e8f5e9
```

The client tier is `ANALYTICS_ENHANCED_TRACKING` and `ANALYTICS_TRAFFIC_TRACKING`, both served from
`/api/config`. The server tier is `GEO_ENRICHMENT_ENABLED`, a penguin-analytics environment
variable set from `api.env.geoEnrichmentEnabled` in its Helm values; the chart default is off.

Enhanced client context adds screen and viewport size, pixel ratio, colour depth, platform, browser
and version, touch support, timezone, language, and connection type. Without it, an event carries
path and title only.

Geo enrichment adds `country`, `country_name`, `region`, `city`, `isp`, `asn`, and
`client_ip_hash`. Raw IPs are hashed, never stored; private ranges are skipped.

To read the live values for an environment, fetch `/api/config` and check the penguin-analytics
ConfigMap:

```bash
curl -s https://eagle-test.apps.silver.devops.gov.bc.ca/api/config | jq '{ANALYTICS_ENHANCED_TRACKING, ANALYTICS_TRAFFIC_TRACKING}'
oc get configmap penguin-analytics-config -n 6cdc9e-test -o jsonpath='{.data.GEO_ENRICHMENT_ENABLED}'
```

### GeoIP databases

penguin-analytics uses MaxMind GeoLite2. An initContainer downloads GeoLite2-City.mmdb and
GeoLite2-ASN.mmdb on pod startup, which adds roughly a minute to start time. A scheduled workflow
refreshes them monthly. Trigger it manually with:

```bash
gh workflow run update-geoip-databases.yml -f environment=dev --repo digitalspace/penguin-analytics
```

## Metabase dashboards

Dashboards are defined in YAML under `scripts/configs/` in the penguin-analytics repo, one file per
consuming app (`eagle-admin.yaml`, `eagle-public.yaml`). eagle-admin dashboards cover staff usage
and feature adoption; eagle-public dashboards cover public traffic, popular projects, and search
terms. Setup detail is in
[Penguin Analytics Metabase configuration](https://github.com/digitalspace/penguin-analytics/wiki/Metabase-Configuration).

## Deployment

Penguin Analytics runs in the same OpenShift namespace as the EPIC services, as three deployments:
`penguin-analytics-api` (with the GeoIP initContainer), `penguin-analytics-database` (TimescaleDB),
and `penguin-analytics-metabase`. rproxy routes `/analytics` to the API; Metabase has its own route.

Procedures are in
[Penguin Analytics deployment](https://github.com/digitalspace/penguin-analytics/wiki/Deployment).

## Storage

The eagle cluster (`6cdc9e`) uses the `netapp-block-standard` storage class. The database PVC is
sized in `helm/penguin-analytics/clusters/eagle.yaml`.

The `events` hypertable uses TimescaleDB column compression on chunks older than seven days,
achieving roughly 2.5–3x. Compression is defined in `db/migrations/002_enable_compression.sql`.

Check compression state:

```bash
oc exec deploy/penguin-analytics-database -n 6cdc9e-{env} -- psql -U analytics_user -d analytics -c "
SELECT
  pg_size_pretty(hypertable_size('events'::regclass)) AS total_size,
  (SELECT COUNT(*) FROM timescaledb_information.chunks WHERE hypertable_name='events' AND is_compressed) AS compressed_chunks,
  (SELECT COUNT(*) FROM timescaledb_information.chunks WHERE hypertable_name='events') AS total_chunks;
"
```

Apply the migration to an environment that lacks it. It is idempotent:

```bash
PASS=$(oc get secret penguin-analytics-secrets -n 6cdc9e-{env} -o jsonpath='{.data.POSTGRES_PASSWORD}' | base64 -d)
POD=$(oc get pods -n 6cdc9e-{env} -l app.kubernetes.io/name=penguin-analytics-database -o jsonpath='{.items[0].metadata.name}')
oc port-forward pod/$POD 5433:5432 -n 6cdc9e-{env} &
PGPASSWORD="$PASS" psql "postgresql://analytics_user@localhost:5433/analytics" \
  -f db/migrations/002_enable_compression.sql
kill %1
```

Check disk headroom and what is consuming it:

```bash
oc exec deploy/penguin-analytics-database -n 6cdc9e-prod -- df -h /home/postgres/pgdata

oc exec deploy/penguin-analytics-database -n 6cdc9e-prod -- psql -U analytics_user -d analytics -c "
SELECT source_app, event_type, COUNT(*) AS cnt
FROM events GROUP BY source_app, event_type ORDER BY cnt DESC LIMIT 15;
"
```

`User Active` is the highest-volume event type by a wide margin. Check it first when disk growth
looks wrong.

## Related pages

- [[API Architecture|API-Architecture]]
- [[Configuration Management|Configuration-Management]]
- [[Local Development|Local-Development]]
- [[Troubleshooting]] — Metabase crash loop, disk-full recovery
