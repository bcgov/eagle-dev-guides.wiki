# Async Jobs API

Background job queue for long-running sysadmin operations. Currently supports CSV export of project documents.

## Architecture

```
POST /api/jobs
    │
    ▼
Agenda (MongoDB-backed job queue)
    │
    ├── agendaJobs collection (shared across all pods)
    │
    ▼
One pod claims the job atomically (findOneAndUpdate)
    │
    ▼
Runs exportProjectDocs() → stores CSV in job.attrs.data.result
    │
    ▼
GET /api/jobs/:id/download → streams CSV
```

### Library: Agenda.js v6

[Agenda.js](https://github.com/agenda/agenda) provides MongoDB-backed job queue with atomic job claiming.

**Why Agenda.js over setImmediate:**
- eagle-api runs as 3 load-balanced pods. A `setImmediate` triggered on the pod that received the POST would not be race-condition safe if we added polling.
- Agenda uses `findOneAndUpdate({lockedAt: null})` — only one pod claims each job.
- If a pod crashes mid-job, Agenda re-queues after `lockLifetime` (5 min) for another pod to retry.
- No new infrastructure (Redis, SQS) — uses the existing MongoDB connection.

### Multi-pod Safety

Jobs are stored in the `agendaJobs` MongoDB collection. All pods share this collection. Agenda polls every 5 seconds and claims jobs atomically. The `lockedAt` timestamp prevents double-claiming.

### Result Storage

The CSV result is stored inline in `job.attrs.data.result.csv`. Typical project CSVs are 50–500 KB — well within MongoDB's 16 MB document limit.

## Endpoints

All endpoints require a valid sysadmin Bearer token.

### POST /api/jobs

Queue a new job.

**Request body:**
```json
{
  "type": "project-doc-export",
  "projectId": "588511ffaaecd9001b8291b7",
  "includeAll": false
}
```

**Response 202:**
```json
{ "jobId": "683f1a2b3c4d5e6f7a8b9c0d" }
```

### GET /api/jobs

List the authenticated user's 20 most recent jobs.

**Response 200:**
```json
[
  {
    "jobId": "683f1a2b3c4d5e6f7a8b9c0d",
    "type": "project-doc-export",
    "status": "completed",
    "projectId": "588511ffaaecd9001b8291b7",
    "requestedBy": "daniel@example.com",
    "createdAt": "2025-06-15T14:30:00.000Z",
    "completedAt": "2025-06-15T14:30:12.000Z",
    "filename": "project-588511ffaaecd9001b8291b7.csv"
  }
]
```

### GET /api/jobs/:jobId

Poll status of a single job.

**Status values:** `queued` | `running` | `completed` | `failed`

```json
{
  "jobId": "683f1a2b3c4d5e6f7a8b9c0d",
  "type": "project-doc-export",
  "status": "running",
  "projectId": "588511ffaaecd9001b8291b7",
  "startedAt": "2025-06-15T14:30:05.000Z"
}
```

### GET /api/jobs/:jobId/download

Download the CSV result for a completed job.

- Returns `200 text/csv` when complete.
- Returns `202` with `{ status: 'running'|'queued' }` if not yet done.
- Returns `422` if the job failed.

### DELETE /api/jobs/:jobId

Cancels a queued job or removes a completed/failed record.

## Job Types

### project-doc-export

Exports all documents for an EPIC project to CSV format.

**Parameters:**
- `projectId` (required): MongoDB ObjectId of the project
- `includeAll` (optional): Include non-Published documents (default: `false`)

**CSV columns:**
```
Document Name, Legislation, Document Type, Author, Milestone, Project Phase, Document Date, Upload Date, Description, Labels
```

**Typical duration:** 2–30 seconds depending on document count.

## Polling Pattern

Frontend polls `/api/jobs/:id` every 2–5 seconds until `status === 'completed'` or `status === 'failed'`, then calls `/api/jobs/:id/download`.

```js
// Example polling loop
async function pollUntilDone(jobId, token) {
  while (true) {
    const res = await fetch(`/api/jobs/${jobId}`, {
      headers: { Authorization: `Bearer ${token}` }
    });
    const { status } = await res.json();
    if (status === 'completed') return;
    if (status === 'failed') throw new Error('Job failed');
    await new Promise(r => setTimeout(r, 3000));
  }
}
```

## Implementation Files

| File | Purpose |
|------|---------|
| `api/helpers/export-docs-helper.js` | Core CSV export logic (shared with CLI tool) |
| `api/helpers/jobQueue.js` | Agenda setup, job definitions |
| `api/controllers/job.js` | REST controller (5 endpoints) |
| `api/swagger/swagger.yaml` | Route definitions (`/jobs`, `/jobs/{jobId}`, `/jobs/{jobId}/download`) |
| `tools/export-project-docs.js` | CLI wrapper (unchanged) |

## Operational Notes

### MongoDB Collection

Jobs are stored in the `agendaJobs` collection. Each document includes:
- `name`: job type (`project-doc-export`)
- `data`: parameters + result + requestedBy
- `lockedAt`: when pod claimed the job (null = unclaimed)
- `lastFinishedAt`: completion timestamp
- `failedAt` / `failReason`: error details if failed

### Cleanup

Completed/failed jobs stay in `agendaJobs` indefinitely until deleted via `DELETE /api/jobs/:id`. Consider adding a TTL index for automatic cleanup if volume grows:

```js
// In a migration:
db.agendaJobs.createIndex({ lastFinishedAt: 1 }, { expireAfterSeconds: 86400 }); // 24h
```

### Recovery

If a pod crashes while running a job (status: `running`), Agenda will re-queue the job after 5 minutes (the `defaultLockLifetime` setting in `jobQueue.js`). The job will be retried by whichever pod next polls for work.

### Upgrade Path

If real-time status is needed in the future, SSE (Server-Sent Events) can be layered on top with Redis pub/sub for cross-pod event delivery. The current polling pattern is sufficient for "is my CSV ready?" use cases.
