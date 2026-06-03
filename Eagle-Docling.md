# Eagle Docling

Document intelligence service for EPIC. Deploys [docling-serve](https://github.com/docling-project/docling-serve) as a cluster-internal extraction endpoint. eagle-api calls this on document upload to extract structured text from PDFs and DOCX files.

**Status**: Deployed to dev. June 2026.

**Repository**: [bcgov/eagle-docling](https://github.com/bcgov/eagle-docling)

## What It Does

Converts uploaded PDF/DOCX files into structured text (Markdown, plain text, or JSON) using ML models (PDFium, DocTR, smoldocling). Results are returned to eagle-api for storage as `DocumentChunk` records in MongoDB and subsequent indexing in Typesense.

**No custom application code** — pure Helm deployment of the upstream `ghcr.io/docling-project/docling-serve-cpu` image.

## Architecture

```mermaid
flowchart LR
    subgraph Dev["Developer Upload"]
        Staff["👔 EAO Staff\n(eagle-admin)"]
    end

    subgraph OpenShift["OpenShift Cluster (6cdc9e-*)"]
        API["eagle-api\nrole: api-eagle-epic"]
        Docling["eagle-docling\ndocling-serve CPU\nrole: docling-eagle-epic"]
        MongoDB[("MongoDB\nepic.DocumentChunk")]
        Typesense[("Typesense\ndocument_chunks")]
    end

    Staff -->|upload document| API
    API -->|POST /v1/convert/file\nX-Api-Key: <secret>| Docling
    Docling -->|extracted text + structure| API
    API -->|store DocumentChunks| MongoDB
    MongoDB -->|Change Stream| Typesense
```

### Key Design Decisions

- **Cluster-internal only**: No OpenShift Route — ClusterIP service only. eagle-api is the sole caller.
- **NetworkPolicy enforced**: Only pods with `role: api-eagle-epic` may reach port 5001.
- **No custom image**: Upstream image deployed directly. Updates = bump `image.tag` in values.
- **Isolated from eagle-api process**: Failures in docling don't affect eagle-api stability.

## API Endpoints

Internal base URL (from eagle-api): `http://eagle-docling:5001`

| Endpoint | Method | Description |
|----------|--------|-------------|
| `/health` | GET | Health check — returns `{"status":"ok"}` |
| `/metrics` | GET | Prometheus metrics |
| `/docs` | GET | OpenAPI interactive documentation |
| `/v1/convert/file` | POST | Convert uploaded file (multipart/form-data) |
| `/v1/convert/source` | POST | Convert by URL *(disabled — `ENABLE_REMOTE_SERVICES=false`)* |

### Authentication

All endpoints (except `/health`, `/metrics`, `/docs`) require `X-Api-Key` header:

```
X-Api-Key: <DOCLING_SERVE_API_KEY from secret>
```

Wrong or missing key → `401 Unauthorized`.

### File Conversion

```bash
curl -X POST http://eagle-docling:5001/v1/convert/file \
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
| Dev | `6cdc9e-dev` | `http://eagle-docling:5001` |
| Test | `6cdc9e-test` | `http://eagle-docling:5001` |
| Prod | `6cdc9e-prod` | `http://eagle-docling:5001` |

## Deployment

### Prerequisites (once per namespace)

Create the API key secret before first deploy:

```bash
oc create secret generic eagle-docling-api-key \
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
helm upgrade --install eagle-docling ./helm \
  --namespace 6cdc9e-dev \
  --values ./helm/values-dev.yaml \
  --wait --timeout=10m
```

> **Timeout**: Use `--timeout=10m` minimum. ML models take up to 5 minutes to load on first start.

### Verify Deployment

```bash
# Port-forward and test
oc port-forward -n 6cdc9e-dev deploy/eagle-docling 5001:5001 &
API_KEY=$(oc get secret eagle-docling-api-key -n 6cdc9e-dev \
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
oc logs -n 6cdc9e-dev deploy/eagle-docling
```

Common causes:

| Log message | Fix |
|-------------|-----|
| `Input should be a valid integer` (pydantic ValidationError) | `DOCLING_SERVE_MAX_FILE_SIZE` is a string like `"100MB"`. Change to integer bytes: `"104857600"` |
| `Secret "eagle-docling-api-key" not found` | Create secret: `oc create secret generic eagle-docling-api-key --from-literal=...` |

### Helm Release Stuck ("another operation in progress")

If a failed install leaves the release in pending state:

```bash
helm uninstall eagle-docling -n 6cdc9e-dev
helm upgrade --install eagle-docling ./helm --namespace 6cdc9e-dev --values ./helm/values-dev.yaml
```

### Service Name Collision (`eagle-docling-eagle-docling`)

The Helm chart uses `fullnameOverride: eagle-docling` in `values.yaml` to prevent the release-name + chart-name double prefix. If you see doubled names, verify `fullnameOverride` is set:

```bash
helm get values eagle-docling -n 6cdc9e-dev | grep fullnameOverride
```

## Related

- [[Architecture Overview|Architecture-Overview]] — Platform component diagram
- [[Helm Charts|Helm-Charts]] — Helm deployment patterns
- [[Document Content Search|Document-Content-Search]] — PDF text indexing in Typesense
- [eagle-typesense](https://github.com/digitalspace/eagle-typesense) — Change stream sync service
