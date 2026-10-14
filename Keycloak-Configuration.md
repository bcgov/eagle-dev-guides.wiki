# Keycloak Configuration

Authentication and authorization reference for EPIC applications. Identity comes from BC
Government's Common Sign-In Service (CSS).

## Clients and endpoints

| Application | Client ID | Authentication |
|-------------|-----------|----------------|
| eagle-api | `eagle-api-console` | Backend JWT validation |
| eagle-admin | `eagle-admin-console` | Staff sign-in (IDIR/BCeID) |
| eagle-public | none | Public website, no authentication |
| epictrack-web | `epictrack-web` | Staff sign-in, public SPA client |

Realm `eao-epic` in every environment.

| Environment | Keycloak URL |
|-------------|--------------|
| Dev | `https://dev.loginproxy.gov.bc.ca/auth` |
| Test | `https://test.loginproxy.gov.bc.ca/auth` |
| Prod | `https://loginproxy.gov.bc.ca/auth` |

## eagle-api

Keycloak values come from the chart and are injected straight into the Deployment, not through a
ConfigMap:

```yaml
# helm/eagle-api/values-dev.yaml
keycloak:
  enabled: true
  url: "https://dev.loginproxy.gov.bc.ca/auth"
  realm: eao-epic
  clientId: eagle-api-console
```

```yaml
# helm/eagle-api/templates/deployment.yaml
{{- if .Values.keycloak.enabled }}
- name: SSO_ISSUER
  value: "{{ .Values.keycloak.url }}/realms/{{ .Values.keycloak.realm }}"
- name: SSO_JWKSURI
  value: "{{ .Values.keycloak.url }}/realms/{{ .Values.keycloak.realm }}/protocol/openid-connect/certs"
- name: KEYCLOAK_CLIENT_ID
  value: {{ .Values.keycloak.clientId }}
- name: KEYCLOAK_URL
  value: {{ .Values.keycloak.url }}
- name: KEYCLOAK_REALM
  value: {{ .Values.keycloak.realm }}
- name: KEYCLOAK_ENABLED
  value: "true"
{{- end }}
```

## eagle-admin

`KEYCLOAK_URL`, `KEYCLOAK_REALM` and `KEYCLOAK_ENABLED` come from `/api/config` at startup. The
client ID does not: `KEYCLOAK_CLIENT_ID` is not in the served key set, so eagle-admin keeps the
value its own `env.js` carries and merges everything else over the top.

```typescript
// eagle-admin/src/app/services/config.service.ts
const preservedClientId = this._config().KEYCLOAK_CLIENT_ID;
this._config.set({ ...this._config(), ...apiConfig, KEYCLOAK_CLIENT_ID: preservedClientId });
```

eagle-admin also rejects a `/api/config` response with no `KEYCLOAK_URL` or `KEYCLOAK_REALM`, and a
rejected fetch fails the boot rather than falling back — see
[[Configuration Management|Configuration-Management]].

The committed `env.js` carries dev values. Test and prod set the two values the served payload
cannot supply:

```javascript
window.__env.configEndpoint = true;
window.__env.KEYCLOAK_CLIENT_ID = 'eagle-admin-console';
```

On test and prod, the Azure deploy workflow stamps these values into `env.js` before upload
([[Deployment Pipeline|Deployment-Pipeline]]). The prod OpenShift chart mounts the same two values
from ConfigMap `eagle-admin-env-js` (`envJs.configMap`).

keycloak-js is initialized with an explicit scope, so a change to the realm's default client scopes
cannot silently drop roles from the token:

```typescript
// eagle-admin/src/app/services/keycloak.service.ts
this.keycloakAuth.init({
  onLoad: 'login-required',
  pkceMethod: 'S256',
  checkLoginIframe: false,
  scope: 'openid roles',
});
```

## Eagle authorization

Protected routes declare `x-security-scopes` in `eagle-api/api/swagger/swagger.yaml`. Three distinct
values across the whole file: `sysadmin`, `staff`, `project-system-admin`.

The check is a bypass, not a per-route grant. `hasRouteScope` in `api/helpers/auth.js` returns true
when the route declares no scopes, the caller holds a bypass role, or the caller holds one of the
route's scopes:

```js
const JWT_BYPASS_ROLES = ['sysadmin', 'staff'];

function hasRouteScope(routeScopes, callerScopes, bypassRoles) {
  return !routeScopes || routeScopes.length === 0 ||
    bypassRoles.some(role => callerScopes.includes(role)) ||
    routeScopes.some(role => callerScopes.includes(role));
}

// in verifyToken
var roleMatch = hasRouteScope(currentScopes, decodedToken.realm_access.roles, JWT_BYPASS_ROLES);
```

`sysadmin` or `staff` satisfies every scoped endpoint whatever it asked for, so
`project-system-admin` matters only to someone holding it and neither of the other two.

Roles are read from `realm_access.roles` only; client roles under `resource_access` are never
consulted. A request with no token is synthesised as `realm_access.roles: ['public']`, so public
GETs succeed and writes and non-public paths 401.

