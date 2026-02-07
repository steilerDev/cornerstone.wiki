# API Contract

The API contract evolves incrementally as each epic is implemented. This page will be updated with endpoint specifications, request/response shapes, and error patterns as routes are added.

## Current Endpoints

### Health Check

```
GET /api/health
```

**Response** (200 OK):
```json
{
  "status": "ok",
  "timestamp": "2026-02-07T12:00:00.000Z"
}
```

## Conventions

### Base URL

All API endpoints are prefixed with `/api/`.

### Error Response Shape

All error responses follow this shape:

```json
{
  "error": {
    "code": "MACHINE_READABLE_CODE",
    "message": "Human-readable description",
    "details": {}
  }
}
```

### HTTP Status Codes

| Code | Usage |
|------|-------|
| 200 | Successful retrieval or update |
| 201 | Successful creation |
| 204 | Successful deletion (no body) |
| 400 | Validation error (malformed request) |
| 401 | Not authenticated |
| 403 | Not authorized (insufficient role) |
| 404 | Resource not found |
| 409 | Conflict (e.g., duplicate unique constraint) |
| 500 | Internal server error |

### Content Type

All requests and responses use `application/json`.

### Pagination

Pagination conventions will be defined when list endpoints are implemented (EPIC-03).

### Authentication

Authentication headers and flows will be defined in EPIC-01.
