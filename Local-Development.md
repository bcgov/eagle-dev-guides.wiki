# Local Development

How to set up and run the Eagle applications on your own machine. The default setup:

- The frontends (eagle-admin, eagle-public, eagle-demi-admin) run from their own dev servers against the test environment.
- You run eagle-api locally only for API work.
- The Functions apps (eagle-notify, eagle-demi, eagle-analytics) run offline with no data.
- eao-nginx (rproxy) runs on the dev namespace only and plays no part locally.

## Prerequisites

| Repo | Node.js | Yarn | Also needs |
|------|---------|------|------------|
| eagle-api | 24.15.0 (`.nvmrc`) | 4.12, Corepack | Docker with Compose v2 (`yarn db:up` uses `--wait`) |
| eagle-admin | 24.15.0 | 4.12, Corepack | Chrome or Chromium for `yarn test-ci` |
| eagle-public | 24.15.0 | 4.12, Corepack | Playwright browsers for the e2e suite |
| eagle-notify | API 22 or later, `web/` 24 | 4.12, Corepack | Azure Functions Core Tools v4, Azurite (Docker) |
| eagle-demi | 22.12 or later | 4.12, Corepack | Azure Functions Core Tools 4, Azurite |
| eagle-analytics | 22 (`>=22 <23`) | 4.12, Corepack | Azure Functions Core Tools v4 |
| eagle-demi-admin | no pin | 4.18, Corepack | none |

You also need Git.

```bash
node --version
corepack enable
yarn --version
```

## Quick start

eagle-api, eagle-admin and eagle-public live under `bcgov`. The other repos live under `digitalspace`.

### eagle-public

```bash
git clone -b react https://github.com/bcgov/eagle-public.git
cd eagle-public
corepack enable
yarn install
yarn start
```

`develop` is the Angular release line, so `-b react` picks the React line. See [[Eagle Public Release Lines|Eagle-Public-Release-Lines]].

The site runs on http://localhost:4200 and needs no local backend. Four Vite proxies send `/demi-search`, `/demi-projects`, `/demi/api` and `/notify-api` to the test environment.

Test has the access gate on. Run this once in the browser console on http://localhost:4200 and reload:

```js
localStorage.setItem('eagle-gate', '1');
```

The Angular line reads `sessionStorage` instead. Never type or store the gate password.

### eagle-admin

```bash
git clone https://github.com/bcgov/eagle-admin.git
cd eagle-admin
corepack enable
yarn install
yarn start
```

The app runs at http://localhost:4200/admin/. `env.js` ships `configEndpoint = true` and `ENVIRONMENT = 'test'`, so it uses the test API and the test Keycloak.

