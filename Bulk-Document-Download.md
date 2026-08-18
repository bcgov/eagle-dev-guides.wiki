# Bulk Document Download

Design for the public "Download All" button on project document search. Not built yet — this
page is the design, decided 2026-08-18.

Business ask: a public user filters a project's documents, clicks **Download All**, gets one
archive of exactly what the filter matched.

## The decision

**Every Download All is an async job. There is no synchronous zip stream.**

The archive is built by an [[Async Jobs|Async-Jobs]] worker, written to object storage as a
real object, and handed to the user as a time-limited presigned URL. Small requests get the
same path as large ones — one code path, ~15 s end to end for a handful of files.

Three findings decided it:

1. **`location /api` in eao-nginx carries `proxy_cache globalcache`.** A synchronous zip
   response would be a cache candidate, and a status-polling endpoint would serve a stale
   `queued` forever. The async design touches the cache once, deliberately (`Cache-Control:
   no-store` on the status endpoint); a sync design would need `proxy_buffering off`,
   `proxy_cache off`, and a dedicated location block, because nginx buffers proxied responses
   by default and spills them to disk past `proxy_max_temp_file_size` (1 GB).
2. **A static object in the store gets HTTP Range and resume for free.** A generated stream
   does not. At the sizes measured below, a download that dies at 90 % and cannot resume is
   the normal case, not the edge case.
3. **A sync stream pins an eagle-api worker for the client's whole download.** Prod runs 3–6
   pods at 1 CPU / 4 Gi. Fifty slow clients on a 10 GB archive is the entire API tier.

