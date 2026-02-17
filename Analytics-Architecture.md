# Analytics Architecture - Penguin Analytics Integration

## Overview

The EPIC platform integrates with **[Penguin Analytics](https://github.com/digitalspace/penguin-analytics)**, a dedicated microservice for capturing user interaction events and generating insights through time-series analysis. This page covers EPIC-specific integration patterns. For complete Penguin Analytics architecture, see the [Penguin Analytics wiki](https://github.com/digitalspace/penguin-analytics/wiki).

## Integration Overview

```mermaid
graph TB
    User["User Interactions<br/>eagle-admin / eagle-public"]
    
    Rproxy["rproxy (nginx)<br/>Routing layer"]
    
    EagleAPI["eagle-api<br/>Port 3000<br/>MongoDB"]
    
    Analytics["penguin-analytics-api<br/>Port 3000<br/>TimescaleDB"]
    
    Metabase["Metabase<br/>Analytics dashboards"]
    
    User -->|"/api/*"| Rproxy
    User -->|"/analytics"| Rproxy
    Rproxy -->|proxy_pass| EagleAPI
    Rproxy -->|proxy_pass| Analytics
    Analytics -->|SQL queries| Metabase
    
    style User fill:#e3f2fd
    style Rproxy fill:#f3e5f5
    style EagleAPI fill:#fff4e6
    style Analytics fill:#e8f5e9
    style Metabase fill:#fce4ec
```

## Why /analytics is Separate from /api

### Key Reasons

**1. Microservice Independence**
- Penguin Analytics is a **completely separate service**:
  - Different repository: [digitalspace/penguin-analytics](https://github.com/digitalspace/penguin-analytics)
  - Different database: TimescaleDB (not MongoDB)
  - Independent deployment lifecycle and versioning
  - Independent scaling characteristics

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
- **TimescaleDB**: Purpose-built for time-series data (auto partitioning, compression, fast aggregations)
- **MongoDB**: Document database optimized for EPIC project data (not time-series)

**5. Same-Origin for Ad Blocker Bypass**
- Using `/analytics` on same domain prevents CORS preflight requests
- Same-origin requests less likely to be blocked by ad blockers
- Browser security features work seamlessly

### Comparison: /api vs /analytics

| Aspect | `/api` | `/analytics` |
|--------|--------|--------------|
| **Routing** | Direct OpenShift route | Through rproxy |
| **Authentication** | Keycloak JWT required | No authentication |
| **Service** | eagle-api (Node.js) | penguin-analytics-api (Node.js) |
| **Database** | MongoDB | TimescaleDB (PostgreSQL) |
| **Request Pattern** | Read/write CRUD operations | Write-heavy event ingestion |
| **Response Time** | 100-500ms (database queries) | < 50ms (fire-and-forget) |
| **Data Retention** | Permanent (project records) | Time-series (compressed after 30 days) |

## EPIC Application Integration

### eagle-public Configuration

Frontend configuration in `src/env.js`:

```javascript
window.__env = {
  // ... other config
  ANALYTICS_API_URL: '/analytics',  // Same-origin path
  ANALYTICS_ENABLED: true
};
```

Analytics service usage:

```typescript
// Auto-tracked events:
// - Page Viewed (route changes)
// - Button Clicked (button elements)
// - Link Clicked (anchor links)
// - User Active (30-second heartbeat)

// Manual tracking for custom events:
this.analyticsService.track('Comment Submitted', { 
  projectId: 'abc123',
  commentLength: 250
});
```

### eagle-admin Configuration

Additional step for user identification after login:

```typescript
// After Keycloak authentication
this.analyticsService.identify(user.guid, { 
  username: user.username,
  roles: user.roles
});

// On logout
this.analyticsService.reset();  // Tracks "Session Ended" event
```

**Important**: eagle-admin uses Keycloak for authentication but analytics tracking is still sent to unauthenticated `/analytics` endpoint. User context is included in event properties, not as JWT headers.

## Event Types

Standard events tracked across EPIC applications:

| Event | Triggered By | Key Properties |
|-------|-------------|----------------|
| `User Identified` | Login (eagle-admin only) | `traits.username`, `traits.roles[]` |
| `Page Viewed` | Route navigation | `page_name`, `path`, `url` |
| `Button Clicked` | Button clicks | `button_text`, `section` |
| `Link Clicked` | Link clicks | `link_url`, `link_text` |
| `User Active` | 30-second heartbeat | `is_active`, `seconds_since_activity` |
| `Session Ended` | Logout (eagle-admin only) | `session_end` |

For complete event schema documentation, see [Penguin Analytics Event Schema](https://github.com/digitalspace/penguin-analytics/wiki/Event-Schema).

## Metabase Dashboards

Analytics data is visualized through Metabase dashboards configured per application:

**eagle-admin**: Staff usage patterns, feature adoption, admin activity  
**eagle-public**: Public traffic, popular projects, search trends

### Configuration Files

Dashboards are defined in YAML configuration files:

- `scripts/configs/eagle-admin.yaml`
- `scripts/configs/eagle-public.yaml`

For dashboard configuration patterns and Metabase setup, see [Penguin Analytics Metabase Configuration](https://github.com/digitalspace/penguin-analytics/wiki/Metabase-Configuration).

## Deployment

Penguin Analytics is deployed as a separate OpenShift application in the same namespace as EPIC services:

**Pods**:
- `penguin-analytics-api` (2 replicas)
- `penguin-analytics-database` (TimescaleDB)
- `penguin-analytics-metabase` (Metabase)

**Routes**:
- `/analytics` → penguin-analytics-api (via rproxy)
- Metabase accessible at dedicated route for authorized users

For deployment procedures, see [Penguin Analytics Deployment](https://github.com/digitalspace/penguin-analytics/wiki/Deployment).

## Related Pages

- [[API Architecture|API-Architecture]] - EPIC platform architecture
- [[Configuration Management|Configuration-Management]] - ConfigService pattern
- [[Local Development]] - Local development setup
- [Penguin Analytics Wiki](https://github.com/digitalspace/penguin-analytics/wiki) - Complete analytics documentation

## Related Pages

- [[API Architecture|API-Architecture]] - Platform architecture overview
- [[Configuration Management|Configuration-Management]] - ConfigService pattern
- [[Local Development]] - Local development setup
