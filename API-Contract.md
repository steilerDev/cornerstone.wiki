# API Contract

The API contract evolves incrementally as each epic is implemented. This page documents endpoint specifications, request/response shapes, and error patterns for all routes.

## Current Endpoints

### Health Check

```
GET /api/health
```

**Auth required**: No

**Response** (200 OK):
```json
{
  "status": "ok",
  "timestamp": "2026-02-07T12:00:00.000Z"
}
```

---

## EPIC-01: Authentication & User Management

### Authentication Flow Overview

Cornerstone supports two authentication methods:

1. **Local authentication** -- Email/password login for the initial admin account (setup flow) and as a fallback
2. **OIDC authentication** -- OpenID Connect for all other users, with automatic provisioning on first login

All authenticated API requests use a server-side session. The session token is delivered as an HttpOnly cookie (`cornerstone_session`). There are no bearer tokens or API keys.

### Session Cookie

| Property | Value |
|----------|-------|
| Name | `cornerstone_session` |
| HttpOnly | `true` |
| SameSite | `Strict` |
| Secure | Configurable via `SECURE_COOKIES` env var (default: `true`) |
| Path | `/` |
| Max-Age | Configurable via `SESSION_DURATION` env var (default: `604800` seconds = 7 days) |

The cookie is set on successful login (local or OIDC) and cleared on logout.

### Environment Variables (Auth)

| Variable | Default | Description |
|----------|---------|-------------|
| `SESSION_DURATION` | `604800` | Session lifetime in seconds (default: 7 days) |
| `SECURE_COOKIES` | `true` | Set `Secure` flag on cookies; set to `false` for local dev without TLS |
| `OIDC_ISSUER` | (none) | OIDC provider issuer URL (e.g., `https://auth.example.com/realms/main`) |
| `OIDC_CLIENT_ID` | (none) | OIDC client ID |
| `OIDC_CLIENT_SECRET` | (none) | OIDC client secret |
| `OIDC_REDIRECT_URI` | (none) | OIDC callback URL (e.g., `https://cornerstone.example.com/api/auth/oidc/callback`) |

OIDC is enabled when all four OIDC variables (`OIDC_ISSUER`, `OIDC_CLIENT_ID`, `OIDC_CLIENT_SECRET`, `OIDC_REDIRECT_URI`) are set. If any are missing, OIDC endpoints return 404.

---

### Auth Endpoints

#### `GET /api/auth/me`

Returns the current authentication state. This is the first endpoint the client calls on app load to determine what UI to show.

**Auth required**: No (returns different shapes based on auth state)

**Response** (200 OK -- authenticated):
```json
{
  "user": {
    "id": "550e8400-e29b-41d4-a716-446655440000",
    "email": "admin@example.com",
    "displayName": "Admin User",
    "role": "admin",
    "authProvider": "local",
    "createdAt": "2026-02-08T10:00:00.000Z"
  },
  "oidcEnabled": true
}
```

**Response** (200 OK -- not authenticated, setup required):
```json
{
  "user": null,
  "setupRequired": true,
  "oidcEnabled": false
}
```

**Response** (200 OK -- not authenticated, setup complete):
```json
{
  "user": null,
  "setupRequired": false,
  "oidcEnabled": true
}
```

**Notes:**
- This endpoint never returns 401. It always returns 200 with the current state.
- `setupRequired: true` means zero users exist in the database; the client should show the setup form.
- `oidcEnabled` tells the client whether to show the "Login with SSO" button.

---

#### `POST /api/auth/setup`

Creates the first admin user. Only works when zero users exist in the database.

**Auth required**: No

**Request body**:
```json
{
  "email": "admin@example.com",
  "displayName": "Admin User",
  "password": "securepassword123"
}
```

| Field | Type | Validation |
|-------|------|------------|
| `email` | string | Required. Valid email format. |
| `displayName` | string | Required. 1-100 characters. |
| `password` | string | Required. Minimum 12 characters. |

