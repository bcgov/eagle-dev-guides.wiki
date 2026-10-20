# Secrets Management

Every EPIC secret lives in an Azure Key Vault. Azure apps read it through a managed identity.
A sync job writes a copy for OpenShift workloads; nobody edits an OpenShift secret by hand.

## Where secrets live

| Vault | Resource group | Serves |
|---|---|---|
| `demi-kv-test` | `c4b0a8-test-rg` | OpenShift `6cdc9e-dev` and `6cdc9e-test`, and the Azure test apps |
| `demi-kv-prod` | `rg-demi-prod` | OpenShift `6cdc9e-prod`, and the Azure prod apps |

There is no dev vault: entries meant for `6cdc9e-dev` carry a `dev-` prefix in the sync mapping.

`eagle-demi` owns and deploys `demi-kv-<env>` (`azure/modules/key-vault.bicep`). Other repos
reference it by name.

## Why the vaults are private

Landing-zone policy `Deny-PublicPaaSEndpoints` forces `publicNetworkAccess: Disabled` on every
vault. A call from outside the vault's private endpoint gets `ForbiddenByConnection`, even from
the vault's owner, so a GitHub-hosted runner cannot read it.

Only a devbox VM inside the private endpoint subnet (`demi-devbox-<env>`) can reach a vault, running
as the environment's managed identity. Set or read a secret value by hand from there:

```bash
# on demi-devbox-<env>
az keyvault secret set --vault-name demi-kv-<env> --name <name> --value '<value>'
az keyvault secret list --vault-name demi-kv-<env> -o table
```

## How Azure apps read secrets

An app setting is a versionless Key Vault reference:
`@Microsoft.KeyVault(SecretUri=<vaultUri>secrets/<name>)`. The app's managed identity needs only
Key Vault Secrets User on the vault, so no client secret or value sits in Bicep, a param file or a
deployment record. With no `/<version>` suffix, App Service re-reads the reference after a rotation.

## How OpenShift namespaces get secrets

OpenShift pods cannot read the vault: the cluster's issuer does not federate to Entra, and the vault
answers only inside the VNet. Function app `demi-secret-sync-<env>` bridges the gap from inside the
vault's VNet. It reads the secrets it is told to sync, writes each into the OpenShift `Secret` that
consumes it, then restarts the Deployments and CronJobs that read it.

- `demi-secret-sync-test` owns `6cdc9e-dev` and `6cdc9e-test`. `demi-secret-sync-prod` owns
  `6cdc9e-prod`.
- Triggers: an Event Grid subscription on the vault (`SecretNewVersionCreated`, filtered to the
  mapped names), plus a daily timer for drift. Both run the same reconcile logic.
- **The mapping file** lists names only, never values: which vault secret feeds which key of
  which OpenShift `Secret`, and which Deployments or CronJobs to restart when it changes. One
  OpenShift `Secret` with several keys is several mapping entries that write the same object.
- The job writes each `Secret` with `oc apply` and stamps it with the vault secret's version and a
  timestamp, so a later run can compare the live copy with the vault.
- A missing or empty vault secret stops that entry's sync and raises an alert; the job never
  overwrites a real value with an empty one.
- The job authenticates to the Kubernetes API as a dedicated `secret-sync` ServiceAccount, one per
  namespace, with a Role limited to `secrets` (create, get, patch) and `deployments` (get, patch,
  for the restart). The ServiceAccount's own token is itself a vault secret
  (`openshift-token-<env>`, or `dev-openshift-token` for `6cdc9e-dev` on the shared test vault),
  never stored in GitHub.

## Adding a secret

1. Set the value in the vault, from the environment's devbox (command above).
2. For an Azure app: add the name to the vault's secret list and reference it as
   `@Microsoft.KeyVault(SecretUri=...)` in that app's Bicep.
   For an OpenShift consumer: add one entry per key to the sync mapping file, naming the
   OpenShift `Secret`, the key, and the Deployments or CronJobs to restart.
3. Merge. The next deploy (Azure) or sync event or daily run (OpenShift) picks it up.

## Rotating a secret

Rotation starts the same way: set a new version of the secret in the vault with `az keyvault secret set`.

- **OpenShift consumers** get the rotated version on the next sync event or daily run; the job restarts
  the Deployments and CronJobs listed against that secret.
- **Azure apps on Flex Consumption must be stopped, then started**, not restarted. A Key Vault
  reference is cached for up to 24 hours, and a restart does not force a re-read.

## What stays outside the vault

`eagle-edge`'s `EDGE_SECRET` stays a GitHub environment secret. The GitHub-hosted runner that
deploys eagle-edge cannot reach the vault, and Front Door rule sets have no managed-identity path
to read one.

## Dead OpenShift secrets

These OpenShift secrets in dev and test are read by nothing and await deletion: `eagle-api-minio-keys`, `getok-credentials`, `eagle-cron-keycloak`,
`eagle-cron-secret`, `forms-flow-*`, `met-fider-*`, `pn-details-card-*`, `mongo-migration`,
`prod-minio-readonly`, `certbot`, `test-vanity-certificates`, `demi-keycloak-admin`,
`notify-push-secret`, `eagle-analytics-secrets`. `demi-app-secrets` in the test namespace is
unused because its values live in the vault. DEMI test does not read
`eagle-api-minio-keys`: it reaches the same test object-store account through
`minio-access-key` / `minio-secret-key` in `demi-kv-test`. Deleting a secret in `6cdc9e-prod` needs
Daniel's own login, not the automation service account.
