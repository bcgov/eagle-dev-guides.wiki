# Typesense Search

> **RETIRED, August 2026.** Typesense was replaced by [[Eagle Search|Eagle-Search]], which runs on
> Azure AI Search. Nothing described below is still running: the `digitalspace/eagle-typesense` repo
> is archived, there are no Typesense workloads or cronjobs left in `6cdc9e-dev` (the nightly job is
> now `eagle-search-reindex`), eagle-api's proxy and client were removed in `bbcc8d6`, and rproxy's
> Typesense locations went in `81843b3`. This page is history — do not build against it.

Full-text search for eagle-public powered by [Typesense](https://typesense.org/). Five indexes are maintained:

| Index | Collection alias | Frontend component |
|-------|------------------|--------------------|
| Projects | `projects` | `SearchTableComponent` (table view) |
| Documents | `documents` | `SearchTableComponent` + `TypesenseDocumentTableComponent` (per-project) |
| Activities (Updates) | `activities` | `SearchTableComponent` (table view) |
| Project Notifications | `notifications` | `SearchTableComponent` (table view) |
| PDF Content | `document_chunks` | `UnifiedSearchComponent` (card view, hidden — not ready) |

## Collection Schemas (`src/collections.js` in eagle-typesense)

All schemas are defined in `collections.js`. The nightly full-sync creates a new timestamped collection per schema and swaps the alias — schema changes take effect automatically on the next nightly run without manual migration.

### Schema Design Decisions

| Setting | Value | Rationale |
|---|---|---|
| `default_sorting_field` | `popularity` (documents, projects) / `dateAdded` (activities) / `notificationReceivedDate` (notifications) | Controls ranking when no `sort_by` clause is given and disambiguates prefix/typo matches |
| `token_separators` | `['.', '_', '-']` on `documents` only | Tokenizes filenames like `EA_Report_2022.pdf` into searchable terms (`EA`, `Report`, `2022`, `pdf`) |
| `range_index: true` | All `int64` date fields | Optimized index for `>`, `<`, `..` range filter operators — used by date-range UI filters |
| `optional: true` | All non-`id` fields | Partial documents (e.g. from change stream) don't fail import |
| `index: false` | `contentHtml` (activities), `chunkIndex` (document_chunks) | Display-only fields stored on disk but excluded from in-memory search index to save RAM |

### Field Reference by Collection

#### `documents`

| Field | Type | Flags | Notes |
|---|---|---|---|
| `id` | `string` | — | MongoDB `_id` hex |
| `displayName` | `string` | index, sort | Primary search field (weight 8500) |
| `documentFileName` | `string` | index | Tokenized by `.`, `_`, `-` (weight 5000) |
| `description` | `string` | index | Weight 8000 |
| `projectName` | `string` | index, sort | Weight 3000 |
| `type` | `string` | facet, sort | Document type List value |
| `milestone` | `string` | facet, sort | Milestone List value |
| `documentAuthorType` | `string` | facet | Author type List value |
| `projectPhase` | `string` | facet | Phase List value |
| `legislation` | `int32` | facet | Year integer (2002, 2018) |
| `projectId` | `string` | facet | Parent project ObjectId hex |
| `datePosted` | `int64` | sort, range_index | Unix seconds |
| `dateUploaded` | `int64` | sort, range_index | Unix seconds |
| `isFeatured` | `bool` | — | Featured Documents tab filter |
| `documentSource` | `string` | facet | `COMMENT` or `DOCUMENT` |
| `popularity` | `int32` | sort | 30-day weighted click score (see [Search Popularity Ranking](#search-popularity-ranking)) |
| `allowed_roles` | `string[]` | facet | RBAC — mirrors MongoDB `read` array |

#### `projects`

| Field | Type | Flags | Notes |
|---|---|---|---|
| `id` | `string` | — | MongoDB `_id` hex |
| `name` | `string` | index, sort | Weight 9000 |
| `displayName` | `string` | index | Weight 8500 |
| `description` | `string` | index | Weight 8000 |
| `epicProjectId` | `string` | index | Weight 3000 |
| `proponent` | `string` | index, sort | Weight 1000 |
| `region` | `string` | facet, sort | — |
| `status` | `string` | facet | — |
| `currentPhaseName` | `string` | facet, sort | — |
| `eacDecision` | `string` | facet, sort | — |
| `type` | `string` | facet, sort | — |
| `sector` | `string` | facet | — |
| `updatedDate` | `int64` | sort, range_index | Unix seconds |
| `decisionDate` | `int64` | sort, range_index | Unix seconds |
| `centroid` | `float[]` | — | `[lng, lat]` — display only, not `geopoint` type |
| `popularity` | `int32` | sort | 30-day click score |
| `allowed_roles` | `string[]` | facet | RBAC |

> **`centroid` note**: Stored as `float[]` (not Typesense `geopoint`) because coordinate order is `[lng, lat]` (GeoJSON), whereas `geopoint` requires `[lat, lng]`. Centroid is display-only — no geo-radius filtering is implemented. If geo-search is needed in future, both type and coordinate order must change.

#### `activities`

| Field | Type | Flags | Notes |
|---|---|---|---|
| `id` | `string` | — | — |
| `headline` | `string` | index | Weight 9000 |
| `content` | `string` | index | Stripped HTML — weight 8000 |
| `contentHtml` | `string` | index: false | Raw HTML for display only |
| `notificationName` | `string` | index | Weight 3000 |
| `type` | `string` | facet | — |
| `projectId` | `string` | facet | — |
| `pinned` | `bool` | sort | Pinned items surface first |
| `dateAdded` | `int64` | sort, range_index | Unix seconds — also `default_sorting_field` |
| `pcpId` | `string` | — | Comment period routing |
| `projectNotificationId` | `string` | — | Inline document fetch |
| `allowed_roles` | `string[]` | facet | RBAC |

#### `notifications`

| Field | Type | Flags | Notes |
|---|---|---|---|
| `id` | `string` | — | — |
| `name` | `string` | index, sort | Weight 9000 |
| `description` | `string` | index | Weight 8000 |
| `proponent` | `string` | index, sort | Weight 3000 |
| `associatedProjectName` | `string` | index | Weight 2000 |
| `region` | `string` | facet, index, sort | Weight 1500 |
| `location` | `string` | index | Weight 1000 |
| `type` | `string` | facet, sort | — |
| `subType` | `string` | facet, sort | — |
| `trigger` | `string` | facet | — |
| `decision` | `string` | facet | — |
| `pcp` | `string` | facet | — |
| `dateStarted` | `int64` | sort, range_index | Unix seconds |
| `dateCompleted` | `int64` | sort, range_index | Unix seconds |
| `notificationReceivedDate` | `int64` | sort, range_index | Unix seconds — also `default_sorting_field` |
| `decisionDate` | `int64` | sort, range_index | Unix seconds |
| `allowed_roles` | `string[]` | facet | RBAC |

#### `document_chunks`

| Field | Type | Flags | Notes |
|---|---|---|---|
| `id` | `string` | — | `${documentId}_chunk_${chunkIndex}_p${pageNumber}` |
| `content` | `string` | index | PDF page text — weight 9000 |
| `documentId` | `string` | facet | Parent document ObjectId hex |
| `projectId` | `string` | facet | Parent project ObjectId hex |
| `pageNumber` | `int32` | sort | — |
| `documentType` | `string` | facet, index | Weight alongside content |
| `milestone` | `string` | facet, index | — |
| `datePosted` | `int64` | sort, range_index | Unix seconds |
| `chunkIndex` | `int32` | index: false | Sequence within document — not searchable |
| `documentName` | `string` | index, sort | Display + search |
| `projectName` | `string` | index | Display + search |
| `allowed_roles` | `string[]` | facet | Inherited from parent document |

> **No `default_sorting_field`** on `document_chunks` — chunk search is always keyword-driven with explicit `sort_by`, so the field is not applicable.

## Architecture

```mermaid
flowchart TB
    subgraph eagle-typesense["eagle-typesense (OpenShift)"]
        FullSync["src/full-sync.js\nNightly full rebuild"]
        ChangeStream["src/index.js\nChange stream listener"]
        ContentExtract["src/content-extract.js\nPDF extraction CronJob (every 2h)"]
        Config["src/config.js\nShared buildMongoUri()"]
    end

    subgraph eagle-api["eagle-api (OpenShift)"]
        MongoDB[("MongoDB\nepic collection")]
        Proxy["typesenseProxy.js\nServer-side search gateway"]
    end

    subgraph Typesense["typesense (Helm chart)"]
        TSNode["Typesense node\nPort 8108"]
    end

    subgraph NRS["External"]
        ObjectStore[("NRS Object Store\nnrs.objectstore.gov.bc.ca")]
    end

    subgraph eagle-public["eagle-public (browser)"]
        SearchWrapper["SearchWrapperComponent\nRoutes tab=content → UnifiedSearch\nAll other tabs → SearchTable"]
        SearchTable["SearchTableComponent\nProjects/Documents/Updates/Notifications\nPaginated table with facets"]
        UnifiedSearch["UnifiedSearchComponent\nPDF content search (hidden)"]
        DocTable["TypesenseDocumentTableComponent\nPer-project document tab"]
        Service["TypesenseService\nShared client + stale cache"]
    end

    MongoDB --> FullSync
    MongoDB --> ChangeStream
    FullSync -->|projects + documents + chunks| TSNode
    ChangeStream -->|projects + documents + chunks| TSNode
    ContentExtract -->|download PDFs| ObjectStore
    ContentExtract -->|insert DocumentChunks| MongoDB
    SearchWrapper -->|checkHealth via proxy| Proxy
    SearchTable --> Service
    UnifiedSearch --> Service
    DocTable --> Service
    Service -->|GET /api/public/typesense/...\nno API key in browser| Proxy
    Proxy -->|inject role filter + forward| TSNode
```

## How Records Are Kept in Sync

### Nightly Full Sync (`src/full-sync.js` in eagle-typesense)

Runs as a Kubernetes `CronJob` in the same namespace. Rebuilds all Typesense collections from scratch each night:

1. **Purges orphan collections** — deletes any timestamped collections for each alias prefix left by previous failed syncs (prevents accumulation that causes slow Typesense startup)
2. Creates a new collection with a timestamped name (e.g. `projects_20260514180753`)
3. Streams **all non-deleted** documents from MongoDB (see [Access Control](#access-control) — `isDeleted` is the only filter; `allowed_roles` controls visibility at query time)
4. Transforms each document via `transform.js` (flattens nested fields, converts centroid, sets `allowed_roles` — constrained by parent project visibility)
5. Switches the alias to the new collection atomically
6. Drops the old collection

**Why full sync**: Avoids managing partial updates for schema migrations or bulk field changes. The alias swap is zero-downtime.

**Schemas synced in order**: Document → Project → RecentActivity → ProjectNotification → DocumentChunk

**DocumentChunk note**: With 350K+ chunks on environments where content-extract has run, the DocumentChunk sync takes ~10 minutes. Batch size is 100 (not 500) and heap is capped at 512 MB via `NODE_OPTIONS` to avoid OOM.

### Real-Time Change Stream (`src/index.js` in eagle-typesense)

Runs as a `Deployment` (always-on). Consumes a MongoDB replica set change stream:

- `insert` → upsert document in Typesense (all non-deleted docs, regardless of `read`)
- `update` / `replace` → upsert transformed document (re-evaluates `allowed_roles` from `doc.read`)
- `delete` → remove from Typesense

**Requires** MongoDB in replica set mode (enforced by the eagle-api Helm chart's
`mongodb-deployment.yaml`).

### Shared Config (`src/config.js` in eagle-typesense)

`buildMongoUri()` is the single source of truth for constructing the MongoDB connection
string. Both `full-sync.js` and `index.js` import from this module.

| Environment Variable | Default | Description |
|----------------------|---------|-------------|
| `MONGODB_USERNAME` | — | MongoDB user |
| `MONGODB_PASSWORD` | — | MongoDB password |
| `MONGODB_DATABASE` | `epic` | Database name |
| `MONGODB_HOST` | `localhost` | Hostname |
| `MONGODB_PORT` | `27017` | Port |
| `MONGODB_AUTHSOURCE` | `admin` | Auth source database |
| `MONGODB_DIRECT` | — | Set `true` for `directConnection` (port-forward) |

## Document Transform (`src/transform.js` in eagle-typesense)

### Project transform (`transformProject`)

`transformProject(doc, listLookup)` converts a MongoDB `Project` document to a flat Typesense record.
Key transformations:

- Reads from the legislation-year sub-object (`doc.legislation_2018` or `doc.legislation_2002`)
- `centroid` extracted via `parseCentroid(c)` — validates BC-bounds coordinates
- ObjectId refs (e.g. `currentPhaseName`, `eacDecision`) resolved to display names via `listLookup`
- Dates stored as Unix timestamps (int64) for numeric range filtering

### Document transform (`transformDocument`)

`transformDocument(doc, listLookup, projectLookup)` converts a MongoDB `Document` record:

- ObjectId refs (`type`, `milestone`, `documentAuthorType`, `projectPhase`) resolved to display names via `listLookup`
- `legislation` (int32) stored as integer year (2002, 2018, etc.) for faceting
- `project` ObjectId resolved to `projectName` via `projectLookup`
- Unresolvable ObjectId refs (deleted List items) are **suppressed** — regex `/^[0-9a-f]{24}$/i` detects orphaned IDs and returns `undefined` instead of indexing raw hex strings

### DocumentChunk transform (`transformDocumentChunk`)

`transformDocumentChunk(doc)` converts a MongoDB `DocumentChunk` record. Minimal transform — most fields already denormalized during extraction:

- `id` built as `${documentId}_chunk_${chunkIndex}_p${pageNumber}` — deterministic for upsert
- `documentId` and `projectId` stored as hex strings (not ObjectIds) for Typesense faceting
- `datePosted` converted to Unix seconds if present
- `allowed_roles` set from `doc.read` via `extractRoles()` (defaults to `['sysadmin']` — fail-closed)
- Returns `null` if `documentId` or `content` is missing (skip record)

For extraction details, see [[Document Content Search]].

### List Lookup (`buildListLookup`)

```javascript
const listLookup = await buildListLookup(db);
// → Map<string, string>  (ObjectId hex → display name)
// Built from all List + Organization documents in the epic collection
```

Both transforms accept `listLookup` as a parameter. The change-stream listener rebuilds it whenever a `List` or `Organization` document changes.

**Safety guard**: `full-sync.js` aborts if `listLookup.size < MIN_LOOKUP_SIZE` (currently 50). This prevents overwriting good data with raw IDs if MongoDB connectivity is degraded.

### Project Lookup (`buildProjectLookup`)

```javascript
const projectLookup = await buildProjectLookup(db);
// → Map<string, string>  (project ObjectId hex → project name)
// Used only by transformDocument to populate projectName
```

`parseCentroid(c)` is a named function (extracted from an IIFE in the original)
for testability:

```javascript
function parseCentroid(c) {
  if (!Array.isArray(c) || c.length < 2) return {};
  const lng = parseFloat(c[0]);
  const lat = parseFloat(c[1]);
  if (isNaN(lng) || isNaN(lat) || lat < 48 || lat > 60 || lng < -139 || lng > -114) return {};
  return { centroid: [lng, lat] };
}
```

## Access Control

Typesense holds **all non-deleted documents** regardless of publication status. Access control is enforced at query time via server-side role filter injection in `typesenseProxy.js` — the browser never receives any Typesense API key.

### `allowed_roles` Field

Every document in every collection carries an `allowed_roles: string[]` facet field. It is populated from `doc.read` by `extractRoles()` in `transform.js`:

```javascript
function extractRoles(doc) {
  if (Array.isArray(doc.read) && doc.read.length > 0) return doc.read;
  return ['sysadmin']; // fail-closed — docs without read array are admin-only
}
```

| `doc.read` value | `allowed_roles` result |
|------------------|------------------------|
| `['public']` | `['public']` |
| `['sysadmin', 'admin', 'staff', 'public']` | `['sysadmin', 'admin', 'staff', 'public']` |
| absent / empty | `['sysadmin']` (fail-closed) |
| `['sysadmin', 'staff']` (unpublished) | `['sysadmin', 'staff']` |

> **Important**: The default was changed from `['public']` to `['sysadmin']` as a security fix. Documents without a `read` array (legacy data, migration bugs) are now invisible to public users. Run a full-sync after deploying this change.

### Server-Side Proxy (`typesenseProxy.js`)

All search queries route through eagle-api. The browser talks to `/api/public/typesense/*` (no JWT) or `/api/typesense/*` (JWT for staff). The proxy:

1. **Extracts roles** from the JWT (`realm_access.roles`) or defaults to `['public']` for unauthenticated requests
2. **Builds a role filter**: `allowed_roles:=[public]` (or `allowed_roles:=[public,staff,sysadmin]` for authenticated users)
3. **Sanitizes client filter_by** — strips `allowed_roles` and any unknown filter keys
4. **Prepends role filter** to the sanitized client filter
5. **Forwards to Typesense** using the search-only key (server-side only)
6. **Strips `allowed_roles`** from every hit document in the response

```mermaid
sequenceDiagram
    participant Browser as eagle-public (browser)
    participant Proxy as eagle-api (typesenseProxy)
    participant TS as Typesense

    Browser->>Proxy: GET /api/public/typesense/collections/projects/documents/search?q=mine
    note right of Proxy: No JWT → roles = ['public']
    Proxy->>Proxy: Build filter: allowed_roles:=[public]
    Proxy->>Proxy: Sanitize client filter_by, prepend role filter
    Proxy->>TS: GET /collections/projects/documents/search?q=mine&filter_by=allowed_roles:=[public]
    note right of TS: X-TYPESENSE-API-KEY header<br/>(search-only key, server-side only)
    TS-->>Proxy: results (includes allowed_roles in docs)
    Proxy->>Proxy: Strip allowed_roles from every hit
    Proxy-->>Browser: clean results (no allowed_roles, no key)
```

### Proxy Endpoints

| Method | Path | Auth | Handler |
|--------|------|------|---------|
| GET | `/api/public/typesense/health` | None | `publicHealth` |
| GET | `/api/public/typesense/collections/{collection}/documents/search` | None | `publicCollectionSearch` |
| GET | `/api/typesense/collections/{collection}/documents/search` | JWT | `protectedCollectionSearch` |
| POST | `/api/public/typesense/multi_search` | None | `publicMultiSearch` |
| POST | `/api/typesense/multi_search` | JWT | `protectedMultiSearch` |

### Filter Sanitization

Client-supplied `filter_by` is validated against an allowlist:

```javascript
const ALLOWED_FILTER_KEYS = new Set([
  'milestone', 'type', 'documentAuthorType', 'projectPhase', 'legislation',
  'documentSource', 'region', 'status', 'currentPhaseName', 'eacDecision',
  'sector', 'projectId', 'documentId', 'datePostedStart', 'datePostedEnd',
  'active', 'isFeatured', 'pinned', 'complianceAndEnforcement',
]);

const FORBIDDEN_FILTER_KEYS = new Set(['allowed_roles']);
```

Unknown keys are dropped with a warning log. `allowed_roles` from client is always stripped — the server-injected role filter is the only source of truth.

### filter_by Exact Match Operators

Typesense supports two filter operators for string fields:

| Operator | Syntax | Behavior |
|----------|--------|----------|
| `:` (non-exact) | `field:value` | Word-level partial match, ignores token position. `projectId:abc` matches any document whose `projectId` field **contains** the token `abc`. |
| `:=` (exact) | `field:=value` | Full value verbatim match. `projectId:=abc123` matches only `abc123` exactly. |

**Rule**: Always use `:=` for ID fields, booleans, and any field where partial match would produce false positives:

```
# ✅ Correct — exact match on IDs and booleans
projectId:=5f8b1a2c3d4e5f6a7b8c9d0e
isFeatured:=true
active:=true

# ❌ Wrong — bare : does word-level partial match
projectId:5f8b1a2c3d4e5f6a7b8c9d0e    ← may match other IDs sharing tokens
isFeatured:true                        ← works but slower (token position check)
```

The `typesense-instantsearch-adapter` uses `:=` by default for facet filters generated by widgets. Manual `filter_by` strings (in `additionalSearchParameters` or `searchCollection` params) must use `:=` explicitly.

### Why Server-Side Proxy (Not Scoped Keys)?

The previous approach sent a scoped API key to the browser. While Typesense enforces scoped key filters cryptographically, the proxy approach is strictly better:

- **No key in the browser** — zero attack surface for key extraction or replay
- **Server-side filter injection** — impossible for client to bypass role filtering
- **Simpler client code** — no key management, no expiry handling, no fallback paths
- **Single enforcement point** — all security logic in one controller
- **`allowed_roles` stripped** — response never reveals permission metadata

### Key Endpoint (Deprecated)

The `/api/public/search/key` endpoint still exists but is no longer used by eagle-public. It may be removed in a future release. The static `TYPESENSE_SEARCH_KEY` is no longer served via `/api/config` to the browser.

## Helm Deployment

Typesense is deployed from the standalone [eagle-typesense](https://github.com/digitalspace/eagle-typesense) repository. It runs in the same OpenShift namespace as eagle-api.

**Repository**: [digitalspace/eagle-typesense](https://github.com/digitalspace/eagle-typesense)

```bash
# Deploy / upgrade Typesense (from eagle-typesense repo)
helm upgrade --install typesense ./helm \
  -f ./helm/values-{env}.yaml

# Deploy eagle-api with Typesense env vars
helm upgrade --install eagle-api ./helm/eagle-api \
  -f ./helm/eagle-api/values-{env}.yaml \
  --set secrets.typesenseApiKey=<admin-key> \
  --set secrets.typesenseSearchKey=<search-only-key>
```

The `typesense-sync` CronJob and Deployment are part of the eagle-typesense Helm chart.
eagle-api only contains the search proxy (`typesenseProxy.js`) that forwards browser queries.

### Required OpenShift Secret

The `typesense-api-key` secret must contain both keys:

```bash
oc create secret generic typesense-api-key \
  --from-literal=TYPESENSE_API_KEY=<admin-key> \
  --from-literal=TYPESENSE_SEARCH_KEY=<search-only-key> \
  -n 6cdc9e-{env}
```

`TYPESENSE_API_KEY` — admin key used by `typesense-sync` for write operations.
`TYPESENSE_SEARCH_KEY` — search-only key used by `typesenseProxy.js` to forward queries. **Never exposed to the browser.**

## Key Provisioning

Two keys are required per environment:

| Key | Purpose | Where it lives |
|-----|---------|----------------|
| `TYPESENSE_API_KEY` | Admin — typesense-sync write ops | `typesense-api-key` secret, Typesense keystore (auto, built-in) |
| `TYPESENSE_SEARCH_KEY` | Search-only — used by `typesenseProxy.js` to forward queries | `typesense-api-key` secret, Typesense keystore (**must be registered**) |

### Why `TYPESENSE_SEARCH_KEY` Must Be in the Typesense Keystore

`typesenseProxy.js` sends `TYPESENSE_SEARCH_KEY` in the `X-TYPESENSE-API-KEY` header when forwarding queries. Typesense validates this key against its keystore. If the key is not registered, every proxied query returns `401 Unauthorized`.

### Automated Key Registration (Helm Init Job)

`helm/typesense/templates/search-key-init-job.yaml` is a Helm post-install/post-upgrade hook Job that registers `TYPESENSE_SEARCH_KEY` in Typesense automatically on every deploy.

- **Idempotent**: checks `value_prefix` before registering — skips if prefix already matches
- **Retries 3 min**: handles Typesense cold-start delays
- Runs as part of the `Deploy Typesense` GitHub Actions workflow

Enable per environment in `helm/typesense/values-{env}.yaml`:

```yaml
searchKeyInit:
  enabled: true
  image:
    tag: dev   # or test / prod
```

### Manual Key Rotation

If the search key is compromised or needs rotation:

```bash
# 1. Generate new key
NEW_KEY=$(openssl rand -hex 16)

# 2. Delete old key from Typesense keystore (get id from list first)
curl -s https://<env-host>/api/typesense/keys \
  -H "X-TYPESENSE-API-KEY: $TYPESENSE_API_KEY" | python3 -c "
import sys,json
for k in json.load(sys.stdin)['keys']:
    print(k['id'], k.get('description',''), k.get('value_prefix',''))
"
curl -s -X DELETE "https://<env-host>/api/typesense/keys/<id>" \
  -H "X-TYPESENSE-API-KEY: $TYPESENSE_API_KEY"

# 3. Register new key in Typesense keystore
curl -s -X POST "https://<env-host>/api/typesense/keys" \
  -H "X-TYPESENSE-API-KEY: $TYPESENSE_API_KEY" \
  -H "Content-Type: application/json" \
  -d "{\"description\":\"Search-only key for typesenseProxy\",\"actions\":[\"documents:search\"],\"collections\":[\"*\"],\"value\":\"$NEW_KEY\"}"

# 4. Patch OpenShift secret
oc patch secret typesense-api-key -n 6cdc9e-<env> --type=json \
  -p="[{\"op\":\"replace\",\"path\":\"/data/TYPESENSE_SEARCH_KEY\",\"value\":\"$(echo -n $NEW_KEY | base64 -w0)\"}]"

# 5. Restart eagle-api (picks up new secret)
oc rollout restart deploy/eagle-api -n 6cdc9e-<env>

# 6. Update GitHub secret
gh secret set TYPESENSE_SEARCH_KEY --repo bcgov/eagle-api --body "$NEW_KEY"
```

### Two-Place Requirement

Every time `TYPESENSE_SEARCH_KEY` changes, update **both** locations or proxy queries fail:

1. **Typesense keystore** — registered via API (the Helm init job handles this on redeploy)
2. **OpenShift secret** `typesense-api-key` → eagle-api reads `TYPESENSE_SEARCH_KEY` for proxy forwarding

> **Note**: The browser no longer receives any Typesense key. The rproxy configmap and eagle-public env.js do not contain `TYPESENSE_SEARCH_KEY`.

### Validate Key is Registered

```bash
ADMIN_KEY=<typesense-api-key>
ENV_HOST=eagle-dev.apps.silver.devops.gov.bc.ca  # or test / projects.eao.gov.bc.ca

# List registered keys (via oc port-forward or internal access)
oc port-forward svc/typesense-typesense 8108:8108 -n 6cdc9e-dev
curl -s "http://localhost:8108/keys" -H "X-TYPESENSE-API-KEY: $ADMIN_KEY" | \
  python3 -c "import sys,json; [print(k['id'], k.get('value_prefix',''), k.get('description','')) for k in json.load(sys.stdin)['keys']]"

# Test search via proxy (no key needed)
curl -s "https://$ENV_HOST/api/public/typesense/health"
curl -s "https://$ENV_HOST/api/public/typesense/collections/projects/documents/search?q=*&query_by=name" | \
  python3 -c "import sys,json; print('found:', json.load(sys.stdin).get('found'))"
```

## eagle-public Integration

### Health Check

`SearchWrapperComponent` (`/search` route) calls `TypesenseService.checkHealth()` on init, which hits `/api/public/typesense/health`. Result is cached so only one health check fires per page session. There is no MongoDB fallback — Typesense is the sole search engine in eagle-public.

### SearchWrapperComponent — Tab Routing

`SearchWrapperComponent` is the single entry point for `/search`. It reads `?tab=` from the URL and routes to:

- **`tab=content`** → `UnifiedSearchComponent` (PDF content search, card layout, currently hidden)
- **Any other tab** (projects, documents, updates, notifications) → `SearchTableComponent` (paginated table with facets/sorting)

The `isContentTab` signal reacts to `ActivatedRoute.queryParams` changes via `takeUntilDestroyed`.

### SearchTableComponent — Table Search

`SearchTableComponent` renders projects, documents, updates, and notifications in a traditional paginated table with:

- Tab switching (each tab = one Typesense collection)
- Keyword search with debounce
- Sidebar with refinement list facets + date range filters
- Column sorting (maps URL sort params to Typesense `sort_by`)
- URL-synced pagination, filters, and keywords

Table column definitions, sort mappings, and filter lists are centralized in `search-collections.ts` (`SEARCH_TABLE_DEFS`).

### Legacy URL Redirects

`legacy-redirect.guard.ts` handles graceful migration from old routes:

| Old Path | New Path |
|----------|----------|
| `/projects-list` | `/search?tab=projects` |
| `/project-notifications` | `/search?tab=notifications` |
| `/news` | `/search?tab=updates` |
| `?pageNum=N` | `?currentPage=N` |
| `?q=term` | `?keywords=term` |

Query params are preserved and remapped during redirect.

### TypesenseService — Shared Client + Cache

`TypesenseService` (`src/app/services/typesense.service.ts`) is a singleton (`providedIn: 'root'`) that:

1. **Proxies all queries through eagle-api** — `apiKey: 'proxy'` + adapter pointed at `/api/public/typesense`
2. **No API key in the browser** — the `'proxy'` string is a dummy; eagle-api uses its own server-side key
3. **Caches the search adapter** — prevents cold-start per navigation
4. **Stores the last search results** per index alias for stale-while-revalidate
5. **Stores the last facet items** per `(index, attribute)` pair
6. **Provides direct REST methods** for data fetching outside of InstantSearch widgets

```typescript
// Retrieve stale hits on remount (shown instantly before fresh search arrives)
const staleHits = this.typesense.getLastHits('documents');
this.hits.set(staleHits);

// After fresh search: update cache
this.typesense.setLastHits('documents', newHits);

// Facets
const cached = this.typesense.getLastFacets('documents', 'type');
// After refinement list fires:
this.typesense.setLastFacets('documents', 'type', items);
```

### TypesenseService REST Methods

In addition to the InstantSearch adapter (used for the unified search and document search
widgets), `TypesenseService` exposes direct REST methods for data that doesn't need faceting
or pagination widgets. These use Angular's `HttpClient` via a private `searchCollection()`
helper rather than the `typesense-instantsearch-adapter`.

| Method | Collection | Used by | Notes |
|--------|-----------|---------|-------|
| `getTopActivities(n)` | `activities` | `HomeComponent` | Home page recent activities |
| `getAllProjects()` | `projects` | `ProjectsComponent` | Full project list for map; paginates at 250/page |
| `getFeaturedDocumentsCards(projId)` | `documents` | `ProjectComponent` | Featured docs sidebar |
| `getProjectActivities(projId, page, size, sort, kw)` | `activities` | `ProjectActivitesComponent` | Activities tab with keyword search |
| `getProjectSuggestions(query)` | `projects` | `ProjlistFiltersComponent` | Autocomplete dropdown on map filter |
| `searchCollection(collection, params)` | any | `ProjectComponent`, `SearchTableComponent` | Generic REST search — public method |

**When to use REST methods vs InstantSearch**:
- **REST methods**: Fetching data that renders as a table or list with no faceting widgets (e.g. project activities, featured docs, home page feed, tab visibility count checks with `per_page=0`)
- **InstantSearch adapter**: Faceted search with refinement lists, pagination widgets, and highlight rendering (document table, unified search)

**`searchCollection` public helper**:

```typescript
// Generic Typesense search via eagle-api proxy — no key needed
searchCollection(collection: string, params: Record<string, string>): Observable<any> {
  return this.http.get<any>(
    `${this.proxyBase}/collections/${collection}/documents/search`,
    { params }
  );
}
```

**Tab visibility count queries** (`ProjectComponent.initTabLinks`): The project page checks optional tab visibility using `searchCollection` with `per_page=0` — only the `found` count is returned. This avoids competing with the document-table `multi_search` for proxy connections.

**Date fields**: Typesense stores dates as Unix seconds (int64). multiply by 1000 before
passing to Angular's `DatePipe` or `new Date()`.

### Project Name Autocomplete

`getProjectSuggestions(query)` drives the autocomplete dropdown on the map/list filter
input. It fetches up to 250 matching project IDs for accurate marker filtering, but
the dropdown shows the top 5. The matched IDs are stored in `FilterStateService` via
`updateSuggestionIds()` so `ProjectFilterService` can filter map markers using
Typesense's fuzzy match rather than a simple substring comparison.

```typescript
// ProjlistFiltersComponent
this.search$.pipe(
  debounceTime(120),
  distinctUntilChanged(),
  switchMap(q => this.typesenseService.getProjectSuggestions(q).pipe(catchError(() => of([])))),
).subscribe(results => {
  this.suggestions.set(results);
  this.filterState.updateSuggestionIds(results.map(r => r.id));
});
```

`FilterStateService.typesenseSuggestionIdsFilter()` returns:
- `null` — no active text search (substring fallback in use)
- `string[]` — Typesense results; `ProjectFilterService` checks `ids.includes(project._id)`

### Config-Driven Facet Pattern

Both document and project search use a `FACET_DEFS` array to drive all facet panels without duplication:

```typescript
interface FacetDef {
  attribute: string;   // Typesense field name
  heading: string;     // Sidebar panel heading
  listType: string;    // MongoDB List._schemaName type for legislation grouping
  sorter: (a: DisplayItem, b: DisplayItem) => number;
}

const FACET_DEFS: FacetDef[] = [
  { attribute: 'type',               heading: 'Type',          listType: 'doctype',      sorter: sortByName },
  { attribute: 'milestone',          heading: 'Milestone',     listType: 'label',        sorter: sortByName },
  { attribute: 'documentAuthorType', heading: 'Author Type',   listType: 'author',       sorter: sortByName },
  { attribute: 'projectPhase',       heading: 'Project Phase', listType: 'projectPhase', sorter: sortByPhaseOrder },
];
```

Each `FacetDef` drives:
- A `WritableSignal<DisplayItem[]>` for items
- A `WritableSignal<Map<string, number>>` for legislation year lookups
- A `Signal<LegislationGroup[]>` computed that calls `groupByLegislation(..., f.sorter)`
- A `connectRefinementList` widget registration
- A single `@for (facet of facetDefs; ...)` loop in the template

### Legislation Year Grouping

Facet options are grouped by the `legislation` field on the corresponding MongoDB List item:

```
2002 Act Terms
  ├── Application Review
  ├── Evaluation
  └── ...
2018 Act Terms
  ├── Application Development and Review
  └── ...
(ungrouped — year 0 or unresolved)
```

`groupByLegislation(items, lookup, sorter)` buckets items by year using a `Map<string, number>` lookup built from `configService.lists`. Groups render in `LEG_ORDER = [2002, 2018, 1996]` order.

### Project Phase Sort Order

`sortByPhaseOrder` sorts phases by canonical `PHASE_ORDER` (2002 Act phases first, then 2018), matching the mongo list `listOrder` field. Unknown phases fall back to alphabetical at the end. The same `PHASE_ORDER` array is defined in both `TypesenseProjectSearchComponent` and `TypesenseDocumentSearchComponent`.

### Stale-While-Revalidate in Refinement Lists

When `connectRefinementList` fires with an empty `items` array on initial mount (before the first search response), skip the update if the master map already has cached data:

```typescript
connectRefinementList(renderOptions => {
  this.refineFns[f.attribute] = renderOptions.refine;
  if (renderOptions.items.length === 0 && this.facetMasters[f.attribute].size > 0) return;
  this.zone.run(() => {
    this.facetItems[f.attribute].set(mergeItems(this.facetMasters[f.attribute], renderOptions.items, f.sorter));
    this.typesense.setLastFacets(INDEX_NAME, f.attribute, renderOptions.items);
  });
})({ attribute: f.attribute, operator: 'or', limit: 100 })
```

## Configuration

| Variable | Set In | Description |
|----------|--------|-------------|
| `TYPESENSE_API_KEY` | eagle-api env (secret) | Admin API key — typesense-sync write operations only. Never exposed to browser. |
| `TYPESENSE_SEARCH_KEY` | eagle-api env (secret) | Search-only key — used by `typesenseProxy.js` to forward queries. Never exposed to browser. |
| `TYPESENSE_HOST` | eagle-api env | Internal Kubernetes hostname for typesense-sync and proxy |
| `TYPESENSE_PORT` | eagle-api env | Internal port (default `8108`) |

## Local Development

For local development, eagle-public routes all search queries through eagle-api via the Angular dev proxy (`proxy.conf.js` forwards `/api` to the target). No Typesense port-forward is needed on the frontend side.

eagle-api needs `TYPESENSE_HOST` and `TYPESENSE_SEARCH_KEY` to proxy queries to Typesense:

```bash
# Option 1: Point eagle-api at the dev cluster (set env vars)
export TYPESENSE_HOST=localhost
export TYPESENSE_PORT=8108
oc port-forward svc/typesense-typesense 8108:8108 -n 6cdc9e-dev

# Option 2: Point eagle-public at a deployed env (no local eagle-api needed)
# In src/env.js:
#   window.__env.configEndpoint = true;
#   window.__env.API_LOCATION = 'https://eagle-dev.apps.silver.devops.gov.bc.ca';
```

No `TYPESENSE_SEARCH_KEY` or `TYPESENSE_SEARCH_HOST` is needed in eagle-public's `env.js` — the browser never uses any key.

## Troubleshooting

### Proxy returns 503

`TYPESENSE_SEARCH_KEY` not configured as env var on eagle-api, or Typesense pod is down.

```bash
# Check env var
oc exec deploy/eagle-api -n 6cdc9e-{env} -- env | grep TYPESENSE_SEARCH_KEY

# Check Typesense pod
oc get pods -l app=typesense -n 6cdc9e-{env}
```

### Facet items show raw ObjectIds (e.g. `5e1678b5671c58bddc5cdb57`)

The indexed document has a `type/milestone/projectPhase/documentAuthorType` value pointing to a deleted List item (orphaned reference). The `resolve()` function in `transform.js` suppresses any 24-character hex string not found in `listLookup` — raw IDs indicate the lookup was stale or the document was indexed before the fix.

To repair:
1. Verify `listLookup` is healthy: check `List lookup loaded: N entries` in the full-sync log — should be ≥ 50
2. Re-index the affected documents or run a full sync

### Filter facets blank on back-navigation

`TypesenseService.lastFacetsCache` is populated per navigation. If blank, the
proxy health check may have timed out. Check eagle-api and Typesense pods are running.

### Public search returns unpublished/staff-only documents

Server-side role filter injection may have failed. Check:

1. `typesenseProxy.js` is loaded — `oc logs deploy/eagle-api -n 6cdc9e-{env} | grep TypesenseProxy`
2. `TYPESENSE_SEARCH_KEY` env var exists on eagle-api pod
3. `allowed_roles` field is populated on documents — run a full sync if documents were indexed before the `extractRoles` fix
4. Verify `extractRoles()` defaults to `['sysadmin']` (not `['public']`) — documents without `read` array should be invisible to public

### Unpublished project appears in search results

**Root cause**: The `projects` collection stores **all** non-deleted projects. `allowed_roles` correctly limits access, but Activities and Documents for an unpublished project can still surface the project name via `projectName` field — leaking the project's existence to public search.

**Fix** (`transform.js` @ `61d3cd7`): `constrainToProject(doc, projectLookup)` is called in `transformDocument` and `transformDocumentChunk`. It sets `allowed_roles` to the intersection of the document's own roles and the parent project's roles. If the project is unpublished (roles do not include `public`), the document is also hidden from public search regardless of its own `read` array.

```javascript
// transform.js — constrainToProject enforces parent project visibility
function constrainToProject(doc, projectLookup) {
  const project = projectLookup.get(doc.project?.toString());
  if (!project) return;                    // no project ref — leave roles as-is
  const projectRoles = new Set(project.read ?? []);
  doc.read = (doc.read ?? []).filter(r => projectRoles.has(r));
}
```

After deploying this fix, **run a full re-index** so existing indexed documents pick up the updated roles.

Verify the fix:

```bash
# Search for the unpublished project by name — should return 0 via public endpoint
curl "https://eagle-{env}.apps.silver.devops.gov.bc.ca/api/public/typesense/collections/projects/documents/search\
?q=<project-name>&query_by=name&per_page=5&filter_by=isPublished:true" | python3 -c \
  "import sys,json; print('found:', json.load(sys.stdin).get('found'))"

curl "https://eagle-{env}.apps.silver.devops.gov.bc.ca/api/public/typesense/collections/activities/documents/search\
?q=<project-name>&query_by=projectName&per_page=5" | python3 -c \
  "import sys,json; print('found:', json.load(sys.stdin).get('found'))"
```

### Scoped key returns 401 on search (deprecated path)

If still using the old scoped key endpoint: parent key not registered in Typesense keystore. Migrate to the server-side proxy — the `/api/public/search/key` endpoint is deprecated.

### Proxy returns 500 on search

`TYPESENSE_SEARCH_KEY` env var missing from eagle-api pod. Add to `typesense-api-key` secret and redeploy.

### Change stream not receiving updates

The change stream requires a MongoDB replica set. Verify the replica set is initialized:

```bash
oc exec deploy/eagle-api -n 6cdc9e-{env} -- mongo --eval "rs.status()"
```

### Typesense crash loop on startup (orphan collections)

**Symptom**: Typesense pod repeatedly killed during startup, never reaches `1/1 Ready`. Startup probe (or liveness probe) kills the pod before it finishes loading.

**Root cause**: Each failed full-sync leaves a timestamped orphaned collection (e.g. `document_chunks_20260508020142`) because the alias swap is not reached. These collections are never dropped. On restart, Typesense loads all collections in memory — with many orphans this takes 10+ minutes, exceeding the startup probe budget. The `document_chunks` collection is especially large (357K+ documents on test).

**Fix in code** (`full-sync.js` @ `dc41c34`): `purgeOrphanCollections()` runs at the start of each schema sync and deletes any timestamped collections for that alias prefix that are not the current live or new collection. This prevents future accumulation.

**Emergency cleanup** (if orphans already accumulated):

```bash
# 1. Extend startup probe to 20 min so Typesense can load without being killed
oc patch deployment/typesense-typesense -n 6cdc9e-{env} --type=json \
  -p='[{"op":"replace","path":"/spec/template/spec/containers/0/startupProbe/failureThreshold","value":120}]'

# 2. Wait for pod to become ready (may take 10–15 min with many orphans)
oc wait --for=condition=available deployment/typesense-typesense -n 6cdc9e-{env} --timeout=1200s

# 3. Once ready, delete orphan collections via port-forward
TSKEY=$(oc get secret typesense-api-key -n 6cdc9e-{env} -o jsonpath='{.data.TYPESENSE_API_KEY}' | base64 -d)
oc port-forward deploy/typesense-typesense 19108:8108 -n 6cdc9e-{env} &
sleep 4

# List collections — orphans are timestamped copies of alias names
curl -s "http://localhost:19108/collections" -H "X-TYPESENSE-API-KEY: $TSKEY" | \
  python3 -c "import sys,json; [print(c['name']) for c in json.load(sys.stdin)]"

# Delete each orphan (alias-name_YYYYMMDDHHMMSS pattern, NOT the live alias target)
curl -X DELETE "http://localhost:19108/collections/document_chunks_20260508020142" \
  -H "X-TYPESENSE-API-KEY: $TSKEY"
```

**Nuclear option** — if Typesense cannot start at all (Raft snapshot too old, or probe keeps killing before load finishes):

> **Warning:** This permanently deletes the Typesense Raft log and snapshot. All indexed data is lost. A full re-index from MongoDB is required afterward.

```bash
# 1. Scale down Typesense
oc scale deployment/typesense-typesense -n 6cdc9e-{env} --replicas=0
oc wait --for=delete pod -n 6cdc9e-{env} -l app.kubernetes.io/name=typesense --timeout=60s

# 2. Mount PVC and delete Raft state
PVC=$(oc get pvc -n 6cdc9e-{env} | grep typesense | awk '{print $1}')
cat <<EOF | oc create -n 6cdc9e-{env} -f -
apiVersion: v1
kind: Pod
metadata:
  name: ts-raft-cleanup
spec:
  restartPolicy: Never
  containers:
  - name: cleanup
    image: busybox:1.36
    command: ["sh", "-c", "rm -rf /data/state/log/* /data/state/snapshot/* && echo done"]
    volumeMounts:
    - name: data
      mountPath: /data
  volumes:
  - name: data
    persistentVolumeClaim:
      claimName: ${PVC}
EOF
oc wait pod/ts-raft-cleanup -n 6cdc9e-{env} --for=condition=Ready --timeout=60s
oc logs ts-raft-cleanup -n 6cdc9e-{env}
oc delete pod ts-raft-cleanup -n 6cdc9e-{env} --grace-period=0

# 3. Scale Typesense back up
oc scale deployment/typesense-typesense -n 6cdc9e-{env} --replicas=1

# 4. Run full re-index (no collections exist after Raft wipe)
oc create job typesense-reindex-clean --from=cronjob/typesense-typesense-reindex -n 6cdc9e-{env}
oc logs -f job/typesense-reindex-clean -n 6cdc9e-{env}
```

### OOM on DocumentChunk full sync

**Symptom**: Reindex job crashes with `JavaScript heap out of memory` after indexing ~200K+ DocumentChunks.

**Root cause**: Default Typesense import batch (500 docs) × average chunk content size (~3.4 KB) = ~1.7 MB per batch plus JSONL buffer overhead, exceeding the 256 MB Node.js default heap.

**Fix in code** (`full-sync.js` @ `dc41c34`):
- `BATCH_SIZES.DocumentChunk = 100` — smaller batches reduce peak heap
- `NODE_OPTIONS=--max-old-space-size=512` — raises heap to 512 MB (set in `sync-cronjob.yaml`)
- `cursor.batchSize(batchSize)` — MongoDB driver fetches in matching chunks (reduces driver-side buffering)
- `setImmediate` yield between batches — allows V8 GC to run between imports

**Data scale reference** (test environment):
- Documents: ~56,500
- DocumentChunks: ~357,665 (~6.3 chunks/doc average)
- Prod: 0 chunks (content-extract has not run on prod)

### Startup probe too short for large environments

With `document_chunks` fully indexed, Typesense startup takes roughly:
- 4 aliased collections (no chunks): **< 30 seconds**
- 4 aliased collections + 357K chunks (new snapshot): **< 30 seconds** (snapshot loads fast)
- No snapshot (Raft log replay of 357K chunk imports): **10–15 minutes**

`values.yaml` sets `startupProbe.failureThreshold: 120` (120 × 10s = 20 min) to handle the worst case (fresh pod with no snapshot, or snapshot predating the chunk collection). Once Typesense auto-snapshots (default: 1 hour interval), future restarts are fast.

### Force a Typesense snapshot (compact Raft log)

After a large re-index, the Raft log contains all import entries. Force a snapshot immediately so the next restart loads the snapshot instead of replaying the log:

```bash
TSKEY=$(oc get secret typesense-api-key -n 6cdc9e-{env} -o jsonpath='{.data.TYPESENSE_API_KEY}' | base64 -d)
oc port-forward deploy/typesense-typesense 19108:8108 -n 6cdc9e-{env} &
sleep 4
# Note: snapshot_path must be writable inside the container; /tmp works
curl -X POST "http://localhost:19108/operations/snapshot?snapshot_path=/tmp/ts-snap" \
  -H "X-TYPESENSE-API-KEY: $TSKEY"
```

Typesense also auto-snapshots every 3600 seconds by default. Verify a snapshot exists:

```bash
oc exec -n 6cdc9e-{env} deploy/typesense-typesense -- ls /data/state/snapshot/
# Should show: snapshot_NNNNN
# If empty: no snapshot yet; startup will replay Raft log (slow)
```

### Force a full re-index

```bash
# Trigger the CronJob manually
oc create job typesense-fullsync-manual \
  --from=cronjob/typesense-typesense-reindex \
  -n 6cdc9e-{env}

# Watch progress
oc logs -f job/typesense-fullsync-manual -n 6cdc9e-{env}
```

---

## Search Popularity Ranking

Search results can be ranked by a 30-day rolling popularity score derived from
real user interactions tracked via penguin-analytics. This keeps stale or
historic documents from permanently outranking newer content.

### How It Works

```mermaid
flowchart LR
    Browser["eagle-public\nbrowser"] -- "Search Result Clicked\nSearch Download Clicked" --> Penguin["penguin-analytics\nTimescaleDB"]
    Penguin -- "nightly SQL query\n(30-day window)" --> Script["popularity-sync.js\n3 AM CronJob"]
    Script -- "PATCH popularity field\naction: update" --> Typesense["Typesense\nprojects / documents"]
    Typesense -- "sort_by: popularity:desc" --> Browser
```

1. **eagle-public** sends `Search Result Clicked` and `Search Download Clicked` events to penguin-analytics via the existing getanalytics.io pipeline.
2. `popularity-sync.js` runs nightly at **3 AM** (one hour after the full re-index at 2 AM).
3. It queries penguin for the past 30 days of events and computes a weighted score per document/project.
4. It batch-patches the live Typesense collections using `action: update` — only the `popularity` field is changed; all other fields remain untouched.

### Scoring Weights

| Event | Weight | Rationale |
|-------|--------|-----------|
| `Search Download Clicked` | **3** | Strong intent — user committed to downloading |
| `Search Result Clicked` (project or document) | **1** | Mild interest |

Scores are the **sum** of weighted events over the 30-day window.  A document
downloaded 10 times and clicked 5 times gets `popularity = 35`.

### Using Popularity in Sort

Add `popularity:desc` to the `sort_by` parameter in a Typesense search request to rank popular results higher:

```js
// In TypesenseService or the search widget params
sort_by: 'popularity:desc,_text_match:desc,updatedDate:desc'
```

The field is `int32, optional` — documents with no popularity data sort to the
bottom (treated as `null < 0`), so new content is not penalised.

### Deployment

**Prerequisites:**
- penguin-analytics must be deployed in the same OpenShift namespace (or accessible via NetworkPolicy)
- A `penguin-analytics-db` secret must exist with the DB credentials

```bash
# Create the secret (per environment)
oc create secret generic penguin-analytics-db \
  --from-literal=PENGUIN_DB_HOST=penguin-analytics-database \
  --from-literal=PENGUIN_DB_PORT=5432 \
  --from-literal=PENGUIN_DB_NAME=analytics \
  --from-literal=PENGUIN_DB_USER=analytics_user \
  --from-literal=PENGUIN_DB_PASSWORD=<password> \
  -n 6cdc9e-{env}
```

**Enable in Helm values:**

```yaml
# helm/typesense/values-{env}.yaml
popularity:
  enabled: true
  windowDays: 30   # Tune as needed
```

**Run manually:**

```bash
# Trigger the CronJob manually
oc create job typesense-popularity-manual \
  --from=cronjob/typesense-popularity \
  -n 6cdc9e-{env}

# Watch progress
oc logs -f job/typesense-popularity-manual -n 6cdc9e-{env}
```

Expected output:
```
Starting popularity sync: 2026-04-20T03:00:01.234Z
  Window: 30 days
Querying penguin-analytics for click scores...
  Found 142 scored documents/projects
  Projects to update: 38
  Documents to update: 104
Patching "projects"... 38 patched, 0 failed
Patching "documents"... 104 patched, 0 failed
Popularity sync complete: 2026-04-20T03:00:04.891Z
```

### Tuning

| Variable | Default | Description |
|----------|---------|-------------|
| `POPULARITY_WINDOW_DAYS` | `30` | Rolling window for score aggregation |
| `POPULARITY_BATCH_SIZE` | `100` | Documents per Typesense update request |

### Troubleshooting

**No popularity data found** — Expected on first run. Events accumulate in
penguin over time; the first meaningful scores appear after 24–48 hours of
real traffic.

**Job fails with connection error** — Verify the `penguin-analytics-db` secret
exists and the `penguin-analytics-database` service is reachable from the
`6cdc9e-{env}` namespace. Check NetworkPolicy allows egress to the penguin namespace.

**Popularity field missing after re-index** — The full re-index (2 AM) creates
a fresh collection with no popularity data. The popularity job (3 AM) repopulates
it. There is a ~1 hour window each night where scores are absent. If this matters,
reduce `reindex.schedule` to 1 AM or increase the gap.

**Force re-patch without re-indexing:**

```bash
oc create job typesense-popularity-manual \
  --from=cronjob/typesense-popularity \
  -n 6cdc9e-{env}
```
