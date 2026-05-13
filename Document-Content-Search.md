# Document Content Search

Full-text search of PDF document contents via Typesense. Extracts text from digital PDFs page-by-page, stores as chunks in MongoDB, indexes in Typesense. Enables search within document bodies with page-level source attribution.

**Status**: Deployed to dev and test. Validated end-to-end May 2026.

**No OCR, no AI** — plain text extraction from digital PDFs only. Architecture supports both later (see [Future: AI Extension](#future-ai-extension)).

## Architecture

All PDF parsing runs in a **separate CronJob pod** — zero impact on eagle-api process. No inline extraction on upload.

```mermaid
flowchart TB
    subgraph Extraction["Extraction Pipeline (CronJob, every 2h)"]
        NRS[("NRS Object Store\nnrs.objectstore.gov.bc.ca")]
        PDFParse["pdf-parse\n(per-page extract)"]
        Chunker["Chunker\n(split/merge pages)"]
        MongoDB[("MongoDB\nepic.DocumentChunk")]
    end

    subgraph Sync["Sync Pipeline (existing)"]
        ChangeStream["Change Stream\n(real-time)"]
        FullSync["Full Sync\n(nightly 2 AM)"]
        TS[("Typesense\ndocument_chunks collection")]
    end

    subgraph Search["Search (eagle-public)"]
        MultiSearch["multi_search API"]
        Results["Results: doc name + page + snippet"]
        DeepLink["PDF viewer at page N"]
    end

    NRS -->|download PDF| PDFParse
    PDFParse -->|page texts| Chunker
    Chunker -->|upsert| MongoDB
    MongoDB --> ChangeStream
    MongoDB --> FullSync
    ChangeStream --> TS
    FullSync --> TS
    TS --> MultiSearch
    MultiSearch --> Results
    Results -->|"#page=N"| DeepLink
```

### Key Design Decision: CronJob-Only Extraction

No PDF parsing inside eagle-api process. Rationale:

- All three frontends depend on eagle-api — parsing crash = platform down
- Large PDFs (up to 277 MB) can OOM or block event loop
- CronJob pod failure is isolated; eagle-api continues serving traffic
- Every 2 hours is fast enough — documents aren't uploaded that frequently

## MongoDB Schema

### DocumentChunk (stored in `epic` collection)

Uses the `epic` collection (same as Document, Project, etc.) so the existing Change Stream listener picks up inserts automatically.

```js
{
  _schemaName:    'DocumentChunk',
  _id:            ObjectId,
  documentId:     ObjectId,        // ref → Document._id
  projectId:      ObjectId,        // denormalized from parent
  pageNumber:     Number,          // 1-based page number
  chunkIndex:     Number,          // 0 if whole page, 0/1/2... if page was split
  content:        String,          // extracted text (max ~4000 chars)
  documentName:   String,          // denormalized for display
  projectName:    String,          // denormalized from Project.name
  documentType:   String,          // denormalized for faceting
  datePosted:     Date,            // denormalized for sorting

  read:           ['public'],
  write:          ['sysadmin', 'staff'],
  delete:         ['sysadmin', 'staff'],

  _createdDate:   Date,
  isDeleted:      false,
}
```

### Index

```js
db.epic.createIndex(
  { _schemaName: 1, documentId: 1, pageNumber: 1, chunkIndex: 1 },
  { unique: true, partialFilterExpression: { _schemaName: 'DocumentChunk' } }
);
```

### Fields Added to Document (extraction state)

```js
{
  contentExtracted:       Boolean,   // true = extraction attempted
  contentExtractedAt:     Date,      // when extracted
  contentPageCount:       Number,    // pages with text (0 = scanned/empty)
  contentExtractionError: String,    // null or error message
}
```

## Typesense Schema

### `document_chunks` Collection

```js
const DOCUMENT_CHUNKS_SCHEMA = {
  name: 'document_chunks',
  fields: [
    { name: 'id',            type: 'string' },
    // Search field
    { name: 'content',       type: 'string',  index: true },
    // Grouping / filtering
    { name: 'documentId',    type: 'string',  facet: true },
    { name: 'projectId',     type: 'string',  facet: true },
    { name: 'pageNumber',    type: 'int32',   sort: true },
    // Display-only (index: false saves RAM)
    { name: 'chunkIndex',    type: 'int32',   index: false, optional: true },
    { name: 'documentName',  type: 'string',  index: false, optional: true },
    { name: 'projectName',   type: 'string',  index: false, optional: true },
    // Facet/sort
    { name: 'documentType',  type: 'string',  facet: true, optional: true },
    { name: 'datePosted',    type: 'int64',   sort: true,  optional: true },
    // Access control — scoped key filters on this field
    { name: 'allowed_roles', type: 'string[]', facet: true, optional: true },
  ],
};
```

### Query Configuration

```js
QUERY_BY.DocumentChunk = {
  fields:  'content,documentName',
  weights: '9000,2000',
};

FACET_BY.DocumentChunk = 'documentType,projectId';
```

## Chunking Strategy

```
MAX_CHUNK_SIZE     = 4000 chars    (~1 page of dense text)
MIN_CHUNK_SIZE     = 100 chars     (below this, merge with next page)
OVERLAP_SIZE       = 200 chars     (prevents mid-sentence splits)
CONCURRENCY        = 10            (parallel extractions in batch)
```

All pages processed — no cap. Configurable via env vars.

**Page-based with overlap:**

- Primary grain: 1 page = 1 chunk
- If page > 4000 chars: split into sub-chunks with 200 char overlap
- If page < 100 chars: merge with next page
- Final pending buffer always flushed (no small-page data loss)

## Content Extraction Script

### Batch Job: `typesense-sync/src/content-extract.js`

Runs as Kubernetes CronJob every 2 hours. Isolated pod — no eagle-api impact.

```
For each Document in MongoDB where:
  - internalExt in ['pdf', 'PDF', '.PDF', '.pdf']
  - read includes 'public'
  - contentExtracted != true

Steps (10 parallel):
  1. Download PDF from NRS Object Store (MinIO SDK stream)
  2. Parse with pdf-parse → per-page text array
  3. Apply chunking rules (chunker.js)
  4. Bulk upsert chunks to MongoDB (idempotent by documentId+pageNumber+chunkIndex)
  5. Update parent Document: contentExtracted=true, contentPageCount=N
  6. On error: mark contentExtractionError, log, continue
```

### CLI Interface

```bash
# Full batch extraction (resumable — skips already-extracted)
node typesense-sync/src/content-extract.js

# Single document (testing/debugging)
node typesense-sync/src/content-extract.js --doc-id 5f8a1234...

# Re-extract previously failed documents
node typesense-sync/src/content-extract.js --retry-failed

# Count eligible documents without extracting
node typesense-sync/src/content-extract.js --dry-run
```

### Environment Variables

| Variable | Default | Purpose |
|----------|---------|---------|
| `MAX_CHUNK_SIZE` | `4000` | Max chars per chunk |
| `MIN_CHUNK_SIZE` | `100` | Merge threshold for tiny pages |
| `OVERLAP_SIZE` | `200` | Overlap between sub-chunks |
| `CONTENT_EXTRACT_CONCURRENCY` | `10` | Parallel extractions |
| `MINIO_HOST` | (from secret) | NRS Object Store endpoint |
| `MINIO_ACCESS_KEY` | (from secret) | NRS account |
| `MINIO_SECRET_KEY` | (from secret) | NRS password |
| `MINIO_BUCKET_NAME` | (from secret) | Bucket name |

### Kubernetes CronJob

```yaml
# helm/typesense/templates/content-extract-cronjob.yaml
schedule: "0 */2 * * *"    # Every 2 hours
concurrencyPolicy: Forbid  # Never overlap extraction runs
command: ["node", "src/content-extract.js"]
labels:
  role: api-eagle-epic      # Grants MongoDB access via NetworkPolicy
env:
  # MongoDB (same secret refs as reindex CronJob)
  # Object Store (from eagle-api-minio-keys secret)
resources:
  requests: { cpu: 100m, memory: 256Mi }
  limits:   { cpu: 500m, memory: 512Mi }
```

Controlled by `contentExtract.enabled` in Helm values (per-env).

### MinIO Secret

Content extraction uses the `eagle-api-minio-keys` secret. Required keys:

| Key | Example |
|-----|---------|
| `MINIO_HOST` | `nrs.objectstore.gov.bc.ca` |
| `MINIO_ACCESS_KEY` | `nr-epic-dlv` |
| `MINIO_SECRET_KEY` | (password) |
| `MINIO_BUCKET_NAME` | `asnpnn` |

**Note**: Dev and test share the same NRS bucket. The `MINIO_HOST` key was missing from the test secret and had to be added manually via `oc patch secret`.

## CronJob Schedule (Complete)

| Time | Job | Purpose |
|------|-----|---------|
| Every 2h | `typesense-typesense-content-extract` | Extract text from new/unprocessed PDFs |
| 2:00 AM | `typesense-typesense-reindex` | Full sync (all schemas including chunks) |
| 3:30 AM | `typesense-typesense-cleanup` | Drop stale timestamped collections |

Content extraction flow:

1. CronJob runs every 2h, finds PDFs without `contentExtracted: true`
2. Inserts `DocumentChunk` records to MongoDB
3. Change Stream listener picks up new chunks → upserts to Typesense (live within seconds)
4. Nightly reindex at 2 AM captures anything the change stream missed

## Frontend Integration (eagle-public)

**Status**: Code written, not yet deployed.

### PDF Content Tab in Unified Search

New "PDF Content" tab in `unified-search.component.ts` alongside existing Documents and Projects tabs.

### Multi-Search Pattern

Single API call, two collections:

```js
typesense.multiSearch.perform({
  searches: [
    {
      collection: 'documents',
      q: query,
      query_by: 'displayName,documentFileName,description,projectName',
      per_page: 20,
    },
    {
      collection: 'document_chunks',
      q: query,
      query_by: 'content,documentName',
      group_by: 'documentId',   // collapse chunks per document
      group_limit: 3,            // top 3 page hits per doc
      per_page: 10,              // max 10 documents with content hits
      highlight_full_fields: 'content',
      highlight_affix_num_tokens: 20,
    },
  ]
});
```

### Search Result Card

`SearchDocumentChunkCardComponent` displays:

- Document name and project name
- Page number with highlighted content snippet
- Link to open PDF at specific page (`#page=N`)

## Infrastructure

### Sizing (Deployed)

| Resource | Dev / Test | Prod (target) |
|----------|-----------|---------------|
| MongoDB PVC | 10 Gi | 10 Gi |
| Typesense PVC | 5 Gi | 5 Gi |
| Typesense memory limit | 4 Gi | 4 Gi |

### Deployment Status

| Environment | PVC Resized | CronJob Deployed | Validated |
|-------------|-------------|------------------|-----------|
| Dev | ✅ | ✅ | ✅ (end-to-end test) |
| Test | ✅ | ✅ | ✅ (end-to-end test) |
| Prod | ⬜ | ⬜ | ⬜ |

### Known Issue: Dev/Test MinIO Disconnect

Dev and test databases were imported from prod, but MinIO files were not synced. Most Document records reference PDF paths that don't exist in the dev/test NRS bucket. Backfill marks these as extracted with error. New documents uploaded directly to dev/test will extract correctly.

## Package Dependencies

### `typesense-sync/package.json` only

```json
{
  "pdf-parse": "^1.1.1",
  "minio": "^7.0.8"
}
```

**Not in `eagle-api/package.json`** — no PDF parsing in the API process.

## File Inventory (Actual)

| File | Action | Repository |
|------|--------|------------|
| `typesense-sync/src/collections.js` | Modified — added `DOCUMENT_CHUNKS_SCHEMA` | eagle-api |
| `typesense-sync/src/transform.js` | Modified — added `transformDocumentChunk` | eagle-api |
| `typesense-sync/src/content-extract.js` | **New** — batch extraction script | eagle-api |
| `typesense-sync/src/chunker.js` | **New** — page-based chunking logic | eagle-api |
| `typesense-sync/package.json` | Modified — added `pdf-parse`, `minio` | eagle-api |
| `helm/typesense/templates/content-extract-cronjob.yaml` | **New** — K8s CronJob | eagle-api |
| `helm/typesense/values.yaml` | Modified — PVC 5 Gi, RAM 4 Gi, contentExtract block | eagle-api |
| `helm/typesense/values-dev.yaml` | Modified — `contentExtract.enabled: true` | eagle-api |
| `helm/typesense/values-test.yaml` | Modified — `contentExtract.enabled: true` | eagle-api |
| `helm/eagle-api/values.yaml` | Modified — MongoDB PVC default 10 Gi | eagle-api |
| `src/app/search/search-collections.ts` | Modified — added `document_chunks` | eagle-public |
| `src/app/search/cards/search-document-chunk-card.component.ts` | **New** — chunk result card | eagle-public |
| `src/app/search/unified-search.component.ts` | Modified — PDF Content tab | eagle-public |

### Not Implemented (Removed from Plan)

| Planned File | Reason Removed |
|-------------|----------------|
| `api/helpers/contentExtractor.js` | No inline extraction in eagle-api (prod safety) |
| `api/controllers/document.js` changes | No extract-on-upload, no delete cascade |
| `api/package.json` pdf-parse dep | No PDF parsing in API process |
| `CONTENT_EXTRACTION_ENABLED` env var | No eagle-api extraction feature flag needed |

## Backfill Procedure

For environments where the CronJob is newly enabled:

```bash
# One-time backfill (uses CronJob template)
oc create job content-extract-backfill \
  --from=cronjob/typesense-typesense-content-extract \
  -n 6cdc9e-{env}

# Single document test
oc create job content-extract-test \
  --from=cronjob/typesense-typesense-content-extract \
  -n 6cdc9e-{env} \
  --dry-run=client -o json \
  | jq '.spec.template.spec.containers[0].args = ["--doc-id", "<DOC_ID>"]' \
  | oc apply -f - -n 6cdc9e-{env}

# Monitor
oc logs -f job/content-extract-backfill -n 6cdc9e-{env}

# Cleanup
oc delete job content-extract-backfill -n 6cdc9e-{env}
```

## Risks and Mitigations

| Risk | Likelihood | Impact | Mitigation |
|------|-----------|--------|------------|
| Typesense OOM | Low (4 Gi limit) | Pod crash, search down | Memory increased to 4 Gi before deploying chunks |
| MongoDB PVC full | Low (10 Gi) | Writes fail | Expanded to 10 Gi; chunks are ~2-4 GB total |
| NRS Object Store rate limiting | Low | Slow extraction | Concurrency limit (10) + error handling |
| Large PDF causes extraction OOM | Medium | CronJob pod crash only | Pod restarts; already-extracted docs skipped on retry |
| Scanned PDFs return empty text | Expected (~20%) | No content indexed | Marked `contentPageCount: 0`, skipped gracefully |
| MinIO secret missing keys | Happened in test | `CreateContainerConfigError` | Added `MINIO_HOST` key to secret; documented above |

## Future: AI Extension

When ready for AI/vector search, only these additions needed:

```diff
// collections.js — add to DOCUMENT_CHUNKS_SCHEMA:
+ { name: 'embedding', type: 'float[]', num_dim: 768, optional: true },

// New script: embedding-sync.js
// For each chunk missing embedding:
//   1. Call embedding API (OpenAI, Cohere, or local model)
//   2. Patch chunk in Typesense with embedding vector

// Search — add vector query:
+ vector_query: 'embedding:([], k:10)'
```

Everything else (chunks, pages, attribution, filtering) already works. AI is purely additive.

**RAG pattern** (Retrieval Augmented Generation):

1. User query → embed → vector search `document_chunks`
2. Top-K chunks returned with `documentId` + `pageNumber`
3. LLM receives chunks as context → generates answer with citations
4. UI shows: *"Based on Ajax Mine Application, page 7"*

## Related Pages

- [[Typesense Search]] — Typesense architecture, sync, and frontend integration
- [[Architecture Overview]] — Platform architecture
- [[Configuration Management]] — Runtime config patterns
