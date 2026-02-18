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

The `/api/config` endpoint returns the API's client ID (`eagle-api-console`), but eagle-admin needs its own (`eagle-admin-console`).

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

**Fix**: Check eagle-admin's ConfigService is preserving `KEYCLOAK_CLIENT_ID` from env.js.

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

### Redirect URI Mismatch

**Cause**: Keycloak client doesn't have correct redirect URI configured

**Fix**: Contact CSS team to add redirect URI to client configuration:
- Dev: `https://eagle-dev.apps.silver.devops.gov.bc.ca/admin/*`
- Prod: `https://projects.eao.gov.bc.ca/admin/*`

---

## Related Pages

- [[Configuration Management|Configuration-Management]] - ConfigService pattern
- [[API Architecture|API-Architecture]] - Backend authentication flow
- [[Troubleshooting]] - Common issues
