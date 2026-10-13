# Local Development

How to set up and run the Eagle applications on your own machine.

## Prerequisites

- Node.js 24.x — every Eagle app pins `>=24.0.0 <25.0.0`
- Yarn 4.12, enabled through Corepack (ships with Node)
- Git
- Docker — required for eagle-api's MongoDB (`yarn db:up`)
- OpenShift CLI — optional, for cluster access

```bash
node --version    # v24.x.x
corepack enable
yarn --version    # 4.12.x
```

## Quick start

### eagle-public

```bash
git clone https://github.com/bcgov/eagle-public.git
cd eagle-public
corepack enable
yarn install
yarn start
```

Runs on http://localhost:4200. Out of the box it points at the deployed test environment
(`configEndpoint = true`, `API_LOCATION` set to the test host), so no local eagle-api is needed.

### eagle-admin

```bash
git clone https://github.com/bcgov/eagle-admin.git
cd eagle-admin
corepack enable
yarn install
yarn start
```

Also runs on http://localhost:4200, so run one Angular dev server at a time or give one of them a
different port. Its `env.js` ships with `configEndpoint = false` and `API_LOCATION` pointing at the
dev environment.

### eagle-api

```bash
git clone https://github.com/bcgov/eagle-api.git
cd eagle-api
corepack enable
yarn install

cp .env.example .env        # defaults work with yarn db:up

yarn db:up                  # MongoDB 8.0 in Docker

# first time only
docker compose exec mongodb mongosh --eval "rs.initiate()"
yarn db:restore < epic-prod-dump.archive

yarn start
```

Runs on http://localhost:3000/api. Data lives in the `eagle-api_mongodb-data` Docker volume and
survives restarts.

## Commands

### eagle-api

| Command | Does |
|---------|------|
| `yarn start` | Start the API |
| `yarn start-watch` | Start with restart on change |
| `yarn db:up` / `db:down` / `db:logs` | MongoDB container control |
| `yarn db:restore` | Restore a mongodump archive from stdin |
| `yarn migrate` | Run pending migrations (`node run_migration.js`) |
| `yarn test` | Unit tests once (Mocha + Chai) |
| `yarn test:watch` | Unit tests in watch mode |
| `yarn test:smoke` | Smoke tests against a running API on :3000 |

### eagle-admin

| Command | Does |
|---------|------|
| `yarn start` | Dev server with hot reload |
| `yarn build` | Production bundle |
| `yarn test` | Unit tests in watch mode (Karma + Jasmine) |
| `yarn test-ci` | Unit tests once, headless |
| `yarn lint` | ESLint |

### eagle-public

| Command | Does |
|---------|------|
| `yarn start` | Dev server with hot reload |
| `yarn build` | Production bundle |
| `yarn test` | Unit tests once (Vitest) |
| `yarn test:watch` | Unit tests in watch mode |
| `yarn test:coverage` | Unit tests with coverage |
| `yarn lint` | ESLint |

## Database migrations

eagle-api uses migrate-mongo. Against the local Docker MongoDB no credentials are needed:

```bash
node ./node_modules/migrate-mongo/bin/migrate-mongo.js status   # what is pending
yarn migrate                                                     # apply them
```

