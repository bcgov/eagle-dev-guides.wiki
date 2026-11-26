# Frontend Environment Targets

The frontend dev servers read `.env.local` to pick a Keycloak realm and the API hosts their proxies forward to. With no file they use the test environment. Setup steps are in [[Local Development|Local-Development]].

## Set up

Copy the product's `.env.example` to `.env.local` and restart the dev server. eagle-notify keeps both files in `web/`.

| Product | Start command | Reads |
|---------|---------------|-------|
| eagle-admin | `yarn start` | Keycloak, `EAGLE_API_TARGET`, `DEMI_API_TARGET` |
| eagle-demi-admin | `yarn dev` | Keycloak, `DEMI_API_TARGET`, `NOTIFY_API_TARGET` |
| eagle-notify web | `yarn dev` | Keycloak, `NOTIFY_API_TARGET` |
| eagle-public | `yarn start` | `DEMI_API_TARGET`, `NOTIFY_API_TARGET`, `API_LOCATION` |

A variable set in the shell wins over `.env.local`, and a missing line keeps the test value. Builds never read the file.

eagle-admin needs `yarn start`, not bare `ng serve`, because the script writes the `env.js` the dev server serves.

## Variables

| Variable | Meaning | Test default |
|----------|---------|--------------|
| `KEYCLOAK_URL` | Keycloak base URL, `/auth` included | `https://test.loginproxy.gov.bc.ca/auth` |
| `KEYCLOAK_REALM` | Keycloak realm | `eao-epic` |
| `EAGLE_API_TARGET` | eagle-admin `/api` and `/analytics` origin | `API_LOCATION` in `src/env.js`, the eagle-test host |
| `DEMI_API_TARGET` | DEMI gateway origin, no path | `https://demi-apim-test.azure-api.net` |
| `NOTIFY_API_TARGET` | eagle-notify API origin, no path | `https://notify-api-test.azurewebsites.net` |
| `API_LOCATION` | eagle-public only: one edge host for `/demi-search`, for parity runs | unset |

The Keycloak client id is not a variable. It stays in `env.js` because it does not differ by environment.

## Hosts

Pick every line from one column. The Keycloak realm is `eao-epic` in every environment.

| Variable | dev | test | prod |
|----------|-----|------|-------------------|
| `KEYCLOAK_URL` | `https://dev.loginproxy.gov.bc.ca/auth` | `https://test.loginproxy.gov.bc.ca/auth` | `https://loginproxy.gov.bc.ca/auth` |
| `DEMI_API_TARGET` | none | `https://demi-apim-test.azure-api.net` | `https://demi-apim-prod.azure-api.net` |
| `NOTIFY_API_TARGET` | none, dev uses the test host | `https://notify-api-test.azurewebsites.net` | `https://epic-notify-api-prod.azurewebsites.net`, Function App exists, no API deployed |
| `EAGLE_API_TARGET` | `https://eagle-dev.apps.silver.devops.gov.bc.ca` | `https://eagle-test.apps.silver.devops.gov.bc.ca` | `https://eagle-api-6cdc9e-prod.apps.silver.devops.gov.bc.ca` |
| `API_LOCATION` | none | `https://test.projects.eao.gov.bc.ca` | `https://projects.eao.gov.bc.ca` |

DEMI has no dev instance, so eagle-admin cannot run fully on dev. Its `/demi/api` has no dev target, and dev tokens get 401 from DEMI test.

Prod is live data, and writes are real. A prod token with prod targets edits real DEMI records and sends real notify mail.

The prod `eagle-admin-console` client, used by eagle-admin, lists no localhost redirect. eagle-demi-admin has no prod deployment and uses the test realm only. Sign-in from a dev server fails until a Keycloak admin adds `http://localhost:4200/*` to it. The prod `epic-notify` client lists no localhost redirect either. The dev and test `eagle-admin-console` clients accept `http://localhost:4200/*`.

Every `.env.example` carries the prod lines commented out.

## Match Keycloak and API

Keycloak and API lines name the same environment. A token from one realm gets 401 from another environment's API.

Sign-in needs `http://localhost:4200/*` as a redirect URI on the client in the realm you choose. See [[Keycloak Configuration|Keycloak-Configuration]] for the clients. All four dev servers use port 4200, so run one at a time.

A local backend must trust the realm you sign in with.

| Backend | Local address |
|---------|---------------|
| eagle-demi, eagle-notify | `http://localhost:7071` |
| eagle-api | `http://localhost:3000` |

## Proxy rules

Each dev server sends the paths below to the matching target.

| Product | Path | Target | Rewrite |
|---------|------|--------|---------|
| eagle-admin | `/api`, `/analytics` | `EAGLE_API_TARGET` | none |
| eagle-admin | `/demi/api` | `DEMI_API_TARGET` | to `/api` |
| eagle-demi-admin | `/api` | `DEMI_API_TARGET` | none |
| eagle-demi-admin | `/notify-api` | `NOTIFY_API_TARGET` | prefix removed |
| eagle-notify web | `/api` | `NOTIFY_API_TARGET` | none |
| eagle-public | `/notify-api` | `NOTIFY_API_TARGET` | prefix removed |
| eagle-public | `/demi-projects` | `DEMI_API_TARGET` | to `/api/projects` |
| eagle-public | `/demi/api` | `DEMI_API_TARGET` | to `/api` |
| eagle-public | `/demi-search` | `DEMI_API_TARGET`, or `API_LOCATION` when set | with `API_LOCATION`: none. With `DEMI_API_TARGET`: to `/api`; `/demi-search/config` to `/api/config/public` |

The eagle-public `/demi` paths go straight to the gateway, because it answers them anonymously. `API_LOCATION` in `src/env.js` changes no proxy target, and nothing proxies `/api`.

eagle-admin gives `/api` and `/analytics` a 350-second socket timeout so the dev server does not cut off long document extraction calls.

Do not add `http://localhost:4200` to the search API's CORS allowlist to work around a missing rule. `siteConfig.cors` is a whole-collection PUT on a live API. The entry would let anything on any developer's machine call it.

## eagle-admin config

With `configEndpoint = true`, eagle-admin fetches its config from DEMI and those values win over `env.js`. With `false` it uses `env.js` alone.

Under `yarn start` the app takes the Keycloak values from `.env.local` and never fetches them from DEMI `/config`. It also drops `EAGLE_ANALYTICS_URL` and `APPINSIGHTS_CONNECTION_STRING` from the DEMI answer, so `env.js` keeps its empty values. See [[Keycloak Configuration|Keycloak-Configuration]] for the deployed path.
