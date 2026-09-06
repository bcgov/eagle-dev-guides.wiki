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

`src/env.js` is the only file to edit. `proxy.conf.js` reads `API_LOCATION` out of it at dev-server
startup and builds the proxy rules, so there is no second file to keep in step. The Angular apps
always call relative paths (`/api`, `/analytics`) and never `API_LOCATION` directly — the dev-server
proxy stands in for rproxy.

Restart the dev server after any `env.js` change.

| Target | `configEndpoint` | `API_LOCATION` |
|--------|------------------|----------------|
| Deployed test (eagle-public default) | `true` | `https://eagle-test.apps.silver.devops.gov.bc.ca` |
| Deployed dev | `true` | `https://eagle-dev.apps.silver.devops.gov.bc.ca` |
| Local eagle-api | `false` | `http://localhost:3000` |

With `configEndpoint = true` the app fetches `/api/config` from that environment and those values
win over everything in `env.js`. With `false` it uses `env.js` alone.

### eagle-public proxy rules

`proxy.conf.js` routes four prefixes:

| Prefix | Target |
|--------|--------|
| `/api` | `API_LOCATION` |
| `/analytics` | `API_LOCATION` |
| `/eagle-search` | `API_LOCATION` |
| `/demi-search` | `https://demi-api-test.azurewebsites.net`, rewritten to `/api` |

The last two exist because `SEARCH_API_PATH` from a deployed `/api/config` is relative — nginx
supplies the `/api` on the far side. Without a rule those requests hit `localhost:4200` and 404
while every other call succeeds, which reads as "search is broken" rather than "the proxy is short a
line".

`/demi-search` goes straight to the App Service rather than through `API_LOCATION` because test's
rproxy gates that location behind basic auth. `/api` is not gated, so it can go through the site.

Do not work around a missing rule by adding `http://localhost:4200` to the search API's CORS
allowlist. `siteConfig.cors` is a whole-collection PUT on a live API, so that is a standing
cross-origin position for anything on any developer's machine, bought to save one proxy rule.

### eagle-admin proxy rules

`/api` and `/analytics`, both to `API_LOCATION`, with a 350-second socket timeout on each so the dev
server does not cut off long document extraction calls.

### Analytics locally

eagle-analytics has no local upstream. `/analytics` calls proxy to `API_LOCATION` — the deployed
test or dev environment, in the default `env.js` — so they land on that environment's rproxy and
follow its analytics split: `/analytics/events` and other `/analytics/` paths reach the eagle-analytics
APIM gateway, and the bare `/analytics` single-event path the deployed browser plugins still use
reaches penguin-analytics instead. The browser-facing prefix for the eagle-analytics API is
`/api/usage/` — rproxy rewrites it to `/analytics/` on the upstream — because ad blockers block any
path containing the string `analytics`. See [[Reverse Proxy Configuration|Reverse-Proxy-Configuration]]
for the two upstreams and [[Analytics Architecture|Analytics-Architecture]] for what eagle-analytics
does with the traffic.

### If search returns nothing

Check `SEARCH_API_PATH` first. Empty is the kill switch, not a bug — it means the environment is
deliberately serving search from eagle-api's MongoDB:

```bash
curl -s https://eagle-test.apps.silver.devops.gov.bc.ca/api/config | jq .SEARCH_API_PATH
```

It is one field on the `Config` document, and it turns search over without a deploy. There is no
local search backend to run: demi-api is an Azure service behind a private endpoint, so pointing at
a deployed environment is the only option. See [[Eagle Search|Eagle-Search]].

## Building the Docker image

```bash
docker build -t eagle-public:local .
docker run -p 8080:8080 eagle-public:local   # http://localhost:8080
```

## Project layout (eagle-public, eagle-admin)

```
├── src/
│   ├── app/            # components, services, models
│   ├── assets/
│   ├── env.js          # runtime configuration
│   ├── index.html
│   └── main.ts
├── helm/               # Helm chart
├── .github/workflows/  # CI/CD
├── Dockerfile
├── angular.json
├── proxy.conf.js       # generated from env.js — do not edit
└── vitest.config.ts    # eagle-public only; eagle-admin uses Karma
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