For deployed environments see [[Helm Charts — Database Migrations|Helm-Charts#database-migrations]].

## Pointing the frontends at an API

`src/env.js` is the only file to edit. The dev server reads `API_LOCATION` out of it at startup and
builds the proxy rules, so there is no second file to keep in step. eagle-admin does this in
`proxy.conf.js`, eagle-public in `vite.config.ts`. The apps call relative paths and never
`API_LOCATION` directly.

Restart the dev server after any `env.js` change.

| Target | `configEndpoint` | `API_LOCATION` |
|--------|------------------|----------------|
| Deployed test (eagle-public default) | `true` | `https://eagle-test.apps.silver.devops.gov.bc.ca` |
| Deployed dev | `true` | `https://eagle-dev.apps.silver.devops.gov.bc.ca` |
| Local eagle-api | `false` | `http://localhost:3000` |

With `configEndpoint = true` eagle-admin fetches `/api/config` and eagle-public fetches `/demi-search/config` from that environment and those values
win over everything in `env.js`. With `false` it uses `env.js` alone.

### eagle-public proxy rules

The Angular `develop` line proxies two prefixes in `proxy.conf.js`, both to
`https://demi-apim-test.azure-api.net`:

| Prefix | Rewrite |
|--------|---------|
| `/demi-projects` | to `/api/projects` |
| `/demi-search` | to `/api`; `/demi-search/config` first, to `/api/config/public` |

The React `react` line routes four prefixes in `vite.config.ts` (`server.proxy`):

| Prefix | Target |
|--------|--------|
| `/notify-api` | `https://notify-api-test.azurewebsites.net`, prefix removed |
| `/demi-projects` | `https://demi-apim-test.azure-api.net`, rewritten to `/api/projects` |
| `/demi/api` | `https://demi-apim-test.azure-api.net`, rewritten to `/api` |
| `/demi-search` | `https://demi-apim-test.azure-api.net`, rewritten to `/api`; `/demi-search/config` is rewritten to `/api/config/public` |

`/notify-api` keeps the subscribe form's POST same-origin, because eagle-notify's API is a different
origin in every environment and would need a CORS grant.

The `/demi` rules exist because `SEARCH_API_PATH` from `/demi-search/config` and `DEMI_API_PATH` are
relative: the gateway supplies the `/api` on the far side. `/demi/api` serves the React line's reads;
`/demi-search` serves the Angular line and, on the React line, config at boot, recent uploads, single and bulk document downloads, and the test-site gate. Without a rule those requests hit `localhost:4200` and 404
while every other call succeeds, which reads as "search is broken" rather than "the proxy is short a
line".

The `/demi` paths go straight to the `demi-apim-test` gateway rather than through `API_LOCATION`
because the gateway answers anonymously and the test site answers them with basic auth. When the
`API_LOCATION` environment variable is set, `/demi-search` follows it instead; `/demi/api` always
goes to the gateway. The environment
variable wins over `env.js`.

Do not work around a missing rule by adding `http://localhost:4200` to the search API's CORS
allowlist. `siteConfig.cors` is a whole-collection PUT on a live API, so that is a standing
cross-origin position for anything on any developer's machine, bought to save one proxy rule.

### eagle-admin proxy rules

`/api` and `/analytics`, both to `API_LOCATION`, with a 350-second socket timeout on each so the dev
server does not cut off long document extraction calls.

`/demi/api` goes to `https://demi-apim-test.azure-api.net`, rewritten to `/api`, whatever
`API_LOCATION` says. eagle-admin list and detail reads use it, except the reads that stay on eagle-api (see [[Architecture Overview|Architecture-Overview]]); DEMI has no dev instance.

### Analytics locally

eagle-analytics has no local upstream. On deployed hosts, Front Door routes `/api/usage/*` and
`/analytics*` to the eagle-analytics APIM gateway and rewrites `/api/usage/` to `/analytics/`. The
browser-facing prefix is `/api/usage/` because ad blockers block any path containing the string
`analytics`.

eagle-public's dev server does not reach the gateway. Its `vite.config.ts` has no `/api/usage` rule,
so when `/demi-search/config` sets `EAGLE_ANALYTICS_URL` to `/api/usage`, the Vite dev server answers
the analytics posts with 404. A rule pointed at `API_LOCATION` would not help, because eagle-api does
not serve that path.

eagle-admin's `/analytics` rule (`proxy.conf.js:30`) forwards to `API_LOCATION`. The `API_LOCATION`
hosts (`eagle-dev` and `eagle-test` under `apps.silver.devops.gov.bc.ca`) have no analytics route:
`/analytics` returns 404 on dev and 503 on test (measured 2026-10-13). eagle-admin's committed
`env.js` leaves `EAGLE_ANALYTICS_URL` empty (`env.js:32`), which turns its analytics client off.

eagle-demi-admin has no analytics proxy rule. It calls the absolute `ANALYTICS_API_URL`
(`src/api/analytics.ts:146`) directly, and an empty value turns the analytics screens off
(`analytics.ts:136`).

See [[Front Door Per-App Split|Front-Door-Per-App-Split]] for the routes and [[Analytics
Architecture|Analytics-Architecture]] for what eagle-analytics does with the traffic.

### If search returns nothing

On the Angular eagle-public line, check `SEARCH_API_PATH` first. Empty means `/demi-search`, not "no search". Read the served value:

```bash
curl -s https://test.projects.eao.gov.bc.ca/demi-search/config | jq .SEARCH_API_PATH
```

It is one field on the `Config` document. There is no
local search backend to run: demi-api is an Azure service behind a private endpoint, so pointing at
a deployed environment is the only option. See [[Eagle Search|Eagle-Search]].

## Building the Docker image

```bash
docker build -t eagle-public:local .
docker run -p 8080:8080 eagle-public:local   # http://localhost:8080
```

## Project layout (eagle-public, eagle-admin)

eagle-public:

```
├── src/
│   ├── app/            # components, services, models
│   ├── assets/
│   ├── env.js          # runtime configuration
│   └── main.tsx
├── e2e/                # end-to-end tests
├── .github/workflows/  # CI/CD
├── index.html
└── vite.config.ts      # dev proxy rules, build output, Vitest config
```

eagle-admin:

```
├── src/
│   ├── app/            # components, services, models
│   ├── assets/
│   ├── environments/
│   ├── env.js          # runtime configuration
│   ├── index.html
│   └── main.ts
├── .github/workflows/  # CI/CD
├── angular.json
├── karma.conf.js
└── proxy.conf.js       # reads API_LOCATION from env.js
```

## IDE setup

VS Code extensions: Angular Language Service, ESLint, Prettier, GitLens.

```json
{
  "editor.formatOnSave": true,
  "editor.defaultFormatter": "esbenp.prettier-vscode",
  "eslint.validate": ["typescript", "html"]
}
```

WebStorm and IntelliJ: enable the Angular plugin, wire up ESLint, set the Node interpreter to 24.x.

## Getting access

- GitHub: ask a code owner (@tom0827, @Ckoelewyn, @tolkamps1, @danieltruong) to add you.
- OpenShift: request access through [Platform Services](https://digital.gov.bc.ca/cloud/private/team/),
  ask to be added to the `6cdc9e` project set, then
  `oc login --token=<token> --server=https://api.silver.devops.gov.bc.ca:6443`.

## Related Documentation

- [[Architecture Overview|Architecture-Overview]] — how the system fits together
- [[Configuration Management|Configuration-Management]] — what `/api/config` serves
- [[Deployment Pipeline|Deployment-Pipeline]] — how to deploy changes
- [[Eagle Search|Eagle-Search]] — search architecture
- [[Troubleshooting]] — common issues
