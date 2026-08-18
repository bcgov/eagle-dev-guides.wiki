# Local Development

This guide covers setting up a local development environment for Eagle applications.

## Prerequisites

- **Node.js 24.x** (LTS) - [Download](https://nodejs.org/)
- **Yarn** (via Corepack) - Comes with Node.js
- **Git** - [Download](https://git-scm.com/)
- **Docker** - Required for eagle-api MongoDB (`yarn db:up`); also used for container testing
- **OpenShift CLI** (optional) - For cluster access

### Verify Installation

```bash
node --version    # Should show v24.x.x
corepack enable   # Enable Yarn via Corepack
yarn --version    # Should show 4.x.x
git --version     # Any recent version
```

## Quick Start

### eagle-public

```bash
# Clone repository
git clone https://github.com/bcgov/eagle-public.git
cd eagle-public

# Install dependencies
corepack enable
yarn install

# Start development server
yarn start
```

Application available at: http://localhost:4200

### eagle-admin

```bash
# Clone repository  
git clone https://github.com/bcgov/eagle-admin.git
cd eagle-admin

# Install dependencies
corepack enable
yarn install

# Start development server
yarn start
```

Application available at: http://localhost:4200

> **Note**: You can only run one Angular dev server on port 4200 at a time. To run both, configure different ports.
>
> **Node Version**: All EPIC apps use Node.js 24.x.

### eagle-api

```bash
# Clone repository
git clone https://github.com/bcgov/eagle-api.git
cd eagle-api

# Install dependencies
corepack enable
yarn install

# Configure environment variables
cp .env.example .env
# .env.example defaults work out of the box with yarn db:up

# Start MongoDB and Typesense (Docker required)
yarn db:up

# First time only: initialise MongoDB replica set (required for Typesense sync)
docker compose exec mongodb mongosh --eval "rs.initiate()"

# Restore data (first time only — volume persists across restarts)
yarn db:restore < epic-prod-dump.archive

# First time only: populate Typesense search index
cd typesense-sync && cp .env.example .env && node src/full-sync.js && cd ..

# Start the API
yarn start
```

Application available at: http://localhost:3000/api

**Prerequisites for eagle-api**:
- **Node.js 24.x**
- **Docker** — for `yarn db:up`

**Database scripts**:

| Command | Description |
|---------|-------------|
| `yarn db:up` | Start MongoDB 8.0 container (Docker) |
| `yarn db:down` | Stop MongoDB container |
| `yarn db:logs` | Tail MongoDB logs |
| `yarn db:restore` | Restore data from stdin (mongodump archive) |

Data persists in the `eagle-api_mongodb-data` Docker volume across restarts.

**Database migrations** (after restoring data or adding new migrations):

```bash
# Check which migrations are pending
node ./node_modules/migrate-mongo/bin/migrate-mongo.js status

# Apply pending migrations
sh run_migration.sh
```

No credentials are needed against the local Docker MongoDB. For running migrations against remote environments, see [[Helm Charts — Database Migrations|Helm-Charts#database-migrations]].

## Development Commands

### eagle-api

| Command | Description |
|---------|-------------|
| `yarn start` | Start API server |
| `yarn start-watch` | Start with auto-restart on changes |
| `yarn db:up` | Start MongoDB (Docker) |
| `yarn db:down` | Stop MongoDB |
| `yarn db:logs` | Tail MongoDB logs |
| `yarn db:restore` | Restore data from stdin (mongodump archive) |
| `yarn test` | Run unit tests once |
| `yarn test:watch` | Run unit tests in watch mode |
| `yarn test:smoke` | Run smoke tests against running API |

### eagle-admin

| Command | Description |
|---------|-------------|
| `yarn start` | Start dev server with hot reload |
| `yarn build` | Build production bundle |
| `yarn test` | Run unit tests (watch mode) |
| `yarn test-ci` | Run unit tests once (headless/CI) |
| `yarn lint` | Run ESLint |

### eagle-public

| Command | Description |
|---------|-------------|
| `yarn start` | Start dev server with hot reload |
| `yarn build` | Build production bundle |
| `yarn test` | Run unit tests (single run/CI) |
| `yarn test:watch` | Run unit tests in watch mode |
| `yarn test:coverage` | Run unit tests with coverage |
| `yarn lint` | Run ESLint |

## Connecting to API

The Angular dev server proxies API requests to the backend. `proxy.conf.js` reads
`API_LOCATION` from `env.js` automatically — **only edit `env.js`**.

### Option 1: Use Test Environment API (Default)

`env.js` defaults to the test environment — no local eagle-api needed. Just `yarn start`.

### Option 2: Run Local API

To develop against a local eagle-api, update `API_LOCATION` in `src/env.js`:

```javascript
window.__env.API_LOCATION = 'http://localhost:3000';
```

Then start eagle-api locally:

```bash
cd eagle-api
yarn install && cp .env.example .env
yarn start
```

Restart the dev server — `proxy.conf.js` picks up the new target automatically.

### Option 3: Use Dev Environment API

Point `API_LOCATION` in `src/env.js` to the dev environment and enable `configEndpoint`
so config (banner, environment label, etc.) is fetched from the remote `/api/config`:

```javascript
window.__env.configEndpoint = true;
window.__env.API_LOCATION = 'https://eagle-dev.apps.silver.devops.gov.bc.ca';
```

Restart the dev server. The proxy picks up the new target automatically.

### Option 4: Mock Data

For UI-only development, configure `configEndpoint = false` in `src/env.js` and provide mock configuration.

## Headless and Agent-Driven Sessions

Running a frontend under Playwright, in CI, or in an AI coding session hits two **separate** gates.
Solving one and not the other is the usual source of confusion — the symptoms look nothing alike.

| | Client gate | Server gate |
|---|---|---|
| What blocks you | keycloak-js `login-required` redirect, then `AuthGuard` | the API verifies the JWT signature |
| Symptom | page never renders, browser leaves the origin | page renders, every panel empty or 403 |
| Solution | synthetic session (`?devAuth=1`) | API key injected by the dev-server proxy |
| Runs in | the browser | the dev server's Node process |

```mermaid
graph LR
    A[Playwright] -->|"?devAuth=1"| B[Angular app]
    B -->|"synthetic session<br/>unlocks the UI"| B
    B -->|"/api, /demi"| C[proxy.conf.js]
    C -->|"injects X-Api-Key"| D[eagle-api / demi-api]
```

### Client gate — `?devAuth=1`

`eagle-admin` boots keycloak-js with `onLoad: 'login-required'`, so without a session the page
redirects to the IDP before any route resolves. Appending `?devAuth=1` mints a synthetic session
instead, remembered in `sessionStorage` for the tab. A red **DEV AUTH** banner shows whenever it is
active, so it can never be mistaken for a real login.

It is gated twice and both gates must pass: Angular's `isDevMode()` (false in every production
build) **and** the explicit query parameter. Nothing in a committed file turns it on.

The token it mints is unsigned, so it unlocks the UI and nothing else. Any API that verifies
signatures rejects it — which is exactly what the server gate is for.

### Server gate — a key injected by the proxy

Both APIs already accept an `X-Api-Key`, and both check it **before** the Bearer token, so an
injected key deterministically wins over the synthetic one:

| API | Credential | Grants |
|---|---|---|
| eagle-api | `INTERNAL_API_KEY` / `SMOKE_API_KEY` | `project-admin-staff`, `project-team`, `public` |
| demi-api | registry key, `demi_<env>_<keyId>_<secret>` | whatever roles it was minted with — ask for `demi-service-read` |

Put them in `proxy.local.js` at the repo root — git-ignored, and read **only** by `proxy.conf.js`:

```javascript
module.exports = {
  EAGLE_API_KEY: '...',
  DEMI_API_KEY:  'demi_dev_...'
};
```

Shell environment variables of the same names take precedence, so CI can supply them with no file
on disk. Restart the dev server after creating it.

### Rules

- **Never put a key in `env.js`.** It is git-tracked *and* served to the browser, so a key there is
  one `git add -A` from a commit and readable by any script on the page. That matters more than
  usual here: an agent screenshots, HARs and logs the page, and anything the page can read can end
  up in a transcript. The proxy process is the one place in a dev session the browser cannot reach.
- **Ask for the least privilege that works** — `demi-service-read` for DEMI, so a key that escapes
  cannot write. See [[Eagle DEMI|Eagle-DEMI]].
- **Client roles decide rendering; server roles decide truth.** `?devAuth=1` claims `sysadmin`
  because the admin UI is gated on it, while the eagle-api key grants less. So the UI will offer
  actions the server refuses. Never report a permissions bug from a `devAuth` session — reproduce
  it with a real login first.
- **Dev-server only.** `proxy.conf.js` is loaded by the `serve` target and never by `build`, so
  none of this can reach a deployed image. Deployed frontends carry the signed-in user's own token
  and need no key.

### Per-frontend

| App | Client gate | Server gate |
|---|---|---|
| `eagle-admin` | `?devAuth=1` | `EAGLE_API_KEY`, plus `DEMI_API_KEY` for the map |
| `eagle-public` | not needed — no Keycloak | not needed — public endpoints |
| `demi-frontend` | not needed — `onLoad: 'check-sso'`, degrades to public | `DEMI_API_KEY`, once its `API_PATH` is relative |

## Environment Configuration

### env.js

The `src/env.js` file is the **single source of truth** for local dev configuration.
`proxy.conf.js` reads `API_LOCATION` from it to generate dev-server proxy rules.

```javascript
(function (window) {
  window.__env = window.__env || {};
  
  // false = local dev (use env.js values), true = deployed (fetch /api/config)
  window.__env.configEndpoint = false;
  
  // proxy.conf.js reads this to route /api and /analytics.
  // Default: test environment (no local eagle-api needed).
  // To use a local API: change to 'http://localhost:3000'
  window.__env.API_LOCATION = 'https://<test-host>';  // see team for URL
  window.__env.API_PATH = '/api';
  
  // Analytics (routed through eagle-api, which proxies to penguin-analytics)
  window.__env.ANALYTICS_API_URL = '/analytics';
}(this));
```

**To change the API target**, edit `API_LOCATION` and restart the dev server. No other file to touch.

**For testing production behavior**, set:
- `configEndpoint = true`
- Values come from `/api/config` at runtime

**Leave `PREVIEW_GATE` alone.** eagle-public's `src/env.js` carries `PREVIEW_GATE = false` and an
empty `PREVIEW_GATE_PASSPHRASE`; turning it on locally puts a passphrase dialog in front of the
whole app, and with no passphrase configured it fails closed and never opens. It exists only for the
Azure preview, which is served from blob storage and so cannot authenticate at the edge the way
rproxy's `auth_basic` does on OpenShift — see [[Eagle Search|Eagle-Search]]. Both values are set by
that pipeline with `sed` at build time; the committed defaults are meant to stay harmless.

## Running Tests

### eagle-api (Mocha + Chai)

```bash
# Run unit tests once
yarn test

# Watch mode (re-runs on changes)
yarn test:watch

# Smoke tests (requires running API at localhost:3000)
yarn test:smoke
```

### eagle-admin (Karma + Jasmine)

```bash
# Watch mode (re-runs on file changes)
yarn test

# Single run (headless/CI)
yarn test-ci
```

### eagle-public (Vitest)

```bash
# Watch mode (re-runs on file changes)
yarn test:watch

# Single run (CI)
yarn test

# With coverage
yarn test:coverage
```

### Linting

```bash
# Run ESLint
yarn lint

# Fix auto-fixable issues
yarn lint --fix
```

## Building Docker Image Locally

Test the Docker build process:

```bash
# Build image
docker build -t eagle-public:local .

# Run container
docker run -p 8080:8080 eagle-public:local

# Access at http://localhost:8080
```

## Project Structure

### eagle-public / eagle-admin

```
├── src/
│   ├── app/                 # Angular application
│   │   ├── components/      # Reusable components
│   │   ├── services/        # API services
│   │   ├── models/          # TypeScript interfaces
│   │   └── ...
│   ├── assets/              # Static assets
│   ├── env.js               # Runtime configuration
│   ├── index.html           # Entry HTML
│   └── main.ts              # Angular bootstrap
├── helm/                    # Helm charts
├── .github/workflows/       # CI/CD pipelines
├── Dockerfile               # Container build
├── angular.json             # Angular CLI config
├── package.json             # Dependencies
├── tsconfig.json            # TypeScript config
└── vitest.config.ts         # Test configuration (eagle-public only; eagle-admin uses Karma)
```

## IDE Setup

### VS Code (Recommended)

Recommended extensions:
- Angular Language Service
- ESLint
- Prettier
- GitLens

**settings.json**:
```json
{
  "editor.formatOnSave": true,
  "editor.defaultFormatter": "esbenp.prettier-vscode",
  "eslint.validate": ["typescript", "html"]
}
```

### WebStorm / IntelliJ

- Enable Angular plugin
- Configure ESLint integration
- Set Node interpreter to v24.x

## Common Development Tasks

### Create a New Component

```bash
ng generate component components/my-component
```

### Create a New Service

```bash
ng generate service services/my-service
```

### Update Dependencies

```bash
# Update all dependencies
yarn up

# Update specific package
yarn up @angular/core

# Interactive upgrade
yarn upgrade-interactive
```

## Debugging

### Browser DevTools

1. Open Chrome DevTools (F12)
2. Go to **Sources** tab
3. Find your TypeScript files under `webpack://`
4. Set breakpoints

### VS Code Debugging

**launch.json**:
```json
{
  "version": "0.2.0",
  "configurations": [
    {
      "type": "chrome",
      "request": "launch",
      "name": "Debug Eagle",
      "url": "http://localhost:4200",
      "webRoot": "${workspaceFolder}"
    }
  ]
}
```

## Getting Access

### GitHub Repository

Contact a code owner (@tom0827, @Ckoelewyn, @tolkamps1, @danieltruong) to be added as a collaborator.

### OpenShift Cluster

1. Request access via [Platform Services](https://digital.gov.bc.ca/cloud/private/team/)
2. Get added to the `6cdc9e` project set
3. Login: `oc login --token=<token> --server=https://api.silver.devops.gov.bc.ca:6443`

## Related Documentation

- [[Architecture Overview|Architecture-Overview]] - How the system works
- [[Deployment Pipeline|Deployment-Pipeline]] - How to deploy changes
- [[Typesense Search|Typesense-Search]] - Search architecture and configuration
- [[Troubleshooting]] - Common issues

## Typesense Search

eagle-public uses Typesense for full-text search. All queries are proxied through eagle-api — **no API key is needed in the browser**.

### Option 1: Point at a deployed environment (recommended)

Set `configEndpoint = true` in `src/env.js` and point `API_LOCATION` at a deployed env. The Angular dev proxy forwards `/api` to that environment, including the Typesense proxy endpoints:

```js
window.__env.configEndpoint = true;
window.__env.API_LOCATION = 'https://eagle-dev.apps.silver.devops.gov.bc.ca';
```

### Option 2: Full local stack (MongoDB + Typesense + eagle-api)

Run everything locally — no OpenShift access required. Uses `docker-compose.yml` which starts both MongoDB and Typesense.

```bash
cd eagle-api

# Start MongoDB and Typesense
yarn db:up

# First time only: initialise MongoDB replica set
docker compose exec mongodb mongosh --eval "rs.initiate()"

# Restore data (first time only)
yarn db:restore < epic-prod-dump.archive

# Populate Typesense search index from MongoDB (first time, or after data changes)
cd typesense-sync && cp .env.example .env && node src/full-sync.js && cd ..

# Start the API
yarn start
```

Point eagle-public or eagle-admin at the local API — edit `src/env.js`:

```js
window.__env.API_LOCATION = 'http://localhost:3000';
```

Typesense health check: `curl http://localhost:8108/health`

To re-sync Typesense after data changes: `cd typesense-sync && node src/full-sync.js`

> **Typesense keys**: `.env.example` defaults (`local-dev-key`) match `docker-compose.yml` — no manual key configuration needed.

### Option 3: Run eagle-api locally with Typesense port-forward

If running eagle-api locally against OpenShift data (requires `oc login`):

```bash
export TYPESENSE_HOST=localhost
export TYPESENSE_PORT=8108
export TYPESENSE_SEARCH_KEY=<search-only-key-from-secret>
oc port-forward svc/typesense-typesense 8108:8108 -n 6cdc9e-dev
```

> **No `TYPESENSE_SEARCH_KEY`** is needed in eagle-public's `env.js`. The key stays server-side in eagle-api.