Only the realm role `sysadmin` signs in. Other accounts land on `/admin/not-authorized`. See [Getting access](#getting-access).

### eagle-api

You need this only for API work.

```bash
git clone https://github.com/bcgov/eagle-api.git
cd eagle-api
corepack enable
yarn install
cp .env.example .env
yarn db:up
API_HOSTNAME=eagle-dev.apps.silver.devops.gov.bc.ca yarn migrate
yarn start
```

`yarn db:up` starts MongoDB 8.0 in Docker and waits until the replica set is ready. On an empty database `yarn migrate` seeds the `Config` document and 12 `List` rows. The database holds no projects, documents or users.

`API_HOSTNAME` picks the environment the `Config` document copies. The dev host gives dev values.

The API runs on http://localhost:3000.

With `KEYCLOAK_ENABLED=false` the API accepts tokens signed with `SECRET` from `.env`. Mint a sysadmin token and call a protected route:

```bash
export TOKEN=$(node -e "process.loadEnvFile(); console.log(require('./api/helpers/auth').issueToken({ username: 'local-dev', _id: '000000000000000000000001' }, 'local', ['sysadmin']))")
curl -H "Authorization: Bearer $TOKEN" http://localhost:3000/api/comment
```

The call returns `[]` on an empty database. Without the header it returns 403.

Production dumps hold personal information, so do not restore one onto a laptop.

### eagle-notify

Start Azurite first. The timer functions need a storage account.

```bash
git clone https://github.com/digitalspace/eagle-notify.git
cd eagle-notify
corepack enable
yarn install
docker run -d --name azurite -p 10000-10002:10000-10002 mcr.microsoft.com/azure-storage/azurite
cp local.settings.example.json local.settings.json
yarn start
curl -s localhost:7071/api/health
```

The API runs on port 7071. `/api/health` answers 200. `/api/health/deep` answers 503 because Cosmos accepts only Microsoft Entra ID tokens.

The staff pages run separately:

```bash
cd web
yarn install
yarn dev
```

`yarn dev` serves http://localhost:4200 and sends `/api` to the test API, not to your local one. Sign-in uses the `epic-notify` client in the test Keycloak realm, which allows only the `localhost:4200` redirect. Staff pages need the `notify-admin` client role.

To read test data, see [Read test data](#read-test-data).

### eagle-demi

```bash
git clone https://github.com/digitalspace/eagle-demi.git
cd eagle-demi
corepack enable
yarn install
cp local.settings.example.json local.settings.json
azurite --silent --location ~/.azurite   # second terminal
yarn start
```

The API runs on port 7071. `/api/health` answers 200. `/api/health/db` answers 503, because the template leaves `COSMOS_ENDPOINT` empty.

### eagle-analytics

```bash
git clone https://github.com/digitalspace/eagle-analytics.git
cd eagle-analytics
corepack enable
yarn install
cp local.settings.example.json local.settings.json
yarn start
curl http://localhost:7071/health
```

`/health` answers 200. With no data collection rule set, ingest logs a warning and drops events. `/query` and `/dashboards` answer 401 until `KEYCLOAK_URL` is set, then need Azure AD access. `/query` answers 503 without `ANALYTICS_WORKSPACE_CUSTOMER_ID`.

### eagle-demi-admin

```bash
git clone https://github.com/digitalspace/eagle-demi-admin.git
cd eagle-demi-admin
corepack enable
yarn install
yarn dev
```

The app runs on http://localhost:4200 only (`strictPort`). Keycloak accepts sign-in redirects to that port only, so run one of eagle-admin, eagle-demi-admin or the eagle-notify web app at a time.

The dev server sends `/api` to `demi-apim-test` and `/notify-api` to `notify-api-test`. `GET /api/config` sets the test Keycloak realm, so you sign in with a test IDIR account. You do not edit `public/env.js`.

To run without sign-in, set both `configEndpoint = false` and `KEYCLOAK_ENABLED = false` in `public/env.js`. Do not commit the change; `KEYCLOAK_ENABLED = false` alone does nothing.

## Where data stops

| Product | Works offline | Real data comes from |
|---------|---------------|----------------------|
| eagle-api | API, Swagger, local token; empty database with `Config` and `List` rows | Test environment; no production dump |
| eagle-admin | Whole UI | Test API and DEMI test |
| eagle-public | Whole site | Test, through the Vite proxies |
| eagle-notify | `/api/health` 200; data routes fail | Test Cosmos through `scripts/cosmos-query.sh`; staff pages use the test API |
| eagle-demi | `/api/health` 200; `/api/health/db` 503; data routes return `[]` | The devbox only |
| eagle-analytics | `/health` 200; ingest drops events | A deployed environment |
| eagle-demi-admin | Whole UI | `demi-apim-test` and `notify-api-test` |

### Read test data

`eagle-notify/scripts/cosmos-query.sh` runs one SQL query against the test Cosmos account. It runs on the `demi-devbox-test` VM through `scripts/demi-devbox.sh` in eagle-demi. You need:

- `az login` to the test subscription.
- Virtual Machine Contributor on the VM `demi-devbox-test` in resource group `c4b0a8-test-rg`.
- An eagle-demi checkout beside eagle-notify, or `EAGLE_DEMI_DIR` set to its path.

```bash
scripts/cosmos-query.sh campaigns "SELECT VALUE COUNT(1) FROM c"
```

Output is capped at 4 KB and a larger result is cut short with exit 0, so filter by `c.day` and select few columns. Cross-partition `ORDER BY` does not work.

For eagle-demi data, run scripts on the devbox. See "Running anything against the database" in the [eagle-demi README](https://github.com/digitalspace/eagle-demi#running-anything-against-the-database).

## Commands

### eagle-api

| Command | Does |
|---------|------|
| `yarn start` | Start the API |
| `yarn db:up` / `db:down` / `db:logs` | MongoDB container control |
| `yarn migrate` | Run pending migrations (`node run_migration.js`) |
| `yarn test` | Unit tests once (Mocha + Chai) |
| `yarn test:smoke` | Smoke tests against a running API on :3000 |

### eagle-admin

| Command | Does |
|---------|------|
| `yarn start` | Dev server with hot reload |
| `yarn test` | Unit tests in watch mode (Karma + Jasmine) |
| `yarn test-ci` | Unit tests once, headless; needs `CHROME_BIN` |
| `yarn lint` | ESLint |

If Karma cannot find a browser, set `CHROME_BIN`:

```bash
export CHROME_BIN=$(command -v chromium || command -v google-chrome)
```

### eagle-public

| Command | Does |
|---------|------|
| `yarn start` | Dev server with hot reload |
| `yarn test` | Unit tests once (Vitest) |
| `yarn test:coverage` | Unit tests with coverage |
| `yarn lint` | ESLint |

The e2e suite in `e2e/` has its own `package.json`, so it needs its own `yarn install`. Build first:

```bash
yarn build
cd e2e
yarn install
yarn playwright install --with-deps chromium
BASE_URL=http://localhost:4173 yarn test
```

## Database migrations

eagle-api runs migrate-mongo through `run_migration.js`. The bare `migrate-mongo` CLI does not work. Against the local Docker MongoDB no credentials are needed:

```bash
API_HOSTNAME=eagle-dev.apps.silver.devops.gov.bc.ca yarn migrate
```

For deployed environments see [[Helm Charts — Database Migrations|Helm-Charts#database-migrations]].

## Pointing eagle-admin at an API

`src/env.js` is the only file to edit. The dev server reads `API_LOCATION` out of it at startup and builds the proxy rules in `proxy.conf.js`. The app calls relative paths and never `API_LOCATION` directly.

Restart the dev server after any `env.js` change.

| Target | `configEndpoint` | `API_LOCATION` |
|--------|------------------|----------------|
| Deployed test (shipped default) | `true` | `https://eagle-test.apps.silver.devops.gov.bc.ca` |
| Deployed dev | `true` | `https://eagle-dev.apps.silver.devops.gov.bc.ca` |
| Local eagle-api | `false` | `http://localhost:3000` |

With `configEndpoint = true` eagle-admin fetches its config from DEMI and those values win over `env.js`. With `false` it uses `env.js` alone. Under `ng serve` the config service drops `EAGLE_ANALYTICS_URL` and `APPINSIGHTS_CONNECTION_STRING` from the DEMI answer, so `env.js` keeps its empty values.

### eagle-admin proxy rules

`/api` and `/analytics`, both to `API_LOCATION`, with a 350-second socket timeout on each so the dev server does not cut off long document extraction calls.

`/demi/api` goes to `https://demi-apim-test.azure-api.net`, rewritten to `/api`, whatever `API_LOCATION` says. eagle-admin list and detail reads use it, except the reads that stay on eagle-api (see [[Architecture Overview|Architecture-Overview]]); DEMI has no dev instance.

### eagle-public proxy rules

The React line routes four prefixes in `vite.config.ts` (`server.proxy`). `API_LOCATION` in `src/env.js` does not change any target, and nothing proxies `/api`.

| Prefix | Target |
|--------|--------|
| `/notify-api` | `https://notify-api-test.azurewebsites.net`, prefix removed |
| `/demi-projects` | `https://demi-apim-test.azure-api.net`, rewritten to `/api/projects` |
| `/demi/api` | `https://demi-apim-test.azure-api.net`, rewritten to `/api` |
| `/demi-search` | `https://demi-apim-test.azure-api.net`, rewritten to `/api`; `/demi-search/config` is rewritten to `/api/config/public` |

The `/demi` paths go straight to the `demi-apim-test` gateway, because the gateway answers them anonymously (`/api/config/public` returned 200, measured 2026-10-20). Without a rule those requests hit `localhost:4200` and 404 while every other call succeeds.

To send `/demi-search` to one deployed host, set `API_LOCATION` in the shell and restart: `API_LOCATION=https://<host> yarn start`. The shell variable wins over `env.js`, and `/demi/api` always goes to the gateway.

Do not add `http://localhost:4200` to the search API's CORS allowlist to work around a missing rule. `siteConfig.cors` is a whole-collection PUT on a live API. The entry would let anything on any developer's machine call it.

### Analytics locally

eagle-analytics has no local upstream. On deployed hosts, Front Door routes `/api/usage/*` and `/analytics*` to the eagle-analytics APIM gateway and rewrites `/api/usage/` to `/analytics/`.

eagle-public's dev server does not reach the gateway. Its `vite.config.ts` has no `/api/usage` rule, so when `/demi-search/config` sets `EAGLE_ANALYTICS_URL` to `/api/usage`, the Vite dev server answers the analytics posts with 404.

eagle-admin's `/analytics` rule forwards to `API_LOCATION`. The `eagle-dev` and `eagle-test` hosts have no analytics route: `/analytics` returns 410 on dev and 503 on test (measured 2026-10-20). eagle-admin's committed `env.js` leaves `EAGLE_ANALYTICS_URL` empty, which turns its analytics client off.

eagle-demi-admin has no analytics proxy rule. It calls the absolute `ANALYTICS_API_URL` (`src/api/analytics.ts`) directly, and an empty value turns the analytics screens off.

See [[Front Door Per-App Split|Front-Door-Per-App-Split]] for the routes and [[Analytics Architecture|Analytics-Architecture]] for what eagle-analytics does with the traffic.

### If search returns nothing

On the Angular eagle-public line, check `SEARCH_API_PATH` first. Empty means `/demi-search`, not "no search". Read the served value:

```bash
curl -s https://test.projects.eao.gov.bc.ca/demi-search/config | jq .SEARCH_API_PATH
```

There is no local search backend to run: demi-api is an Azure service behind a private endpoint, so pointing at a deployed environment is the only option. See [[Eagle Search|Eagle-Search]].

## IDE setup

VS Code extensions: Angular Language Service, ESLint, Prettier, GitLens.

WebStorm and IntelliJ: enable the Angular plugin, wire up ESLint, set the Node interpreter to 24.x.

## Getting access

- GitHub: ask a code owner (@tom0827, @Ckoelewyn, @tolkamps1, @danieltruong) to add you.
- OpenShift: request access through [Platform Services](https://digital.gov.bc.ca/cloud/private/team/),
  ask to be added to the `6cdc9e` project set, then
  `oc login --token=<token> --server=https://api.silver.devops.gov.bc.ca:6443`.
- Test sign-in: sign in once at http://localhost:4200/admin/ with your IDIR account, which creates your user in the test `eao-epic` realm. Then ask the EPIC team lead for a realm role. eagle-admin needs `sysadmin`. eagle-demi-admin accepts `sysadmin`, `staff` or `demi-admin`. [[Keycloak Configuration|Keycloak-Configuration#eagle-authorization]] lists what each role allows.
- eagle-notify staff pages: ask the EPIC team lead for the `notify-admin` client role on `epic-notify`.
- Devbox and test data: ask the EPIC team lead for Virtual Machine Contributor on `demi-devbox-test` in `c4b0a8-test-rg`. The devbox's managed output mode also needs Storage Blob Data Contributor on the `devbox-run-output` container and Storage Blob Delegator on its storage account.

## Related Documentation

- [[Architecture Overview|Architecture-Overview]] — how the system fits together
- [[Configuration Management|Configuration-Management]] — what `/api/config` serves
- [[Deployment Pipeline|Deployment-Pipeline]] — how to deploy changes
- [[Troubleshooting]] — common issues
