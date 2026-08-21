# ENGAGE → EAGLE Integration

EPIC operates two separate products on separate OpenShift clusters:

| Product | Cluster namespace | Purpose |
|---------|------------------|---------|
| **ENGAGE** (`epic-engage`) | `c72cba-{dev,test,prod}` | Staff create and manage public engagement sessions |
| **EAGLE** (`eagle-api` + frontends) | `6cdc9e-{dev,test,prod}` | Public-facing EA platform; citizens browse projects and comment |

ENGAGE pushes engagement data into EAGLE as **Comment Periods** (`isMet: true`) whenever engagements are created, edited, published, unpublished, or deleted.

## Push Flow

```mermaid
sequenceDiagram
    participant Staff as EAO Staff
    participant Engage as ENGAGE (met-api)
    participant KC as Keycloak
    participant API as eagle-api
    participant DB as MongoDB

    Staff->>Engage: Create / edit / publish / delete engagement
    Engage->>KC: Client credentials grant
    KC-->>Engage: Bearer token (eagle-admin-console)
    
    alt First sync (no tracking ID stored)
        Engage->>API: POST /api/commentperiod
        API->>DB: Insert CommentPeriod (isMet:true)
        API-->>Engage: 200 { _id: "64f1a2b3..." }
        Engage->>Engage: Store _id as project_tracking_id
    else Subsequent syncs
        Engage->>API: PUT /api/commentperiod/{tracking_id}
        API->>DB: Update CommentPeriod
    else Engagement deleted
        Engage->>API: DELETE /api/commentperiod/{tracking_id}
        API->>DB: Remove CommentPeriod
    end
```

`project_tracking_id` is stored on `EngagementMetadataModel` in ENGAGE after the first successful POST. Subsequent calls use it to build the PUT/DELETE URL. If it is absent (e.g., after manual cleanup), the next sync creates a new CP via POST.

## Sync Triggers

| Event | ENGAGE code | eagle-api call |
|-------|------------|----------------|
| Engagement created | `engagement_service.create_engagement()` | POST |
| Engagement edited | `engagement_service.edit_engagement()` | PUT |
| Engagement published/unpublished | `engagement_service.edit_engagement()` | PUT |
| Scheduled auto-publish | `met_publish.publish_scheduled_engagements()` | PUT |
| Engagement deleted | `engagement_service.delete()` | DELETE |

## Payload Fields

| Field | Type | Notes |
|-------|------|-------|
| `isMet` | `true` (bool) | Marks CP as ENGAGE-managed |
| `isPublished` | bool | `true` for Scheduled/Published/Closed status; controls `'public'` in `read[]` |
| `metURL` | string | Public ENGAGE engagement URL (shown to citizens) |
| `metURLAdmin` | string | Staff ENGAGE admin URL (shown in eagle-admin) |
| `dateStarted` | ISO date | Engagement start date (UTC) |
| `dateCompleted` | ISO date | Engagement end date (UTC) |
| `project` | ObjectId | eagle-api Project `_id` |
| `milestone` | string | From `EPIC_MILESTONE` config |

## Visibility Gate

eagle-api does not store `isPublished` as a field on CommentPeriod. On POST/PUT it maps `isPublished` to the `read` array:

- `isPublished: true` → `read` includes `'public'` → CP visible to citizens in eagle-public
- `isPublished: false` → `read` = `['staff', 'sysadmin']` → staff-only

| ENGAGE status | `isPublished` sent | CP visible publicly |
|---------------|--------------------|---------------------|
| Draft | `false` | No |
| Scheduled | `true` | Yes (visible as pending) |
| Published | `true` | Yes (visible as open) |
| Closed | `true` | Yes (visible as closed) |
| Unpublished | `false` | No |

## Project Notification Sync

For Project Notifications (PN), there is no separate `CommentPeriod` document. Instead, commenting fields are synced directly onto the corresponding `ProjectNotification` document in Eagle:

- **Endpoint**: `/api/projectNotification/{project_id}`
- **Sync Details**:
  - Checks the project type by querying both Project and ProjectNotification endpoints.
  - Updates dates, `isMet: true`, `metURL`, and calculates `pcp` state based on date range (`"pending"`, `"open"`, or `"closed"`).
  - Unpublishes / clears commenting metadata on deletion of engagement by setting `publish=false` (query parameter) and setting `pcp: "none"`, `isMet: false`, without deleting the notification document itself.

## Authentication

ENGAGE authenticates to eagle-api using a Keycloak service account. Credentials are stored in the `epic-keycloak-details` Secret in the `c72cba` namespace. The token is obtained via password grant using `eagle-admin-console` as the client ID — the same Keycloak client eagle-admin uses for user login.

Relevant secret keys: `EPIC_KC_CLIENT_ID`, `EPIC_KEYCLOAK_SERVICE_ACCOUNT_ID`, `EPIC_KEYCLOAK_SERVICE_ACCOUNT_SECRET`, `EPIC_JWT_OIDC_ISSUER`.

`EPIC_URL` in the `met-api` ConfigMap controls the target environment:

| ENGAGE env | `EPIC_URL` |
|------------|-----------|
| `c72cba-dev` | `https://eagle-dev.apps.silver.devops.gov.bc.ca/api/commentperiod` |
| `c72cba-test` | `https://eagle-test.apps.silver.devops.gov.bc.ca/api/commentperiod` |
| `c72cba-prod` | `https://projects.eao.gov.bc.ca/api/commentperiod` |

## Search Side-Effect

When a CP's `read` array changes (e.g. unpublish removes `'public'`), the MongoDB Change Stream in
eagle-search re-indexes the parent Project. The `pcpIsMet` and `pcpMetURL` fields update in the
index accordingly, so "View Engagement" links in search results appear and disappear without any
extra work.

Note this is a *project*-level re-index. Narrowing a project's own `read[]` does not by itself
narrow its documents or their chunks — those cascade separately through `constrainToProject`, and
every child has to be re-transformed. See [[Eagle-Search]].

## Eagle-Admin Behaviour

eagle-admin is **read-only** for `isMet` CPs. Staff can view and manually publish/unpublish them from eagle-admin, but creation and editing must go through ENGAGE. The "Add Comment Period" button is not shown for ENGAGE-linked projects.

Clicking an isMet CP row in eagle-admin opens `metURLAdmin` — the staff-facing ENGAGE admin URL for that engagement.

## Eagle-Public Behaviour

eagle-public reads CP data exclusively from eagle-api (MongoDB). It does **not** call the ENGAGE API at runtime. The `EngageBannerComponent` and `CommentingTabComponent` use CP fields (`isMet`, `metURL`, `dateStarted`, `dateCompleted`) directly. No live ENGAGE API calls are made on page load.

## Related Pages

- [[Architecture Overview|Architecture-Overview]] — system diagram showing ENGAGE→EAGLE push
- [[API Architecture|API-Architecture]] — eagle-api CommentPeriod access control (`read[]` array, `$redact`)
- [[Eagle Search|Eagle-Search]] — how CP changes propagate to the search index