**Response** (201 Created):
```json
{
  "user": {
    "id": "550e8400-e29b-41d4-a716-446655440000",
    "email": "admin@example.com",
    "displayName": "Admin User",
    "role": "admin",
    "authProvider": "local",
    "createdAt": "2026-02-08T10:00:00.000Z"
  }
}
```

The response also sets the `cornerstone_session` cookie (the admin is logged in immediately after setup).

**Error responses:**

| HTTP Status | Error Code | When |
|-------------|------------|------|
| 400 | `VALIDATION_ERROR` | Invalid email, password too short, or missing fields |
| 403 | `SETUP_COMPLETE` | At least one user already exists |

---

#### `POST /api/auth/login`

Authenticates a local user with email and password.

**Auth required**: No

**Request body**:
```json
{
  "email": "admin@example.com",
  "password": "securepassword123"
}
```

| Field | Type | Validation |
|-------|------|------------|
| `email` | string | Required. |
| `password` | string | Required. |

**Response** (200 OK):
```json
{
  "user": {
    "id": "550e8400-e29b-41d4-a716-446655440000",
    "email": "admin@example.com",
    "displayName": "Admin User",
    "role": "admin",
    "authProvider": "local",
    "createdAt": "2026-02-08T10:00:00.000Z"
  }
}
```

The response also sets the `cornerstone_session` cookie.

**Error responses:**

| HTTP Status | Error Code | When |
|-------------|------------|------|
| 400 | `VALIDATION_ERROR` | Missing email or password |
| 401 | `INVALID_CREDENTIALS` | Wrong email/password, or user is OIDC-only (no information leakage about which) |
| 401 | `ACCOUNT_DEACTIVATED` | User account has been deactivated |

**Security notes:**
- The `INVALID_CREDENTIALS` error uses a generic message ("Invalid email or password") that does not reveal whether the email exists or the password was wrong.
- Deactivated users receive `ACCOUNT_DEACTIVATED` to distinguish from invalid credentials (the user should contact an admin).
- OIDC users attempting local login receive `INVALID_CREDENTIALS` (they have no password_hash).

---

#### `POST /api/auth/logout`

Destroys the current session and clears the session cookie.

**Auth required**: Yes

**Request body**: None

**Response** (204 No Content): Empty body. The `cornerstone_session` cookie is cleared.

**Error responses:**

| HTTP Status | Error Code | When |
|-------------|------------|------|
| 401 | `UNAUTHORIZED` | No valid session |

---

#### `GET /api/auth/oidc/login`

Initiates the OIDC Authorization Code flow by redirecting the user to the OIDC provider.

**Auth required**: No

**Query parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `redirect` | string | Optional. URL path to redirect to after successful login (default: `/`) |

**Response** (302 Found): Redirects to the OIDC provider's authorization endpoint with:
- `response_type=code`
- `client_id` from config
- `redirect_uri` from config
- `scope=openid email profile`
- `state` = cryptographically random value (stored server-side temporarily for CSRF protection)

**Error responses:**

| HTTP Status | Error Code | When |
|-------------|------------|------|
| 404 | `OIDC_NOT_CONFIGURED` | OIDC environment variables are not set |

---

#### `GET /api/auth/oidc/callback`

Handles the OIDC provider's redirect after the user authenticates.

**Auth required**: No

**Query parameters** (set by the OIDC provider):

| Parameter | Type | Description |
|-----------|------|-------------|
| `code` | string | Authorization code from the provider |
| `state` | string | CSRF state parameter to validate |
| `error` | string | Error code from the provider (if auth failed) |
| `error_description` | string | Error description from the provider (if auth failed) |

**Response** (302 Found): On success, redirects to the app (the path from the original `redirect` parameter, or `/`). The `cornerstone_session` cookie is set.

