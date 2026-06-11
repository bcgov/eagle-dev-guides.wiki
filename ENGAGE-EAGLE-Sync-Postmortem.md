# Post-Mortem: ENGAGE–EAGLE Engagement Sync Failure

**Date**: June 2026  
**Severity**: High — draft (unpublished) engagement content was visible to the public; engagement updates were not reliably reflected in the EPIC platform  
**Status**: Resolved (fixes applied June 2026)

---

## What Happened

The EPIC platform has two products that work together:

- **ENGAGE** — where staff create and manage public engagement sessions (comment periods)
- **EAGLE** — the public-facing website where citizens browse Environmental Assessment projects and participate in comment periods

When staff create or update an engagement in ENGAGE, EAGLE is supposed to automatically reflect those changes. Specifically:
- Published engagements should appear on the public project page
- Draft engagements should **not** be visible to the public
- When an engagement is deleted or archived, it should disappear from EAGLE

Two problems were reported:
1. **Draft engagements were appearing on the public EAGLE website**, visible to citizens before they were ready to be published
2. **Changes made to engagements in ENGAGE were not showing up correctly in EAGLE**, or were creating duplicate entries instead of updating the existing one

---

## Why It Happened

When the ENGAGE–EAGLE integration was originally built, three bugs were introduced in the code that sends engagement data from ENGAGE to EAGLE. None of these were caught in testing because the most obvious symptoms (duplicates, drafts appearing) only became visible after real content was created in production.

### Bug 1: A typo caused updates to never link back to the original record

When ENGAGE creates a new engagement record in EAGLE for the first time, EAGLE returns a unique ID that ENGAGE should store to use on future updates. Due to a typo in the code (`id` instead of `_id`), this ID was never saved. As a result, every time an engagement was edited in ENGAGE, instead of updating the existing record in EAGLE, it created a **brand-new duplicate record**. Over time this caused multiple comment period entries to appear for the same engagement.

### Bug 2: Draft engagements were sent to EAGLE as if they were published

When ENGAGE sends data to EAGLE, it includes a flag indicating whether the engagement is published and ready for the public to see. Due to a bug, this flag was **always set to "published"** — regardless of whether the engagement was actually a draft. This meant that as soon as any date was changed on a draft engagement, a publicly visible record was created in EAGLE, making the draft visible to citizens on the EPIC website.

### Bug 3: Only date changes triggered a sync; status changes were ignored

The sync from ENGAGE to EAGLE was only triggered when the start or end date of an engagement changed. If a staff member published, unpublished, or deleted an engagement — without also changing the dates — **EAGLE was never notified**. This meant:
- Publishing an engagement in ENGAGE did not make it appear in EAGLE
- Unpublishing (reverting to draft) did not remove it from EAGLE
- Deleting an engagement left it visible in EAGLE indefinitely

### Bug 4: Delete requests silently failed — no engagement was ever removed from EAGLE

When ENGAGE sends a DELETE request to EAGLE to remove a comment period, it uses a shared HTTP utility (`RestService._invoke`). A bug in this utility caused it to always serialize the request body to JSON — even when there was no body to send. Python's `json.dumps(None)` produces the string `"null"`, which was then sent as the body of every DELETE request. EAGLE rejects DELETE requests with a non-empty body (returning HTTP 400). Because the utility logged errors without re-raising them, the failure was invisible to callers — ENGAGE reported success, but EAGLE never received a valid delete request. No engagement was ever deleted from EAGLE via the sync path.

This bug was independent of Bug 3 — even after adding delete sync as a new code path (the fix for Bug 3), deletes would have continued to silently fail until this serialization bug was also addressed.

---

## Who Was Affected

- **Citizens** visiting the EAGLE public website who may have seen draft engagement content that was not yet ready for publication
- **Project staff** who saw their engagement changes not reflected in EAGLE, or saw duplicate comment period entries appearing
- **Environmental Assessment Office staff** who had to manually investigate and reconcile discrepancies

---

## What We Fixed

### In ENGAGE (the engagement management system):

1. **Fixed the ID typo** — ENGAGE now correctly saves the EAGLE record ID after first creation, so all subsequent edits update the correct record instead of creating duplicates
2. **Fixed the published/draft flag** — ENGAGE now correctly tells EAGLE whether an engagement is a draft or published, so drafts no longer appear on the public website
3. **Added sync on all operations** — ENGAGE now notifies EAGLE whenever an engagement is created, edited, published, unpublished, or deleted — not just when dates change. This ensures EAGLE always stays in sync within moments of any change in ENGAGE
4. **Added delete sync** — When an engagement is deleted in ENGAGE, EAGLE now removes the corresponding record
5. **Fixed silent DELETE failure** — The shared HTTP utility was serializing an absent body as the JSON string `"null"`, causing EAGLE to reject all DELETE requests with a 400 error. The utility now sends no body when there is no data to send. This fix was required for delete sync to work end-to-end

### In EAGLE (the public website):

5. **Removed live calls to ENGAGE API** — eagle-public previously fetched live data from ENGAGE on every page load to check whether an engagement was published. With the sync now reliable, eagle-public reads directly from its own database (which ENGAGE keeps up to date). This simplifies the system and removes a source of latency and potential failure
6. **Removed the "Create Comment Period" button from eagle-admin** — Staff were creating comment periods directly in EAGLE admin, which bypassed ENGAGE entirely. All engagement management now goes through ENGAGE, which is the single source of truth

---

## Timeline

| Time | Event |
|------|-------|
| Unknown (estimated months prior) | Integration code deployed with the four bugs present |
| June 2026 | Bugs identified during investigation of sync complaints |
| June 2026 | Root causes confirmed by examining live ENGAGE code running in OpenShift |
| June 2026 | Bugs 1–3 fixed in ENGAGE PR #249 (merged) |
| June 2026 | Bug 4 (RestService null body) discovered during end-to-end delete testing; fixed in same PR |
| June 2026 | Full create → edit → delete cycle validated in dev; bulk sync run in dev and test |

---

## How We Prevent This in Future

1. **Automated tests for the sync logic** — New tests verify that the correct ID is stored, that publish status is set correctly for drafts and published engagements, and that all CRUD operations trigger eagle-api notifications. Tests also explicitly verify that DELETE requests do not send a null body
2. **Single source of truth** — All engagement management goes through ENGAGE. Eagle-admin no longer has a path to create engagements directly, eliminating the risk of inconsistent data
3. **Simpler architecture** — Eagle-public no longer makes real-time calls to the ENGAGE API on page load. It reads from its own synced database, reducing the number of moving parts
4. **Test DELETE operations end-to-end** — Integration code that deletes records across system boundaries must be tested with a real or simulated server — not just unit-tested in isolation. The null-body bug passed unit tests but failed against the live eagle-api server

---

## Key Lessons

- Integration code that sends data between two systems needs explicit tests for all lifecycle events (create, update, publish, unpublish, delete) — not just the happy path
- When a flag controls public visibility, it should default to the **safe** value (not published) rather than the permissive one
- Storing the remote record ID after creation is a critical step in any create-then-update integration pattern — a missing or incorrect ID silently creates duplicates
