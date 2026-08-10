# Document Content Search

Full-text search of document **contents** — the text inside PDFs, not just titles and metadata.
Served by [[Eagle Search|Eagle-Search]] over Azure AI Search.

**Status**: dev only, August 2026. 1,128,733 chunks over 60,661 documents. Reachable from the
eagle-public preview at `/search/content`, not yet from `develop`.

> **This page was rewritten in August 2026.** It previously described a Typesense
> `document_chunks` collection filled by a nightly `content-extract.js` CronJob in eagle-typesense.
> None of that exists any more: the script was deleted when extraction moved to eagle-demi, and
> Typesense was replaced outright. See [[Typesense Search|Typesense-Search]] for what is left.

## Where the text comes from

Two sources, and they are not interchangeable:

| | |
|---|---|
| **The backlog** | Migrated from [[Eagle DEMI|Eagle-DEMI]], which had already extracted the same PDFs. Eagle's own dev object store holds almost none of the corpus — 60,997 documents fail with "specified key does not exist" — so re-extracting the backlog is not possible in dev at any scale |
| **New uploads** | An Azure Function extracts each newly uploaded document and posts markdown to `POST /ingest/markdown`, which chunks it and reconciles that document's rows |

DEMI's chunk corpus is currently the only extracted copy of this text that exists anywhere.

## What a search returns

A chunk is a passage, so one long report can fill a page of results on its own. Results are
**grouped by document** in application code — Azure AI Search has no result collapsing — with each
document's best chunk fixing its rank. A measured page went from 4 distinct documents to 10.

Two things the UI deliberately does not claim:

- **The result count is passages, not documents.** Azure cannot return a distinct-document count, so
  the number is labelled rather than invented.
- **There are no "jump to page N" links.** `pageNumber` is a passage sequence number that the
  chunker increments per block; it has no relation to the PDF's pages. Deep links built from it
  pointed at arbitrary pages and were removed. Real page links need per-page markdown from the
  extractor first.

## Access control

Chunk `read[]` is derived at write time from the parent document in `eagle-documents` and is
**never** taken from the request body. Unpublishing a document or its project re-stamps every chunk
underneath — without that, a document would vanish from search while its full text stayed publicly
searchable. Details and measurements in [[Eagle Search|Eagle-Search]].

## OCR

Scanned documents with no text layer are detected and parked rather than retried, and they stay
unsearchable. The fraction is unknown and should not be quoted: the dev object store does not hold
the corpus, so it cannot be sampled there. Track it by the count of `extractionMethod: 'none'`.

## See also

- [[Eagle Search|Eagle-Search]] — architecture, indexes, access control, relevance
- [[Eagle DEMI|Eagle-DEMI]] — extraction pipeline the backlog came from
