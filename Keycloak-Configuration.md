# Keycloak Configuration

Authentication and authorization reference for EPIC applications. Identity comes from BC
Government's Common Sign-In Service (CSS).

## Clients and endpoints

| Application | Client ID | Authentication |
|-------------|-----------|----------------|
| eagle-api | `eagle-api-console` | Backend JWT validation |
| eagle-admin | `eagle-admin-console` | Staff sign-in (IDIR/BCeID) |
| eagle-centre (test only) | `eagle-admin-console` | Staff sign-in, same client as eagle-admin |
| eagle-public | none | Public website, no authentication |
| epictrack-web | `epictrack-web` | Staff sign-in, public SPA client |

Realm `eao-epic` in every environment.

| Environment | Keycloak URL |
|-------------|--------------|
| Dev | `https://dev.loginproxy.gov.bc.ca/auth` |
| Test | `https://test.loginproxy.gov.bc.ca/auth` |
| Prod | `https://loginproxy.gov.bc.ca/auth` |

## eagle-api

Keycloak values come from the chart and go straight into the Deployment, not through a ConfigMap.
`helm/eagle-api/values-<env>.yaml` sets `keycloak.enabled`, `keycloak.url`, `keycloak.realm`
(`eao-epic`) and `keycloak.clientId` (`eagle-api-console`).

When `keycloak.enabled` is true, `helm/eagle-api/templates/deployment.yaml` sets these variables:

| Variable | Value |
|---|---|
| `SSO_ISSUER` | `<url>/realms/<realm>` |
| `SSO_JWKSURI` | `<url>/realms/<realm>/protocol/openid-connect/certs` |
| `KEYCLOAK_CLIENT_ID`, `KEYCLOAK_URL`, `KEYCLOAK_REALM` | `keycloak.clientId`, `keycloak.url`, `keycloak.realm` |
| `KEYCLOAK_ENABLED` | `"true"` |

## eagle-admin

Deployed, `KEYCLOAK_URL` and `KEYCLOAK_REALM` come from `/api/config` at startup. The served key set
includes `KEYCLOAK_CLIENT_ID`, but eagle-admin picks only the URL and realm from it. It keeps the
client id its own `env.js` carries (`eagle-admin/src/app/services/config.service.ts`).

Under `ng serve` eagle-admin keeps the `env.js` and `.env.local` values and skips the fetch. Deployed
builds are unchanged. See [[Frontend Environment Targets|Frontend-Environment-Targets]].

eagle-admin rejects a `/api/config` response with no `KEYCLOAK_URL` or `KEYCLOAK_REALM`, and a
rejected fetch fails the boot rather than falling back. See
[[Configuration Management|Configuration-Management]].

The committed `env.js` carries dev values. Test and prod set the two values the payload cannot supply:

```javascript
window.__env.configEndpoint = true;
window.__env.KEYCLOAK_CLIENT_ID = 'eagle-admin-console';
```

The Azure deploy workflow stamps them into `env.js` before upload
([[Deployment Pipeline|Deployment-Pipeline]]). The prod OpenShift chart mounts them from ConfigMap
`eagle-admin-env-js` (`envJs.configMap`).

`keycloak.service.ts` initializes keycloak-js with `onLoad: 'login-required'`, `pkceMethod: 'S256'`,
`checkLoginIframe: false` and `scope: 'openid roles'`. The explicit scope keeps a change to the
realm's default client scopes from dropping roles from the token.

## eagle-centre

eagle-centre is the staff app in `digitalspace/eagle-centre` (renamed from `eagle-demi-admin`). It
signs in with the existing client `eagle-admin-console` in realm `eao-epic`. It uses PKCE (`S256`),
`check-sso` and scope `openid roles`.

No new client is created for test, and nothing on `eagle-admin-console` is removed.

DEMI already accepts the client (`DEMI_ALLOWED_CLIENTS`) and its tokens carry the audience
`demi-api`. eagle-analytics lists it in `keycloakAllowedClients`.

eagle-centre is deployed on test only. Its endpoint host is
`eagle-centre-test-cubshzbydzescra2.a02.azurefd.net`
([[Front Door per-app split|Front-Door-Per-App-Split]]). Still to add on `eagle-admin-console` on test:
the redirect URI `https://eagle-centre-test-cubshzbydzescra2.a02.azurefd.net/*` and the web origin
`https://eagle-centre-test-cubshzbydzescra2.a02.azurefd.net`. The app is a browser client using
keycloak-js with PKCE, so its token request is cross-origin and needs the web origin. Neither is
added yet. The web origin may already be covered if the client's Web Origins holds `+`; this is
not checked. Redirect URIs are added by asking CSS, so this may be a ticket.

The app sends no IDP hint today. Sending `kc_idp_hint=idir` is planned for a later phase.

Prod is added with the prod rollout.

## Eagle authorization

Protected routes declare `x-security-scopes` in `eagle-api/api/swagger/swagger.yaml`. The file uses
three values: `sysadmin`, `staff`, `project-system-admin`.

The check is a bypass, not a per-route grant. `hasRouteScope` (`api/helpers/auth.js`) returns true
when any of these holds:

