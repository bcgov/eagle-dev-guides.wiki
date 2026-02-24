# Helm Charts

This document describes the Helm chart implementation for eagle-public, eagle-admin, and eagle-api deployments on OpenShift.

## Overview

All Eagle applications (eagle-public, eagle-admin, and eagle-api) use Helm charts for Kubernetes deployment management. Helm provides:
- **Version-controlled infrastructure** - Chart changes tracked in Git
- **Environment-specific configuration** - Values files for dev/test/prod
- **Declarative deployments** - Desired state defined in YAML
- **Easy rollbacks** - `helm rollback` to previous revisions

**Note**: eagle-api was migrated from DeploymentConfig to Helm in February 2026 as part of Node.js 22 upgrade and security hardening.

## Chart Structure

```
helm/eagle-{public|admin}/
├── Chart.yaml              # Chart metadata (name, version)
├── values.yaml             # Default values
├── values-dev.yaml         # Dev environment overrides
├── values-test.yaml        # Test environment overrides  
├── values-prod.yaml        # Prod environment overrides
└── templates/
    ├── _helpers.tpl        # Template helper functions
    ├── deployment.yaml     # Deployment resource
    ├── service.yaml        # Service resource
    ├── route.yaml          # OpenShift Route resource
    └── hpa.yaml            # HorizontalPodAutoscaler (optional)
```

## Values Reference

### Common Values (`values.yaml`)

```yaml
# Application name
nameOverride: ""
fullnameOverride: ""

# Container image configuration
image:
  repository: image-registry.openshift-image-registry.svc:5000/6cdc9e-tools/eagle-public
  tag: dev
  pullPolicy: Always

# Replica count
replicaCount: 2

# Resource limits
resources:
  limits:
    cpu: 200m
    memory: 256Mi
  requests:
    cpu: 50m
    memory: 128Mi

# Service configuration
service:
  type: ClusterIP
  port: 8080

# Route configuration (OpenShift)
route:
  enabled: true
  host: ""                    # Auto-generated if empty
  path: /                     # URL path prefix
  tls:
    termination: edge
    insecureEdgeTerminationPolicy: Redirect

# Liveness and readiness probes
probes:
  liveness:
    path: /health
    initialDelaySeconds: 10
    periodSeconds: 10
  readiness:
    path: /health
    initialDelaySeconds: 5
    periodSeconds: 5
```

### MongoDB Configuration (eagle-api only)

eagle-api includes MongoDB deployment when enabled:

```yaml
mongodb:
  enabled: false              # Default false for local dev
  image:
    repository: image-registry.openshift-image-registry.svc:5000/6cdc9e-tools/mongodb-44
    tag: latest
  existingSecret: eagle-api-mongodb
  persistence:
    existingClaim: eagle-api-mongodb-data  # Adopts existing PVC
  resources:
    limits:
      cpu: 500m
      memory: 1Gi
```

**Health Probes**: Use `tcpSocket` (NOT `exec`) to prevent zombie processes:
```yaml
readinessProbe:
  tcpSocket:
    port: 27017
  initialDelaySeconds: 5
```

### Environment Overrides

#### Dev (`values-dev.yaml`)
```yaml
image:
  tag: dev

replicaCount: 2

# eagle-api: Enable MongoDB in OpenShift
mongodb:
  enabled: true

resources:
  limits:
    cpu: 250m
    memory: 256Mi
  requests:
    cpu: 50m
    memory: 128Mi

route:
  host: eagle-dev.apps.silver.devops.gov.bc.ca
```

#### Test (`values-test.yaml`)
```yaml
image:
  tag: test

replicaCount: 2

resources:
  limits:
    cpu: 250m
    memory: 256Mi
  requests:
    cpu: 50m
    memory: 128Mi

route:
  host: eagle-test.apps.silver.devops.gov.bc.ca
```

#### Prod (`values-prod.yaml`)
```yaml
image:
  tag: prod

replicaCount: 3

resources:
  limits:
    cpu: 1000m
    memory: 1Gi
  requests:
    cpu: 250m
    memory: 512Mi

autoscaling:
  enabled: true
  minReplicas: 3
  maxReplicas: 6
  targetCPUUtilizationPercentage: 70

route:
  host: projects.eao.gov.bc.ca
```

## Common Operations

### Install/Upgrade