**Behavior:**
1. Validates the `state` parameter against the stored value
2. Exchanges the `code` for tokens using the OIDC token endpoint
3. Extracts `sub`, `email`, `name`/`preferred_username` from the ID token
4. Looks up the user by `(auth_provider='oidc', oidc_subject=sub)`
5. If no user exists, provisions a new user with role `member` (Story 1.5)
6. If the user exists but is deactivated, redirects to `/login?error=account_deactivated`
7. Creates a session and sets the cookie
8. Redirects to the app

**Error responses** (all via redirect to `/login?error=<code>`):

| Redirect Error | When |
|----------------|------|
| `oidc_not_configured` | OIDC env vars not set |
| `oidc_error` | OIDC provider returned an error |
| `invalid_state` | State parameter mismatch (CSRF) |
| `missing_email` | ID token does not contain an email claim |
| `email_conflict` | Email already used by a different auth provider |
| `account_deactivated` | User account has been deactivated |

**Notes:**
- OIDC callback errors redirect to the login page with a query parameter rather than returning JSON, because this endpoint is called via browser redirect (not AJAX).
- The `email_conflict` case occurs when an OIDC user's email matches an existing local user's email. This prevents account confusion.

---

### User Endpoints

#### `GET /api/users/me`

Returns the full profile of the currently authenticated user.

**Auth required**: Yes

**Response** (200 OK):
```json
{
  "id": "550e8400-e29b-41d4-a716-446655440000",
  "email": "admin@example.com",
  "displayName": "Admin User",
  "role": "admin",
  "authProvider": "local",
  "createdAt": "2026-02-08T10:00:00.000Z",
  "updatedAt": "2026-02-08T10:00:00.000Z"
}
```

**Error responses:**

| HTTP Status | Error Code | When |
|-------------|------------|------|
| 401 | `UNAUTHORIZED` | No valid session |

---

#### `PATCH /api/users/me`

Updates the current user's profile. Only `displayName` can be changed by the user.

**Auth required**: Yes

**Request body**:
```json
{
  "displayName": "New Display Name"
}
```

| Field | Type | Validation |
|-------|------|------------|
| `displayName` | string | Required. 1-100 characters. |

**Response** (200 OK):
```json
{
  "id": "550e8400-e29b-41d4-a716-446655440000",
  "email": "admin@example.com",
  "displayName": "New Display Name",
  "role": "admin",
  "authProvider": "local",
  "createdAt": "2026-02-08T10:00:00.000Z",
  "updatedAt": "2026-02-08T12:00:00.000Z"
}
```

**Error responses:**

| HTTP Status | Error Code | When |
|-------------|------------|------|
| 400 | `VALIDATION_ERROR` | Invalid or missing displayName |
| 401 | `UNAUTHORIZED` | No valid session |

---

#### `POST /api/users/me/password`

Changes the current user's password. Only available for local auth users.

**Auth required**: Yes

**Request body**:
```json
{
  "currentPassword": "oldpassword123",
  "newPassword": "newpassword456"
}
```

| Field | Type | Validation |
|-------|------|------------|
| `currentPassword` | string | Required. Must match stored hash. |
| `newPassword` | string | Required. Minimum 12 characters. |

**Response** (204 No Content): Empty body.

**Error responses:**

| HTTP Status | Error Code | When |
|-------------|------------|------|
| 400 | `VALIDATION_ERROR` | Missing fields or newPassword too short |
| 401 | `UNAUTHORIZED` | No valid session |
| 401 | `INVALID_CREDENTIALS` | Current password is incorrect |
| 403 | `FORBIDDEN` | User is OIDC-authenticated (cannot change password) |

---

#### `GET /api/users` (Admin only)

Returns a list of all users. Supports search filtering.

**Auth required**: Yes (admin role)

**Query parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `q` | string | Optional. Search filter matching email or display_name (case-insensitive LIKE) |

