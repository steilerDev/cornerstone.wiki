# ADR-015: Paperless-ngx Integration Architecture

## Status

Accepted (amended: §7 hide-linked composition, #2252)

## Context

Cornerstone needs to integrate with Paperless-ngx for document management. Users want to link documents stored in Paperless-ngx to work items, household items, and vendor invoices. The application must browse, search, and display document metadata and thumbnails without storing documents locally.

Several architectural decisions need to be made:

1. **Communication pattern**: Should the browser communicate directly with Paperless-ngx, or should Cornerstone's server proxy the requests?
2. **Document linking schema**: Should we use a single polymorphic `document_links` table with an `entity_type` discriminator, or separate junction tables per entity type (e.g., `work_item_documents`, `household_item_documents`, `invoice_documents`)?
3. **Caching strategy**: Paperless-ngx document metadata and thumbnails are fetched on demand -- should we cache them, and if so, where?
4. **Configuration**: How should the Paperless-ngx connection be configured?

## Decision

### 1. Server-Side Proxy Pattern

All Paperless-ngx API requests are proxied through Cornerstone's Fastify server. The browser never communicates directly with Paperless-ngx.

**Alternatives considered:**

- **Direct client-to-Paperless-ngx**: The browser would need the Paperless-ngx API token, exposing it in client-side JavaScript. This is a security risk. It also requires CORS configuration on Paperless-ngx and exposes the Paperless-ngx URL to the browser, which may not be routable from the client network.
- **Server proxy (chosen)**: The Fastify server holds the Paperless-ngx API token securely. The client only talks to Cornerstone's `/api/paperless/*` endpoints. This centralizes authentication, allows rate limiting, and simplifies CORS.

**Rationale**: Security is paramount. The API token grants full access to all documents in Paperless-ngx. Keeping it server-side follows the principle of least privilege. The proxy also allows Cornerstone to transform Paperless-ngx responses into a stable contract that won't break if the upstream API changes.

### 2. Single Polymorphic Document Links Table

We use a **single `document_links` table** with an `entity_type` discriminator column rather than separate junction tables per entity type.

**Alternatives considered:**

- **Separate junction tables** (`work_item_documents`, `household_item_documents`, `invoice_documents`): Each table has a clear foreign key to its parent entity. This provides strong referential integrity via SQLite foreign keys. However, it requires three nearly identical tables with duplicate DDL, duplicate Drizzle schema definitions, and largely duplicate CRUD routes.
- **Single polymorphic table (chosen)**: One `document_links` table with columns `entity_type` (enum: `work_item`, `household_item`, `invoice`) and `entity_id` (TEXT). This centralizes all document linking logic, reduces schema duplication, and makes it easy to add new entity types in the future.

**Trade-off**: The polymorphic approach cannot use SQLite foreign key constraints on `entity_id` because it references different tables depending on `entity_type`. Referential integrity for the entity side is enforced at the application layer (check that the referenced entity exists on insert, and cascade-delete links when an entity is deleted). The `paperless_document_id` column has no foreign key either (it references an external system). This is acceptable because:

- Document links are lightweight references, not critical business data
- Orphaned links (pointing to deleted entities) are harmless and can be cleaned up lazily
- The application layer already validates entity existence on link creation
- A composite unique constraint on `(entity_type, entity_id, paperless_document_id)` prevents duplicate links

### 3. No Server-Side Cache (Phase 1)

For the initial implementation, there is no caching layer. Each proxy request to Paperless-ngx results in a live upstream call.

**Alternatives considered:**

- **In-memory LRU cache**: Cache document metadata and thumbnails in a Node.js Map with TTL. This reduces latency and upstream load.
- **SQLite cache table**: Store fetched metadata in a local table with expiry timestamps.
- **No cache (chosen for Phase 1)**: The simplest approach. With fewer than 5 users, the request volume to Paperless-ngx is minimal. The Paperless-ngx instance is typically on the same network (or even the same machine), so latency is low.

**Future extensibility**: If performance becomes a concern, an in-memory LRU cache with a configurable TTL (e.g., 5 minutes for metadata, 1 hour for thumbnails) can be added as a Fastify plugin without changing the API contract. The proxy endpoints would check the cache before calling upstream. This is noted but not built.

### 4. Environment Variable Configuration

Paperless-ngx connection is configured via two environment variables:

| Variable              | Default | Description                                                            |
| --------------------- | ------- | ---------------------------------------------------------------------- |
| `PAPERLESS_URL`       | (none)  | Base URL of the Paperless-ngx instance (e.g., `http://paperless:8000`) |
| `PAPERLESS_API_TOKEN` | (none)  | API authentication token for Paperless-ngx                             |

The integration is **enabled** when both variables are set. If either is missing, all `/api/paperless/*` endpoints return `503 SERVICE_UNAVAILABLE` with error code `PAPERLESS_NOT_CONFIGURED`.

**Rationale**: Environment variables are the established configuration pattern in Cornerstone (consistent with OIDC configuration). The API token is sensitive and should never be stored in the database or exposed to the frontend. The `paperlessEnabled` flag is derived at startup and made available via `fastify.config`.

### 5. Paperless-ngx API Version

Cornerstone targets **Paperless-ngx API version 10**. Every JSON request to Paperless-ngx, including the `POST /api/documents/post_document/` upload, sends the `Accept: application/json; version=10` header, derived from a single `PAPERLESS_API_VERSION = 10` constant in `server/src/services/paperlessService.ts`. This pins Cornerstone to a known API shape and prevents breaking changes from upstream version bumps.

- **Allowed versions are enforced upstream.** Paperless-ngx uses DRF `AcceptHeaderVersioning` with `DEFAULT_VERSION = "10"` and `ALLOWED_VERSIONS = ["9", "10"]`. Any other requested version is rejected with **HTTP 406 Not Acceptable**. Cornerstone maps an upstream 406 to `502 PAPERLESS_ERROR` with a message stating that the Paperless-ngx server does not support API version 10 (i.e. the server is too old or too new for this Cornerstone release).
- **Binary passthroughs send no version.** The thumbnail and preview passthroughs (`fetchBinary`) send no `Accept` header, because forcing `application/json` on a binary endpoint is wrong; they rely on the server's default version. Their response is raw bytes, so the API version does not affect them.
- **Version-dependent field shapes Cornerstone relies on:**
  - Tags expose `color` as a hex string (e.g. `#a6cee3`). The numeric `colour` field (1-13) was removed upstream in API v2. Cornerstone maps `color` directly when it matches `/^#[0-9a-f]{6}$/i`, otherwise `null`.
  - Documents expose `created` as a date (`YYYY-MM-DD`) from API v9 onward, not a datetime.
  - The full-text search hit `__search_hit__.score` may be a number or a numeric string; Cornerstone accepts both.
- **Upgrade cadence.** Paperless-ngx supports an older API version for at least one year after a newer one ships. When the upstream `ALLOWED_VERSIONS` drops 10, the constant has to be bumped and the field mappings above re-verified.

### 6. Proxy Endpoint Design

Proxy endpoints are scoped under `/api/paperless/` and map to a curated subset of the Paperless-ngx API:

- `GET /api/paperless/documents` -- Search/browse documents
- `GET /api/paperless/documents/:id` -- Single document metadata
- `GET /api/paperless/documents/:id/thumb` -- Document thumbnail (binary passthrough)
- `GET /api/paperless/documents/:id/preview` -- Document preview/PDF (binary passthrough)
- `GET /api/paperless/tags` -- List all Paperless-ngx tags

These proxy endpoints transform Paperless-ngx responses into Cornerstone's own response shapes, decoupling the client from the upstream API format. Only the fields needed by the Cornerstone UI are included.

Later additions on the same pattern: `GET /api/paperless/correspondents` (invoice picker), `POST /api/paperless/documents` (upload) and `GET /api/paperless/document-types` (Documents page Type filter, #2252). The API Contract (EPIC-08) is the authoritative endpoint list.

### 7. Composing local link state into the document list (Amendment, #2252)

**Context.** The Documents page offers "Hide already linked": hide every document that is linked to any Cornerstone record. The PO ruling on #2252 requires the result to be exact: every page except the last is full, and the count is exact, never "at least n". Link state lives only in Cornerstone's `document_links` table; Paperless-ngx knows nothing about it. Filtering the loaded page on the client gives short pages and a wrong count.

**Decision.** The list proxy composes the two sources server-side behind an additive flag, `GET /api/paperless/documents?excludeLinked=true`. The linked ids are read from the local database on each request. The upstream calls are:

1. **Probe**: `page_size=1` with the listing's filters and ordering. This returns `count` and `all`, the ids of the whole filtered result. Paperless-ngx's `StandardPagination` sends `all` on every document list response. Cornerstone uses it only when its length equals `count`: for a full-text query, `all` comes from the search index and may be partial or unordered.
2. **Exact count**: from `all` when usable. Otherwise `count` minus the counts of `id__in=<linked chunk>` with the same filters, in chunks of 100.
3. **Page**: without a full-text query and with a usable `all`, `all` is in list order. The page is a slice of its unlinked ids, fetched with one `id__in` call that keeps the filters. Otherwise one over-fetch reads the first `offset + pageSize + linkedInResult` results with truncated content, drops the linked ones and slices the page. Because at most `linkedInResult` of those results are linked, the window always contains the page.

**Alternatives considered.**

- **Client-side filtering of each page**: rejected, because the pages are short and the count is wrong (fails the ruling).
- **Lower-bound count ("at least n")**: rejected by the PO.
- **Walking Paperless pages until enough unlinked documents are collected**: rejected in favour of the single over-fetch. A walk reads the same rows in several calls, makes several full-text queries, and can mix rankings when a page boundary shifts between calls.
- **Writing a "linked" tag into Paperless-ngx**: rejected. Cornerstone stays read-only towards Paperless-ngx metadata. A tag would drift when links change outside a transaction, and it would show up in the user's Paperless-ngx.
- **A cap on the over-fetch window**: rejected, because any cap makes deep pages inexact.

**Consequences.**

- One request makes three to four upstream calls instead of one, plus `⌈linked / 100⌉` count calls when `all` cannot be used. This is acceptable for a single household and a Paperless-ngx instance on the same network (§3). The flag off keeps the plain listing byte-for-byte.
- The over-fetch window grows with how deep a user scrolls into one full-text search with the flag on. List rows carry no content (`truncate_content=true` and `content: null`), which bounds the payload. A cache (§3 future extensibility) would remove the repeated probe and is still not needed.
- Cornerstone now relies on the `all` field of Paperless-ngx list responses. If a future API version drops `all`, the mechanism degrades to the counting and over-fetch path. That path is still exact, only slower. The length check also guards against a partial `all`.
- The filter tag (§4, `PAPERLESS_FILTER_TAG`) is part of every upstream call, so the flag never widens what the user can see.
- The reverse lookup (`GET /api/document-links?paperlessDocumentId`) reads local data only and makes no Paperless-ngx call.

### 8. Only linked documents (Amendment, #2393)

**Context.** The Documents page gets a Linked filter with "Already linked". It needs the same exactness as §7. Checking Paperless-ngx 3.5 also showed that it sends `all` only for API versions below 10. With version 10 (§5) the §7 mechanism therefore always runs its counting and over-fetch path, which is exact as designed.

**Decision.** An additive flag, `GET /api/paperless/documents?onlyLinked=true`. Cornerstone asks Paperless-ngx for the linked ids in `id__in` chunks of 100, with all filters, the search and the filter tag on every call. It then merges, sorts and pages the rows itself. Count and page come from the same rows, so they always agree. Deleted and untagged documents drop out because Paperless-ngx does not return them.

**Alternatives considered.**

- **The §7 over-fetch, inverted**: rejected. Its window grows with the number of *unlinked* documents, so the first page could read nearly the whole library.
- **One request with all ids**: rejected. Hundreds of ids can exceed the request-line limit of a proxy in between.
- **Requesting API version 9 to get `all`**: rejected, because upstream is removing both.
- **A tri-state parameter replacing `excludeLinked`**: rejected, because existing callers keep `excludeLinked`. Both flags together are a `400`.

**Consequences.** One request makes ⌈linked / 100⌉ document calls and reads at most one truncated row per linked document, for every page. That is fine for hundreds of links. Title order can differ slightly from the plain listing, because Cornerstone does not know the Paperless-ngx database collation.

## Consequences

### Easier

- **Security**: The Paperless-ngx token never reaches the browser
- **Consistency**: All API calls go through `/api/*`, maintaining a single origin for the SPA
- **Schema simplicity**: One `document_links` table instead of three junction tables
- **Future entity types**: Adding document links to new entities (e.g., subsidy programs, budget sources) requires only a new `entity_type` enum value and application-layer handlers
- **Configuration**: Follows established env var patterns; admins familiar with OIDC config will recognize the pattern

### More Difficult

- **No referential integrity on entity_id**: Application layer must handle orphan cleanup when entities are deleted
- **Proxy maintenance**: If Paperless-ngx changes their API significantly, the proxy layer needs updating (mitigated by version pinning)
- **No offline access**: Without caching, Paperless-ngx must be reachable for any document-related feature to work
- **Binary passthrough for thumbnails/previews**: The server must buffer and forward binary responses, adding memory pressure for large PDFs (mitigated by the small user count)

## Deviation Log

| Date       | Section                      | Deviation                                                                                                                                                                                                                                                                                                                                                                                             | Resolution                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                        |
| ---------- | ---------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 2026-09-28 | 5. Paperless-ngx API Version | The ADR pinned **API version 5**. Current Paperless-ngx accepts only versions 9 and 10 (`ALLOWED_VERSIONS`) and answers any other version with 406, so every JSON proxy call failed with `502 PAPERLESS_ERROR`. Separately, tag colours had been `null` since the integration shipped: the code read the numeric `colour` field, which upstream removed in API v2 in favour of the hex `color` field. | Both the wiki and the code were outdated (issue #2097). The ADR now targets **API version 10** via a single `PAPERLESS_API_VERSION` constant, sent on all JSON requests including the upload; binary passthroughs send no `Accept` header and rely on the server default. It documents the 406 mapping to a descriptive `PAPERLESS_ERROR`, the hex `color` mapping with validation, `created` as a date (v9+), and a `string \| number` search score. The API Contract already documented tag `color` as hex and needed no change. The same correction is recorded in the Architecture page's Deviation Log. This section did not previously exist and was created by this entry. |
| 2026-11-15 | 6. Proxy Endpoint Design; 7. Composing local link state into the document list (new) | #2252. §6 listed five proxy endpoints; `GET /api/paperless/correspondents` and `POST /api/paperless/documents` had shipped since without being added, and the Documents page adds `GET /api/paperless/document-types`. The ADR had no rule for combining Cornerstone's link state with a Paperless-ngx listing, which the PO's exact "Hide already linked" ruling requires. | Amendment (decision, not drift): §6 now names the later endpoints and points to the API Contract as the authoritative list. New §7 records the server-side `excludeLinked` composition: a probe that reads `all`, an exact count, an `id__in` page fetch or one bounded over-fetch, no cap, and the filter tag kept on every call. It also records the rejected alternatives (client filtering, lower-bound count, page walk, writing a Paperless tag, capping). Status stays Accepted. Mirrored in the API Contract's Deviation Log. |
| 2026-12-06 | 7. Composing local link state; 8. Only linked documents (new) | #2393 design. §7 says Paperless-ngx sends `all` on every document list response. Paperless-ngx 3.5 sends it only for API versions below 10, and Cornerstone requests version 10. | The ADR was outdated; §8 records it. The `excludeLinked` code needs no change, because its path without `all` is exact. §8 does not use `all`. |