- The route declares no scopes.
- The caller holds a bypass role. `JWT_BYPASS_ROLES` is `['sysadmin', 'staff']`.
- The caller holds one of the route's scopes.

`sysadmin` or `staff` therefore satisfies every scoped endpoint. `project-system-admin` matters only
to someone holding it and neither of the other two.

Roles are read from `realm_access.roles` only; client roles under `resource_access` are never
consulted. A request with no token is synthesised as `realm_access.roles: ['public']`, so public
GETs succeed and writes and non-public paths 401.

An `X-Api-Key` header matching `INTERNAL_API_KEY` (or `SMOKE_API_KEY`) is checked before the Bearer
token and synthesises `['project-admin-staff', 'project-team', 'public']`. Cron jobs and smoke tests use it.

Document ACLs are a separate mechanism from endpoint scopes: each record carries `read`, `write` and
`delete` role arrays, and the public projection strips `write` and `delete` entirely.

The realm role list is not public. Enumerating it takes `GET /admin/realms/eao-epic/roles` with the
service-account credential in secret `epictrack-api`, namespace `c72cba-test`.

## Track authorization

Track (`epictrack-api`) shares the realm but authorizes in two layers, unlike Eagle's one.

**Authentication.** `@auth.require` (`api/utils/auth.py`) wraps `flask_jwt_oidc`'s `requires_auth`
and sits on 170 endpoints across 47 resource files, validating the token and nothing else.
The audience is `epictrack-web`, a public SPA client, so tokens come only from an interactive
browser login. There is no client-credentials path.

**Authorization.** `check_auth(one_of_roles=…, work_id=…)` (`api/services/authorisation.py`) is
called from 20 service files and from no resource. It tries three paths and 403s only if all fail.

| Path | Source of truth | Check |
|------|-----------------|-------|
| Keycloak role | the JWT | `realm_access.roles` plus `resource_access[audience].roles` intersects the permitted set |
| Team membership | Postgres | token `email_id` → `staffs` → `staff_work_roles` for that `work_id` |
| Elevated role | Postgres | token `email_id` → `staffs` → `staff_elevated_roles` |

Two of the three hit the database, joined on the token's `email_id` claim. A missing or mismatched
`staffs` row drops the user to Keycloak-roles-only with no error.

Three role vocabularies (`api/utils/roles.py`), flattened into one string set by `_normalize_role`:

- `Role` (Keycloak): `view`, `create`, `edit`, `extended_edit`, `delete`, `manage_users`
- `Membership` (position on a work): `EPD`, `LEAD`, `ANALYST`, `FNCAIRT`, `OTHER`, `TEAM_CO_LEAD` as
  ints 1–6, plus `TEAM_MEMBER` as the string `'TEAM_MEMBER'`. The ints compare against
  `staff_work_roles.role_id`; the string is a wildcard meaning "on the team in any capacity".
- `ElevatedRole`: `MANAGE_FIRST_NATIONS`

The characteristic call is team-or-global:
`check_auth(one_of_roles=(Membership.TEAM_MEMBER.value, KeycloakRole.EDIT.value), work_id=work_id)`.

Escalation is by state, not by endpoint: editing an already-approved work status drops the team
option and demands `extended_edit` (`api/services/work_status.py`).

The service layer is the only gate. A resource that reaches a DAO or aggregator without a
`check_auth` service call is authenticated but not authorized.

Event action cascades run inside
`action_context()`, which makes every nested `check_auth` return `True`. They can touch records the
signed-in user has no permission on.

## Diagnosis

| Symptom | Cause | Check |
|---------|-------|-------|
| "Client not found" | Frontend sent the wrong client ID | `window.__configService.config().KEYCLOAK_CLIENT_ID` in the eagle-admin console must read `eagle-admin-console`. `eagle-api-console` means the preservation is broken or the served `env.js` lacks the value (on prod rolled back to OpenShift: ConfigMap `eagle-admin-env-js` missing) |
| "Page not found on Red Hat Single Sign-On" | Realm missing, or wrong URL | `curl https://dev.loginproxy.gov.bc.ca/auth/realms/eao-epic/.well-known/openid-configuration` |
| Token validation fails | JWKS unreachable, or issuer mismatch | `oc logs -n 6cdc9e-dev deployment/eagle-api \| grep -i jwt`, then `curl <keycloak-url>/realms/eao-epic/protocol/openid-connect/certs` |
| Every staff user lands on `/not-authorized` | JWT has no `realm_access.roles`, so `isAuthorized()` is always false | Decode the token. If `realm_access` is absent, confirm `scope: 'openid roles'` is in `keycloakAuth.init()` and the `roles` scope exists on the realm; if the realm lost it, contact CSS |
| Redirect URI mismatch | Client has no matching redirect URI | Ask CSS to add it: test `https://test.projects.eao.gov.bc.ca/admin/*`, prod `https://projects.eao.gov.bc.ca/admin/*`. For eagle-centre, see [eagle-centre](#eagle-centre) |

## Related Pages

- [[Configuration Management|Configuration-Management]] — ConfigService and `/api/config`
- [[API Architecture|API-Architecture]] — backend authentication flow
- [[Project Data Models|Project-Data-Models]] — Track, Eagle and DEMI project schemas
- [[Troubleshooting]] — common issues
