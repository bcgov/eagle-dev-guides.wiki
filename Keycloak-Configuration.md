# Keycloak Configuration

Authentication configuration for EPIC applications using BC Government's Common Sign-In Service (CSS).

## Overview

EPIC applications use Keycloak for authentication:

| Application | Client ID | Authentication |
|-------------|-----------|----------------|
| eagle-api | `eagle-api-console` | Backend JWT validation |
| eagle-admin | `eagle-admin-console` | Staff authentication (IDIR/BCeID) |
| eagle-public | None | No authentication (public website) |

**Keycloak Endpoints**:
- **Dev/Test**: `https://dev.loginproxy.gov.bc.ca/auth`
- **Prod**: `https://loginproxy.gov.bc.ca/auth`
- **Realm**: `eao-epic` (shared across all EPIC applications)

---

## Client ID Preservation Pattern

### Problem

Where `/api/config` is still served from the rproxy ConfigMap — test and prod — it returns the API's client ID (`eagle-api-console`), but eagle-admin needs its own (`eagle-admin-console`). In dev, eagle-api serves the payload and `KEYCLOAK_CLIENT_ID` is not in its allowlist at all, so nothing is returned to override. The preservation below is what makes both cases come out right.

### Solution

eagle-admin's ConfigService preserves `KEYCLOAK_CLIENT_ID` from env.js:

```typescript
// eagle-admin/src/app/services/config.service.ts
const preservedClientId = this._config().KEYCLOAK_CLIENT_ID;
this._config.set({ 
  ...this._config(), 
  ...apiConfig, 
  KEYCLOAK_CLIENT_ID: preservedClientId  // Don't use API's value
});
```

**Note**: eagle-public does NOT use Keycloak - it's a public website with no authentication.

---

## Helm Configuration

### eagle-api Helm Values

```yaml
# helm/eagle-api/values-dev.yaml
keycloak:
  enabled: true
  url: "https://dev.loginproxy.gov.bc.ca/auth"
  realm: eao-epic
  clientId: eagle-api-console
```

### Deployment Template Injection

Keycloak variables are set directly in deployment (NOT via ConfigMap):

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

---

## Production Configuration Override (eagle-admin)

### Production Issue: Built-in env.js with Incorrect URL

**Problem**: eagle-admin container image built with dev Keycloak URL hardcoded:
```javascript
// Wrong dev URL in built-in env.js
KEYCLOAK_URL: "https://dev.loginproxy.gov.bc.ca/auth"
```

**Solution**: Mount production env.js via ConfigMap

#### Create ConfigMap

```bash
oc create configmap eagle-admin-env-js \
  --from-literal=env.js='window.globalThis = {
  KEYCLOAK_URL: "https://loginproxy.gov.bc.ca/auth",
  KEYCLOAK_CLIENT_ID: "eagle-admin-console",
  API_LOCATION: "https://projects.eao.gov.bc.ca"
};' \
  -n 6cdc9e-prod
```

#### Mount in DeploymentConfig

```bash
# Edit eagle-admin DeploymentConfig
oc edit dc eagle-admin -n 6cdc9e-prod
```

Add volume and volumeMount:

```yaml
spec:
  template:
    spec:
      containers:
      - name: eagle-admin
        volumeMounts:
        - name: env-js-override
          mountPath: /app/env.js
          subPath: env.js
      volumes:
      - name: env-js-override
        configMap:
          name: eagle-admin-env-js
```

**Result**: Container loads production Keycloak configuration, ConfigService preserves `KEYCLOAK_CLIENT_ID`.

---

## Troubleshooting

### "Client not found" Error

**Cause**: Frontend is using wrong client ID

**Diagnosis**:
```javascript
// In browser console (eagle-admin)
ConfigService.config().KEYCLOAK_CLIENT_ID
// Should be: "eagle-admin-console"
// If showing: "eagle-api-console" → Client ID preservation is broken
```

