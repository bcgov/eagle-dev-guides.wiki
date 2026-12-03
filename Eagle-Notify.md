# Eagle Notify

[eagle-notify](https://github.com/digitalspace/eagle-notify) sends EPIC project update
emails. Citizens subscribe to project updates by email and manage their subscriptions from links in
those emails. Staff manage email templates and campaigns.

Local setup and publishing steps are in the repo
[README](https://github.com/digitalspace/eagle-notify/blob/main/README.md). Open work is in the repo
[TODO.md](https://github.com/digitalspace/eagle-notify/blob/main/TODO.md).

## Flow

```mermaid
flowchart LR
    Citizen["Citizen"] -->|"email links"| Pages["Front Door<br/>React app"]
    Citizen -->|"subscribe form on project pages"| API
    Pages --> API["notify-api-&lt;env&gt;<br/>Azure Functions"]
    Staff["Staff (IDIR)"] --> Pages
    Staff -.->|"sign in"| KC["Keycloak<br/>realm eao-epic"]
    DEMI["demi-api"] -->|"POST /api/events"| API
    Engage["ENGAGE<br/>met-api, met-cron"] -->|"POST /api/messages"| API
    API --> Cosmos[("Cosmos DB<br/>NoSQL")]
    API --> ACS["Azure Communication<br/>Services Email"]
    ACS -->|"email"| Citizen
    ACS -.->|"delivery reports<br/>(Event Grid)"| API
```

The service has two parts: a static React site and a Function App. In test, both sit behind one
Azure Front Door host, `test.notify.eao.gov.bc.ca` (profile `eagle-edge-test`, site `notify-web`).
The route `/*` goes to the storage `$web` origin and `/api/*` goes to `notify-api-test`.

The site calls the API on the same origin, so it needs no CORS entry. Other frontends that call the
API are listed in `frontendHostNames` in `azure/main.test.bicepparam`, the CORS allow-list. They are
the DEMI frontend and the project-page subscribe form on eagle-public-next and test.projects.

## Parts

| Part | Where | What it is |
|------|-------|-----------|
| API | `api/` | Azure Functions v4, Node 24. HTTP routes for the subscriber flow, event ingest, external sends, health and staff screens. An Event Grid trigger handles delivery reports. One timer, `campaignSlice`, sends mail. |
| Web | `web/` | React 19 and Vite 8, built with Node 24. Public subscribe and manage screens plus the staff screens. With `STAFF_ONLY` on, the subscribe screen is not served and `/` goes to /admin (see Web app). Its own package, not part of the root Yarn workspace. |
| Infrastructure | `azure/` | Bicep: Cosmos account, Function App, static site, identity. Email is a separate deployment, `azure/email.bicep`. |
| CI and deploy | `.github/workflows/` | `pr.yaml` runs the checks. `deploy-staging.yaml` and `deploy-prod.yaml` deploy the app on a manual run. `deploy-infra.yaml` deploys the infrastructure (see Infrastructure). `dependabot-automerge.yaml` squash-merges a Dependabot minor or patch PR once the required checks (`Lint, test, compile`, `Web`, `Contrast`) pass. It holds majors, minor bumps from a 0.x version such as grapesjs, and PRs that edit `.github/workflows/`. A merge deploys the app never, and the test infrastructure when it touches `azure/`. |

## How it works

Subscribers never sign in. A subscriber proves who they are by holding a code that was emailed to
them. The code is in the link, so confirm, manage, unsubscribe and undo all work from the email.
Confirming a subscription records consent. Unconfirmed and deleted rows expire through Cosmos TTL,
not a scheduled job.

Staff sign in with Keycloak. The React app starts the IDIR sign-in only on the staff routes. The API
checks every staff request itself (`api/src/auth.js`): it verifies the token signature against the
realm keys, then checks the issuer, the client the token was issued to, and a staff role. See
[[Keycloak Configuration|Keycloak-Configuration]] for the realm. In test, the `epic-notify` client
lists the Front Door host in its redirect URIs and web origins, and `/admin/signin` on that host as
the post-logout URI.

The staff routes accept the clients in `SSO_ALLOWED_CLIENTS` and the roles in `STAFF_ROLES`.

Automated staff jobs, such as the GC Notify template import, sign in with the service-account client
`eagle-notify-agent-<env>`. It holds the `epic-notify` client role `notify-admin`, and
`SSO_ALLOWED_CLIENTS` lists it.

ENGAGE (met-api and met-cron) sends mail through `POST /api/messages` on test. The switch is in
epic-engage `main`: the ConfigMaps `met-api` and `met-cron` carry `EAGLE_NOTIFY_EMAIL_ENDPOINT`, and
test sets it to the eagle-notify test API. Prod ENGAGE does not set it and sends through GC Notify.

The call sends a Keycloak service-account bearer token. The API accepts only an exact (`azp`, `preferred_username`) pair
listed in the setting `SEND_CLIENTS`, and attributes the send to that entry's id (`engage-mail`).

An entry can also set `replyTo`, an address that goes on every mail from that sender as Reply-To.
Without it, the mail has no Reply-To header.

An unlisted client gets 401. A listed client with another user gets 403.

Mail goes out in two ways:

- Campaigns: staff write an email template and start a campaign. A timer (`campaignSlice`) runs every
  5 minutes and sends the campaign in slices.
- Transactional mail from ENGAGE: met-api and met-cron post one email per request to
  `POST /api/messages`.

With the key set, ENGAGE sends these emails through eagle-notify: engagement access link,
subscription confirmation, comment rejected, feedback receipt, staff access request, close-out,
`closing soon` and published. GC Notify is unavailable from 1 December 2026.

ENGAGE keeps one send function. When its config key `EAGLE_NOTIFY_EMAIL_ENDPOINT` is set, it posts
to that URL with an EPIC Keycloak service-account token. When the key is empty, it sends through GC
Notify (kill switch).

`POST /api/messages` takes a JSON body. The contract is in the README section
[Service senders](https://github.com/digitalspace/eagle-notify#service-senders).

| Field | Meaning |
|-------|---------|
| `to` | A list with exactly one address. |
| `bodyType` | `html`. |
| `subject` | Subject line. |
| `body` | HTML body. |
| `template_id` | Optional. A GC Notify template id. A match with an imported template of the sender's app sends that template; no match sends `body`. |
| `args` | Optional. Values for the template's fields. |

| Status | Meaning |
|--------|---------|
| 202 | Accepted. The body is `{"status":"accepted","id":"<id>"}` when the mail provider took the email, or `{"status":"queued"}` when the outbox holds it and sends it later. |
| 400 | Invalid body. A malformed `to` gets `invalid_recipient`. |
| 413 | Body too large. |
| 429 | `messages_rate_limited`: the sender passed its hourly cap. A call with a `template_id` in `SERVICE_QUEUED_TEMPLATES` has its own cap per sender, the outbox cap. Every other call counts against `SEND_CLIENT_HOURLY_BUDGET`. `outbox_full`: the outbox is full, so the email is not stored. When the outbox already holds mail, it can answer before `messages_rate_limited`. `send_budget_exhausted`: the service slice is 0, so the outbox could never send the email. |
| 502 | The mail provider returned an error. |

A service send is queued, not refused, when the service slice or the shared budget for the hour is
spent. It is also queued when the mail provider throttles it or gives no answer in 20 seconds, and
when its `template_id` is listed in `SERVICE_QUEUED_TEMPLATES`.

`HOURLY_SEND_BUDGET` is the ceiling for all mail in one UTC hour. Sign-up mail has a counter of its
own. Every other send counts in a shared counter, and each kind stops at its own limit.

| Kind | Stops at | Test (10) |
|------|----------|-----------|
| Sign-up mail (confirmations, unsubscribe notices) | A quarter of the budget, at least 1 | 2 |
| All other sends | The budget less the sign-up limit | 8 |
| Staff sends | Half the budget, in the shared counter | 5 |
| Campaigns | One less than staff, in the shared counter | 4 |
| Service sends (`SERVICE_BUDGET`) | The shared limit less the staff limit, at least 0, in a counter of their own | 3 |

A service send also counts in the shared counter. The limits overlap, so the test column does not
add up to 10.

`HOURLY_SEND_BUDGET` is 10 on test, so service senders get 3 emails an hour there.

The outbox timer runs every 5 minutes. On test it sends 1 service email and 1 sign-up email per run.
It holds at most 504 emails there. The full tables are in the README sections
[Limits](https://github.com/digitalspace/eagle-notify#limits) and
[Outbox](https://github.com/digitalspace/eagle-notify#outbox).

Events come from DEMI. When an update is published, demi-api posts it to `POST /api/events` with a
function key. The payload and retry rules are in [[Eagle DEMI|Eagle-DEMI]].

Staff write each template in one of two modes. In markup mode they type the message in a text box,
in a small markup with `((field))` placeholders. In design mode they build it in a visual editor
that saves MJML.

The server turns markup into MJML, compiles the MJML to HTML, and Handlebars fills in the fields.
The plain-text part is derived from that HTML. Nothing the browser produces is sent as is.

A new template starts with a choice: "Write a message" for markup mode, or "Design in visual
editor" for design mode. A copy and an existing template keep their mode. A template stored as MJML
opens in design mode.

In design mode the server rebuilds the compiled HTML from a checked copy before Handlebars reads it.
It may drop HTML comments, and it stops a build that runs over 5 seconds.

The server refuses a design that holds an image that is not an upload, a link that is not
`https://`, a web font, or an element a mail cannot hold. It also refuses a field outside text or a
whole link address. The rules and size caps are in the eagle-notify README, "Design mode".

Each save keeps the replaced version, and staff can view, restore or delete a template. The markup
and the field list are in the eagle-notify README.

ENGAGE's GC Notify templates sit in the folder "EPIC.engage (from GC Notify)" on test and prod. The
eagle-notify README section "Import templates from GC Notify" explains how to re-run or check the
import.

Markup link rules: a link must start with `https://`, and its address cannot hold `(`, `)` or `@`
before the path. A line that holds only a yes/no condition, such as `((has_profanity??text))`,
disappears when the field is false. It leaves no empty bullet or blank line.

The templates list has three buttons: New folder, Copy template and Create template. Copy template
opens a panel, "Copy an existing template", with a search box. Each row has a Copy button.

The Copy button opens the editor at `/admin/templates/new?copy=<id>` with the name "Copy of <name>" and the other fields
filled in. Nothing is saved until the user saves.

Saving a new template returns to the list with the message `Template "<name>" saved`. Saving an
existing one stays in the editor and shows "Changes saved".

A user who does not cover every application cannot edit, delete or restore an "All applications"
template. The API answers a delete with `403 forbidden_application` and a save with `422`.

Limits:

| What | Limit |
|------|-------|
| Name, subject | 200 characters each |
| Message markup or design (MJML) | 128 KiB |
| Save request | 256 KiB |
| Finished message (HTML) | 512 KiB |
| Saves | 60 per user per 10 minutes |
| Previews | 180 per user per 10 minutes |

The editor shows its own message for too many saves (`429`) and for a save that is too large
(`413`). The preview leaves out a logo that is not an uploaded or built-in one, and lists the
problem "Use an uploaded logo".

Azure Communication Services reports delivery results through Event Grid. The API records bounces
against the subscriber.

Every send that ACS accepts is counted in the send log, the Cosmos container `sends`
(`api/src/send-log.js`). It holds three kinds of row:

- A day row per day, caller and template. It holds `sent`, `failed` and `delivered` counts.
- An hour row per UTC hour and caller, kept 2 hours. It feeds the hourly limit meter.
- A message row that maps the ACS message id to its day row, kept 7 days.

The send path writes the message row first and bumps the day row second. A `Delivered` report adds
one to `delivered` on the day row, once. A failure report moves one count from `sent` to `failed`,
once, and takes one off `delivered` if the email was already delivered.

A report can arrive before the send is recorded. It leaves a marker message row, and the send path
counts the email as the marker says. The stats response reports `delivered` as `null` for a period
that holds a day row without the `deliveredCounted` flag.

Each email also gets a row in the Cosmos container `deliveries` (`api/src/recipient-log.js`). The
row holds the recipient's address, the caller, the template, the send time and the delivery status.

Campaign, Update and transactional rows have no TTL, because the addresses are kept for audit.
Confirmation and unsubscribe-notice rows expire after 31 days, because the person never became, or
stopped being, a subscriber.

Only the superuser route `POST /api/staff/recipient-report` reads it.

Each read writes one row to the Cosmos container `audit`, with the filters as flags, the page and
the row count, and never the search text or an address. The row has no TTL. When the write fails,
the route returns `503` and shows no rows.

An email that ACS accepted counts as sent, and as pending until its delivery report lands, even
when the status check after the send failed.

A caller is the Keycloak client id of the staff sender, or the sender id from `SEND_CLIENTS` for an
external sender. The setting `NOTIFY_APPS` maps callers to applications and lists EPIC.public and
EPIC.engage; its format is in
[docs/api/stats.md](https://github.com/digitalspace/eagle-notify/blob/main/docs/api/stats.md).

The EPIC.engage entry has `callers: ['engage-mail']` and a `templates` map of ENGAGE template ids to
labels. Each ENGAGE template shows as its own row under the EPIC.engage toggle. A send with an
external template id counts under an `ext-<id>` day row.

## Web app

- react-router 7 uses path routes (`createBrowserRouter`). The `notify-web` Front Door site has an
  SPA fallback, so a deep path answers 200. The storage host answers a deep path with 404 and its
  404 document, `index.html`, which is how the SPA there can redirect (`legacy-url.ts`).
- Manage and unsubscribe links are site links: `siteLink()` in `api/src/mail.js` builds
  `${SITE_BASE_URL}${route}#${query}`, so the subscriber code stays in the `#` fragment and never
  reaches a server log. Confirm and undo links, and the RFC 8058 one-click `List-Unsubscribe` header
  link, are API links on `PUBLIC_BASE_URL`, with the code in the query string. Manage calls
  `POST /api/subscriptions/manage`.
- The SPA turns a `#/` link into the matching path route. On the storage host it redirects the link
  to `SITE_URL` (`web/src/core/legacy-url.ts`).
- The runtime config file `env.js` holds `SITE_URL`, `ENVIRONMENT`, `STAFF_ONLY` and the `KEYCLOAK_*`
  keys. It sets no API URL: calls go to the same origin, and `web/src/core/config.ts` reads
  `NOTIFY_API` as an optional base.
- `STAFF_ONLY` is optional and off by default. Only the value `on` turns it on. With it on, the
  subscribe screen is not served, and `/` and unknown paths go to `/admin`. The manage screen at
  `/manage` stays, so mailed manage links keep working, and its header logo points to `/manage`.
  The sign-up API (`POST /api/subscriptions`) is not affected. It is set as a GitHub environment
  variable `STAFF_ONLY` on the `eagle-notify-epic` repo, the repo that runs the EAO deploy, and the
  deploy writes it into `env.js`. EAO has it on in prod and off on test.
- Staff screens are lazy-loaded, so a citizen who opens an unsubscribe link downloads no staff code.
- Styling vendors the eagle-design-kit CSS.
- The staff landing page is the Dashboard. It shows emails sent and failed for Today, the last 7 days
  and the last 30 days, the hourly send limit (one meter shared by all applications), the templates
  used, and a monthly view of the fiscal year (April to March).
- The "Emails sent" figure splits into delivered, failed, waiting for a report, and no report after 3
  days. The Sign-ups block shows confirmation emails sent, confirmed, not confirmed and the rate.
  Confirmed counts emails, not people, on the day each email was sent.
- The staff sidebar lists Dashboard, Campaigns and Templates. Superusers also see Recipient report.
- Recipient report lists one row per email for the last 7 or 30 days: address, application,
  template, sent time and status. Only users with a role in `SUPERUSER_ROLES` (default `sysadmin`)
  can open it. A `pending` email with no delivery report after 72 hours shows as `no-report`.
- The page reads `POST /api/staff/recipient-report`. Body, errors and failure codes are in
  [docs/api/stats.md](https://github.com/digitalspace/eagle-notify/blob/main/docs/api/stats.md).
- The Dashboard reads `GET /api/staff/stats?period=today|7d|30d&year=`. Fields, errors and settings
  are in
  [docs/api/stats.md](https://github.com/digitalspace/eagle-notify/blob/main/docs/api/stats.md). The
  first seven fields of the response are the original payload and do not change.

## Environments

| Environment | State |
|-------------|-------|
| test (staging) | Site at `https://test.notify.eao.gov.bc.ca`, which reaches the API through `/api/*`. `SITE_BASE_URL` on the Function App is that URL, set from `siteBaseUrl` in `azure/main.test.bicepparam`. The Front Door default host `https://notify-web-test-baamfngugpgmg5hg.a02.azurefd.net` still serves the same site, so site links in mail already sent keep working. `PUBLIC_BASE_URL` is `https://links-test.notify.eao.gov.bc.ca`: confirm and undo links in mail and the one-click `List-Unsubscribe` header URL use that host. It is a custom hostname on the Function App `notify-api-test`, with an App Service managed certificate (SNI). DNS is a CNAME to `notify-api-test.azurewebsites.net` plus an `asuid.links-test.notify` TXT record. The hostname binding and certificate are not in the Bicep templates. The project-page subscribe form, DEMI and ENGAGE call `https://notify-api-test.azurewebsites.net` directly, not `PUBLIC_BASE_URL`. The storage static site is the Front Door origin. Links in mail already sent still land there and are redirected to `SITE_URL`. Cosmos account `notify-cosmos-test`. Email through an Azure Communication Services resource. |
| prod | Function App `epic-notify-api-prod` in `rg-eagle-notify-prod`. `SITE_BASE_URL` is `https://notify.eao.gov.bc.ca`, set from `siteBaseUrl` in `azure/main.prod.bicepparam`. `PUBLIC_BASE_URL` is `https://links.notify.eao.gov.bc.ca`, set from `publicBaseUrl` in the same file. `links.notify.eao.gov.bc.ca` is a CNAME to `epic-notify-api-prod.azurewebsites.net` and bound on the Function App with an App Service managed certificate (SNI). The binding and certificate are not in the Bicep templates. |

Staging is spelled `test` in Azure and in the GitHub environment name.

## Deploy

Run the `Deploy to staging` workflow (`deploy-staging.yaml`) from the Actions tab of the repo. It has a
manual trigger and uses the GitHub environment `test`. The job:

1. Builds the web app and the API package.
2. Logs in to Azure with OIDC, using the CI identity created by `scripts/bootstrap-cicd.sh`.
3. Deploys the API zip and waits for the deployment to succeed.
4. Checks that `/api/health` returns 200.
5. Saves a copy of the `$web` container as the `web-rollback-<run id>` artifact (kept 30 days).
6. Uploads the pages, `index.html` last, then checks the site serves the new entry file.

To roll back the pages, put the old `index.html` back from the saved copy. Every PR runs lint, tests,
the Bicep compile and a contrast check (`pr.yaml`).

### Infrastructure

The `Deploy infrastructure` workflow (`deploy-infra.yaml`) deploys `azure/email.bicep`, then `azure/main.bicep`.

| Trigger | Environment | What runs |
|---|---|---|
| Pull request that touches `azure/` | test | What-if as a read-only identity |
| Merge to `main` | test | What-if, then deploy |
| Manual run, `apply` off | test from `main` or a tag, prod from a tag | What-if |
| Manual run, `apply` on, `what-if-run` set | same | Deploy, only if the named run is a passed what-if of the same commit |

Prod always takes two runs. The README, "Publishing", and `docs/deploy.md` own the identities and the
steps that need an Owner.

## Where to look

| Question | Look at |
|----------|---------|
| Local setup, publishing, operations notes | `README.md` |
| Why Functions and Cosmos, and why not listmonk | `docs/adr/0001-runtime-and-datastore.md` |
| Subscriber routes | `api/functions/subscriptions.js` |
| Staff routes | `api/functions/staff.js` |
| Event ingest | `api/functions/events.js` |
| External sends | `api/functions/messages.js`, `api/src/messages.js`, `README.md` (Service senders) |
| Bicep | `azure/main.bicep`, `azure/modules/` |
| Web routes | `web/src/router.tsx` |

## Related

- [[Architecture Overview|Architecture-Overview]]
