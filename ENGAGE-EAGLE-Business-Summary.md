# ENGAGE–EAGLE Sync Issue: Business Summary

**Date**: June 2026

---

## What Is the Issue?

Our public engagement platform runs as two connected systems: **ENGAGE**, where staff create and manage engagement opportunities, and **EAGLE**, the public website where citizens can see projects, review documents, and participate in comment periods.

When a staff member creates or changes an engagement in ENGAGE, those changes are supposed to automatically appear on the EAGLE public site. We discovered that this automatic connection has had three bugs in it since it was first built.

---

## What Went Wrong?

**1. Duplicate records were being created instead of updates being applied.**
Every time a date was changed on an engagement, instead of updating the existing record on the EAGLE site, the system was creating a completely new, separate record. This means projects may have multiple comment period listings — one per time the dates were edited — rather than a single accurate entry. The root cause was a typo in the code that prevented the two systems from staying linked after the first connection.

**2. Draft engagements were appearing on the public EAGLE website.**
Engagements in ENGAGE have a status: "draft" (not ready for the public) or "published" (ready to go live). Due to a coding error, the system was always telling EAGLE that an engagement was published and ready for public view — even when staff had intentionally kept it as a draft. As a result, draft content that should not have been visible was accessible to citizens on the EAGLE public website.

**3. Publishing, unpublishing, and deleting engagements had no effect on EAGLE.**
The automatic sync between ENGAGE and EAGLE was only triggered when the start or end date of an engagement was changed. If a staff member published an engagement, unpublished it (reverted to draft), or deleted it entirely without also changing the dates, EAGLE received no notification. This means:
- Some published engagements may not have appeared on EAGLE
- Some deleted or unpublished engagements may have remained visible on EAGLE

**4. Deleting an engagement in ENGAGE never removed it from EAGLE — even when the delete sync code was present.**
The code that sends delete requests from ENGAGE to EAGLE had a technical bug: it was sending the text `"null"` as part of every delete request, which EAGLE rejected. The error was silent — no alarm was raised, and the system appeared to succeed. As a result, no engagement deletion in ENGAGE has ever been reflected in EAGLE.

---

## What Is the Impact?

- Citizens may have seen draft, unpublished engagement content on the public EAGLE website
- Staff changes to engagements in ENGAGE may not have reflected accurately on EAGLE
- Project pages on EAGLE may show multiple duplicate comment period entries for the same engagement

---

## What Are We Fixing?

Five changes were made:

1. **Fixed the sync bugs** — All four bugs described above have been corrected. EAGLE now accurately reflects what is in ENGAGE within moments of any change, including creates, edits, publishes, unpublishes, and deletions.

2. **Drafts are no longer visible to the public** — The system now correctly checks whether an engagement is a draft before making it visible on the EAGLE public site.

3. **Fixed silent delete failures** — The technical bug that caused delete requests to be silently rejected has been corrected. Deleting an engagement in ENGAGE now removes it from EAGLE.

4. **Removed the ability to create comment periods directly in EAGLE admin** — Staff could previously create comment periods in two places: ENGAGE and the EAGLE admin panel. Having two entry points caused confusion and inconsistency. All engagement management now happens in ENGAGE only. The EAGLE admin panel is read-only for comment periods — staff can still view them there, but creation and editing happens exclusively in ENGAGE.

5. **Simplified how EAGLE displays engagements** — Rather than EAGLE reaching out to ENGAGE in real time every time a citizen loads a page (which added complexity and potential delay), EAGLE now displays engagement information directly from its own database, which ENGAGE keeps up to date. This makes the public website faster and more reliable.

---

## Status

All fixes have been implemented, validated in dev and test environments, and are ready for production deployment. A bulk sync was performed on both dev and test to correct stale records created before the fix was deployed. Production deployment will follow the standard release process.

---

## Questions?

Contact the EPIC development team.