Both the [Dataverse](https://guides.dataverse.org/en/latest/installation/config.html)
(100 MB sync cap, separate out-of-process zipper past it) and
[Google Takeout](https://support.google.com/accounts/answer/3024190) (async build, emailed
link, ~7-day expiry, split at a user-chosen size cap) precedents cap the synchronous path and
push the rest to a queue. We skip the sync tier entirely rather than maintain two.

## Corpus size (prod, measured 2026-08-18)

| | |
|---|---|
| Public documents | 61,605 |
| Total bytes (extrapolated from 1,978 sampled) | ~624 GB |
| Mean / median document | 10.1 MB / 0.8 MB |
| p90 / p99 / max document | 19.6 MB / 200 MB / 726 MB |
| Projects | 358 |
| Largest project by count | Jumbo Glacier Resort, 2,488 docs |
| Two projects measured whole | 833 docs = 3.48 GB; 401 docs = 1.34 GB |

Worst realistic single request — "all documents in the biggest project" — lands around
**10 GB / 2,500 files**. Nothing in the corpus approaches ZIP64's 65,534-entry threshold, but
the 4 GB size threshold is crossed routinely.

## Flow

```
Angular (documents tab / search)
  │  POST /api/public/jobs  { type, projectId, filters }
  ▼
eagle-api  ── pre-flight: run the same public query, count files, sum internalSize
  │          ├─ over caps? 400 with the numbers, nothing queued
  │          ├─ archive already built and still fresh? 200 { url } immediately
  │          └─ else agenda.now('batch-document-download', …) → 202 { jobId }
  ▼
Agenda worker (one pod claims atomically)
  │  for each document: GET from object store → yazl entry (STORE) → multipart PUT
  │  updates job.attrs.data.progress as it goes
  ▼
exports/<filterHash>.zip in the documents bucket
  │
  ▼
GET /api/public/jobs/:jobId   (polled every 5 s, Cache-Control: no-store)
  → 200 { status: 'completed', url: <presigned GET, 24 h> }
```

Nothing new is introduced: `api/helpers/jobQueue.js` and `api/controllers/job.js` already
provide the queue, the status shape, the progress field, and multi-pod safety. The
`JOB_PERMISSIONS` map in `job.js` already names `batch-document-download` as its worked
example of adding a type.

## Why filters, not document IDs

The client posts the **filter criteria**, not a list of `_id`s, and the worker re-runs the
query server-side:

- `/api/public/search` caps `pageSize` at 100, so a browser cannot enumerate a 2,488-document
  result set to send back.
- Re-running the query through `Utils.runDataQuery('Document', ['public'], …)` means the
  publication gate is applied by the same code path as every other public read. A
  client-supplied ID list would have to be re-checked against exactly that anyway.

Consequence to accept: the archive reflects the corpus at build time, not at click time. For a
document set that changes a few times a week this is not worth solving.

## Caps

Unauthenticated fan-out endpoint. [OWASP API4:2023](https://owasp.org/API-Security/editions/2023/en/0xa4-unrestricted-resource-consumption/)
is explicit that per-request rate limiting is structurally insufficient when one request
becomes N internal operations, and that unbounded egress is a cost impact in its own right
(its own scenario: US$13 → US$8k/month with no attacker involved). Dynamically generated
archives are uncacheable, so every one is 100 % origin egress.

Enforced **before** the job is queued, from the pre-flight count and `internalSize` sum:

| Cap | Default | Env |
|---|---|---|
| Files per archive | 5,000 | `BULK_MAX_FILES` |
| Bytes per archive | 5 GB | `BULK_MAX_BYTES` |
| Concurrent jobs per IP | 1 | `BULK_MAX_PER_IP` |
| Worker concurrency | 2 | — |

Over a cap → `400` naming the actual count and size, with the advice to narrow the filter.
Never a silent truncation. The 5 GB default is a starting number, not a validated one — no
source gives an empirical sync/async threshold, and the largest project exceeds it, so expect
to tune it once real usage exists.

Rate limiting comes free from the existing `limit_req zone=api_general burst=50` and
`limit_conn conn_per_ip 50` in `eao-nginx`. No CAPTCHA: the caps plus the per-IP job limit
bound the damage, and the content is public.

## Dedup and reuse

The object key is `exports/<sha256 of normalized filter + projectId>.zip`. Before queueing,
stat the key: if it exists and is newer than the newest `_updatedDate` among matching
documents, return its presigned URL immediately without queueing anything.

This is what turns the dominant query — "everything in project X" — from repeated origin
egress into one object served many times, which is the direct answer to the OWASP cost
scenario above.

## Zip settings

- **STORE, not DEFLATE** (`compress: false` on every entry). EPIC is ~all PDFs, already
  Flate/DCT-compressed internally; a second deflate pass buys ~1–5 % for real CPU per byte.
- **`yazl`**, not `archiver`. It selects ZIP64 automatically past ~4 GB or 65,534 entries, and
  it is the only one of the three Node options that can report an exact total size before any
  bytes are written — which needs STORE everywhere plus a known `size` on every added stream.
  Both hold here: `internalSize` is already on every Document.
- Entry names are display names, deduplicated with a `-1`, `-2` suffix; EPIC display names
  repeat within a project.
- First entry is a manifest CSV, built by the existing `api/helpers/export-docs-helper.js`.

Memory stays flat: one object streamed in, one entry streamed out, multipart PUT to the store.
Nothing is buffered whole.

## Retention

A nightly Agenda job deletes `exports/` objects older than 7 days (the Takeout precedent).
Chosen over an S3 lifecycle rule because the queue already exists and a bucket-policy change
on the shared NR object store needs someone else.

## What changes

| File | Change |
|---|---|
| `eagle-api/api/helpers/jobQueue.js` | `agenda.define('batch-document-download')`; nightly `exports/` sweep. Also delete the dead `pdf-lib` / `fs` / `path` / `MinioController` imports left from a removed job. |
| `eagle-api/api/helpers/minio.js` | Presigned GET expiry as a parameter (hardcoded `5 * 60` today); add `putObject` stream helper if absent |
| `eagle-api/api/controllers/job.js` | Public create + public status, capped to this one type; pre-flight caps; dedup check |
| `eagle-api/api/swagger/swagger.yaml` | `/public/jobs`, `/public/jobs/{jobId}` |
| `eagle-public/.../documents-tab.component` + `search.component` | Button, poll, progress, link |
| `eao-nginx` | Nothing, provided the status endpoint sends `Cache-Control: no-store` |

## Ceilings

- **No resume mid-build.** A worker crash restarts that archive from zero; Agenda re-queues
  after its 5-minute `lockLifetime`. Fine at 10 GB, not at 100 GB.
- **No splitting.** Takeout splits at a user-chosen cap; we reject instead. Revisit only if the
  byte cap turns out to block real requests.
- **No email delivery.** The user keeps the tab open and polls. EPIC's ACS Email path is not
  wired into eagle-api yet; when it is, an optional "email me the link" is a small addition on
  top of this.
- **Presigned URL is a bearer capability** — anyone with the link can fetch it for 24 h. The
  content is public documents, so this is not a leak.

## Open

- **Object store CORS.** Not verified. Only matters if we ever want the browser to fetch
  objects directly; the design above never does — all bytes flow store → worker → store, and
  the final GET is a plain navigation.
- **Byte cap.** 5 GB is borrowed, not measured. Business needs to say whether "all of Jumbo
  Glacier" (~10 GB) must succeed.

## References

- [[Async Jobs|Async-Jobs]] — the queue this rides on
- [[Reverse Proxy Configuration|Reverse-Proxy-Configuration]] — the `/api` location block
- [yazl](https://github.com/thejoshwolfe/yazl) — ZIP64 and size-precomputation behaviour
- [Azure async request-reply](https://learn.microsoft.com/en-us/azure/architecture/patterns/asynchronous-request-reply)
  — the 202 + `Location` + `Retry-After` contract this follows
