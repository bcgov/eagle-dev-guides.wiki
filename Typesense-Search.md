# Typesense Search

Full-text project search for eagle-public powered by [Typesense](https://typesense.org/), an open-source, typo-tolerant search engine deployed alongside eagle-api on OpenShift.

## Architecture

```mermaid
flowchart TB
    subgraph eagle-api["eagle-api (OpenShift)"]
        MongoDB[("MongoDB\nepic collection")]
        FullSync["typesense-sync/full-sync.js\nNightly full rebuild"]
        ChangeStream["typesense-sync/index.js\nChange stream listener"]
        Config["typesense-sync/config.js\nShared buildMongoUri()"]
    end

    subgraph Typesense["typesense (Helm chart)"]
        TSNode["Typesense node\nPort 8108"]
    end

    subgraph eagle-public["eagle-public (browser)"]
        Wrapper["ProjectListWrapperComponent\nHealth check + fallback"]
        Search["TypesenseProjectSearchComponent\nInstantSearch UI (Algolia compat)"]
        Service["TypesenseService\nShared client + stale cache"]
    end

    MongoDB --> FullSync
    MongoDB --> ChangeStream
    FullSync --> TSNode
    ChangeStream --> TSNode
    Wrapper -->|GET /search-api/health| TSNode
    Search --> Service
    Service -->|search requests| TSNode
    Config -. used by .-> FullSync
    Config -. used by .-> ChangeStream
```

## How Records Are Kept in Sync

### Nightly Full Sync (`typesense-sync/full-sync.js`)

Runs as a Kubernetes `CronJob` in the same namespace. Rebuilds the Typesense `projects`
collection from scratch each night:

1. Creates a new collection with a timestamped alias (e.g. `projects_20260407_0200`)
2. Streams all `Project` documents from MongoDB
3. Transforms each document via `transform.js` (flattens nested fields, converts centroid)
4. Switches the `projects` alias to the new collection atomically
5. Drops the old collection

**Why full sync**: Avoids managing partial updates for schema migrations or bulk
field changes. The alias swap is zero-downtime.

### Real-Time Change Stream (`typesense-sync/index.js`)

Runs as a `Deployment` (always-on). Consumes a MongoDB replica set change stream:

- `insert` → upsert document in Typesense
- `update` / `replace` → upsert transformed document
- `delete` → remove from Typesense

**Requires** MongoDB in replica set mode (enforced by the eagle-api Helm chart's
`mongodb-deployment.yaml`).

### Shared Config (`typesense-sync/config.js`)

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

## Document Transform (`typesense-sync/transform.js`)

`transformProject(doc)` converts a MongoDB `Project` document to a flat Typesense record.
Key transformations:

- `centroid` (GeoJSON): extracted by `parseCentroid(c)` into `centroid_lat` / `centroid_lng`
- Nested arrays (e.g. `sector`, `type`) are flattened to simple string arrays for faceting
- ObjectId fields are converted to strings
- `publishDate` is stored as a Unix timestamp for numeric range filtering

`parseCentroid(c)` is a named function (extracted from an IIFE in the original)
for testability:

```javascript
function parseCentroid(c) {
  if (!c || !c.coordinates) return { centroid_lat: null, centroid_lng: null };
  if (c.type === 'Point') return { centroid_lat: c.coordinates[1], centroid_lng: c.coordinates[0] };
  // Polygon — average of all ring coordinates
  const coords = c.coordinates[0];
  const lng = coords.reduce((s, p) => s + p[0], 0) / coords.length;
  const lat = coords.reduce((s, p) => s + p[1], 0) / coords.length;
  return { centroid_lat: lat, centroid_lng: lng };
}
```

## Helm Deployment

Typesense is deployed as a separate Helm chart in `helm/typesense/`. It runs in the same
OpenShift namespace as eagle-api.

```bash
# Deploy / upgrade Typesense
helm upgrade --install typesense ./helm/typesense \
  -f ./helm/typesense/values-{env}.yaml \
  --set secrets.apiKey=<key>

# Deploy eagle-api with Typesense env vars
helm upgrade --install eagle-api ./helm/eagle-api \
  -f ./helm/eagle-api/values-{env}.yaml \
  --set secrets.typesenseApiKey=<key>
```

The `typesense-sync` CronJob and Deployment are included in the `helm/eagle-api` chart and
share the same secrets.

## eagle-public Integration

### Health Check and Fallback

`ProjectListWrapperComponent` performs a health check on mount:

```typescript
// Static cache — survives component destroy/recreate, cleared only on page reload
private static cachedResult: boolean | null = null;

constructor() {
  if (ProjectListWrapperComponent.cachedResult !== null) {
    this.useTypesense.set(ProjectListWrapperComponent.cachedResult);
    return;
  }
  this.http.get('/search-api/health').subscribe({
    next: () => {
      ProjectListWrapperComponent.cachedResult = true;
      this.useTypesense.set(true);
    },
    error: () => {
      ProjectListWrapperComponent.cachedResult = false;
      this.useTypesense.set(false);
    }
  });
}
```

If Typesense is unreachable the component renders the legacy `ProjectListComponent` instead.
The static `cachedResult` avoids re-checking on every navigation within a session.

### TypesenseService — Shared Client + Cache

`TypesenseService` (`src/app/services/typesense.service.ts`) is a singleton (`providedIn: 'root'`) 
that:

1. **Caches the Typesense HTTP connection pool** — prevents the ~3 s cold-start per navigation
2. **Stores the last search results** for stale-while-revalidate display on remount
3. **Stores the last facet items** per attribute for stale-while-revalidate filter rendering

```typescript
// Retrieve cached hits to show instantly on remount (before new search completes)
const staleHits = this.typesenseService.getLastHits('projects');
this.hits.set(staleHits);

// After search completes, update cache
this.typesenseService.setLastHits('projects', newHits);

// Facets — per attribute
const cached = this.typesenseService.getLastFacets('projects', 'type');
this.typeFacets.set(cached);
// ...after refinement list callback fires:
this.typesenseService.setLastFacets('projects', 'type', items);
```

### Stale-While-Revalidate in Refinement Lists

When `connectRefinementList` fires with an empty `items` array on initial mount (before the
first search response arrives), skip the update if the master map already has cached data — 
otherwise the cached facets are zeroed out:

```typescript
connectRefinementList(renderOptions => {
  const { items } = renderOptions;
  // Guard: skip empty initial callback if we have cached data
  if (items.length === 0 && this.masterRegion.size > 0) return;

  // Merge new items with master map (preserves counts for deselected items)
  items.forEach(item => this.masterRegion.set(item.value, item));
  // Write back to cache
  this.typesenseService.setLastFacets('projects', 'region', [...this.masterRegion.values()]);
  this.regionFacets.set([...this.masterRegion.values()]);
});
```

### Filter Loading Spinner

`TypesenseProjectSearchComponent` exposes a `filtersLoaded` signal. The filter sidebar shows
a spinner until the first real facet data arrives:

```html
@if (!filtersLoaded()) {
  <div class="d-flex justify-content-center py-3">
    <div class="spinner-border text-primary" role="status"></div>
  </div>
}
<div [class.d-none]="!filtersLoaded()">
  <!-- filter sections -->
</div>
```

`filtersLoaded` is set to `true` either from the cached facets in the constructor
(instant on back-navigation) or after the first real search response.

## Configuration

| Variable | Set In | Description |
|----------|--------|-------------|
| `TYPESENSE_SEARCH_HOST` | `/api/config` | URL/path for browser → Typesense. Use `/search-api` in production (routed through rproxy). Use `http://localhost:8108` for local dev. |
| `TYPESENSE_SEARCH_KEY` | `/api/config` | Read-only search API key (safe to expose to browser) |
| `TYPESENSE_API_KEY` | eagle-api env | Admin API key for typesense-sync writes |
| `TYPESENSE_HOST` | eagle-api env | Internal Kubernetes hostname for typesense-sync |
| `TYPESENSE_PORT` | eagle-api env | Internal port (default `8108`) |

## Local Development

Typesense does not run in the local `docker-compose.yml` — it lives only on the dev cluster.
Use `oc port-forward` to reach it locally:

```bash
# Forward dev cluster Typesense to localhost:8108
oc port-forward svc/typesense-typesense 8108:8108 -n 6cdc9e-dev

# proxy.conf.js routes /search-api → localhost:8108 (already configured)
```

**Do not** route `/search-api` through the dev cluster's rproxy — the rproxy enforces
HTTP Basic Auth on all locations, which causes a browser login dialog.

## Troubleshooting

### Typesense health check returns 401

The `/search-api` proxy target is pointed at the dev cluster rproxy instead of a direct
port-forward. Set `TYPESENSE_SEARCH_HOST` to `/search-api` in production (rproxy has no
basic auth there) or use a port-forward in local dev.

### Filter facets blank on back-navigation

`TypesenseService.lastFacetsCache` is populated per navigation. If blank, the
port-forward may have died. Restart with `oc port-forward svc/typesense-typesense 8108:8108 -n 6cdc9e-dev`.

### Change stream not receiving updates

The change stream requires a MongoDB replica set. Verify the replica set is initialized:

```bash
oc exec deploy/eagle-api -n 6cdc9e-{env} -- mongo --eval "rs.status()"
```

### Force a full re-index

```bash
# Trigger the CronJob manually
oc create job typesense-fullsync-manual \
  --from=cronjob/typesense-full-sync \
  -n 6cdc9e-{env}

# Watch progress
oc logs -f job/typesense-fullsync-manual -n 6cdc9e-{env}
```
