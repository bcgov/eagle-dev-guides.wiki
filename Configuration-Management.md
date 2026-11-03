# Configuration Management

Runtime configuration for the EPIC frontends. Reference page.

`eagle-admin` reads its Keycloak settings from DEMI `/demi/api/config` and its site settings from
`/demi/api/config/public` (see [eagle-admin config via DEMI](#eagle-admin-config-via-demi)).
`eagle-public` fetches the public payload from `/demi-search/config` (see
[Public config via DEMI](#public-config-via-demi)). One build works in every environment: the build
bakes in only enough to reach the API, and the rest arrives at runtime.

## Where the payload comes from

eagle-api serves `/api/config` in dev, test and prod from one `Config` document in MongoDB. A config
change is an edit to that document, not a Helm deploy.

```mermaid
graph LR
    Mongo[("MongoDB<br/>_schemaName: Config")] --> API["eagle-api<br/>GET /api/config"]
    API --> Edge["Front Door<br/>route eagle-api, /api/*"]
    Edge --> Public["eagle-public"]
```

Propagation takes up to two minutes. eagle-api sends `max-age=60`, which the browser honours.

## Keys served

eagle-admin does not read this payload; its keys are in
[eagle-admin config via DEMI](#eagle-admin-config-via-demi).

`GET /api/config` returns up to 19 keys. Eighteen are listed as `PUBLIC_KEYS` in
`eagle-api/api/controllers/config.js`; `ANALYTICS_API_URL` is added by the controller.
`EXTENDED_PROJECT_PAGES` is present only when it is set.

| Key | Type | Meaning |
|-----|------|---------|
| `ENVIRONMENT` | string | `dev`, `test`, `prod` |
| `BANNER_COLOUR` | string | CSS class: `red`, `orange`, `yellow`, `green`, `purple`, or empty |
| `LOG_LEVEL` | number | 0 All, 1 Debug, 2 Info, 3 Warn, 4 Error |
| `API_PATH` | string | API route prefix, default `/api`. eagle-admin does not take it from the payload |
| `SEARCH_API_PATH` | string | eagle-public base path for every public read. Empty means `/demi-search` |
| `ADMIN_PATH` | string | Admin frontend path, default `/admin/` |
| `CONTENT_SEARCH` | boolean | Gates eagle-public's Document Content tab. No default, so absent unless a Config row sets it |
| `ACCESS_GATE` | boolean | Tells eagle-public to show a password curtain before the app. See [Access gate](#access-gate) below |
| `KEYCLOAK_URL` | string | Keycloak server URL |
| `KEYCLOAK_REALM` | string | Keycloak realm, `eao-epic` |
| `KEYCLOAK_ENABLED` | boolean | Enable authentication |
| `ANALYTICS_API_URL` | string | Always empty string. Retirement shim: keeps the retired penguin-analytics client off in frontends whose `env.js` still bakes in `/analytics`. Goes away once eagle-public reaches v3.0.0 |
| `EAGLE_ANALYTICS_URL` | string | eagle-analytics endpoint, `/api/usage` on deployed environments |
| `CENTRE_API_URL` | string | EPIC.centre API base URL. eagle-admin takes its own from `env.js`, stamped per environment, and records a signed-in IDIR user's last access there. Empty means no call |
| `SURVEY_URL` | string | External survey link |
| `SHOW_SURVEY_BANNER` | boolean | Display the survey banner |
| `APPINSIGHTS_CONNECTION_STRING` | string | Application Insights connection string, loaded by eagle-public and eagle-admin browser telemetry (eagle-admin reads it from DEMI `/config/public`). Empty default turns telemetry off. See [[Error Logging|Error-Logging]] |
| `DEMI_PROJECTS_PATH` | string | Base path for DEMI project phases, short URL, and EA certificate lookups, `<path>/<projectId>`. Empty default, eagle-public issues no request |
| `EXTENDED_PROJECT_PAGES` | object | Turns on an extended project page on the public site. Shape `{ "<24 lower-case hex project id>": "<content key>" }`, at most 50 entries. Content keys use `a-z`, `0-9` and `-`, 1 to 40 characters. Absent or `{}` means no project has one. A malformed value is dropped, so the page stays off, and eagle-api logs a warning. The site bundles the page content and picks it by content key. The value is served without sign-in, so list only projects that are already published |

The Angular eagle-public line's `getSearchApiPath()` returns `/demi-search` when `SEARCH_API_PATH` is empty or unset.
There is no eagle-api fallback. See [[Eagle Search|Eagle-Search]].

`DEMI_API_PATH` is the base path for DEMI's native read routes. eagle-admin and the eagle-public React
line read it, and an empty or unset value means `/demi/api`. eagle-admin's `env.js` sets it to
`/demi/api`. The eagle-api `Config` model does not serve it, so eagle-public uses the default.

Three keys are deliberately absent from the model and are never served:

| Key | Why |
|-----|-----|
| `API_LOCATION` | The frontend bootstraps from it, so a served value would fight the one baked into `env.js` |
| `KEYCLOAK_CLIENT_ID` | eagle-admin keeps its own from `env.js`; eagle-public has no Keycloak |
| `ENGAGE_API_URL` | No consumer in either frontend |

## Public config via DEMI

eagle-public reads its config from DEMI, not eagle-api. `env.js`'s `CONFIG_PATH` names the URL; empty
means `/demi-search/config`, and the deploy workflows set it to that value.

```
MongoDB `Config` document → eagle-api GET /api/config
  → PUT /eagle/config/public (eagle-api mirrors on change)
  → DEMI Cosmos `config` container, item `public`
  → GET /api/config/public → Front Door /demi-search/config → eagle-public
```

Fetch order in `fetchRemoteConfig()` (`src/app/services/config.service.ts` on `develop`):

1. Up to 3 attempts, 12 s timeout each, with a growing pause between them. The body must carry
   `ENVIRONMENT` and a boolean `ACCESS_GATE`, or it counts as a failure. A partial payload would
   leave `ACCESS_GATE` unset and drop the access curtain.
2. After the third failure the app shows an "EPIC is temporarily unavailable" page. There is no
   `env.js` or eagle-api fallback.

DEMI's copy follows eagle-api automatically. `GET /api/config` has no write controller of its own —
a hand edit in Mongo is the only way the document changes — so the mirror hangs off that read path:
each pod compares the payload it just served against the last one it pushed, and on a change (or on
the first read after the pod starts) it calls `PUT /eagle/config/public` with the new payload. The
request that triggered it does not wait on this push. A push that DEMI
rejects is retried on a later read, after the pod backs off for 60 s. The mirror is dark — no
attempt, no error — when `DEMI_API_BASE` or `DEMI_APIM_KEY` is unset.

`DEMI_PUSH_OPT_IN_KINDS` is a separate eagle-api setting for record pushes. It is a comma-separated
list of DEMI route segments (`users`, `groups`, `inspections`, `inspection-elements`,
`inspection-items`), unset by default, that turns on the push after a write for each listed kind.
See [[Eagle DEMI|Eagle-DEMI]], Eagle push contract.

Editing the Mongo `Config` document needs no follow-up step. The next read of `/api/config`
carries the change to DEMI, whether from a frontend, a health check or `curl`.

`npm run db:seed-public-config` in eagle-demi bootstraps the document before the first push and forces
it back to eagle-api's live payload. The command is in the eagle-demi wiki `Seeding` page; the
endpoint is in [[Eagle DEMI|Eagle-DEMI]].

A missing or unseeded document answers `503` with `Cache-Control: no-store` rather than a default
payload, so a hole in DEMI closes the access curtain instead of opening it. eagle-public shows the
unavailable page until the document exists.

## eagle-admin config via DEMI

eagle-admin merges three sources, later ones winning: `src/env.js`, DEMI `/demi/api/config/public`,
DEMI `/demi/api/config`. `DEMI_API_PATH` in `env.js` (`/demi/api`) is the base. Only the keys below
are taken from each DEMI answer; everything else in it is ignored.

| Key | Source |
|-----|--------|
| `KEYCLOAK_URL`, `KEYCLOAK_REALM` | DEMI `/demi/api/config` |
| `BANNER_COLOUR`, `EAGLE_ANALYTICS_URL`, `APPINSIGHTS_CONNECTION_STRING` | DEMI `/demi/api/config/public` |
| `ENVIRONMENT`, `logLevel`, `CENTRE_API_URL` | `env.js` only, stamped per environment |
| `KEYCLOAK_CLIENT_ID`, `KEYCLOAK_ENABLED`, `DEMI_API_PATH` | `env.js` only |

`BANNER_COLOUR` is also stamped into `env.js`. That value shows when `/config/public` is down.

`scripts/azure-static.sh stamp <test|prod>` runs before `yarn build`. It writes the per-environment
lines from `stamped_lines`. The committed `env.js` already holds `configEndpoint = true`, so the step
does not set it, and `ENVIRONMENT` is already `test`:

| Line | test | prod |
|------|------|------|
| `ENVIRONMENT` | `test` | `prod` |
| `logLevel` | 0 | 4 |
| `BANNER_COLOUR` | `orange` | empty |
| `CENTRE_API_URL` | the test centre-api URL | empty, no call |

`scripts/azure-static.sh smoke <test|prod>` reads `/demi/api/config` on the live site. It fails when
`KEYCLOAK_URL` or `KEYCLOAK_REALM` is missing, or when `KEYCLOAK_URL` is not the environment's
(`https://test.loginproxy.gov.bc.ca/auth` on test, `https://loginproxy.gov.bc.ca/auth` on prod). It
also fails when `/demi/api/config/public` lacks a non-null `BANNER_COLOUR`, `EAGLE_ANALYTICS_URL` or
`APPINSIGHTS_CONNECTION_STRING`.

There is no login page. When the user is not signed in, the auth guard starts a Keycloak login with
the IDIR hint.

## Access gate

`ACCESS_GATE: true` makes eagle-public render a password curtain instead of the app until a gate
endpoint accepts a password: eagle-public posts to `POST /demi-search/gate`. eagle-admin has no
curtain. The eagle-api endpoint `POST /api/public/gate` compares the posted password to
`ACCESS_GATE_PASSWORD` (an environment variable, never served in the config payload) and returns
204 on match, 401 on mismatch, 404 if `ACCESS_GATE_PASSWORD` is unset — so the route's existence
is not advertised on prod, which runs no gate. The endpoint carries no `security` block; the global
`/api` rate limiter is what bounds password guessing.

## eagle-api edge and sitemap settings

| Setting | Where | Meaning |
|---|---|---|
| `directRoute.edgeOnly` | Helm value, `values-<env>.yaml` | `true` sets `EDGE_ONLY_HOST` from `directRoute.host`. Needs `directRoute.host` and `secrets.frontDoorId`, or the chart fails. `true` on test; `false` on prod until the rollout |
| `EDGE_ONLY_HOST` | Environment variable | Direct Route host to protect. Empty turns the gate off |
| `FRONT_DOOR_ID` | Environment variable, Secret `eagle-api-front-door` | Front Door profile id. Requests to `EDGE_ONLY_HOST` without a matching `X-Azure-FDID` get 403, except `/api/health`. Also keys the rate limiter |
| `directRoute.edgeOnlyMode` | Helm value, `values-<env>.yaml` | `enforce` (default) or `log`. Rendered only when `directRoute.edgeOnly` is `true`; `helm template` fails on any other value. Prod sets `log` with `edgeOnly: false` until the rollout |
| `EDGE_ONLY_MODE` | Environment variable | `enforce` answers 403. `log` serves the request and records it. Unset or any other value means `enforce`. Every refusal in both modes is logged as App Insights event `edge-gate-refusal` (`path`, `host`, `mode`) |
| `PUBLIC_SITE_URL` | Environment variable | Base URL in `GET /api/public/sitemap.xml`. Default `https://projects.eao.gov.bc.ca` |

How the gate fits the edge: [[Front Door Per-App Split|Front-Door-Per-App-Split]].

## Changing a value

Edit the single `_schemaName: 'Config'` document in the environment's MongoDB. No pod restart.

```bash
oc --context epic-dev port-forward -n 6cdc9e-dev svc/eagle-api-mongodb 27017:27017
```

Verify, allowing up to two minutes for the caches:

```bash
curl -s https://eagle-dev.apps.silver.devops.gov.bc.ca/api/config | jq .
```

## Turning off extended project pages

1. Set `EXTENDED_PROJECT_PAGES` to `{}` in the `_schemaName: 'Config'` document, as in
   [Changing a value](#changing-a-value).
2. Request `GET /api/config` on eagle-api. The pod that answers compares the payload with the one
   it last pushed and sends the change to DEMI. If a cache answers, repeat the
   request after 60 seconds.
3. Request DEMI `GET /api/config/public`. The project id is gone from `EXTENDED_PROJECT_PAGES`.
   DEMI sends `max-age=60`, so allow up to 60 seconds.

Removing the key from the document has the same effect.

## Adding a key

1. `eagle-api` — add it to the schema in `api/helpers/models/config.js` **and** to `PUBLIC_KEYS` in
   `api/controllers/config.js`.
2. `eagle-admin` — only if admin should read it: add it to the `EnvConfig` interface and to
   `SITE_KEYS` in `config.service.ts`. It then arrives from DEMI `/config/public`.
3. `eagle-public` — add it to the `EnvConfig` interface in `config.service.ts`.
4. Update this page.

Step 1 is two edits on purpose. `/api/config` is unauthenticated, so the key set is declared twice:
the schema drops undeclared fields on write, the controller's allowlist drops them on read. A key
added to the collection is published only once it appears in both. That is what stops an operator
pasting a secret into the document and having it served to the public.

Choose the schema default carefully — it is a served value, not a fallback. The controller hydrates
the document rather than using `.lean()`, so a key the stored document lacks answers with its
declared default, and the frontends merge the payload over `env.js` with the server winning. A
careless default overwrites whatever the build baked in.

## ConfigService

Both frontends load config in two phases. The phase 2 source differs.

Phase 1, `env.js`, synchronous — the values a `<script>` tag already put on `window`:

```typescript
this._config.set({ ...(window.__env || {}) });
```

Phase 2, DEMI `/demi/api/config` and `/demi/api/config/public` (eagle-admin) or `/demi-search/config` (eagle-public), awaited, and only when the build turned it on:

```typescript
if (this._config().configEndpoint === true) {
  await this.fetchRemoteConfig();   // merges over env.js, server wins
}
```

The build flips `configEndpoint`. For eagle-public the Dockerfile does it:

```dockerfile
RUN sed -i 's/configEndpoint = false/configEndpoint = true/' src/env.js
```

For eagle-admin, `azure-static.sh stamp` does it, as in
[eagle-admin config via DEMI](#eagle-admin-config-via-demi).

`init()` is `async` and the app initializer awaits it, so this blocks bootstrap. That is deliberate:
analytics and Keycloak have to start with the environment's real values rather than the build's
defaults. The fetch carries `AbortSignal.timeout(5000)`, so the worst case is five seconds to first
paint.

### The two frontends handle failure differently

In **eagle-public** a timeout or non-2xx is caught, logged, and `env.js` defaults stand. `init()`
resolves and the app renders. Public is unauthenticated and its `env.js` defaults are relative paths
that stay correct, so a config outage costs a stale banner rather than a blank page. A rendered page
therefore proves nothing about whether config arrived; see
[[Did config reach the app?|Troubleshooting#did-config-reach-the-app]].

In **eagle-admin** the two requests fail differently. A failed `/demi/api/config` (timeout, non-2xx,
or a 200 with no `KEYCLOAK_URL` or `KEYCLOAK_REALM`) throws, `init()` rejects, `bootstrapApplication`
never completes, and the page shows one `role="alert"` sentence. Admin cannot fall back safely: its
`env.js` carries the dev `KEYCLOAK_URL`, so a swallowed failure would boot on the dev identity
provider. A failed `/demi/api/config/public` is logged and the stamped `env.js` values stand, so
the banner and telemetry fall back and the app still boots.

eagle-admin preserves its own `KEYCLOAK_CLIENT_ID` from `env.js` rather than accepting the server's.
See [[Keycloak Configuration|Keycloak-Configuration]].

eagle-admin starts loading its List rows from DEMI at the end of `init()`, in the background, while Keycloak initialises.

## Local development

Locally eagle-admin reads `env.js` directly, and `proxy.conf.js` reads `API_LOCATION` out of the
same file to build the dev-server proxy rules. eagle-public (React) proxies in `vite.config.ts` and
ignores `API_LOCATION` in `env.js`. Full setup is in [[Local Development|Local-Development]].

## Troubleshooting

Symptoms and fixes: [[Config not updating|Troubleshooting#config-not-updating]], [[Did config reach the app?|Troubleshooting#did-config-reach-the-app]] and [[env.js caching|Troubleshooting#envjs-caching]].

## Related Pages

- [[Keycloak Configuration|Keycloak-Configuration]] — authentication setup
- [[Local Development|Local-Development]] — running the frontends locally
- [[Front Door Per-App Split|Front-Door-Per-App-Split]] — how `/api/config` reaches eagle-api
- [[Analytics Architecture|Analytics-Architecture]] — tracking and privacy
- [[Eagle DEMI|Eagle-DEMI]] — DEMI's own config store and its `/config/public` endpoint