**Fixes**:
1. **Check ConfigService**: Verify eagle-admin's ConfigService preserves `KEYCLOAK_CLIENT_ID` from env.js
2. **Check Image Version**: Older images may lack ConfigService fix - redeploy with latest test image
3. **Check ConfigMap**: In production, verify `eagle-admin-env-js` ConfigMap exists and is mounted

### "Page not found on Red Hat Single Sign-On"

**Cause**: Realm doesn't exist or incorrect URL

**Diagnosis**:
```bash
# Verify realm exists
curl https://dev.loginproxy.gov.bc.ca/auth/realms/eao-epic/.well-known/openid-configuration
```

### Token Validation Failures

**Diagnosis**:
```bash
# Check eagle-api logs for JWT errors
oc logs -n 6cdc9e-dev deployment/eagle-api | grep -i jwt

# Verify JWKS endpoint
curl https://dev.loginproxy.gov.bc.ca/auth/realms/eao-epic/protocol/openid-connect/certs
```

### All Admin Users Redirected to "Email for access" Page

**Symptom**: Every staff member (regardless of their actual roles) is shown the "You need to provide your email address for access" page immediately after login. The browser URL shows `/not-authorized`.

**Root cause**: CSS (BC Government Common Sign-In Service) removed `roles` from the Keycloak realm's **default client scopes**. As a result, JWTs are issued without `realm_access.roles`, so `isAuthorized()` in `keycloak.service.ts` always evaluates to `false` and every user is redirected.

**Diagnosis**:
```bash
# Decode the JWT a staff user receives and look for realm_access
# (Use jwt.io or browser DevTools → Application → Local Storage → keycloak token)
# Missing: "realm_access": {"roles": [...]} means roles scope was removed
```

**Fix applied in eagle-admin v2.4.3**: Explicitly request the `roles` scope in the Keycloak init call so it is always included regardless of CSS default scope configuration:

```typescript
// eagle-admin/src/app/services/keycloak.service.ts
this.keycloakAuth.init({
  onLoad: 'login-required',
  pkceMethod: 'S256',
  checkLoginIframe: false,
  scope: 'openid roles'   // ← explicit scope prevents CSS scope changes from locking out all users
});
```

**If this symptom recurs** after a CSS platform change, verify:
1. The `scope: 'openid roles'` line is present in `keycloakAuth.init()`
2. The `eagle-admin-console` Keycloak client still has the `roles` scope available (not deleted from the realm)
3. Contact CSS team if the `roles` scope has been removed at the realm level

### Redirect URI Mismatch

**Cause**: Keycloak client doesn't have correct redirect URI configured

**Fix**: Contact CSS team to add redirect URI to client configuration:
- Dev: `https://eagle-dev.apps.silver.devops.gov.bc.ca/admin/*`
- Prod: `https://projects.eao.gov.bc.ca/admin/*`

---

## Authorization Model

Authentication is shared (realm `eao-epic`), but Eagle and Track authorize very differently.

### Eagle — swagger scopes, with a global bypass

Protected routes declare `x-security-scopes` in `eagle-api/api/swagger/swagger.yaml`. Across the whole file there are only three distinct values:

| Scope | Endpoints |
|-------|-----------|
| `sysadmin` | 69 |
| `staff` | 55 |
| `project-system-admin` | 40 |

The check is a bypass, not a per-route grant (`api/helpers/auth.js:142`):

```js
var roleMatch = !currentScopes || currentScopes.length === 0 ||
                decodedToken.realm_access.roles.includes('sysadmin') ||
                decodedToken.realm_access.roles.includes('staff') ||
                currentScopes.some(role => decodedToken.realm_access.roles.includes(role));
```

`sysadmin` or `staff` satisfies **every** scoped endpoint regardless of what it asked for, so `project-system-admin` only matters for someone holding it and neither of the other two.

Roles are read from `realm_access.roles` only — client roles under `resource_access` are never consulted. A request with no token is synthesised as `realm_access.roles: ['public']` (`auth.js:106`), so public GETs succeed; writes and non-public paths 401.

