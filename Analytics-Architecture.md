# Analytics Architecture - Penguin Analytics Integration

## Overview

The EPIC platform integrates with **Penguin Analytics**, a dedicated microservice for capturing user interaction events and generating insights through time-series analysis. The analytics system is designed for high-volume event ingestion with minimal performance impact on the core application.

## Service Architecture

```mermaid
graph TB
    User["User Interactions<br/>page views, clicks, form submissions, navigation"]
    
    Frontend["Frontend (Angular)<br/>AnalyticsService<br/>penguin-analytics-plugin.ts"]
    
    Route["OpenShift Route (/)<br/>→ rproxy (nginx)"]
    
    API["penguin-analytics-api<br/>Node.js/Express<br/>Port 3000"]
    
    DB[("TimescaleDB<br/>PostgreSQL + time-series<br/>Hypertables for events")]
    
    Metabase["Metabase<br/>Analytics dashboards<br/>Data visualization"]
    
    User --> Frontend
    Frontend -->|"POST /analytics<br/>{eventType, timestamp, sessionId, ...}"| Route
    Route -->|proxy_pass| API
    API -->|SQL INSERT| DB
    DB -->|SQL queries| Metabase
    
    style User fill:#e3f2fd
    style Frontend fill:#fff4e6
    style Route fill:#f3e5f5
    style API fill:#e8f5e9
    style DB fill:#e8f5e9
    style Metabase fill:#fce4ec
```

## Why /analytics is Separate from /api

### Key Reasons

