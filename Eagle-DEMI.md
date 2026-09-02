# Eagle DEMI

DEMI (Document Extraction & Machine Intelligence) is EPIC's central data store. `demi-api` is the
master directory for projects, documents, chunks and administrative boundaries, and it serves the
search that eagle-public uses.

DEMI runs on Azure, not OpenShift: Azure App Service for the API, Cosmos DB for NoSQL for the data,
Azure AI Search for the indexes, and the NRS object store for files. Cosmos and AI Search are
reachable through private endpoints only.

Repository: [digitalspace/eagle-demi](https://github.com/digitalspace/eagle-demi). Its own wiki
owns the detail; this page covers what an EPIC developer needs to know from the Eagle side.

## Where it fits

```mermaid
flowchart LR
    Track["epictrack-api<br/>master project registry"]
    EagleAPI["eagle-api<br/>MongoDB"]
    DEMI["demi-api"]
    Cosmos[("Cosmos DB for NoSQL")]
    Search[("Azure AI Search<br/>demi-search-*")]
    Store[("NRS object store")]
    Public["eagle-public"]

    Track -->|"static snapshot, checked in"| DEMI
    EagleAPI -->|"PUT /api/eagle/* on every write"| DEMI
    DEMI --> Cosmos
    DEMI --> Search
    DEMI --> Store
    Public -->|"/demi-search/search"| DEMI
```

Project identity comes from Track: a DEMI project's `id` is the Track project id as a string. The
Eagle `_id` is kept on the record as `eagleId` so Eagle URLs still resolve. An Eagle project with no
Track counterpart is kept, not dropped: it gets `id` of `eagle-<eagleId>`, a null `trackProjectId`
and `sourceSystem: 'eagle'`.

Data moves one way. eagle-api pushes to DEMI; nothing writes back into Eagle's MongoDB.

## Environments

| Environment | Resource group | API | Search service |
|-------------|---------------|-----|----------------|
| Test | `c4b0a8-test-rg` | `demi-api-test.azurewebsites.net` | `demi-search-test` |
| Prod | `rg-demi-prod` | `demi-api-prod.azurewebsites.net` | `demi-search-prod` |

eagle-public reaches demi-api through rproxy at `/demi-search/search`, which keeps the browser
same-origin. `SEARCH_API_PATH` in the eagle-api `Config` document selects it: `/demi-search` in both
test and prod. See [[Eagle Search|Eagle-Search]].

That one URL carries the `Project`, `Document` and `DocumentChunk` searches. eagle-public reads
everything else from eagle-api: the project record, participating Indigenous Nations, comment
periods, recent activities, dropdown lists, and document downloads.

## API

`demi-api` mounts its router at both `/api` and `/`. Reads are open and filtered by ACL; every
mutation is gated.

| Endpoint | Method | Access |
|----------|--------|--------|
| `/api-docs`, `/health` | GET | Open |
| `/config` | GET | Open |
| `/search` | GET | ACL-filtered |
| `/search/summary` | GET | Privileged |
| `/projects`, `/projects/:id` | GET | ACL-filtered |
| `/projects`, `/projects/:id` | POST, PUT, DELETE | Write |
| `/documents`, `/documents/:id` | GET | ACL-filtered |
| `/documents/:id/download` | GET | ACL-filtered, presigned URL |
| `/documents`, `/documents/:id` | POST, PUT, DELETE | Write |
| `/documents/extract` | POST | Write |
| `/documents/:id/published` | PUT | Write |
| `/documents/:id/chunks` | POST | Write |
| `/boundaries`, `/boundaries/:id` | GET | ACL-filtered |
| `/boundaries`, `/boundaries/:id` | POST, PUT, DELETE | Write |
| `/eagle/projects/:eagleId`, `/eagle/documents/:eagleId` | PUT | Write |
| `/db/stats`, `/admin/index-progress` | GET | Privileged |
| `/admin/sync/wildfires` | POST | Write |
| `/admin/api-keys`, `/admin/api-keys/:id` | GET, POST, DELETE | Write |

ACL-filtered reads run passive authentication: a valid credential populates the caller's identity,
anything else continues as anonymous, and visibility is decided by the record's `read[]` array
rather than by rejecting the request. A rejected credential is logged, so a forged or expired token
is distinguishable from a logged-out visitor.

## Authentication

Two credential types reach the same identity shape.

**Registry API key**, sent as `X-Api-Key`. Used for service-to-service calls, including the
eagle-api push. Keys are issued through `/admin/api-keys`, carry their own role set and an optional
project scope, and the plaintext is returned once at creation.

**Keycloak bearer token**, sent as `Authorization: Bearer <token>`. Used by the DEMI frontend and by
staff users. Signatures are validated against the realm JWKS at `SSO_JWKSURI`. Setting
`KEYCLOAK_ENABLED=false` skips signature validation and is for local work only.

Roles:

| Set | Roles | Grants |
|-----|-------|--------|
| Privileged read | `sysadmin`, `staff`, `demi-admin`, `demi-service-read` | Bypasses publication gating; reaches privileged reads |
| Write | `sysadmin`, `staff`, `demi-admin` | Everything above, plus mutations |

A missing or invalid credential returns `401`. A valid credential without the required role returns
`403`.

## Visibility

A document is public only if the document and its parent project are both public — a double gate.
Chunk visibility is derived from the parent document at query time and project names are resolved
live, so a rename or a stale chunk ACL cascades nothing. When a project's publication state changes,
DEMI re-derives the denormalised document `read[]`.

## Eagle push contract

eagle-api sends the raw Eagle record, not a DEMI-shaped one, because DEMI owns the merge rules.

```
PUT {DEMI_API_BASE}/api/eagle/projects/{eagleId}
PUT {DEMI_API_BASE}/api/eagle/documents/{eagleId}
X-Api-Key: {DEMI_API_KEY}

{ "doc": { ... raw Eagle document ... } }
```

`body.doc._id` must match the `:eagleId` in the path or the call returns `400`. Document pushes also
carry a `labels` object resolving the `List` ObjectId references (`type`, `milestone`,
`projectPhase`, `documentAuthorType`) to names.

The push is fire-and-forget from eagle-api's side: two attempts, a 10-second timeout, and failures
are logged rather than raised. It is disabled unless both `DEMI_API_BASE` and `DEMI_API_KEY` are set.

DEMI merges the push against the existing record's `sources.track` block if there is one, preserves
every other `sources` block, writes an audit event, and cascades document visibility when the
project's publication state flips.

eagle-api hard-deletes records, so a delete produces no push. Reconciling deletions needs an id-set
comparison.

## eagle-notify push contract

When a `RecentActivity` (an "Update") becomes active, eagle-api posts the event to eagle-notify.

```
POST {NOTIFY_API_BASE}/api/events
x-functions-key: {NOTIFY_API_KEY}

{
  "kind": "project-updated",
  "serviceName": "project:{projectId}",
  "title": "...",
  "url": "...",
  "projectName": "...",
  "excerpt": "...",
  "idempotencyKey": "{recentActivity._id}"
}
```

`serviceName` is `eao:updates` when the Update has no project. An atomic `notifiedAt` claim on the
`RecentActivity` record stops an edit from pushing the same event twice. Unpublishing or deleting
the Update pushes the same `idempotencyKey` with `cancelled: true` instead of the content fields. A
failed push releases the claim, so the next edit retries.

The push needs both `NOTIFY_API_BASE` and `NOTIFY_API_KEY` set; either unset means pushes are dark.
`NOTIFY_API_KEY` is a key scoped to eagle-notify's `recordEvent` function, not its host key.

eagle-notify turns the event into a paced campaign after a 10-minute recall window. See the
eagle-notify repo `docs/STATUS.md` for that side.

## Related

- [[Architecture Overview|Architecture-Overview]]
- [[Project Data Models|Project-Data-Models]] — how a project is modelled in Track, Eagle and DEMI
- [[Eagle Search|Eagle-Search]] — how eagle-public reaches search
- [[Eagle Search Archive|Eagle-Search-Archive]] — the retired eagle-search repo and Azure estate
- [eagle-demi wiki](https://github.com/digitalspace/eagle-demi/wiki) — architecture, Azure
  environments, extraction pipeline, search and retrieval, identity model, ADRs
