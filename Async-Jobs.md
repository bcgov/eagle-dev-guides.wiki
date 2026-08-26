# Async Jobs API

Reference for the background job queue in eagle-api. It runs long sysadmin operations off the
request path. One job type exists: CSV export of a project's documents.

## How it works

```
POST /api/jobs
    │
    ▼
Agenda (MongoDB-backed queue, agendaJobs collection)
    │
    ▼
One pod claims the job atomically (findOneAndUpdate on lockedAt)
    │
    ▼
exportProjectDocs() → result stored in job.attrs.data.result
    │
    ▼
GET /api/jobs/:id/download → streams CSV
```

eagle-api runs several load-balanced pods, so the queue has to be shared. [Agenda.js](https://github.com/agenda/agenda)
v5 stores jobs in the existing MongoDB connection and claims each one with a single
`findOneAndUpdate({lockedAt: null})`, so exactly one pod runs it. No Redis or SQS to operate.

Agenda polls every 5 seconds. A pod that dies mid-job releases its claim after `defaultLockLifetime`
(5 minutes), and the next pod to poll retries the job.

The CSV is stored inline at `job.attrs.data.result.csv`. Project CSVs run 50–500 KB, well under
MongoDB's 16 MB document limit.

## Endpoints

All require a sysadmin Bearer token. Authorization is per job type, from the `JOB_PERMISSIONS`
map in `api/controllers/job.js`.

| Method | Path | Returns |
|---|---|---|
| `POST` | `/api/jobs` | `202 { jobId }` |
| `GET` | `/api/jobs` | `200` — the caller's 20 most recent jobs |
| `GET` | `/api/jobs/{jobId}` | `200` — status record |
| `GET` | `/api/jobs/{jobId}/download` | `200 text/csv`; `202` if still queued or running; `422` if failed |
| `DELETE` | `/api/jobs/{jobId}` | `204` — cancels a queued job, or deletes a finished record |

### POST body

```json
{
  "type": "project-doc-export",
  "projectId": "588511ffaaecd9001b8291b7",
  "includeAll": false
}
```

`includeAll` defaults to `false`, which limits the export to Published documents.

### Status record

```json
{
  "jobId": "683f1a2b3c4d5e6f7a8b9c0d",
  "type": "project-doc-export",
  "status": "running",
  "projectId": "588511ffaaecd9001b8291b7",
  "requestedBy": "someone@example.com",
  "createdAt": "2026-06-15T14:30:00.000Z",
  "completedAt": null,
  "progress": null,
  "hasResult": false,
  "filename": null
}
```

Status is derived from the Agenda record, not stored: `failed` if `failedAt` is set, else
`completed` if `lastFinishedAt` is set, else `running` if `lockedAt` is set, else `queued`.

Clients poll `/api/jobs/{jobId}` every few seconds until status is `completed` or `failed`, then
call the download path.

## project-doc-export

Exports a project's documents to CSV. Columns:

```
Document Name, Legislation, Document Type, Author, Milestone, Project Phase, Document Date, Upload Date, Description, Labels
```

Runs in roughly 2–30 seconds depending on document count.

## Files

| File | Purpose |
|---|---|
| `api/helpers/jobQueue.js` | Agenda setup and job definitions |
| `api/controllers/job.js` | Controller, `JOB_PERMISSIONS` map |
| `api/helpers/export-docs-helper.js` | CSV generation, shared with the CLI tool |
| `api/swagger/swagger.yaml` | Route definitions under `/jobs` |
| `tools/export-project-docs.js` | CLI wrapper |

## The agendaJobs collection

Each document carries:

- `name` — job type
- `data` — parameters, result, and `requestedBy`
- `lockedAt` — when a pod claimed it; null means unclaimed
- `lastFinishedAt` — completion timestamp
- `failedAt` / `failReason` — error detail

Finished records stay in the collection until deleted through `DELETE /api/jobs/{jobId}`.

## Related pages

- [[Bulk Document Download|Bulk-Document-Download]] — a proposed second job type
- [[API Architecture|API-Architecture]]