**Response** (200 OK):
```json
{
  "users": [
    {
      "id": "550e8400-e29b-41d4-a716-446655440000",
      "email": "admin@example.com",
      "displayName": "Admin User",
      "role": "admin",
      "authProvider": "local",
      "createdAt": "2026-02-08T10:00:00.000Z",
      "deactivatedAt": null
    },
    {
      "id": "660e8400-e29b-41d4-a716-446655440001",
      "email": "member@example.com",
      "displayName": "Member User",
      "role": "member",
      "authProvider": "oidc",
      "createdAt": "2026-02-08T11:00:00.000Z",
      "deactivatedAt": null
    }
  ]
}
```

**Notes:**
- Returns both active and deactivated users (deactivated users have `deactivatedAt` set)
- No pagination needed for <5 users; will be revisited if the user count model changes
- The `password_hash` and `oidc_subject` fields are never exposed in API responses

**Error responses:**

| HTTP Status | Error Code | When |
|-------------|------------|------|
| 401 | `UNAUTHORIZED` | No valid session |
| 403 | `FORBIDDEN` | User is not an admin |

---

#### `PATCH /api/users/:id` (Admin only)

Updates a user's role or display name. Admins can also update a user's email.

**Auth required**: Yes (admin role)

**Path parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `id` | string | User UUID |

**Request body** (all fields optional, at least one required):
```json
{
  "displayName": "Updated Name",
  "email": "new-email@example.com",
  "role": "admin"
}
```

| Field | Type | Validation |
|-------|------|------------|
| `displayName` | string | 1-100 characters |
| `email` | string | Valid email format |
| `role` | string | `"admin"` or `"member"` |

**Response** (200 OK):
```json
{
  "id": "660e8400-e29b-41d4-a716-446655440001",
  "email": "new-email@example.com",
  "displayName": "Updated Name",
  "role": "admin",
  "authProvider": "oidc",
  "createdAt": "2026-02-08T11:00:00.000Z",
  "deactivatedAt": null
}
```

**Error responses:**

| HTTP Status | Error Code | When |
|-------------|------------|------|
| 400 | `VALIDATION_ERROR` | Invalid fields or no fields provided |
| 401 | `UNAUTHORIZED` | No valid session |
| 403 | `FORBIDDEN` | User is not an admin |
| 404 | `NOT_FOUND` | User ID does not exist |
| 409 | `LAST_ADMIN` | Attempting to demote the last admin to member |
| 409 | `CONFLICT` | Email already in use by another user |

---

#### `DELETE /api/users/:id` (Admin only)

Deactivates a user account (soft delete). Sets `deactivated_at` and invalidates all active sessions.

**Auth required**: Yes (admin role)

**Path parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `id` | string | User UUID |

**Response** (204 No Content): Empty body.

**Error responses:**

| HTTP Status | Error Code | When |
|-------------|------------|------|
| 401 | `UNAUTHORIZED` | No valid session |
| 403 | `FORBIDDEN` | User is not an admin |
| 404 | `NOT_FOUND` | User ID does not exist |
| 409 | `SELF_DEACTIVATION` | Admin attempting to deactivate themselves |
| 409 | `LAST_ADMIN` | Attempting to deactivate the last admin |

**Notes:**
- This is a soft delete: the user record is retained with `deactivated_at` set to the current timestamp
- All active sessions for the deactivated user are deleted immediately
- Deactivated users cannot log in (local login returns `ACCOUNT_DEACTIVATED`; OIDC callback redirects with error)
- An already-deactivated user can be "re-deleted" without error (idempotent)

---

### Route Protection

All `/api/*` routes are protected by a Fastify `preHandler` hook except:

| Unprotected Routes | Reason |
|--------------------|--------|
| `GET /api/health` | Health check for Docker/monitoring |
| `GET /api/auth/me` | Must work without auth to detect setup state |
| `POST /api/auth/setup` | Must work without auth (no users exist yet) |
| `POST /api/auth/login` | Must work without auth (logging in) |
| `GET /api/auth/oidc/login` | Must work without auth (initiating OIDC flow) |
| `GET /api/auth/oidc/callback` | Must work without auth (OIDC provider callback) |

