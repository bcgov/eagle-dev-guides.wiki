# Eagle Public Release Lines

eagle-public has two release lines: `develop` (tags `vX.Y.Z`, ships to test and prod) and at most
one next line, `react` (tags `v3.0.0-beta.N`). A next line exists only when the two versions
cannot share one bundle. Examples are a framework swap, a rewrite and a redesign that replaces the
shell.

## Decision rule

Anything else, including large features, goes on `develop` behind a config flag and ships dark
(`/api/config` supplies runtime flags, e.g. `CONTENT_SEARCH`). Stand up a next line only when the
change fails that test.

## Releasing on the Angular line

The Angular line has no dev deployment. Each release goes to the test site, then prod, and every
workflow is a manual dispatch.

1. Tag `develop`:
   ```bash
   gh workflow run "Create Release Tag" --repo bcgov/eagle-public --ref develop -f version=vX.Y.Z
   ```
2. Deploy the tag to the test site:
   ```bash
   gh workflow run "Deploy eagle-public to Azure staging" --repo bcgov/eagle-public --ref vX.Y.Z -f version=vX.Y.Z
   ```
3. Check the test site, then deploy the same tag to prod:
   ```bash
   gh workflow run "Deploy eagle-public to Azure production (LIVE SITE)" --repo bcgov/eagle-public --ref vX.Y.Z -f version=vX.Y.Z
   ```
   Rollback: [[Rollback Procedures|Rollback-Procedures]].

## Releasing on the next line

This is the normal path for a next line. It needs no infrastructure work.

1. Branch from the next line, open a PR against it. `pr.yaml` runs lint, test, and build
   on any base branch.
2. Cut a pre-release tag from the next line:
   ```bash
   gh workflow run "Create Release Tag" --repo bcgov/eagle-public --ref react -f version=v3.0.0-beta.N
   ```
   `release.yaml` checks out the dispatched ref; its version regex accepts `-beta.N`.
3. Publish it:
   ```bash
   gh workflow run "Deploy eagle-public to Azure staging" --repo bcgov/eagle-public --ref v3.0.0-beta.N -f version=v3.0.0-beta.N -f target=next
   ```
   `target=next` selects GitHub environment `azure-next`, whose vars hold the storage
   account `eaglenexttestvymaysch2ag` and endpoint
   `eagle-public-next-test-gtaqa6dvexc6edhg.a02.azurefd.net`.
4. Share that URL. It has no gate and no basic auth. `/api` on it reaches test eagle-api through
   the Front Door pass-through route, so it shows test data.
5. A prod fix meanwhile: fix on `develop`, tag `vX.Y.Z`, ship. Then re-implement the fix
   on the next line in its own commit, and delete its entry under "Ports pending" in the
   next line's `TODO.md`. Never fix on the next line first.
6. Cutover: merge the next line into `develop` (conflicts resolve to the next line), tag
   `vX.0.0`, deploy with `target=test`, then prod. Delete the branch; the next endpoint stays for
   the next line.

## Standing up a second preview channel

Do this only if two next lines must run at once. The steps, in order:

1. In eagle-edge `azure/main.bicep`, add one more `static-site` module (`namePrefix` ≤ 9
   lowercase letters, e.g. `eaglenext`) and one more `sites[]` entry with `backend: true`
   — without it, `/api/*` on that endpoint hits storage and the SPA rewrite answers
   `index.html` with HTTP 200. Gate it with a bool param set in `main.test.bicepparam`,
   the way `deployNextSite` is gated. Push `main`; `Deploy edge` deploys test. Read
   `edgeEndpointHostNames` and the storage account name from the deployment outputs
   (`az deployment group list -g c4b0a8-test-rg`). The endpoint hash is assigned at
   deploy time and cannot be composed ahead of it.
2. Add a federated credential on the existing identity:
   ```bash
   az identity federated-credential create -g c4b0a8-test-rg --identity-name eagle-public-cicd-test \
     -n gh-env-<env> --issuer https://token.actions.githubusercontent.com \
     --subject repo:bcgov/eagle-public:environment:<env> --audiences api://AzureADTokenExchange
   ```
   The Bicep grants that identity uploader roles on the added storage account.
3. Create GitHub environment `<env>` on bcgov/eagle-public: deployment branch policy tags
   `v*`; vars `AZURE_STORAGE_ACCOUNT`, `AZURE_FRONTDOOR_ENDPOINT`, `AZURE_SUBSCRIPTION_ID`;
   secrets `AZURE_CLIENT_ID`, `AZURE_TENANT_ID` (same values as `azure-test`).
4. In `deploy-azure-staging.yaml`, add the option to the `target` input and map it in the
   `environment:` expression.
5. First deploy: for up to about 30 minutes the Front Door route serves the platform "Page not
   found" page (266 KB body, every path), though `/api/config` on that endpoint answers.
   Wait for `/` to return 200, then rerun the deploy so the smoke test passes.

## Related

- [[Deployment Pipeline|Deployment-Pipeline]]
- [[Azure Hosting|Azure-Hosting-Cutover]]
- [[Rollback Procedures|Rollback-Procedures]]
