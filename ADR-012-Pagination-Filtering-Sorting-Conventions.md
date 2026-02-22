# ADR-012: Pagination, Filtering, and Sorting Conventions

## Status

Accepted

## Context

EPIC-03 introduces the first list endpoint that can return a large number of items (`GET /api/work-items`). We need to establish conventions for pagination, filtering, and sorting that will be reused across all future list endpoints (household items, budget entries, etc.).

Key constraints:

- The application serves fewer than 5 users and is expected to have at most ~1000 work items
- SQLite is the database backend (no need for cursor-based pagination or database-level cursors)
- Simplicity is prioritized over handling millions of rows

### Alternatives Considered

**Pagination:**

1. **Offset-based** (`?page=1&pageSize=25`): Simple, well-understood, works with SQL `LIMIT/OFFSET`. Downside: skipped or duplicated items if data changes between page requests. For <1000 items this is irrelevant.
2. **Cursor-based** (`?cursor=abc123&limit=25`): Better for large datasets with frequent mutations. Adds complexity (opaque cursor encoding/decoding) for no benefit at this scale.
3. **No pagination**: Simple but risks unbounded response sizes as the work item count grows.

**Filtering:**

1. **Query parameter per field** (`?status=in_progress&assignedUserId=...`): Simple, RESTful, easy to construct from URL state.
2. **JSON filter body** (`POST /api/work-items/search` with `{ "filters": {...} }`): More flexible but breaks REST conventions and makes URLs non-bookmarkable.
3. **Filter expression language** (e.g., OData `$filter`): Over-engineered for this application.

**Sorting:**

1. **`sortBy` + `sortOrder` parameters**: Simple, one sort field. Sufficient for the expected use cases.
2. **Multi-field sort** (`?sort=status,-created_at`): More powerful but adds parsing complexity and is rarely needed.

## Decision

1. **Offset-based pagination** with `page` (1-indexed, default 1) and `pageSize` (default 25, max 100).
2. **Query parameter filtering** with field-specific parameters and `q` for text search.
3. **Single-field sorting** with `sortBy` and `sortOrder` (`asc`/`desc`).

All paginated responses use the shape:

```json
{
  "items": [...],
  "pagination": { "page": 1, "pageSize": 25, "totalItems": 47, "totalPages": 2 }
}
```

Small collections (users, tags) that are not expected to grow large do not use pagination.

## Consequences

**Easier:**

- Simple implementation using SQL `LIMIT ? OFFSET ?`
- URL query parameters are bookmarkable and shareable (frontend stores filter/sort state in URL)
- Consistent pattern across all list endpoints
- Frontend pagination components are straightforward

**More difficult:**

- If the application ever scales to millions of items, offset pagination performance degrades (but this is explicitly out of scope per requirements)
- No support for complex filter expressions (e.g., "start_date between X and Y") -- these can be added as additional query parameters per endpoint if needed
- Concurrent modifications may cause items to appear on two pages or be skipped -- acceptable for <5 users
