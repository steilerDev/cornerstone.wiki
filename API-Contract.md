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

All error responses conform to the `ApiErrorResponse` interface defined in `@cornerstone/shared`:

```typescript
interface ApiErrorResponse {
  error: {
    code: ErrorCode;    // Machine-readable error code (see table below)
    message: string;    // Human-readable description
    details?: Record<string, unknown>;  // Optional additional context
  };
}
```

Example response:

```json
{
  "error": {
    "code": "NOT_FOUND",
    "message": "User not found",
    "details": { "id": 42 }
  }
}
```

The `details` field is omitted entirely (not `null`) when there is no additional context.

### Error Codes

All error codes are defined as a `ErrorCode` string literal union type in `@cornerstone/shared`. The `code` field in every error response is constrained to one of these values.

| Error Code | HTTP Status | Description | When Used |
|-----------|-------------|-------------|-----------|
| `NOT_FOUND` | 404 | Resource not found | A specific entity (by ID) does not exist |
| `ROUTE_NOT_FOUND` | 404 | API route not found | The requested `/api/*` path does not match any registered route |
| `VALIDATION_ERROR` | 400 | Request validation failed | Request body, query params, or path params fail JSON schema validation; or business logic validation fails |
| `UNAUTHORIZED` | 401 | Not authenticated | No valid session/token provided |
| `FORBIDDEN` | 403 | Not authorized | Authenticated but insufficient permissions |
| `CONFLICT` | 409 | Resource conflict | Duplicate unique constraint, optimistic locking conflict |
| `INTERNAL_ERROR` | 500 | Internal server error | Unhandled/unexpected server errors |

### Validation Error Details

When `code` is `VALIDATION_ERROR` and the error originates from Fastify's JSON schema validation (AJV), the `details` field contains field-level information:

```json
{
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "Validation failed",
    "details": {
      "fields": [
        {
          "path": "/name",
          "message": "must be string",
          "params": { "type": "string" }
        },
        {
          "path": "/",
          "message": "must have required property 'email'",
          "params": { "missingProperty": "email" }
        }
      ]
    }
  }
}
```

Each entry in `fields` includes:
- `path` -- JSON pointer to the field that failed validation (e.g., `/name`, `/address/zip`), or `/` for root-level errors
- `message` -- Human-readable validation failure message from AJV
- `params` -- AJV-specific parameters for the validation rule (optional, present when AJV provides them)

### Production Error Sanitization

In production mode (`NODE_ENV=production`), `INTERNAL_ERROR` responses always return the message `"An internal error occurred"` regardless of the actual error. This prevents leaking internal details (database errors, file paths, stack traces) to clients. In development mode, the original error message is preserved for debugging.

### HTTP Status Codes

| Code | Usage |
|------|-------|
| 200 | Successful retrieval or update |
| 201 | Successful creation |
| 204 | Successful deletion (no body) |
| 400 | Validation error (malformed request) |
| 401 | Not authenticated |
| 403 | Not authorized (insufficient role) |
| 404 | Resource not found or route not found |
| 409 | Conflict (e.g., duplicate unique constraint) |
| 500 | Internal server error |

### Content Type

All requests and responses use `application/json`.

### Pagination

Pagination conventions will be defined when list endpoints are implemented (EPIC-03).

### Authentication

Authentication headers and flows will be defined in EPIC-01.
