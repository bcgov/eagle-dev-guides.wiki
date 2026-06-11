# ENGAGE–EAGLE Sync Fix: AI Handoff Document

> **Purpose**: This document gives a new AI assistant everything needed to continue implementing the fixes for the ENGAGE→EAGLE sync bugs without needing the original investigation session.

---

## The Problem (brief)

Two products:
- **ENGAGE** (`epic-engage`, OpenShift namespace `c72cba-{dev,test,prod}`) — staff create and manage public engagement sessions
- **EAGLE** (`eagle-api` + `eagle-public` + `eagle-admin`, namespace `6cdc9e-{dev,test,prod}`) — public-facing platform where citizens see EA projects and comment periods

ENGAGE is supposed to push engagement data to eagle-api whenever engagements are created/edited/published/deleted. Three bugs were found in the push code. Additionally, eagle-public makes live API calls to ENGAGE to check publish status, and eagle-admin has a button to create comment periods that should be removed.

---

## What Was Investigated

- Explored eagle-api, eagle-public, eagle-admin, eagle-typesense locally at `/root/repos/`
- Browsed public `bcgov/epic-engage` GitHub repo (no push code found there, but it IS in the running pod)
- Connected to ENGAGE OpenShift cluster (`c72cba-dev`)
- Found the push code by running `oc exec deployment/met-api -n c72cba-dev -- python3 -c "from met_api.services.project_service import ProjectService; import inspect; print(inspect.getsource(ProjectService))"`
- Found cron schedule in `oc get configmap met-cron-config -n c72cba-dev -o yaml`

---

## Confirmed Bugs

### Bug A — `_id` / `id` typo → duplicate CPs (CRITICAL)

**File**: `met_api/services/project_service.py` (ENGAGE met-api pod), method `update_project_info()`

```python
# WRONG — eagle-api returns MongoDB _id, not id
tracking_number = response_data.get('id')

# FIX
tracking_number = str(response_data.get('_id'))
```

**Effect**: `project_tracking_id` never saved → every date edit creates a NEW CommentPeriod in eagle-api instead of updating.

### Bug B — `isPublished` always `'true'` → drafts visible publicly (CRITICAL)

**Same file**, method `_construct_epic_payload()`:

```python
# WRONG
'isPublished': 'true',   # string 'true', and always true regardless of status
'isMet': 'true',         # string, not bool

# FIX
from met_api.constants.engagement_status import Status
is_published = engagement.status_id not in (Status.Draft.value, Status.Scheduled.value)
'isPublished': is_published,
'isMet': True,
```

**Effect**: Draft engagements appear in eagle-public because eagle-api adds `'public'` to the CP's `read` array when `isPublished` is truthy (JS coerces string `"true"` to true).

### Bug C — Sync only fires on date edits; ignores publish/unpublish/delete/create

**File**: `met_api/services/engagement_service.py`, method `edit_engagement()`

```python
# WRONG — only syncs when dates change
has_epic_fields_getting_updated = 'end_date' in data or 'start_date' in data
if has_epic_fields_getting_updated:
    ProjectService.update_project_info(updated_engagement.id)

# FIX — sync on every edit
ProjectService.update_project_info(updated_engagement.id)
```

Also need:
- `create_engagement()` → call `ProjectService.update_project_info()` if `project_id` in metadata
- `delete()` → call `ProjectService.delete_from_epic()` (new method — see below)
- `publish_scheduled_engagements()` in `tasks/met_publish.py` → call `ProjectService.update_project_info(engagement.id)` per engagement

**New method** in `project_service.py`:
```python
@staticmethod
def delete_from_epic(eng_id: str):
    engagement_metadata = EngagementMetadataModel.find_by_engagement_id(eng_id)
    if not (engagement_metadata and engagement_metadata.project_tracking_id):
        return
    token = ProjectService._get_eao_service_account_token()
    delete_url = f'{current_app.config.get("EPIC_URL")}/{engagement_metadata.project_tracking_id}'
    RestService.delete(endpoint=delete_url, token=token, raise_for_status=False)
```

---

## ENGAGE Config (all present and correct in c72cba-dev)

All keys in secret `epic-keycloak-details` in `c72cba-dev`:
- `EPIC_URL` = `https://eagle-dev.apps.silver.devops.gov.bc.ca/api/commentperiod`
- `EPIC_KC_CLIENT_ID` = `eagle-admin-console`
- `EPIC_JWT_OIDC_ISSUER`, `EPIC_KEYCLOAK_SERVICE_ACCOUNT_ID`, `EPIC_KEYCLOAK_SERVICE_ACCOUNT_SECRET`, `EPIC_MILESTONE` — all present
- `IS_EAO_ENVIRONMENT` = `"true"` in `met-api` configmap — sync IS enabled

---

## Eagle-API: How CPs Are Published

`POST /api/commentperiod` controller at `eagle-api/api/controllers/commentperiod.js:312-314`:
```javascript
if (obj.isPublished) {
    commentPeriod.read.push('public');  // makes CP visible to public
}
```

`PUT /api/commentperiod/:id` at `commentperiod.js:355-358`:
```javascript
if (obj.isPublished) {
    commentPeriod['read'] = ['public', 'staff', 'sysadmin'];
} else {
    commentPeriod['read'] = ['staff', 'sysadmin'];  // removes public access
}
```