Admin-only routes additionally check `user.role === 'admin'` via a `requireRole('admin')` decorator.

---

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
    "details": { "id": "550e8400-e29b-41d4-a716-446655440000" }
  }
}
```

The `details` field is omitted entirely (not `null`) when there is no additional context.

### Error Codes

All error codes are defined as an `ErrorCode` string literal union type in `@cornerstone/shared`. The `code` field in every error response is constrained to one of these values.

| Error Code | HTTP Status | Description | When Used |
|-----------|-------------|-------------|-----------|
| `NOT_FOUND` | 404 | Resource not found | A specific entity (by ID) does not exist |
| `ROUTE_NOT_FOUND` | 404 | API route not found | The requested `/api/*` path does not match any registered route |
| `VALIDATION_ERROR` | 400 | Request validation failed | Request body, query params, or path params fail JSON schema validation; or business logic validation fails |
| `UNAUTHORIZED` | 401 | Not authenticated | No valid session/token provided |
| `FORBIDDEN` | 403 | Not authorized | Authenticated but insufficient permissions |
| `CONFLICT` | 409 | Resource conflict | Duplicate unique constraint, optimistic locking conflict |
| `INTERNAL_ERROR` | 500 | Internal server error | Unhandled/unexpected server errors |
| `SETUP_REQUIRED` | -- | Setup needed | No users exist (returned in `GET /api/auth/me` response body, not as an error) |
| `SETUP_COMPLETE` | 403 | Setup already done | `POST /api/auth/setup` called when users already exist |
| `INVALID_CREDENTIALS` | 401 | Authentication failed | Wrong email/password on login or password change |
| `ACCOUNT_DEACTIVATED` | 401 | Account disabled | Deactivated user attempting to log in |
| `SELF_DEACTIVATION` | 409 | Cannot deactivate self | Admin trying to deactivate their own account |
| `LAST_ADMIN` | 409 | Cannot remove last admin | Attempting to demote or deactivate the only remaining admin |
| `OIDC_NOT_CONFIGURED` | 404 | OIDC not available | OIDC env vars not set |
| `OIDC_ERROR` | 502 | OIDC provider error | OIDC provider returned an error or is unreachable |
| `EMAIL_CONFLICT` | 409 | Email already in use | OIDC user's email matches a different auth provider's user |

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
| 204 | Successful deletion or action with no response body |
| 302 | OIDC redirects |
| 400 | Validation error (malformed request) |
| 401 | Not authenticated or invalid credentials |
| 403 | Not authorized (insufficient role) or action not permitted |
| 404 | Resource not found or route not found |
| 409 | Conflict (duplicate, self-deactivation, last admin) |
| 500 | Internal server error |
| 502 | Bad gateway (OIDC provider error) |

### Content Type

All requests and responses use `application/json`, except:
- OIDC redirect endpoints (`GET /api/auth/oidc/login` and `GET /api/auth/oidc/callback`) which return HTTP redirects (302)
- `204 No Content` responses which have no body

### Pagination

Pagination conventions will be defined when list endpoints are implemented (EPIC-03). The `GET /api/users` endpoint does not use pagination since the application supports fewer than 5 users.

### User Response Shape

All user objects returned by the API follow a consistent shape. The `password_hash` and `oidc_subject` fields are **never** included in API responses.

```typescript
interface UserResponse {
  id: string;
  email: string;
  displayName: string;
  role: 'admin' | 'member';
  authProvider: 'local' | 'oidc';
  createdAt: string;           // ISO 8601
  updatedAt?: string;          // ISO 8601 (included in profile endpoints)
  deactivatedAt?: string | null; // ISO 8601 or null (included in admin list)
}
```
