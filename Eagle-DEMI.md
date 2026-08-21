# Eagle DEMI

DEMI (Document Extraction & Machine Intelligence) service for EPIC. Deploys [docling-serve](https://github.com/docling-project/docling-serve) as a cluster-internal extraction endpoint, plus a nightly worker that bulk-extracts text from documents into MongoDB `DocumentChunk` records, which eagle-search then syncs to Azure AI Search.

**Status**: Deployed to dev. June 2026.

**Repository**: [digitalspace/eagle-demi](https://github.com/digitalspace/eagle-demi)

## What It Does

Two components in one Helm release:

1. **docling-serve pod** — cluster-internal HTTP API for document-to-markdown conversion (PDF, DOCX, PPTX, XLSX). Handles scanned PDFs via EasyOCR. Called only by the eagle-demi worker.

2. **Extraction CronJob** (`eagle-demi-worker`, nightly 2 AM) — Node.js script that queries MongoDB for unextracted documents, downloads from MinIO, sends to docling-serve, chunks the markdown, and writes `DocumentChunk` records back to MongoDB.

eagle-api never calls docling-serve directly — extraction is fully async and isolated.

## Architecture

```mermaid
flowchart LR
    subgraph Ingestion["Document Ingestion"]
        Staff["👔 EAO Staff\n(eagle-demi frontend)"]
        Public["👥 Public / Submitter\n(epic.submit)"]
    end

    subgraph OpenShift["OpenShift Cluster (6cdc9e-*)"]
        DEMI["demi-api\n(eagle-demi)"]
        API["eagle-api\n(read-only cache)"]
        MinIO[("MinIO / NRS\nObject Store")]
        MongoDB[("MongoDB\nepic collection")]
        Docling["eagle-demi\ndocling-serve CPU\nport 5001 (ClusterIP)"]
        Worker["eagle-demi-worker\nCronJob (2 AM)"]
        Search[("Azure AI Search\ndemi-search-*")]
        SW["eagle-search\nChange Stream worker"]
    end

    Staff -->|upload document| DEMI
    Public -->|upload document| DEMI
    DEMI -->|store file| MinIO
    DEMI -->|save Document record| MongoDB
    DEMI -->|sync webhook| API
    Worker -->|query unextracted docs| MongoDB
    Worker -->|download file| MinIO
    Worker -->|POST /v1/convert/file\nX-Api-Key| Docling
    Docling -->|markdown| Worker
    Worker -->|insert DocumentChunks| MongoDB
    MongoDB -->|Change Stream| SW
    SW -->|upsert| Search
```

### Key Design Decisions

- **Async extraction only** — eagle-api never blocks on docling. Upload completes instantly; text is indexed overnight.
- **Cluster-internal only** — ClusterIP service, no OpenShift Route. Worker is the sole caller.
- **NetworkPolicy enforced** — only pods with `role: worker-eagle-epic` may reach port 5001.
- **Worker image separate from docling-serve** — `Dockerfile.worker` builds the Node.js extractor; docling-serve uses upstream `ghcr.io/docling-project/docling-serve-cpu` directly.
- **OCR included** — docling-serve handles scanned PDFs via EasyOCR; no separate OCR step needed.

## API Endpoints

DEMI exposes a REST API via `demi-api` on port `5001`. Public read operations are open to unauthenticated users, while write operations (POST, PUT, DELETE) are strictly protected.

### Endpoints Directory

| Endpoint | Method | Security | Description |
|----------|--------|----------|-------------|
| `/api-docs` | GET | Public | Swagger interactive API documentation |
| `/health` | GET | Public | API server health check — returns `{"status":"ok"}` |
| `/api/search` | GET | Public* | Search. Routes to eagle-search when `SEARCH_API_PATH` is set, else MongoDB. Dynamic publication gating applied if unauthenticated. |
| `/api/projects` | GET | Public* | Returns active projects. Restricts to `isPublished: true` if unauthenticated. |
| `/api/projects/:id` | GET | Public* | Returns specific project. Restricts to `isPublished: true` if unauthenticated. |
| `/api/projects` | POST | Protected | Creates a new project in the master database. |
| `/api/projects/:id` | PUT | Protected | Modifies project metadata/publication status. |
| `/api/projects/:id` | DELETE | Protected | Deletes a project. |
| `/api/documents` | GET | Public* | Returns documents. Restricts to `isPublished: true` under published projects if unauthenticated. |
| `/api/documents/:id`| GET | Public* | Returns specific document details. Restricts to published documents if unauthenticated. |
| `/api/documents` | POST | Protected | Registers new document details in the master database. |
| `/api/documents/extract` | POST | Protected | Uploads and processes a document (splits to 10-pg batches, calls `docling-serve`). |
| `/api/documents/:id`| PUT | Protected | Updates document metadata or publication state. |
| `/api/documents/:id`| DELETE | Protected | Deletes document record. |
| `/api/regions` | GET | Public | Lists administrative boundary regions. |
| `/api/regions/:id` | GET | Public | Returns details of specific region boundary. |
| `/api/regions` | POST | Protected | Registers a new boundary region. |
| `/api/regions/:id` | PUT | Protected | Updates a boundary region. |
| `/api/regions/:id` | DELETE | Protected | Deletes a boundary region. |

*\* Note: Public read endpoints inspect incoming `Authorization: Bearer <token>` claims. Authenticated staff/admins bypass publication gating and view draft/unpublished records.*

### Authentication

The middleware `src/middleware/auth.js` enforces **dual-layered authentication** on all protected routes:

1. **System-to-System Header (`X-Api-Key`)**
   - Used for daemon-to-daemon calls (e.g. from Track sync, Submit ingestion, or extraction workers).
   - Value must match the environment variable `DOCLING_API_KEY`.
   - Header format:
     ```
     X-Api-Key: <DOCLING_API_KEY from secret>
     ```

2. **User Authorization (`Authorization: Bearer <token>`)**
   - Used for interactive dashboard/console actions.
   - Standard Keycloak OAuth2 JWT signature is validated against the remote JWKS endpoint (`SSO_JWKSURI`).
   - Requires the user to possess at least one of the roles: `sysadmin`, `staff`, or `demi-admin`.
   - Local testing / bypass configuration: Setting `KEYCLOAK_ENABLED=false` turns off JWKS signature validation and dynamically decodes token payloads.

Unauthorized or missing access credentials return a `401 Unauthorized` status. Insufficient role permissions return a `403 Forbidden` status.


### File Conversion

```bash
curl -X POST http://eagle-demi:5001/v1/convert/file \
  -H "X-Api-Key: $DOCLING_API_KEY" \
  -F "files=@/path/to/document.pdf" \
  -F 'options={"to_formats":["md","text"]};type=application/json'
```

Response shape:

```json
[{
  "status": "success",
  "errors": [],
  "processing_time": 0.847,
  "document": {
    "md_content": "# Document Title\n...",
    "text_content": "Document Title\n..."
  }
}]
```

Supported `to_formats`: `md`, `text`, `json`, `doctags`, `html`.

## Configuration

All tunables in `helm/values.yaml`, overrideable per environment:

| Value | Env var | Default | Notes |
|-------|---------|---------|-------|
| `config.maxFileSize` | `DOCLING_SERVE_MAX_FILE_SIZE` | `104857600` | **Integer bytes only** — `"100MB"` crashes |
| `config.maxDocumentTimeout` | `DOCLING_SERVE_MAX_DOCUMENT_TIMEOUT` | `300` | Seconds |
| `config.maxNumPages` | `DOCLING_SERVE_MAX_NUM_PAGES` | `500` | |
| `config.numThreads` | `DOCLING_NUM_THREADS` | `4` | |
| `config.numWorkers` | `DOCLING_SERVE_ENG_LOC_NUM_WORKERS` | `2` | |
| `config.enableRemoteServices` | `DOCLING_SERVE_ENABLE_REMOTE_SERVICES` | `false` | Keep false; URL fetch disabled |
| `config.enablePrometheus` | `DOCLING_SERVE_ENABLE_PROMETHEUS` | `true` | |

> **Critical**: `DOCLING_SERVE_MAX_FILE_SIZE` is validated by pydantic as an integer. The string `"100MB"` causes `ValidationError` on startup. Always use bytes as an integer string (e.g., `"104857600"` for 100 MB).

### Environment Overrides

| Value | Dev | Test | Prod |
|-------|-----|------|------|
| Log level | DEBUG | INFO | WARNING |
| CPU request | 250m | 500m | 500m |
| Memory request | 2Gi | 3Gi | 3Gi |
| Max document timeout | 120s | 300s | 300s |
| Image pull policy | Always | IfNotPresent | IfNotPresent |

## OpenShift Environments

| Environment | Namespace | Internal URL |
|-------------|-----------|-------------|
| Dev | `6cdc9e-dev` | `http://eagle-demi:5001` |
| Test | `6cdc9e-test` | `http://eagle-demi:5001` |
| Prod | `6cdc9e-prod` | `http://eagle-demi:5001` |

## Deployment

### Prerequisites (once per namespace)

Create the API key secret before first deploy:

```bash
oc create secret generic eagle-demi-api-key \
  --from-literal=DOCLING_SERVE_API_KEY=$(openssl rand -hex 32) \
  -n 6cdc9e-dev
```

The same key must be stored in eagle-api's deployment (e.g., as `DOCLING_API_KEY` env var) so eagle-api can authenticate.

### GitHub Actions Workflows

| Workflow | Trigger | Environment |
|----------|---------|-------------|
| `deploy-to-dev.yaml` | Auto on push to `main` | `6cdc9e-dev` |
| `deploy-to-test.yaml` | Manual `workflow_dispatch` | `6cdc9e-test` |
| `deploy-to-prod.yaml` | Manual `workflow_dispatch` + approval gate | `6cdc9e-prod` |

### Manual Helm Deploy

```bash
helm upgrade --install eagle-demi ./helm \
  --namespace 6cdc9e-dev \
  --values ./helm/values-dev.yaml \
  --wait --timeout=10m
```

> **Timeout**: Use `--timeout=10m` minimum. ML models take up to 5 minutes to load on first start.

### Verify Deployment

```bash
# Port-forward and test
oc port-forward -n 6cdc9e-dev deploy/eagle-demi 5001:5001 &
API_KEY=$(oc get secret eagle-demi-api-key -n 6cdc9e-dev \
  -o jsonpath='{.data.DOCLING_SERVE_API_KEY}' | base64 -d)

# Health
curl http://localhost:5001/health
# → {"status":"ok"}

# Auth check
curl -s -o /dev/null -w "HTTP %{http_code}" \
  -X POST http://localhost:5001/v1/convert/file -H "X-Api-Key: WRONG"
# → HTTP 401

# PDF conversion
curl -X POST http://localhost:5001/v1/convert/file \
  -H "X-Api-Key: $API_KEY" \
  -F "files=@/path/to/test.pdf" \
  -F 'options={"to_formats":["md"]};type=application/json'
```

## Startup Behaviour

docling-serve loads NLP models on first start (~3–5 minutes depending on CPU). The Helm chart uses a generous startup probe:

```yaml
startupProbe:
  httpGet: { path: /health, port: 5001 }
  initialDelaySeconds: 30
  periodSeconds: 10
  failureThreshold: 60   # 30s + 60×10s = 10 minutes maximum
```

Liveness and readiness probes activate only after startup probe succeeds. If the pod shows `0/1 Running` for several minutes after first deploy, this is normal.

## Troubleshooting

### CrashLoopBackOff on Start

```bash
oc logs -n 6cdc9e-dev deploy/eagle-demi
```

Common causes:

| Log message | Fix |
|-------------|-----|
| `Input should be a valid integer` (pydantic ValidationError) | `DOCLING_SERVE_MAX_FILE_SIZE` is a string like `"100MB"`. Change to integer bytes: `"104857600"` |
| `Secret "eagle-demi-api-key" not found` | Create secret: `oc create secret generic eagle-demi-api-key --from-literal=...` |

### Helm Release Stuck ("another operation in progress")

If a failed install leaves the release in pending state:

```bash
helm uninstall eagle-demi -n 6cdc9e-dev
helm upgrade --install eagle-demi ./helm --namespace 6cdc9e-dev --values ./helm/values-dev.yaml
```

### Service Name Collision (`eagle-demi-eagle-demi`)

The Helm chart uses `fullnameOverride: eagle-demi` in `values.yaml` to prevent the release-name + chart-name double prefix. If you see doubled names, verify `fullnameOverride` is set:

```bash
helm get values eagle-demi -n 6cdc9e-dev | grep fullnameOverride
```

## Related

- [[Architecture Overview|Architecture-Overview]] — Platform component diagram
- [[Helm Charts|Helm-Charts]] — Helm deployment patterns
- [[Document Content Search|Document-Content-Search]] — PDF text indexing
- [eagle-search](https://github.com/digitalspace/eagle-search) — Change Stream sync worker (replaced eagle-typesense, archived 2026-08-21)
