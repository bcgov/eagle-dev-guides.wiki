# Eagle Search

Search and read for `projects.eao.gov.bc.ca` is DEMI's. The eagle-demi wiki owns the detail:

- [Search-and-Retrieval](https://github.com/digitalspace/eagle-demi/wiki/Search-and-Retrieval): how search works
- [ADR-011-Public-Read-Surface](https://github.com/digitalspace/eagle-demi/wiki/ADR-011-Public-Read-Surface): what DEMI exposes to eagle-public
- [Sync-Architecture](https://github.com/digitalspace/eagle-demi/wiki/Sync-Architecture) and [Search-Index-Reference](https://github.com/digitalspace/eagle-demi/wiki/Search-Index-Reference): the index

The retired `eagle-search` repo is on [[Eagle Search Archive|Eagle-Search-Archive]].

This page covers the Angular eagle-public line (`develop`, tags v2.7.x), which reads everything from
DEMI through `/demi-search`. It makes no eagle-api call. Comments are collected in ENGAGE only.
eagle-admin and the React line read DEMI's native routes under `/demi/api`; see
[[Architecture Overview|Architecture-Overview]].

## Which backend answers

Two keys in the Mongo `Config` document (`_schemaName: 'Config'`), served by `/demi-search/config`, set
the paths.

| Key | Empty value means | Routes |
|---|---|---|
| `SEARCH_API_PATH` | `/demi-search` | every dataset listed below |
| `DEMI_PROJECTS_PATH` | `/demi-projects` | DEMI project point read (phases, short URL, EA certificate) |

Empty always resolves to the DEMI paths, on the Angular `develop` line and the React `react` line. There is no eagle-api fallback and no kill switch.

| Environment | `SEARCH_API_PATH` | Who answers |
|---|---|---|
| prod | `/demi-search` | Front Door route `demi` sends `/demi-search/*` to `demi-apim-prod.azure-api.net`; demi-api reads `demi-cosmos-prod` |
| test | `/demi-search` | Front Door route `demi` sends `/demi-search/*` to `demi-apim-test.azure-api.net`; demi-api reads Cosmos |
| dev | empty (resolves to `/demi-search`) | rproxy `demi` value is the test APIM host `https://demi-apim-test.azure-api.net`, so dev `/demi-search`, `/s/` and `/demi-projects` reach test DEMI; `/demi-search/config` returns 200 (measured 2026-11-12) |

## Routes eagle-public calls

| Route | Use |
|---|---|
| `/demi-search/search?dataset=<name>` | lists and details |
| `/demi-projects/<id>` | one project |
| `/demi-search/config` | runtime config |
| `POST /demi-search/gate` | test-site access gate |
| `/demi-search/documents/<id>/download?redirect=1` | document links; see [Document download](#document-download) |

Datasets read through `/demi-search/search`:

- Project
- Document
- DocumentChunk
- List
- Organization
- RecentActivity, including the `top=true` home news list
- ProjectNotification
- CommentPeriod
- Comment

## Document download

Document links go to `/demi-search/documents/<id>/download?redirect=1`. From DEMI `v0.133.0` the
route also takes `inline=1`: PDF, PNG, JPEG, GIF and WebP open in the browser, and other types stay
attachments. View links send it; download actions do not, and without it every type is signed as an
attachment.

The bulk zip flow asks `/demi-search/bulk-downloads` for a presigned URL and navigates the browser to
it directly. It never fetches the bytes itself, because the Content-Security-Policy has no blob host
to hold them in-page.

The signed storage URL carries the document's file name (the document file name, else the display
name, with the recorded extension), not the storage key.

### Legacy eagle-api links

Old eagle-api document links are redirected at the Azure Front Door edge (rule set `ruleseagleapi`,
rules `legacydocumentdownload`, `legacydocumentdownloadfile`, `legacydocumentfetch`,
`legacydocumentfetchfile`), on test and prod. Each answers `302` to
`/demi-search/documents/<id>/download?inline=1` for `GET` and `HEAD` requests with no
`Authorization` header. DEMI answers with the file, or `302` to the signed storage URL when it
cannot stream it ([[Front-Door-Per-App-Split]]). The edge redirects these legacy paths:

- `/api/public/document/<id>/download[/<name>]`
- `/api/document/<id>/fetch[/<name>]`

Other methods, requests with an `Authorization` header, and every other `/api` path reach eagle-api. A
`#fragment` on the link survives both redirects, so a PDF link ending in `#page=25` opens at that
page. Rule detail: eagle-edge `README.md`, "Legacy document links".

## Document content search

Content search finds text inside PDFs, not only titles and metadata. It reads the `DocumentChunk` dataset: 1,128,576 chunks in the prod index (measured 2026-08-26). Prod serves it from the `eagle-chunks` index on `demi-search-prod`; test serves it from demi-api over Cosmos.

- UI: the `search/content` route in eagle-public on `develop`. Prod does not ship it, so nothing in prod queries the dataset. On the `react` line it is the `inside` scope of the documents search, behind the `CONTENT_SEARCH` flag (see the next section).
- Source: [[Eagle DEMI|Eagle-DEMI]] extracts the PDFs and owns the chunk corpus. The `eagle-chunks` index holds a copy, and no extractor writes into it. Dev's object store lacks most of the corpus, so the backlog cannot be re-extracted there.
- Results: a chunk is a passage, so one long report can fill a page. Results are grouped by document in application code, because Azure AI Search has no result collapsing. Each document's best chunk fixes its rank.
- Count: the result count is passages, not documents, because Azure cannot return a distinct-document count. The UI labels it.
- Paging: there are no "jump to page N" links. `pageNumber` is a passage sequence number the chunker increments per block, unrelated to the PDF's pages.
- Access: a chunk is visible only if its document and the document's project are both public. DEMI derives that from the parent document at query time.
- OCR: scanned documents with no text layer are parked, not retried, and stay unsearchable. Count them by `extractionMethod: 'none'`; the fraction is unmeasured.

## Unified search page (react line)

On the react line (see [[Eagle Public Release Lines|Eagle-Public-Release-Lines]]), one `/search`
page in eagle-public covers all four record types, chosen by a `record` query param: `projects`,
`documents`, `activities`, `notifications` (default `projects`).

Common params: `keywords`, `sortBy`, `currentPage`, `pageSize`, `cols` (hidden columns, comma
list). Documents also take `scope` (`names` or `inside`; `inside` searches document contents and
is gated by the `CONTENT_SEARCH` config flag). Every active filter is sent as `and[<id>]` on
`/demi-search/search`, one query param per filter id, using the same wire ids as the rest of this
page.

The header Search link points at `/search`.

Old addresses redirect client-side, keywords and paging carried over:

| Old address | Redirects to |
|---|---|
| `/projects-list` | `/search?record=projects` |
| `/search` (bare, or with document filters) | `/search?record=documents` |
| `/search/content` | `/search?record=documents&scope=inside` |
| `/news` | `/search?record=activities` |
| `/project-notifications` | `/search?record=notifications` |
| `#/<any of the above>` | the path without `#`, then the row above |

`/search-help` is unchanged.

`/updates/:id` is not a redirect. It renders the home page with that update open in a reader
dialog (DEMI `dataset=RecentActivity&and[_id]=<id>`); closing the dialog navigates back to `/`.
react line only.

Tab counts come from DEMI `GET /search/counts`. An environment where that route 404s falls back to
four `pageSize=1` reads, one per record type. A `null` count hides that pill's badge; the
notifications count is `null` when DEMI's `SEARCH_INDEX_PROJECT_NOTIFICATIONS` is unset.

The comments page renders its own list, and the notification documents tab reuses the project
`DocumentsTab`.

## Project notification detail page (react line)

A notification row in the `notifications` search results links to `/pn/:projId`. A notification
promoted to a full project links to `/p/:associatedProjectId` instead.

`/pn/:projId` reuses the project detail page shell (masthead, summary panel, tab strip). It has
three tabs, in order: `overview`, `engagement`, `documents`, and its index redirects to `overview`.
`/pn/:projId/cp/:commentPeriodId/details` is a sibling route under the app shell, not a child of
`/pn/:projId`. It renders the comment period page as its own full page, like the project comment
period route.

There is no eagle-api public endpoint for a notification; the detail page reads DEMI dataset
`ProjectNotification`. Its documents tab reads dataset `Document` scoped to the notification id.

## Query-shape gotchas

- Filters are `and[key]=value`, not bare query params.
- `top` and `docIds` are the exception: sent bare, not wrapped in `and[]`.
- `docIds=a|b` lookups go 50 ids per request. The Azure edge returns 404 for a query string over 2048 characters (measured 2026-11-25).
- `pageSize` on a filtered search caps at 500.
- A single-record read filters on `and[_id]=<id>`. A bare `_id=<id>` is silently ignored by
  eagle-api's `/api/search`, so it only works against `/demi-search`.

## See also

- [[Eagle Search Archive|Eagle-Search-Archive]]: the retired repo, what remains of its Azure estate
- [[Eagle DEMI|Eagle-DEMI]]: where the search backend and chunk corpus live
- [[Front Door Per-App Split|Front-Door-Per-App-Split]]: the `/demi-search` routes and rewrites
- [[Eagle Public Release Lines|Eagle-Public-Release-Lines]]: `develop` (Angular) vs `react` (next line)