**1. Microservice Independence**
- Penguin-analytics is a **completely separate service** with its own:
  - Codebase and repository ([bcgov/penguin-analytics](https://github.com/bcgov/penguin-analytics))
  - Database (TimescaleDB, not MongoDB)
  - Deployment lifecycle and versioning
  - Scaling characteristics
  - Development team

**2. No Authentication Required**
- Analytics endpoints are **anonymous** and don't require Keycloak JWT
- eagle-public: Fully anonymous tracking (no user identification)
- eagle-admin: Tracks authenticated users but stores anonymized GUIDs
- Separating from `/api` clarifies that no auth headers are needed

**3. Performance Isolation**
- Analytics is **write-heavy** with high-volume event ingestion
- Time-series database optimized for inserts (not MongoDB's use case)
- Analytics failures should not impact core API operations
- Independent scaling based on event volume, not API traffic

**4. Technology Choice**
- **TimescaleDB**: Purpose-built for time-series data
  - Automatic partitioning by time
  - Efficient compression of old data
  - Fast aggregation queries for dashboards
- **MongoDB**: Document database optimized for EPIC project data
  - Not ideal for high-volume time-series writes
  - Different backup/retention strategies

**5. Same-Origin for Ad Blocker Bypass**
- Using `/analytics` on same domain prevents CORS preflight requests
- Ad blockers often block third-party analytics domains
- Same-origin requests are less likely to be blocked
- Browser security features work seamlessly

### Comparison: /api vs /analytics

| Aspect | `/api` | `/analytics` |
|--------|--------|--------------|
| **Routing** | Direct OpenShift route | Through rproxy |
| **Authentication** | Keycloak JWT required (except `/api/public`) | No authentication |
| **Service** | eagle-api (Node.js) | penguin-analytics-api (Node.js) |
| **Database** | MongoDB | TimescaleDB (PostgreSQL) |
| **Port** | 3000 | 3000 |
| **Request Pattern** | Read/write CRUD operations | Write-heavy event ingestion |
| **Response Time** | 100-500ms (database queries) | < 50ms (fire-and-forget) |
| **Caching** | Minimal (dynamic data) | None (write endpoint) |
| **Data Retention** | Permanent (project records) | Time-series (compressed after 30 days) |

## Penguin Analytics API

**Repository**: [bcgov/penguin-analytics](https://github.com/bcgov/penguin-analytics)  
**Port**: 3000  
**Database**: TimescaleDB (PostgreSQL 14 + time-series extension)

### Endpoints

**POST /analytics** - Single event ingestion
```bash
curl -X POST https://eagle-dev.apps.silver.devops.gov.bc.ca/analytics \
  -H "Content-Type: application/json" \
  -d '{
    "timestamp": "2026-02-03T20:00:00.000Z",
    "eventType": "Page Viewed",
    "sessionId": "550e8400-e29b-41d4-a716-446655440000",
    "sourceApp": "eagle-public",
    "userId": null,
    "metadata": {
      "page": "/projects/123",
      "referrer": "https://google.com"
    }
  }'

# Response: 201 Created
{
  "success": true,
  "data": {
    "id": "456",
    "timestamp": "2026-02-03T20:00:00.000Z",
    "eventType": "Page Viewed",
    "sessionId": "550e8400-e29b-41d4-a716-446655440000",
    "createdAt": "2026-02-03T20:00:05.123Z"
  }
}
```

**POST /analytics/batch** - Batch event ingestion
```bash
curl -X POST https://eagle-dev.apps.silver.devops.gov.bc.ca/analytics/batch \
  -H "Content-Type: application/json" \
  -d '{
    "events": [
      { "timestamp": "...", "eventType": "Page Viewed", ... },
      { "timestamp": "...", "eventType": "Link Clicked", ... },
      { "timestamp": "...", "eventType": "Button Clicked", ... }
    ]
  }'

# Response: 201 Created
{
  "success": true,
  "inserted": 3,
  "data": [...]
}
```

**GET /analytics/health** - Health check
```bash
curl https://eagle-dev.apps.silver.devops.gov.bc.ca/analytics/health

# Response: 200 OK
{
  "status": "ok",
  "database": "connected",
  "timestamp": "2026-02-03T20:00:00.000Z"
}
```

## Event Schema

### Required Fields

```typescript
interface AnalyticsEvent {
  timestamp: string;      // ISO 8601 format
  eventType: string;      // e.g., "Page Viewed", "Link Clicked"
  sessionId: string;      // UUID v4
  sourceApp: string;      // "eagle-public" or "eagle-admin"
}
```

### Optional Fields

```typescript
interface AnalyticsEvent {
  userId?: string | null;     // User GUID (only for eagle-admin)
  metadata?: object;          // Custom event data
  userAgent?: string;         // Browser user agent
  ipAddress?: string;         // Client IP (anonymized)
  referrer?: string;          // HTTP referrer
}
```

### Event Types

| Event | When | Key Properties |
|-------|------|----------------|
| `User Identified` | Login | `traits`, `session_start` |
| `Page Viewed` | Navigation | `page_name`, `path`, `url`, `referrer` |
| `Button Clicked` | Button click | `button_text`, `section` |
| `Link Clicked` | Link click | `link_url`, `link_text`, `link_type` |
| `User Active` | Every 30s | `is_active`, `seconds_since_activity` |
| `Session Ended` | Logout | `session_end` |
| `Search Performed` | Search query | `query`, `results_count` |
| `Form Submitted` | Form submission | `form_name`, `success` |

## TimescaleDB Storage

### Hypertable Schema

```sql
CREATE TABLE analytics_events (
  id SERIAL PRIMARY KEY,
  timestamp TIMESTAMPTZ NOT NULL,
  event_type VARCHAR(100) NOT NULL,
  session_id UUID NOT NULL,
  source_app VARCHAR(50) NOT NULL,
  user_id UUID,
  metadata JSONB,
  user_agent TEXT,
  ip_address INET,
  referrer TEXT,
  created_at TIMESTAMPTZ DEFAULT NOW()
);

-- Convert to hypertable (time-series optimization)
SELECT create_hypertable('analytics_events', 'timestamp');

-- Indexes for common queries
CREATE INDEX idx_session_id ON analytics_events(session_id, timestamp DESC);
CREATE INDEX idx_event_type ON analytics_events(event_type, timestamp DESC);
CREATE INDEX idx_source_app ON analytics_events(source_app, timestamp DESC);
```

### Time-series Features

- **Automatic partitioning**: Data partitioned by time (chunks of 7 days)
- **Compression**: Old chunks compressed (3:1 ratio typical)
- **Retention policies**: Auto-delete data older than 2 years
- **Continuous aggregates**: Pre-computed hourly/daily summaries

## Frontend Integration

### eagle-public (Anonymous Tracking)

Uses [Analytics.js](https://getanalytics.io/) with a custom plugin:

```typescript
import { Injectable } from '@angular/core';
import Analytics from 'analytics';
import { penguinAnalyticsPlugin } from './penguin-analytics-plugin';

@Injectable({ providedIn: 'root' })
export class AnalyticsService {
  private analytics = Analytics({
    app: 'eagle-public',
    plugins: [
      penguinAnalyticsPlugin({
        apiUrl: '/analytics',
        sourceApp: 'eagle-public'
      })
    ]
  });

  page(name?: string, props?: Record<string, any>) { 
    this.analytics.page({ name, ...props }); 
  }
  
  track(event: string, props?: Record<string, any>) { 
    this.analytics.track(event, props); 
  }
}
```

### eagle-admin (Authenticated Tracking)

Includes user identification after login:

```typescript
// After successful login
this.analytics.identify(user.id, { 
  username: user.name,
  role: user.role 
});

// Page views include user context
this.analytics.page('Dashboard');

// Custom events
this.analytics.track('Report Generated', { format: 'pdf' });

// On logout
this.analytics.reset();
```

### Event Naming Convention

Use `Noun + Past Verb` pattern:
- ✅ `Button Clicked`
- ✅ `Form Submitted`
- ✅ `Report Generated`
- ❌ `Click Button`
- ❌ `Submit`

## Metabase Dashboards

Analytics data is visualized through Metabase dashboards:

- **Usage Overview**: Page views, unique visitors, session duration
- **User Journey**: Most common navigation paths
- **Search Analytics**: Popular search terms, no-results queries
- **Admin Activity**: Document uploads, project modifications

### Dashboard Configuration

Dashboards are configured using YAML files in `scripts/configs/`:

```yaml
# scripts/configs/eagle-public.yaml
app:
  id: "eagle-public"
  prefix: ""                          # Optional: empty for no prefix on question names
  
  dashboard:
    name: "[Eagle Public] Traffic Dashboard"
    # Use date/all-options to support shortcuts (past30days, past7days, etc.)
    filters:
      - name: "Start Date"
        type: "date/all-options"
        slug: "start_date"
        default: "past7days"          # Optional: set default filter value
      - name: "End Date"
        type: "date/all-options"
        slug: "end_date"
        default: "past7days"

# Dashboard layout uses 24-column grid
# sizeX: 6 = quarter width, 12 = half width, 24 = full width
dashboard:
  cards:
    - name: "Sessions"
      row: 0
      col: 0       # Position: column 0
      sizeX: 6     # Quarter width (6/24)
      sizeY: 3     # Height in rows
    - name: "Page Views"
      row: 0
      col: 6       # Position: column 6
      sizeX: 6
      sizeY: 3
    - name: "Avg Session Duration"
      row: 0
      col: 12      # Position: column 12
      sizeX: 6
      sizeY: 3

questions:
  - name: "Sessions"
    visualization: "scalar"
    settings:
      scalar.field: "sessions"  # Column name - auto-converted to field reference
    query: |
      SELECT COUNT(DISTINCT session_id) as sessions
      FROM events
      WHERE source_app = '${SOURCE_APP_ID}'
        [[AND {{start_date}}]]
        [[AND {{end_date}}]]
    # Use dimension type for date parameters that need shortcut support
    parameters:
      - name: "start_date"
        type: "dimension"
        target: "timestamp"   # Column name - script looks up field ID
      - name: "end_date"
        type: "dimension"
        target: "timestamp"
```

### Trend (Smartscalar) Visualizations

For period-over-period comparisons, use `smartscalar` (Trend) visualization:

```yaml
questions:
  - name: "Sessions"
    description: "Sessions with week-over-week comparison"
    visualization: "smartscalar"
    settings:
      scalar.field: "sessions"  # REQUIRED: column to display
    query: |
      SELECT 
        DATE_TRUNC('week', timestamp) as week,
        COUNT(DISTINCT session_id) as sessions
      FROM events 
      WHERE source_app = '${SOURCE_APP_ID}'
      GROUP BY DATE_TRUNC('week', timestamp)
      ORDER BY week
```

**How Trend works**: Compares the most recent row to the previous row in the result set. The comparison period is determined by `GROUP BY` granularity:

| GROUP BY | Trend Shows |
|----------|-------------|
| `DATE(timestamp)` | vs previous day |
| `DATE_TRUNC('week', timestamp)` | vs previous week |
| `DATE_TRUNC('month', timestamp)` | vs previous month |

**Important**: Trend cards should NOT use dashboard date filters. Filters limit the result set, breaking comparisons. Query all historical data and let the Trend visualization handle the comparison.

**Duration formatting**: Smartscalar requires numeric values and ignores `number_style: "duration"`. For duration metrics like session length, convert to minutes in SQL and use suffix formatting:

```yaml
settings:
  scalar.field: "avg_duration_min"
  column_settings:
    avg_duration_min:
      suffix: " min"
      decimals: 1
query: |
  SELECT week, ROUND(AVG(duration_seconds) / 60.0, 1) as avg_duration_min ...
```

### Date Filtering Patterns

**Key insight**: Dashboard parameters with `type: date/all-options` pass shortcuts as arrays `["past30days"]`, not strings. This affects which template tag type to use:

| Dashboard Filter Type | Template Tag Type | Supports Shortcuts |
|----------------------|-------------------|-------------------|
| `date/all-options` | `dimension` | ✅ Yes |
| `date/single` | `date` | ❌ No |
| `date/range` | `date` | ❌ No |

**With shortcuts (recommended)**:
```yaml
# Dashboard filter
filters:
  - name: "Start Date"
    type: "date/all-options"  # Shows past30days, past7days, etc.
    slug: "start_date"

# Template tag - dimension type handles array values
parameters:
  - name: "start_date"
    type: "dimension"
    target: "timestamp"       # Script looks up field ID automatically
```

**Without shortcuts (simpler)**:
```yaml
# Dashboard filter
filters:
  - name: "Start Date"
    type: "date/single"       # Date picker only
    slug: "start_date"

# Template tag - simple date type
parameters:
  - name: "start_date"
    type: "date"
```

**The setup script automatically**:
1. Looks up field IDs from database metadata for dimension types
2. Creates proper field references: `["field", 292, {"base-type": "type/DateTimeWithLocalTZ"}]`
3. Converts `scalar.field` strings to field reference format
4. Sets correct parameter mapping targets (`dimension` vs `variable`)

Run configuration scripts:

```bash
# One-time Metabase setup
./scripts/setup-metabase-init.sh --validate  # Test connectivity
./scripts/setup-metabase-init.sh             # Initialize admin, database

# App-specific dashboard configuration  
./scripts/setup-metabase-app.sh --config scripts/configs/eagle-public.yaml
```

## Metabase Admin Utilities

A collection of bash scripts for Metabase administration is available in `scripts/admin/`:

### Core Scripts

| Script | Description |
|--------|-------------|
| `metabase-login.sh` | Get session token for API calls |
| `metabase-health.sh` | Check Metabase server status |
| `metabase-get-card.sh` | Get card by ID/name, inspect template tags |
| `metabase-get-dashboard.sh` | Get dashboard details and parameters |
| `metabase-list-cards.sh` | List all cards with filtering |
| `metabase-list-dashboards.sh` | List all dashboards |
| `metabase-list-collections.sh` | List collections |

### CRUD Operations

| Script | Description |
|--------|-------------|
| `metabase-create-card.sh` | Create new questions |
| `metabase-create-dashboard.sh` | Create new dashboards |
| `metabase-update-card.sh` | Update card properties |
| `metabase-update-dashboard.sh` | Update dashboard properties |
| `metabase-add-card-to-dashboard.sh` | Add cards with parameter mappings |
| `metabase-delete.sh` | Delete cards or dashboards |

### Data Operations

| Script | Description |
|--------|-------------|
| `metabase-run-query.sh` | Execute card or raw SQL queries |
| `metabase-export.sh` | Export resources to JSON |
| `metabase-import.sh` | Import from exported JSON |

### Common Workflows

```bash
# Debug dashboard filter issues
./scripts/admin/metabase-get-dashboard.sh --id 5 --parameters
./scripts/admin/metabase-get-card.sh --id 60 --template-tags

# Recreate dashboard  
./scripts/admin/metabase-delete.sh --type dashboard --id 5
docker compose up metabase-eagle-public

# Backup and restore
./scripts/admin/metabase-export.sh --type card --id 60 --output backup/card-60.json
./scripts/admin/metabase-import.sh --file backup/card-60.json --type card
```

See `scripts/admin/README.md` for full documentation.

## Related Pages

- [[API Architecture|API-Architecture]] - Platform architecture overview
- [[Configuration Management|Configuration-Management]] - ConfigService pattern
- [[Local Development]] - Local development setup