**Document ACLs** are separate from endpoint scopes. Values observed across all 358 public projects:

| Value | Projects |
|-------|----------|
| `public` | 358 |
| `project-proponent`, `project-admin`, `system-eao`, `project-intake`, `project-team`, `project-system-admin` | 311 each |
| `sysadmin`, `staff` | 47 each |

Two ACL shapes: 311 projects carry the 7-role set, 47 carry only `{public, sysadmin, staff}` — a legacy pattern never migrated. Role strings that appear in `eagle-api` code but in no visible ACL: `project-doc-export`, `system-demi`, and `project-admin-staff` (which occurs once, in a dev-mode fake token, and looks like a typo'd blend of `project-admin` and `staff`).

> The authoritative realm role list is not public and was not read. Enumerating it needs a Keycloak admin-API call (`GET /admin/realms/eao-epic/roles`); a service-account credential exists as `KEYCLOAK_ADMIN_CLIENT` / `KEYCLOAK_ADMIN_SECRET` in secret `epictrack-api`, namespace `c72cba-test`. The ACL list above only covers publicly-readable projects, and `write`/`delete` arrays are stripped from the public projection entirely.

### Track — token at the resource, roles in the service

Two layers, unlike Eagle's single one.

**Layer 1 — authentication.** `@auth.require` (`epictrack-api/src/api/utils/auth.py`) wraps `flask_jwt_oidc`'s `requires_auth`, and sits on **170 endpoints across 51 resource files**. It validates the token and nothing else. Audience is `epictrack-web`, a public SPA client, so tokens only come from an interactive browser login — there is no client-credentials path.

**Layer 2 — authorization.** `check_auth(one_of_roles=…, work_id=…)` (`api/services/authorisation.py:16`) is called from ~24 **service** files, never from a resource. It tries three independent paths and 403s only if all fail:

| Path | Source of truth | Check |
|------|-----------------|-------|
| Keycloak role | the JWT | `realm_access.roles + resource_access[audience].roles` intersects the permitted set |
| Team membership | Postgres | token `email` → `staffs` → `staff_work_roles` for that `work_id` |
| Elevated role | Postgres | token `email` → `staffs` → `staff_elevated_roles` |

Two of the three hit the database, joined on the token's `email` claim — `staffs.email` is effectively an identity key, and a missing or mismatched staff row silently drops the user to Keycloak-roles-only.

Three separate role vocabularies (`api/utils/roles.py`), flattened into one string set by `_normalize_role`:

- **`Role`** (Keycloak): `view`, `create`, `edit`, `extended_edit`, `delete`, `manage_users`
- **`Membership`** (position on a work): `EPD`, `LEAD`, `ANALYST`, `FNCAIRT`, `TEAM_CO_LEAD`, `OTHER` as ints 1–6, plus `TEAM_MEMBER` as the string `'TEAM_MEMBER'`. The ints compare against `staff_work_roles.role_id`; the string is a wildcard meaning "on the team in any capacity".
- **`ElevatedRole`**: `MANAGE_FIRST_NATIONS`

The characteristic pattern is team-or-global:

```python
one_of_roles = (Membership.TEAM_MEMBER.value, KeycloakRole.EDIT.value)
authorisation.check_auth(one_of_roles=one_of_roles, work_id=work_id)
```

Escalation is by state, not endpoint: editing an already-approved work status drops the team option and demands `extended_edit` outright (`api/services/work_status.py:175`).

**Watch for**: the service layer is the only gate. A resource that reaches a DAO or aggregator directly, without going through a service method that opens with `_check_auth`, is authenticated but not authorized. `Auth.has_role` wraps `jwt.validate_roles` and has zero callers.

---

## Related Pages

- [[Configuration Management|Configuration-Management]] - ConfigService pattern
- [[API Architecture|API-Architecture]] - Backend authentication flow
- [[Project Data Models|Project-Data-Models]] - Track, Eagle and DEMI project schemas
- [[Troubleshooting]] - Common issues