```bash
# Deploy to dev
helm upgrade --install eagle-public ./helm/eagle-public \
  --namespace 6cdc9e-dev \
  --values ./helm/eagle-public/values-dev.yaml \
  --set image.tag=dev \
  --wait --timeout=5m

# Deploy to test with specific version
helm upgrade --install eagle-public ./helm/eagle-public \
  --namespace 6cdc9e-test \
  --values ./helm/eagle-public/values-test.yaml \
  --set image.tag=v1.2.3 \
  --wait --timeout=5m
```

### Check Status

```bash
# List releases
helm list -n 6cdc9e-dev

# Get release info
helm status eagle-public -n 6cdc9e-dev

# Get deployed values
helm get values eagle-public -n 6cdc9e-dev
```

### Rollback

```bash
# List revision history
helm history eagle-public -n 6cdc9e-dev

# Rollback to previous revision
helm rollback eagle-public -n 6cdc9e-dev

# Rollback to specific revision
helm rollback eagle-public 3 -n 6cdc9e-dev
```

### Dry Run / Debug

```bash
# Preview what would be deployed
helm upgrade --install eagle-public ./helm/eagle-public \
  --namespace 6cdc9e-dev \
  --values ./helm/eagle-public/values-dev.yaml \
  --dry-run --debug
```

## First-Time Helm Adoption

If the environment has existing resources (Service, Route) not managed by Helm, you must adopt them before Helm can manage them.

### Symptoms
```
Error: Unable to continue with install: Service "eagle-admin" in namespace 
"6cdc9e-dev" exists and cannot be imported into the current release: 
invalid ownership metadata; label validation error: missing key 
"app.kubernetes.io/managed-by": must be set to "Helm"
```

### Solution

1. **Label and annotate existing Service**:
```bash
oc annotate service eagle-admin -n 6cdc9e-dev \
  meta.helm.sh/release-name=eagle-admin \
  meta.helm.sh/release-namespace=6cdc9e-dev \
  --overwrite

oc label service eagle-admin -n 6cdc9e-dev \
  app.kubernetes.io/managed-by=Helm \
  app.kubernetes.io/name=eagle-admin \
  app.kubernetes.io/instance=eagle-admin \
  --overwrite
```

2. **Label and annotate existing Route**:
```bash
oc annotate route eagle-admin -n 6cdc9e-dev \
  meta.helm.sh/release-name=eagle-admin \
  meta.helm.sh/release-namespace=6cdc9e-dev \
  --overwrite

oc label route eagle-admin -n 6cdc9e-dev \
  app.kubernetes.io/managed-by=Helm \
  app.kubernetes.io/name=eagle-admin \
  app.kubernetes.io/instance=eagle-admin \
  --overwrite
```

3. **Run Helm install**:
```bash
helm upgrade --install eagle-admin ./helm/eagle-admin \
  --namespace 6cdc9e-dev \
  --values ./helm/eagle-admin/values-dev.yaml \
  --set image.tag=dev \
  --wait --timeout=5m
```

4. **Delete legacy DeploymentConfig** (after verifying Helm deploy works):
```bash
oc delete deploymentconfig eagle-admin -n 6cdc9e-dev
```

## Template Details

### Deployment Template

Key features of the deployment template:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: {{ include "eagle.fullname" . }}
  labels:
    {{- include "eagle.labels" . | nindent 4 }}
spec:
  replicas: {{ .Values.replicaCount }}
  selector:
    matchLabels:
      {{- include "eagle.selectorLabels" . | nindent 6 }}
  template:
    metadata:
      labels:
        {{- include "eagle.selectorLabels" . | nindent 8 }}
    spec:
      containers:
        - name: {{ .Chart.Name }}
          image: "{{ .Values.image.repository }}:{{ .Values.image.tag }}"
          imagePullPolicy: {{ .Values.image.pullPolicy }}
          ports:
            - containerPort: {{ .Values.service.port }}
          resources:
            {{- toYaml .Values.resources | nindent 12 }}
          livenessProbe:
            httpGet:
              path: {{ .Values.probes.liveness.path }}
              port: {{ .Values.service.port }}
          readinessProbe:
            httpGet:
              path: {{ .Values.probes.readiness.path }}
              port: {{ .Values.service.port }}
```

### Route Template (OpenShift)

```yaml
{{- if .Values.route.enabled }}
apiVersion: route.openshift.io/v1
kind: Route
metadata:
  name: {{ include "eagle.fullname" . }}
  labels:
    {{- include "eagle.labels" . | nindent 4 }}