**Key insight**: publish state = `'public'` in `read` array. `isPublished` field stored but not the auth gate. Auth gate is the `read` array via `$redact` in `Utils.runDataQuery()` (`eagle-api/api/helpers/utils.js:338-361`).

---

## Eagle-Admin: Remove CP Creation Button

**File**: `eagle-admin/src/app/comment-periods/comment-periods.component.ts`

Remove `addCommentPeriod()` method (lines 183–207) entirely. Remove the corresponding button from the template. All CP/engagement management is now in ENGAGE.

**Keep** (these are read-only links to ENGAGE, correct behaviour):
- `comment-periods-table-rows.component.ts:39-40` — opens `metURLAdmin` on row click
- `comment-period-banner.component.ts:26-27` — opens `metURLAdmin` on banner click

---

## Eagle-Public: Remove Live ENGAGE API Calls

Currently eagle-public calls ENGAGE API live on page load to check engagement publish status/dates. With sync fixed, CP data in eagle-api is authoritative. Remove live calls.

**Files to change**:

1. `eagle-public/src/app/project/commenting-tab/commenting-tab.component.ts`
   - Remove `EngageApiService`, `engageData` signal, `fetchEngageData()`, `engagementStatus()`
   - Use `cp.commentPeriodStatus` (already computed from dates in the CP model)

2. `eagle-public/src/app/project/commenting-tab/commenting-tab.component.html`
   - Remove `@let eng = ...` and all Engage-API-derived template vars
   - Use `cp.commentPeriodStatus`, `cp.dateStarted`, `cp.dateCompleted`, `cp.instructions`

3. `eagle-public/src/app/project/engage-banner/engage-banner.component.ts`
   - Remove `EngageApiService` fetch; determine banner state from CP dates directly

4. `eagle-public/src/app/services/engage-api.service.ts` — mark deprecated / delete

**ENGAGE_API_URL config** comes from eao-nginx configmap `config.engage.apiUrl` → served at `/api/config`. Can be left in config for now (no harm if unused).

**Legacy CPs** (`isMet=false`): unaffected. They use their own dates, never call ENGAGE API.

---

## Files Changed / To Be Changed

### ENGAGE (need to clone `bcgov/epic-engage` and open a PR)

| File | Change |
|------|--------|
| `met_api/services/project_service.py` | Fix `_id`; fix `isPublished`; add `delete_from_epic()` |
| `met_api/services/engagement_service.py` | Unconditional sync on edit; sync on create + delete |
| `met-cron/tasks/met_publish.py` | Add eagle sync after auto-publish |

### EAGLE (local repos at `/root/repos/`)

| Repo / File | Change |
|---|---|
| `eagle-admin/src/app/comment-periods/comment-periods.component.ts` | Remove `addCommentPeriod()` |
| `eagle-admin/src/app/comment-periods/comment-periods.component.html` | Remove "Add" button |
| `eagle-public/src/app/project/commenting-tab/commenting-tab.component.ts` | Remove EngageApiService |
| `eagle-public/src/app/project/commenting-tab/commenting-tab.component.html` | Use CP fields directly |
| `eagle-public/src/app/project/engage-banner/engage-banner.component.ts` | Remove live ENGAGE API call |
| `eagle-public/src/app/services/engage-api.service.ts` | Deprecate / delete |

### Docs (already created in `/root/repos/`)

| File | Status |
|------|--------|
| `eagle-dev-guides.wiki/ENGAGE-EAGLE-Sync-Postmortem.md` | Created |
| `eagle-dev-guides.wiki/ENGAGE-EAGLE-Handoff.md` | This file |

**Also update** CLAUDE.md and GEMINI.md in: `/root/repos/CLAUDE.md`, `eagle-admin/`, `eagle-public/`, `eagle-api/` — document the ENGAGE→EAGLE sync architecture in each.

---

## How to Work on ENGAGE Changes

```bash
# Clone ENGAGE repo
git clone https://github.com/bcgov/epic-engage.git /tmp/epic-engage
cd /tmp/epic-engage
git checkout -b fix/eagle-api-sync

# The relevant source files are in:
# met-api/src/met_api/services/project_service.py
# met-api/src/met_api/services/engagement_service.py
# met-cron/tasks/met_publish.py

# After changes:
# Run tests: cd met-api && pytest tests/
# Lint: flake8 src/met_api/services/project_service.py src/met_api/services/engagement_service.py
# Open PR targeting the develop/main branch
```

---

## Verification Steps

1. Edit engagement in ENGAGE → eagle-api CP updated (not duplicated), `project_tracking_id` stored correctly
2. Draft engagement → eagle-api CP not public (no `'public'` in `read` array)
3. Publish engagement → eagle-api CP has `'public'` in `read` array immediately
4. Unpublish → `'public'` removed from `read` array
5. Delete engagement → eagle-api CP deleted
6. Auto-publish via cron → CP also publishes in eagle-api
7. eagle-public commenting-tab shows correct Open/Closed/Pending status from CP dates with no Engage API calls
8. eagle-admin has no "Add Comment Period" button
