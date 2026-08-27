# Eagle Search

Search for `projects.eao.gov.bc.ca` is DEMI's: [digitalspace/eagle-demi wiki,
Search-and-Retrieval](https://github.com/digitalspace/eagle-demi/wiki/Search-and-Retrieval) covers
how it works. The retired `eagle-search` repo and what remains of its Azure estate are on
[[Eagle Search Archive|Eagle-Search-Archive]].

## Which backend answers

`SEARCH_API_PATH` in the Mongo `Config` document (`_schemaName: 'Config'`) decides. eagle-public
reads it from `/api/config` and sends `Project`, `Document` and `DocumentChunk` searches to that
base path; everything else goes to `/api`.

| Environment | `SEARCH_API_PATH` | Who answers |
|---|---|---|
| prod | `/demi-search` | rproxy `location = /demi-search/search` proxies to `demi-api-prod`; demi-api reads `demi-cosmos-prod` |
| test | `/demi-search` | rproxy `location = /demi-search/search` proxies to `demi-api-test.azurewebsites.net`; demi-api reads Cosmos |
| dev | empty | eagle-api serves search from MongoDB |

Empty is the kill switch. Set it and search reverts to eagle-api with no deploy:

```javascript
db.epic.updateOne({ _schemaName: 'Config' }, { $set: { SEARCH_API_PATH: '' } })             // kill switch: eagle-api Mongo
db.epic.updateOne({ _schemaName: 'Config' }, { $set: { SEARCH_API_PATH: '/demi-search' } }) // live: demi-api
```

Run with the root user from the `eagle-api-mongodb` secret, auth database `admin`.

Propagation is bounded by the `/api/config` cache and the browser's 60 s `max-age`, about 40 s to
two minutes.

## See also

- [[Eagle Search Archive|Eagle-Search-Archive]] — the retired repo, what remains of its Azure estate
- [[Eagle DEMI|Eagle-DEMI]] — where the search backend and chunk corpus live
- [[Reverse Proxy Configuration|Reverse-Proxy-Configuration]] — the `/demi-search/search` block