spec:
  {{- if .Values.route.host }}
  host: {{ .Values.route.host }}
  {{- end }}
  path: {{ .Values.route.path }}
  to:
    kind: Service
    name: {{ include "eagle.fullname" . }}
    weight: 100
  port:
    targetPort: {{ .Values.service.port }}-tcp
  tls:
    termination: {{ .Values.route.tls.termination }}
    insecureEdgeTerminationPolicy: {{ .Values.route.tls.insecureEdgeTerminationPolicy }}
{{- end }}
```

## Differences Between Repos

| Aspect | eagle-public | eagle-admin | eagle-api |
|--------|--------------|-------------|------------|
| Port | 8080 (nginx) | 8080 (nginx) | 3000 (Node.js) |
| Route path | `/` | `/admin/` | `/api` |
| Route service | `rproxy` (via nginx) | `rproxy` (via nginx) | Direct to `eagle-api` |
| HPA | Yes (in prod) | Optional | Optional |
| Node Version | 24.x | 24.x | 22.x |
| Secrets | None (runtime config) | None (runtime config) | MongoDB, Minio, CHES, GETOK |

### eagle-api Specific Configuration

**Secret Management**: eagle-api requires multiple secrets for database and external services:
```yaml
env:
  - name: MONGODB_USERNAME
    valueFrom:
      secretKeyRef:
        name: eagle-api-mongodb
        key: MONGODB_USERNAME
  - name: MINIO_ACCESS_KEY
    valueFrom:
      secretKeyRef:
        name: eagle-api-minio
        key: MINIO_ACCESS_KEY
  # ... additional secrets
```

**Database Migrations**: eagle-api includes a Helm pre-upgrade hook for MongoDB migrations. This is **disabled by default** because all existing migrations (from 2019-2020) have already been applied in production.

```yaml
# values.yaml - disabled by default
migrations:
  enabled: false  # Only enable when adding NEW migrations
```

**When to enable migrations**:
- Only when you add a NEW migration file to the `migrations/` directory
- One-time operation after adding a migration
- Not needed for routine deployments

**How to run migrations**:
```bash
# Enable migrations for a single deployment
helm upgrade eagle-api ./helm/eagle-api \
  --namespace 6cdc9e-dev \
  --values ./helm/eagle-api/values-dev.yaml \
  --set migrations.enabled=true

# Or edit values-{env}.yaml to enable temporarily
```

**Migration job details** (when enabled):
- Runs as Helm pre-upgrade hook with weight `-5`
- Executes `db-migrate up` with MongoDB credentials from secrets
- Blocks deployment until migrations complete successfully
- Auto-deletes after successful completion

**Troubleshooting migrations**:
```bash
# Check if migration job exists
oc get jobs -n 6cdc9e-dev -l app.kubernetes.io/component=migration

# View migration logs
oc logs -n 6cdc9e-dev job/eagle-api-migration-{revision}

# List applied migrations in MongoDB
oc exec -n 6cdc9e-dev deployment/eagle-api -- node -e "
  require('mongodb').MongoClient.connect(process.env.MONGODB_URI)
  .then(c => c.db().collection('migrations').find().toArray())
  .then(console.log)
"
```

**Key Dependencies**:
- **axios**: ^1.8.2 - HTTP client for document streaming
- **sharp**: ~0.33.5 - Image processing (thumbnail generation)
- **jwks-rsa**: ^3.2.2 - Keycloak JWT validation
- **mongodb**: ^4.17.2 - Database driver
- **mongoose**: ~6.13.3 - MongoDB ODM

## Troubleshooting

### Pods Not Starting
```bash
# Check pod status
oc get pods -n 6cdc9e-dev -l app.kubernetes.io/name=eagle-public

# Check pod logs
oc logs -n 6cdc9e-dev deployment/eagle-public

# Describe pod for events
oc describe pod -n 6cdc9e-dev -l app.kubernetes.io/name=eagle-public
```

### Image Pull Errors
```bash
# Verify image exists
oc get imagestreamtag -n 6cdc9e-tools eagle-public:dev

# Check image pull secret
oc get secrets -n 6cdc9e-dev | grep pull
```

### Resource Quota Issues
```bash
# Check namespace quotas
oc describe quota -n 6cdc9e-dev

# Check limit ranges
oc describe limitrange -n 6cdc9e-dev
```

## Related Documentation

- [[Deployment Pipeline|Deployment-Pipeline]] - CI/CD workflow details
- [[Rollback Procedures|Rollback-Procedures]] - How to rollback deployments
- [[Architecture Overview|Architecture-Overview]] - System architecture