An `X-Api-Key` header matching `INTERNAL_API_KEY` (or `SMOKE_API_KEY`) is checked before the Bearer
token and synthesises `['project-admin-staff', 'project-team', 'public']`. Cron jobs and smoke tests
use it.

Document ACLs are a separate mechanism from endpoint scopes: each record carries `read`, `write` and
`delete` role arrays, and the public projection strips `write` and `delete` entirely.

The authoritative realm role list is not public. Enumerating it needs a Keycloak admin-API call
(`GET /admin/realms/eao-epic/roles`) with the service-account credential held in secret
`epictrack-api`, namespace `c72cba-test`.

## Track authorization

Track (`epictrack-api`) shares the realm but authorizes in two layers, unlike Eagle's one.

**Authentication.** `@auth.require` (`api/utils/auth.py`) wraps `flask_jwt_oidc`'s `requires_auth`
and sits on 170 endpoints across 47 resource files. It validates the token and nothing else. The
audience is `epictrack-web`, a public SPA client, so tokens only come from an interactive browser
login — there is no client-credentials path.

**Authorization.** `check_auth(one_of_roles=…, work_id=…)` (`api/services/authorisation.py`) is
called from 20 service files and from no resource. It tries three paths and 403s only if all fail.

| Path | Source of truth | Check |
|------|-----------------|-------|
| Keycloak role | the JWT | `realm_access.roles` plus `resource_access[audience].roles` intersects the permitted set |
| Team membership | Postgres | token `email_id` → `staffs` → `staff_work_roles` for that `work_id` |
| Elevated role | Postgres | token `email_id` → `staffs` → `staff_elevated_roles` |

Two of the three hit the database, joined on the token's `email_id` claim. `staffs.email` is
effectively an identity key, and a missing or mismatched staff row drops the user to
Keycloak-roles-only with no error.

Three role vocabularies (`api/utils/roles.py`), flattened into one string set by `_normalize_role`:

- `Role` (Keycloak): `view`, `create`, `edit`, `extended_edit`, `delete`, `manage_users`
- `Membership` (position on a work): `EPD`, `LEAD`, `ANALYST`, `FNCAIRT`, `OTHER`, `TEAM_CO_LEAD` as
  ints 1–6, plus `TEAM_MEMBER` as the string `'TEAM_MEMBER'`. The ints compare against
  `staff_work_roles.role_id`; the string is a wildcard meaning "on the team in any capacity".
- `ElevatedRole`: `MANAGE_FIRST_NATIONS`

The characteristic pattern is team-or-global:

```python
one_of_roles = (Membership.TEAM_MEMBER.value, KeycloakRole.EDIT.value)
authorisation.check_auth(one_of_roles=one_of_roles, work_id=work_id)
```

Escalation is by state, not by endpoint: editing an already-approved work status drops the team
option and demands `extended_edit` (`api/services/work_status.py`).

Two things to watch. The service layer is the only gate, so a resource that reaches a DAO or
aggregator without going through a service method that opens with `check_auth` is authenticated but
not authorized. And `action_context()` sets a flag that makes every nested `check_auth` return
`True` — event action cascades run on the system's behalf and can touch records the signed-in user
has no standalone permission on.

## Diagnosis

| Symptom | Cause | Check |
|---------|-------|-------|
| "Client not found" | Frontend sent the wrong client ID | In the eagle-admin console, `window.__configService.config().KEYCLOAK_CLIENT_ID` must read `eagle-admin-console`. `eagle-api-console` means the preservation is broken, or the served `env.js` lacks the value (on prod rolled back to OpenShift, the `eagle-admin-env-js` ConfigMap is missing) |
| "Page not found on Red Hat Single Sign-On" | Realm missing, or wrong URL | `curl https://dev.loginproxy.gov.bc.ca/auth/realms/eao-epic/.well-known/openid-configuration` |
| Token validation fails | JWKS unreachable, or issuer mismatch | `oc logs -n 6cdc9e-dev deployment/eagle-api \| grep -i jwt`, then `curl <keycloak-url>/realms/eao-epic/protocol/openid-connect/certs` |
| Every staff user lands on `/not-authorized` | JWT has no `realm_access.roles`, so `isAuthorized()` is always false | Decode the token. If `realm_access` is absent, confirm `scope: 'openid roles'` is still in `keycloakAuth.init()` and that the `roles` scope still exists on the realm; if it was removed at the realm level, contact CSS |
| Redirect URI mismatch | Client has no matching redirect URI | Ask CSS to add it: test `https://test.projects.eao.gov.bc.ca/admin/*`, prod `https://projects.eao.gov.bc.ca/admin/*` |

## Related Pages

- [[Configuration Management|Configuration-Management]] — ConfigService and `/api/config`
- [[API Architecture|API-Architecture]] — backend authentication flow
- [[Project Data Models|Project-Data-Models]] — Track, Eagle and DEMI project schemas
- [[Troubleshooting]] — common issues
