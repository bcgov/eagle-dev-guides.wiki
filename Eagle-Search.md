# Eagle Search

Search and read for `projects.eao.gov.bc.ca` is DEMI's: [digitalspace/eagle-demi wiki,
Search-and-Retrieval](https://github.com/digitalspace/eagle-demi/wiki/Search-and-Retrieval) covers
how it works, [ADR-011-Public-Read-Surface](https://github.com/digitalspace/eagle-demi/wiki/ADR-011-Public-Read-Surface)
covers what DEMI exposes to eagle-public, and
[Sync-Architecture](https://github.com/digitalspace/eagle-demi/wiki/Sync-Architecture) and
[Search-Index-Reference](https://github.com/digitalspace/eagle-demi/wiki/Search-Index-Reference)
cover the index. The retired `eagle-search` repo and what remains of its Azure estate are on
[[Eagle Search Archive|Eagle-Search-Archive]].

Reads go to DEMI. Writes — comment submit, attachment upload, CAC sign-up, gate password — always
go to eagle-api; DEMI never takes a write from eagle-public.

## Which backend answers

Two keys in the Mongo `Config` document (`_schemaName: 'Config'`), read from `/api/config`, decide.

| Key | Empty value means | Routes |
|---|---|---|
| `SEARCH_API_PATH` | fall back to eagle-api `/api/search` | every dataset in the table below |
| `DEMI_PROJECTS_PATH` | eagle-public issues no request | DEMI project point read (phases, short URL, EA certificate) |

Both empty is the kill switch: pure eagle-api mode, nothing leaves eagle-public for DEMI.

| Environment | `SEARCH_API_PATH` | Who answers |
|---|---|---|
| prod | `/demi-search` | rproxy `location = /demi-search/search` proxies to `demi-api-prod`; demi-api reads `demi-cosmos-prod` |
| test | `/demi-search` | rproxy `location = /demi-search/search` proxies to `demi-api-test.azurewebsites.net`; demi-api reads Cosmos |
| dev | empty | eagle-api serves everything from MongoDB |

Empty is the kill switch for search alone too. Set it and search reverts to eagle-api with no
deploy:

```javascript
db.epic.updateOne({ _schemaName: 'Config' }, { $set: { SEARCH_API_PATH: '' } })             // kill switch: eagle-api Mongo
db.epic.updateOne({ _schemaName: 'Config' }, { $set: { SEARCH_API_PATH: '/demi-search' } }) // live: demi-api
```

Run with the root user from the `eagle-api-mongodb` secret, auth database `admin`.

Propagation is bounded by the `/api/config` cache and the browser's 60 s `max-age`, about 40 s to
two minutes.

## Datasets read through `/demi-search/search`

On the `react` line (see [[Eagle Public Release Lines|Eagle-Public-Release-Lines]]), eagle-public
sends these datasets to `SEARCH_API_PATH` instead of eagle-api:

- Project
- Document
- DocumentChunk
- List
- Organization
- RecentActivity, including the `top=true` home news list
- ProjectNotification
- CommentPeriod
- Comment

## Fallbacks with no eagle-api `/search` equivalent

Two reads have no matching shape on the `/api/search` side, so eagle-public keeps a direct
eagle-api call for them regardless of `SEARCH_API_PATH`:

- Comments: `GET /api/public/comment?period=<id>`
- Home page top news: `GET /api/public/recentActivity?top=true`

## Document download

eagle-public asks `/demi-search/bulk-downloads` for a presigned URL and navigates the browser to
it directly; it never fetches the bytes itself, because the Content-Security-Policy has no blob
host to hold them in-page. If that request fails, eagle-public falls back to eagle-api's
`/api/document/:id/download`.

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

The old per-type page components, their table configs and the `TableList` shell are retired.
`TableTemplate` has no importers left; the comments page renders its own list and the
notification documents tab reuses the project `DocumentsTab`.

## Project notification detail page (react line)

A notification row in the `notifications` search results links to `/pn/:projId`, or to
`/p/:associatedProjectId` when the notification has been promoted to a full project. `/pn/:projId`
reuses the project detail page shell (masthead, summary panel, tab strip) with three tabs, in
order — `overview`, `engagement`, `documents` — and its index redirects to `overview`.
`/pn/:projId/cp/:commentPeriodId/details` is a sibling route under the app shell, not a child of
`/pn/:projId`; it renders the comment period page as its own full page, same as the project
comment period route.

There is no eagle-api public endpoint for a notification; the detail page reads DEMI dataset
`ProjectNotification`. Its documents tab reads dataset `Document` scoped to the notification id.

## Query-shape gotchas

- Filters are `and[key]=value`, not bare query params.
- `top` and `docIds` are the exception: sent bare, not wrapped in `and[]`.
- `pageSize` on a filtered search caps at 500.
- A single-record read filters on `and[_id]=<id>`. A bare `_id=<id>` is silently ignored by
  eagle-api's `/api/search`, so it only works against `/demi-search`.

## See also

- [[Eagle Search Archive|Eagle-Search-Archive]] — the retired repo, what remains of its Azure estate
- [[Eagle DEMI|Eagle-DEMI]] — where the search backend and chunk corpus live
- [[Reverse Proxy Configuration|Reverse-Proxy-Configuration]] — the `/demi-search/search` block
- [[Eagle Public Release Lines|Eagle-Public-Release-Lines]] — `develop` (Angular) vs `react` (next line)
