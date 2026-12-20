# Architecture

## Overview

Cornerstone is a full-stack TypeScript web application deployed as a single Docker container. It serves a React SPA from a Fastify HTTP server, backed by SQLite for persistence.

```
                    +-------------------+
                    |   Reverse Proxy   |
                    |  (HTTPS/TLS)      |
                    +---------+---------+
                              |
                              | HTTP
                              v
               +--------------+---------------+
               |       Docker Container       |
               |                              |
               |  +-----------------------+   |
               |  |    Fastify Server     |   |
               |  |  (Node.js + ESM)      |   |
               |  |                       |   |
               |  |  /api/*   REST API    |   |
               |  |  /*       Static SPA  |   |
               |  +----+----------+-------+   |
               |       |          |           |
               |       v          v           |
               |   +-------+  +----------+   |
               |   |SQLite |  | React    |   |
               |   | (vol) |  | SPA      |   |
               |   +-------+  | (static) |   |
               |              +----------+   |
               +------------------------------+
                       |
                       | HTTP (proxy)
                       v
               +-----------------+
               | Paperless-ngx   |
               | (external)      |
               +-----------------+
```

## Tech Stack

| Layer                      | Technology                | Version           |
| -------------------------- | ------------------------- | ----------------- |
| Server                     | Fastify                   | 5.x               |
| Client                     | React                     | 19.x              |
| Routing (client)           | React Router              | 7.x               |
| Database                   | SQLite via better-sqlite3 | --                |
| ORM                        | Drizzle ORM               | 0.45.x            |
| Bundler (client)           | Webpack                   | 5.x               |
| Styling                    | CSS Modules               | --                |
| Testing (unit/integration) | Jest (ts-jest)            | 30.x              |
| Testing (E2E)              | Playwright                | 1.63.x            |
| Language                   | TypeScript                | ~6.0              |
| Runtime                    | Node.js                   | 24 LTS (>= 24.15) |
| Container                  | Docker (DHI Alpine)       | --                |

See individual ADRs for detailed rationale: [ADR Index](ADR-Index)

## Package Structure

The project uses **npm workspaces** with three packages:

| Package   | Name                  | Purpose                                           |
| --------- | --------------------- | ------------------------------------------------- |
| `shared/` | `@cornerstone/shared` | TypeScript types shared between server and client |
| `server/` | `@cornerstone/server` | Fastify REST API server                           |
| `client/` | `@cornerstone/client` | React SPA                                         |

See [ADR-007: Project Structure](ADR-007-Project-Structure) for the full directory layout.

## Key Architectural Patterns

### API Design

- REST endpoints under `/api/` prefix
- Standard error response shape across all endpoints:
  ```json
  {
    "error": {
      "code": "RESOURCE_NOT_FOUND",
      "message": "Human-readable description",
      "details": {}
    }
  }
  ```
- Request validation via Fastify's JSON schema (AJV)
- **Pagination**: Offset-based with `page` (1-indexed, default 1) and `pageSize` (default 25, max 100). Response includes `{ items: [...], pagination: { page, pageSize, totalItems, totalPages } }`. See [API Contract](API-Contract#pagination) for full specification.
- **Filtering**: Query parameters per field (e.g., `?status=in_progress&assignedUserId=...`). Multiple filters are combined with AND logic. Text search via `q` parameter.
- **Sorting**: `sortBy` and `sortOrder` (`asc`/`desc`) query parameters. One sort field per request.

### Authentication

See [ADR-010: Authentication Architecture](ADR-010-Authentication-Architecture) for detailed rationale.

**Two sign-in flows** (agents use a personal API token or, through MCP, an OAuth access token instead, see below):

1. **Local authentication**: Email/password login for the initial admin account (setup flow) and as a fallback. Passwords hashed with Node's built-in `crypto.scrypt` at N = 2^17, r = 8, p = 1 (OWASP minimum); legacy N = 2^14 hashes still verify and are rehashed on the next successful login (ADR-010, Amendments).
2. **OIDC authentication**: OpenID Connect via `openid-client` v6 as the primary mechanism. Supports any standard provider (Keycloak, Auth0, Okta, Google, Azure AD, Authentik). By default OIDC signs in **existing** accounts only and never self-registers: the callback resolves by `oidc_subject`, else links the account whose email matches the provider's **verified** email claim (case-insensitive, ambiguous = no match), else rejects. The operator can opt in to just-in-time provisioning with `OIDC_JIT_PROVISIONING=true` (default `false`, #2142): a verified email that matches no account then creates a `member` account (`auth_provider = 'oidc'`, no password), except when the email is ambiguous or initial setup has not run. There is no domain/email allow-list, so the flag is only safe with a provider that restricts sign-in. A linked local account keeps its password and `auth_provider`; the API exposes `oidcLinked`. See [ADR-035](ADR-035-OIDC-Account-Linking).

**Session management:**

- Server-side sessions stored in the `sessions` SQLite table
- Session token: 256-bit `crypto.randomBytes` hex string, delivered as an HttpOnly cookie (`cornerstone_session`)
- Cookie flags: `HttpOnly=true`, `SameSite=Lax`, `Secure=true` (configurable for dev)
- 7-day lifetime (configurable via `SESSION_DURATION` env var)
- Lazy cleanup of expired sessions (hourly interval)
- Instant invalidation on user deactivation (all sessions deleted)

**Route protection (Fastify hooks):**

- **Authentication hook** (`server/src/plugins/auth.ts`): Global `preValidation` hook on all `/api/*` routes, decided by the matched route pattern (`routeOptions.url`). Reads an API token (`Authorization: Bearer cst_…`, #2394) or else the session cookie, validates session, loads user. Exempts public routes (health, auth/me, setup, login, OIDC endpoints).
- **Authorization decorator** (`requireRole('admin')`): Route-level `preHandler` that checks `user.role`. Returns 403 for insufficient permissions.

**Personal API tokens** ([ADR-041](ADR-041-Personal-API-Tokens), implemented in #2394):

- A token acts as its user with the current role, on `/api/*` only. `apiTokenService` creates, lists, revokes
  and validates tokens; only the SHA-256 hash is stored (`api_tokens`).
- **Deny by default.** `server/src/plugins/apiTokenPolicy.ts` lists the route families and single routes a
  token may call; every other protected route answers `403 SESSION_REQUIRED`. **A new route family must be
  added there or kept session-only on purpose**; a test over all registered routes fails until that is
  decided. Never add a token check in a route handler.
- Never log `request.headers`, a secret or its hash.
- The auth hook knows a third credential, the OAuth access token `Bearer csat_…`, accepted only inside an
  MCP tool call (`request.authMethod = 'oauth'`); see [MCP server and OAuth](#mcp-server-and-oauth).

**Roles:**

| Role   | Permissions                                                 |
| ------ | ----------------------------------------------------------- |
| Admin  | Full access: create, edit, delete everything + manage users |
| Member | Create and edit work items, budget entries, comments        |

**Frontend auth:**

- `AuthContext` React context with `useAuth()` hook
- **One session check (#2302):** `AuthContext` is the only caller of `GET /api/auth/me`. It checks once on
  mount and again on `refreshAuth()`; each check aborts the one before it (an `AbortController` per call,
  passed as `getAuthMe({ signal })`), and the unmount aborts the last one. Pages and guards read its
  result (`status`, `user`, `setupRequired`, `oidcEnabled`) and never fetch `/api/auth/me` themselves.
- **`status`** is one of `loading`, `authenticated`, `signedOut`, `setupRequired`, `error`, `signingOut`.
  `isLoading` and `setupRequired` are derived from it.
- **What signs a user out.** `/api/auth/me` is public and answers `200 { user: null }` for a visitor; only
  that, or a real `401` (`isSignedOutError`, `client/src/lib/authFailure.ts`), makes the status
  `signedOut`. An aborted request, a network failure, a 5xx, a 429 or a parse error is transient: with no
  known user the status is `error`; a failed **refresh** of a known session keeps the user and status
  unchanged. A cancelled check is detected with `controller.signal.aborted` (the `apiClient` wraps
  `AbortError` in `NetworkError`).
- **`AuthGuard`** renders from `status` alone: a spinner for `loading`/`signingOut`, a redirect to
  `/setup` for `setupRequired`, a redirect to `/login?next=…` for `signedOut`, the protected outlet only
  for `authenticated` (fail-closed), and for `error` a retry panel on the same URL (h1, tab title,
  "Try again", a `role="status"` line). After a successful retry focus moves to `main`.
- `logout()` sets `signingOut`, then does a full page load of `/login`.
- Components use `useAuth()` for user info, login/logout/setup actions
- **Role-gated routes** (`RoleGuard`, `client/src/components/AuthGuard/RoleGuard.tsx`, #2200): the UI half of
  `requireRole`. A pathless layout route `<Route element={<RoleGuard allow={['admin']} fallback={<NoAccessPage />} />}>`
  wraps the admin-only child routes (`/settings/users`, `/settings/backups`). It renders nothing while the
  session loads, the child routes for an allowed role, and otherwise the fallback **in place** (no redirect,
  URL kept, shell stays), so an admin page never mounts and never fires its API calls for a member. New
  admin-only routes go inside this layout route; the server-side `requireRole` stays the authority, and the
  admin-only Settings tabs are hidden (not disabled) for members. Visual pattern: Style Guide › "No access" page.

#### Initial Setup Flow

On first launch with an empty database, the application requires initial admin setup before any users can authenticate. The setup flow ensures the first user account is created securely.

**Client-side flow:**

1. **App initialization** calls `GET /api/auth/me` to determine the current state
2. If `setupRequired: true` is returned (no users exist), the `AuthGuard` automatically redirects to `/setup`
   (`SetupPage` reads the same `AuthContext` status: a spinner while `loading`, the form only for
   `setupRequired`, a redirect to `/login` for `signedOut`/`authenticated`, and for `error` the same retry
   panel as `AuthGuard`; `LoginPage` likewise redirects on `authenticated`/`setupRequired` and takes
   `oidcEnabled` from the context, #2302)
3. The user fills out the setup form (email, display name, password)
4. On submission, the client calls `POST /api/auth/setup` with the account details
5. After successful setup, the client calls `refreshAuth()` (so `AuthContext` no longer says
   `setupRequired`) and then redirects to `/login` to sign in with the new credentials

**Server-side protection:**

- The `POST /api/auth/setup` endpoint is only accessible when no users exist in the database
- If users already exist, it returns `403 FORBIDDEN` with error code `SETUP_COMPLETE`
- The endpoint validates password strength (minimum 12 characters)
- After creating the admin account, it returns `201 Created` with the user object (no session created)

**State detection via `/api/auth/me`:**

```json
{
  "user": null,
  "setupRequired": true,
  "oidcEnabled": false
}
```

- `setupRequired: true` → client redirects to `/setup`
- `user: null` (and `setupRequired: false`) → client redirects to `/login`
- `user: {...}` → client renders the authenticated app

The setup page is only accessible when `setupRequired` is true. After setup completes, the endpoint returns 403 and the client-side setup route redirects to login.

#### Plugin Registration Order (Updated)

```
config -> errorHandler -> compress -> cookie -> multipart -> db -> helmet -> rate-limit -> auth -> routes -> static
```

The `auth` plugin registers after `db` (session and API token lookups), after `rate-limit` (it calls `fastify.createRateLimit` for failed API token attempts, #2394, and failed OAuth access tokens and token grants, ADR-043) and before routes (to protect all route handlers by default).

**Route plugin registration (#2431).** `server/src/app.ts` registers every route plugin as
`withDisplayName(xRoutes)` (`server/src/plugins/pluginDisplayName.ts`). It sets Fastify's display name to the
plugin's function name, so Fastify does not scan `require.cache` to name the plugin (slow under Jest). The
plugin name stays the same. `server/src/app.pluginNames.test.ts` pins the number of registrations (59
registrations of 58 distinct plugins; `invoiceDepositRoutes` is registered twice). A new route plugin is
registered through `withDisplayName` and changes that count in the same PR.

### MCP server and OAuth

Design: [ADR-043](ADR-043-MCP-Server-And-OAuth-Authorization-Server). **Status:** shipped are the OAuth
server (#2421: metadata, registration, authorize, token, revoke, consent and Connected apps API), the tool
registry (#2423), the consent page and Connected apps card (#2422), the `/mcp` endpoint (#2424) and the
server-side bank report PDF (#2426, ADR-043 §13). Contracts:
[API Contract › MCP and OAuth](API-Contract#mcp-and-oauth-adr-043); tables: [Schema › OAuth](Schema#oauth-adr-043).

- **What:** a remote MCP server at `/mcp` (Streamable HTTP, stateless, JSON responses) inside the Fastify
  process, and Cornerstone as its own OAuth 2.1 authorization server: RFC 9728 and RFC 8414 metadata,
  dynamic client registration for public clients, authorization code + PKCE S256, loopback redirects with
  any port, refresh-token rotation, RFC 7009 revocation, `iss` in authorization responses. Active when
  `MCP_ENABLED` is not `false` (default `true`) and `EXTERNAL_URL` is usable (the issuer; the resource is
  `<EXTERNAL_URL>/mcp`). Without it MCP is inactive with one startup log line (`error` if
  `MCP_ENABLED=true` was set explicitly); the app always starts.
- **Dependency:** `@modelcontextprotocol/server` 2.6.0 (exact pin; `createMcpHandler`, `isLegacyRequest`,
  `WebStandardStreamableHTTPServerTransport`, low-level `Server`), bridged to Fastify by our own code (no
  Express, Hono or `@modelcontextprotocol/node`); `@modelcontextprotocol/client` 2.6.0 is an `e2e`
  devDependency only. The OAuth server is our own
  code; no OAuth library.
- **Layout:** `server/src/plugins/oauthPolicy.ts` (scope → route policy), `server/src/routes/oauth*.ts`
  (metadata, `/oauth/*`, consent and Connected apps API), `server/src/services/oauthService.ts` (clients,
  grants, tokens, cleanup), `server/src/mcp/` (endpoint: `mcpEndpoint.ts` the Fastify routes and hooks, `mcpBridge.ts` Fastify ↔
  web `Request`/`Response` and the two protocol legs, `mcpServer.ts` the low-level `Server` factory
  (`tools/list`, `tools/call`), `mcpToolCall.ts` argument split, dispatch inject and result mapping,
  `mcpAuth.ts` bearer parsing, challenges and the step-up check, `mcpCursor.ts` the `tools/list` cursor,
  `mcpLogging.ts` the dispatch-request test for log suppression; registry: `types.ts` definitions; `toolCatalog.ts` and
  `toolExclusions.ts` the hand-written lists; `toolRoutes.ts` route keys and `isToolRouteKey`;
  `toolNames.ts` name derivation; `toolSchema.ts` input schema and `splitToolArguments`;
  `toolRegistry.ts` collector, `isToolVisible` and `app.mcpTools`). `/.well-known/*`, `/oauth/*` and `/mcp` are outside `/api/` on purpose (protocol
  endpoints with RFC- or MCP-defined shapes); the consent and Connected apps endpoints are session-only
  `/api/` routes.
- **Consent:** `/oauth/authorize` validates and redirects to the SPA page `/connect` (route
  `oauthConsent`, behind `AuthGuard`, so local and OIDC sign-in work). The page posts the decision as
  JSON and navigates to the returned `redirectUrl`; no form post, so CSP `form-action 'self'` stays.
  Consent is shown on every authorization. Connected apps (list + Revoke) live on Settings › Account next
  to the API tokens card.
- **Scopes:** `project` (what personal API tokens reach, minus the file routes, plus `GET /api/config`)
  and `admin` (user administration; backup create, delete, restore), offered only to admins and unchecked
  by default. Never reachable: password, own account (also through `PATCH /api/users/:id` on oneself),
  API and DAV tokens, backup download and upload, the consent and grant routes.
- **Tokens:** opaque, SHA-256 hashed (as ADR-041): `csac_` code (2 min), `csat_` access (1 h), `csrt_`
  refresh (no time limit, rotated, reuse deletes the grant); grants never expire — they end by Revoke,
  user deactivation or deletion, or reuse detection (owner decision; 20 per user). Validity, role and
  deactivation are read live. Demoting an admin strips `admin` from their grants.
- **Tools:** one per catalogued `/api` route, collected by an `onRoute` hook in `buildApp()`, named from
  method + path (`get_work_items_by_id`), input schema merged from params, query and body. A tool call is
  `app.inject()` with the caller's `csat_` token **and** a per-boot dispatch marker; the `/api` auth hook
  accepts `csat_` only with that marker, so the same policy, validation, roles, history and Undo apply as
  in the app, and the token is useless against `/api/*` directly. **A new `/api` route needs an entry in
  `server/src/mcp/toolCatalog.ts` or `toolExclusions.ts`**; the parity test fails until it has one. The
  OAuth route policy allows only catalogued tool routes (static catalog), and the registry exposes only
  routes that policy allows. Registry defects fail closed in every environment: the route is hidden, one
  `error` line is logged, the app still starts. `tools/list` filters by scope and by the role a route's
  `requireRole()` records. No tool moves file bytes.
- **`/mcp` request pipeline** (as built, #2424; order = API Contract › `POST /mcp`): an encapsulated
  plugin-level `onRequest` hook answers `404` while MCP is inactive and `403` for a foreign `Origin`; then
  every method in `fastify.supportedMethods` except `POST` (including `PROPFIND`, `PROPPATCH`, `REPORT`,
  `QUERY`, `TRACE`, and `HEAD` through the automatic HEAD route of `GET`) reaches one route that answers
  `405` (`Allow: POST`) in its own `onRequest`, before any body is parsed; `POST`
  runs the route's `onRequest` chain `[limitRoute, authenticate, requireJson]`. `limitRoute` is
  `fastify.rateLimit({ max: 300, timeWindow: '1 minute' })` placed first by hand: the plugin's own
  route-config hook would be appended **after** the route's `onRequest` hooks, i.e. after auth.
  Authentication sits in `onRequest`, not `preHandler`, because Fastify reads and parses the body (and
  raises `413` / invalid JSON) before `preHandler`; so the body of an unauthenticated request is never
  parsed. The handler then runs the admin step-up check and the bridge. Every `/mcp` response carries
  `Cache-Control: no-store`. Sub-paths (`/mcp/…`) are no route and no SPA path: both not-found handlers
  (production and development) answer them with the JSON `404` `ROUTE_NOT_FOUND`, as for `/api/…`.
- **Server-side bank report (#2426, ADR-043 §13):** `POST /api/source-reports/paperless-upload` renders
  the wizard's report with the shared builders (`@cornerstone/shared/reportPdf`) and the Node engine
  (`server/src/services/reportPdf/`), and files it in Paperless-ngx (a tool, never file bytes). The report
  strings are the client's `budget` and `common` locale files: `npm run copy-report-locales -w server`
  copies them to `server/dist/i18n/{lng}/{ns}.json` (part of `build` and `dev`, like `copy-migrations`);
  under Jest they are read from `client/src/i18n/`. The translator instance is cached per process, so a
  locale JSON change while `npm run dev` runs reaches server-built reports only after a dev restart.
- **CORS:** only on the three metadata documents (`*`, GET). `/mcp` refuses a foreign `Origin` with 403.
- **Audit and logging:** one log line per tool call (tool, client, grant, user, status, duration; never
  argument values or results; argument errors name argument names only). Fastify's own "incoming
  request" / "request completed" lines are off for a dispatched tool-call inject — the `LogController`'s
  `disableRequestLogging` function (`isMcpDispatchRequest`, `mcpLogging.ts`) that is true only when the dispatch header holds
  **this boot's marker**, so an outside request cannot switch off its own logs — because the inject's URL
  carries the arguments. Error lines carry only `err` and the request id, never `request.url` or the
  body. SDK diagnostics (`onerror`, SDK warnings) can quote request content, so they are logged at
  `debug` with the error name only.
  History shows the user, not the client.

### Database

- SQLite stored at `/app/data/cornerstone.db` inside the container (configurable via `DATABASE_URL`)
- Volume-mounted for persistence across container restarts
- WAL (Write-Ahead Logging) mode enabled at startup for better concurrent read performance
- Schema managed via hand-written SQL migrations (see `server/src/db/migrations/`)
- Drizzle ORM provides typed query building on top of better-sqlite3
- snake_case column naming convention

#### Fastify Database Plugin

The database connection lifecycle is managed by a Fastify plugin (`server/src/plugins/db.ts`):

1. **Startup**: Opens a better-sqlite3 connection, enables WAL mode, runs pending migrations, creates a Drizzle ORM instance
2. **Request handling**: All routes access the database via `fastify.db` (Drizzle ORM instance with full schema type inference)
3. **Raw access**: The underlying better-sqlite3 connection is available via `fastify.db.$client` when needed for pragmas or raw SQL
4. **Shutdown**: The `onClose` hook closes the connection, flushing WAL to the main database file

The plugin is registered first in the Fastify app to guarantee the database is available before any route handler executes. If migrations fail, the plugin throws and the server does not start.

**Test-only migrated template (#2431).** `server/src/db/migrationTemplate.ts` holds a test hook,
`setMigratedTemplateForTesting(on)`, which throws unless `NODE_ENV=test`. `server/src/test/setupTests.ts`
switches it on for every server Jest suite. While it is on, the plugin opens a **new** database (a path
that does not exist yet, or `:memory:`) from one migrated image built once per module registry, instead of
replaying every migration. An existing database file still replays its pending migrations. Production never
switches the hook on, so production always replays. A test that must exercise migration replay on a new
database calls `setMigratedTemplateForTesting(false)` first; after `jest.resetModules()` the module state is
fresh, so the hook is off and the plugin replays.

**Test-only better-sqlite3 rebind (#2431).** The better-sqlite3 native addon loads once per Jest worker
process and binds `SqliteError` to the module registry of the first test file that opens a database, so in
later files of the same worker a database error was not `instanceof Error`. `server/src/test/setupTests.ts`
calls `rebindSqliteAddonForTestFile()` (`server/src/test/sqliteAddonRealm.ts`) before each test file, so the
next `new Database()` binds that file's classes and database errors are `instanceof Error` in every test
file, whatever the file order. Production code is unchanged.

#### SQL functions

`server/src/db/sqlFunctions.ts` (`registerSqlFunctions`) registers two deterministic application-defined
SQL functions on the better-sqlite3 connection: `fold(text)`, the case-, accent- and German-digraph-
insensitive search form, and `digits(text)`, the digits of a phone number. The db plugin calls it right
after opening the connection, so every app query can use them; both return `NULL` for `NULL`. They exist
only on connections that register them: every test that queries with them must call
`registerSqlFunctions` on its own connection, and they must never appear in a migration, view, index or
`CHECK` (the migration runner and the backup validator open connections without them). The same fold runs
client-side as `foldSearchText` from `@cornerstone/shared` (`shared/src/lib/searchFold.ts`), the single
definition both sides call. Search (API Contract › EPIC-21 contract 6) uses them with `LIKE` over full
scans, with no FTS index. A list endpoint that offers text search over the same object reuses that
object's search field list from `searchService` rather than a second copy, so the list and the command
search agree on what a text matches (first case: `GET /api/vendors` `q`, #2213).

### Error Handling

All API errors are handled by a centralized Fastify error handler plugin ([ADR-009](ADR-009-API-Error-Handling-Strategy)). The pattern works as follows:

1. **Route handlers and services throw `AppError` subclasses** -- e.g., `throw new NotFoundError('User not found')`. They never construct `ApiErrorResponse` objects directly.
2. **The `errorHandler` plugin catches all errors** and formats them into the standard `ApiErrorResponse` shape (`{ error: { code, message, details? } }`).
3. **AJV schema validation errors are handled automatically** -- Fastify's built-in JSON schema validation produces validation errors that the plugin normalizes into `VALIDATION_ERROR` responses with field-level details.
4. **Unknown errors are sanitized in production** -- Any error that is not an `AppError` or AJV validation error is returned as `INTERNAL_ERROR` (500). In production mode, the message is replaced with a generic string to prevent information leakage.

#### Error Class Hierarchy

```
Error
  +-- AppError (base: code, statusCode, message, details?)
        +-- NotFoundError       (NOT_FOUND, 404)
        +-- ValidationError     (VALIDATION_ERROR, 400)
        +-- UnauthorizedError   (UNAUTHORIZED, 401)
        +-- ForbiddenError      (FORBIDDEN, 403)
        +-- ConflictError       (CONFLICT, 409)
```

Error classes are defined in `server/src/errors/AppError.ts`. The `ErrorCode` type union is defined in `@cornerstone/shared` for cross-package type safety.

#### Logging

- 4xx errors are logged at `warn` level (client mistakes, not server failures)
- 5xx errors are logged at `error` level (genuine server failures for alerting)
- All logging uses Fastify's `request.log` for request-scoped context

#### Plugin Registration Order

```
config -> errorHandler -> … -> routes
```

Full order: [Plugin Registration Order (Updated)](#plugin-registration-order-updated).

The error handler registers after config (to access `NODE_ENV` for production mode detection) but before routes (to catch errors from all route handlers).

### Paperless-ngx Integration

See [ADR-015: Paperless-ngx Integration Architecture](ADR-015-Paperless-ngx-Integration-Architecture) for detailed rationale.

**Communication pattern:** All Paperless-ngx API requests are proxied through the Fastify server. The browser never communicates directly with Paperless-ngx. This keeps the API token secure on the server and avoids CORS issues.

**Proxy endpoints** under `/api/paperless/` provide a curated subset of the Paperless-ngx API:

- `GET /api/paperless/status` -- Check if Paperless-ngx is configured and reachable
- `GET /api/paperless/documents` -- Search/browse documents (with pagination, filtering, sorting)
- `GET /api/paperless/documents/:id` -- Single document metadata
- `GET /api/paperless/documents/:id/thumb` -- Document thumbnail (binary passthrough)
- `GET /api/paperless/documents/:id/preview` -- Document preview/PDF (binary passthrough)
- `GET /api/paperless/tags` -- List all Paperless-ngx tags

**Document linking** uses a polymorphic `document_links` table that stores references between Cornerstone entities (work items, household items, invoices) and Paperless-ngx document IDs. Links are managed via:

- `POST /api/document-links` -- Create a link
- `GET /api/document-links?entityType=...&entityId=...` -- List links for an entity
- `DELETE /api/document-links/:id` -- Remove a link

**Configuration:** Two environment variables control the integration:

| Variable              | Default | Description                                |
| --------------------- | ------- | ------------------------------------------ |
| `PAPERLESS_URL`       | (none)  | Base URL of the Paperless-ngx instance     |
| `PAPERLESS_API_TOKEN` | (none)  | API authentication token for Paperless-ngx |

The integration is enabled when both variables are set. If either is missing, proxy endpoints return `503 SERVICE_UNAVAILABLE`.

**API version pinning:** All upstream JSON requests (including the document upload) include `Accept: application/json; version=10`, from the single `PAPERLESS_API_VERSION` constant in `paperlessService.ts`. Paperless-ngx accepts only versions 9 and 10 and answers any other with 406, which Cornerstone surfaces as `502 PAPERLESS_ERROR` naming the unsupported version. The binary thumbnail/preview passthroughs send no `Accept` header and use the server's default version. See [ADR-015 §5](ADR-015-Paperless-ngx-Integration-Architecture) for the version-dependent field shapes (hex tag `color`, date-only `created`).

**Caching:** No server-side cache in the initial implementation. With fewer than 5 users, request volume is minimal. An in-memory LRU cache can be added later without changing the API contract.

### Dashboard & User Preferences

See [ADR-017: Chart Library](ADR-017-Chart-Library) for the chart library decision.

**Dashboard architecture (retired by #2230):** the dashboard grid of health cards at `/project/overview`,
with per-card client fetches and the `dashboard.hiddenCards` preference, was replaced by **Home** at `/`
(see Key Architectural Patterns › Home). Home reads three server aggregates (`/api/home/*`, EPIC-21
contract 24) plus `GET /api/attention`, so its figures equal the pages they link to by construction, which
the card-per-endpoint design could not guarantee. The card components and the `dashboard` namespace are
deleted; `dashboard.hiddenCards` rows remain in the database but are no longer read (migration 0048 mapped
them once to `home.hiddenSections`).

**User preferences architecture:**

Per-user key-value storage for UI settings (theme, locale, Home sections, "Not now" snoozes, table columns). Stored in the `user_preferences` SQLite table with a `UNIQUE(user_id, key)` constraint for upsert semantics.

- **Key format**: Dot-notation namespacing (e.g., `home.hiddenSections`, `theme`)
- **Value format**: Opaque strings; complex values (arrays, objects) are JSON-encoded by the client
- **Open schema**: The API accepts any string key without server-side validation, allowing the client to evolve preference keys without backend changes. Exceptions (EPIC-21 contract 18): `attention.snoozed` and the four `home.*` keys are validated strictly on `PATCH` (`validateSnoozedPreferenceValue`, `validateHomePreferenceValue`)
- **ThemeContext migration**: On first load, `ThemeContext` checks for a `theme` preference via the API. If none exists but `localStorage` has a legacy theme value, it migrates the value to the preferences API and clears `localStorage`.

### Multi-step wizard state: tier factories

The report wizard (`client/src/pages/ReportWizardPage/wizardReducer.ts`) is the reference implementation of the convention every multi-step flow in the client should follow. Its state is partitioned into **tiers** (selection, sources, report, content, settings, nav), each with a `freshXTier()` factory, and **every reducer case builds its next state by spreading the relevant factories plus explicit field writes — never by an ad-hoc spread of individually-cleared fields.**

The point is the forcing function: adding a field to a tier's TypeScript interface is a compile error in that tier's factory, so the field cannot be silently forgotten by a reset path. This convention exists because three separate defects (#1943, #1946, and the hazard #1947 was raised to close) were all the same bug — wizard state surviving a step it should not have survived. Hand-rolled resets are what let that happen.

**Which state belongs in which tier is decided by its reset lifecycle, not by what it feels like.** Report column visibility (#1973) lives on `ContentTier` alongside `overrides` purely because it must reset when the use case or the source changes; it is not otherwise a "content edit".

**One deliberate tier-membership opt-out exists, and it is the limit.** `DISCARD_EDITS` spreads `freshContentTier()` and then writes `hiddenColumns: state.hiddenColumns` back, because column visibility is a presentation choice rather than a discardable text edit. It is commented at the call site and pinned by its own reducer test. **If a second field ever needs the same treatment, split the tier.** Introduce a presentation tier that `SELECT_USE_CASE`/`SELECT_SOURCE` reset but `DISCARD_EDITS` does not, rather than adding per-field exceptions. Two or more opt-outs mean the tier boundary is in the wrong place, and each additional one weakens the compile-time guarantee the convention exists to provide.

**`aiError` write-backs are an error-display carve-out and do not count toward that limit.** Two reducer cases also write `aiError` back after spreading `freshContentTier()`:

- `SELECT_SOURCE` restores `aiError: state.aiError` unconditionally.
- `DISCARD_EDITS` restores it only when no generation is in flight: `aiError: state.aiRequestId !== null ? '' : state.aiError`. When a request is in flight, the same spread nulls `aiRequestId`, so the stale-request guard in `AI_GENERATION_COMPLETE`/`AI_GENERATION_ERROR` drops the abandoned response, and the error is cleared along with it.

These are not tier-membership opt-outs. `hiddenColumns` survives because its own reset lifecycle differs from its tier's. `aiError` is different: it has no reset lifecycle of its own. It reports the outcome of the last generation attempt, and the `AI_GENERATION_*` events own its value (`AI_GENERATION_STARTED` clears it, `AI_GENERATION_ERROR`/`AI_GENERATION_BLOCKED` set it). The write-backs stop an unrelated action from erasing an error the user has not yet acted on. `SELECT_USE_CASE`, the tier's defining reset, still clears it. A write-back qualifies as an error-display carve-out only if it meets all of these conditions:

- The field reports the outcome of one asynchronous operation.
- That operation's own start event clears the field.
- The tier's defining reset (`SELECT_USE_CASE` here) still clears it.

Anything else is a tier-membership opt-out and counts toward the one-opt-out limit above. If a second error channel ever joins `ContentTier`, give the operation-outcome fields their own structure instead of adding more carve-outs.

**Per-run wizard state is not a user preference.** Column visibility is deliberately _not_ routed through the server-persisted preferences API described above: the appropriate column set varies per recipient, so a sticky per-user value would be wrong more often than right and wrong invisibly. It also keeps a network dependency (and its failure modes) out of a wizard step that has none. Reach for `user_preferences` for stable per-user reading preferences; reach for reducer state for per-document editorial decisions.

### Construction Diary (Bautagebuch)

See [ADR-020: Construction Diary Architecture](ADR-020-Construction-Diary-Architecture) for detailed rationale.

The construction diary is a project-level documentation tool that combines manual entries (daily logs, site visits, deliveries, issues, notes) with automatic system events (status changes, budget breaches, schedule impacts). Key design decisions:

- **Single `diary_entries` table** with a JSON `metadata` column for type-specific fields. 11 entry types (5 manual + 6 automatic) share one table. Metadata validated at the application layer via TypeScript type guards.
- **Polymorphic source references**: Automatic entries link to their source entity via `source_entity_type` + `source_entity_id` (same pattern as `document_links` and `photos`). No FK constraint — diary entries intentionally survive source entity deletion.
- **Fire-and-forget auto events**: The `diaryEventService` is called from existing services after state changes. It never throws or blocks the caller. This ensures diary logging never breaks core functionality.
- **Signatures stored inline**: Base64 `data:image/(png|jpeg|webp)` URLs in the metadata JSON (max 512 KB each, at most 10 per entry; `signerName` at most 300 characters after trimming). Simple storage for small, write-once artifacts.
- **Photo attachments via existing infrastructure**: Uses the `photos` table with `entity_type = 'diary_entry'`. No diary-specific photo endpoints; the photo browser adds bulk tagging (`PATCH /api/photos/tags`, #2226).
- **System events** (#2223, ADR-040): automatic rows carry their parameters in `metadata` (v1) and no
  English text; `client/src/lib/systemEventText.ts` renders them in the UI language, through the shared
  `FeedRow` component (`SystemEventFeedRow`). The display rules (hide delays after a reached milestone,
  collapse exact repeats) run on the server in `server/src/services/systemEventDisplay.ts`, shared by the
  diary list and the History API; `showHidden=true` shows the hidden rows, and `hiddenCount` counts them.
- **History page** (#2224, `/history`, ADR-040 §6, API Contract › EPIC-21 contract 17): all system events,
  newest first, from `GET /api/history`. Items are the diary list's `DiaryEntrySummary`, so the page
  renders them with the same `SystemEventFeedRow` and `renderSystemEvent` (one place for event wording); a
  bank-report submission arrives collapsed into one row with a `batch` summary, and its link row opens the
  funding source page (`routeUrl('fundingSource', { id: batch.budgetSourceId })`, #2243; before #2243 it
  opened the funding source's bank report). A Revert submission is its own collapsed row
  (`batch.kind = 'revert'`), and a reverted submission row shows a Reverted badge. The client groups rows by day (system rows by the local day of
  `createdAt`, people's entries by `entryDate`) in `FeedGroup`s, and renders people's entries with
  `DiaryEntryFeedRow` (#2225). Filters live in the URL (`type`, `object`, `dateFrom`,
  `dateTo`, `q`, `include=diary`); "Show hidden" stays local state. The **object filter** searches
  tasks, invoices and milestones through `GET /api/search` (`types=work_item,milestone,invoice`) and
  matches grants on the client from `GET /api/subsidy-programs` (fetched once per picker session, folded
  with `foldSearchText`): the search API has no grants group, and adding one would change the command
  search; no new endpoint. The Site diary list requests `automatic=false` (people's entries only) and
  links to History; its old `?filterMode=automatic|all` URLs are page-served redirects (Route Map ›
  Page-served query maps). The automatic entry page keeps the Site diary breadcrumb.
- **Site diary list** (#2225, `/diary`, API Contract › EPIC-21 contract 23): people's **saved** entries
  (`automatic=false&status=saved`), grouped on the client by ISO week (Monday to Sunday, computed on the
  `entryDate` string in UTC; `client/src/lib/feedWeeks.ts`). Rows keep the server order, so a week is a run
  of consecutive rows and groups merge across infinite-scroll pages by their Monday key (never two headings
  for one week). Headings "This week", "Last week", else "Week of ‹day›", with the `formatDayRange` range as
  muted detail. Each group is a `FeedGroup` (`components/FeedRow/FeedGroup.tsx`, shared with History's day
  groups); each row is `FeedRow variant="entry"` built by `components/FeedRow/DiaryEntryFeedRow.tsx` from
  `thumbnails`, `photoAreas`, `metadata.vendorName` / `metadata.vendor` and `metadata.workersOnSite`.
  `hideAreas` (#2251) drops the area chips, for a host about one area where every row is "here" (the Area
  page's Latest from the site). Drafts are not in the feed: an "Unfinished" row above it (`status=draft&pageSize=3`, Continue · Discard)
  and `?status=draft` ("Show all n") list them. Filters (type, area, company, dates) are one content
  component in a bottom `Sheet` below 768px and an `AnchoredPanel` from 768px, fed by
  `GET /api/diary-entries/filter-options`; they write the URL live (`replace`), and an invalid date range
  keeps the last valid range in the URL, so no request is made with it. The page's URL calls the company
  filter `companyId`; the API parameter is `vendorId`. Type, outcome and severity chips come from the
  `diaryType` / `diaryOutcome` / `diarySeverity` maps of `useStatusBadgeVariants()`. The former
  `DiaryEntryCard`, `DiaryDateGroup`, `DiaryFilterBar`, `DiaryMetadataSummary`, `DiaryEntryTypeBadge`,
  `DiaryOutcomeBadge` and `DiarySeverityBadge` are retired.
  The entry page's Areas chips link to the Area page (`routeUrl('area', { id })`, Route Map ›
  `/areas/:id`), served by #2251 (P5.7). The same story switched every former interim consumer of the
  Areas index to it: `AreaLink` (Photos page area rows and both photo viewers), command-search area
  results, these diary entry chips, and the Task and Purchase strip Where facts.
- **Photos (spots, #2226)**: the Photos page (`/photos`) is the spot matrix (table from 768px, chips and
  cards below). Photos without an area are a normal **'No area' group**, shown last: a band "No area", a
  row header "‹n› photos" and a quiet "Select photos" button; there is no Unsorted mode, banner, warning
  or Tidy-up row (§2.0 #24). Every cell of that row opens the group, not a spot.
  - **`?areaId=` subtree filter** (#2251; the Area page's Photos fact and "Photos of ‹area›" link here,
    `photos` route `carries: ['areaId']`): when the id names a known area, the page shows only that area
    and its descendants (`subtreeIds` from `lib/areaTree.ts`) and their spots, as one removable
    `FilterChipGroup` chip labelled with the area path (accessible name "‹path›, remove filter"). Removing it navigates to
    the bare pathname with `replace` and focuses the h1. While the filter is active there is **no 'No area'
    group** and therefore no select mode or `StickyActionBar`. An unknown id is ignored (unfiltered page).
  - **Select mode** exists only in the 'No area' group: a `SpotSelectGrid` of `SpotThumbnail` tiles in
    `select` mode (photos of signed entries are not selectable, `diaryEntry.isSigned`), a
    `StickyActionBar` with "Set tags", and `PhotoBulkTagSheet` (Area and Orientation, each defaulting to
    "Leave as is"), which sends one `PATCH /api/photos/tags` (API contract 7) and resolves with its result; the page
    then shows the Undo toast.
  - **The 'No area' group viewer (D-31)**: `/photos/spot/none/none` is the group, not a spot: every
    saved-diary photo without an area, any orientation, read with
    `GET /api/photos/spots/photos?areaId=__none__&orientationId=__any__` (`PHOTO_SPOT_ANY`). h1 and tab
    title "No area", list heading "Photos with no area", "n of N" over the group (1 = newest).
    `/photos/spot/none/<orientationId>` stays valid for old links (no-area photos of that orientation).
  - **Spot viewer** (`SpotViewer`, `PhotoSpotViewerPage`): visible title row, "n of N", a toolbar below
    the photo (Annotate, View original / View annotated when `annotatedAt` is set, and "Details" below
    768px), and full screen on phones (`useImmersiveShell`, App shell and top bar).
  - **`PhotoDetailsPanel`** (`components/photos/`) is the details of **both** photo viewers (spot viewer
    and the entry page's `PhotoViewer`): diary date, area path (`AreaLink`), orientation, caption, and
    **Edit tags** (Area, Orientation, Caption), which sends one `PATCH /api/photos/:id` with the changed
    fields and shows Undo when a tag changed. It is a side column from 768px and a bottom `Sheet` opened
    by "Details" below. Edit tags and Annotate are `aria-disabled` with a reason on signed entries. The
    former `PhotoMetadataSidepanel` (chevron toggle, `#photo-metadata-sidepanel`) is retired.
  - **`PhotoDialogsProvider`** (`client/src/photos/`, rendered once by `App.tsx` inside
    `TagCreateProvider`): pages call `usePhotoDialogs().annotate({ photo, returnFocusRef })`
    (`PhotoAnnotateDialog`) and `bulkTag(…)` (`PhotoBulkTagSheet`), each resolving with the result or
    `null` on Cancel; the hook imports only the context.
    As with `TagCreateProvider`, only `App.tsx` imports the provider, so the dialogs' primary buttons stay
    out of the pages' import closures and the pattern baseline does not rise. The entry page's
    `PhotoViewer` keeps its inline `PhotoAnnotator`.
  - **`AreaLink`** (`components/AreaLink/`): the one link to an area (name or path), a `NavAnchor` that
    passes `useOriginState()`. It targets the Area page (`routeUrl('area', { id })`), served by #2251
    (P5.7); before that it pointed at the Areas index. Used by the Photos page area rows, both viewers'
    details and the Task and Purchase strip Where facts.
- **`FeedRow` `actions` slot** (#2224): an optional `actions?: ReactNode` rendered after the link row,
  used for "Revert submission" (contract 14, #2243). Omitted, it renders nothing (no empty wrapper).
  One hook, `components/FeedRow/useRevertSubmission.tsx`, returns `renderRowActions(entry)` (the button
  for a `batch.kind === 'submission'` row that is not `batch.reverted`, else nothing) and the one
  `ConfirmDialog` the host renders. Its counts come from the row's `batch`, so there is no extra fetch.
  Two hosts use it: the History page passes `actions={revert.renderRowActions(entry)}` to
  `SystemEventFeedRow`, and the funding source page's History tab passes
  `ObjectHistorySection renderRowActions` (new optional prop, forwarded as `actions`). After a revert,
  or when a dialog that ended in a 409 closes, the host reloads its feed through `onChanged`.
- **Immutability rules**: Manual entries are editable by any signed-in household member, and their author (`created_by`) never changes. The entry type can change until the entry is saved (#2220, ADR-022 §7 superseded). Automatic entries cannot be updated but can be deleted (#808). An entry with signatures locks only once saved (`isDiaryEntrySignatureLocked` in `@cornerstone/shared`, #2124): the update returns `403 IMMUTABLE_ENTRY` and its photo mutations also return `403 IMMUTABLE_ENTRY`. Drafts stay fully editable.
- **PDF export**: Server-side PDF generation with embedded photos and signatures. Pure JavaScript library (no native dependencies).

### Internationalization (i18n)

See [ADR-021: Internationalization Architecture](ADR-021-Internationalization-Architecture) for detailed rationale.

**Library:** react-i18next (client-side only). Translations are statically bundled -- no runtime HTTP fetches for translation files.

**Supported locales:** `en` (English), `de` (German). Fallback language: `en`.

**Locale detection order:**

1. Server preference (user_preferences API, key `locale`)
2. localStorage key `locale` (instant hydration)
3. Browser language list: the first entry of `navigator.languages` (falls back to `navigator.language`) whose primary subtag is supported (`de-AT` -> `de`, case-insensitive), else `en`. One shared detector, `detectBrowserLocale()` in `client/src/i18n/detectLocale.ts`, serves both `i18n/index.ts` and `LocaleContext` (#2258)
4. Fallback: `en`

**Locale preference values:** `'en'` | `'de'` | `'system'` (same tri-state pattern as theme preference).

**Form of address (#2298, owner decision 2026-10-16):** German UI text addresses the user informally
("du", "dein", "dich"; imperatives in the du form). Text written *to third parties* keeps the formal "Sie":
the generated cover letters to banks and authorities and the LLM prompt text. A "Sie"/"sie" that refers to
a thing or a third party (an invoice, the recipient) is not an address form and is unaffected. The rule
lives in the glossary, `client/src/i18n/glossary.json` `_meta.addressForm` (one entry per `_meta.locales`
locale, validated by `client/src/i18n/glossary.ts`), and the translator enforces it like glossary terms.
A new locale adds its `addressForm` entry together with its term forms.

**Translation file structure:**

```
client/src/i18n/
  index.ts              # i18next initialization
  en/                   # One JSON file per namespace
    common.json, auth.json, home.json, workItems.json,
    householdItems.json, budget.json, schedule.json, diary.json,
    documents.json, settings.json, errors.json, areas.json,
    history.json, photos.json, photoViewer.json, photoAnnotator.json
  de/                   # Same structure
```

**Key conventions:** Flat dot-notation within each namespace. Prefixes: `nav.*`, `button.*`, `label.*`, `placeholder.*`, `status.*`, `toast.*`, `heading.*`, `empty.*`, `confirm.*`.

**Currency:** Deployment-level setting via `CURRENCY` environment variable (default: `EUR`). Exposed to the client via `GET /api/config` (public, no auth). All users in one instance share the same currency.

**Formatter localization:** All formatters in `client/src/lib/formatters.ts` accept locale and currency parameters. A `useFormatters()` hook wraps them with the current locale and currency from `LocaleContext`.

**Error translation:** Server error messages remain English. The client translates `ErrorCode` values to display messages using the `errors` translation namespace.

**Hard-coded string lint (#2260):** User-facing text in JSX comes from `t()`. ESLint (`no-restricted-syntax` in the client block of `eslint.config.js`, all non-test `client/src/**/*.{ts,tsx}` files, severity `error`) fails on any letter-bearing literal in JSX text, in JSX children and in text attributes (as a string, a template literal, or a direct operand of `?:`, `&&`/`||`/`??` or `+` that is a string or a template literal). The text attributes are `aria-label`, `aria-description` (and the other text-valued `aria-*` attributes), `title`, `placeholder`, `alt`, `label`, `heading`, `message`, `description`, `tooltip`, `caption`, `subtitle`, and any prop ending in `Label`, `Title`, `Message`, `Heading`, `Description`, `Placeholder`, `Tooltip` or `Caption`. A literal counts when it holds a letter (A–Z or a Latin-1 letter), so symbols such as —, ·, × and … stay legal. Non-language text comes from an existing key (the brand name is `common:appName`) or a named module constant (the language endonyms "English" / "Deutsch" are `LOCALE_ENDONYMS` in `client/src/lib/localeEndonyms.ts`, the one source for the language pickers). The selectors live in the same array as the #2129 `error.message` selectors, because a second flat-config block setting `no-restricted-syntax` for the same files would replace that array, not extend it. Blind spots: the rule does not see text in plain object properties (`{ label: 'Save' }` column definitions, menu item arrays) or text passed to helpers other than `t`, and it does not check nested ternaries or operands two or more levels deep; review checks those by hand (implementation checklist › i18n).

**Union-derived keys (#2029):** A string-literal union that must be enumerated at runtime is declared as an `as const` tuple, with the type derived from it so the two cannot drift (`export const SOURCE_REPORT_TYPES = [...] as const; export type SourceReportType = (typeof SOURCE_REPORT_TYPES)[number]`; likewise `BUDGET_SOURCE_TYPES`, `INVOICE_STATUSES`, `ATTACHMENT_TYPES`). The tuple lives in `@cornerstone/shared` when the server also uses the union, and is client-local when only the client enumerates it (`ATTENTION_KIND_WORDS` in `client/src/lib/attention/kinds.ts`). The report key sets are data in `shared/src/lib/reportKeys.ts` (`REPORT_KEY_SETS`, with `REPORT_SKIP_REASONS`), because the server's report renderer uses them too (#2426); `I18N_UNION_KEYS` registers them by reference. Any translation key built from a union member goes through a key set in the `I18N_UNION_KEYS` registry in `client/src/i18n/unionKeys.ts` (`set.key(member)` returns `${prefix}.${member}`), never through a template-literal key at the call site. ESLint (`no-restricted-syntax` in the client block of `eslint.config.js`, #2260) rejects a template-literal or `+`-concatenated key passed to `t`, `dt`, `tXxx` or any `.t(...)` method call (`i18n.t`), or to an `i18nKey` attribute, so a new union key built by template literal fails at lint time. `client/src/i18n/templateLiteralKeys.test.ts` (#2136) backs the rule up: it scans `client/src` for template-literal `t()` keys and fails on any match outside its allow-list, which now holds only one non-i18n entry (the `useColumnPreferences` preference storage key). Counts use i18next plurals (`t(key, { count })`), never a hand-built `_one`/`_other` key. The factory is module-private, so every key set lives in the registry, and `unionKeys.test.ts` iterates the registry against every locale: adding a union member without a translation fails a test instead of rendering a raw key (in the report PDFs, to a bank). The module is pure data with no i18next import, so it respects the injection-only locale contract of [ADR-034](ADR-034-Client-Side-Report-PDF-Generation): consumers pass `set.key(member)` to their own injected or hook-provided `t()`. Each status vocabulary has exactly one canonical key set in the `common` namespace (`statusVocabulary.*`, #2192), whose labels are the glossary v1 words; the domain glossary is read through `client/src/i18n/glossary.ts`, whose former names are the client-side search aliases of API-Contract EPIC-21 contract 6 (`findSearchDestinations`, #2210).

**Dead keys and canonical labels (#2259):** `client/src/i18n/deadKeys.test.ts` flattens every `en/*.json` leaf key and fails on any key that no production source references. It scans the non-test `.ts`/`.tsx` files in `client/src` (except `client/src/test`), `shared/src` and `server/src`, plus the `.sql` files in `server/src/db/migrations`. A key counts as referenced when one of these is true: a string literal equals it, bare (`'section.key'`) or namespaced (`'ns:section.key'`); a plural or context suffix resolves to it (a reference to `count` covers `count_one` / `count_other`, and `label` covers `label_range_one`; up to two `_suffix` parts are stripped); a string literal that ends in `.` is a prefix of it (`'prefix.' + x`); a `t(` template head is a prefix of it (`` t(`prefix.${x}`) ``; other template strings do not count); it is a member key of an `I18N_UNION_KEYS` set; or a SQL migration names it (a reference-data `translation_key`). When the scan cannot see a dynamic key, register its union in `I18N_UNION_KEYS` (`client/src/i18n/unionKeys.ts`); do not add a dummy literal and do not add an allow-list. When a key is really unused, delete it from `en`, and the translator mirrors the delete in `de`. **Canonical labels:** a generic action label (Cancel, Save, Close, Retry) uses `common:button.cancel` / `common:button.save` / `common:button.close` / `common:button.retry`, and a generic loading text uses `common:loading`. A namespaced key such as `t('common:button.retry')` resolves from any namespace's `t`, so a per-namespace duplicate is never added. `client/src/i18n/consolidatedKeys.test.ts` pins the 20 merged keys: it fails if a merged old key comes back in either locale or at a production `t()` call site, or if a canonical value changes its text.

**User content carries its own language (#2233).** Text the user typed (titles that wrap, names,
descriptions, notes, document titles, preview text) is in the household's entries language, not
necessarily the UI language. Such elements get `lang` (the entries language from `useEntriesLanguage()`)
and the `.userText` utility (`client/src/styles/shared.module.css`: `hyphens: auto`,
`overflow-wrap: break-word`, `word-break: normal`), so screen readers pronounce them and browsers
hyphenate them correctly. Use the hook `useUserText()` (`client/src/hooks/useUserText.ts`), which returns
`(extraClassName?) => { lang?, className }`, or the pure `userTextProps(lang, extraClassName?)`
(`client/src/lib/userText.ts`); with no entries language the class is applied without `lang`. **Never** on
translated or fallback strings ("Untitled task", "Document #12"), formatted dates and amounts, or
single-line ellipsised text (summary-strip values, tab labels, breadcrumb crumbs). Text with its own
language keeps it: the report editor applies the report language, not `useUserText`.

**Context tree:**

```
<BrowserRouter>
  <ThemeProvider>
    <LocaleProvider>     <!-- new: mirrors ThemeProvider pattern -->
      <ToastProvider>
        <AuthProvider>
          <ThemeServerSync />
          <LocaleServerSync />  <!-- new: syncs locale on auth -->
          <Routes>...</Routes>
        </AuthProvider>
      </ToastProvider>
    </LocaleProvider>
  </ThemeProvider>
</BrowserRouter>
```

### Frontend Conventions

#### DataTable dual mount and data-testid uniqueness

`DataTable` always mounts **both** the desktop table and the mobile card list; CSS hides whichever does not
match the viewport. Every `data-testid` a page emits through it therefore exists twice in the DOM unless
the two surfaces produce different ids.

- `ColumnDef.render(item, surface)` and `renderActions(item, surface)` receive `surface: 'table' | 'card'`.
- Every testid emitted from those callbacks must come from
  `dataTableTestId(prefix, id, surface)` (`client/src/components/DataTable/dataTableTestId.ts`), which
  yields `prefix-id` on the table and `prefix-mobile-id` on the card.
- `renderCard` and `expandableRows.renderChildCard` are card-only: they use the `-mobile-` form directly.
- **Guard**: `findDuplicateTestIds` (`client/src/test/findDuplicateTestIds.ts`) is asserted in each
  DataTable page's unit test.
- **E2E**: a page-wide `getByTestId(...)` resolves to the desktop id. On mobile viewports target the
  `-mobile-` id or scope the locator to the card.
- **Remaining host (#2246).** Since the five object lists moved to the Object list template, the only
  page that renders `DataTable` is Settings › Users (`UserManagementPage`, enum filters only). The
  component is **kept intact** with its own unit tests: its date, number, entity and string filters,
  `customFilters` and `onRowClick` have no page host today, and pruning them is a separate clean-up, not
  part of an adopter story.
- **Popovers (#2257).** The column filter popover (`DataTableFilterPopover`) and the column-settings
  popover (`DataTableColumnSettings`) are `AnchoredPanel`s: `role="dialog"`, `trapFocus`,
  `focusFirstOnOpen`, portaled to `body`; the trigger carries `aria-expanded`, `aria-haspopup="dialog"`
  and `aria-controls` (the panel id). Escape returns focus to the trigger; outside-press rules are
  AnchoredPanel's. No hand-built overlay is left in `DataTable`.

#### Route map, `routeUrl()` and NavConfig (EPIC-21, ADR-038 §2)

One route source for client, server and E2E (#2201). Details and the staged rollout:
[ADR-038](ADR-038-Information-Architecture-v2) §2–§3 and [Route Map](Route-Map).

- **Module** `shared/src/routes/` (exported from `@cornerstone/shared`): `routeMap.ts` (`ROUTE_MAP`, pure
  data, every entry with `id?`, `from`, `to`, `kind`, `change`, `section`, `guard`, `gate`, `permanent`,
  `carries`, `stage`, `interim?`, `parent?`, `match?`), `routeUrl.ts` (`routeUrl`, `routePattern`,
  `getRouteEntry`, `isRouteServed`; types `RouteId`, `ServedRouteId`, `RouteParams`), `redirects.ts`
  (`LIVE_REDIRECT_ROUTES`, `resolveRedirect`, `effectiveTarget`, `liveConditionalRules`, `conditionHolds`),
  `match.ts` (`resolveLocation`, `matchLocation`, `matchPattern`, `baseFrom`). The folder imports only its
  own siblings and no Node/DOM APIs: E2E page objects and `npm run plan:check` load it **as source**
  (`shared/src/routes/index.js`) without building `shared/`.
- **App URLs only via `routeUrl(id, params?, query?)`**, in client and server code alike (the vCard and
  iCal writers and the OIDC login redirects use it). It accepts served ids only (a planned id is a type
  error), URI-encodes params (pass raw values, never pre-encoded ones) and builds the query with
  `URLSearchParams`. Legacy URLs have no id, so they cannot be emitted. API paths (`/api/…`) are not app
  URLs and stay literals in `lib/*Api.ts`. `client/src/navigation/routeSource.test.ts` fails on any
  string-literal app path in `client/src`, the three server writers, `e2e/pages` and
  `e2e/fixtures/testData.ts`.
- **Router**: `client/src/App.tsx` declares every page `<Route path={routePattern('<id>')}>` and generates
  every plain redirect from `LIVE_REDIRECT_ROUTES` through `RouteRedirect` (`client/src/navigation/`):
  `<Navigate replace>` to `resolveRedirect(target, params, search, hash)`, which carries the query string
  and the hash (target-defined query keys win). There are no hand-written `<Navigate>` redirect routes.
  **Query maps** (`change: 'query-map'`, live from #2202) match a path plus query pair, take precedence
  over that path's plain redirect and **consume the keys they match** (`/schedule?view=calendar` →
  `/schedule/calendar`, not `…?view=calendar`); other pairs and the hash are carried.
- **Conditional routes**: integration gates use the layout route `RouteGate rules={liveConditionalRules(id)}`
  (`client/src/navigation/RouteGate.tsx`); it reads `GET /api/paperless/status` / `GET /api/config`,
  renders nothing while loading, **fails open** on a fetch error and redirects in one hop when a rule's
  condition holds. Role guards stay with `RoleGuard` (see Authentication › Frontend auth); the map's
  `guard: 'admin'` and the `RoleGuard`-wrapped routes must agree (`plan:check`).
- **NavConfig** (`client/src/navigation/navConfig.ts`): sidebar sections in ADR-038 §1 order, views per
  section, phone bar and More sheet, i18n label keys (`common:navigation.*`, glossary canon). It holds
  **route ids, never paths**, under the property `route` (never `to`, which the pattern baseline counts as
  a destination). `navSections(ctx)` drops unserved, admin-only (for members) and Paperless-gated
  (when Paperless is off) entries from the map's `stage`, `guard` and `gate`; it never copies them.
  **Interim views**: a view whose final home does not exist yet carries `interimUntil: <route id>` and is
  shown only while that route is **not** served — staging in the same spirit as the route map's
  `interim`. No interim view is left today: #2242 served `financing` and deleted Money's Funding sources,
  Grants and Bank report views (ADR-038 §1); the mechanism stays for the story that needs it. The story that serves the named route deletes the views from NavConfig. Interim views are not
  views for page identity (`navLabelKeyForRoute` and `isNavView` skip them), so their pages keep their
  `PAGE_LABEL_KEYS` h1 and the "Money" breadcrumb.
  **Interim page content** follows the same rule outside NavConfig: content whose final home is a route
  that is not served yet is rendered only while `!isRouteServed(<route id>)` (from `@cornerstone/shared`,
  derived from the route map's `stage`), with a code comment naming the story that serves the route, and
  its replacement (usually a pointer row) renders under `isRouteServed(<route id>)`. Flipping the route's
  `stage` in that story therefore swaps them with no other edit; the story then deletes the dead interim
  branch. No interim page content is left today (the last one, Project setup's Areas card, was deleted
  by #2218 when it served `areas`).
- **A route change** edits `shared/src/routes/routeMap.ts` and `plan/restructure/routemap.json` (plus the
  [Route Map](Route-Map) page) in the same PR; `npm run plan:check` enforces agreement and that
  `App.tsx` serves every `done`/`interim` entry. A story that builds a target page flips its `stage` to
  `done` and deletes `interim`.

#### Sidebar from NavConfig (EPIC-21, ADR-038 §1)

The sidebar is the navigation (#2205); no page renders a tab row.

- **Rendering**: `Sidebar` (`client/src/components/Sidebar/`) renders `navSections(useNavContext())`:
  primary and quiet groups in one `<nav>` ("Main navigation"), the footer Settings group in a second
  `<nav>` ("Settings"); each group is a `<ul>`, and a section's views are a nested `<ul>` rendered
  **only while the active entry belongs to that section** (no toggle, no hidden-but-focusable items).
  A section entry always opens its main view. `useNavContext()` returns `{ role, paperlessConfigured }`
  and calls `GET /api/paperless/status` only when a served NavConfig route is Paperless-gated
  (`paperlessStatusNeeded()`); it fails closed.
- **Hrefs**: `navHref(route)` (`client/src/navigation/navActive.ts`) builds the href with
  `routeUrl(route)` (one narrow cast, as in `breadcrumbChain`), after asserting that the route is served
  and parameter-free (its `routePattern` has no `:` and is not `*`); it throws otherwise. Home is `navHref('home')` (`/`), never the legacy
  `/project`. Interim section routes take their one-hop redirect.
- **Exactly one active entry, from the route map**: `resolveNavActive(pathname, sections)` matches the
  pathname to its route-map entry and walks the entry and its `parent` chain; the first id that is a
  visible view makes that view active (its section gets the "contains active" style, never the active
  style); else the first id that is a section main route makes that section active; else the section that
  owns the entry's route-map `section` (`navSectionForRoute`), which covers interim aliases and pages
  reached only by links. No match, the `System`/`Auth` sections or a section the user cannot see yield
  `null` (nothing highlighted, no views open). Links set `aria-current="page"` from this result;
  `NavLink` prefix matching is not used (it highlights two entries and cannot express "contains active").
- **History (ADR-038 §1 rule 8)**: a sidebar link **replaces** the current history entry when the user
  switches within the current section and the current page is that section's entry or one of its views:
  `replace = isCurrent && active.exact`, where `isCurrent` means the link's section is the active section
  and `NavActive.exact` means the matched page is itself the active entry (not a page below it). This
  covers view to view (Schedule → Calendar) and view to section entry (Calendar → Tasks). A sidebar link
  **pushes** from a detail page (a task → Schedule, since `exact` is false) and into another section.
  Nested view links use the same `replace` value as their section.
- **No tab rows**: the ten copied tab arrays, `pages/shared/budgetTabs.ts` and `ScheduleSubNav` are
  deleted and `PageLayout` has no `subNav` slot. `client/src/navigation/noTabRows.test.ts` (TypeScript AST over
  non-test `client/src`) fails on a tab array (an array literal of two or more objects that each have
  `to`/`href` and `label`/`labelKey`), on a `SubNav` import or `SubNavTab` outside `components/SubNav/`,
  on any `ScheduleSubNav` and on a `subNav` JSX attribute. `SubNav` is **deleted** (#2233): the guard
  asserts the folder is gone and flags a `SubNav` import from anywhere. The one tab component is
  `ObjectTabs` (Detail template below): its ids are a string tuple (`OBJECT_TAB_IDS`), not an array of
  `to`/`href` + label objects, so it never trips the guard, and its same-page `?tab=` hrefs are computed
  from `useLocation()`, not written as app paths.
- **Admin views** (Users, Backups, Integrations) are hidden from members by `navSections`; the routes stay
  role-guarded (`RoleGuard`, D-23), so hiding is never the only protection.

#### Page identity (EPIC-21, ADR-038 §1)

Every page states where the user is: an h1, the browser tab title, a breadcrumb of its parents and a Back
link to where the user came from (#2202 for Tasks, Purchases and Milestones, #2203 for Money, #2204 for Site diary, Photos,
Settings, sign-in and the not-found and no-access pages). Everything is derived from the route map and NavConfig; no page
hard-codes a parent, a section name or a path.

- **h1**: the page or object name. Object pages use the object's title (fallback "Untitled ‹type›"); the
  loading and error states use the type name and not-found uses "‹Type› not found". The h1 text is also
  the page segment of the tab title.
- **Tab title** `‹page or object› · ‹section› · ‹house name›` (separator U+00B7). Pages call
  `useDocumentTitle(h1Text)` (`client/src/hooks/`). `composeDocumentTitle` (`client/src/navigation/pageIdentity.ts`)
  trims each part, drops an empty page and a section equal to the page, and falls back to the product
  name `Cornerstone` when no house name is set. The section label is the NavConfig section that owns the
  route-map entry's `section`; the house name comes from `HouseNameProvider` (`client/src/contexts/`,
  `GET /api/settings` once per signed-in user; Manage pushes a renamed house in without a reload).
- **Title ordering**: `RouteTitleFallback` at the app root sets `‹section› · ‹house›` in a
  **`useLayoutEffect`** keyed on the pathname; a page's `useDocumentTitle` sets the full title in a
  passive **`useEffect`**, which runs after every layout effect of the same commit. So a page that has
  not adopted the hook never keeps the previous page's title, and an adopting page always wins. The hook
  has **no cleanup** (a passive cleanup would run after the fallback and overwrite it) and depends on the
  pathname, so two objects with the same name still re-assert the title. It also depends on the **real**
  location key (`useRealLocationKey()`, `client/src/navigation/realLocation.ts`; falls back to
  `useLocation().key` without a provider): opening or closing a dialog route changes the real location
  but not the display location, and the page behind must re-assert its title when the dialog closes
  (see Dialog routes).
- **Title options**: `useDocumentTitle(pageTitle, { section?, house?, overlay?, prefix? })`; `section`
  and `house` default `true`, `overlay` defaults to `false`, `prefix` to none.
  `section: false` drops the section segment (No access renders at an admin route, but its title is
  "No access · ‹house›"). `house: false` uses the product name `Cornerstone` instead of the house name
  (sign-in and setup always say "· Cornerstone", even in the instant before a signed-in user is
  redirected away). The effect depends on the two booleans (`options?.section !== false`,
  `options?.house !== false`), never on the options object, so an inline object literal does not re-run it.
  `overlay: true` (#2212) marks a dialog's title (ObjectForm): while any overlay title is mounted (a
  module counter), page titles do not write `document.title`, however late a lazy page behind the
  dialog mounts; the page re-asserts its title on the navigation that closes the dialog.
  `prefix` (#2231) is a string put in front of the whole title, separated by one space
  (`composeDocumentTitle({ …, prefix })`; a null or blank prefix leaves the title unchanged). Only Home
  uses it: while Needs attention has rows, Home's title is `(n) Home · ‹house›`, where `(n)` is the same
  `home:count` string as the Needs-attention heading detail and n is `data.count` from the shell
  attention state (see App shell › Attention state and bell). Other pages carry no prefix.
  `RouteTitleFallback` is **unchanged** and never adds the prefix: it runs in a layout effect, and Home's
  passive title effect re-asserts the prefixed title in the same commit on every dependency the
  fallback has, so a prefix-less title never paints on Home. Making the prefix app-wide later would mean
  moving `AttentionProvider` above `RouteTitleFallback` and giving the fallback the prefix.
- **Breadcrumb = parents only**, built by `breadcrumbChain()` from the route map's `parent` links (root
  first, unserved ancestors skipped). Labels come from NavConfig (`common:navigation.*`), else from
  `PAGE_LABEL_KEYS` (see below); an object
  parent without a NavConfig label uses the name the page passes in `objectNames` (keyed by route id) and
  is omitted until it has loaded. A value of `null` in `objectNames` means **"this ancestor does not
  apply"**: the row is skipped entirely, it is not pending, and it is not the nearest parent for Back
  suppression. `undefined` (or an absent key) keeps meaning "still loading". Only the draft diary edit
  page uses `null`: a draft continues the create flow and has no entry page yet, so its trail is "Site
  diary" and its h1 is "New diary entry". The current page is never an item (the h1 says it). **Views** (a
  NavConfig section main route or a `views[]` route, incl. the interim alias `vendors` → Companies; the
  former `dashboard` alias is a redirect to Home since #2230) show neither a trail nor Back. Non-view pages render
  `<PageBreadcrumbs objectNames={…}>` (`client/src/navigation/`) first, in **every** state (loading,
  error, not-found), since the parents do not depend on the object.
- **`extraParents`** (#2251): a page whose parents are data rather than route-map links passes
  `<PageBreadcrumbs extraParents={[{ label, href, dynamic }]}>` (`BreadcrumbLink[]`); `usePageBreadcrumbs`
  appends them **after** the route-map chain, root first. The Area page passes the area's ancestors (each
  linking to its own Area page, `dynamic: true`), so its trail is "Areas › Building › Floor". The page
  renders the plain `<PageBreadcrumbs />` while loading or on error (route chain only) and adds the extra
  parents once the record has loaded. With extra parents, the **nearest parent** for Back suppression
  (below) is the last extra parent, not the last chain entry.
- **Placement**: pages built on `PageLayout` pass `breadcrumbs={<PageBreadcrumbs />}`; the slot renders
  directly above the header row with no wrapper (`Breadcrumbs` renders nothing when empty, so no space is
  reserved). Pages without `PageLayout` render `<PageBreadcrumbs>` themselves, above their header row.
  Inside `AppShell` the row is **always portaled** into the top bar's slot (`BreadcrumbSlotContext`), at
  every width (#2206, #2207). From 1024 px (`TOP_BAR_MEDIA_QUERY`) it renders `Breadcrumbs layout="bar"`
  (one line, no wrapping, the object crumb shrinks first). Below 1024 px it renders
  `Breadcrumbs layout="compact"`: a single "‹ ‹target›" link, where the target is the Back origin, else
  the nearest parent; nothing renders when there is neither (a view), and the compact top bar then shows
  the house name in its place. The compact link's test id is `breadcrumbs-back` for the origin and
  `breadcrumbs-parent` for a parent, so E2E's Back locator is valid at every width. The inline row
  (`layout="page"`, above the page's header row) renders **only outside `AppShell`** (no slot: sign-in,
  setup, unit tests). `PageBreadcrumbs` renders exactly one `Breadcrumbs`, so there is never a second
  "You are here" landmark. Pages keep passing `<PageBreadcrumbs>` as before and do not know where it
  renders.
- **Page-label registry**: a non-view page with a fixed h1 that can be an origin (e.g. Bank report,
  Funding sources, Grants) registers its `common:navigation.*` key in `PAGE_LABEL_KEYS` (route id → key,
  `client/src/navigation/pageIdentity.ts`), and its h1 uses the same key so the two cannot drift. The
  registry names the page as a Back origin (`originLabelKeyForPath`) and as a chain label when it is a
  parent (`pageLabelKeyForRoute`). It does **not** make the page a view: `isNavView` stays NavConfig-only,
  so registered pages keep their trail. The registry holds keys only, never a `to`.
- **Back to origin** travels in router location state, `{ origin: { to, name? } }`: `to` is the full
  origin URL (pathname + search + hash); `name` is set only when the origin is an object page and is its
  display title. Labels are never stored translated: at render time the label is `name`, else the
  NavConfig label of the route `to` matches, else its `PAGE_LABEL_KEYS` label, else no Back link. Back is suppressed when the origin
  pathname equals the current pathname or the nearest breadcrumb parent (the last of chain + `extraParents`).
  Back is a normal push to `to`,
  never `history.back()` (scroll/zoom restore is story 5.3), with one exception: the **compact Back
  rule** (#2207). The compact top-bar link calls `navigate(-1)` on a plain left click only when React
  Router's `history.state.idx > 0` **and** the previous in-app pathname equals the pathname of the
  link's target. Otherwise it follows its href like any link (push). Plan §4.6 says "history.back()
  when the previous entry is in-app"; taken literally, "‹ Tasks" could return to the Schedule, so the
  label must name the page Back leads to. `AppShell` tracks the previous pathname
  (`useTrackPreviousPath`, `PreviousPathContext` in `client/src/navigation/previousPath.ts`), read
  lazily at click time and never during render; `PageBreadcrumbs` passes the check to `Breadcrumbs` as
  `shouldGoBack(href)`. Modified clicks (new tab, middle click) always follow the href
  (`isPlainLeftClick`, `client/src/lib/plainClick.ts`).
- **Origin validation**: `readOrigin(state)` (`client/src/navigation/origin.ts`) is the **only** reader
  of `origin`. It accepts `to` only when `safeAppPath` accepts it (see **In-app path rule** below) and
  drops a `name` that is empty or longer than 200 characters after trimming, so history state written by
  other code (or a crafted `history.replaceState`) can never become a `javascript:` or cross-origin `href`.
- **In-app path rule (`safeAppPath`)**: `safeAppPath(value)` (`shared/src/routes/safePath.ts`, exported
  from `@cornerstone/shared`) is the **single** rule for every URL taken from a query parameter, history
  state or a request: the server's OIDC `redirect` (`isSafeRedirect`), the sign-in page's `next`
  (`readNextParam`), the origin's `to` (`readOrigin`) and a dialog route's background location
  (`readBackground`, #2212). It returns the value unchanged or `null`; it
  never decodes or rewrites. Accepted: a string of 1 to `MAX_APP_PATH_LENGTH` (2048) characters that
  starts with `/`, does not start with `//`, and contains no `\`, no `://` and no ASCII control character
  (U+0000 to U+001F, U+007F). Browsers read `\` as `/` and strip tab and newline inside URLs, so
  `/\x` and `/<tab>/x` both become `//x`. Such a value reaches `navigate`, an `href` or a `Location`
  header only through this rule; a second hand-written check is a defect.
- **Deep links through sign-in** (fixes D-13): `AuthGuard` sends a signed-out user to
  `routeUrl('login', undefined, { next })`, where `next` is the full requested URL (pathname, search and
  hash). It is omitted when the URL is exactly `/`, so the plain sign-in URL stays `/login`.
  `LoginPage` reads `next` with `readNextParam`, which applies `safeAppPath` and also ignores a `next`
  whose pathname is the sign-in or setup page (no loops).
  - **Local sign-in**: after `login()` succeeds, `await refreshAuth()` and only then
    `navigate(next ?? routeUrl('home'), { replace: true })`. Without the refresh, `AuthContext.user` stays
    `null` until a reload, so `RoleGuard` shows "No access" to an admin and `HouseNameProvider` never
    loads the house name. The "already signed in" check on `/login` navigates the same way.
  - **SSO**: the button calls `/api/auth/oidc/login?redirect=<encoded next>`. The server stores the value
    with the OIDC state and redirects there after the callback (a full page load, so no refresh is
    needed). Callback error redirects carry `&next=` when the state is known (API Contract ›
    `GET /api/auth/oidc/callback`), so a retry still lands on the deep link.
- **Senders**: every in-app link or `navigate()` that opens an object page passes
  `state={useOriginState(name?)}`, except the object's own list page (Back would be suppressed anyway).
  Openers on pages without a NavConfig label still pass origin; Back simply does not render there until
  those pages get names.
- **History rules** (plan §4.6):
  - create success: `navigate(detail, { replace: true, state: forwardOriginState(location.state) })`, so
    Back never returns to an empty form and the original origin survives;
  - create Cancel: `navigate(originHrefOr(location.state, list), { replace: true })`. On a dialog route
    opened over a page (a valid `background` in history state) Cancel is `navigate(-1)` instead; see
    Dialog routes › Close paths;
  - edit Save/Cancel, and every edit-like flow that returns to its target (e.g. Split with AI returning to
    the invoice): `navigate(-1)` when the page was opened from that target (the origin pathname equals the
    target's `routeUrl`), else `navigate(target, { replace: true })`, so history keeps no duplicate entry;
  - document-start flows (a page whose mount starts work, e.g. the Paperless review that runs an AI
    extraction): success replaces the page with the created object (`replace: true`, origin forwarded),
    and Cancel replaces it with `originHrefOr(…)`, so browser Back never re-enters the flow;
  - delete success: `navigate(list, { replace: true })`;
  - filters, paging and sort: `setSearchParams(…, { replace: true })` (`useTableState` does this for every
    list);
  - sidebar: switching between views of the current section replaces when the current page is that
    section's entry or one of its views (`replace = isCurrent && active.exact`); a sidebar click from a
    detail page or into another section pushes (see Sidebar from NavConfig › History);
  - nothing pushes an entry on mount.
- **Baseline**: `Breadcrumbs` renders anchors through `useHref` + `useLinkClickHandler` and **never a
  react-router `Link`**, and its data uses `href`, never `to`, so importing it adds no destinations to the
  click-count baseline (`plan/restructure/scripts/build-baseline.mjs`).

#### App shell and top bar (#2206, #2207)

The shell has two layouts, switched at 1024 px. **From 1024 px**: the sidebar and the desktop top bar
(breadcrumb row on the left; Search, live since #2211 (see Command search); the Needs attention
bell, live since #2231 (see Attention state and bell); the New menu, live since #2212; the user
menu on the right). **Below 1024 px** (phones
and tablets alike, no separate rail): the compact top bar, the bottom bar and the More sheet. There is
no drawer, no floating menu button and no overlay.

- **Structure**: `AppShell` reads `useMediaQuery(TOP_BAR_MEDIA_QUERY)` and **mounts** one layout; the
  other is not in the DOM (never CSS `display: none`). So there is exactly one "Main navigation"
  landmark, one banner and one Log out at any width.
  - ≥ 1024 px: `Sidebar` · `div.shellColumn` › (`TopBar variant="desktop"`, `div.mainContent` › `main`).
  - < 1024 px (`.appShell.compact`): `div.shellColumn` › (`TopBar variant="compact"`, `BottomBar`,
    `div.mainContent` › `main`) · `MoreSheet` (a sibling of the column, so it can mark the column
    `inert` while open). `Sidebar` is not mounted.

  `AppShell` owns the navigation model for both layouts: `navSections(useNavContext())` and one
  `resolveNavActive(pathname, sections)` result, passed to `Sidebar`, `BottomBar` and `MoreSheet`. So
  one rule decides the highlight at every width (ADR-038 §1 rule 3). The providers
  `ShortcutRegistryProvider`, `BreadcrumbSlotContext`, `PreviousPathContext` and `ViewMenuContext`
  wrap the whole shell. `AttentionProvider` (#2231) wraps both layouts from outside: the exported
  `AppShell` is `<AttentionProvider><AppShellFrame /></AttentionProvider>`, so the frame can read the
  attention state for the Home slot badge.
- **Why the top bar sits outside `.mainContent`**: `.mainContent` has `overflow-y: auto`, but it never
  scrolls. The document scrolls, because `.appShell` sets `min-height` (`100vh`, then `100dvh`), not
  `height`. A `position: sticky` bar inside `.mainContent` would stick to a box that never scrolls, so
  it would scroll away with the page. The bar is the first child of the non-scrolling `.shellColumn`,
  so it sticks to the viewport. `.mainContent` keeps `overflow-y: auto` because it contains horizontal
  overflow of wide pages. Never move the bar into `.mainContent`. A page that needs a sticky column
  marks it `data-sticky-column`; from 1024 px the shell then sets `.mainContent` to
  `overflow: visible`. Such a page must not be wider than the viewport (today only History).
- **Shell breakpoint 1023/1024**: the switch is the single JS media query `TOP_BAR_MEDIA_QUERY`
  (`client/src/navigation/breadcrumbSlot.ts`). The shell CSS (`AppShell`, `Sidebar`, `TopBar`,
  `BottomBar`, `Sheet`, `MoreSheet`) has no width breakpoint of its own; `Sheet` only centres its panel
  from 768 px. The `1024px` media queries of page content (DataTable, budget pages and others) are
  content layout and are not part of this rule. E2E `AppShellPage.isCompact()` uses `< 1024`.
- **Compact top bar** (`TopBar variant="compact"`): the breadcrumb slot (holding the compact Back link,
  see Page identity › Placement), the house name (`HouseNameProvider`, else the product name), shown
  only while the slot is empty (`.slotCompact:has(> *) + .houseName`), the page title, and a search icon
  (opens the full-screen command search, #2211). The title is the page's h1 text once that h1 has scrolled up under the bar
  (`useScrolledPastHeading`, `client/src/hooks/`: an `IntersectionObserver` on the `main` h1, re-attached
  by a `MutationObserver` when the h1 changes, reset per `location.key`); it is `aria-hidden` because the
  h1 already names the page. There is no avatar, New or bell below 1024 px: the More sheet holds the user
  block.
- **Bottom bar** (`client/src/components/BottomBar/`): a `<nav>` "Main navigation", `position: fixed` to
  the bottom, with the safe-area insets as padding. Its slots come from NavConfig's id tuple `PHONE_BAR`
  (`home`, `diary`, `capture`, `photos`, `more`), never from an array of link objects (the baseline
  counts `to` objects, and `noTabRows` flags label+href arrays). Home, Site diary and Photos take the
  section's label and `navHref(section.route)`; the ＋ slot (id `capture`) is a `button` labelled
  `topBar.new` that opens the **New sheet** (`CreateSheet`, #2212; `aria-haspopup="dialog"`,
  `aria-expanded`, `aria-controls` the sheet, never `aria-current`); since P2.3 (#2222) the sheet starts
  with the Log now tiles for one-tap capture (see **Log now tiles**). More is a
  `button` (`aria-haspopup="dialog"`, `aria-expanded`, `aria-controls` the sheet). Section slots
  replace exactly like the sidebar (`replace = isCurrent && active.exact`). **More is highlighted**
  (`aria-current="true"`) when the active section is not one of `PHONE_BAR_SECTIONS`, i.e. it lives in
  the sheet; a member on an admin URL (No access) therefore highlights More, as the sidebar highlights
  Settings. 404 and unknown routes highlight nothing. The Home slot shows the Needs-attention
  count (`homeBadge`, wired by `AppShell` from `useShellAttention().data?.count` since #2231) as a
  `CountBadge` (`components/Badge/CountBadge.tsx`, position class `.homeBadge`); the slot's
  `aria-label` (`navigation.homeAttention_*`) carries the exact count. No badge at 0, while loading or
  after an error.
- **Attention state and bell (#2231).** One attention state per signed-in shell:
  `AttentionProvider` (`client/src/attention/`) owns the app's only `useAttention()` call
  (`GET /api/attention`, API contract 1) and exposes it with `useShellAttention()` (throws outside the
  provider) as `ShellAttention` = `UseAttentionResult` plus `refreshStale(maxAgeMs)` and `homeHeadingRef`.
  Four places read it: Home's sections, the desktop bell, the bottom bar's Home slot and Home's tab title.
  So an optimistic `removeRow` (a status action or Not now, on Home or in the bell) changes the badge, the
  Home heading and the title in the same render. No page or component calls `useAttention()` itself.
  - **Count rule**: the shown number is the server's `data.count` only (unsnoozed Needs-attention rows,
    an N2 group counting as 1; `tidyUp` and `standing` never count, and `includeSnoozed` does not change
    it). The badge and the title prefix show only when `data !== null && data.count > 0`, the same
    condition as Home's heading detail, so there is never a "0", a guess or a stale number while loading
    or after an error. Badges cap their text at `99+`; headings, the title and accessible names show
    the exact number.
  - **Refresh policy**: every refresh is silent (data stays on screen); there is **no polling**. A
    real route change (`useRealLocationKey()` changes, never on first mount), the tab becoming visible
    (`visibilitychange`) or the window gaining focus, and opening the bell each call
    `refreshStale(ATTENTION_STALE_MS)` (60 s): it refetches only when the last request **started** 60 s
    or more ago. Home's mount calls `refreshStale(HOME_ATTENTION_STALE_MS)` (2 s), so Home stays as fresh
    as before while the provider's first load and a route-change refresh are not repeated. The provider
    stamps the request time in its wrapped `refresh`, `retry` and `setIncludeSnoozed` and, for the
    first load, in a mount **layout** effect (never `Date.now()` during render). A layout effect runs
    before every passive effect of the commit, so Home's mount-time `refreshStale` (a child's passive
    effect, which runs before the provider's) already sees the stamp; a passive stamp loaded twice. The constants and `NEEDS_ATTENTION_LIMIT` (8) live in
    `attention/attentionContext.ts`, so the shell never imports a page file. `AppShell` renders only
    under `AuthGuard`, so nothing is fetched while signed out.
  - **Bell** (`components/TopBar/AttentionBell.tsx`, desktop top bar only; there is no bell below
    1024 px, where the Home slot carries the count): a `button` (`aria-haspopup="dialog"`,
    `aria-expanded`, `aria-controls` only while open; name "Needs attention", or "Needs attention, n"
    when n > 0) with a `CountBadge`. It opens an `AnchoredPanel` (`role="dialog"`, `trapFocus`,
    `placement="bottom-end"`, `layer="dialog"`, `closeSignal={location.key}`): a sticky header (h2
    "Needs attention", focused on open through a callback ref because `FloatingPortal` mounts one commit
    late, plus Home's `(n)` detail), a body (Skeleton on first load; FormError plus Try again after a
    failed first load; EmptyState when empty; else `AttentionList` with the unsnoozed rows, first 8 then
    "Show all (n)") and a sticky footer link **Open Home** (`btnSecondary`, never primary). The popover
    has no catch-up "Review all" line. Clicking the bell while open closes it.
  - **Bell focus rules**: Escape returns focus to the bell. An outside press returns focus to the bell
    only when focus would otherwise be lost (`document.activeElement` is `body`), so it never
    steals focus from the control the user just pressed. A row's link closes the panel (`onNavigate`)
    and the target page takes focus as usual. **Open Home** on Home navigates with `replace` and, after
    the route dismiss, focuses Home's Needs-attention h2 (`homeHeadingRef`); from any other page it is a
    normal push and focus is not moved.
- **More sheet** (`client/src/components/MoreSheet/`): `Sheet` content. A `<nav>` "More" lists the
  remaining sections in NavConfig's `MORE_SHEET` groups (Tasks · Purchases · Money · Companies; Areas ·
  History · Documents [Paperless only]; Settings), filtered by `navSections`, each a `NavAnchor` that
  closes the sheet before it navigates. The **user block** comes last: name and role, Account, Theme and
  Language (radio groups that toggle in place and keep the sheet open), Help, About (the version),
  GitHub, Keyboard shortcuts and Log out, which is always the last row. The user block and the desktop
  user menu read one model, `useUserMenuModel` (`client/src/hooks/`), so they cannot drift. **Keyboard
  shortcuts** shows only with a hardware keyboard (`useHardwareKeyboard`: `(any-pointer: fine)`, or a
  `keydown` this session whose target is not an editable field, since on-screen keyboards only type
  into fields). Activating it **closes the sheet, then calls** `useUserMenuModel().openShortcuts(returnFocusRef)`,
  which opens the shell's one help overlay (`ShortcutsHelpProvider`, see Shortcut registry); the sheet no
  longer renders a dialog of its own. The sheet and the dialog both listen to `Escape` on `document`, so
  they must never be stacked. Closing the dialog returns focus to the More button. The sheet is open only while
  its open key equals `location.key`, so **any navigation closes it** (derived state, not an effect).
  The key is cleared during render as soon as it differs, because browser history entries keep their
  key: without the clear, Back and then Forward would land on the old key and reopen the sheet. It
  also closes, and never reopens, when the viewport grows to 1024 px.
- **`Sheet`** (`client/src/components/Modal/Sheet.tsx`, exported from `components/Modal/index.ts`): the
  bottom-sheet dialog. It lives in `components/Modal/`, the dialog family's home, because the pattern
  baseline counts every intrinsic `role="dialog"`/`aria-modal` outside `components/Modal/` as a
  hand-rolled dialog (`handRolledDialogs`). The panel **stays mounted** and is `inert` while closed. It
  carries `role="dialog"`, `aria-modal` and `aria-labelledby` (its h2 title) **only while open**, so a
  closed sheet is invisible to assistive technology and to E2E locators such as `[role="dialog"]`.
  While open: focus moves to the first focusable control of the body (else Close); Close, the backdrop
  and `Escape` dismiss it and return focus to `returnFocusRef`; `html[data-scroll-locked="true"]` locks
  page scroll; and `AppShell` sets `inert` on `.shellColumn`, so the bars and the page cannot be
  reached. Stacking: backdrop `--z-overlay`, panel `--z-overlay` + 1, above both bars. The panel's
  `max-height` leaves the top bar visible (`100dvh - var(--topbar-height)`).
  **Variants and options (#2212)**: `variant="bottom"` (default, the above) or `variant="fullScreen"`
  (the whole viewport, safe-area padded, body scrolls between a 56 px header and an optional `footer`;
  ObjectForm below 768 px). Optional props: `footer`, `headerStart` (a slot before the h2, e.g. "‹ Back
  to …"), `initialFocusRef` (mount focus: it, else the first focusable control of the body, else Close),
  `dismissible` (default true; `false` makes Escape, backdrop and Close inert, Close gets
  `aria-disabled`), `restoreFocusOnUnmount` with `skipOpenerRef` (for conditionally mounted sheets), and
  `returnFocusRef` is optional. #2211 adds `hideTitle` (the h2 stays as the accessible name, visually
  hidden; with `headerStart` the slot grows to fill the header) and, for `fullScreen` only,
  `contentMaxWidth` (a CSS length: header content and body are centred in a column of at most that
  width while the panel still fills the screen; omitted, nothing changes). `Modal` gains `headerStart`
  too, and with #2211 `hideTitle` and `variant="palette"` (no header row or Close button, a wide panel
  in the upper third; the command search only). #2233 adds `variant="side"` (fixed to the right edge,
  full height, `width: var(--side-sheet-width)` (30rem) capped at `100vw`, enters with a `translateX`
  slide that reduced motion turns off; the body is the scroll container, the footer is pinned; the
  Documents panel from 768 px), #2257 adds `variant="viewer"` (no header row or Close button, the
  content renders its own; the title is visually hidden but stays the accessible name; the panel is the
  full-viewport `.viewer` content class, no padding or radius; the photo viewer is its only host, and
  Escape layering stays with the annotator and the stacked delete confirm) and `focusTitleOnOpen` (the h2 gets `tabIndex={-1}` and takes focus on
  open instead of the first control; `initialFocusRef` wins when both are set). Every variant is hidden
  in print. Both containers restore focus through
  one chain, **`useFocusRestore`** (`components/Modal/useFocusRestore.ts`): the opener
  (`document.activeElement` at mount), then `returnFocusRef`, then `focusPageHeading()`, never `<body>`.
- **`useFocusTrap`** (`client/src/components/Modal/useFocusTrap.ts`, with `getFocusableElements`): the
  one focus-trap implementation, shared by `Modal` and `Sheet`. While `active`, `Escape` calls the
  latest `onEscape` and `Tab`/`Shift+Tab` wrap inside the container; disabled controls and elements
  whose `tabindex` attribute is `-1` are skipped (#2211: a `[href]` with `tabindex="-1"`, such as a
  command-search result anchor, would otherwise become the trap's last element and Tab would leave the
  dialog). A new dialog-like surface uses it instead of its own keydown loop. It calls
  `preventDefault()` on the Escape it handles, so keyboard handlers further out (viewers, pages) skip
  events with `defaultPrevented` (#2226). An Escape already consumed by a nested non-trapping popover is
  marked with `markEscapeHandled(e)` (a module `WeakSet`; `isEscapeHandled(e)` reads it), and the trap
  ignores a marked Escape before its topmost check (#2231; see Grammar foundations › `AnchoredPanel`
  options and nesting).
- **`NavAnchor`** (`client/src/navigation/NavAnchor.tsx`): a real `<a>` (middle click and copy link
  work) built with `useHref` + `useLinkClickHandler`, with optional `replace`, `state` (history state
  passed to the navigation; the New sheet uses it for origin and dialog background) and an `onNavigate`
  callback that runs before the in-app navigation. Bar and sheet links use it. It is **not** a
  react-router `Link`, so the shell adds no destinations to the click-count baseline
  (`shell.destinations` stays 2). `to` is always a `navHref()`/`routeUrl()` result, never a string
  literal.
- **Title menu (PLT-004, below 1024 px)**: on a section's main view or one of its views, the page h1
  is the view menu's trigger ("Tasks ▾"). `AppShell` computes the model with
  `viewMenuFor(active, sections)` (`client/src/navigation/viewMenu.ts`: main view first, then the
  visible views; `null` when the page is not exactly such a view or the section has fewer than two) and
  provides it through `ViewMenuContext` only in the compact layout. `PageTitle`
  (`client/src/components/PageLayout/PageTitle.tsx`, used by `PageLayout` and `TimelinePage`) renders a
  plain `h1` without a model, else an `OverflowMenu` whose `renderTrigger` puts the trigger `button`
  **inside** the `h1`, so the page keeps exactly one h1. Entries are `link` items with `current` on the
  current view; a plain click calls `navigate(href, { replace: true })`, since a view change replaces
  the history entry (ADR-038 §1 rule 8). The menu closes on navigation (`closeSignal={location.key}`).
- **`--topbar-height`** is declared on `.appShell` (`calc(var(--spacing-12) + var(--spacing-2))`, 56 px)
  and is the bar's exact `height`. The compact layout adds `env(safe-area-inset-top)`.
  **`--shell-bottom-height`** (`client/src/styles/index.css`) is the space the bottom bar takes:
  `0rem` by default and `calc(var(--spacing-16) + env(safe-area-inset-bottom))` while
  `html[data-shell-bar="shown"]`, which `BottomBar` sets while it is mounted and visible. `.mainContent`
  pads its bottom by it, and toasts sit above it. A page sized to the viewport subtracts **both** at
  every width: `calc(100dvh - var(--topbar-height) - var(--shell-bottom-height))`. On desktop the second
  term is 0. Today these pages do this: Timeline, Auto-itemize, Paperless invoice review, `SpotViewer`
  and the photo-spot viewer page. A new viewport-sized page must do the same.
- **Immersive pages** (#2226): a page that needs the whole phone screen calls
  `useImmersiveShell(enabled)` (`client/src/hooks/`), which registers with `ImmersiveShellContext`
  (provided by `AppShell`, `register(): () => void`). While any registration is active, the compact
  layout **does not render** `TopBar` and `BottomBar` (unmounted, not hidden by CSS, so they leave the tab
  order and the accessibility tree) and adds `.immersive` to `.appShell`, which sets
  `--topbar-height: 0rem`; `BottomBar`'s unmount removes `html[data-shell-bar]`, so
  `--shell-bottom-height` is 0 and toasts sit at the screen bottom. The page must then offer its own way
  back. Only the photo-spot viewer opts in, and only below 768px (`useMediaQuery('(max-width: 767px)')`).
- **The on-screen keyboard hides the bar**: `useOnScreenKeyboard` (`client/src/hooks/`) reports a
  keyboard while `visualViewport.height × scale` is below 75 % of `window.innerHeight` (so pinch-zoom
  does not count). The bar then gets `data-keyboard-open="true"` (slides out, `visibility: hidden`) and
  `html[data-shell-bar]` becomes `hidden`, so `--shell-bottom-height` drops to 0 and no field is covered.
  Playwright cannot raise an on-screen keyboard, so this is covered by unit tests only.
- **`--touch-target-min`** (`tokens.css`, 2.75 rem = 44 px) is the minimum size of the shell's small tap
  targets: sheet rows and Close, the compact Back link, the search icon, the title-menu trigger and the
  `OverflowMenu` trigger. Bar slots are taller (64 px). New touch controls use the token, never a
  literal size.
- **Bar stacking**: both bars use `z-index: calc(var(--z-dropdown) + 1)`. Page elements at
  `--z-dropdown` (for example the Auto-itemize page header) come later in the DOM and would otherwise
  paint over the open user menu. The sheet (`--z-overlay`), modals (`--z-modal`), dialogs stacked on
  them and the popover portals (`OverflowMenu` `.menuFixed`, `AnchoredPanel`, both at
  `calc(var(--z-modal) + 100)`) stay above the bars; see Grammar foundations › Dialog stacking. Do not
  raise the bars to `--z-overlay`.
- **Breadcrumb hosting**: `AppShell` keeps the bar's slot element in state and provides it through
  `BreadcrumbSlotContext` (`client/src/navigation/breadcrumbSlot.ts`, with `TOP_BAR_MEDIA_QUERY`). Both
  top-bar variants render the slot. See Page identity › Placement.
- **`OverflowMenu` entry contract** (`client/src/components/OverflowMenu/`). `items` is a list of
  `OverflowMenuEntry`. Each kind maps to one role:

  | Kind | Renders | Activation |
  | --- | --- | --- |
  | action (`kind` omitted or `'action'`) | `button role="menuitem"`; `ariaDisabled` gives `aria-disabled="true"` (still focusable) | Closes, then calls `onClick`. With `keepOpen`, calls `onClick` and stays open. An `ariaDisabled` item does nothing |
  | `link` | `a role="menuitem" href` (never a `to` property: the baseline counts `to` objects as destinations). `newTab` adds `target="_blank" rel="noopener noreferrer"`, an `aria-hidden` ↗ and an `srOnly` `srSuffix`. `current` adds `aria-current="page"`, the highlight and a leading ✓ | Calls `onClick?.(e)`, then closes |
  | `separator` | `div role="separator"` | — |
  | `choice` | `div role="group"` labelled by its label; options are `button role="menuitemradio" aria-checked` (optional `lang`) | Calls `onChange(value)`; the menu stays open and keeps focus |
  | `group` | `div role="group"` with a label line (`label` plus right-aligned `meta`), then its action and link items | Per item |

  Other props: `header` (non-item content above the list, linked with `aria-describedby`),
  `triggerClassName` and `triggerIcon` (custom look for the built-in trigger), `renderTrigger` (#2207:
  replaces the built-in trigger; it receives `OverflowMenuTriggerProps` (ref, ids, ARIA, test id and
  handlers) and must spread them onto its own `<button>`, so `OverflowMenu` still owns the trigger's
  behaviour), `wrapperClassName`, `placement` (`'bottom-end'` by default, `'top-end'`, and
  `'bottom-start'`: a non-portal, left-aligned panel below the trigger, used by the title menu; with
  `usePortal` it falls back to `'bottom-end'`), `menuClassName`, `menuTestId`, `triggerRef` (a
  caller-owned ref, used to return focus after a dialog that the menu opened), `controlRef` (#2212: an
  `OverflowMenuControl` with `open(focus: 'first' | 'last', returnTo?)`, `close()` and `isOpen()`, so a
  shortcut can open the menu with focus on a row; Escape and Tab then return focus to `returnTo` when it
  is still connected, else to the trigger), and `closeSignal`. The
  menu is open only while `closeSignal` equals its value at the moment the menu opened. This is derived
  state, not an effect. Pass `location.key` to close the menu on navigation.

  Keyboard follows the WAI-ARIA menu-button pattern. The trigger has `aria-haspopup="menu"`,
  `aria-expanded`, and `aria-controls` while open. `ArrowDown`, `Enter` or `Space` opens the menu on the
  first item, and `ArrowUp` opens it on the last item. A mouse click opens it without moving focus. In
  the menu, the arrow keys wrap, `Home` and `End` jump to the ends, and `Escape` closes the menu and
  returns focus to the trigger. `Tab` and `Shift+Tab` also close it and return focus to the trigger,
  without `preventDefault`, so the browser moves on from there. `Space` on a link clicks it.
  `aria-disabled` items stay in the arrow-key order; `:disabled` items do not. Lists of plain actions
  (the original API) keep working unchanged.
- **Shortcut registry** (`client/src/hooks/shortcutRegistry.tsx`, #2253): `ShortcutRegistryProvider` (in
  `AppShell`) holds a ref-backed `Map`. Its registry object is memoised once, so registering never
  re-renders. `useKeyboardShortcuts` registers its list under a `useId()` owner, and does nothing
  without a provider. `snapshot()` returns the lists in registration order, de-duplicated by key (the
  last one wins, except that a non-fallback owner always wins over a **fallback** one; see Dialog routes
  › Shortcuts). Each entry carries its `group`.
  - **Groups** (`ShortcutGroup = 'page' | 'global' | 'goTo'`): `register(id, shortcuts, { fallback, group })`
    and `useKeyboardShortcuts(shortcuts, { fallback, group })` default to `'page'`. The shell registers
    with `'global'` (`/` from `CommandSearchProvider`, `n` from `CreateMenuProvider`, `?` and the
    documentation-only rows ⌘K, Esc and ⌘Z from `ShortcutsHelpProvider`) and the `g` sequences with
    `'goTo'`. The overlay lists the groups in that order ("This page", "Everywhere", "Go to");
    `groupShortcuts` (`KeyboardShortcutsHelp/keyCaps.ts`) drops rows with an empty description (the
    `Backspace` twin of `Delete`) and orders "Everywhere" by `GLOBAL_SHORTCUT_ORDER`
    (`Mod+k`, `/`, `n`, `?`, `Escape`, `Mod+z`; unknown global keys follow in registration order).
    Documentation-only rows have a no-op handler: command search, undo and the dialogs own those keys.
  - **Reserved keys**: `RESERVED_SHORTCUT_KEYS = ['g', '?', '/']`. A `'page'`-group registration of one
    of them (the key, or the first space-separated part of a sequence key, `isReservedShortcutKey`) is
    **dropped with a `console.error`** (`[shortcutRegistry] Shortcut key "…" is reserved for the shell;
    registration ignored`), **never thrown**, and the rest of the list registers normally, so a page that
    breaks the rule loses that one key and never reaches the error boundary. `useKeyboardShortcuts`'s
    listener skips the same keys for a page-group list, so they neither fire nor show. The shell owns
    those keys via `group: 'global'` (and `'goTo'` for `g`). There is no `NODE_ENV` branch.
  - **Single-key rule** (derived, never declared): `isSingleKeyShortcut(key)` is true when every
    space-separated part of the key is one character (`/`, `n`, `?`, `e`, `g s`); named keys (`Delete`,
    `Escape`) and chords (`Mod+k`) are not single-key.
  - **Off switch (WCAG 2.1.4)**: `registry.singleKeyEnabled()` / `setSingleKeyEnabled(enabled)`, backed
    per browser by localStorage key **`singleKeyShortcuts`** (`client/src/lib/shortcutPreference.ts`:
    `'off'` when turned off, removed when on; absent or unreadable storage means on, and a failed write
    lasts for the page load). While off, single-key shortcuts do nothing and the key reaches the page
    untouched (no `preventDefault`), and the `g` sequence never arms; named keys and chords keep working.
    The switch is the footer of the help overlay (`role="switch"`); while off, single-key rows show a
    "Turned off" `Badge` and the user menu's Keyboard shortcuts row drops its `?` hint
    (`OverflowMenuItem.shortcutHint`, a decorative `aria-hidden` `<kbd>`).
  - **One overlay, shell-owned** (`client/src/components/KeyboardShortcutsHelp/ShortcutsHelpProvider.tsx`,
    inside `ShortcutRegistryProvider`, wrapping `CreateMenuProvider`): it registers the global `?`, the
    documentation rows and the `g` sequences, and renders the only `KeyboardShortcutsHelp`.
    `useShortcutsHelp()` returns `{ open(returnFocusRef?), singleKeyEnabled }` (a no-op API outside the
    provider). `open` takes the `snapshot()` at open time, so the overlay lists what the current page
    registered then; it shows `EmptyState` under "This page" when the page registered nothing. Closing it
    returns focus to `returnFocusRef` when given: the user menu passes the avatar trigger, the More sheet
    the More button; `?` passes none. Both menus reach it through `useUserMenuModel().openShortcuts`.
    **Pages no longer render their own overlay or register `?`** (the task, purchase and milestone pages
    lost theirs in #2253).
- **User menu** (`client/src/components/UserMenu/`, ≥ 1024 px): a header (name and role), then Account
  (an anchor to `routeUrl('settingsProfile')` built with `useHref` + `useLinkClickHandler`, never a
  react-router `Link`), Theme and Language (choices that toggle in place), Keyboard shortcuts, Help
  (`HELP_URL`), About (the version and the GitHub link `GITHUB_URL`; both URLs live in
  `client/src/lib/externalLinks.ts`), and Log out last. `AuthContext.logout()` never rejects, so Log
  out has a pending state and no failure state.
- **Exactly one Log out per viewport**: the user-menu row from 1024 px, the More sheet's last row below.
  Both use the label `common:userMenu.logOut` ("Log out"). The sidebar footer (`.footerLegacy`), the
  `ThemeToggle` component and the drawer's `aria.openMenu`/`aria.closeMenu` labels were removed in
  #2207. The E2E helper `AppShellPage.logout()` picks the control by viewport.
- **No primary button in the shell** (pattern baseline `screens.shell.primaryButtons` is 0): the bars'
  buttons are secondary or icon buttons, the ＋ slot is a bar slot whose icon sits on a neutral circle,
  and no shell rule sets a background to `--color-primary`.

#### Dialog routes, the New menu and ObjectForm (#2212, EPIC-21)

Creating an object is a dialog over the page you are on, not a page (PLT-048, WRK-017, HHI-002; visual
spec: Style Guide › New menu and object form). The URL stays real (`/project/work-items/new`), so deep
links, reloads, the legacy redirects and the E2E entry points keep working.

- **Dialog routes**: `DIALOG_ROUTE_IDS = ['workItemNew', 'householdItemNew', 'milestoneNew',
  'companyNew']` (`client/src/navigation/dialogRoutes.ts`, pure, no React; `companyNew` =
  `/companies/new` since #2213). Each has a list route behind it, read from the route map's `parent`
  (`dialogParentRoute(id)`: `workItems`, `householdItems`, `milestones`, `companies`), never
  hard-coded. A static `/…/new` segment outranks the sibling `/…/:id` route, in React Router and in the
  shared matcher alike. Their `<Route>` declarations stay in `App.tsx` with the **list page** as `element`, so
  `plan:check` route coverage and the legacy redirects still match; the display mapping below means they
  never render on their own.
- **Background location in history state**: an opener pushes the create URL with
  `state.background = { pathname, search, hash, state, key }`, the location the user is looking at
  (the display location, i.e. `useLocation()` inside `<Routes>`). `RoutedApp` in `App.tsx` reads the
  real location once and renders `<Routes location={displayLocationFor(real)}>`:
  - a valid background → the display location **is** the background, so the page you came from keeps
    rendering behind the dialog;
  - a dialog route **without** a background (deep link, reload in a new tab, a legacy redirect) → the
    parent list: `{ pathname: routeUrl(parent), search: '', hash: '', state: real.state, key: real.key }`.
    The list behaves as a view (no trail, exact highlight), and `useTableState` never reads `areaId` or
    `date` as table filters;
  - anything else → the real location.

  `RealLocationKeyContext` (`navigation/realLocation.ts`) carries the real `location.key` to code inside
  `<Routes>` (`useDocumentTitle`). A reload keeps `history.state`, so a reloaded dialog still has its
  background.
  **Anything inside `<Routes location={display}>` that builds a URL from the requested location reads
  the real location** through `useRealLocation()` (`navigation/realLocation.ts`), never `useLocation()`.
  This includes `AuthGuard`'s sign-in redirect: a signed-out deep link to a create URL
  (`/project/work-items/new?areaId=…`) keeps its full URL in `next` (Page identity › Deep links through
  sign-in), not the parent list that is displayed behind it.
- **Background validation (`readBackground`)** is the only reader of `state.background`. It accepts an
  object whose `pathname + search + hash` passes **`safeAppPath`** (Page identity › In-app path rule),
  whose pathname is **not** a dialog route (no dialog behind a dialog) and whose `key` is a string. The
  nested `state` is kept with any nested `background` removed (`backgroundStateFor` strips it when
  writing, too). Anything else is `null`, i.e. deep-link mode. The value becomes a router location, so a
  crafted `history.replaceState` can never render a foreign or `javascript:` location.
  `forwardOriginState` forwards only `origin`, so a background never survives a Save.
- **Why not a data router with `useBlocker`**: the app uses `BrowserRouter`. Moving to
  `createBrowserRouter` would change error boundaries (route errors would no longer reach
  `ChunkLoadErrorBoundary`) and every hook test built on `MemoryRouter`, out of proportion for one guard.
- **The host sits at the router root**: `ObjectFormRoutes` (`client/src/objectForms/`) renders after
  `<Routes>` in `RoutedApp`, not inside `AppShell`. It must see the **real** location (inside
  `<Routes location>`, `useLocation()` returns the display location), and it keeps the pattern baseline
  honest: `screens.shell` counts the `AppShell` import closure, so a host there would raise
  `shell.primaryButtons` from 0 to 1 with ObjectForm's Save. `App.tsx` is not a screen; ObjectForm counts
  toward no screen. While a dialog is open its Save is the only primary on screen. The host renders
  nothing without a signed-in user. One small component per schema (`TaskDialog`, `PurchaseDialog`,
  `MilestoneDialog`) calls its schema hook (`useTaskFormSchema`, `usePurchaseFormSchema`,
  `useMilestoneFormSchema` in `objectForms/`), keyed by dialog route id, never by `location.key`.
- **Close paths and history** (refines Page identity › History rules):
  - **Cancel, Escape, Close ✕** with a background: `navigate(-1)`. The opener pushed exactly one entry,
    so the entry before is the background. Without a background:
    `navigate(originHrefOr(state, routeUrl(parent)), { replace: true })`.
  - **Save**: `navigate(result.href, { replace: true, state: forwardOriginState(real.state) })`. Back
    from the new object returns to the page you came from. No toast: the destination page is the
    confirmation.
  - **Browser Back** pops the entry; the dialog unmounts because the real URL changed.
  - **Add another** (task schema): Save keeps the dialog, resets the values except `keep` fields, shows
    a persistent `role="status"` confirmation and dispatches `notifyObjectCreated(schema.id)`
    (`client/src/lib/objectCreatedEvents.ts`, window event `cornerstone:object-created`), on which the
    list behind reloads silently (no skeleton, rows kept).
- **"Discard changes?" on Back, without a blocker**: `ObjectForm` reports `onDirtyChange(dirty)`. When
  the real location leaves the dialog route with `useNavigationType() === 'POP'` while dirty, the host
  **holds** the form: it keeps rendering ObjectForm for the held location with `leaveRequested`, which
  opens the discard `ConfirmDialog`. Keep editing → `navigate(1)` returns to the dialog entry and the
  host clears the hold (the form is keyed by route id, so the input survives). Discard → the host clears
  the hold; the URL is already the background. PUSH and REPLACE away from a dialog come only from the
  form itself (Save, Cancel), because nothing behind a modal is reachable, so they are not guarded.
  Cancel, Escape and ✕ on a dirty form open the same confirm. There is no `beforeunload` guard (not
  in the UX spec; Playwright auto-dismisses it and would hang tests that reload a dirty form).
- **Focus**: initial focus is the first empty required field, else the first field, never ✕
  (`initialFocusRef`, computed in a layout effect). Close restores focus through `useFocusRestore`
  (see App shell › `Sheet`). When the dialog was opened from the New menu or sheet
  (`state.createOpener === true`, `hasCreateOpener`) the menu row is gone, so the fallback is
  `[data-create-trigger]` (the top-bar New button or the ＋ slot, whichever is mounted). After Save the
  opener is skipped and focus goes to the destination h1 (`focusPageHeading()`). The discard confirm
  passes the opener as its `returnFocusRef`.
- **Container switch at 768 px**: `useMediaQuery('(min-width: 768px)')` picks `Modal` from 768 px and
  `Sheet variant="fullScreen"` below. Values, errors, the step stack and the dirty baseline live in
  ObjectForm above the container, and the focused field is refocused by id after a switch. Media queries
  cannot read custom properties, so the literal `768px` is used.
- **`ObjectForm`** (`client/src/components/ObjectForm/`): a schema-driven create form
  (`ObjectFormSchema`: `id`, translated `title`, `fields`, `initialValues`, `addAnother?`, `prefill?`
  mapping pre-fill keys to fields, `validate`, `submit` returning `{ id, href, label }`,
  `addedMessage?`). Field kinds `text`, `textarea`, `number`, `date`, `url`, `tel`, `email`, `password`
  (#2256), `select`, `color`, `custom`; text-like inputs and textareas take `lang` (the household's
  entries language, `useEntriesLanguage()`, #2256) and `autoComplete`; the
  field `name` is the DOM id inside the dialog, so existing E2E locators stay valid (`ObjectFormField`
  takes optional `id` / `testId` overrides, which only `ObjectFormFields` passes, #2254). A field with `visibleWhen(values)` is
  rendered only while it returns true; a hidden field takes no part in focus, "More details" or errors
  (its value stays). A `custom` field with `group: true` renders a `fieldset` with a `legend` (radio
  groups), and every custom render context carries the step's `values` (#2235, Cost lines). Essential fields first, the rest
  behind a "More details" disclosure; Cancel before Save; Save is always enabled and errors show on the
  attempt (first invalid field focused). A `400 VALIDATION_ERROR` maps `details.fields[].path` to fields
  and shows our own "Check this value." text, never the server message; anything else shows a
  `FormError` banner through `translateApiError`. **Create from a picker**: a custom field's render
  context has `createChild({ schema, prefill, onCreated })`, which pushes a child step into the same
  dialog ("‹ Back to ‹parent›" in `headerStart`); the child's Save sets the parent field's value and pops
  the step. **Extensions (#2241)**: a field's `hint` may be a function of the step's values (resolved per
  render); a custom render context carries `setValues(values, announcement?)`, which merges several values in
  one update (clears resolved errors, opens "More details" when a hidden field gets a value) and puts the
  announcement in the form's one `role="status"` region; `number` fields take `step` and `inputMode`;
  `mapError(code, values, details?)` receives the API error's `details`. The `gate` field stays unused (a
  schema omits the field instead). **`ObjectFormResult.incomplete`** (#2254): `submit` sets it when a
  follow-up request after the create failed (a Waits for dependency, the first cost line); ObjectForm then
  opens `href` (which carries the error for the new page) even when "Add another" is ticked.
  **Extensions (#2255)**: the custom render context carries `testId` (the card's `testIds` override, else
  `field.testId`), so a custom control keeps a card's existing test ids. A field's `errorFrom: '<other field>'`
  ties it to a rule naming both fields (contact person: first or last name, set on `lastName`): the message
  shows once, under the other field, and this field gets `aria-invalid` plus that error's id appended to
  `aria-describedby` (order: hint, notice, own error, linked error) through `ObjectFormField`'s
  `linkedErrorId` prop. ObjectForm computes it as `${errorFrom}-error`, `ObjectFormFields` from the card's
  id prefix (or `ids` override). First-invalid focus is unchanged (the error stays keyed to the other field).
- **One schema per object: create dialog and page cards (#2254, #2255)**. The task, purchase and milestone
  schemas (`useTaskFormSchema`, `usePurchaseFormSchema`, `useMilestoneFormSchema`) and, since #2255, the
  company, funding source and grant schemas (`useCompanyFormSchema`, `useFundingSourceFormSchema`,
  `useGrantFormSchema`) render both the New dialog and the object page's `SectionCard` edit fields, so labels, placeholders, hints, `maxLength`
  and validation messages cannot drift. Rules:
  - **`scope`** on a field (`ObjectFormScope = 'create' | 'edit'`, omitted = both). Each hook takes
    `{ scope = 'create', … }` and filters with `fieldsForScope` (`objectFormState.ts`), so a create-only
    field (task Planned cost, task and purchase Waits for, the Status selects, which the page header's
    `StatusMenu` owns) never reaches a card, and an edit-only field (task Started / Finished, milestone
    Colour) never reaches the dialog. `ObjectFormRoutes` keeps calling the hooks with no argument.
  - **`ObjectFormFields`** (`components/ObjectForm/ObjectFormFields.tsx`, a file inside the counted
    `ObjectForm/` folder, so no new shared component) renders the listed `names` of a schema, in the
    card's order, through the dialog's own `ObjectFormField` inside ObjectForm's `.fields` grid: same
    markup, `aria-*`, hint and error ids. No "More details"; hidden (`visibleWhen`) and out-of-scope names
    are skipped; `createChild` is a no-op (cards never create from a picker, so the hooks pass the picker's
    `create` only in create scope). DOM ids are `${idPrefix}${name}`, with a per-card `useId()` prefix,
    because the App-root dialog (e.g. `n` over a detail page) would otherwise duplicate ids and break
    `<label for>`; `ids` overrides one id (the milestone target date the "Change target" action focuses)
    and `testIds` keeps each card's existing test ids. Pages never import `ObjectForm.tsx` (its Save is a
    counted primary).
  - **Reference data loads only while editing.** Every schema hook fetches on mount (members, companies,
    areas, categories), so a card calls the hook only inside a module-private fields component rendered
    from `renderFields`: the requests run when the card enters edit mode, never on page load. The
    always-mounted card validates with the pure exported `validateTaskValues` /
    `validatePurchaseValues` / `validateMilestoneValues` (messages from `use…ValueMessages()`, translation
    only), narrowed to its own fields with `pickErrors`, and writes values into its `useCardDraft` text
    draft with `toDraftText`. The schema's `validate` calls the same function. Edit-scope options avoid
    duplicate requests where the host already has the data (task `users`, the current company as
    `knownCompany`; the purchase edit scope skips the vendors request). The edit scope never loads
    members itself: the task page passes the `users` it already holds. Each edit card also loads only
    the reference data its own fields render, through the hooks' `load` option (default: all):
    `useTaskFormSchema({ load: { areas } })` and `usePurchaseFormSchema({ load: { areas, categories } })`.
    The task Details, Dates and Constraints cards and the purchase Delivery card load nothing; the task
    Who/where card loads areas (the shared task fields component passes `areas: names.includes('area')`);
    the purchase Overview card and the create dialogs keep the default and load everything. `load.areas`
    feeds `useAreas({ enabled })`, which makes no request and reports `isLoading: false` while
    disabled. Card drafts use the schema's field names; PATCH bodies are unchanged.
  - **Money and company schemas (#2255).** Pure validators `validateCompanyValues`,
    `validateContactPersonValues`, `validateFundingSourceValues`, `validateGrantValues` (messages from the
    matching `use…ValueMessages()`), each called by its schema's `validate` and by the cards.
    - **Company** (`CompanyDetailCards.tsx`): the Phone and e-mail (`phone`, `email`), Address (`address`)
      and About (`name`, `tradeId`, `notes`) cards render the schema through `ObjectFormFields`, each from
      its own fields component with `useCompanyFormSchema({ scope: 'edit', load: { trades }, knownTrade })`:
      only About loads trades. `load.trades` feeds `useTrades({ enabled })` (same contract as
      `useAreas`: no request, `trades: []`, `isLoading` / `isInitialLoading` false while disabled); existing
      callers pass no argument. `knownTrade` (the company's saved trade) labels the Trade picker before the
      list loads. The Trade picker keeps the default `create` in both scopes: "New trade" comes from
      `TagCreateProvider` (a stacked dialog, not a child step), so the About card keeps it, as the task Who
      card keeps "New company".
    - **Contact person**: no card (the Edit dialog is the edit section); First and Last name are half width,
      `lastName` has `errorFrom: 'firstName'`.
    - **Funding source** (`FundingSourceDetailsSection.tsx`, Details card on `useCardDraft`):
      `useFundingSourceFormSchema({ scope: 'edit', isDiscretionary })`. Status is create-only (the header
      owns it). For Own funds (`isDiscretionary`, edit scope only) the schema omits `sourceType` and the
      amount rule is `>= 0` (`amountNotNegative`) instead of `> 0` (`amountInvalid`), mirroring
      `PATCH /api/budget-sources/:id`; the card never sends `sourceType` for Own funds. The schema fetches
      no reference data.
    - **Grant** (`GrantDetailsSection.tsx` on `useCardDraft`, `GrantEligibilitySection.tsx` keeps its array
      state): `useGrantFormSchema({ scope: 'edit', fixed })`. Application status and Covered items are
      create-only (items are required only in create scope). `fixed` (a legacy fixed-amount grant, edit
      scope only) relabels the reduction "Fixed reduction", drops the rate hint and the 100 ceiling (> 0
      only). The UI never offers a reduction type. The items and categories pickers pass `ctx.testId`
      (falling back to `grant-form-items` / `grant-form-categories`), so the dialog keeps its DOM and the
      Eligibility card keeps `grant-field-categories`.
  - **Reference and user schemas (#2256).** These objects have no page cards, so the axis is
    `mode: 'new' | 'edit'` (the `areaForm` pattern: edit `id` suffix `-edit`, edit title, only-changed
    PATCH, a `…FormPrefill(item)` helper for ObjectForm's `prefill`), not `scope`.
    - **Reference schemas**: `useCostCategoryFormSchema` (Name, Description, Colour),
      `usePurchaseCategoryFormSchema` (Name, Colour) and `useOrientationFormSchema` (Name, Description)
      take `ReferenceFormOptions { mode?, item?, create?, update? }`. `create` / `update` default to the
      API client; Settings › Project setup injects the list's own persistence. Name is essential with the
      server `maxLength` (100 / 100 / 200) and, in edit mode for a translated built-in, the translated-name
      hint; Description and Colour sit under "More details". Name and Description carry `lang`. The hooks
      fetch nothing and never import `ObjectForm`. The pure helpers in `objectForms/referenceForm.ts`
      (`referenceFormPrefill`, `readReferenceValues`, `referenceChanges`) are shared by all three;
      `referenceChanges` compares the name with the **displayed** name, so saving an unchanged translated
      built-in sends nothing and keeps its translation key (PLT-101). The orientation and purchase
      category hooks serve both the Project setup New / Edit dialog and the picker's inline create
      (`TagCreateProvider` calls them with no options). The cost category hook is used only by Project
      setup. Owner decision (#2262, 2026-11-27, capability PLT-105): cost categories are created only in
      Project setup; the cost line form keeps a category select without inline create.
    - **`ReferenceList.renderForm(request)`** replaces the retired `ReferenceListDialog`: the list keeps the
      dialog state (new / edited id), focus return (New button, or the row's ⋯ after an edit) and the
      "added" / "saved" announcements; the host renders the ObjectForm. `ReferenceListFormRequest` carries
      `mode`, `item`, `create` / `update` (persist through the list, so rows update without a re-fetch),
      `onDone`, `onCancel`, `returnFocusRef` and `testId` (the list's `testIdPrefix`). The hosts live in
      `pages/ManagePage/referenceForms.tsx`. `ReferenceListFields` keeps only `color` (row swatches);
      limits and the duplicate / edit labels moved into the schemas.
    - **Trades sheet**: `TradesManager` keeps its inline New and Rename rows but takes
      `TRADE_NAME_MAX_LENGTH`, `useTradeValueMessages()` and the pure `validateTradeValues` from
      `tradeForm.tsx`, the same definition the trade schema's `validate` uses. It must not import
      `ObjectForm` (a counted primary in the Companies page closure, pattern baseline).
    - **User** (`objectForms/userForm.tsx`, `useUserFormSchema({ mode, user, create, update })`): one
      ObjectForm on Settings › Users replaces the hand-built create and edit Modals. New: Display name,
      Email, Role, Sign-in method (`authProvider`, a select, **only included when OIDC is configured**),
      Password and Confirm password (`password` kind, `autoComplete: 'new-password'`,
      `visibleWhen: authProvider !== 'oidc'`). Edit: Display name, Email, Role; an unchanged save sends
      nothing. `validateUserValues(values, messages, mode)` runs the password rules (12–255 code points,
      match) only for a new local user; the body never carries `confirmPassword`, and never `password`
      with `authProvider: 'oidc'`. `409 CONFLICT` maps to the Email field; the last-admin guard stays on
      the server.
  - **Planned cost** (task, create only): an amount plus `CostLineEnteredAs` (Net / Gross), built from the
    cost-line form's `CostLineAmountField` and `readValues` (no new VAT maths). A non-empty amount
    (0 included) creates the first cost line after the task with `createWorkItemBudget` and
    **`includesVat` sent explicitly** (`false` = Net, the default), because the server defaults an omitted
    `includesVat` to `true`; no category, no funding source. An empty amount creates no line.
  - **Follow-up failures keep the object.** Task: a failed dependency adds `tab=timing&depError=‹titles›`,
    a failed cost line adds `costLineFailed=1` (with `tab=cost` when it is the only failure). Purchase: a
    failed Waits for link adds `tab=timing&depError=‹titles›`. The route map's `carries` lists
    `costLineFailed` on `workItem` and `depError` on `householdItem` (no route added or changed). Each page
    reads the param once into state and removes it in its one replace navigation (see the Task page and
    Purchase page Deep links bullets).
- **`CreateMenu`** (`client/src/components/CreateMenu/`): the New menu. From 1024 px the top bar's
  "New ▾" (`CreateMenu`, an `OverflowMenu` with link rows); below 1024 px the ＋ slot opens `CreateSheet`
  (a `Sheet`, rows are `NavAnchor`s; from #2222 a "Log now" group sits above the rows, see **Log now
  tiles** below). Entries come from `navigation/createEntries.ts`:
  `CREATE_MENU_ENTRY_IDS` (Diary entry · Task · Purchase · Invoice · Offer · Company · Milestone ·
  Funding source · Grant) and `CREATE_TARGETS`, an object keyed by entry id (never an array of
  `to`/`href` + label objects, which the baseline and `noTabRows` would count) giving each entry's
  `route`, fixed `query`, accepted `prefill` keys, `moneyOnly` and `dialog`. Funding source and Grant
  show only on Money pages. `CreateMenuProvider` (in `AppShell`) provides `useCreateMenu()`
  (`open`/`close`/`isOpen`; `open` does nothing while a modal is open) and `useCreateContext()`.
- **Openers**: every create entry point (menu rows, list primaries, empty states, `n`, page actions such
  as the Home set-up checklist and the area page) uses
  `useOpenCreate()` (`navigate`, push) or `useCreateEntryLink(id)` (`{ to, state }` for anchors), from
  `navigation/useOpenCreate.ts`. State = origin + (dialog targets) `backgroundStateFor(display location)`
  + (menu and sheet) `createOpener: true`. **Never a bare `navigate(routeUrl('…New'))`**: it would open
  the dialog in deep-link mode over the list instead of over the current page. Both hooks work outside a
  `CreateMenuProvider` (pre-fill is then empty). A plain `href` to a create URL (e.g. `CalendarView`'s
  empty state) is allowed and opens in deep-link mode.
  **Context-free openers** (#2222): an entry point that must ignore the page's create context links with
  `routeUrl(<target>)` and `state = originStateFor(location)` (origin only, no pre-fill). Only
  non-dialog targets may do this. Today that is the Site diary's "Log today" header button and its
  empty-state button: "today" is fixed, so a date in the page's context must never back-date it.
- **Log now tiles** (#2222): the New sheet (below 1024 px only) starts with a "Log now" group of three
  `NavAnchor` tiles, Photo · Note · Delivery (`QUICK_LOG_MODES` in `navigation/createQuery.ts`; labels
  through `I18N_UNION_KEYS.quickLogMode`). The last tile chosen moves first and is marked "last used"; it
  is stored per device in `localStorage` (`cornerstone.newSheet.lastQuickLog`, read in `try/catch`, a
  convenience only). A tile links to `quickLogHref(mode, context)` (`/diary/new?start=<mode>` plus the
  page's `areaId`, never its `date`: "now" is today) through `useQuickLogLink(mode)`, with the origin
  state. The capture screen reads `?start=` once on a new entry: `photo` opens the live camera (else
  focuses "Take photos"), `note` and `delivery` pre-select that type and focus the title. It then removes
  `start` from the URL with a `replace` that keeps the other query keys, the hash and the state, so a
  reload does not reapply it. A new `start` arriving while `/diary/new` is open remounts the screen.
  Nothing is written until the first character or photo, as for every capture.
- **Context pre-fill**: pages call `useCreateContext({ areaId?, companyId?, date? })`; `createHref(id,
  context)` appends only the keys the target accepts (`CREATE_PREFILL_KEYS`, `navigation/createQuery.ts`):

  | Entry | Route | Fixed query | Pre-fill → field |
  | --- | --- | --- | --- |
  | Diary entry | `diaryEntryNew` | — | `areaId` → Area chip, `companyId` → company (daily log only; dropped when not among the companies, #2248), `date` → entry date |
  | Task | `workItemNew` (dialog) | — | `areaId` → area |
  | Purchase | `householdItemNew` (dialog) | — | `areaId` → area, `companyId` → vendor |
  | Invoice | `invoices` | `create=1` | `companyId` → company |
  | Offer | `invoices` | `create=1`, `kind=offer` (status `quotation`) | `companyId` → company |
  | Company | `companyNew` (dialog) | — | — |
  | Milestone | `milestoneNew` (dialog) | — | `date` → target date |
  | Funding source (Money only) | `budgetSources` | `create=1` | — |
  | Grant (Money only) | `budgetSubsidies` | `create=1` | — |

  Each route's `carries` in the route map lists the keys it reads (`diaryEntryNew` carries `areaId`,
  `companyId`, `date` and `start`). **Validation**
  (`sanitizePrefill`, `prefillFromSearch`): `date` must match `^\d{4}-\d{2}-\d{2}$` and be a real
  calendar date; ids must be 1–64 characters of `[A-Za-z0-9_-]`; anything else is dropped silently. An id
  that is not among a field's loaded options is cleared in both the initial and the current values, so
  it never makes the form dirty. Wired today: the company page provides `companyId`, the task page
  (#2248) and the purchase page (#2249) `areaId` and `companyId` (their company), the area page `areaId`
  (#2251), the Schedule's Calendar view the visible date (today when shown, else the first day of the
  displayed month or week), and the Schedule chart and phone agenda (#2247) the visible or current
  week and the `areaId` filter.
- **Interim `?create=1` surfaces (`useCreateQuery`)**: until a page's ObjectForm schema exists, the New menu opens the
  existing create UI on its list page (no page is interim today: Funding sources and Grants moved to `FinancingCreateProvider` in #2242, below). `useCreateQuery({ ready?, prefillKeys?, onOpen })`
  (`client/src/hooks/useCreateQuery.ts`) calls `onOpen({ kind, prefill })` once per `?create=1`
  occurrence, **on every URL change** (not only on mount, so New › Invoice works while already on
  Invoices) and only when `ready`, then removes `create`, `kind` and the declared pre-fill keys with
  `replace` (other parameters kept; no write when the URL is already clean). Pages using
  `useTableState` reserve those keys with the module-level constant `createReservedParams(prefillKeys)`.
  Invoices and Offers left this list in #2241: `?create=1` opens the New invoice / New offer `ObjectForm`
  in place through `InvoiceCreateProvider` (`kind=offer` for an offer, pre-fill keys `companyId` and
  `documentId`; the Paperless-off and AI-off redirects use the same URL). Funding sources and Grants:
  the inline create form, scrolled into view with its first field focused. These open in place, so
  Cancel stays on that list. Companies left this list in #2213: `?create=1` on `/companies` (old links)
  is replaced (`replace`) by `/companies/new`, which opens in deep-link mode over the list.
- **Create from a picker (`CompanyCreateProvider`, #2213)**: a company picker (`EntityPicker` `kind`
  `company` or `who` since #2236, a `SearchPicker` `createAction` underneath, `show: 'noExactMatch'`, row "New company ‹text›") may sit on a page or inside a
  `Modal` that is not an ObjectForm, so it cannot use the ObjectForm child step or a dialog route
  without leaving its page. `CompanyCreateProvider` (rendered once by `App.tsx`, around `<Routes>` and
  `<ObjectFormRoutes />`) exposes `RequestCompanyCreate(name) → Promise<CompanyOption | null>` through
  `CompanyCreateContext`; pickers reach it via `useCompanyCreateAction()`. It renders the company
  `ObjectForm` (Name pre-filled, not dirty) with no URL change and resolves with the new company on
  Save or `null` on Cancel; it never navigates. One request at a time (a second resolves `null` at
  once), and a host `Modal` passes `dismissible={!isCreating}` so dialogs never stack under it. It is
  not a screen and adds no route. Without the provider (unit tests) pickers show no create row.
- **New invoice / New offer (`InvoiceCreateProvider`, #2241)**: pages open the form in place with
  `useOpenInvoiceForm()` (`client/src/objectForms/`, imports only the context, never `ObjectForm`) and an
  `InvoiceCreateRequest` (`kind`, optional `company`, `item` (a task or purchase), `documentId`,
  `originState`, `returnFocusRef`). The provider (rendered once by `App.tsx`, directly inside
  `CompanyCreateProvider`) renders `ObjectForm` with `useInvoiceFormSchema({ mode: 'create' })`, one request
  at a time, closed when the pathname changes. After Save it navigates to the new invoice (origin = the page
  behind, or the request's `originState`) and focuses the page heading; Add another stays in the dialog.
  The same schema with `mode: 'edit'` is the Edit details form (`InvoiceEditDialog`). An offer has no Status
  field (sent as `quotation`); an invoice offers To pay, Paid and Submitted. "For task / purchase" and
  "Start from a document" are sent in the create request, which the server writes in one transaction
  (invoice, one cost line for the full amount, document link). "Start from a document" is `EntityPicker`
  `kind="document"`; with the AI reader on, a link goes to the New from document page with `?documentId=`.
- **Create a tag from a chip or picker (`TagCreateProvider`, #2221, #2236)**: the capture screen's Area and
  Orientation chips (`TagChips`) open "New area" / "New orientation" in place, and `EntityPicker`'s create
  row does the same for `area`, `orientation`, `trade` ("New trade") and `category` ("New purchase
  category"; #2236 added both kinds and the optional `name` that pre-fills the Name field). `TagCreateProvider` (rendered once by
  `App.tsx`, as the outermost create provider: it wraps `CompanyCreateProvider`, `InvoiceCreateProvider` and
  `FinancingCreateProvider`, #2255, because those providers render their dialogs as siblings of `children`;
  nested inside them, the picker-opened New company dialog and the company step of the New invoice dialog had
  no `TagCreateContext` and their Trade picker offered no "New trade") exposes `RequestTagCreate(kind, returnFocus) → Promise<{ id,
  name } | null>` through `TagCreateContext` (#2236: `RequestTagCreate(kind, returnFocus, name?)`); pages reach it with `useTagCreate()`, a hook that imports only
  the context. The provider renders the area, orientation, trade or purchase-category `ObjectForm` with no URL change and never
  navigates; one request at a time, and a request whose page is left resolves `null`. Because only
  `App.tsx` imports the provider, `ObjectForm` stays out of the capture page's import closure, so the
  pattern baseline counts no extra primary button there.
- **Create an API token (`ApiTokenCreateProvider`, #2394)**: Settings › Account › API access
  (`pages/ProfilePage/ApiTokensCard.tsx`) opens "New API token" in place with `useApiTokenCreate()`
  (`request(returnFocus)`, `isCreating`), which imports only the context. The provider (rendered once by
  `App.tsx`, directly inside `TagCreateProvider`) renders the `ObjectForm` with `useApiTokenFormSchema`, never
  navigates, and resolves with the `CreateApiTokenResponse`, or `null` on Cancel, when the page is left, or
  while another request is open. The secret passes through a ref in the provider and then lives only in the
  card's state, never in storage or the URL. While it is shown, a `beforeunload` guard is active.
- **Form button text (#2394)**: the optional `ObjectFormSchema` fields `submitLabel` and `submittingLabel`
  (already translated) replace "Save" and "Saving…" where saving does more than store a record, such as
  "Create token".
- **One-time secrets (`SecretReveal`, `components/DavAccessCard/SecretReveal.tsx`, #2394)**: the one panel for
  a secret that is shown once, used by `DavAccessCard` and the API access card. All strings come from props;
  `testIdPrefix` names the test ids. The secret sits outside the `role="status"` element. Copy uses the async
  clipboard, then a textarea fallback, then an error message. The host clears the secret in `onHide`, moves
  the focus and announces "Copied" through `onCopiedChange`. Visual rules: Style Guide › One-time secrets.
- **Capture upload engine (`client/src/capture/`, #2221)**: every photo the capture screen takes in
  (camera, library, native camera app, drop) is written to the browser's IndexedDB **before** any network
  call, shown at once, and uploaded in the background, so uploads survive leaving the screen, a reload
  and a crash.
  - **Store** (`captureStore.ts`): database `cornerstone-capture`, version 1, object store `shots`
    (`keyPath: 'id'`, index `byUser` on `userId`). Each record holds the blob, its tags and caption,
    `draftId`, `sessionId`, state and attempts. A store that cannot open (no IndexedDB, private mode,
    blocked) falls back to an in-memory store with the same interface; a `put` that fails (quota) keeps
    that item in memory, shown as "Not saved on this device". Records are read per user and records of
    other users are never touched.
  - **Engine and queue** (`captureEngine.ts`, `uploadQueue.ts`): at most 3 uploads at once, automatic
    retries after 2 s, 5 s and 15 s for network and 5xx failures, resumed on the browser's `online`
    event; a `403` marks the item blocked (signed entry). A record is deleted only after its upload
    succeeded. Items taken before the draft exists wait with `draftId: null` until the draft is created
    (`assignDraft`); items from a crashed session are offered back as orphans (adopt into a draft, or
    discard).
  - **Provider** (`CaptureUploadProvider`): one instance for the signed-in user, rendered by `App.tsx`
    around the routes, so uploads continue across pages; pages use `useCaptureUploads()`. It is rebuilt
    when the user changes, and without a user it exposes an inert API.
  - **Leave rule (#2227)**: in-app navigation is never blocked. The app uses `<BrowserRouter>`, and
    `useBlocker` needs a data router, so an in-app leave dialog would be an architecture change; it is
    also unnecessary, because the queue is App-root and keeps a write that is still running after the
    capture screen unmounts. The UX spec's in-app leave `ConfirmDialog` (`camera.leave.*`) was dropped on
    purpose. What does guard a shot:
    - **Shutter contract**: `RapidCamera` calls `onShot(frame: Promise<File>)` synchronously at the
      shutter press. The host (`useCapturePhotos`) counts the shot in `savingCount` from the press until
      `api.add` resolves (after the store `put`), so encoding and the IndexedDB write are both covered;
      the sticky chips are read at the press, not when the write lands. A frame that fails to encode
      releases its count.
    - **Camera exit**: the exit button reads "Review (n)" (n = stored + saving shots of the camera
      session) or "Close" when n is 0. Review, Close and Escape wait for `savingCount === 0`, showing
      "Saving photos…" with the shutter `aria-disabled`; a 10 s fallback (`CLOSE_WAIT_MAX_MS`) closes the
      camera anyway so a hung IndexedDB never traps the user. The write keeps running in the queue.
    - **`beforeunload`**: the capture screen warns while a shot is saving, while memory-only items are
      pending, and while a saved entry's edit is dirty. Reload, tab close and tab discard are the only
      ways a shot can still be lost.
    - **Draft creation after leaving**: a shot stored after the screen unmounted still joins its draft
      (`handleCreated` assigns the waiting `draftId: null` items), but `handleCreated` neither reports the
      draft nor navigates once the screen is unmounted, so the user is never pulled back to the capture
      page.
  - **Camera extras (#2227)**: the viewfinder shows "n photos waiting to upload" (the draft's not-yet-
    uploaded items, plain text, not a live region). A low-resolution hint (`RapidCamera/resolution.ts`,
    `FULL_RESOLUTION_MIN_PIXELS` = 3264 × 2448, 8 MP) suggests the native camera app. It checks the
    track's `getSettings()` size while live when `window.ImageCapture` is missing (ImageCapture takes
    full-sensor stills whatever the stream size), and the first shot of each camera mount via
    `createImageBitmap` once it is encoded (independent of its store write); an unknown size shows no
    hint. It shows at most once per mount, never blocks the shutter, and "Not now" sets
    `cornerstone.capture.lowResDismissed` in sessionStorage for the rest of the browser session.
  - **Server side** is unchanged: uploads go through `POST /api/photos` (Part F target check, #2220), and
    removing an uploaded photo uses the undoable `DELETE /api/photos/:id` (API contract 11).
- **Shortcuts**:
  - **Fallback owners**: `useKeyboardShortcuts(shortcuts, { fallback: true })` registers a fallback
    (`ShortcutRegistry.register(id, shortcuts, { fallback })`). Its handler does nothing when a
    non-fallback owner registered the same key, and `snapshot()` lists the non-fallback entry whatever
    the registration order. The shell registers `n` ("Open the New menu") as a fallback; Tasks and
    Milestones keep their own `n` (open the New task / New milestone dialog), which wins there.
  - **Off while a modal is open**: `useKeyboardShortcuts` returns early while
    `document.querySelector('[aria-modal="true"]')` matches, so no page shortcut fires behind a dialog,
    a sheet or a confirm (each handles its own Escape). Consequently no in-app PUSH can happen behind an
    open ObjectForm. The check lives in `isShortcutSuppressed(event)` (modifier held, modal open, or
    focus in an input, textarea, select or contenteditable), shared with the `g` sequence listener.
  - **Shell keys are `group: 'global'`** (#2253): the shell's fallback `/` (`CommandSearchProvider`) and
    `n` (`CreateMenuProvider`) register with `{ fallback: true, group: 'global' }`, and
    `ShortcutsHelpProvider` registers `?` with `{ group: 'global' }`. A page's own `n` is still a
    page-group, non-fallback owner and wins; a page may not register `g`, `?` or `/` (Shortcut registry ›
    Reserved keys).
  - **`?` opens the one overlay**: the global `?` calls `ShortcutsHelpProvider`'s `open()`, the same
    overlay the user menu and the More sheet open. Pages render no `KeyboardShortcutsHelp` of their own.
  - **`g` sequences** (`client/src/hooks/useGoToShortcuts.ts`, called by `ShortcutsHelpProvider`):
    `GO_TO_SHORTCUTS` maps `g h` Home, `g t` Tasks, `g s` Schedule, `g p` Purchases, `g d` Site diary,
    `g f` Photos, `g c` Companies, `g m` Money, each to a `ServedRouteId` (field named `route`, never `to`,
    for the pattern baseline). Targets that `isRouteVisible(route, navContext)` rejects (role, Paperless,
    deployment) are neither listed nor active. One `document` `keydown` listener: `g` arms the sequence
    (`preventDefault`); a letter within **`GO_TO_WINDOW_MS` = 1.5 s** navigates to `navHref(route)` (the
    route's static URL, the same href the nav uses) and calls
    `focusPageHeadingWhenReady()`, doing nothing when already on that URL; any other key cancels silently
    and is not swallowed. A lone modifier neither arms nor cancels; a suppressed event
    (`isShortcutSuppressed`) or the single-key switch being off cancels. The rows register directly with
    `registry.register(id, entries, { group: 'goTo' })`, because `useKeyboardShortcuts`' matcher compares
    one `event.key` and would never match `g s`.
- **Behind the dialog**: the page is hidden from assistive technology by the container's `aria-modal`
  and focus trap, not by `inert` (the host sits outside `AppShell`). The New sheet, which lives in
  `AppShell`, marks `.shellColumn` `inert` like the More sheet.

#### Command search (#2211, EPIC-21)

One search field for the whole app (WRK-069; visual spec: [Style Guide › Command search](Style-Guide#command-search-2211);
API: API Contract › EPIC-21 contract 6, `GET /api/search`). It finds objects through the server and
places ("Go to") through NavConfig and the glossary, client-side.

- **Components** (`client/src/components/CommandSearch/`):
  - `CommandSearchContext.tsx`: `CommandSearchProvider`, `useCommandSearch()` (`available`, `isOpen`,
    `open({ query?, returnFocusRef? })`, `close`, `toggle`), the ⌘K listener and the shell `/` fallback
    (`usePaperlessBaseUrl()` was removed in #2252: document results no longer need the Paperless URL).
    Outside a provider the hook returns a detached no-op API with `available: false`, like
    `useCreateMenu()`. The context module **never imports the host** (`CommandSearch.tsx`), so a
    consumer such as `TopBar` or `DataTable` does not pull the palette into its import closure.
  - `CommandSearch.tsx` (the host), `CommandSearchBody.tsx` (input row and listbox, exported as two
    parts), `SearchResultRow.tsx`, `HighlightedText.tsx` (ranges from `findMatchRanges` in
    `client/src/lib/searchHighlight.ts`: fold-aware, mapped back to the original string),
    `useCommandSearchQuery.ts` (request state), `commandSearchModel.ts` (pure: option order and ids,
    line-2 parts, label fallbacks, destination href and `replace`) and `SearchEverywhereRow.tsx` (the
    list-field row). Only `CommandSearch` counts as a shared component in the pattern baseline; the other
    files live inside its folder.
- **Open state and lifetime**: `AppShell` owns the request, `{ key, query, returnFocusRef? } | null`,
  keyed by the real location key (`useRealLocationKey()`), and derives
  `searchOpen = request !== null && request.key === realKey`. As with the More sheet and the New menu,
  this is derived state, not an effect: **every real navigation closes the search**, whether a result
  click, a sidebar or breadcrumb link, or browser Back. A request whose key differs from `realKey` is
  dropped during render, so going Back and then Forward to the entry it was opened on never reopens it
  (history entries keep their key). Opening and closing never touch history, so Back from an open
  search closes it by navigating back. `CommandSearchProvider` sits inside
  `CreateMenuProvider`, and `open()` closes the desktop New panel first.
- **Mounted only while open**: the host renders only while `searchOpen`. A closed search has no DOM; its
  query and pending requests go with it (`useCommandSearchQuery` aborts every request and clears every
  timer on unmount), and the next open starts empty unless `open({ query })` pre-fills it.
- **Containers**: from 1024 px (`wide`, AppShell's `TOP_BAR_MEDIA_QUERY` result) a `Modal`
  `variant="palette"` with `hideTitle` (the title stays as the accessible name, visually hidden); below
  1024 px a `Sheet variant="fullScreen" hideTitle` with the input in `headerStart` and the results as the
  body. One of the two is mounted, never hidden with CSS. The query state lives in the host **above** the
  container, so resizing across 1024 px keeps the query and the results; a layout effect refocuses the
  input by id after the switch (the ObjectForm pattern).
- **Background `inert`**: while the search is open `AppShell`'s root `div` gets `inert`, and the host
  renders **after** that `div` as its sibling (the `Sheet` is not portaled, so inside the root it would be
  inert itself). The page's own list field is unreachable while the search is open, so a screen never
  has two live search fields (AC7). `.shellColumn` keeps its own `inert` for the More and New sheets.
- **No stacking**: `open()` and ⌘K do nothing while another `[aria-modal="true"]` exists (ObjectForm, a
  confirm, a picker modal, a sheet). The search never opens over a dialog.
- **⌘K / Ctrl K**: one `keydown` listener on `window` in the **capture** phase, registered by the
  provider. It matches `(metaKey || ctrlKey) && !altKey && !shiftKey && key.toLowerCase() === 'k'`,
  ignoring `repeat` and `isComposing`, on every platform (the top-bar buttons declare
  `aria-keyshortcuts="Control+K Meta+K"`). **Every match calls `preventDefault()`**, so the browser's
  own ⌘K / Ctrl K (focus the address or search bar) never runs while the app has focus, even over
  another dialog. While open it closes the search; while closed, with no other modal, it opens it; with
  another modal open it does nothing else. It works while focus is in a text field. Capture on
  `window` is required: a field that calls React `stopPropagation()` on keydown stops native propagation
  at the React root, so a bubbling `document` listener never sees the key.
  `useKeyboardShortcuts` is not used for ⌘K because it ignores modified keys and editable targets.
- **`/` and `data-page-search`**: the shell registers `/` once, as a **fallback** shortcut
  (`useKeyboardShortcuts(…, { fallback: true })`). It focuses and selects the page's own list field (the
  visible element marked `data-page-search`: the `DataTable` toolbar field, the `ObjectList` toolbar
  field and the Site diary search field), and
  opens the search when there is none. A page marks at most one field `data-page-search`, and pages no
  longer register `/` themselves (the registry drops a page-group `/`, Shortcut registry › Reserved
  keys). The shell's `/` and `n` rows are listed under "Everywhere" in the one shell overlay.
- **`n` owners** (mechanism unchanged, see Dialog routes › Shortcuts): the shell's fallback `n` opens the
  New menu; Tasks, Milestones, Purchases, Companies, Invoices and Site diary own a page `n` that opens
  their own create surface and wins there.
- **"Search everywhere" from a list field**: `SearchEverywhereRow` under a list's search input calls
  `open({ query, returnFocusRef: <the list field> })`. `DataTable` takes `searchEverywhere` (default
  `true`; `UserManagementPage` passes `false`); the Site diary search field renders the row too. Picker modals
  (`DocumentBrowser` inside a picker) get no row, because the search never opens over a modal.
- **Results and history** (refines Page identity › History rules):
  - item results are `NavAnchor`s whose `href` comes from `searchResultTarget()` (the route map's
    `routeUrl()`, never a string from the response). They pass `state={useOriginState()}`, so the
    object page shows "Back to ‹origin›", and leave `replace` **unset** (never `replace={false}`): React
    Router's default then pushes, except when the target equals the current location, where it replaces,
    so choosing the object you are on adds no duplicate history entry;
  - "Go to" destinations follow the **sidebar rule**: `replace` when the current page is its section's
    entry or a view (`active.exact`) **and** the destination resolves to the same section
    (`resolveNavActive(pathnameOf(href), sections)?.sectionId === active.sectionId`), otherwise push.
    `commandSearchModel` computes it from AppShell's `active` and `sections`;
  - modified or middle clicks (and `external` targets, which no result type produces since #2252) do not
    navigate in-app and keep the search open. A `paperless_document` result is an app target,
    `routeUrl('documents', undefined, { doc: id })` = `/documents?doc=<id>` (`searchResultTarget.ts`), which
    opens the Documents page with that document's details panel; it is never disabled for a missing
    Paperless URL;
  - when a result's target equals the current location, the host also calls `onClose()` itself. React
    Router's same-URL replace already gives the location a new key, which closes the search; the
    explicit close only guarantees it does not depend on that.
- **Destinations**: `findSearchDestinations(query, ctx, labelOf)`
  (`client/src/navigation/searchDestinations.ts`) matches NavConfig labels, glossary canon, German forms
  and `formerly` aliases from the first character. NavConfig entries pass through `navSections(ctx)`, so
  unserved, admin-only and Paperless-gated places never appear, and interim NavConfig views follow their
  `interimUntil`. Glossary terms without a NavConfig entry come from `TERM_EXTRAS` (a route plus an
  optional preset filter, e.g. Paid → Invoices with `status=paid`). Extras that stand in for a planned
  page are listed in `INTERIM_UNTIL` with the route that replaces them (`Area` →
  `areas` was deleted by #2218, `History` → `history` by #2224) and drop out once that route is served, so a term never appears twice; the story that serves
  such a route deletes its extra and its `INTERIM_UNTIL` entry. A destination from NavConfig carries
  `labelKey` and is labelled `t(labelKey)`; any other uses the term's glossary form (`chip ?? singular`)
  in the UI language. #2242 added `TERM_EXTRAS` for Funding source and Grant (→ `financing`) and Bank
  report (→ `bankReport`), and put Covered items into `TERMS_WITHOUT_DESTINATION` (shown on the grant
  page, no list of its own).
- **Requests** (`useCommandSearchQuery`): 250 ms trailing debounce (immediate for a pre-filled query,
  Retry and Show more); one `AbortController` per request, the previous one aborted; a response whose
  `query` differs from the current trimmed query is dropped, and stale responses are never
  auto-activated. **A cancelled request is detected with `controller.signal.aborted`, never
  `err.name`**: `apiClient` wraps every fetch rejection, `AbortError` included, in `NetworkError`. Below
  `SEARCH_QUERY_MIN_LENGTH` (2) nothing is sent and only destinations show.
- **Session expiry**: `apiClient` has no global 401 handling. A `401` from `GET /api/search` calls
  `useAuth().refreshAuth()`. When the session is gone, `/api/auth/me` answers `user: null`, the status
  becomes `signedOut`, `AuthGuard` redirects to login with `next`, and the shell (and the search with it)
  unmounts; the search shows its error state in the meantime. If that check itself fails transiently, the
  user is kept and the search stays on its error state (see Frontend auth, #2302).
- **Focus**: initial focus is the input (`initialFocusRef`). On dismissal focus returns through
  `useFocusRestore`; when opened with `returnFocusRef`, `skipOpenerRef` starts `true`, so the list field
  wins over the row button that opened the search. On choosing a result the host nulls the return target,
  sets `skipOpenerRef` and calls `focusPageHeadingWhenReady()` before the navigation, so focus lands on the
  destination `h1`, never on `<body>`. Options are never tab stops (`tabindex="-1"`, driven by
  `aria-activedescendant`), which is why `useFocusTrap` skips `tabindex="-1"` (App shell › `useFocusTrap`).
- **Pattern baseline**: `plan/restructure/scripts/build-baseline.mjs` exempts `components/CommandSearch/`
  from search-field counting, like `components/SearchPicker/` and `*Picker*.tsx`. The combobox is the
  one global search field and sits in the shell's import closure, so counting it would raise
  `screens.shell.searchFields`. `SearchEverywhereRow` is a button, so no page's `searchFields` rises, and
  rows render through `NavAnchor`, so the shell adds no click-count destinations.

#### Grammar foundations: status changes and confirmations (#2209, EPIC-21)

One interaction grammar for every page (visual spec: Style Guide › Grammar foundations: StatusMenu,
UndoToast, ConfirmDialog):

- **Status changes on existing records use `StatusMenu` (with Undo); create forms, and diary drafts until
  saved, may set an initial status.** `StatusMenu` (`client/src/components/StatusMenu/`) is the only control
  that changes the status of a saved record; edit forms of saved records carry no status field. Its rows come from the per-vocabulary builders in `statusVocabularies.ts`,
  which read the shared transition maps in `shared/src/lib/statusTransitions.ts` (`TASK_TRANSITIONS`,
  `PURCHASE_TRANSITIONS`, `MILESTONE_TRANSITIONS`, `INVOICE_TRANSITIONS`, `PROGRESS_PAYMENT_TRANSITIONS`,
  `GRANT_TRANSITIONS`, `FUNDING_SOURCE_TRANSITIONS`, `DEFECT_TRANSITIONS`). A signed or automatic defect
  gets no transitions and shows a plain badge.
  The server derives its deposit `ALLOWED_TRANSITIONS` from the same map, so client and server allow the
  same moves. No page builds its own transition list, and no edit form of a saved record has a status
  `<select>` or checkbox. A status change goes
  through `useUndoableStatusChange`, which PATCHes the record and shows the `undo` toast variant
  (`useToast().showUndoToast`, `UNDO_TOAST_MS` = 6 s, below the server's `UNDO_WINDOW_MS` = 30 s). Undo
  (the toast button or Ctrl/⌘ Z) posts only the token to `POST /api/undo/:token`.
  `StatusMenu` takes an optional `className` (#2233) that replaces its default secondary trigger class for
  the `action` and `button` appearances (not `chip`); `ObjectHeader` passes its primary class through it.
  Busy styling hangs on StatusMenu's own stable `.trigger` class, so it works with any host class, and
  `StatusMenu`'s stylesheet never sets a primary background itself. A chip prints as bordered text.
- **Removing a link applies at once with Undo.** Unlinking a document (Documents panel) is not a
  destructive confirmation: it applies immediately and shows the `undo` toast with the restore token of
  `DELETE /api/document-links/:id` (API contract 11 › Document link snapshots, #2233), like removing a
  photo from a draft. Focus moves to the neighbouring row's ⋯ (next, else previous, else Link document).
- **Destructive actions use `ConfirmDialog`** (`client/src/components/ConfirmDialog/`, built on `Modal`
  with `role="alertdialog"`): every delete, remove, revoke, deactivate, restore and discard confirmation.
  No `window.confirm`, no inline Confirm/Cancel swap, no hand-written overlay. Records that others
  reference show counts from `GET /api/delete-impact/:entityType/:id` via `useDeleteImpact` (API contract
  19); the rest show no list. A `409` from the DELETE hides the action (`blocked`); other errors leave it
  enabled for a retry. The bank-report wizard's discard and AI-overwrite confirmations also use
  `ConfirmDialog` with the danger tone (#2257); no `tone="primary"` will be added (Style Guide Deviation
  Log, 2026-11-25).
  - **Record deletes render `DeleteConfirmDialog`** (`client/src/components/ConfirmDialog/DeleteConfirmDialog.tsx`,
    #2257). It wraps `ConfirmDialog` and `useDeleteImpact` with one call shape: `entityType`, `id`, `name`,
    `busy`, `error`, `blocked`, `irreversible` (default `true`; Areas passes `false` because the delete
    has Undo), `onConfirm`, `onCancel`, `returnFocusRef`, `testIdPrefix`. The title is "Delete ‹name›?"
    from one name expression per object, the same from a list and from the record page. Mount it only
    while open: the counts load on mount and come only from `GET /api/delete-impact/:entityType/:id`.
    When that response carries `blockers` (#2395, today only a grant's linked tasks), the dialog says so
    before any click: the blocker text is the lead and the `actionDisabledReason`, so Delete stays visible
    but `aria-disabled` and sends nothing, and the "can't be undone" line is left out. The `409` handling
    (`blocked`) stays for a reference added while the dialog is open.
    Only `ReferenceList`, `AttentionList` (draft discard) and the wrapper call `useDeleteImpact` directly.
  - **No key deletes a record (AC4).** The Delete/Backspace key never deletes a record. `PhotoCard`'s
    Delete-key branch and its delete button are removed; detail-page `Delete` shortcuts only open the
    dialog. `PhotoAnnotator` (deletes an annotation shape, with its own Ctrl+Z) and `keyCaps.ts` (draws
    the key cap in the shortcuts help) are the allowlisted key handlers.
  - **Guard**: `client/src/components/ConfirmDialog/confirmationSweep.test.ts` walks the TypeScript AST of
    every non-test client source and rejects: `window`/`globalThis`/`self` `confirm`; intrinsic elements
    with a dialog role or `aria-modal` outside `components/Modal/`; Delete/Backspace key comparisons
    outside `DELETE_KEY_ALLOWLIST`; raw `Modal` confirmations (a title key matching
    discard/overwrite/delete/remove/confirm…Title, or a primary + secondary footer without a form); and
    direct `useDeleteImpact` calls outside `DELETE_IMPACT_HOSTS`. It also pins the `UNDO_SITES` list
    (AC2: each site still calls the Undo toast) and has matcher self-tests and a non-vacuous tree check.
- **Dialog primitives live in `client/src/components/Modal/`** (`Modal`, `Sheet`, `AnchoredPanel`,
  `scrollLock.ts`, `dialogLayer.ts`, `useFocusTrap.ts`), so the pattern baseline's `handRolledDialogs`
  count only sees real hand-rolled dialogs.
- **Dialog stacking (#2213).** Dialogs may stack (e.g. the Trades sheet's Merge `ConfirmDialog` over it,
  or the company create dialog over a picker's host `Modal`). `dialogLayer.ts` keeps the open `Modal`s and
  `Sheet`s in **open order**, whatever their kind or DOM position (`useDialogLevel`). The first open dialog
  keeps its stylesheet layer (`Modal` `--z-modal`, `Sheet` `--z-overlay`); a dialog opened at level n ≥ 1
  gets `calc(var(--z-modal) + 2n)` on its backdrop and `+ 2n + 1` on its panel (`dialogLayerStyle`). Only
  the **topmost** dialog handles Escape and Tab: `useFocusTrap` keeps a stack and ignores keys in the
  others. Popovers (`OverflowMenu`'s fixed portal `.menuFixed`, `AnchoredPanel`) sit at
  `calc(var(--z-modal) + 100)`, above every dialog, so a menu opened inside a stacked dialog is never
  covered. The exception is an `AnchoredPanel` with `layer="dialog"` (#2231, the attention bell): it
  joins the dialog levels instead, so a dialog opened from inside it (a row's Discard `ConfirmDialog`)
  stacks above it. More than ~49 stacked dialogs would reach the popover layer; nothing comes close.
  ObjectForm flows still never stack (child step instead), per Dialog routes.
- **Toasts above dialogs; Undo in the Tab cycle (#2230).** The toast container sits at `--z-toast`
  (1200), above every dialog (`--z-modal` + 2 per level) and every popover (`--z-modal` + 100 = 1100), so
  an Undo toast raised from inside a dialog (e.g. Not now in the catch-up dialog) stays visible and
  clickable. The **topmost** dialog's `useFocusTrap` adds the focusable elements of
  `[data-toast-container]` (Undo, dismiss) to its Tab cycle, but it **leaves Tab inside the dialog to the
  browser** (radio groups stay one stop, arrow keys move within them, natively focusable elements such as
  `<summary>` keep their place) and **steps in only at the joins**:
  - Tab on the dialog's last stop goes to the first toast button, or wraps to the dialog's first stop when
    no toast is shown; Shift+Tab on the first stop goes to the last toast button, or wraps to the last stop.
  - On a toast button, Tab and Shift+Tab step between the toast buttons; past either end they return into
    the dialog (Tab: its first stop, Shift+Tab: its last).
  - Focus on `body` moves to the first stop (Shift+Tab: the last).
  - A radio group at the dialog's edge counts as one stop (its checked radio, else its first), so Tab from
    any radio of the last group leaves the dialog at the right place.
  - Each target is tried and verified (`focus()`, then `document.activeElement` checked); one that refuses
    focus (hidden at this width) is skipped, and `preventDefault` is called only on success, so Tab never
    stalls. Focus outside both the dialog and the toast region (a portaled popover) is left to the browser.
  Escape and the topmost-only rule are unchanged.
- **`AnchoredPanel` and SearchPicker (#2225).** A `mousedown` inside a SearchPicker dropdown (portaled
  to `body`, marked `data-search-picker-dropdown`) is not an outside press, so picking an option in a
  picker inside the panel (the Site diary Filters' area and company fields) does not close the panel
  before the selection lands. Escape inside an open picker already stops propagation in SearchPicker, so
  it closes only the dropdown.
- **`AnchoredPanel` options and nesting (#2231).** All additive; the defaults keep the earlier behaviour.
  - `placement`: `'bottom-start'` (default) or `'bottom-end'`, passed to `useFloating`.
  - `focusFirstOnOpen` (#2257, opt-in): once the content mounts, focus moves to the first focusable
    control, unless focus is already inside the panel. The panel is portaled to `body`, so without it a
    keyboard user cannot reach the panel by Tab from its trigger. The DataTable popovers use it.
  - `layer`: `'popover'` (default, `calc(var(--z-modal) + 100)`) or `'dialog'`. With `'dialog'` the panel
    takes a level from `useDialogLevel` (called unconditionally, active only while open) and the
    z-index `calc(var(--z-modal) + 2 × level)`. Dialogs opened later stack above it; nested popovers
    (`--z-modal` + 100) and toasts (`--z-toast`) stay above it. Use it for a panel that hosts actions
    which open dialogs.
  - The root carries `data-anchored-panel`. **Outside press**: a `mousedown` whose target is inside
    `[data-search-picker-dropdown]`, another `[data-anchored-panel]` (a nested panel, e.g. a row's
    StatusMenu), `[aria-modal="true"]` (a stacked Modal, Sheet or ConfirmDialog) or
    `[data-toast-container]` (Undo) is not an outside press, **unless that container also holds this
    panel's anchor**. The excluded surfaces are the ones layered *over* the panel; the panel's own host
    (the bell panel around a row's StatusMenu, the Modal around a StatusMenu in the catch-up dialog)
    holds the anchor, and a press elsewhere in the host still closes the nested panel. Without the
    exclusions a press in a row's status menu closed the host panel and unmounted the menu before the
    click landed.
  - **Nested Escape**: the non-trapping panel's Escape listener is registered in the **capture** phase
    on `document`; on Escape it calls `markEscapeHandled(e)` and dismisses, and the trapping panel or
    dialog around it ignores the marked event. So Escape closes only the innermost popover; a second
    Escape closes the host. `defaultPrevented` semantics are unchanged.
- **A→B→A leaves no History.** A manual reverse move inside the Undo window, or an Undo, removes the
  forward move's system event instead of adding another (ADR-040 W1, W3, W4).

#### Detail template (#2233, EPIC-21)

Five shared components make up an object page (task, purchase, milestone, invoice/offer, funding source,
grant, company): `ObjectHeader`, `SummaryStrip`, `ObjectTabs`, `SectionCard` and `DocumentsPanel`
(visual spec: Style Guide › Detail template). #2233 builds them and adopts only the Documents panel;
header, strip, tabs and section cards are adopted by the story that owns each page (P4.7, P4.10, P4.12,
P5.4, P5.5, P5.6), which also asserts the measured height bound of the header and strip (jsdom has no
layout, so #2233 tests only the structural rules).

- **`ObjectHeader`** (`client/src/components/ObjectHeader/`): breadcrumb slot (`PageBreadcrumbs`), one h1
  (the object's name through `PageTitle`, with `lang` + `.userText` unless `titleIsUserText={false}` for a
  translated fallback; `titleLeading` (#2251) renders a decorative node, e.g. `AreaColorDot`, `aria-hidden`
  before the h1 on the same line, never inside it, so the accessible name stays the title), one status slot
  (a `StatusMenu` chip or a `Badge`), **exactly one primary**
  (required), at most one secondary (the page's `btnSecondary`), and a ⋯ "Page actions" menu: Copy link,
  Print, any `extraItems`, then a separator and Delete only when `onDelete` is given (the page keeps the
  `DeleteConfirmDialog`). The primary is a union `ObjectHeaderPrimary`:
  - `kind: 'status'`: the forward status move as `StatusMenu appearance="action"` (date chips and Undo stay
    StatusMenu's). `forwardActionTo(transitions)` (`primaryAction.ts`) returns the `to` of the first
    `direction: 'forward'` transition, else `null`;
  - `kind: 'link'`: in-app navigation. When there is no forward move (terminal state) the primary is
    **Log** (`useLogPrimary()`, a new diary entry built through `useCreateEntryLink('diaryEntry')`, never a
    bare `navigate`);
  - `kind: 'button'`: opens a dialog or runs an action (`aria-disabled` + `aria-busy` while busy). An
    offer's primary is **Add progress payment** (a button). **Convert to final invoice** is the offer's
    secondary: a `NavAnchor` styled as `btnSecondary` (`.convertLink`) to the Convert page,
    `routeUrl('invoiceConvert', { id })` = `/budget/invoices/:id/convert`, carrying origin state (#2240,
    P4.8; `invoiceHeaderActions.ts`: Convert is never a primary).

  **One counted primary (pattern baseline).** `primaryButtons` counts JSX `className={X.Y}` sites whose
  class composes a primary background, **on a primary-capable element only** (#2252,
  `isPrimaryCapable` in `plan/restructure/scripts/build-baseline.mjs`): (a) a component tag (not
  lowercase-initial, or dotted) — always, since it may render a button; (b) a built-in `button`, `a`,
  `input`, `label` or `summary`; (c) any other built-in tag with a literal `role` of `button`, `link`,
  `menuitem` or `tab`, or with an `onClick` attribute. A primary class on a plain `span`/`div` is decoration
  (the Filters count bubble, `WizardStepper`'s filled dot, `WeekGrid`'s today number, `ReportContentEditor`'s
  edited dot) and is not counted; those sites were re-baselined down in #2252. `ObjectHeader.tsx` has exactly one `className={styles.primary}`
  site: the module-private `PrimaryControl` switches on `kind` and applies the class it receives as an
  identifier, and the header renders it once. Do not "simplify" it into three `styles.primary` sites.
  `SectionCard.tsx` likewise has exactly one (`styles.save`); `ObjectTabs`, `SummaryStrip`, every file under
  `DocumentsPanel/`, `LinkedDocumentCard`, `Sheet`, `StatusMenu` and `SectionCardFrame` have none. A page
  whose cards are never edited imports `SectionCardFrame`, not `SectionCard`, so its import closure (and its
  `primaryButtons` count) carries no Save button.

  **Copy link** copies `window.location.origin` + the `useHref` of the current pathname plus `?tab=` when a
  tab param is present; every other query param (`depError`, `payment`, `edit`, …) is dropped. It writes
  through `copyText()` (`client/src/lib/copyText.ts`): `navigator.clipboard.writeText`, falling back to a
  hidden `<textarea>` + `document.execCommand('copy')` because self-hosted instances often run over plain
  http, where the Clipboard API is undefined; it returns a boolean and never throws. The toast is "Link
  copied." or an error. **Print** closes the menu and calls `window.print()` on the next animation frame.
  **Layout**: one row from 768 px; below it the h1 with the ⋯ pinned top right, then the status, then the
  action group (side by side from 480 px, stacked below). DOM order equals visual order.
- **Print** (PLT-016): an object page prints the header (h1, status as text), the summary strip and the
  active tab only; the ⋯, primary, secondary, tab list, inactive panels, the Documents fact, section-card
  Edit buttons and footers, and every `Sheet` are hidden. `color-scheme: light` in print.
- **`SummaryStrip`** (`client/src/components/SummaryStrip/`): a `<section>` named "‹Type› summary" around
  a `<dl>` of 4–7 facts (`facts.slice(0, 7)`; more are not rendered), 4 columns from 768 px, 2 below. Each
  fact is `div > dt + dd` with the interactive element inside the `dd`, stretched over the cell
  (`::after`) and named by label then value (`aria-labelledby`). Values are one line with ellipsis; an
  empty value shows an en dash with a visually hidden "Not set". `figureKind` sets `data-figure` on the
  value (Figure consistency). `SummaryFact` kinds:
  - `link`: another page, a `NavAnchor` with origin state;
  - `tab`: a same-page tab, a real anchor (`href` from `useObjectTabs().hrefFor`) whose plain left click
    calls `onActivate` instead of navigating (`isPlainLeftClick`); modified clicks behave as links;
  - `button`: opens a dialog (`aria-haspopup="dialog"`, `aria-expanded`, `buttonRef`), e.g. the Documents
    fact;
  - `static` (#2237): a plain value with no target (a `span`, named by the `dt`/`dd` pairing), e.g.
    Money's Expected cost.

  `trailing` (#2248, any kind): a sibling control rendered after the target inside the same `<dd>`,
  wrapped in a raised `span` (`.trailing`) so it sits above the stretched target. It is never inside the
  target (a fact target is already an anchor or button; nested interactive content is invalid). Used for
  the task page's Call button beside the Who fact.

  `columns` (#2237) is 4 (default) or 5: 5 columns from 1024 px, 3 from 768 px, 2 below (Money › Overview).
- **`ObjectTabs`** (`client/src/components/ObjectTabs/`): ARIA tabs (`role="tablist"` named "‹Type›
  sections", roving `tabIndex`, Arrow keys wrap, Home/End, automatic activation). The ids are the tuple
  `OBJECT_TAB_IDS` (`overview`, `timing`, `work`, `cost`, `payments`, `diary`, `history`, in that canonical
  order; `orderObjectTabs` sorts and de-duplicates); labels come from `I18N_UNION_KEYS.objectTab`. Only
  `COUNTED_OBJECT_TABS` (`cost`, `payments`, `diary`) show a count, "Cost (3)", exact, "(0)" included;
  `null` hides it while loading. A single applicable tab renders no tab list. Panels mount lazily on
  first visit and then stay mounted and `hidden`.
  **URL rules** (`useObjectTabs(available)`, shared by `ObjectTabs` and the strip's `tab` facts): the
  **first applicable tab is the canonical no-param state**. An absent `?tab=` shows the first tab and the
  URL is not rewritten; an unknown value is removed with a `replace` navigation; selecting the first tab
  removes the param; selecting another sets it. Every write is `setSearchParams(…, { replace: true })`
  and keeps the other params. (Rewriting to `?tab=<first>` on every visit was rejected: it would change
  every detail URL and diverge from `routeUrl()` output.) So Copy link carries `?tab=` exactly when a
  non-first tab is active. `select(id, { focusPanel: true })` focuses the panel's first h2 once rendered.
  No route-map change: `tab` is a query param of the object's route.
- **`SectionCard`** (`client/src/components/SectionCard/`): one card of an object page; read mode has an
  h2 and Edit ("Edit ‹section›"), edit mode is a `<form>` with Cancel then Save (`aria-disabled` while
  clean or busy, never native `disabled`). Enter in an input saves; Ctrl/⌘+Enter saves from a textarea
  (with a visible hint). Escape cancels unless it was already handled (`isEscapeHandled`), the card is
  busy, or the event target is not inside the form (portaled popovers bubble through the React tree).
  Cancel or Escape with changes opens the `ConfirmDialog` "Discard changes?" (Keep editing / Discard).
  While dirty it guards `beforeunload` only: the app uses `BrowserRouter` (no `useBlocker`), so in-app
  navigation is not blocked, as in ObjectForm and the capture screen. **`SectionCardScope`** (a context
  around a page's cards) allows **one card in edit mode at a time**: Edit on a second card closes a clean
  open card silently, and asks Discard / Keep editing for a dirty one (Keep editing returns focus to the
  dirty card). The scope renders the one persistent visually hidden `role="status"` (no
  `aria-live`/`aria-atomic`) for every card's "‹Section› saved." announcement; a card outside a scope has
  its own.
  **`SectionCardFrame`** (#2251, `SectionCard/SectionCardFrame.tsx`, a shared component): the read-only
  frame, a `<section aria-labelledby="‹id›-title">` with its h2 (`id="‹id›-title"`), an optional
  `headerAction` after the h2, `editing` (the editing look), `loading` (`aria-busy`) and the test id
  `section-‹id›` unless `testId` is given. `SectionCard` renders through it (Edit is its `headerAction`),
  so the two cannot drift in markup or styles. Read-only cards (the Area page's sections) use the frame
  directly; a card that can be edited uses `SectionCard`.
  **`SectionCardFields.tsx`** (#2248, same directory, a helper module, not a counted shared component)
  exports `FieldShell` (label, required marker, render-prop control with `invalid` / `describedBy`, field
  `FormError`) for edit mode and `DetailRow` (a `dt`/`dd` row; `null` shows an en dash with a
  screen-reader "Not set") for read mode. `DetailRow` is used by every object page's read mode;
  `FieldShell` is for cards **without** an object schema (company page, diary site details). A card whose
  object has an `ObjectForm` schema (task, purchase, milestone) renders its edit fields through
  `ObjectFormFields` instead (Dialog routes › One schema per object, #2254); new section cards use these
  helpers instead of page-local copies.
- **`DocumentsPanel`** (`client/src/components/DocumentsPanel/`): the linked Paperless-ngx documents of a
  record in a `Sheet` (`variant="side"` from 768 px, `fullScreen` below, `focusTitleOnOpen`, title
  "Documents (n)"). The host page calls **`useDocumentsPanel(entityType, entityId)`**, which owns
  the Paperless status, the links, the open state and the picker view, so the state (and an Undo after
  the sheet closed) survives closing. It returns `mode`, `count`, `open`, `triggerRef`, the strip `fact`
  and the `panel` node, which the page renders once.
  - **Shared Paperless status** (`client/src/lib/paperlessStatusCache.ts`, PR #2330 review): the hook
    reads the status through `getSharedPaperlessStatus(force?)`, not `getPaperlessStatus()`, because one
    page can host many panels (a "Documents (n)" button per Funding sources / Grants row) and the
    server's status endpoint calls Paperless-ngx. Concurrent callers share one in-flight request; a
    successful answer is reused for `PAPERLESS_STATUS_TTL_MS` (10 s); a failure is never cached. "Try
    again" passes `force` to skip the cache. `resetPaperlessStatusCache()` clears it (tests). Other
    Paperless-gated surfaces that can appear many times on one page use the same helper.
  - **Modes**: `pending` (status loading, or Paperless off while the links load: no trigger and
    `fact: null`, so the strip shows no Documents fact rather than "Not set", and `open()` does
    nothing); `full` (configured and
    reachable); `unreachable` (configured but down: cards fall back to "Document #id", the picker shows
    its unreachable state); not configured or the status request failed: `readOnly` when links exist (a
    notice with the count, the Integrations link for admins, rows without actions), else `hidden`
    (nothing rendered anywhere, `fact: null`).
  - **List**: rows are `LinkedDocumentCard` (title as user text, meta, the invoice document-type select,
    a Details disclosure with the inline `DocumentDetailPanel`, and a ⋯ with Open in Paperless, Itemize for
    invoices when auto-itemize is on, and Unlink). Unlink applies at once with Undo (Grammar foundations).
    The footer has Link document and **Browse all** (`routeUrl('documents')`, always shown since route
    `documents` is served, #2252; a `NavAnchor` with origin state, so Back returns to the object). There is no
    deep link to the open panel.
  - **Link document** swaps the sheet body to the picker (`DocumentBrowser mode="modal"`; the sheet body
    is its scroll root) with a "‹ Documents" back button in `headerStart`. Escape in the picker returns to
    the list (`markEscapeHandled`); a second Escape closes the sheet. Per-record wording ("this task", the
    empty-state text) comes from `I18N_UNION_KEYS.documentLinkEntity` / `documentLinkEmptyBody`, keyed by
    the shared tuple `DOCUMENT_LINK_ENTITY_TYPES`.
  - **Button trigger.** Hosts without a `SummaryStrip` render **`DocumentsPanelButton`** ("Documents
    (n)", a `btnSecondary` with `aria-haspopup="dialog"`). Since the task (#2248), purchase (#2249) and
    offer/invoice (#2239) pages moved to the strip fact, its only hosts are the Financing cards
    (`FinancingSourceCard`, `FinancingGrantCard`; `contextName` adds the record's name to the accessible
    name; #2242 retired the old Funding sources / Grants rows), where a strip does not fit a card. It renders nothing for `pending` and `hidden`. A page that adopts
    `SummaryStrip` swaps it for `useDocumentsPanel().fact`. `LinkedDocumentsSection` (with its hand-rolled
    picker dialog and its `ConfirmDialog` unlink) is deleted.
- **`PageLayout`** takes either `title` (its built-in title row) or a `header` node (e.g. `ObjectHeader`),
  never both; `PageTitle` takes an optional `lang` on its plain h1.
- **Retired**: `SubNav` (no consumers; `ObjectTabs` is the tab component) and `EditableField` (the report
  editor keeps its edited dot, counter and reset-to-generated behaviour in a module-private `OverrideField`
  inside `ReportContentEditor.tsx`, with the same DOM and selectors).

- **Adopters: funding source and grant pages (#2242, P4.10).** `pages/BudgetSourcesPage/FundingSourcePage.tsx`
  (`/budget/financing/sources/:id`) and `pages/SubsidyProgramsPage/GrantPage.tsx`
  (`/budget/financing/grants/:id`) are the third and fourth adopters of the template, after the invoice
  page. Pure tables decide the header's one primary (D2): `fundingSourceHeaderActions.ts` gives bank
  loans and credit lines **Prepare bank report** (a link with `type=claim&sourceId`, #2243) and every other type the next
  forward status move, then **Log** (`useLogPrimary()`); `grantHeaderActions.ts` gives the forward status
  move, then Log. The status chip with Undo sits in the header status slot; Own funds has no Delete.
  Each page loads `{ record, money }` through its own record hook (`useFundingSourceRecord`,
  `useGrantRecord`: newest request wins, `refresh` bumps `revision`) and shows the money service's
  figures only. The funding source's Cost tab reuses `SourceBudgetLinePanel` (area › item › line,
  tri-state checkboxes beside plain headings, `SelectionActionBar`, a `ref` handle with
  `focusFirstCheckbox()`) with `MassMoveModal` at page level. The grant's Work tab is `RelatedList`
  "Covered items": the amount is the computed share (no Edit), Remove unlinks with Undo, and the picker
  action is `EntityMultiPicker` with one atomic `POST /api/subsidy-programs/:id/items`. Their edit
  cards are `SectionCard` forms (draft state, dirty diff, PATCH of the changed fields; a legacy fixed
  grant edits "Fixed reduction" and keeps its type); since #2255 they render the `fundingSourceForm` /
  `grantForm` schemas' fields through `ObjectFormFields` (Dialog routes › One schema per object). Create goes through `FinancingCreateProvider`
  (App root, `useOpenFinancingForm`, `?create=1&kind=source|grant`), which hosts `fundingSourceForm` and
  `grantForm` (page-agnostic schemas).
- **`ObjectHistorySection`** (`components/FeedRow/`): the History tab of an object page. Props:
  `entityType` (`HistoryObjectType`, now incl. `budget_source`), `entityId`, `revision`, `labels`,
  `testIdPrefix` (section id and `${prefix}-show-all`). It replaces the invoice page's own panel; the
  server collapses bank-report submissions to one row per batch. The History page's `object=` filter
  accepts `budget_source:<id>`.
- **`EntityMultiPicker`** (`components/EntityPicker/`): several picks from one `EntityPicker` in add mode
  (`clearOnSelect`, chosen ids excluded) with removable 44 px chips and its own `role="status"` count.
  A special option (the grant's "No category") becomes a chip of its own. Used by the grant dialog, the
  Eligibility card and the Work picker.
- **`GrantChips`** (`components/Badge/`): the grant chip in the Tasks and Purchases title cells
  (`ItemGrantChip` on list rows): first chip "‹name› · ‹rate›", "+n" for more, an `srOnly` sibling naming
  them all (also the "+n" `title`); chips are not links. A legacy fixed grant shows its amount. Rejected
  grants are sent last with their `status` (#2395), so the chips and the Cost tab's "Grants (n)" agree:
  in the list of names one reads "‹name› · Rejected", and when all are rejected the first chip has no rate
  and a Rejected status badge follows it. The page strip's Expected cost remark leaves rejected grants out.
- **`DocumentsPanel`** gains `initialView` (`list` or `picker`, applied each time it opens);
  `useDocumentsPanel` gains `openLink()` (full mode only); `DocumentsPanelButton` gains `linkAction`,
  a "Link" button after the count that opens the picker (Financing cards).
- **`fetchFailure` helper** (`client/src/lib/fetchFailure.ts`): load hooks keep a failure as data
  (`toFetchFailure`) and build the text at render (`fetchFailureMessage`), so no fetch effect depends
  on `t` and a locale change never refetches.
- **Rate wording**: `formatRate` shows whole rates without decimals; a fixed rate is announced through an
  `srOnly` "Fixed reduction " span before its badge (a plain span's `aria-label` is not announced).

#### Object list (#2234, EPIC-21)

One shared template for the five object lists: Tasks, Purchases, Invoices (offers and invoices in one
list), Milestones and Companies (visual spec: Style Guide › Object list). #2234 builds it, proves it at
component level and adopts two of its parts (`ObjectListFiltersPanel` in the Site diary, the
`ReferenceList` search on Settings › Project setup). The list pages adopt the template in their own
stories (Invoices P4.6 #2238, Tasks P5.1 #2245, Purchases / Companies / Milestones P5.2 #2246; all adopted); each
retires `DataTable` on its page, drops `page` / `pageSize` from its route's `carries` (`routeMap.ts` and
`routemap.json` together) and asserts the browser-level behaviour. Since #2252 the Documents page is a sixth
host, the first without a primary (Documents page, below). Site diary, Areas, Photos and Financing keep
their own grammar.

- **Parts** (`client/src/components/ObjectList/`, barrel `index.ts`): `ObjectList` (the template, the one
  counted shared component), `useObjectList` (URL state + data controller), `ObjectListHeader` (h1 with
  count, **at most one primary** "New ‹object›" through one literal `className={styles.primary}` (the
  `primary` prop is optional on `ObjectList` and `ObjectListHeader` since #2252; omitted, the header renders
  no button: Documents, whose records are created in Paperless-ngx), and a page ⋯ with the host's `menuItems`, then Columns… on the table layout, then Print), `ObjectListToolbar`
  (`role="search"`: search + `SearchEverywhereRow`, chips, Filters, Group by, Sort, note row),
  `ObjectListGroup`, `ObjectListRow`, `ObjectListColumnsDialog` (`Modal` around `ColumnSettingsList`),
  `ObjectListFiltersPanel`, the hooks `useSearchDraft`, `useListAnnouncer` and `useContainerWide`, and
  the pure helpers `objectListUrl.ts`, `grouping.ts`, `groupOpenState.ts` and `searchingAllNote.ts`. Group by and Sort are `OverflowMenu` `choice` groups (`menuitemradio`); an
  unavailable option is `ariaDisabled` with its reason as `description`. The host supplies everything
  page-specific through props: `fetchPage`, `title(item)` (`{ text, to, isUserText? }`),
  `renderSecondary` (area and company chips under the title, table surface only; a card row has
  exactly two lines, so cards carry those chips in `facts`), `columns`, `renderStatus`, `renderCommand` (table only,
  never primary), `rowMenu`, two or three `facts` (`ObjectListFacts`, #2393) for the two-line card row, `expandable` child rows,
  `bulkActions` (children of `SelectionActionBar`, at most 3, never primary; omitted = no checkboxes),
  `summary` (footer sum row), `searchingAll` and `scopeTotal`. The template owns no page data.
- **Two surfaces, one mount.** The table and the two-line card list are both mounted and switch on the
  **list's own width** (`container-type: inline-size`, `@container (max-width: 47.999rem)`, the first
  container query in the codebase), not the viewport. Every row test id goes through
  `dataTableTestId(prefix, key, surface)` (DataTable dual mount, above). `useContainerWide` (a
  `ResizeObserver`; `true` when it is missing) decides whether ⋯ offers Columns…, which surface receives
  focus, and the chip row's `FilterChipGroup` layout (`wrap` on a wide list, `scroll` below 768 px). The
  results are one `<section aria-label="‹title›">` (`aria-busy` while loading).
- **Title link.** The row title is a `NavAnchor` (real `href`, origin state for "Back to ‹list›", **no
  `target` attribute**) stretched over the row with `::after`; checkbox, chips, status, command, ⋯ and the
  expand toggle sit above it (`--z-raised`). Middle-click, Ctrl/⌘-click and "Open in new tab" work.
- **URL state** (`objectListUrl.ts`, `useObjectList`). Params: `q`, the chip param (`status`),
  `group`, `sortBy` + `sortOrder`, and the configured filter
  params, written verbatim (existing serialisations keep working). Rules:
  - every write is `setSearchParams(…, { replace: true })` and keeps the params it does not own
    (`create`, `trades`, `payment`, …);
  - **absent = default**: no chip param = the list's starting chip (or All), no `group` = the default
    group option, no `sortBy` = the default sort; a group or sort equal to its default is removed, but a
    pressed chip is always written explicitly (the starting chip and `all` included);
  - **unknown values are removed** once with a `replace` navigation (a chip, group, sort key or order
    outside the config, a filter value outside its def's `values`, any `group` on a list without
    `groupBy`, and every `retiredParams` name); `page` and `pageSize` are **ignored and dropped**, so old bookmarks still open;
  - Clear filters removes `q`, the chip param and every filter param in one write and keeps sort and
    group, so the chip returns to the list's starting chip (WRK-009);
  - search is a local draft (`useSearchDraft`) with a 300 ms debounce, Enter flushes, Clear filters
    drops a pending commit, and the URL syncs back into the draft only when no commit is pending (React
    Router transitions otherwise drop keystrokes). The field carries `data-page-search` (Command search
    › `/`).
- **Loading.** The page size is fixed at **100** (`OBJECT_LIST_PAGE_SIZE`, the API maximum of every list
  endpoint): the first batch is every row up to 100, then `useInfiniteScroll` loads 100 per batch.
  "Showing n of m" and `InfiniteScrollFooter` (Load more / Retry) appear only when `totalItems > 100`.
  State derived from a batch (`totalItems`, `groupCounts`, `meta`) is set only in `onPageApplied`
  (epoch-safe) and keeps its last value across a reset until the next batch applies. `updateItem`
  patches a row locally; `removeItem` removes locally, or **reloads from page 1 while rows remain on the
  server** (offset paging would otherwise skip a row); `refresh` reloads (e.g. after Undo). The
  infinite-scroll observer watches the viewport unless the host passes `scrollRoot` to
  `useObjectList` (there is no automatic scroll-parent detection; a host whose list scrolls inside its
  own container must pass it).
- **Heading count** (`PageTitle` `suffix`, inside the h1 after the title or the view-menu button, so the
  button's name stays the plain title): `Tasks (47)`; `Tasks (12 of 47)` while a search or filter is
  active and the host passes `scopeTotal` (the unfiltered total of the current chip scope); no count
  while the first batch loads. A chip on its own, the starting one included, is not a filter.
  `useDocumentTitle` gets the plain plural name, never the count.
- **Searching all.** Only a list with a starting chip has it (Invoices: To pay). A non-empty `q` with no
  explicit chip searches every chip (`ObjectListQuery.searchingAll`, `chip: 'all'`), no chip is pressed,
  and the note row reads "Searching all · n more in ‹Chip›" (two chips: "in Offers and Paid"; three or
  more: "in other statuses"; n = 0: "Searching all"). Pressing a chip writes it and ends the mode. The
  numbers come from `GET /api/invoices` `chipCounts` (API Contract); no other list endpoint returns
  facet counts.
- **Grouping.** An `ObjectListGroupOption` maps a row to `{ key, label, badge?, done? }`; groups follow
  `order`, then A–Z by label, then the option's `last` keys in their given order (#2245: "No area" and
  "No company" come last). A group's `badge`, when given, **replaces** its visible label in the header
  (`badge ?? label`), so the header never reads "Late Late (3)"; the label still names the group
  checkbox and the expanded/collapsed announcements. **Client grouping needs the whole set**: when `totalItems > 100` a client
  option is `aria-disabled` with "Grouping needs all rows. Narrow the list to 100 or fewer." and the list
  renders ungrouped with that reason in the note row. A partial grouping with wrong counts is never
  rendered. **Server option contract** (`server: true`; only Tasks' Time window, built in P5.1): the
  host sends the group (`ObjectListQuery.serverGroup`), and the endpoint returns rows ordered by group,
  then by the sort key, plus `groupCounts` (key → rows matching the query), so the option works at any
  size and a group header reads "(loaded of count)" until its rows are loaded. Only groups with loaded
  rows render; the rows of a collapsed group keep auto-loading. Built in #2245:
  `listWorkItemRows` loads every filtered row with the schedule projection before slicing the page, so
  the windows (Attention service › Task time windows) and their counts are one O(n) pass over the same
  rows (API Contract › `GET /api/work-items` › Grouping). **Open state**: a `done` group starts collapsed while another
  non-empty group exists (open when it is the only one); toggles are kept per list and group option in
  `sessionStorage` (`objectList:${listKey}:${group}`), restored on Back, never stored per user.
- **Fixed grouping (`fixedGroup`, #2393; Companies by trade).** An `ObjectListGrouping` (`value`, `groupOf`,
  `order`, `last`) that always applies: no Group by control and no `group` param. Not together with
  `groupBy`. It needs every row, so `useObjectList` reads all 100-row batches in one load (one query for
  the whole load, rows de-duplicated by key) before the list renders; there is no footer, no partial group
  and no "Grouping needs all rows" text at any size. A failure in any batch is the first-load error with
  Retry. The sort orders rows inside the groups, never the groups. **A search opens every group**: each
  new `q` starts with all groups open, toggles during the search stay in component state, and clearing
  the search restores the stored open state. Lists with `groupBy` keep collapsed groups during a search.
- **Selection** (only with `bulkActions`): keys of loaded rows. Both surfaces have a select-all: the
  table's header checkbox (`TriStateCheckbox hideLabel`, named `labels.selectAll`) and, only while the
  list is narrow (`useContainerWide` false, the card surface), a visible "Select all" in the note row. They and the group checkboxes cover the loaded rows they contain, collapsed groups included, and the
  selection is pruned when rows leave. `SelectionActionBar` (`announce={false}`) shows "n selected", or
  "n selected, r more not loaded" while `hasMore`. **Esc** clears the selection when the event target is
  inside the list and the key was not already handled (`isEscapeHandled`; portaled menus bubble through
  the React tree, hence the `contains` check), then marks it handled. Ctrl/⌘+A is not taken.
- **Focus never drops to `<body>`**: a group toggle keeps focus; when the focused row leaves (bulk action,
  removal, a status change out of the chip) focus moves to the title link at the same index on the
  visible surface (else the previous row), else the h1; Retry after a failed first load focuses the h1;
  Clear filters focuses the search field. **A row that moves to another group (#2245, all lists)**:
  focus stays in the row's **former** group: the title link of the row now at its former index there,
  else the toggle of the next group after the former group (render order), else the h1
  (`grouping.ts` `groupLayout` / `movedRowTargets`). This replaces "focus follows the row", which
  dropped to the h1 whenever the row moved into a collapsed group (Mark done into Done). Rows that leave
  the list keep the rule above.
- **Announcements.** One always-mounted `role="status" aria-atomic="true"` region per list (the ref
  returned by `useInfiniteScrollAnnouncements`); `useListAnnouncer` writes it imperatively (clear, then
  set on the next animation frame) for the result count after a settled load, batch and end-of-list
  messages, the selection count, group expanded/collapsed and the searching-all note.
- **Columns.** ⋯ › Columns… (table layout only) opens a `Modal` with `ColumnSettingsList` (show/hide,
  reorder, reset; PLT-115), persisted per user by `useColumnPreferences(listKey, columns)` under
  `table.${listKey}.columns`, the key the page's `DataTable` used, so saved preferences carry over.
  Title, status, command and ⋯ are not columns. **New-key rule (#2238):** a column missing from a
  **non-empty** stored `order` was added after the user saved, so it follows its `defaultVisible` and is
  appended to the order (in `columns` order); a key present in the order but absent from `visible` stays
  hidden. The legacy plain-array value and an empty stored `order` (`order: []`) have no order to compare
  against, so they cannot tell a new key from a hidden one: the stored `visible` list stays
  authoritative and the default column order applies. Every real save writes the full order, so
  `order: []` only comes from legacy or hand-written values. `hiddenColumnKeys` (below) removes columns from one view without touching their preferences.
- **Print** (PLT-016): the table surface at any width, all groups and child rows expanded; toolbar, note
  row, checkboxes, command and ⋯ cells, selection bar, footer and status region hidden.
- **Pattern baseline: no DataTable imports.** The analyzer follows `import type` too, and the closure of
  `DataTable.tsx` carries 5 primary buttons and 1 search field. Nothing under `ObjectList/` imports, even
  type-only, `DataTable.tsx`, `DataTableHeader.tsx`, `DataTableColumnSettings.tsx`,
  `DataTableFilterPopover.tsx` or `DataTable/filters/*`; allowed are `DataTable/dataTableTestId.ts` and
  `DataTable/ColumnSettingsList.tsx` (extracted from `DataTableColumnSettings` in #2234, no `DataTable`
  import). `useColumnPreferences` takes `readonly ColumnPreferenceColumn[]` (`{ key, defaultVisible? }`)
  instead of `ColumnDef`. Filter field renderers come from the host (`ObjectListFilterDef.render`), so
  pickers such as `DateRangePicker` stay out of the template's closure. Measured closure of
  `ObjectList.tsx`: 0 destinations, 1 search field (the toolbar) and 1 primaryButton: the header's
  "New ‹object›" site. It is a static count, so a host that omits `primary` (Documents) still measures 1.
  Until #2252 it measured 2: the Filters button's active-count bubble (`<span
  className={shared.filtersToggleCount}>`, a primary background) was counted too; the counter now counts a
  primary class only on primary-capable elements (Detail template › One counted primary).
- **`ObjectListFiltersPanel`** is the one Filters surface: a button with the active count
  (`aria-haspopup="dialog"`, "Filters, n active"), an `AnchoredPanel` with a focus trap from 768 px and a
  bottom `Sheet` below with Clear (`btnText`) and Done (`btnSecondary`); the first field is focused on
  open; no primary. The Site diary's `DiaryFilters` renders its content inside it since #2234, keeping its
  `diary-filters-*` ids. No second Filters implementation. Since #2237 the Money breakdown's
  funding-source filter uses it too, with `labels.title` (panel / sheet name when it differs from the
  button), `buttonSuffix` (replaces the active-count bubble, e.g. "n of N") and `panelFooter` (Clear and
  Done under the anchored panel's fields, both `btnSecondary`; with `panelFooter` the sheet's Clear is
  `btnSecondary` too, while hosts without it keep the sheet's `btnText` Clear). `activeCount` is optional (default 0), and
  `labels.buttonActive` is optional; a host passes it only together with an `activeCount`, since it names
  the button only while the count is above 0 (the Money breakdown passes neither).
- **Template extensions (#2238, additive; hosts that omit them are unchanged):**
  - `chips.allLabel`: the label of the template's All chip (default `objectList.chips.all`), so a host
    can add its count ("All (n)");
  - `aboveList`: a host node between the toolbar and the results (Invoices' Offers summary);
  - `note`: host text in the toolbar's note row (Invoices: "Showing only: …" for active Show only
    flags), rendered after the template's own note;
  - `hiddenColumnKeys`: column keys not shown on the current view: neither rendered nor listed in
    Columns…, and their stored preferences are kept (reorder indexes resolve against the dialog's
    list). Invoices hides the offer columns (Offered, Paid, Remaining on offer, Progress payments) except on the Offers
    chip;
  - `ObjectListFilterDef.fieldset` (`{ id, legend }`): consecutive defs with the same id render in one
    `<fieldset>` with that legend, each control carrying its own visible label (Invoices' Show only
    checkboxes);
  - `expandable.renderChildTitle` / `renderChildStatus` / `renderChildCommand`: optional table-surface
    cells of a child row (a progress payment's ordinal title, status chip and Mark paid), empty when
    omitted; ⋯ stays empty.
- **Template extensions (#2245, additive; hosts that omit them are unchanged):**
  - `headingCount: 'always' | 'whileFiltered'` (default `'always'`): with `'whileFiltered'` the h1
    shows no count unless a search or filter is active (a chip alone is not a filter), then
    "(n of m)" from `scopeTotal`. Tasks passes it;
  - `ObjectListGroupOption.last` and the group `badge` replacing the label (Grouping, above);
  - `announcement: { key, text } | null`: the template announces `text` through its one status region
    whenever `key` changes. Declarative, no ref mutation; hosts use it for command outcomes ("‹title›
    marked done.");
  - `useObjectList.setCounts({ totalItems, groupCounts })`: overrides the batch-derived counts until the
    next batch applies, so a host's `ids` re-read can correct the counts without a reload;
  - `ObjectListConfig.legacyColumnKeys`: passed to `useColumnPreferences(…, { legacyKeys })`, which maps
    the stored `table.${listKey}.columns` keys before reading them (mapped, de-duplicated with the first
    occurrence winning, `null` drops a key; a new key is visible when any old key mapped to it was). It
    replaces the planned column-id migration (API Contract › contract 18);
  - **shared range filters** (`ObjectListRangeFilters.tsx` with `DateRangeFilter` / `NumberRangeFilter`,
    `rangeParams.ts` with the `from:…,to:…` and `min:…,max:…` parse/format helpers): moved out of
    Invoices' page so Tasks reuses them; labels come from props; Invoices' DOM and test ids are
    unchanged. Helper files in the counted `ObjectList/` folder, so the pattern baseline does not rise.
- **Template extensions (#2246, additive; hosts that omit them are unchanged):**
  - `menuTriggerRef`: the host's ref for the page ⋯ trigger (default: the template's own), so a host
    sheet opened from ⋯ (Companies' Trades sheet) returns focus to it;
  - **`ObjectListSelectFilter`**: a native-select filter field with an "any" option that clears the
    param and the options' load failure under it (`FormError`). Used by Tasks (Member, Milestone),
    Purchases (Category) and Documents (Type, Linked); no page builds its own select filter;
  - **shared row and footer classes** (`styles/shared.module.css`): `.rowLink` (a link above the title's
    stretched link, `--z-raised`, 44 px target below 1024 px; the former Invoices `.companyLink` and Tasks
    `.relationLink` copies are deleted) and `.listFooter` / `.listFooterLabel` / `.listFooterFigure`
    (the totals footer recipe; Invoices' and Purchases' footers use it);
  - **`useListRowDelete`** (`client/src/hooks/useListRowDelete.ts`): the one row-delete flow of the
    object lists (Tasks, Purchases, Companies, Milestones): `request(item)` sets the item, and the list
    renders `DeleteConfirmDialog` from `deletion` (`entityType` `work_item`, `household_item`, `vendor`
    or `milestone`; the hook itself renders nothing), `confirm` runs the host's `remove`, a `409` keeps the dialog open in
    its blocked state (optional `blockedMessage`), errors are translated before they are exposed;
    `returnFocusRef` is the h1 on confirm and cancel; the host's `onDeleted` calls `list.refresh()` so
    counts and footers update. The row ⋯ is Open, Delete (no Edit entry).
- **Template extensions (#2393):** `fixedGroup` (above); `retiredParams` (former URL params of a page,
  ignored and removed); `ObjectListFilterDef.values` (allowed values; any other value is never read, so it
  reaches neither the request nor the active count, and is removed); `ObjectListFacts` (two or three).
  `chips.overflow` (#2246) and `ObjectListCheckboxFilter` (#2252) lost their last users and are deleted,
  and so are `chips.param` and `chips.ariaLabel`.
- **`StatusMenu` `nameSuffix` (#2238):** for the `action` and `button` appearances, screen-reader-only
  context after the visible label (", ‹title›, ‹company›"), so a row's "Mark paid" has a unique
  accessible name that still starts with the visible text (WCAG 2.5.3); `chip` ignores it. Tests match
  the name with `^Mark paid`, never exactly.
- **Invoices (#2238, first adopter).** `pages/InvoicesPage/` (`InvoicesPage`, `useInvoicesList`,
  `useInvoiceRows`, `InvoiceListFilters`, `InvoiceMarkPaid`, `useInvoiceCreate` extracted from the old
  page, `invoicesListUrl.ts`) over `GET /api/invoices`:
  - chips To pay · Offers · Paid · Submitted · All with counts from `chipCounts`; the chip value is the
    stored status (`pending`, `quotation`, `paid`, `claimed`; To pay sends `openOnly=true`);
  - Filters panel: Company, Invoice date, Due date, Amount (range params `date`, `dueDate` as
    `from:…,to:…`, `amount` as `min:…,max:…`), and Show only (`notYetSplit`, `withoutDocument`,
    `refundsDue`, `due`, each written as `1` only when on); the server applies every filter, so totals,
    counts and batches agree;
  - Group by None / Status / Company (client); Sort Due date, Date, Amount, Company, Invoice number; the
    To pay chip on the default sort sends no `sortBy` (earliest open due first);
  - progress payments are child rows on every chip; row Mark paid and bulk Mark paid (invoices only)
    with Undo; after a change the touched rows are re-read with `ids` (at most 100, else `refresh()`);
  - footer and Offers summary as Figure consistency › Invoices surface; `DataTable` and the paging footer
    are gone from the page.
- **Tasks (#2245, second adopter).** `pages/WorkItemsPage/` (`WorkItemsPage`, `useTasksList`,
  `useTaskRows`, `TaskListFilters`, `TaskRowCommand`, `TaskBulkActions`, `useTaskActions`,
  `tasksListUrl.ts`) over `GET /api/work-items` (`listWorkItemRows`, API Contract):
  - h1 "Tasks" with `headingCount="whileFiltered"` (count only while searching or filtering, "(n of m)"
    from `scopeTotal`); one primary "New task", and `n` opens it (`useKeyboardShortcuts`); the old
    page-level `?` / Esc handlers are gone (global); the empty state has no action;
  - chips Not started · In progress · Done (the `status` param; no starting chip);
  - Filters panel: Area, Who (Company + Household member in one fieldset), Milestone, Start date, End
    date, Cost lines (min/max) — params `areaId`, `assignedVendorId`, `assignedUserId`, `milestoneId`,
    `startDate` / `endDate` as `from:…,to:…`, `budgetLines` as `min:…,max:…` (today's serialisations; a
    legacy multi-value `areaId` still filters, the picker shows the first id and a new pick replaces it);
    the date and cost-line fields are the shared range filters;
  - Group by Time window (default, `server: true`, Late shows the `attentionTier.late` badge, Done
    collapsed) / Area / Company (No area, No company last) / Status, all others client-side; Sort Start
    date (default), End date, Title, Status, Expected cost, Created;
  - cells: Task (title, area chip via `AreaLink` or "No area", grant chips) · Dates · Who (company, else
    household member) · Expected cost (a part; "—" with screen-reader "Not set" without lines) · Waits
    for / Holds up · Status · command · ⋯; one template layout, as Invoices (the UX spec's Status-second
    order is not used);
  - row command `StatusMenu appearance="action"`: Not started → Start, In progress → Mark done (each with
    the date step); Done has none and ⋯ offers Reopen (`PATCH {status: 'in_progress'}`); on the card the
    forward command is the first ⋯ entry (without the date step, which is the table's `StatusMenu`); ⋯ also Open and Delete (`DeleteConfirmDialog`, `entityType` `work_item`).
    No Edit entry: there is no separately served edit route, so the task page is the edit surface;
  - bulk Set status (an `OverflowMenu`, `PATCH` per row via `Promise.allSettled`) and Set area (the
    shared `EntityPickerDialog`, kind `area`, no create; no "No area" in bulk);
  - after a change the touched rows are re-read with `ids` plus a `pageSize=1` count call with the
    current query: a gone row → `removeItem`; a row whose `timeWindow` changed while `hasMore` and the
    Time grouping is on (`group=time` is the only server order the window affects) → `refresh()`
    (offset paging would skip a row; only above 100 rows); else `updateItem` (a moved row
    joins its new group at its array position until the next load); then `setCounts`. Outcomes are
    announced through `announcement`;
  - column preferences keep `table.workItems.columns` through `legacyColumnKeys` (API Contract ›
    contract 18); `DataTable` and the paging footer are gone from the page.
- **Purchases (#2246, third adopter).** `pages/HouseholdItemsPage/` (`HouseholdItemsPage`,
  `usePurchasesList`, `usePurchaseRows`, `PurchaseListFilters`, `purchasesListUrl.ts`) over
  `GET /api/household-items` (`listHouseholdItemRows`, API Contract):
  - chips Planned · Ordered · Delivery scheduled · Delivered (the `status` param, one value; an old
    comma-separated value is dropped as an unknown chip); Category, Area and Company are Filters-panel
    fields, not chips;
  - Filters panel: Category (`ObjectListSelectFilter`; a legacy comma-separated value uses its first id),
    Area (`EntityPicker`, with "No area"), Company, Target delivery, Delivered on (`from:…,to:…`),
    Expected cost, Invoiced, Grants, After grants (`min:…,max:…`; URL params keep today's names
    `plannedCost` / `actualCost` and add `grants` / `afterGrants`), Cost lines (`budgetLines`);
  - Group by Status (default, `server: true`: status rank then the sort, `groupCounts` for all four;
    Delivered is `done`; headers show the status word only, no Badge) / Area / Company (client-side) /
    None; Sort Name (default), Status (rank), Category, Delivery (`actual ?? target`), Target delivery,
    Delivered on, Order date, Expected cost, Invoiced, all server-side;
  - columns: Area, Company, Delivery, Expected cost, Invoiced visible; Category, Order date, Grants,
    After grants, Cost lines hidden; "Actual cost" removed (same number as Invoiced). `legacyColumnKeys`
    keeps `table.householdItems.columns` (`plannedCost` → `expectedCost`, `vendor` → `company`, the two
    delivery keys → `delivery`, `subsidyReduction` → `grants`, `netCost` → `afterGrants`, `actualCost`,
    `name`, `status` → null);
  - footer (`.listFooter`): Expected cost · Invoiced · Paid from the response `totals` (the whole filtered
    set), named "Totals" or "Totals (filtered)"; rendered only with `totalItems > 0`; no `data-figure`
    (partial sums over purchases);
  - zero Invoiced shows `formatCurrency(0)` muted; no cost lines shows Not set.
- **Companies (#2246, fourth adopter; always grouped since #2393).** `pages/VendorsPage/` (`VendorsPage`, `useCompaniesList`,
  `useCompanyRows`, `companiesListUrl.ts`) over `GET /api/vendors`:
  - always grouped by trade (`fixedGroup`): trades A–Z by display name, "No trade" last, each heading with
    its count after the search; every company is loaded first (Fixed grouping, above);
  - no chips, no Filters panel and no Group by; Sort Name (default), Still to pay, Last on site, Date
    added, Last updated, inside each group. `tradeId` is in `retiredParams`; `group` and an old
    `sortBy=trade` are dropped as unknown; `trades=1` and `create` stay;
  - the page mounts the list only after the trades' first response (`PageLayout` with the h1 and a
    `Skeleton` meanwhile): the first fetch of a `?q=` link needs the trade names to match translated
    trades. If trades fail, the list mounts with the error above it;
  - columns per capmap MNY-134: Phone (with Call), Contact persons, Last on site, Still to pay
    (`data-figure="still-to-pay"`, `useCompanyRows.tsx`), Offers; hidden E-mail, Address, Notes, Date
    added, Last updated. No Trade column: the group heading names the trade (`legacyColumnKeys` drops a
    stored `trade`). Card facts: Still to pay, Call;
  - the company page's Trade fact links to `/companies?q=<displayed trade name>` with origin state;
  - ⋯ › Trades opens the Trades sheet (`?trades=1`, 2 clicks; `menuTriggerRef` returns focus to ⋯).
- **Milestones (#2246, fifth adopter).** `pages/MilestonesPage/` (`MilestonesPage`, `useMilestonesList`,
  `useMilestoneRows`, `milestonesListUrl.ts`) over `GET /api/milestones`, which returns every milestone
  (no paging): `fetchPage` loads all, then filters, sorts and slices into 100-row batches on the client;
  - chips Upcoming · Reached; Late · n d / Early · n d appear only as the status word
    (`milestoneDisplayStatus`, shared with the Schedule and the milestone page), not as chips;
  - Filters panel: Target date (`targetDate`, `from:…,to:…`), Waits for (`waitsFor`, `min:…,max:…`);
  - **no Group by** (AC6 wins over the earlier per-list row); Sort Target date (default), Title
    (locale-aware), Projected, Status, Waits for;
  - cells: Target, Projected (`projectedDate`), Waits for (`workItemCount`), Holds up (`holdsUp`, the
    shared "Holds up n tasks" sentence with `data-figure="holds-up"`); the page's own `?` / Esc handlers
    are gone (global), `n` opens New milestone.
- **`ReferenceList` search** (AC9; Settings › Project setup › cost categories, purchase categories, photo
  orientations): a search field appears from **8 rows** (`REFERENCE_LIST_SEARCH_MIN_ROWS`, and stays
  while a query is typed) and matches name and description through `foldSearchText`. It is local state,
  not URL state, and carries **no** `data-page-search` (three lists share the page). The h2 shows the row
  count. While searching, reorder is off (handles `aria-disabled` with "Clear the search to reorder." as
  their description, Move up / Move down `ariaDisabled`), so a filtered order is never saved; no match
  shows `EmptyState` "No ‹items› match." with Clear search; the match count is announced 500 ms after the
  last keystroke.
- **Per-list defaults** (PO ruling on #2234 as corrected by the PO on 2026-10-22, and the adopter
  stories' ACs: Invoices #2238 AC1/AC9, Tasks #2245 AC1/AC4/AC8–AC10, Purchases / Milestones /
  Companies #2246 AC1/AC2/AC5–AC6; the adopter stories' ACs win where they differ):

  | List | Group by (default) | Other Group by options | Starts collapsed | Status chips | Starting chip |
  | --- | --- | --- | --- | --- | --- |
  | Tasks (built, #2245) | Time window: Late, This week, Next 2 weeks, Later, Done; `server: true`, never disabled | None, Status, Area, Company | Done (only while another group has rows) | Not started · In progress · Done | none |
  | Purchases (built, #2246) | Status; `server: true`, never disabled | None, Area, Company (client) | Delivered (only while another group has rows) | Planned · Ordered · Delivery scheduled · Delivered | none |
  | Invoices (built, #2238) | None | Status, Company | — | To pay · Offers · Paid · Submitted, plus All; URL values are the stored statuses `pending` · `quotation` · `paid` · `claimed` (`all`) | To pay (earliest open due first, overdue first, as MNY-055); Sort: Due date, Date, Amount, Company, Invoice number (no status sort: Group by Status) |
  | Milestones (built, #2246) | None — no Group by at all (AC6) | none | — | Upcoming · Reached | none |
  | Companies (built, #2246; #2393) | Trade, always (`fixedGroup`: A–Z, No trade last) | none — no Group by control | — | none | none |

  "Starts collapsed" is the group option's `done` flag: such a group starts open when it is the only
  non-empty group (e.g. the Done chip pressed). Only Invoices has a starting chip, so "Searching all"
  appears nowhere else. Chip words are glossary status words, used verbatim. Every list header has one
  primary ("New ‹object›") plus ⋯; Companies' Trades lives in ⋯ › Trades (`?trades=1`, 2 clicks; #2246
  AC5, capmap PLT-098 to PLT-100).

#### Cost lines (#2235, EPIC-21)

One set of components renders and edits cost lines (`work_item_budgets` / `household_item_budgets` rows,
optionally linked to one offer or invoice through `invoice_budget_lines`) on every host. They replace the
retired `budget/BudgetSection`, `BudgetLineCard`, `BudgetLineForm`, `EditBudgetLineModal`, `InvoiceGroup`,
`InvoiceLinkModal`, `InvoiceDetailPage/InvoiceBudgetLinesSection`, `autoItemize/AutoItemizeLineCard`,
`AutoItemizeLineList`, `BudgetLinePickerModal`, `MergingLineCard` and the hooks `useBudgetSection` /
`useBudgetLinePicker`, all deleted. No other cost-line list, form or multi-line editor exists, and nothing
under `CostLineTable/` or `CostLineForm/` imports `DataTable.tsx` or its parts (only
`DataTable/dataTableTestId.ts`, as in Object list).

- **Parts.** `client/src/components/CostLineTable/` (barrel `index.ts`): `CostLinesSection` (the host
  section and every flow), `CostLineTable` (the read-only list), `CostLineStateChip`, `NetAmountTip`, the
  pure `costLineState.ts` / `costLineRows.ts` / `costLineDocumentKind.ts`, and the hooks
  `useInvoiceCostLines` (a document host's lines, `remainingAmount`, funding sources) and
  `useCostLineMutations`. `client/src/components/CostLineForm/`: `CostLineForm` (single line),
  `LinkInvoiceForm` (row ⋯ Link to offer or invoice), `CostLineGridDialog` + `CostLineGrid` /
  `CostLineGridRow` (many lines), `PastePreviewDialog`, `AutoItemizeLines` (the
  grid as used by both Split with AI pages), and the pure `costLineValues.ts`, `costLineGridModel.ts`,
  `pasteRows.ts` and `gridKeyboard.ts`. Belongs to and Assign all to are `EntityPicker kind="taskOrPurchase"`,
  the company field `kind="company"` (#2236 retired `CostLineTargetPicker` and `CostLineCompanyPicker`).
- **Header.** `RelatedListHeader` (#2236): "Cost lines (n)" with Add cost line and Add lines (grid).
- **Hosts.** `CostLinesSection` takes `host: CostLineHost`: `{ kind: 'work_item' | 'household_item', id,
  label }` (an **item host**; the page passes its own `lines` and reloads them in `onChanged`, because it
  keeps them for its cost overview) or `{ kind: 'invoice', id, label, status, amount, vendorId }` (a
  **document host**, an offer when `status` is `quotation`; the section loads its own lines through
  `useInvoiceCostLines` and calls `onChanged` after reloading). Hosts today: the task page, the purchase
  page and the invoice page, where the section sits on the page directly until the detail template (P4.7,
  P5.4, P5.5) puts it on the Cost tab. P5.7's area Cost section must use `CostLineTable mode="item"`.
- **Derived state (no API field).** A line links to at most one offer or invoice, so its state comes from
  the link status alone (`deriveCostLineState`, tuple `COST_LINE_STATES`): no link → Estimate,
  `quotation` → Offered, `pending` → Invoiced, `paid` → Paid, `claimed` → Submitted. It never depends on
  the line's Basis (`confidence`). `CostLineStateChip` colours it through
  `useStatusBadgeVariants().costLine` (the invoice chip colours, so an Offered line looks like its offer)
  and adds the Basis and margin as muted text on an Estimate. The chip is a status word, never a
  `data-figure`.
- **Amount rule (gross shown, net in the tip).** Every amount in the list is gross. An unlinked line shows
  its planned gross (`costLineGross` = `effectivePlannedAmount` rounded to cents: a net line gets
  `VAT_RATE` added). A linked line shows its **itemized amount at face value** (ADR-039 §2). When a linked
  line's planned gross differs from it by at least 0.01, the row shows the muted fact "Estimate ‹planned
  gross›" and leaves out quantity × unit price. Net (`costLineNet`: the stored amount of a line entered net,
  otherwise gross ÷ (1 + rate)) and the rate are in `NetAmountTip`, a real button (hover, focus and tap
  open it, Escape closes it; `Tooltip` gained `toggleOnClick` and `align` for it).
- **`CostLineTable`.** `mode="item"`: groups Estimates first, then one group per offer or invoice (by
  date, then number) with company and group total; columns Status · Description · Quantity × unit price ·
  Gross · ⋯. `mode="document"`: one group in server order, plus Entered as and Belongs to (the task or
  purchase, or "Not assigned" for an orphan line), and a footer: the remaining amount (`remainingState`)
  reads "Not yet split · ‹amount›" from 1.00 up with a Split button (opens the grid in split mode), or
  "Lines are ‹amount› over" from −0.01 down. Table and cards are both mounted and switched by the list's own
  width, so row test ids go through `dataTableTestId`; `focusVisibleSplit` picks the visible Split copy for
  focus return.
- **Row actions** (row ⋯). Unlinked: Edit, Duplicate, Link to offer or invoice (item hosts), Delete.
  Linked: Assign (orphan lines on a document host), Edit, Duplicate, Remove from offer / Remove from invoice
  (document host, by document kind: `costLineRemoveFromDocument` union key set) or Unlink (item host).
  Unlink and Remove apply at once with an Undo toast (#2236): both call
  `DELETE /api/invoices/:invoiceId/budget-lines/:id`, which returns `{ undo }`, and Undo restores the link
  and reloads. Delete keeps its `ConfirmDialog` (with the `409` blocked state). Focus after Unlink, Remove,
  Delete and Undo follows `useRelatedListFocus` (Entity picker and related lists, below); the section's
  `role="status"` announces only saves, and the toast announces Unlink and Remove. One dialog is open at a
  time, and focus returns to the ⋯ that opened it.
- **`CostLineForm`** is an `ObjectForm` (Dialog routes, above) for create, edit and assign; the grid is
  the many-lines path. Pricing (unit price × quantity or a direct amount) and Entered as (Net is the
  default) drive which amount fields show, through ObjectForm's `visibleWhen(values)`; the radio groups are
  `custom` fields with `group: true` (a `fieldset` with a `legend`), and their render context carries
  `values`. Edit payloads send only dirty fields; the amount fields go together when any of them changed,
  and a linked line sends `itemizedAmount = gross` and never `confidence`. Basis is a select on an
  Estimate and read-only text ("Offer" or "Invoice") once linked. A new line on a document host is saved
  through `POST /api/budget-lines/batch` with one entry (`confidence` `quote` on an offer, `invoice`
  otherwise); "use an existing cost line" links it through `POST /api/invoices/:invoiceId/budget-lines`.
- **`CostLineGridDialog`** ("Add lines (grid)", and Split from Not yet split): `Modal` from 768 px,
  full-screen `Sheet` below, footer Cancel then the one Save, with the status line ("n lines, m rows need
  attention"). An "Entered as for all" control sets Net or Gross on every row. Rows keep raw text; exactly one blank row trails the last one. Optional columns per host
  (`CostLineGridOptions`): Belongs to with "Assign all to" (document hosts; required unless Assign all
  to is set), category, funding source, Include and selection (Split with AI). Removing an unsaved row
  is immediate with a client-side Undo toast; a dirty Cancel or Escape asks to discard.
- **Grid keyboard** (`gridKeyIntent`, pure). Enter / Shift+Enter move down / up in the column; ↑ / ↓ only
  in single-line inputs; ← / → stay with the caret; pickers and selects keep their native keys;
  Ctrl/⌘+D duplicates the row; Ctrl/⌘+Backspace removes an empty row; Ctrl/⌘+S and Ctrl/⌘+Enter save;
  Escape (outside an open picker) runs the discard guard.
- **Paste** (`pasteRows.ts`, pure). A paste with a tab or line break is a table: one leading header row
  and empty rows are dropped, at most 200 rows (`MAX_PASTE_ROWS`; a longer paste is refused with "Paste at most 200 rows at a time."). Columns map by
  position (4 columns: Description, Quantity, Unit, Unit price; 2: Description, Amount); another count,
  or a cell that needs a decision, opens `PastePreviewDialog` to map columns first. Numbers parse with the
  resolved locale (`de` `1.234,56`, `en` `1,234.56`; with both separators the last one is the decimal
  point). A number that reads differently under the other convention (e.g. `1.234`) is accepted by the
  locale rule and flagged "Check this number: it can be read two ways." on that cell. Pasted rows replace a blank start row or go
  after it. A blank Quantity is a line without unit pricing (`quantity`/`unit`/`unitPrice` null,
  `plannedAmount` = the price cell).
- **Batch save.** Save validates every row (`validateGridRows`); an invalid grid shows all errors and
  focuses the first invalid cell, with no request. A valid grid sends **one**
  `POST /api/budget-lines/batch` (`buildBatch`): `invoiceId` on a document host, a `create` entry per row
  (target = the row's Belongs to, else Assign all to, else the item host; funding source = the row's or
  the discretionary source; `confidence` from the document status), or a `link` entry for a row that uses
  an existing cost line (`itemizedAmount` = its gross). A row without a resolvable target never reaches
  `buildBatch` (validation requires one); if it does, `buildBatch` throws rather than dropping the row. The server links created lines at their gross, all
  or nothing (API Contract › `POST /api/budget-lines/batch`). On failure `mapServerErrors` places
  `/lines/<i>/<field>` and `details.index` errors on their rows with our own text, and a `FormError`
  banner speaks for anything it cannot place; the rows stay.
- **Document preview.** With Paperless configured and reachable and at least one linked document, the
  dialog previews the most recently linked one through `AutoItemizePdfPreview`, beside the grid from
  1024 px and in a side `Sheet` below. Hosts pass nothing (`useDocumentLinks` +
  `getSharedPaperlessStatus`).
- **Split with AI.** `AutoItemizePage` and `PaperlessInvoiceReviewPage` render `AutoItemizeLines`: the same
  `CostLineGrid` with Include, merge selection, category, funding source and Belongs to, the Merge bar
  and the total with its variance. Their save paths are unchanged (`useAutoItemizeLines`).

#### Entity picker and related lists (#2236, EPIC-21)

One picker selects every entity, and one list renders simple one-line relations. Both sit on existing
primitives (`SearchPicker`, `OverflowMenu`, the Undo toast); neither is a parallel implementation.

- **`SearchPicker` stays the primitive.** Filters and non-entity choices use it directly (`EntityFilter`,
  `DiaryFilters`, `HistoryObjectFilter`, `MassMoveModal`'s funding source, `LinkInvoiceForm`'s offer or
  invoice). It keeps roving focus on `role="option"`
  buttons (no `role="combobox"`, no `aria-activedescendant`, no result-count live region; changing input
  roles would break every `getByRole('textbox')` query). #2236 added four optional props, all additive:
  `groupBy(item) → { id, label }` (results render in `role="group"` blocks with a heading, in order of
  first appearance), `renderOptionLabel(item)` (replaces an option's visible title, e.g. an area path),
  `getOptionAriaLabel(item)` (for titles that do not read well, e.g. the path as "Ground floor, Kitchen")
  and `getSelectedSuffix(item | null)` (muted text after the selected title). The input, the selection
  chip and the clear button's hit area are `--touch-target-min` (44 px) everywhere. `getStatusBorderColor`
  is gone: its only consumer was `WorkItemPicker`, and its inline colour style broke the token rule. A
  task option shows its status as a word (`trailing`), never a colour.
  **When the results list opens (#2248).** Only on user intent: a click or tap on the input, typing,
  ArrowDown, or keyboard arrival by Tab / Shift+Tab. Programmatic focus never opens it. That covers a
  dialog's initial focus, focus restore, `autoFocus` and any `.focus()` call, so a picker that is a
  dialog's first field cannot cover the dialog footer. Each mounted picker has a capture-phase `keydown`
  listener on `window` that marks a Tab until the end of that task (`setTimeout(0)`). A focus event in
  the same task counts as keyboard arrival, which includes a focus trap moving focus on Tab. The
  listener and timer are removed on unmount. One listener per picker is fine at this scale. If a page
  ever mounts many pickers at once, move it into one module-level listener.
- **`EntityPicker` (`components/EntityPicker/`).** `kind` is one of `ENTITY_PICKER_KINDS`:

  | Kind             | Options from                                                                                                         | Option rows                                       |
  | ---------------- | -------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------- |
  | `company`        | `searchCompanies` (server)                                                                                            | name, trade                                       |
  | `who`            | companies (server), then the host's `users` filtered on the client (deactivated users left out)                     | two groups, Companies then Household members      |
  | `area`           | `GET /api/search?types=area` from 2 characters; shorter queries filter the host's `areas` (whole tree when empty)   | area path (`AreaBreadcrumb`), path as aria-label  |
  | `orientation`    | `fetchOrientations({ search })` (server)                                                                              | name, description                                 |
  | `trade`          | `fetchTrades` once, filtered on the client                                                                            | translated name                                   |
  | `category`       | `fetchHouseholdItemCategories` once, filtered on the client                                                           | translated name                                   |
  | `costCategory`   | `fetchBudgetCategories` once, filtered on the client (#2395); never a create row                                      | translated name                                   |
  | `task`           | `listWorkItems({ q, pageSize: 15 })`                                                                                  | title, area path, status word                     |
  | `taskOrPurchase` | `GET /api/search?types=work_item,household_item` from 2 characters                                                    | title, "Task" / "Purchase" · area path            |
  | `document`       | `listPaperlessDocuments` (server); documents already linked are not listed                                            | title, correspondent · date                       |
  | `milestone`      | `listMilestones` once (`loadMilestoneOptions`), filtered on the client (`filterOptionsByLabel`; #2248)                | title, target date                                |
  | `grant`          | `fetchSubsidyPrograms` once (`loadGrantOptions`), filtered on the client (`filterOptionsByLabel`; #2248)             | name                                              |
  | `taskOrMilestone` | tasks searched on the server, milestones from `loadMilestoneOptions` once, filtered on the client (`searchTaskOrMilestoneOptions`; #2249). Values are `predecessorValue`s (`work_item:<id>` / `milestone:<id>`) | title, kind word ("Task" / "Milestone")           |

  `category` means **purchase** categories; `costCategory` means the **cost** categories of Settings ›
  Project setup, which are created only there (PLT-105), so it is not in `ENTITY_CREATE_KINDS`.

  Trades and both category kinds filter on the client because their built-in rows are shown translated: a server
  `LIKE` cannot match the German name of a built-in trade. Matching folds case and accents
  (`foldSearchText`) and checks both the translated and the stored name. `excludeIds`, `noneLabel` (the
  special option with value `''`, e.g. "No area") and `specialOptions` work for every kind.
- **Who encoding.** A Who value is one string: `company:<vendorId>`, `member:<userId>` or `''`
  (`encodeWho` / `decodeWho` / `whoKindOf`). The selected title carries the muted kind ("Company" /
  "Household member") through `getSelectedSuffix`. Hosts decode before they write the API's
  `assignedVendorId` / `assignedUserId` pair; the API is unchanged.
- **Create modes** (`create`). `'auto'` (default) adds the "New ‹kind› ‹text›" row: company and who
  through `CompanyCreateProvider`, area, orientation, trade and category through `TagCreateProvider`
  (`request(kind, returnFocus, name)`, the typed text pre-fills Name); `costCategory` and the task kinds have none. `'off'`
  hides it. A function `(query) → Promise<EntityOption | null>` replaces the provider (an ObjectForm child
  step resolves `null` after opening the child), and an object `{ getLabel, onCreate, show?,
  showWhenEmpty? }` is a host-defined row (the Paperless review page's "New company ‹extracted name›").
  A host inside a `Modal` passes `dismissible={!creating}` from `onCreatingChange`, so dialogs never stack
  under the create form.
- **`EntityPickerDialog`.** An `EntityPicker` in pick mode inside a `Modal` (from 768 px) or a bottom
  `Sheet`; a pick (or a create) calls `onPick` and closes. It replaces the capture screen's company dialog
  and the TagChips "Other…" dialogs.
- **Retired.** `AreaPicker`, `AssignmentPicker`, `OrientationPicker`, `TradePicker`, `WorkItemPicker`,
  `CostLineForm/CostLineCompanyPicker`, `CostLineForm/CostLineTargetPicker`,
  `diary/CaptureScreen/CompanyPickerDialog`, `photos/TagChips/TagPickerDialog` and (#2241)
  `invoices/InvoicePaperlessPickerModal` (replaced by `kind="document"`) are deleted, and every consumer
  uses `EntityPicker`; `retiredPickers.test.ts` guards them. The hand-built company `SearchPicker`s of the
  purchase form, purchase edit page (itself deleted in #2249), signature capture and the Paperless review page moved too, as did
  those of the invoice create and edit modals, which #2241 then replaced with the invoice `ObjectForm`
  (`InvoiceCreateProvider`, `InvoiceEditDialog`). Not
  moved here (their page stories rebuild them): `MilestoneDetailPage`'s two link pickers (P5.6). #2249 (P5.5)
  replaced the purchase page's predecessor `SearchPicker` with `kind="taskOrMilestone"`. #2248 (P5.4) replaced the task page's milestone selects
  with `kind="milestone"` and **deleted `DependencySentenceBuilder`** (the directory, its display and
  `dependencyVerbs`): the New task form's "Waits for" is `EntityMultiPicker kind="task"`, and the task
  page edits dependencies in one dialog (Task page, below).
- **`RelatedList` (`components/RelatedList/`).** The one list of simple one-line relations: dependencies,
  milestones, offers and invoices, payments, contact persons, covered items.
  - **Anatomy.** `RelatedListHeader`: the h2 (or h3) "‹Title› (n)" (the count is left out while loading or
    after a load error) and one secondary action, `kind: 'button'` (`onActivate(opener)`) or
    `kind: 'picker'` (`renderPicker({ close })` renders inline under the header; Escape closes it and
    focus returns to the opener). A disabled action is `aria-disabled` with its reason as the
    description. The empty state repeats the action. Rows: an optional `leading` node (#2251, rendered
    `aria-hidden` before the title, e.g. an area colour dot), one stretched title link (`NavAnchor` with the
    host's origin state, user text; a row whose title is a translated fallback, such as "Unnamed app" on
    Connected apps, sets `titleIsUserText: false` (default `true`, #2422), so it carries no `lang` and no
    `.userText`), status `Badge`s from `useStatusBadgeVariants`, a muted facts line,
    a right-aligned amount (the host adds `data-figure` when it is a registry figure), an Edit icon only
    when the relation has attributes (`onEdit`), and a row ⋯ with the host's `menuItems` then Remove.
    **Copy props (#2252):** `removeLabel` replaces the Remove item's label (default `common`
    `relatedList.remove`; the Documents page passes "Unlink") and `removedMessage(row)` replaces the Undo
    toast text (default `relatedList.removed`). Behaviour, focus and Undo are unchanged.
    Over `collapsedLimit` rows (default 10) the rest sits behind "Show all (n)", which focuses the first
    revealed row.
  - **Remove with Undo.** Remove applies at once: the host's `onRemove(row)` calls the relation DELETE,
    reloads its rows and resolves with the server's `UndoToken`; the list shows the Undo toast, and Undo
    posts the token (`POST /api/undo/:token`) and calls `onRestored`. There is no `ConfirmDialog` for a
    relation. A failed remove shows a `FormError`.
  - **No second status.** RelatedList renders no `role="status"`; the toast region is the one
    announcement.
  - **Focus** (`useRelatedListFocus`, shared with `CostLinesSection`). After Remove: the next row's ⋯, else
    the previous row's, else the action or the empty state's button, else the heading. After Undo: the
    restored row's ⋯, only while focus is inside the list or on the body. Focus never drops to the body.
  - **Adoption.** This story builds RelatedList and makes every relation DELETE return `{ undo }` (API
    Contract › contract 11 › Relation delete snapshots). The page stories adopt it on their object pages:
    P4.7 (invoice payments), P4.10 (grant covered items), P4.12 (company contact persons, replacing
    `VendorContacts`), P5.4 (task dependencies and milestones, retiring `DependencySentenceBuilder`; done
    in #2248), P5.5 (purchase dependencies) and P5.6 (milestone links). The Area page (#2251) uses it
    read-only for Companies here and Rooms / Sub-areas (no action, no row ⋯). Until then those pages keep their
    current relation UI and ignore the new `{ undo }` body.
  - **`CostLinesSection` exception.** Cost lines are a money table, so `CostLinesSection` does not render
    `RelatedList`; it uses `RelatedListHeader` and `useRelatedListFocus` and the same Remove-with-Undo rule
    (Cost lines, above).

#### Schedule page (#2247, EPIC-21)

Tasks › Schedule (`/schedule/gantt`, `pages/TimelinePage/`) and Tasks › Calendar (`/schedule/calendar`).
Source of truth: `TimelinePage.tsx`, `useScheduleView.ts`, `ScheduleItemPanel.tsx`, `ScheduleToolbar.tsx`,
`scheduleRelations.ts`, `components/GanttChart/`, `components/Modal/SidePanel.tsx`,
`components/ReschedulePanel/`, `lib/scheduleView.ts`, `lib/scheduleViewKeys.ts`.

- **`SidePanel` lives in `components/Modal/`** (`SidePanel.tsx`, exported with `SIDE_PANEL_DOCKED_QUERY`
  from `components/Modal/index.ts`), the dialog family's home, so it is not a counted shared component and
  its `Sheet` dialogs are not hand-rolled (`handRolledDialogs` unchanged). At `(min-width: 1440px)` it is a
  non-modal `<aside aria-labelledby>` beside the chart (`--side-panel-width`, no backdrop, no focus trap;
  Escape and Close dismiss it and return focus to `returnFocusRef`, else the page heading). Below that it
  renders a `Sheet`: `variant="side"` from 768 px (`--side-sheet-width`), `variant="bottom"` below. The
  heading takes focus on open and whenever `focusKey` changes (a new subject in an open panel). The
  1440 px breakpoint is the exported constant only: CSS custom properties cannot be used in `@media`, so
  there is no breakpoint token (spec D5).
- **View state: URL first, then the `schedule.view` preference, then the default** (`useScheduleView`).
  URL params `zoom` (`day`/`week`/`month`, default `month`), `show` (comma list of the keys that are on, in
  `SCHEDULE_SHOW_KEYS` order: `tasks`, `milestones`, `purchases`, `arrows`, `critical`, `done`; absent =
  default, all on except `done`), `group` (`area`; absent = time) and `areaId` (the name Tasks, Purchases
  and Diary use). Every change writes the param with `replace` (keeping `location.state`; a default value
  deletes the param) and upserts the JSON preference `schedule.view`, which also holds `legendOpen` and
  `phoneView`. A legacy `?filter=` (`work-items,milestones,household-items`) becomes `show` once and is
  removed with `replace`; an `areaId` unknown once the areas have loaded is dropped the same way. At least
  one of the three kind toggles stays on. The Calendar uses the same hook and reads only the kind toggles.
  Pure tuples are in `lib/scheduleViewKeys.ts` (no React imports).
- **Scroll anchor, never reset (AC6).** First positioning runs once per mount (ref guard): today at 25 %
  of the viewport width, the first current row (in progress or late, else the next not-started task) in
  the top third. After data, toggle or width changes the position is restored from a **date anchor**
  (`GanttScrollAnchor`: left-edge date, top row key, offset into it; `ganttScroll.ts`), never from pixels;
  a zoom change anchors on the centre date. `filterTimeline` keeps the server's `dateRange`, so toggles
  never shift the range. Before "Open task" the anchor is stored in `sessionStorage` under
  `schedule.scroll:<location.key>` (read and written in `try/catch`), so Back restores it (WRK-109).
- **Data.** `useTimeline` is stale-while-revalidate: the skeleton shows on the first load only, a refetch
  keeps `data`, and it returns `failure: FetchFailure | null` (translated at render) instead of taking
  `t`. A failure while data exists shows a refresh banner above the chart.
- **Keyboard and AT.** The row labels are the keyboard model: each sidebar row is a `<button>` in a
  `role="listitem"`, ArrowUp/ArrowDown move between rows and group headers, Enter/Space opens the panel,
  focus highlights the row's links like hover. Bars, diamonds and delivery markers sit in the
  `aria-hidden` SVG and are pointer targets with `tabIndex={-1}`; the chart container is `role="group"`
  with a translated label. Ctrl + wheel and Ctrl + = / Ctrl + − change the column width; the handler
  ignores events inside `[role="dialog"]` or the docked panel. On the Schedule a tap opens the panel; the
  Calendar keeps tap = tooltip, second tap = open.
- **Side panel content** (`ScheduleItemPanel`): When, Who (company `Call` from `assignedVendor.phone`),
  the status control, "Holds up n tasks" (the timeline's `holdsUp`), the Waits for / Holds up lists from
  `scheduleRelations.ts` (relation sentences through union key sets over the shared `DEPENDENCY_TYPES`),
  Reschedule… and Open task. A late task (`status !== 'completed'` and `scheduleSignalOf(item) !== null`,
  i.e. Late · n d or Held up) gets the hatch, the danger outline, the planned ghost and the Tasks list's
  chip; a late purchase reads Late · n d from `purchaseLateDays` (`lib/scheduleDates.ts`).
- **`ReschedulePanel`** (`components/ReschedulePanel/`, a counted shared component; required props
  `timeline` and `onUndone`) previews through `POST /api/schedule` with one override
  (`useReschedulePreview`, contract 3), saves with `PATCH /api/work-items/:id` `{ durationDays, endDate }`
  (which runs `autoReschedule`) and offers Undo as a client re-PATCH of the previous stored values through
  `showUndoToast`. Its Save/Cancel row is `position: sticky` inside the panel (`StickyActionBar` would cover
  the chart). The task page's Timing tab hosts it too (#2248), loading the timeline itself (a local
  `useOpenTimeline` in `TaskTimingPanel.tsx`; the Schedule's `useTimeline` is unchanged).
- **Create pre-fill.** The Schedule has no Add menu; the global New menu creates objects. The chart view
  registers the Monday of the visible week and `areaId`, the phone agenda the current week, through the
  small `SchedulePrefill` child that is mounted only in those views. A page-level `useCreateContext` would
  run its effect after `CalendarView`'s and clear the Calendar's date.
- **Phone.** Below 768 px the Schedule toggles "Agenda | Chart" (`phoneView`); the agenda is
  `components/GanttChart/ScheduleAgenda.tsx` (a helper inside a PascalCase directory, not a counted
  component), not `ObjectList`, because a task spanning weeks appears once per week it covers. The Done
  toggle applies to the agenda too.
- **⋯ › Subscribe in calendar app** is an in-app `NavAnchor` to Settings › Profile `#calendar-sync`
  (`CALENDAR_SYNC_ANCHOR`), not a dialog: `DavAccessCard` opens its own `ConfirmDialog`s, which would
  stack inside a Modal.

#### Task page (#2248, EPIC-21)

Tasks › Task page (`/project/work-items/:id`, `pages/WorkItemDetailPage/`) is the fifth adopter of the
Detail template. Source of truth: `WorkItemDetailPage.tsx`, `useTaskRecord.ts`, `useTaskSummaryFacts.tsx`,
`TaskOverviewPanel.tsx`, `TaskTimingPanel.tsx`, `TaskCostPanel.tsx`, `taskAnchors.ts`, `dialogFocus.ts`, `objectForms/dependencyForm.tsx`,
`objectForms/milestoneLinkForm.tsx`, `objectForms/noteForm.tsx`, `objectForms/checklistItemForm.tsx`.

- **One source for the strip.** `useTaskRecord` (a one-line wrapper over the shared `useObjectRecord`,
  #2249) loads `GET /api/work-items/:id`, which returns
  `WorkItemPageDetail` (API Contract › Work Item Response Shapes): `expectedCost`, `grants`, `waitsFor`
  and `holdsUp` come from the helper the Tasks list rows use, so the client never derives them. The hook
  returns `failure: FetchFailure` and `notFound` and takes no `t`. Loading shows `Skeleton` under the h1
  "Task"; 404 shows "Task not found" with Back to Tasks; other errors an alert card with Back and Retry.
- **Header.** Status slot: `StatusMenu` chip (`taskTransitions`). Primary: the forward move
  (`forwardActionTo`; Start / Mark done with the date step and Undo), then **Log for this task**
  (`useLogPrimary`) once done. ⋯: Delete (`DeleteConfirmDialog`, `entityType` `work_item`; on success a
  replace navigation to the Tasks list and `focusPageHeadingWhenReady()`, no toast).
- **Strip** (≤ 7 facts, in order): When (shown dates via `barDates`, plus the schedule-signal Badge, so
  the Late chip lives here) · Where (area link to the Area page, `routeUrl('area', { id })`, as `AreaLink`,
  #2251; without an area a `tab` fact that opens the Who and where card) · Who
  (`tab` fact to the same card; a company with a phone gets the Call button as `trailing`) · Expected
  cost (grant names as a remark) · Waits for (first title + "+n more", as the Tasks list cell) · Holds up
  ("n tasks", `figureKind: 'holds-up'` when not null) · Documents (when `useDocumentsPanel().fact`).
- **Tabs** `overview` · `timing` · `cost` · `diary` · `history`. Overview: `SectionCard`s Details (title +
  description), Who and where (Who first, then Area), Checklist and Notes (shown once they have content,
  else offered by an "Add ▾" menu). Timing: Dates and Constraints cards (explicit Save; blur-autosave is
  retired), the Reschedule section (`ReschedulePanel`), then `RelatedList`s Waits for, **Waiting for this
  task** (direct successors; not "Holds up", so no second, smaller count sits under the strip's
  transitive figure), Milestones (one list, relation named as text) and Purchases waiting for this task.
  Cost: `CostLinesSection` fed with `task.budgets`, then the shared `GrantLinksList` (a Grants
  `RelatedList`, picker `kind="grant"`, Remove with Undo; `testId="task-grants"`). Site diary: the shared
  `useObjectDiary` + `ObjectDiaryPanel` (`testIdPrefix="task-diary"`; the company's entries within the
  shown dates; a collapsed block of photo-tagged entries in the area). History: `ObjectHistorySection entityType="work_item"` under a muted
  created / last-updated line (no task-created event exists).
- **Dialogs, not inline editors.** Dependency add and edit share one ObjectForm (`dependencyForm`: Add =
  task, Type, Lag; Edit = Type, Lag); Type options are the Schedule's relation sentences
  (`I18N_UNION_KEYS.scheduleWaitsForRelation` / `scheduleHoldsUpRelation`), Lag is an integer bounded by
  `SCHEDULE_DURATION_DAYS_MAX`. Link milestone (`milestoneLinkForm`: Relation + `kind="milestone"`),
  note add/edit and checklist rename are ObjectForms too. Checklist reorder is ⋯ › Move up / Move down.
  Note and checklist deletes keep `ConfirmDialog` (those DELETEs return 204 without a snapshot);
  relation removes use RelatedList's Undo. `restoreFocusAfterDialog` (`dialogFocus.ts`) moves focus to
  the list's Add button, else the h1, when the dialog's opener unmounted (an empty state that vanished).
- **Deep links** (`TASK_TIMING_INTENTS`): `#reschedule`, the legacy `#constraints` and `?depError=` are
  read **once** into page state, then one `navigate({ pathname, search: tab=timing without depError,
  hash: '' }, { replace: true, state: location.state })` cleans the URL (`useObjectTabs.select` cannot,
  because `setSearchParams` drops the hash). `reschedule` opens the Reschedule section, `constraints`
  starts the Constraints card's edit. The route map's `?depError=` query map is `interim: 'page'`
  (Route Map). `?costLineFailed=1` (#2254, New task with a failed Planned cost line) is read the same
  way and removed in the same replace (`tab=timing` is set only for an intent or `depError`; the form
  already put `tab=cost` in the URL when the cost line alone failed); its dismissible `FormError` banner
  sits between the strip and the tabs, so it shows on every tab.
- **Create context.** The page registers `{ areaId, companyId }`; "Log for this task" builds its link
  with `useCreateEntryLink('diaryEntry')`, and the capture screen pre-selects the company on a daily log
  (Create targets table above). Diary entries have no task field.
- **Shortcuts** (`useKeyboardShortcuts`): `e` (Details edit), `Delete` / `Backspace` (delete), translated
  descriptions. `?` is the shell's (one overlay, #2253); the page renders no help dialog.
- **New task form** (`objectForms/taskForm.tsx`): "Waits for" is `EntityMultiPicker kind="task"` and
  creates finish-to-start dependencies with lag 0 after the task; a dependency failure redirects to the
  task page with `?tab=timing&depError=`. Planned cost creates the first cost line (#2254, Dialog
  routes › One schema per object). The Details, Who and where, Dates and Constraints cards render the
  same schema's fields through `ObjectFormFields`.
- **Pattern baseline.** The page directory adds no counted primary, search input or destination (facts
  are built with `facts.push`, rows with `.map`): `WorkItemDetailPage` measures `{0, 6, 1}` (from
  `{3, 10, 1}`) and `sharedComponents` 102 (DependencySentenceBuilder removed).

#### Shared object-page building blocks (#2249)

Extracted from the task page when the purchase page became the second adopter, so the two pages share
one implementation each. None is a counted shared component (each is a hook, a helper inside a
PascalCase directory, a `styles/` module or a `lib/` file).

| Block | Where | What it owns |
| --- | --- | --- |
| `useObjectRecord<T>(id, fetch)` | `hooks/useObjectRecord.ts` | Load-by-id state for a detail page: `record`, `notFound`, `failure: FetchFailure` (no `t`), `refresh`, Retry clears the failure. `useTaskRecord` wraps it with `getWorkItem`. |
| `useObjectDiary(input, revision)` | `hooks/useObjectDiary.ts` | The object's site diary: input `{ subjectKey, vendorId, areaId, dates }` (`dates` = `{ dateFrom, dateTo }` or null); scope `'company' \| 'subject' \| 'none'`; the second, photo-tagged area block; tab `count`. |
| `ObjectDiaryPanel` | `components/FeedRow/ObjectDiaryPanel.tsx` | The Site diary tab body; parameterized by `testIdPrefix` and labels (`task-diary`, `purchase-diary`). |
| `GrantLinksList` | `components/RelatedList/GrantLinksList.tsx` | Grants covering an object: `load` / `link` / `unlink` callbacks, Remove with Undo, labels, origin state. |
| `useCardDraft` | `components/SectionCard/useCardDraft.ts` | A `SectionCard`'s edit draft, field errors and save (only changed fields), generic over the field keys. Consumers: Task page, Purchase page, Company page (`pages/VendorDetailPage/CompanyDetailCards.tsx`), funding source Details card, grant Details card (#2255). |
| `objectPage.module.css` | `styles/objectPage.module.css` | `panel`, `errorCard`, `errorActions`, `compactButton`, `remark`, `details`, `muted`, `fields`, `historyLine`, `userTextBlock`, `pageEndClearance` (bottom padding for the last panel section while the shell bar is shown), and the inline error banner `depError` / `depErrorMessage` / `dismiss` (`dismiss` composes `compactButton`, so it keeps the touch-target minimum below 1024px). Page modules `composes:` from it and keep their class names. The task, purchase and milestone page modules compose only from this module and `shared.module.css`, never from another page's module, so the composes graph stays acyclic. |
| `actionError(err, tErrors, fallback)` | `lib/actionError.ts` | The message of a failed page action (was `taskActionError.ts`). |
| EntityPicker kind `taskOrMilestone` | `components/EntityPicker/` | Tasks and milestones in one list, each option carrying its kind word; values are `predecessorValue`s (`'work_item:<id>'` / `'milestone:<id>'`). |
| `SummaryFact.emptyText` | `components/SummaryStrip/SummaryStrip.tsx` | The screen-reader text of an empty fact (default `summaryStrip.notSet`), e.g. "None yet". |
| `purchaseDeliveryOf` | `lib/scheduleDates.ts` | The one definition of a purchase's shown delivery date (actual once Delivered, else target); used by the Purchases list and the purchase strip. `purchaseLateDays` takes a narrow `Pick`. |

#### Purchase page (#2249, EPIC-21)

Purchases › Purchase page (`/project/household-items/:id`, `pages/HouseholdItemDetailPage/`) is the sixth
adopter of the Detail template. Source of truth: `HouseholdItemDetailPage.tsx`, `usePurchaseSummaryFacts.tsx`,
`PurchaseOverviewPanel.tsx`, `PurchaseTimingPanel.tsx`, `PurchaseDeliveryCard.tsx`, `PurchaseWaitsForList.tsx`,
`PurchaseCostPanel.tsx`, `purchaseDates.ts`.

- **One source for the strip.** `useObjectRecord(id, getHouseholdItem)` loads `GET /api/household-items/:id`,
  which returns `HouseholdItemPageDetail` (API Contract › Household Item response shapes): `expectedCost`
  from `loadPurchaseMoney` (the Purchases list's helper), Invoiced = `budgetSummary.totalActual` (the
  list's column), `grants`, `waitsFor`, `categoryEntry` and the company phone. The client derives none of
  them. Loading shows `Skeleton` under the h1 "Purchase"; 404 "Purchase not found" with Back to
  Purchases; other errors an alert card with Back and Retry.
- **Header.** `StatusMenu` chip (`purchaseTransitions`, testId `purchase-status`). Primary: an explicit
  `kind:'status'` move, Planned → **Mark ordered** (`purchased`), Ordered or Delivery scheduled → **Mark
  delivered** (`arrived`), each with the date step and Undo (`forwardActionTo` would offer "Mark delivery
  scheduled"). Mark ordered asks "When was it ordered?" and sends `orderDate` with the status, on every
  purchase StatusMenu; Undo restores it (`order_date` is a tracked column). Delivered → **Log**
  (`useLogPrimary`, the header requires exactly one primary). ⋯: Delete (`DeleteConfirmDialog`,
  `entityType` `household_item`; success toast, replace navigation to the Purchases list,
  `focusPageHeadingWhenReady()`; `409` shows the blocked state).
- **Strip** (7 facts, in order): Delivery (`purchaseDeliveryOf` wording: Delivered ‹date› · Target ‹date› ·
  Window ‹start› – ‹end› · the one window date; when late and not Delivered, the shared schedule-signal
  Badge "Late · n d" and a `tab` fact to Timing) · Where (area link to the Area page, as
  the task page, #2251) · Company (link to the company page with origin state; `trailing` Call button when the
  company has a phone) · Expected cost (grant names as a remark) · Invoiced (`emptyText` "None yet" at 0)
  · Waits for (first unfinished title + "+n") · Documents. An empty Where or Company is a `tab` fact that
  opens the Overview Details card in edit mode. **No `figureKind`** on the strip: it shows no registered
  figure (paid, left to spend, still to pay, ready to submit, holds up).
- **Tabs** `overview` · `timing` · `cost` · `diary` · `history` (`purchase-tabs`; counts: Cost =
  `budgets.length`, Site diary = `diary.count`). Overview: one Details card (Description, Category,
  Quantity when > 1, Company, Product link, Area; empty rows omitted; Edit holds Name, Category,
  Quantity, Company, Product link, Area, Description (#2254 order) and saves only changed fields). The Product link is an
  `<a target="_blank" rel="noopener noreferrer">` only when `new URL(url).protocol` is `http:` or `https:`
  (otherwise plain text). Timing: the Delivery card (Ordered on, Earliest, Latest, Target read-only,
  Delivered on; the late row with `purchaseLateExplanation`, a static row, never `role="status"`; Edit
  validates latest ≥ earliest and delivered ≥ ordered), then the Waits for `RelatedList` (EntityPicker
  `taskOrMilestone`, Remove with Undo). Cost: `CostLinesSection` fed with `purchase.budgets`, then
  `GrantLinksList`. Site diary: `useObjectDiary` with the window `orderDate ?? earliestDeliveryDate` to
  `actualDeliveryDate ?? latestDeliveryDate ?? targetDeliveryDate` (`purchaseDiaryWindow`; null unless
  both are set and ordered) and `ObjectDiaryPanel` (`purchase-diary`). History: the muted
  created / last-updated line only, because no history event names a purchase (`HISTORY_OBJECT_TYPES` has
  no `household_item`).
- **Waits for is tasks or milestones only.** `household_item_deps.predecessor_type` is `'work_item' |
  'milestone'` and purchases are terminal nodes of the scheduler; a purchase waiting for another purchase
  would need a schema and scheduler change (PO ruling on #2249).
- **The old edit URLs.** `/project/household-items/:id/edit` and the legacy `/household-items/:id/edit` are
  live one-hop redirects (`stage: 'done'`) to `?edit=overview`. The page reads `edit` once, removes it
  (and `tab`) in one `navigate({ pathname, search, hash }, { replace: true, state: location.state })` and
  opens the Details card in edit mode (focus on Name). `HouseholdItemEditPage` is deleted.
- **Deep links (#2254).** `?depError=‹titles›` (a New purchase save whose Waits for link failed) is read
  once into state and removed in the same replace as `edit` (`tab=timing` stays when `depError` is the
  only param); `PurchaseTimingPanel` shows the dismissible banner above the Delivery card. The Details
  and Delivery cards render the purchase schema's fields through `ObjectFormFields` (Dialog routes › One
  schema per object); the New purchase dialog offers Waits for and puts the delivery window in the
  essentials.
- **Create context.** `{ areaId, companyId }`; Log builds its link with `useCreateEntryLink('diaryEntry')`.
- **Shortcuts:** `e` (Details edit), `Delete` / `Backspace`; `?` is the shell's (#2253).
- **Phone bar.** Under `:root[data-shell-bar='shown']` the Timing and Cost panels' last child pads by the
  bottom bar's height, so the last list's picker listbox clears it (the task `.addRow` precedent).
- **Retired.** `components/budget/BudgetCostOverview`, `components/budget/SubsidyLinkSection`, the payback
  client call they used, `HouseholdItemEditPage/` and the purchase page's local `deliveryOf`.
- **Pattern baseline.** `HouseholdItemDetailPage` measures `{0, 5, 1}` (from `{2, 6, 1}`); the
  `HouseholdItemEditPage` screen is removed; `WorkItemDetailPage` stays `{0, 6, 1}`; `sharedComponents`
  100 (from 102).

#### Area page (#2251, EPIC-21)

Areas › Area page (`/areas/:id`, route `area`, `stage: 'done'`, `pages/AreaDetailPage/`) answers "what is
going on here". It is a read-only page on the Detail template's header and strip with **no tabs**: one
column of sections. Source of truth: `AreaDetailPage.tsx`, `useAreaSummaryFacts.tsx`, `AreaNowSection.tsx`,
`AreaSiteSection.tsx`, `AreaCompaniesList.tsx`, `AreaRoomsList.tsx`, `AreaCostSection.tsx`,
`jumpToSection.ts`; server `services/areaPageService.ts`.

- **Data.** `useObjectRecord(id, fetchAreaSummary)` loads `GET /api/areas/:id/summary`
  (`AreaPageSummary`, API Contract › EPIC-21 contract 10): area with `ancestors`, direct `children`,
  subtree `counts`, `nowAndNext`, `ancestorContext`, `companies` and `money`. Two sections load their own
  data after the page renders, each with its own Skeleton, `FormError` and Retry: Latest from the site
  (`GET /api/diary-entries?areaId=‹id›&status=saved&pageSize=3`, descendants included) and Cost
  (`GET /api/areas/:id/cost-lines`). `AreaDetailPage` reads the route id and renders `AreaView key={id}`,
  so moving between area pages (chips, rooms, context rows) remounts the view. Loading shows `Skeleton`
  under the h1 "Area"; 404 "Area not found" with Back to Areas; other errors an alert card with Back and
  Retry.
- **Roll-up rule** (contract 10, stated once): every count, list and figure covers the area **and its
  descendants**; items booked on an **ancestor** are never added, they appear only as context rows;
  diary entries and photos attach through photo tags, so one entry can appear on several areas.
- **Money only from the money service.** `money.expectedCost` and `money.paid` are the area's
  `getBudgetBreakdown` `byArea` row (subtree, expected scenario, gross), read through
  `moneyService.getAreaMoneyFigures`;
  `areaPageService` computes no money figure (ADR-039) and the client derives none.
- **`AreaColorDot`** (`components/AreaBreadcrumb/AreaColorDot.tsx`, a shared component): the area colour
  dot of the Areas tree, always `aria-hidden`; `color: null` renders the empty outline. Used in the
  header's `titleLeading`, the sub-area chips' and the Rooms rows' `leading` slots.
- **Header.** `ObjectHeader` with `titleLeading={<AreaColorDot>}`, the description as user text, no
  status, and the primary **Log here** (`kind: 'link'`, `useCreateEntryLink('diaryEntry')`). The ⋯ page
  menu has Copy link and Print only: no `menu` prop, so no Delete (areas are deleted on the Areas index).
  Breadcrumbs: `PageBreadcrumbs extraParents` = the ancestors, each linking to its Area page (Page identity
  › `extraParents`). Create context `{ areaId }`, so the New menu and Log here pre-fill this area.
- **Sub-area chips.** When the area has children, a `FilterChipGroup variant="navigate" layout="scroll"`
  under the header ("Sub-areas of ‹area›", test id prefix `area-chip`), one link chip per child with its
  `AreaColorDot` as `leading` and origin state.
- **Strip** (`SummaryStrip`, 4 facts, `columns={4}`, all over the subtree): **Tasks** (`link` to the Tasks
  list `?areaId=`; "n open" + "· n late" remark) · **Expected cost** (`tab` to `#area-cost`; the amount +
  "· Paid ‹amount›" remark) · **Photos** (`link` to Photos `?areaId=`; total + latest date) ·
  **Companies** (`tab` to `#area-companies`; count). No fact sets `figureKind`: the only registered figure
  is the Paid amount inside the Expected cost remark, a `span data-figure="paid"` (test id
  `area-paid-figure`, Figure consistency surface `AREA_PAID_SURFACE`, story 5.7). A `tab` fact's plain left
  click calls `jumpToSection(id)`: scroll the section into view (instant under `prefers-reduced-motion`)
  and focus its h2.
- **Sections**, each in a wrapper with a stable anchor id, in order:
  - `#area-now` **Now & next here** (`SectionCardFrame`): at most `AREA_NOW_AND_NEXT_LIMIT` (5) open tasks
    and purchases as `FeedRow variant="object"` (kind badge, status or the shared "Late · n d" badge,
    shown dates or target delivery, company), ordered late → in progress / ordered → other, then by date,
    title, id (server-side). Then "All tasks here (n) →" / "All purchases here (n) →" links to the lists `?areaId=`,
    then the **context rows** (a list named "Booked on a larger area, not counted above"): one link per ancestor with items booked directly on it, worded as the Areas index
    quiet row ("Whole floor (no room) · 2 tasks · 1 purchase", `quietKindForDepth`), linking to that
    ancestor's Area page.
  - `#area-site` **Latest from the site** (`SectionCardFrame`): the 3 newest saved entries
    (`SystemEventFeedRow` for automatic ones, `DiaryEntryFeedRow hideAreas` otherwise), then "All diary entries here →"
    (Site diary `?areaId=`) and "Photos of ‹area› →" with the photo count and latest date.
  - `#area-companies` **Companies here** (read-only `RelatedList`): name link to the company page, trade
    and "n tasks · n purchases here" facts, a Call button when the company or its first contact has a phone.
  - `#area-rooms` **Rooms** (top-level and second-level areas) or **Sub-areas** (deeper), only when the area
    has children (read-only `RelatedList`, `leading` colour dot, photo count, "n open").
  - `#area-cost` **Cost** (`SectionCardFrame`): every cost line of the subtree's tasks and purchases in a
    read-only `CostLineTable mode="item"` (`rowActions={() => []}`), grouped per owner with its title link
    and area, gross amounts; then "Open Money →" (Money › Overview).
- **Pattern baseline.** `AreaDetailPage` measures `{0, 1, 0}` (Log here is the one primary); the sections
  import `SectionCardFrame`, not `SectionCard`, so no Save button is counted.

#### Documents page (#2252, EPIC-21)

The Paperless-ngx library as an object list (P5.8; capabilities JRN-089, JRN-090; API: API Contract ›
EPIC-08 `GET /api/paperless/documents` `excludeLinked`, `GET /api/paperless/document-types`,
`GET /api/document-links?paperlessDocumentId=`, `GET /api/document-links/linked-ids`; ADR-015 §7).
Source of truth: `client/src/pages/DocumentsPage/`.

- **Route and gate.** Route `documents` (`/documents`, section Documents, `guard: member`,
  `gate: paperless`) is `done`; `carries` `q`, `type`, `linked`, `sortBy`, `sortOrder`, `doc`.
  `App.tsx` wraps it in `<RouteGate rules={liveConditionalRules('documents')}>`: with Paperless off the
  conditional redirect `/documents (Paperless off)` → `/` applies (now `done`). The page still handles the
  status itself (`GET /api/paperless/status`): a skeleton while checking, "not configured" with the
  Integrations link, and an unreachable `role="alert"` state with Try again.
- **List** (`useDocumentsList.tsx`, `documentRows.tsx`): `ObjectList` with **no `primary`** (documents are
  created in Paperless-ngx), `listKey: 'documents'`, search `q`, Filters Type (`ObjectListSelectFilter`,
  options from `GET /api/paperless/document-types`) and **Linked** (#2393, `ObjectListSelectFilter`, param
  `linked`: absent = All, `yes` = Already linked → `onlyLinked=true`, `no` = Not yet linked →
  `excludeLinked=true`, any other value dropped). There is no tag filter; the former `tags` and `unlinked`
  params are `retiredParams`, with no alias. The Link document picker keeps its tag chips and
  "Hide already-linked documents". Sort Added (default) · Created ·
  Modified · Title · Archive no. Rows: the title link (to `?doc=<id>`, opening the details panel), the
  **Linked** badge from `GET /api/document-links/linked-ids` (reloaded after every link change; the list
  itself is not refetched, so rows and focus stay), Type, Tags, Created, Added, Modified and Archive no.
  columns, three card facts (Type, Created, Tags); no row ⋯ and no selection (a document is created,
  edited and deleted in Paperless-ngx). With `PAPERLESS_FILTER_TAG` set the note row names the tag the
  list is limited to.
- **Details panel** (`?doc=<id>`). Opening a row pushes `doc`, so Back closes the panel and a shared URL
  reopens it; closing removes it with `replace` and returns focus to the row's title on the visible
  surface. A value that is not a positive integer, or a document that answers 404, is removed and
  answered with the "unavailable" note. The panel is `SidePanel` (`components/Modal/SidePanel.tsx`):
  **docked** beside the list from `SIDE_PANEL_DOCKED_QUERY` (`min-width: 1440px`), an overlay **sheet**
  below. Its body (`DocumentSheet`) is `DocumentDetailPanel variant="sheet"` (no title row or Close of its
  own; Added and Last modified, an h3 content preview, and **Open in Paperless** as a new-tab link, hidden
  when the status has no browser URL), then the Linked to list.
- **Linked to** (`DocumentLinkedToList.tsx`): a `RelatedList` (h3) over
  `GET /api/document-links?paperlessDocumentId=`: every link of the document across all entity kinds,
  with a kind word (`I18N_UNION_KEYS.documentLinkKind`), including records that no longer exist. Remove is
  labelled **Unlink** (`removeLabel`, `removedMessage`) and applies at once with Undo. The action is
  **Link to…** (`kind: 'picker'`, inline `EntityPicker kind="taskOrPurchase"`, already-linked records
  excluded); a refused link keeps the picker open with the reason as its `FormError`; a created link shows
  an Undo toast that deletes it. Every change reloads the Linked badges.
- **Entry points.** Sidebar Documents (Paperless configured), the object pages' Documents sheet **Browse
  all** (`DocumentsPanel`, origin state), and command-search document results (`/documents?doc=<id>`,
  Command search, above).
- **Pattern baseline.** `DocumentsPage` measures `{ destinations: 0, primaryButtons: 1, searchFields: 1 }`:
  both counts come from the `ObjectList` closure (the header's static primary site and the toolbar search);
  the page directory adds none. The page pieces live in `pages/DocumentsPage/`, so no counted shared
  component is added.

#### Term hints (#2258, EPIC-21)

In-place definitions of the glossary terms that a reader cannot guess from the word alone (P6.1a AC3;
capabilities: words on existing surfaces, no placement moves). One registry, two shared components, one
definition per term in every locale. Source of truth: `client/src/lib/termHints.ts` and
`client/src/components/Tooltip/{TermHint,TermHintPopover}.tsx`.

- **Registry.** `client/src/lib/termHints.ts` is pure data (no React, no i18next): the `TERM_HINT_TERMS`
  `as const` tuple (17 terms: `late`, `heldUp`, `waitsFor`, `holdsUp`, `critical`, `notNow`, `range`,
  `split`, `notYetSplit`, `submitted`, `readyToSubmit`, `drawDownRequest`, `remainingOnOffer`,
  `allocated`, `unallocated`, `overAllocated`, `spot`), the derived `TermHintTerm` type, and
  `TERM_HINT_GLOSSARY_CANON` (the `glossary.json` term each hint term names; a parity test compares the
  `en`/`de` term names against the glossary). The keys are `common:termHint.term.<term>` and
  `common:termHint.definition.<term>`, built only through the `I18N_UNION_KEYS.termHintTerm` /
  `termHintDefinition` key sets (`client/src/i18n/unionKeys.ts`), so a term without a name or definition in
  any locale fails `unionKeys.test.ts`. A new hint term is one tuple member plus its two keys per locale;
  a second, local definition of a registry term (the former `common.statusHints.submitted` and
  `budget.overview.headline.rangeExplained`) is not allowed.
- **`TermHint`** — the label text with a dotted underline, focusable (`tabIndex={0}`), wrapped in
  `Tooltip` (`toggleOnClick`, `multiline`, optional `align`). Its outer span stops click propagation so a
  tap never reaches a row or header handler. Optional `id` goes on the term text span, not on the tooltip.
  `Tooltip` gained the additive `multiline` prop for it (wrapping bubble, max 20 rem, hoverable per WCAG
  1.4.13).
- **`TermHintPopover`** — an ⓘ `<button>` (44 px hit area, `aria-expanded`, `aria-controls`, label "Explain
  ‹term›" for one term, "Explain these terms" for several) that opens a non-modal `AnchoredPanel`
  (`role="dialog"`) holding a `<dl>` of term/definition pairs in the given order. Focus stays on the button;
  the panel has no focusable content; Escape closes it and returns focus to the button. Inside a `Sheet` or
  `Modal` the panel sits on the popover layer, so the first Escape closes the popover and the second the
  dialog.
- **Both live in the counted `Tooltip/` folder** as helper files, so they add no shared component to the
  pattern baseline.
- **Where hints go (Decision 1).** On read surfaces whose label *is* the term: summary-strip fact labels,
  figure labels (`<dt>`), section headings, table column headers, legend entries, status chips. **No hint**
  on form field labels, buttons, menu items, filter chips, `aria-label`s, tooltips, running sentences, or a
  label repeated in every row of a list (the column header carries it once). A button or menu item whose
  visible label is a term (e.g. "Split", "Not now") gets the definition as its native `title`.
- **Which form (Decision 2).** `TermHint` when the label text is exactly the term and the label element is
  not referenced by `aria-labelledby` (except through the `SummaryStrip` id hand-off below).
  `TermHintPopover` when one label holds several terms, when the label is a table header or a heading that
  names a section, or when the term sits inside a longer string with an amount. Status chips (`Badge`) get
  only `title`, from the same registry key.
- **Never nested (Decision 3).** Neither component is ever placed inside a `<button>`, `<a>` / `Link` /
  `NavAnchor`, `<label>`, `<summary>`, or a `StatTile` with `to` (the Home pulse tiles are links, so they
  have no hint), nor inside an element that carries `data-figure` (the figure element keeps only the
  formatted figure; Figure consistency, below).
- **No locale markup (Decision 4).** Locale strings carry no term tags. A term embedded in a longer string
  uses the ⓘ form after the text.
- **Shared-component props** (all optional; without them the output is unchanged):
  `SummaryStrip` `FactBase.termHint`, `ObjectListColumn.termHints` (ⓘ after the sort button or label inside
  the `<th>`; mobile cards carry none), `RelatedList` `titleTermHint` (ⓘ right after the heading, outside
  it), `GanttLegend` entry `termHints`, `BudgetBar` `overflowNoteHint`, `MoneyFigure` `rangeHint`.
- **`SummaryStrip` id hand-off.** A fact with `termHint` renders
  `<dt><TermHint term id={labelId}>{label}</TermHint></dt>` and the `<dt>` loses its `id`: the term span
  carries `labelId`, so the value's `aria-labelledby` names the label text only and never the tooltip
  definition.

#### Accessibility (#2261, EPIC-21)

App-wide WCAG 2.1 AA conventions. No capability, route or pattern-baseline count changes.

- **Focus ring.** `--shadow-focus` is the one focus indicator: a solid two-ring shadow,
  `0 0 0 2px var(--color-bg-primary), 0 0 0 4px var(--color-border-focus)`, written with the same var-based
  value in the light block and the `[data-theme='dark']` block, so it is at least 3:1 on every surface
  (WCAG 1.4.11). `--shadow-focus-danger` has the same shape over `--color-danger`. `--shadow-focus-subtle`
  stays a translucent halo and is only allowed when the same rule also sets a `border-color` of at least 3:1
  (`--color-primary`, `--color-border-focus` or `--color-danger`). Programmatic-focus targets
  (`tabIndex={-1}`, such as a heading or `main` that receives focus from code) may drop the ring. The
  translucent focus tokens `--shadow-focus-primary-alt`, `--color-focus-ring`, `--color-focus-ring-subtle`,
  `--color-focus-ring-danger` and `--color-focus-ring-primary-alt` are deleted. Under
  `@media (forced-colors: active)` one global rule in `client/src/styles/index.css` draws
  `outline: 2px solid CanvasText` on `:focus-visible`, so the 236 `outline: none` declarations need no edit.
- **Control borders.** Form-control borders (inputs, selects, textareas, checkboxes, the SearchPicker field)
  use `--color-border-control` (light `--color-gray-450`, dark `--color-slate-275`), at least 3:1 on every
  surface. `--color-border-strong` is unchanged and stays a decorative border.
- **44 px hit areas.** On phone widths every interactive element has a hit area of at least
  `var(--touch-target-min)` (44 px): either `min-width`/`min-height: var(--touch-target-min)`, or a
  centred `position: absolute` `::before`/`::after` overlay of that size. An overlay counts unless it
  cannot take the tap: it is skipped when it has `pointer-events: none`, or when its host is both its
  containing block (positioned, transformed, filtered or contained) and overflow-clipped (any `overflow`
  value other than `visible`). An overflow-clipped host that is not the overlay's containing block does not
  clip it, so that overlay still counts. The E2E helper skips only those two cases. House patterns: `SearchPicker.module.css` `.clearButton::after` for icon
  buttons, and `StatusMenu.module.css` `.chip::before`
  (`width`/`height: max(100%, var(--touch-target-min))`) for inline triggers; TermHint uses the inline
  pattern on phone widths. Exempt (WCAG 2.5.5): (a) inline links in prose; (b) elements inside the Gantt
  SVG canvas and the calendar month grid (`data-testid="calendar-month-grid"`): position and span encode
  dates (essential); (c) the unfocused skip link; (d) the BudgetBar chart (`data-chart="budget-bar"`):
  segment width encodes the amount (essential), the segments are `aria-hidden` pointer shortcuts, and
  the focusable bar is the keyboard path (Enter/Space). Week-view calendar items are not exempt; on phone
  widths they reach 44 px through `.touchSized`. Month-grid items are exempt. The exemptions are listed
  in one place, the E2E helper `e2e/fixtures/a11y.ts`. A shared component that renders more than once per
  page must not carry a constant `data-testid` (the id would be duplicated), so exemption markers use a
  `data-*` attribute other than `data-testid`.
- **Phone button and input minimums.** The 44 px phone minimums for buttons and inputs live on the shared
  button and input classes in `client/src/styles/shared.module.css`.
- **Link colour.** The base rule `a { color: var(--color-primary) }` in `client/src/styles/index.css`
  colours every link. A link on a tinted banner uses `color: inherit` plus an underline, so it does not
  depend on the primary colour contrasting with the banner tint.
- **Label in name (WCAG 2.5.3).** When an element has an `aria-label`, the label starts with the visible
  text. Adjacent text spans have whitespace between them, so the computed name does not run words
  together. Prefer building the name from the content, with the non-visible parts in `srOnly` spans,
  over an `aria-label`.
- **Site diary timeline.** The Site diary timeline (`data-testid="diary-timeline"`) is a `<section>`
  named by `aria-label`, not `role="feed"`.
- **Skip link and landmarks.** `components/AppShell/SkipLink.tsx` renders a plain `<a href>` as the first
  child of the shell. Its `onClick` calls `preventDefault`, adds `tabindex="-1"` to `main#main-content`
  (`MAIN_CONTENT_ID`) when it is missing, and focuses it. It never navigates to the fragment: a fragment
  navigation pushes a history entry, which breaks the smart Back logic keyed by `history.state.idx`.
  `main` has no permanent `tabIndex`. Every screen has exactly one `main` (the shell, Login, Setup and
  the auth loading/failure screens), one banner and a named `navigation`.
- **SearchPicker selected state.** The `.selectedDisplay` container is `role="group"` with
  `aria-labelledby` pointing at the field label (a layout effect finds `label[for=<id>]` and assigns
  `${id}-label` when the label has no id). The clear button is named "Clear selection: {title}"
  (`aria.clearSelectionOf`). The container gets no `id` and is not an `<output>` (implicit
  `role="status"`) or a read-only `<input>`.
- **Silent reload: `aria-busy` (#2285 review, refinement PR #2387).** A list container carries
  `aria-busy="true"` only while a silent background reload runs, that is, while the rows already on
  screen stay mounted and a re-fetch replaces them. It is never set on the first load (the `Skeleton`
  carries its own loading state) or on a retry after a load error (the list is in its loading state).
  While idle the attribute is absent, never `"false"`: write `aria-busy={flag || undefined}`. Current
  hosts:
  - `TreeTable` `busy` (the Areas index): `AreasPage` passes the `refreshing` field of `useAreasIndex`,
    which counts in-flight `refetch` calls (superseded ones included) and is true only while
    `status === 'ready'`;
  - `ReferenceList` `refreshing` (Settings › Project setup: cost categories, purchase categories, photo
    orientations): `ManagePage` passes the `refreshing` field of `useReferenceListData`, true around the
    re-fetch after a `REORDER_SET_MISMATCH` reorder failure;
  - `TradesManager` (the Trades sheet) sets it on its list itself from `useTrades`:
    `isLoading && !isInitialLoading`.

  A new list with a silent reload follows the same rule and adds itself here.
- **Unit guards.** `client/src/styles/a11yStatic.test.ts` (focus indicators, control borders, the
  forced-colours rule and the viewport meta) and `client/src/styles/tokenContrast.test.ts` (token
  contrast rows, the removed focus tokens and the frozen `KNOWN_BELOW_AA = []`).
- **E2E sweep.** `e2e/tests/accessibility/` runs axe (`wcag2a`, `wcag2aa`, `wcag21a`, `wcag21aa`, no
  disabled rules and no exclusions) on every page in `e2e/fixtures/a11yPages.ts` and on the shared
  overlays, in light and dark, at desktop, tablet and mobile. `touch-reflow.spec.ts` checks the 44 px
  targets and that there is no horizontal overflow at 320, 375 and 768 px (320 px is the WCAG 1.4.10
  equivalent of 1280 px at 400% zoom, so there is no separate zoom test). `keyboard-landmarks.spec.ts`
  covers the skip link, landmarks, `aria-current` and a visible focus change on each Tab stop. A
  completeness test fails when a route has no row in `a11yPages.ts` and no exemption with a reason.

### Undo snapshots and delete impact (#2209)

- **Undo snapshots** (`server/src/services/undoService.ts`, API contract 11). The eight status PATCH routes
  wrap their service call in `runUndoable`, which reads the tracked columns before and after the
  synchronous call (on the work-item and purchase routes, every `work_items` and `household_items` row, to
  catch `autoReschedule`), and collects the system events written or retracted during it. When a status
  column of the subject changed, it stores the snapshot under a random `u_…` token and returns the token
  in the response. The store is **in process memory** (single container, ADR-003): bound to the user,
  single use (consumed by `200` and `409`), 30 s (`UNDO_WINDOW_MS`), at most 500 entries, cleared by a
  restart. No table holds snapshots. Undo restores the tracked columns in one transaction, refuses with
  `409` when any snapshot row changed since, writes no events and does not reschedule. Delete snapshots
  (`issueRestoreToken`: area delete #2218, photo delete #2221, document link delete #2233) re-insert deleted rows through a callback;
  a photo snapshot also owns files in the photo trash, which an optional `discard` hook removes once the
  token expires, is evicted or is refused, and which the server empties at startup. Photo tag changes
  (`PATCH /api/photos/tags`, and `PATCH /api/photos/:id` when a tag changed, #2226) use the same restore
  kind with a callback that puts each photo's previous area and orientation back.
  Twelve relation DELETE routes (dependencies, milestone links and requirements, deposits, contact
  persons, cost-line links, subsidy links; #2236) answer `200 { undo }` (`UndoableDeleteResponse`) with a
  restore snapshot of the one deleted row; the restore refuses with `409` under the add route's rules. The
  six schedule relations pass `afterRestore: () => autoReschedule(db)`, which `applyUndo` runs once after
  the restore commits: the one exception to "Undo does not reschedule", because a relation restore puts
  back only the relation row, not the dates computed without it. On the delete side the route
  reschedules after issuing the token (`autoRescheduleLogged`): a failure is logged and the route still
  answers `200 { undo }`, because the row is gone and the token is the only way back. Routes that answer
  `{ undo }` declare the shared `undoableDeleteResponse` schema (`routes/undoResponseSchema.ts`) so the
  serializer keeps the field (API contract 11 › Relation unlink snapshots).
- **Status event ledger** (`server/src/services/statusEventLedger.ts`). An in-process map of the status
  events this process wrote, used by ADR-040 W3 because automatic rows carry no user or from/to until
  story 2.4; it is also the event collector that `runUndoable` reads. A restart clears it, and the next
  event is then written normally.
- **Delete impact** (`server/src/services/deleteImpactService.ts`, API contract 19). Read-only counts that
  mirror each DELETE's cascades and set-nulls, so the confirmation shows what the server will do. When a
  DELETE changes its cascade behaviour, its delete-impact counts change in the same PR (the QA parity test
  per type fails otherwise).

### Money service (ADR-039, #2228)

Every money figure the UI shows comes from **one** server computation (ADR-039; HTTP surface:
[API Contract › EPIC-21 contract 2](API-Contract#2-money-service-fields--implemented-2228-story-31-)).

- **Two modules.** `server/src/services/shared/moneyEngine.ts` is the pure engine: no database access,
  input in, figures out (`computeMoney`, `largestRemainderSplit`, `computePayments`). Its pure companion
  `server/src/services/shared/moneyBreakdown.ts` (#2237) builds the Money › Overview breakdown
  (`attributePayments`, `computeBreakdown`; contract 25).
  `server/src/services/moneyService.ts` does the reads (`loadMoneyInput`: one query per table, never per
  item, plus a constant number per funding source; `loadInvoiceLinks`, read once and shared by the
  engine input and the breakdown) and assembles the API shapes (`computeProjectMoney`,
  `getBreakdownMoney` (Home), `getBudgetBreakdown`, `getItemGrantPayback`,
  `getExpectedGrantsByHouseholdItem`, `getExpectedCostByWorkItem` (Tasks list, #2245),
  `getHouseholdItemListMoney` (Purchases list, #2246)).
- **Purchases list money (#2246).** `getHouseholdItemListMoney(db, vatRate)` returns, per purchase, the
  engine's expected cost, counted grants (expected scenario) and Paid (`attributePayments` per line,
  summed into the line's purchase, as `getBudgetBreakdown` does), from **one** engine run. Every purchase
  is seeded with zeros (the engine holds only purchases with a line or a share). `listHouseholdItemRows`
  reads it once per request; its row `expectedCost` is `null` without cost lines, and its `totals` are
  sums of the row values in cents. Server consistency tests: unfiltered `totals.expectedCost` = the
  breakdown's `byType.household_items` expected cost; unfiltered `totals.paid` = Σ Paid over Money ›
  Overview's purchase rows; each total = the sum of its rows.
- **One engine call per request.** A route that needs several shapes computes the project once and
  derives them all from that result: `GET /api/budget/overview` passes the same result to
  `overview.subsidySummary` and to `money`. The breakdown runs the engine a second time only when a
  source filter is set (`includeLine`); payments are always attributed from the unfiltered run.
- **Integer cents.** The engine converts every stored amount with `toCents()`
  (`services/shared/money.ts`), applies margins and rates with `Math.round` to whole cents, sums only
  integers, and converts back (`cents / 100`) at the output. No floating-point sums of amounts.
- **Largest remainder.** A grant's payout is split over its eligible lines with largest-remainder
  allocation in cents (ties by key ascending), so line, item, area and type shares always add up to the
  payout exactly; item, area and type figures are sums of line shares.
- **Scenarios.** Range figures are `MoneyRange { expected, best, worst }`; the fields name scenarios, not
  an order. Grant shares may have `best > worst` (ADR-039 §2), and legacy `min*` / `max*` grant fields map
  to best / worst.
- **Shared helpers, not copies.** Ready to submit is the bank report's draw-down set, computed once by
  `getReadyToSubmit(db)` (`moneyService.ts`, #2232: project total, distinct invoice count and a `bySource`
  map over the `bank_loan` / `credit_line` sources), which feeds `money.readyToSubmit`,
  `sources[].readyToSubmit` and the Invoices `summary.claimable`. Each source's set is
  `sourceReportService.getDrawDownSet`, which shares `REPORT_TYPE_STATUSES`, the Rail A filter, the
  Rail B loader and the merge / per-invoice rounding / total helpers with `getSourceReport`). Still to pay is
  `computeOpenAmounts` (`services/shared/depositAggregateUtils.ts`), the helper behind the Invoices
  summary and the company balance; Paid is `aggregateInvoiceStatusBreakdown`. Per-source Paid and
  Submitted come from `budgetSourceService.getSourcePaidAndSubmitted` (the existing Rail A / Rail B
  functions).
- **Rule.** A new money figure is added to the money service (engine for the arithmetic, service for the
  reads), **never** computed in a route or in another service. A consumer that needs a figure reads it
  from the service's result. A server-side consistency test runs the service and every consumer on a
  synthetic fixture and asserts equal values.
- **Per-record figures for the attention service (#2229).** `MoneyResult.notYetSplitByInvoice` (cents, per
  invoice or offer with an unsplit remainder of at least 1.00; `notYetSplit` keeps its shape) and
  `listOpenPayments(db)` → `computeOpenPaymentItems` (`depositAggregateUtils.ts`: one item per still-payable
  amount with its own due date, final or progress; per invoice the items sum to `computeOpenAmounts`, so
  all items sum to Still to pay).
- **Paid and Still to pay per cost line (#2237, ADR-039 §5).** `attributePayments` splits each
  record's Paid (`aggregateInvoiceStatusBreakdown`) and Still to pay (`computeOpenAmounts`) over its
  links by itemized cents, with the record's Not yet split remainder as one more weight (largest
  remainder in cents, sign-safe); records are first reconciled so their cents sum to the project's Paid /
  Still to pay exactly. Progress payments tagged to a funding source go to the record's lines of that
  source only. So every breakdown view (area, type, cost category, funding source) adds up to the Paid
  and Still to pay facts.
- **Legacy fields removed (#2237).** `budgetBreakdownService.ts` and the fourteen legacy cost fields of
  `GET /api/budget/overview` (with their ±5 % offer spread) are deleted; `overview` keeps only the
  grant-derived `subsidySummary`; its last client consumer, the old grants page, was replaced by the
  Financing pages in #2242 (story 4.10), and no client page reads it since.

### Attention service (#2229)

The Home "Needs attention" / "Tidy up" rows, the standing figures, the This-week critical line and the
attention count come from **one** server computation (HTTP surface:
[API Contract › EPIC-21 contract 1](API-Contract#1-get-apiattention-and-not-now--implemented-2229-story-32-)).

- **Modules.** `server/src/services/attentionService.ts` (`getAttention`) does the reads: one
  `loadScheduleGraph` + one `projectSchedule`, one money computation (`computeProjectMoney`) plus
  `listOpenPayments`, and a constant number of bulk queries (tasks, invoices and offers, purchases, grants,
  defects, drafts, areas) — never per row. The rules are pure: `services/shared/attentionRules.ts`
  (`computeAttention`: no database, no clock — `today` and `now` come in), `services/shared/holdsUp.ts`
  (`buildScheduleIndex`, `computeHoldsUp`, `summarizeHoldsUp`, `heldUpCauseOf`, `isFoldedLateStart`) and
  `services/shared/attentionLinks.ts` (`attentionLinkOf`). "Not now" lives in
  `services/attentionSnoozeService.ts` (lenient read, strict PATCH validation, transactional
  `snooze` / `unsnooze`); routes in `routes/attention.ts`.
- **One "today".** The server's UTC date, the scheduling engine's `todayUtc()`; every day count in a
  response uses it.
- **One Late definition.** A task is late exactly when contract 4's projection says `isLate` — the same
  definition every surface uses (Tasks list, task page, timeline, Home). The attention service never
  derives lateness from dates of its own; milestones are read from the same schedule graph
  (`graph.milestones`) and use the projection's milestone `isLate`. **Since #2245 the predicate is one
  function**, `isTaskLate(status, fields)` in `services/shared/taskTimeWindow.ts` (`status !==
  'completed'` and `isLate`); `computeAttention`'s N1/N2 call it (`isTaskLate && in_progress` /
  `not_started`, behaviour unchanged) and so does the Tasks list's Late window.
- **Task time windows (#2245).** `taskTimeWindowOf(row, fields, today)` (same module, pure) puts a task
  in one of `TASK_TIME_WINDOWS` (`late` · `this_week` · `next_two_weeks` · `later` · `done`); first
  matching rule wins: completed → `done`; `isTaskLate` → `late`; `in_progress` → `this_week` (work
  happening now); `not_started` with no stored `startDate` → `later` (as on Home, undated tasks stay off
  the agenda); else the forecast `projectedStartDate` ≤ today + `HOME_WEEK_DAYS` − 1 → `this_week`,
  ≤ today + `HOME_AGENDA_DAYS` − 1 → `next_two_weeks`, else `later`. The bounds are Home's week and
  agenda constants, so "This week" on Tasks and on Home is one window. Only `GET /api/work-items`
  computes it (`timeWindow` on each row, `group=time`).
- **Home's late count vs the Tasks Late group (AC5 note, #2245).** Home's "Late tasks (n)" counts
  attention **rows**: a late not-started task folded into its holder's row (N2 folding) and a snoozed
  row are not counted. The Tasks list's Late group counts **every** late task (same `isTaskLate`). The
  two numbers can therefore differ while the definition is one; this is by design and recorded for the
  Phase 5 owner checkpoint, not a defect.
- **One holds-up definition.** `computeHoldsUp` (breadth-first over successor edges, not entering finished
  nodes, passing through unreached milestone gates; counts unfinished work items only) is the **only**
  "holds up" count. The attention rows, `GET /api/timeline` `holdsUp` (#2232, the Schedule and Calendar
  tooltips), the Tasks list rows (`GET /api/work-items` `holdsUp`, #2245) and the Milestones list rows
  (`GET /api/milestones` `holdsUp`, #2246: node `MILESTONE_NODE_PREFIX + id`, `null` when reached or 0;
  the direct-only `dependentWorkItemCount` is not used) call it today, and so does the Reschedule preview
  (`POST /api/schedule` `impact.holdsUp`, #2247: the union over the overridden tasks on the previewed
  projection). The Schedule side panel (#2247) shows the timeline's `holdsUp`, the same figure as the
  tooltips. The task page (#2248) shows `GET /api/work-items/:id` `holdsUp`, computed by the same helper
  as the Tasks list rows (`buildRowFigures`); no surface counts its own. Its converse, **"held up by"**, is `heldUpCauseOf` (#2230): the unfinished
  direct predecessor that is late or held up (latest projected end, ties by id). N2 folding
  (`isFoldedLateStart`) and Home's "Waits for" line both call it. The Tasks list's "Waits for"
  (`waitsForOf`, #2245) shares its candidate expansion (`directPredecessorIds`: real predecessors plus
  the contributors of unreached milestone gates, unfinished only) and shows `heldUpCauseOf` first when
  it is not null, so it agrees with Home; otherwise the latest-ending candidate, plus "+n" for the rest.
- **Critical line.** The former Critical Path card's rule (earliest-ending unfinished task on
  `projection.criticalPath`, ties going to the first in stored order, `ORDER BY rowid`; levels overdue /
  critical < 7 / warning ≤ 14 / on track) moves to the server, so Home and the schedule give the same
  answer.
- **One purchase Late definition.** `isPurchaseLate` (`services/shared/purchaseLate.ts`): not arrived, no
  actual delivery date, and planned date (`latest_delivery_date ?? earliest_delivery_date`) before today.
  The daily reschedule stores it in `household_items.is_late`, and the Purchases badge, the timeline
  (`timelineService`) and Home's N10 all use it; N10 adds "due" (any delivery date within 7 days).
- **Money figures from the money service only.** Open payments (N4–N6) come from `listOpenPayments`
  (`computeOpenPaymentItems`, the per-due-date split of Still to pay), Ready to submit (N8) and
  over-allocation (S1) from `MoneySummary.sources[]`, Not yet split (H2) from
  `MoneyResult.notYetSplitByInvoice` — per the Money service rule above, nothing is computed here.
- **No UI words from the server.** Rows carry ids, stored values, dates, amounts and counts; `params` is
  discriminated by `rule`. The client renders sentences and tier labels in the UI language (as for
  system events, ADR-040). System events are never attention rows: the service reads objects, never
  `diary_entries` with `is_automatic = 1`, and never reads `photos`.
- **Links via route ids.** Each row's `link` is `{ route, params, query }` with a route id from
  `ATTENTION_LINK_ROUTES` (`satisfies readonly ServedRouteId[]`, so a planned route fails to compile); the
  client calls `routeUrl()`. Interim targets for planned routes live only in `attentionLinkOf`; #2242
  switched the last two there (N11 → `grant`, S1 → `financing`) and `ATTENTION_LINK_ROUTES` lists
  `grant` and `financing` instead of `budgetSubsidies` / `budgetSources`.
- **Facts, not blame.** Rows name records and their company as an attribute, never a user, and never a
  field saying who should act. Client wording (story 3.3) shows the company as an attribute
  ("· Company A"), never as the subject of a verb.
- **Not now is per user.** Rows are household-wide; snoozes are the caller's `attention.snoozed`
  preference (contract 18), pruned on every write to at most 500 keys and 16 KB (earliest-ending evicted,
  never the new entry), read leniently.

### Home (#2230)

Home (`/`, route id `home`, `client/src/pages/HomePage/`) answers "What needs me?". It replaced the
dashboard grid (`/project/overview` and `/project` are now one-hop redirects to `/`; Route Map). The page
uses `PageLayout` (two stacks side by side from a 64rem page, else one column; Style Guide › Page widths)
with the h1 "Home", the
subtitle "‹house› · ‹long date›" (date from the device's local day) and a page ⋯ menu: **Customize…**
and **What moved where** (`HOME_HELP_URL`, a docs-site page opened in a new tab; there is no in-app help
route).

**Section order and data sources.** Each section loads on its own (`useLoadOnce`, or the shell attention state for the attention sections) with
its own Skeleton, EmptyState and `SectionError` (FormError plus Retry), so one failing section never
blanks the page:

| # | Section (`HOME_SECTION_IDS`) | Data | Hideable / collapsible |
| --- | --- | --- | --- |
| — | Where are you? (below 1024 px only) | `listDiaryEntries({ automatic: false, pageSize: 10 })`: the last log (item 0, draft or saved) and up to 5 recent area chips (`photoAreas` in entry order, de-duplicated by id); links are `quickLogHref('photo', { areaId })`. An area photographed only on older entries is not offered. | no |
| 1 | `needs-attention` | `GET /api/attention` `rows` (contract 1) through `useShellAttention()`, first 8 then "Show all (n)"; the catch-up dialog when `catchUp` is set | **never hidden** |
| 2 | `tidy-up` | the same response's `tidyUp` | hideable; the only collapsible section |
| 3 | `this-week` | `criticalLine` from `GET /api/attention`, then `GET /api/home/week` (contract 24) grouped by day: 7 days, then "Next 14 days" on demand; "Open schedule" → `scheduleGantt` | hideable |
| 4 | `pulse` | `GET /api/home/pulse`: Left to spend, Still to pay, Progress (three `StatTile`s) | hideable |
| 5 | `latest-from-site` | `listDiaryEntries({ status: 'saved', automatic: false, pageSize: 3 })` | hideable |

Footer: a History link. **Set-up mode:** while `GET /api/home/setup` says `coreComplete: false` and the
user has not skipped it (`home.setupDismissed`), the checklist replaces sections 1–5; steps 6–8 are listed
but never keep Home in set-up mode. If the setup request fails, Home shows the sections. Preferences
(`home.hiddenSections`, `home.collapsedSections`, `home.movedNoticeSeen`, `home.setupDismissed`; contract
18) are read leniently through `useHomePreferences` and written with the strict server validation; the
legacy `dashboard.hiddenCards` is no longer read (migration 0048 mapped it once).

**Attention state (#2231).** Home reads `useShellAttention()` (App shell › Attention state and bell)
instead of its own `useAttention()`; the sections still receive a `UseAttentionResult` (`ShellAttention`
extends it). The Needs-attention h2 is the provider's `homeHeadingRef`, so the bell's Open Home can focus
it. On mount Home calls `refreshStale(HOME_ATTENTION_STALE_MS)` (2 s). `includeSnoozed` ("Hidden for
now") stays Home-local in effect: on unmount Home calls `setIncludeSnoozed(false)` if it was on, and the
bell filters out snoozed rows anyway. The tab title carries the `(n)` prefix (Page identity › Title
options).

**One definition per figure** (no Home-local rule):

- **Late, held up, critical** come only from the projection (contract 4) — via the attention rows and the
  week items' `schedule`. The week items drop any subject that already has an attention row
  (`lib/home/agenda.ts`, `dropAttentionRepeats`; N2 group members count), so a record shows once.
- **"Waits for ‹task›"** on a held-up start or end is `heldUpBy`, from `heldUpCauseOf`
  (`server/src/services/shared/holdsUp.ts`). N2 folding is `isFoldedLateStart` = `heldUpCauseOf(…) !==
  null`, so folding and "Waits for" are one rule.
- **Money** comes only from the money service: the Pulse tiles show `MoneySummary.leftToSpend`,
  `stillToPay` and `stillToPayCount` verbatim (Money service rule above). Still to pay equals the Invoices
  To pay footer (the sum; #2238) by construction.
- **Progress** counts are `listWorkItems` `pagination.totalItems` for no status / `completed` /
  `in_progress` — the Tasks list's own query.
- **Links** of rows and week items are route ids from `attentionLinkOf`; the client calls `routeUrl()`.

**Former interim targets** (both switched; kept as a record of where each link went):

| Link | Today | Switched by |
| --- | --- | --- |
| Reschedule (N1, N2 action) | `` `${routeUrl('workItem', { id }, { tab: 'timing' })}#reschedule` `` — the task page's Timing tab with the Reschedule section open (`TASK_TIMING_INTENTS`, `pages/WorkItemDetailPage/taskAnchors.ts`); the legacy `#constraints` still opens the Constraints card | none: switched by #2248 (story 5.4) |
| Left to spend with no verdict ("needs setup") | `routeUrl('financing')` | none: switched by #2242 (story 4.10) |

The Still to pay tile links to `routeUrl('invoices')`, whose default chip is To pay (#2238; the interim
`?openOnly=true` link is gone, and the page serves old `?openOnly=true` URLs with one replace).

**Shared components introduced or extended** (Component Reuse Policy in CLAUDE.md):

- **`AttentionList`** (`components/AttentionList/`): the attention rows (`AttentionRowView`) with their
  status actions and Undo, "Not now" with Undo (`DELETE /api/attention/not-now/:key`), N2 group
  disclosure, the focus rule when a row leaves, Discard via `useDiscardDraft` (`capture/`, shared with
  `DiaryUnfinished`) and "Show all". It owns no data (the shell attention state does, through
  `useShellAttention()`). Used by Needs attention, Tidy up, the catch-up dialog and the top-bar bell's
  popover (#2231). Row wording is in
  `common:attention.*`; sentences come from one exhaustive switch over `params.rule` with literal keys.
- **`StatTile`** (`components/StatTile/`): a linked figure tile (label, figure, optional `figureLabel` for a
  non-text figure, detail).
- **`FeedRow variant="object"`**: an object row (severity border, badges and key figure, kind word, title
  link, context, sentence, notes, actions, nested children) — attention rows and week items.
- **`FeedGroup`** gains `headingLevel`, `headingRef`, `collapse`, `list={false}` (non-list body) and `busy`.
- **`FilterChipGroup variant="navigate"`** (chips that are links; since #2251 a link option takes `leading`,
  a node rendered `aria-hidden` before the label, e.g. the Area page's sub-area colour dots), **`PageLayout`**
  `subtitle`, and the Badge maps `attentionTier`, `criticalLine`, `budgetVerdict`, `criticalSignal`
  (`useStatusBadgeVariants`).

Page wording is in the `home` namespace; the `dashboard` namespace, `DashboardPage` and the ten dashboard card
component folders (`DashboardCard`, `BudgetSummaryCard`, `BudgetHealthIndicator`, `SourceUtilizationCard`,
`InvoicePipelineCard`, `SubsidyPipelineCard`, `TimelineStatusCards`, `MiniGanttCard`, `QuickActionsCard`,
`RecentDiaryCard`) are deleted. Their content moved to Home sections or Money pages (capmap PLT-047…070).

### Figure consistency (#2232)

Principle 5, "one answer per question": a figure with the same label shows the same number on every
screen (ADR-039 §7). Story 3.5 tests this at two levels and leaves a contract that later stories extend.

- **Closed figure list.** `client/src/types/figureKind.ts`: `FigureKind` = `left-to-spend` ·
  `still-to-pay` · `paid` · `ready-to-submit` · `holds-up`. Adding a kind is an architecture change.
- **Marker rule.** Every UI element that shows one of these figures carries `data-figure="<kind>"`, on
  the element whose text is **only** the formatted figure (for `holds-up`: the "Holds up n tasks"
  sentence, whose first number is the count). Nothing else uses the attribute. `StatTile` takes it as
  `figureKind`, and so does `MoneyFigure`. Today: Home Pulse, Money › Overview (the `MoneyFigure` headline,
  Left to spend; the Paid and Still to pay facts of its `SummaryStrip`; #2237), Money › Invoices (the
  To pay footer's Still to pay, marked only on the unfiltered To pay chip; #2238), the Tasks list rows'
  holds-up sentence (#2245), the Milestones list rows' holds-up sentence (#2246,
  `pages/MilestonesPage/useMilestoneRows.tsx`), the Companies list's Still to pay cell (#2244; since
  #2246 in `pages/VendorsPage/useCompanyRows.tsx`), the company page (both Outstanding Balance amounts), the attention
  rows (`AttentionRowView`), the Schedule / Calendar tooltips (`GanttTooltip`), the Schedule side panel
  (`pages/TimelinePage/ScheduleItemPanel.tsx`, #2247) and the Reschedule preview
  (`components/ReschedulePanel/ReschedulePanel.tsx`, #2247). #2242 registers Money ›
  Financing: `FinancingSourceCard` carries `data-figure="paid"` on the Paid amount and
  `data-figure="ready-to-submit"` on the Ready to submit amount (loan and credit-line cards only); the
  count sits in a sibling span, never inside the marked one. The funding source page's strip marks its
  Paid fact through a `figureKind` object literal, so `FundingSourcePage.tsx` is not in the guard list.
- **Server level.** `server/src/services/moneyService.fixture.test.ts` (`describeConsistency`) runs the
  money service and every money consumer on the synthetic fixture (Home Pulse, Invoices summary
  including `claimable`, the Invoices `listTotals` and per-row `paid` / `notYetSplit` (#2238), attention
  N8 rows, company balances, the bank report);
  `server/src/routes/figures.consistency.test.ts` asserts `GET /api/timeline` `holdsUp` equals the
  attention rows' `holdsUp` for the same subject.
- **Rendered level.** The registry `e2e/fixtures/figureSurfaces.ts` lists every surface:
  `PROJECT_SURFACES` (project figures, read through `[data-figure]` inside the surface's container,
  never by position), `SUBJECT_SURFACES` (per company or per task), `LEFT_SCREENS` and
  `PENDING_SURFACES` (screens a later story builds; **empty** since #2248, every planned surface is
  registered). `e2e/tests/consistency/figure-consistency.spec.ts`
  asserts every registered reader equals the API value, that a screen shows at most one `left-to-spend`
  figure and no former label of it (the glossary's `formerly` forms), and that no pending surface's
  route is already `done` in the route map.
- **Guard.** `client/src/types/figureKind.test.ts` scans non-test `client/src/**/*.tsx` for
  `data-figure=` / `figureKind=` and fails when the set of files differs from its literal list, or a
  literal kind is outside `FigureKind`. The failure tells the author to register the surface first.
- **Parts are not figures.** The Money breakdown's rows (area, item, cost line, type, cost category,
  funding source, Not yet split) are parts of a figure, not answers to it, so they carry **no**
  `data-figure`; `CostBreakdownTable` is not in the guard list. The server tests check that every view
  adds up to the facts (API Contract › contract 25 rule 4).
- **Standing rule (AC3).** A change that adds or rebuilds a figure surface marks it, adds its entry to
  `PROJECT_SURFACES` or `SUBJECT_SURFACES` in `e2e/fixtures/figureSurfaces.ts`, adds its file to the
  guard list in `client/src/types/figureKind.test.ts` and keeps the consistency spec green, in the same
  PR. (The EPIC-21 surfaces were registered by their stories: Money › Overview #2237, Invoices #2238,
  Financing #2242, company page #2244, Reschedule preview #2247, task page #2248.) A new endpoint returning such a figure
  adds an assertion to the matching server consistency block. The rule is in CLAUDE.md (UX Restructure
  Rules) and the implementation checklist.
- **Money headline (#2237).** The interim "Left to spend" row of #2232 is gone: Money › Overview shows
  `money.leftToSpend` in its `MoneyFigure` headline with Home's rule (en dash and "No figure yet" for a
  null verdict, else the figure and the `budgetVerdict` chip). The breakdown settings never change it; it
  reads "Whole project" while a breakdown setting is active.
- **Invoices surface (#2238).** The Invoices stat cards are retired (D-30). The registered surface is
  the **To pay footer**: on the To pay chip the list's `summary` row shows `listTotals.openPayable`
  (`GET /api/invoices`, the matching rows on every page, built with `computeOpenAmounts`). With no search
  and no filter it reads "Still to pay", carries `data-figure="still-to-pay"` and equals
  `money.stillToPay` by construction; with a search or a filter it reads "Still to pay in this list" and
  carries **no** marker (a part of the figure). The footer shows the sum only, no count. The
  Offers summary (Offers chip, `SummaryStrip` over `listTotals.offers` = the money
  service's offer figures over the matching rows) is a part too and carries no marker. **Ready to submit
  is shown nowhere in the UI until Money › Financing (4.10)** builds it; the API keeps
  `summary.claimable`, and Home's ready-to-submit attention rows (N8) are unchanged.
- **Tasks list surface (#2245).** Each Tasks row with a non-null `holdsUp` renders the shared sentence
  `common:attention.holdsUp.tasks` ("Holds up n tasks") with `data-figure="holds-up"`
  (`pages/WorkItemsPage/useTaskRows.tsx`, in the guard list); it is a `SUBJECT_SURFACES` entry (per task)
  in `e2e/fixtures/figureSurfaces.ts`, and `server/src/routes/figures.consistency.test.ts` asserts
  `GET /api/work-items?group=time` `holdsUp` equals the attention rows' for the same task, that
  `groupCounts.late` equals the number of tasks the projection calls late, and that every N1/N2 subject
  is in the `late` window. The Milestones list (#2246) follows the same rule: one per-milestone
  `SUBJECT_SURFACES` entry, its file in the guard list. The Purchases list's row and footer money
  (Expected cost, Invoiced, Paid) are **parts** and carry no marker; their server consistency
  assertions are under Money service › Purchases list money. The UX spec's "Holds up ‹title› +n" form is not used: a second wording of the same count would be
  the "same label, different count" hazard. **Per-row Expected cost is a part**, not a registered figure
  (`FigureKind` stays closed): it carries no marker, and `moneyService.fixture.test.ts` asserts every row's
  `expectedCost` equals the breakdown's `workItems[id].expectedCost.expected` (`null` without lines).
- **Schedule surfaces (#2247).** Only the `computeHoldsUp` sentence is marked (spec D3). The side panel's
  "Holds up n tasks" reads `GET /api/timeline` `holdsUp` and carries `data-figure="holds-up"`; the
  Reschedule preview's first line "Holds up n tasks" reads `impact.holdsUp` (the previewed projection) and
  carries it too. The preview's "Moves n tasks and m milestones" summary is a different count (dates that
  change, not every unfinished successor) and carries **no** marker. Both files are in the guard list,
  and the Reschedule preview is registered (`SCHEDULE_RESCHEDULE_PREVIEW_SURFACE`,
  `schedule.reschedulePreview`); `PENDING_SURFACES` is empty (`e2e/fixtures/figureSurfaces.ts` line 533).

### Money › Overview (#2237)

Money › Overview (`/budget/overview`, route id `budgetOverview`, `client/src/pages/BudgetOverviewPage/`,
h1 "Money") answers "Will the money last?". Its order: the **headline** (`MoneyFigure`: Left to spend,
verdict, range worst … best, "How is this calculated?" with the capped grants), the **facts**
(`SummaryStrip columns={5}`: Funding total, Expected cost and Expected grants as `static` facts, Paid →
Invoices, Still to pay → Invoices, both `routeUrl('invoices')` whose default chip is To pay; #2238), the **funding rows** (`FundingSection`: "Allocated x
of y" with a bar per source, over-allocation only) and the **breakdown** (`CostBreakdownTable`). The page ⋯
holds Print (expands every breakdown row, `usePrintExpansion`, with a one-line settings summary) and
"Budget overview for the bank" → `routeUrl('bankReport', undefined, { type: 'budget-overview' })`; the
report wizard applies the preset once (`useReportPreset`, #2243). The landing rule is the pure
`resolveReportPreset`. Every in-app bank-report entry sends `type`:

- a valid `type` with a known `sourceId` opens step 3;
- with an unknown `sourceId` it opens step 2 with an error;
- a `type` alone opens step 3 when exactly one bank loan or credit line is not `closed`, else step 2;
- no valid `type` keeps step 1.

There is no Add menu (the New menu covers
it, `createEntries.ts`).

- **Data.** `GET /api/budget/overview` (`money`; `overview.subsidySummary` is not read here) and
  `GET /api/budget/breakdown` (contract 25). Every figure is the money service's; the client only picks a
  scenario and sums nothing it shows as a fact.
- **Breakdown settings** live in the URL (`useBreakdownSettings`, `replace` writes, absent = default):
  `?by=area|type|category|source`, `?paymentStatus=paid|outstanding` (Payment All / Paid / Not yet paid),
  `?estimate=low|high` (Show estimates at; Expected is the default), `?grants=1` (Grants and After grants
  columns) and `?deselectedSources=` (the funding-source filter). Only the last one refetches; the
  others select from the one response (`breakdownSettings.ts`, `breakdownTree.ts`).
- **Surfaces.** A table from 768 px of the card's own width (`@container`) and a drill-down list below,
  both from one tree (area › task/purchase › cost line, plus "Without a task" and "Not yet split", so the
  total equals the facts). Cost-line rows carry the shared cost-line state chip and the funding source.
- **Funding-source filter** uses `ObjectListFiltersPanel` ("Funding source n of N" chip; at least one
  source stays selected).

**Shared components introduced or extended** (Component Reuse Policy in CLAUDE.md):

- **`MoneyFigure`** (`components/MoneyFigure/`): the headline money figure card — label heading
  (`headingLevel`, `labelSuffix`), the figure alone in its element (`figureKind` → `data-figure`,
  `negative`, null → en dash named by `noFigureLabel`), `verdict` slot, `range`, `detail` and an optional
  "How is this calculated?" disclosure (`explanation`). All text via props. Later used by Financing (4.10).
- **`SummaryStrip`** gains `columns` (4 default, or 5) and the `static` fact kind (Detail template).
- **`ObjectListFiltersPanel`** gains `labels.title`, `buttonSuffix` and `panelFooter` (Object list).
- **`CostBreakdownTable`** (`components/CostBreakdownTable/`) is rebuilt on contract 25:
  `BreakdownToolbar`, `BreakdownTableView`, `BreakdownDrillList`, `breakdownSettings.ts`,
  `breakdownTree.ts`.

### Areas & Trades (Structured Dimensions)

See [ADR-028: Areas & Trades](ADR-028-Areas-Trades-Structured-Dimensions) for detailed rationale.

EPIC-18 replaces the generic tagging system with two purpose-built dimensions:

**Areas** — hierarchical spatial organization of the construction project. Areas represent physical locations (e.g., "Ground Floor > Kitchen > Island") using a self-referencing `parent_id` with arbitrary nesting depth. Each work item and household item belongs to at most one area (M:1, nullable). Areas enable cost breakdowns by location ("how much did the kitchen cost?").

**Trades** — flat craft/skill classification. Trades represent the kind of work performed (e.g., "Plumbing", "Electrical"). Trades are assigned to vendors (not directly to work items). A work item's trade is derived transitively via `work_items.assigned_vendor_id -> vendors.trade_id`. This avoids denormalization while enabling trade-based cost analysis.

**Area management (#2218)**: areas are managed on the Areas index (`/areas`, route `areas`, NavConfig
secondary group), not in Settings; Project setup keeps a pointer row to it. One request,
`GET /api/areas?include=counts`, returns each area's **direct** counts and the client rolls them up over
the subtree (API Contract › EPIC-21 contract 10), so blocked deletes are known before the user confirms
and `GET /api/delete-impact/area/:id` stays effects-only. Order is saved per sibling group
(`PATCH /api/areas/reorder`); create and move append among the target siblings. `DELETE /api/areas/:id`
returns an Undo token whose restore snapshot re-inserts the subtree and re-links its photos (contract 11 ›
Delete snapshots).
Since #2251 every area name in the tree is a `NavAnchor` to its Area page (`routeUrl('area', { id })`,
origin state, test id `area-name-link-‹id›`), and the tree has an **Expected cost** column from
`include=counts` `expectedCost` (`{ own, subtree }`, computed by `moneyService.getAreaMoneyFigures`, never
by the client): a quiet row ("Whole floor (no room)") shows `own`, the items booked on the area itself;
every other row shows `subtree`, the area and its descendants (the Money › Overview by-area figure); 0
shows a muted "None".
**Area-tree utilities.** `client/src/lib/areaTree.ts` is the one shared model of the Areas tree:
direct counts and `computeRollups`, quiet rows (`quietKindForDepth`, `quietId`), `buildAreaTreeRows`,
`areaPath`, `subtreeIds`, `filterAreas` and sibling-name checks. Consumers: the Areas index
(`AreasPage`), the Area page (context rows), the Photos page (`?areaId=` filter) and the
area ObjectForm. It moved there from `pages/AreasPage/areaTree.ts` (#2251 review): pages never import a
sibling page's module. `client/src/lib/areaTreeUtils.ts` is the older, separate depth-first `buildTree` /
`getAncestorPath` used by `EntityPicker`, the Timeline and `photoSpots`.

**Trade management (#2213)**: trades are managed in the Trades sheet of the Companies page
(`/companies?trades=1`; `trades` is in the `companies` route's `carries`), not in Settings. The sheet
creates, renames, merges (`POST /api/trades/:id/merge`: the duplicate's companies move to the kept
trade, then the duplicate is deleted; no Undo) and deletes (blocked while companies use the trade).
Renaming a built-in trade, budget category or household-item category clears its `translation_key`, so
the typed name shows in every locale. Translated trade names exist only in the client, so text search
over companies (`GET /api/vendors` `q`, `GET /api/search`) takes a client-resolved `tradeIds` list
that the server ORs into the match.
`color`, `description` and `sort_order` stay in the schema and the API but no view renders the colour or
description and no screen edits the three: before #2213 the colour was shown only as a swatch in the
Settings Trades tab itself, so hiding it removes no capability. Trades are listed A–Z by translated name,
client-side. A future view that wants trade colour must add an editor back with it.

**Vendor assignment**: Work items support direct vendor assignment via `assigned_vendor_id`, mutually exclusive with `assigned_user_id` (enforced by CHECK constraint). This models the distinction: either you do the work yourself, or a contractor does.

**Removed**: `tags`, `work_item_tags`, `household_item_tags` tables. The `vendors.specialty` free-text field is replaced by `vendors.trade_id` FK. The `household_items.room` free-text field is replaced by `household_items.area_id` FK.

### Static Asset Serving

- In production, Fastify serves the Webpack-built client from `client/dist/`
- SPA fallback: any non-`/api/` route serves `index.html`
- In development, Webpack dev server (port 5173) proxies `/api/*`, `/oauth/*`, `/.well-known/oauth-*`
  and `/mcp` to Fastify (port 3000) (`client/webpack.config.cjs`, `pathFilter`; the OAuth and MCP paths
  since #2422). `/connect` is a client route and stays with the history fallback. To try MCP and the
  OAuth flow under `npm run dev`, set `EXTERNAL_URL=http://localhost:5173` and `SECURE_COOKIES=false`:
  the issuer must be the dev server's origin, because Fastify on port 3000 answers `/connect` with a JSON
  `404` (it serves no SPA in development), and an `http` issuer is accepted only with
  `SECURE_COOKIES=false` (ADR-043 §2).

## Configuration

All configuration is via environment variables:

### Core

| Variable       | Default                    | Description                                              |
| -------------- | -------------------------- | -------------------------------------------------------- |
| `PORT`         | `3000`                     | Server port                                              |
| `HOST`         | `0.0.0.0`                  | Server bind address                                      |
| `DATABASE_URL` | `/app/data/cornerstone.db` | SQLite database file path                                |
| `LOG_LEVEL`    | `info`                     | Pino log level                                           |
| `NODE_ENV`     | `production`               | Environment (production/development)                     |
| `CURRENCY`     | `EUR`                      | ISO 4217 currency code for display (e.g., EUR, USD, CHF) |

### Authentication & Sessions

| Variable                 | Default      | Description                                                                           |
| ------------------------ | ------------ | ------------------------------------------------------------------------------------- |
| `SESSION_DURATION`       | `604800`     | Session lifetime in seconds (default: 7 days)                                         |
| `SECURE_COOKIES`         | `true`       | Set `Secure` flag on cookies; set to `false` for local dev without TLS                |
| `TRUST_PROXY`            | `false`      | Trust `X-Forwarded-*` headers from a reverse proxy                                    |
| `AUTH_RATE_LIMIT_MAX`    | `20`         | Login endpoint: max requests per IP per window; also the max failed credential attempts: API tokens (`cst_`, #2394), OAuth access tokens (`csat_`) and `POST /oauth/token` grants (ADR-043) |
| `AUTH_RATE_LIMIT_WINDOW` | `15 minutes` | Time window for `AUTH_RATE_LIMIT_MAX`: login and failed credential attempts (`ms`-library format, e.g. `15 minutes`, `1h`) |
| `OIDC_ISSUER`            | (none)       | OIDC provider issuer URL                                                              |
| `OIDC_CLIENT_ID`         | (none)       | OIDC client ID                                                                        |
| `OIDC_CLIENT_SECRET`     | (none)       | OIDC client secret                                                                    |
| `OIDC_JIT_PROVISIONING`  | `false`      | Opt-in: create a `member` account when an OIDC sign-in matches no account             |
| `EXTERNAL_URL`           | (none)       | Public base URL (e.g., `https://cornerstone.example.com`); OIDC callback origin; OAuth issuer for MCP (ADR-043) |
| `MCP_ENABLED`            | `true`       | Serve `/mcp` and the OAuth endpoints; active only with a usable `EXTERNAL_URL`, else inactive with a startup log line (ADR-043 §2). `false` turns it off |

OIDC is enabled when `OIDC_ISSUER`, `OIDC_CLIENT_ID`, and `OIDC_CLIENT_SECRET` are all set — **three**
variables, not four (`server/src/plugins/config.ts`, `oidcEnabled`). If any of the three is missing,
the OIDC endpoints are unavailable. `OIDC_JIT_PROVISIONING` is not part of enablement and is inert
while OIDC is disabled. It accepts `true`/`false` (case-insensitive); any other value fails startup.

**The callback URL is not configured through a dedicated environment variable** — there is no
`OIDC_REDIRECT_URI`, and the server never reads one. The redirect URI sent to the provider is derived
per request as `<EXTERNAL_URL>/api/auth/oidc/callback`, falling back to the incoming request's own
origin (`request.protocol` + `request.host`) when `EXTERNAL_URL` is unset. Behind a reverse proxy,
set `EXTERNAL_URL`: **both halves of the fallback are gated on `TRUST_PROXY`** — `request.protocol`
reads `X-Forwarded-Proto` and `request.host` reads `X-Forwarded-Host` only when `TRUST_PROXY=true`,
so with it unset the fallback yields the container's own internal scheme and host, not the public
one. A correct scheme is therefore not sufficient to make the fallback safe. The redirect URI
registered with the OIDC provider must match the derived value exactly.

The login rate limit (`POST /api/auth/login`) is keyed on the client address **after
normalization** — IPv4 addresses key per-address, IPv4-mapped IPv6 addresses are unwrapped to their
dotted IPv4 form, and all other IPv6 addresses are truncated to their **/64 network prefix** so that
an entire IPv6 allocation shares one bucket. Behind a reverse proxy, `TRUST_PROXY=true` is required
for the real client address to be resolved — otherwise every request appears to come from the proxy
and the limit is effectively shared across all clients. The first-user setup endpoint
(`POST /api/auth/setup`) has a separate, fixed limit of 5 requests per 15 minutes and is not
configurable.

Normalization is `@fastify/rate-limit`'s `normalizeIP`. **The invariant is that the rate-limit key is
always `normalizeIP`-normalized, at the same subnet width the plugin is configured with.**
`rateLimitPlugin` satisfies it with an explicit exported generator —
`rateLimitKeyGenerator(request) => normalizeIP(request.ip ?? 'unknown', IPV6_SUBNET)` — and passes
that same `IPV6_SUBNET` constant (`64`) as the plugin's `ipv6Subnet` option, so the two cannot drift.
The override is required, not stylistic: `request.ip` is typed `string` but is genuinely `null` when
the socket has no address metadata (and `normalizeIP` dereferences its argument, so an unguarded call
turns every rate-limited endpoint into a `500`), and the library applies its own normalization only
when `keyGenerator` is the exact `defaultKeyGenerator` reference — any custom generator is invoked
without a subnet argument and must therefore call `normalizeIP` itself. A generator that returns
`request.ip` verbatim skips the /64 truncation and lets an attacker rotate addresses within their own
prefix to bypass the limit; that regression was **CVE-2026-15144** (issue #1995). Hand-rolling
`X-Forwarded-For` / `X-Real-IP` parsing inside the generator is also unnecessary, since `TRUST_PROXY`
already makes `request.ip` reflect those headers. See
[API Contract → Rate-Limit Key](API-Contract#rate-limit-key) for the per-form key table and the full
list of invariants any change to `rateLimitKeyGenerator` must preserve.

### Paperless-ngx

| Variable              | Default | Description                                                                        |
| --------------------- | ------- | ---------------------------------------------------------------------------------- |
| `PAPERLESS_URL`       | (none)  | Base URL of the Paperless-ngx instance (e.g., `http://paperless:8000`)             |
| `PAPERLESS_API_TOKEN` | (none)  | API authentication token for Paperless-ngx (obtain from Paperless-ngx admin panel) |

Paperless-ngx integration is enabled when both `PAPERLESS_URL` and `PAPERLESS_API_TOKEN` are set. If either is missing, all `/api/paperless/*` endpoints return 503.

### Backup & Restore

| Variable           | Default    | Description                                                                       |
| ------------------ | ---------- | --------------------------------------------------------------------------------- |
| `BACKUP_DIR`       | `/backups` | Backup destination directory (must not be app data directory or its subdirectory) |
| `BACKUP_CADENCE`   | (none)     | Cron expression for automatic backups (e.g., `0 2 * * *` for daily at 2 AM)       |
| `BACKUP_RETENTION` | (none)     | Maximum number of local backups to retain (oldest deleted); uploads do not count  |
| `BACKUP_UPLOAD_MAX_SIZE_MB` | `20480` | Maximum size of an uploaded backup in MB (#2405) |

Backups are always enabled. `BACKUP_DIR` defaults to `/backups` (an empty value is treated as unset and falls back to the same default); mount a volume at `/backups` (or point `BACKUP_DIR` elsewhere) to keep archives outside the container. A `BACKUP_DIR` equal to or inside the app data directory fails config validation at startup. There is no "not configured" state and no enablement flag: the `/api/backups/*` handlers have no 503 path, and a backup directory that cannot be created or written fails the backup itself with a 500 when it runs. `BACKUP_CADENCE` alone controls whether the in-process scheduler runs; without it, backups are manual only. Automatic scheduling uses `node-cron` (in-process, no external cron dependency).

Backups are `.tar.gz` archives in format v2 ([ADR-037](ADR-037-Backup-Archive-Format-And-In-Place-Restore)): the app data directory under its top-level folder, with a consistent SQLite `backup()` snapshot as the **only** database and a `cornerstone-backup-manifest.json` naming it. The live database and its `-wal`/`-shm`/`-journal` sidecars, stray snapshots, the restore-reserved names (`.restore-*`, `.pre-restore-*`, `lost+found`) and, from #2221, the photo trash (`.trash/` under the photo storage directory) are excluded. Archives written before v2 still restore, preferring their own consistent snapshot over the live copy they also contain.

Restore never renames the data directory, which is a `VOLUME` mount point in the container. It extracts into `.restore-staging-<ts>/` **inside** the data directory and validates the staged database (integrity check, `_migrations` present, migration level not newer than the running code) and runs its pending migrations while the live database stays open; any rejection is logged as `RESTORE_FAILED`, staging is removed and the server keeps serving the old data. It then closes the database and swaps the directory's contents with same-filesystem renames: originals into `.pre-restore-<ts>/`, staged entries into place. A three-phase marker (`.restore-state.json`: `moving-aside`, `moving-in`, `swapped`) lets startup recovery in the db plugin finish or roll back a swap interrupted by a crash, and an invalid marker fails startup rather than guessing. On success the moved-aside originals are deleted (no undo copy is kept) and the process exits with code 0; a failed swap is rolled back and the process exits with code 1. Restore is a full replacement: files added since the backup, including photos, are removed.

**Download and upload (#2405, [ADR-042](ADR-042-Backup-Download-And-Upload)).** Admins can download any listed backup and upload one made elsewhere. The file name marks an upload (`cornerstone-upload-…`). The archive is checked while it streams to a hidden directory in `BACKUP_DIR`, and it is listed only when the archive and its database pass. Conventions:

- **Every archive is read through the shared entry check** (regular files and directories only).
- **The server process never opens an uploaded database before it is checked.** The check runs in a child process with time and memory limits (`backupCheckRunner.ts`, `backupCheckChild.ts`). Keep the imports of the child small.
- An uploaded database must have exactly the schema that the migrations build. Its photo rows are checked, and its sessions, API tokens and DAV tokens are removed. **A new table or column that holds a credential, or a stored value that becomes a path or a header, must be added to that step.**
- **A released migration file is never edited, and the schema changes only through migrations.** Otherwise genuine backups are refused as uploads (ADR-042 §5). Migrations remove triggers only with `DROP TRIGGER IF EXISTS`.
- Snapshots contain no sessions (`VACUUM INTO` a new file), and every restore deletes all sessions.
- Home › Check backups and `BACKUP_RETENTION` count local backups only.
- Create, download, upload, delete and restore each write one info log line with the user id and the file name.

**Restart policy requirement:** the container must run with `restart: unless-stopped` (as `docker-compose.yml` ships) or `always`. `on-failure` does not restart after the exit code 0 of a successful restore, and a container without a restart policy stays stopped. **Limitation:** a `PHOTO_STORAGE_PATH` outside the app data directory is neither backed up nor restored. A restore temporarily needs free space on the data volume of about the extracted archive size.

### Diary Drafts

| Variable                     | Default | Description                                                                                                                                               |
| ---------------------------- | ------- | --------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `DIARY_DRAFT_RETENTION_DAYS` | `30`    | Number of days a draft diary entry can sit untouched before the daily orphan-cleanup job hard-deletes it (and its photos). Set to `0` to disable cleanup. |

**`DIARY_AUTO_EVENTS` — removed (#2223).** System events are always written. A deployment that still sets the variable (any value) starts normally and logs one warning that it has no effect (ADR-040 §8).

The orphan cleanup job is a `node-cron` task that runs daily at `03:00` server time (in-process, sharing the scheduler pattern with `backupService`). It deletes diary entries where `status = 'draft' AND updated_at < datetime('now', '-N days')`. Photo cascade uses the existing `deletePhotosForEntity` path. See ADR-022 for the full draft model.

### Settings › Integrations (#2217)

Every variable above is read once at start (`server/src/plugins/config.ts`) and cannot be changed from the
app. **Settings › Integrations** (`/settings/integrations`, route `settingsIntegrations`, admin only) is the
read-only status board for them and **the only screen that shows environment-variable names** (AC5 of
#2217; an E2E grep enforces it). Every other screen says what is unavailable in plain words and, for
admins, links to the matching card (`routeUrl('settingsIntegrations')` + `#paperless`,
`#automatic-backups`, …).

- **Two calls, no waiting on outside services.** The page reads `GET /api/settings/integrations`
  (config only, no network, admin only; API Contract › EPIC-21 contract 9) for every card, and
  `GET /api/paperless/status` (5 s cap) only for the Paperless Connected / Can't connect chip and its
  "Check again". AI and single sign-on are never probed.
- **No secrets reach the browser.** Tokens, keys and client secrets are never returned, not even as an
  "is set" flag. Outside service addresses are reduced to their host on the server; the public address
  (`EXTERNAL_URL`) is shown in full without user info. The client renders only what the endpoint returns.
- **One source for variable names.** The `env` lists come from the server next to the config parser, so
  a renamed variable cannot leave a stale name on the page.
- **Photo upload limit.** Uploads are capped at `min(PHOTO_MAX_FILE_SIZE_MB, 50)` MiB: the multipart
  plugin's 50 MiB hard cap (`server/src/app.ts`) also bounds the configured value. A value above 50 logs a
  startup warning (#2217). The page shows the effective limit.

## Deployment

- Single Docker container built from a multi-stage Dockerfile
- Production image uses DHI (Docker Hardened Images) Alpine with a non-root user
- SQLite data persisted via a Docker volume at `/app/data/`
- HTTPS handled by an upstream reverse proxy (nginx, Traefik, Caddy, etc.)
- Health check endpoints: `GET /api/health` (liveness) and `GET /api/health/ready` (database query on every call, plus a password-hashing self-check that runs once per process and caches only a success). The image's `HEALTHCHECK` probes `/api/health/ready` every 30 s.

## Development Environment Constraints

### Sandbox Memory Limitation (4 GB RAM)

The development sandbox environment has only **4 GB of total RAM**. This is insufficient to run the full Jest test suite (34+ test files across 3 workspaces) with default parallelism settings. Each jsdom worker loads React, react-dom, react-router, and testing-library, consuming approximately **200--300 MB per worker**. With Jest's default worker count (number of CPU cores minus one), the suite exhausts memory and the Node.js process is killed by the OOM reaper.

### Mitigations Applied

The following flags have been applied to all three test scripts (`test`, `test:watch`, `test:coverage`) in the **root `package.json`**:

| Flag                      | Value   | Purpose                                                                                                  |
| ------------------------- | ------- | -------------------------------------------------------------------------------------------------------- |
| `--max-old-space-size`    | `2048`  | Caps the V8 heap at 2 GB (Node.js flag), preventing a single process from consuming all available memory |
| `--maxWorkers`            | `2`     | Limits Jest to 2 parallel workers instead of auto-detecting CPU cores                                    |
| `--workerIdleMemoryLimit` | `300MB` | Recycles any Jest worker whose memory exceeds 300 MB, preventing unbounded heap growth from jsdom leaks  |

Example of the current `test` script:

```
node --max-old-space-size=2048 --experimental-vm-modules node_modules/.bin/jest --maxWorkers=2 --workerIdleMemoryLimit=300MB
```

**These flags do not affect production** -- they only apply to the development test runner. The `--experimental-vm-modules` flag is required for ESM support in Jest and is unrelated to the memory constraint.

### Impact

- **Slower test runs**: With only 2 workers, the full suite runs sequentially across fewer processes. Wall-clock time is roughly 2-3x longer than it would be with `--maxWorkers=auto` on a machine with 4+ cores.
- **Worker recycling overhead**: The `--workerIdleMemoryLimit` flag causes Jest to terminate and respawn workers mid-run, adding per-recycle overhead (approximately 1-2 seconds each time).
- **No functional impact**: All tests produce the same results regardless of worker count or memory limits. Coverage numbers are unaffected.

### Reversal Plan

When the sandbox memory increases (8 GB or more), revert the memory-constrained test scripts in the **root `package.json`** to their ideal configuration:

**Current (constrained):**

```json
"test": "node --max-old-space-size=2048 --experimental-vm-modules node_modules/.bin/jest --maxWorkers=2 --workerIdleMemoryLimit=300MB",
"test:watch": "node --max-old-space-size=2048 --experimental-vm-modules node_modules/.bin/jest --watch --maxWorkers=2 --workerIdleMemoryLimit=300MB",
"test:coverage": "node --max-old-space-size=2048 --experimental-vm-modules node_modules/.bin/jest --coverage --maxWorkers=2 --workerIdleMemoryLimit=300MB"
```

**Target (unconstrained):**

```json
"test": "node --experimental-vm-modules node_modules/.bin/jest",
"test:watch": "node --experimental-vm-modules node_modules/.bin/jest --watch",
"test:coverage": "node --experimental-vm-modules node_modules/.bin/jest --coverage"
```

Changes to make:

1. **Remove** `--max-old-space-size=2048` from all three scripts (let V8 use its default heap limit)
2. **Remove** `--maxWorkers=2` from all three scripts (let Jest auto-detect the optimal worker count)
3. **Remove** `--workerIdleMemoryLimit=300MB` from all three scripts (or raise to `512MB` if jsdom memory leaks are still a concern)
4. **Keep** `--experimental-vm-modules` -- this is required for ESM support and is unrelated to memory

## UX Restructure (EPIC-21)

**Implemented.** Every EPIC-21 story through the wiki pass (#2262) is merged: the route map, `routeUrl()`,
generated redirects and NavConfig (#2201; see Frontend Conventions › Route map), page identity
(#2202–#2204), the sidebar and the phone/tablet shell (#2205–#2208), the grammar foundations (#2209), the
money and attention services (#2228, #2229), the detail and list templates (#2233–#2236) and the pages
built on them (#2237–#2252). The ADRs below record the design and its deviations. The UX/IA restructure ("one home per thing", owner-validated 2026-10-07) is
tracked as one epic, EPIC-21 (UX restructure, [#2190](https://github.com/steilerDev/cornerstone/issues/2190)), delivered in phases with a single `beta` → `main` promotion
at the end. Its architecture:

| Record | Decides |
| --- | --- |
| [ADR-038: Information Architecture v2](ADR-038-Information-Architecture-v2) | The sidebar is the navigation (no tab rows on Tasks, Money, Settings; views show under their section while inside; title menu on phones and tablets); a shared **route map** (`shared/src/routes/`) plus a client **NavConfig** as the single route source, used by the server's vCard/iCal writers too; **today's URLs are kept**, old URLs redirect in one hop, externally stored URLs are permanent; the reachability rule (≤ 2 clicks) and the click-counting rule |
| [ADR-039: One Money Service](ADR-039-One-Money-Service) | **Implemented**: server #2228, figure surfaces #2230–#2251 (see Key Architectural Patterns › Money service). One server module computes every money figure; "Left to spend" with range and the **strict verdict** (Over budget whenever the figure is below zero, no "Tight"); grants as a capped percentage of explicitly listed items; a closed money-label registry |
| [ADR-040: System Events](ADR-040-System-Events) | Events stay in `diary_entries` but carry versioned parameters in `metadata`, are de-duplicated at write time (incl. A→B→A inside the Undo window), render client-side in the UI language, leave the diary for History; a data-only backfill; exact repeats collapse on display; nothing is deleted |
| [Route Map](Route-Map) | Every current URL and where it lands |
| [API Contract › EPIC-21](API-Contract#epic-21-ux-restructure-contracts) | The plan's 18 contracts plus 2a and 19–26 (added by the stories that needed them, e.g. 24 Home aggregates by #2230), each marked Implemented or Not implemented (12, 15: superseded) with its plan story and security-review need |

Constraints that hold for the whole epic: **no schema change** (owner decision Q3; ADR-040 and contract
18 add data-only migrations), **no real household data** in the repository, issues, PRs or this wiki
(Q18; synthetic fixtures and examples only), and every story keeps the app coherent on `beta`.

## Schema & API Contract

The database schema and API contract evolve incrementally as each epic is implemented. See:

- [Schema](Schema) -- current database schema documentation
- [API Contract](API-Contract) -- current REST API specification

---

## Deviation Log

This log records where the page drifted from the implementation and how the drift was resolved. It
carries two payloads: what is true now, and what we previously believed and how we got it wrong. Only
the second justifies keeping a log instead of a changelog.

**Corrections are made forward.** The **Deviation** cell of an existing row — the observation — is
immutable. Once entries can be silently rewritten, no reader can tell whether a claim was ever made,
and an instrument built to catch recurring drift starts erasing its own misses. When a row turns out
to be wrong, append to its **Resolution** cell, leading with `Correction to the observation above:`,
and name the wrong claim, state what is actually true, and cite the source. A wholly spurious entry is
**withdrawn** in its Resolution, never deleted. Typographical fixes and cell re-padding are editable
in place.

| Date       | Page Section                                                         | Deviation                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                    | Resolution                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                              |
| ---------- | -------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 2026-08-04 | Environment Variables (Auth)                                         | The login rate-limit paragraph said the limit "is keyed on the client IP", presenting the raw address as the bucket key. That was never accurate for IPv6 under `@fastify/rate-limit` 11.2.0, whose default `keyGenerator` normalizes `request.ip` (IPv4-mapped unwrapping plus /64 truncation). The wording also invited the CVE-2026-15144 regression (issue #1995): a custom `keyGenerator` returning `request.ip` verbatim reads as a faithful implementation of the documented behaviour while silently removing the /64 grouping that prevents bypass via address rotation within an attacker's own prefix.            | Wiki was outdated and misleading; code (after PR #1998, refined in PR #1999) is correct. Rewrote the paragraph to describe the normalized key (IPv4 per-address, IPv4-mapped unwrapped, other IPv6 truncated to the /64 prefix), noted that hand-rolled `X-Forwarded-For`/`X-Real-IP` parsing is redundant under `TRUST_PROXY`, and cross-linked the API Contract's "Rate-Limit Key" table. The first pass of this entry stated that `rateLimitPlugin` intentionally defines no `keyGenerator`; PR #1999 invalidated that, since an explicit override is required — `request.ip` is typed `string` but can be `null` at runtime (`normalizeIP` dereferences it, producing a `500`), and the library applies its own normalization only for the exact `defaultKeyGenerator` reference, so a custom generator must call `normalizeIP` itself. The paragraph now documents `rateLimitKeyGenerator` (`normalizeIP(request.ip ?? 'unknown', IPV6_SUBNET)`, with the same `IPV6_SUBNET` passed as the plugin's `ipv6Subnet` so the two cannot drift) and why the override exists. Source of truth: `normalizeIP`/`defaultKeyGenerator` and the generator-identity gate in `@fastify/rate-limit` 11.2.0 (`defaultIPv6Subnet = 64`), and `server/src/plugins/rateLimitPlugin.ts`. This Deviation Log table did not previously exist on this page and was created by this entry. |
| 2026-08-05 | Key Architectural Patterns                                           | **The wizard tier-factory convention was never documented anywhere.** The `freshXTier()`-spread rule in `wizardReducer.ts` — adding a field to a tier interface is a compile error in its factory, so no reset path can silently forget it — was introduced in #1947 to close a hazard that had already produced three defects (#1943, #1946, and the one #1947 was raised for), but existed only as code comments. A reviewer on PR #2010 (#1973) had to reconstruct it from the reducer to judge whether `DISCARD_EDITS`'s new `hiddenColumns: state.hiddenColumns` write was drift or a deliberate exception.             | Wiki was silent; code is correct. Added a **"Multi-step wizard state: tier factories"** subsection stating the convention, the rule that tier membership is decided by reset lifecycle rather than by topic, the single deliberate `DISCARD_EDITS` opt-out with the explicit limit that a **second** opt-out must trigger a tier split rather than another exception, and the per-run-state vs `user_preferences` boundary that R5 of #1973 settled.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                    |
| 2026-08-06 | Authentication & Sessions                                            | The **Authentication & Sessions** table documented an `OIDC_REDIRECT_URI` variable that `server/src/plugins/config.ts` never reads, and the sentence below it claimed "OIDC is enabled when all four OIDC variables are set". The gate is three variables (`config.ts:142`: `oidcEnabled = !!(oidcIssuer && oidcClientId && oidcClientSecret)`), and the callback URL is not configurable at all — it is derived per request from `EXTERNAL_URL`, which the table did not list. An operator would set a variable that has no effect, or suspect a misconfiguration after correctly setting the three real ones.              | Wiki was outdated; the code is correct (issue #1992, the tracked follow-up flagged in the API Contract's Deviation Log by PR #1989). Removed the `OIDC_REDIRECT_URI` row and put `EXTERNAL_URL` in its place, restated the gate as three variables, and added a paragraph explaining that the redirect URI is derived per request as `<EXTERNAL_URL>/api/auth/oidc/callback`, falling back to `request.protocol` + `request.host` when `EXTERNAL_URL` is unset (and that those honour `X-Forwarded-*` only under `TRUST_PROXY=true`). Source of truth: `server/src/plugins/config.ts:137-142` and `server/src/routes/oidc.ts:45`. Wiki-only change; no production code touched. The mirrored correction on the API Contract page is recorded in that page's own Deviation Log.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                          |
| 2026-09-28 | Paperless-ngx Integration                                            | The **API version pinning** paragraph stated that upstream requests send `version=5`. Current Paperless-ngx accepts only versions 9 and 10 and rejects anything else with 406, so the documented pin (which matched the code) meant the integration failed on every JSON call.                                                                                                                                                                                                                                                                                                                                               | Wiki and code were both outdated (issue #2097). The paragraph now states the `version=10` pin via the `PAPERLESS_API_VERSION` constant, the 406 to `502 PAPERLESS_ERROR` mapping, and that binary passthroughs send no `Accept` header. It links to ADR-015 §5, which holds the details and its own Deviation Log entry.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                |
| 2026-09-30 | Authentication & Sessions                                            | The OIDC bullet said "Automatic user provisioning on first login". Issue #1865 removed provisioning (an open provider such as Google let anyone self-register) and replaced the email-conflict rejection with verified-email linking.                                                                                                                                                                                                                                                                                                                                                                                        | Deliberate design change recorded in ADR-035; bullet rewritten. Source of truth: `server/src/routes/oidc.ts`, `server/src/services/userService.ts`.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                     |
| 2026-09-30 | Environment Variables (Backup & Restore)                             | Issue #2023. The table gave `BACKUP_DIR` no default and the paragraph said backups are enabled only when it is set, with all `/api/backups/*` endpoints returning 503 otherwise. `server/src/plugins/config.ts` defaults `BACKUP_DIR` to `/backups` (empty string also falls back), so `backupEnabled` is always `true` and the 503 is unreachable.                                                                                                                                                                                                                                                                          | User decision 2026-09-30 (issue #2023 AC4): code is right, docs were wrong. Default set to `/backups`; paragraph now says backups are always enabled, that `BACKUP_CADENCE` alone gates the scheduler, that an in-data-dir `BACKUP_DIR` fails at startup, and that the `503 BACKUP_NOT_CONFIGURED` guard is retained only defensively. Mirrored on the API Contract page's Deviation Log.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                               |
| 2026-09-30 | Key Architectural Patterns (Multi-step wizard state: tier factories) | Issue #2014 finding. The subsection said "One deliberate opt-out exists" (`hiddenColumns` in `DISCARD_EDITS`). The reducer has two more post-spread write-backs on the same tier, both older than the tier-factory convention (from the `useReducer` refactor, 217cb408): `SELECT_SOURCE` restores `aiError` unconditionally, and `DISCARD_EDITS` restores it when `aiRequestId === null`. The 2026-08-05 entry above wrote the section from the `hiddenColumns` exception alone and missed both. A reader who counted write-backs would conclude the "second opt-out means split the tier" limit had already been exceeded. | Wiki was incomplete; code is correct. Decision: `aiError` is an **error-display carve-out**, not a tier-membership opt-out. Its value is owned by the `AI_GENERATION_*` events rather than by a reset lifecycle of its own, and `SELECT_USE_CASE` still clears it. The section now names both write-backs, explains the conditional in `DISCARD_EDITS` (an in-flight request is abandoned by the same spread, so its error is cleared), states the three conditions under which a write-back qualifies as a carve-out, and keeps the one-opt-out limit for tier membership. The reducer comment is updated in the same package to list both write-backs. Source of truth: `client/src/pages/ReportWizardPage/wizardReducer.ts` (`SELECT_SOURCE`, `DISCARD_EDITS`, `AI_GENERATION_*` cases).                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             |
| 2026-10-01 | Authentication & Sessions, Environment Variables (Auth)              | Issue #2142. The OIDC bullet said OIDC "never self-registers", and the env table had no provisioning variable. Accurate until #2142, which adds opt-in provisioning; a decision change, not drift.                                                                                                                                                                                                                                                                                                                                                                                                                           | Decision changed (ADR-035 amendment #2142, homeowner request). Bullet now states the default-off `OIDC_JIT_PROVISIONING` opt-in, its `member`-only scope, the ambiguous-email and empty-`users` refusals, and the no-allow-list risk. Env table gained the row; the enablement paragraph says the flag is not part of the three-variable OIDC enablement. Source of truth: `server/src/plugins/config.ts`, `server/src/services/userService.ts` (`findOrLinkOidcUser`). Mirrored on the API Contract page's Deviation Log.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                              |
| 2026-10-01 | Construction Diary (Immutability rules)                              | The bullet said automatic entries cannot be deleted and did not describe the signature lock. Story #808 allows deleting automatic entries.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                   | Wiki was outdated (#808) and the signature lock changed in #2124. Bullet now states automatic entries can be deleted and that signatures lock an entry only once saved (403 on update, 409 on photo mutations), with drafts fully editable. Source of truth: `server/src/routes/diary.ts`, `server/src/routes/photos.ts`, `isDiaryEntrySignatureLocked` in `@cornerstone/shared`.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                       |
| 2026-10-01 | Construction Diary (Immutability rules)                              | The diary-bundle change (#2124/#2125) switched the six photo mutations on a saved, signed diary entry (upload, `PATCH /:id`, delete, `PATCH /reorder`, annotation `PUT`/`DELETE`) from `409 CONFLICT` to `403 IMMUTABLE_ENTRY`. The bullet, written earlier the same day, said 409.                                                                                                                                                                                                                                                                                                                                          | Decision change (409's generic "may already exist" copy misleads users). Bullet updated. Source of truth: `server/src/routes/photos.ts`.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                |
| 2026-10-01 | Construction Diary (Signatures stored inline)                        | PR #2152 architecture and security review. The bullet said 500 KB, which nothing enforced. The new validation caps signatures at 512 KB.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                     | Bullet now states the enforced rules: `data:image/(png\|jpeg\|webp)`, 512 KB each, at most 10 per entry.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                |
| 2026-10-01 | Construction Diary (Signatures stored inline)                        | Correction to the same-day signature-validation entry: `signerName` was documented as capped at 200 characters after trimming; the enforced cap is 300, because vendor names may be 200 characters and the composed signer name is `vendor (signatory)`.                                                                                                                                                                                                                                                                                                                                                                     | Changed 200 to 300 with that rationale.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                 |
| 2026-10-01 | Tech Stack                                                           | PR #2155 architecture review (#1823, #2138). The Tech Stack table had drifted from the manifests: Playwright said `1.59.x` (`e2e/package.json` pins `@playwright/test` 1.63.0), Drizzle ORM said `0.38.x` (`server/package.json` pins `drizzle-orm` 0.45.3), and Runtime said `24 LTS` while root `engines.node` is now `>=24.11.0` (Babel 8 requires `^22.18.0                                                                                                                                                                                                                                                              |                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                         | >=24.11.0`). CLAUDE.md and the docs-site tech-stack page were corrected in the same PR; this table was missed. | Wiki was outdated; manifests are correct. Set the three rows to `1.63.x`, `0.45.x` and `24 LTS (>= 24.11)`. The floor is enforced by the Dockerfile's `npm ci --engine-strict`; `.nvmrc` and the Docker base tags deliberately stay at the bare major `24`. |
| 2026-10-01 | Backup & Restore                                                     | Issue #2132. The paragraph said `backupEnabled` is always `true` and that the `/api/backups/*` handlers keep a defensive `503 BACKUP_NOT_CONFIGURED` guard that no configuration can reach. The guard, the flag and the error code were dead code.                                                                                                                                                                                                                                                                                                                                                                           | Code changed: `backupEnabled`, its five route guards, the two service guards, `BackupNotConfiguredError` and the `BACKUP_NOT_CONFIGURED` code are removed, and the scheduler is gated on `BACKUP_CADENCE` alone. The paragraph now states there is no "not configured" state, and that an uncreatable or unwritable backup directory fails the backup with a 500. Supersedes the defensive-guard wording of the 2026-09-30 #2023 row. Mirrored on the API Contract page's Deviation Log.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                |
| 2026-10-02 | Backup & Restore                                                     | PR #2168 review, Issue 3 (refs #2132). The paragraph said backups are `.tar.gz` archives of the entire app data directory and that restore replaces the app data directory. Both were true of the code and both were the defect: the archive also held the live `cornerstone.db`, `-wal` and `-shm`, copied non-atomically, and restore used that copy rather than the consistent snapshot; restore renamed `/app/data` (a `VOLUME` mount point, `EBUSY`) and staged under `dirname(BACKUP_DIR)` (`/` for the default, `EACCES` and `EXDEV`). Restore could not succeed in the shipped container.                            | Code fixed and decision recorded in ADR-037 (new). The paragraph now describes archive format v2 (snapshot-only plus manifest, v1 still restorable), in-volume staging with validation while the database stays open, the content swap with its three-phase crash-recovery marker and startup recovery, exit codes 0 and 1, full replacement with no undo copy, the `unless-stopped`/`always` restart-policy requirement, and the outside-`dataDir` `PHOTO_STORAGE_PATH` limitation. Source of truth: `server/src/services/restoreSwap.ts`, `server/src/services/backupService.ts`, `server/src/plugins/db.ts`. Mirrored on the API Contract page's Deviation Log.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                      |
| 2026-10-02 | Authentication (local flow), Deployment (health check) | The local-authentication line said passwords are hashed with argon2id; the server has used `crypto.scrypt` since PR #72 (2026-02-16). The Deployment list named only `GET /api/health`, but the Docker `HEALTHCHECK` probes `GET /api/health/ready`. Found in the #2122 hashing-hardening pass. | Drift, now corrected, plus the #2122 hardening (ADR-010 Amendments: scrypt N = 2^17, legacy N = 2^14 accepted and rehashed on login, readiness self-check cached on success). Both lines rewritten. Mirrored on the API Contract page's Deviation Log. Source of truth: `server/src/services/userService.ts`, `server/src/app.ts`, `Dockerfile`. |
| 2026-10-09 | Diary Drafts (environment variables) | `DIARY_AUTO_EVENTS` is read by the server (`false` suppresses all automatic diary entries) but was never listed on this page. | Drift noted; owner decision at EPIC-21 approval removes the variable in #2223 (system events always written, a stale value has no effect). A Planned-removal note was added under the Diary Drafts table instead of a table row. See ADR-040 §4. |
| 2026-10-10 | Frontend Conventions › Page identity (origin validation, in-app path rule, deep links, title options, `objectNames`) | #2204 (story 0.11c). `readOrigin` had its own path check (starts with `/`, not `//`, no `\`), and the server's `isSafeRedirect` had a different, weaker one that accepted `/\evil.example` (an off-site redirect once a browser reads `\` as `/`). Two rules for the same question had already drifted. Signed-out deep links lost their target (D-13), and local sign-in navigated before `AuthContext` knew the user. | Design change: one shared rule, `safeAppPath`, adds the control-character, `://` and length checks and is now the only check for redirect, `next` and origin paths. Added the deep-link flow (`?next=`, refresh before navigating, SSO `?redirect=`), the `useDocumentTitle` options and the `objectNames` `null` = skip meaning. The rule is also in `.claude/checklists/implementation-checklist.md` › EPIC-21. Mirrored on the API Contract's Deviation Log for the OIDC endpoints. |
| 2026-10-10 | Frontend Conventions › Route map/NavConfig, Sidebar from NavConfig, Page identity (history rules) | #2205 (story 0.12). The page described NavConfig as data only and named `SubNav` (`NavLink replace`) as the tab-row history rule; the sidebar still used `NavLink` prefix matching and ten copied tab arrays plus `ScheduleSubNav` rendered tab rows. Deleting `BUDGET_TABS` alone would have left Funding sources, Grants and the Bank report without a navigation entry until Financing exists. | Added **Sidebar from NavConfig** (rendering, `navHref`, the single-active-entry rule `resolveNavActive`, the no-tab-rows guard) and **interim views** (`interimUntil`) to the NavConfig bullet; the tab-row history rule is gone. Source of truth: `client/src/navigation/{navConfig,navActive,useNavContext}.ts`, `client/src/components/Sidebar/Sidebar.tsx`. |
| 2026-10-10 | Frontend Conventions › Sidebar from NavConfig (History), Page identity (history rules) | #2205 architect review. The history-rules bullet said a sidebar link replaces only when its target equals the current location (React Router `Link` default), and the Sidebar section had no history rule; the code replaces on every switch within the current section from its entry or a view (`replace = isCurrent && active.exact`, ADR-038 §1 rule 8). | Added the History bullet to Sidebar from NavConfig and rewrote the history-rules bullet: replace within the current section from its entry or a view, push from a detail page or into another section. Source of truth: `client/src/components/Sidebar/Sidebar.tsx`, `client/src/navigation/navActive.ts`. |
| 2026-10-10 | Frontend Conventions › Page identity (Placement), App shell and top bar | #2206 (story 1.1). Placement said the breadcrumb row always renders above the page's header row. From #2206 the desktop shell (≥ 1024 px) hosts the row in the top bar's slot. The page also had no section on the shell structure, the bar's sticky position, `--topbar-height`, the shell breakpoint, the `OverflowMenu` entry contract or the shortcut registry. | Design change: Placement now says that `PageBreadcrumbs` portals the row into the bar at ≥ 1024 px when the slot exists and renders it inline otherwise (one instance at any time). Added **App shell and top bar (#2206)**. Source of truth: `client/src/navigation/PageBreadcrumbs.tsx`, `client/src/components/AppShell/AppShell.tsx`. |
| 2026-10-10 | Frontend Conventions › App shell and top bar, Page identity (Placement, Back to origin) | #2207 (story 1.2a). The shell section described the interim phone layout: a drawer sidebar opened by a floating menu button, an overlay, a `display: none` top bar below 1024 px, a CSS breakpoint shared by four stylesheets (one of them `ThemeToggle.module.css`), `div.footerLegacy` with the theme toggle and Log out, and `AppShellPage.needsDrawer()`. Placement said the breadcrumb row renders inline below 1024 px, Back said it is never `history.back()`, and the `OverflowMenu` contract said there is no render-prop trigger. All of that changed with the phone and tablet shell: a mounted (JS) layout switch, compact top bar, bottom bar, More sheet (`Sheet` in `components/Modal/`, role only while open), `NavAnchor`, the compact Back link with its history rule, the title menu (`renderTrigger`, `current`, `bottom-start`), `--shell-bottom-height` and `--touch-target-min`. The section was rewritten in the same PR as the code; the drawer, FAB, overlay, `.footerLegacy` and `ThemeToggle` are gone. |
| 2026-10-10 | UX Restructure (EPIC-21) table, Frontend Conventions › Grammar foundations, Undo snapshots and delete impact | #2209 (story 1.3). The EPIC-21 table said the API Contract holds "the 18 planned contracts (plus 2a)"; #2209 adds contract 19 (`GET /api/delete-impact/:entityType/:id`). The page had no rule for status controls or destructive confirmations, and no description of the in-memory Undo store. | Table row updated. New sections: the StatusMenu + UndoToast and ConfirmDialog rules, and the in-process Undo snapshot store, status event ledger and delete-impact service. ADR-040 W3 implementation deviation is logged on ADR-040. |
| 2026-10-10 | Frontend Conventions › Grammar foundations; Undo snapshots | PR #2285 review round 1. The rule said status changes use StatusMenu with no exception, but create forms (and diary drafts, which are captures not yet created) legitimately set an initial status; the map list lacked grants, funding sources and defects; the Undo paragraph counted seven routes. | Rule narrowed to existing records (create forms and drafts may set an initial status; saved-record edit forms carry no status field). Grant, funding-source and defect maps listed; eight routes (funding sources added). |
| 2026-10-11 | Frontend Conventions › Page identity (title ordering, history rules), App shell and top bar (New placeholder, bottom bar ＋ slot, `Sheet`, `NavAnchor`, `OverflowMenu`, shortcut registry); new section Dialog routes, the New menu and ObjectForm | #2212 (story 1.6). The page described create flows as pages (`/…/new` rendering a create page whose Cancel replaces with the origin), the top-bar New as an inert placeholder, the ＋ slot as a link to `/diary/new`, `Sheet` as bottom-only, and the shortcut snapshot as plain last-wins. | New section documents the dialog-route mechanism (history-state background, `Routes location={display}`, `readBackground` through `safeAppPath`, Cancel/Save/Back history, the POP hold for "Discard changes?"), `CreateMenu`, `ObjectForm`, context pre-fill and `useCreateQuery`. Create Cancel over a background is `navigate(-1)`; New is live; ＋ opens the New sheet; `Sheet` gains `variant="fullScreen"` and the shared `useFocusRestore`; `NavAnchor` gains `state`, `OverflowMenu` gains `controlRef`; fallback shortcuts lose to page shortcuts and shortcuts are off while a modal is open. |
| 2026-10-11 | Frontend Conventions › Dialog routes, the New menu and ObjectForm (context pre-fill, real location) | PR #2287 architect review. The section said each create route's `carries` lists exactly the keys it reads, but `diaryEntryNew` carries `areaId` as well as `date` while `DiaryEntryCreatePage` reads only `date`. It also did not say which location code inside `<Routes location={display}>` must use to build URLs: `AuthGuard` read the display location, so a signed-out deep link to a create URL got `next` = the parent list and lost the dialog and its pre-fill. | `carries` reworded: it lists the keys a route reads and may also reserve keys for a planned surface of the same route (`areaId` for the P2.3 capture screen). Added the rule that anything inside `<Routes location={display}>` that builds a URL from the requested location, `AuthGuard` included, reads the real location through `useRealLocation()` (`navigation/realLocation.ts`), so `next` keeps the full create URL. Source of truth: `client/src/navigation/realLocation.ts`, `client/src/components/AuthGuard/AuthGuard.tsx`, `shared/src/routes/routeMap.ts`. |
| 2026-10-11 | Frontend Conventions › App shell and top bar (Search placeholders, `useFocusTrap`); new section Command search | #2211 (story 1.5). The shell section still described the desktop Search button and the compact search icon as inert placeholders, the page had no description of the command search, and `useFocusTrap` counted `[href]` elements with `tabindex="-1"` as tab stops. | Search is live in both top bars. New section documents `CommandSearchProvider`/`useCommandSearch`, the request keyed by the real location key, mount-only-while-open with the shell root `inert`, the window capture-phase ⌘K listener (`preventDefault()` on every match), the single shell `/` fallback with `data-page-search`, the history rules for item results (`replace` left unset, so the same URL replaces) and "Go to" destinations, `INTERIM_UNTIL`, abort detection by signal, 401 → `refreshAuth()`, focus return and the baseline exemption. `useFocusTrap` skips `tabindex="-1"`. Source of truth: the #2211 spec and `client/src/components/CommandSearch/`. |
| 2026-10-11 | Frontend Conventions › App shell and top bar (More sheet, `Sheet` options), Command search (open state, same-URL close) | PR #2288 architect review. The code drops a command-search request whose key no longer matches during render, which the page did not say; the More and New sheets kept a stale open key, so Back then Forward reopened them (history entries keep their key). `Sheet` gained `hideTitle` and `contentMaxWidth`, and `Modal` `hideTitle` and `variant="palette"`, without a mention. The same-URL bullet implied the location key does not change, but React Router's same-URL replace issues a new key. | Documented the stale-key drop for the search and the sheets (the sheets' fix lands in PR #2288), the new `Sheet`/`Modal` props, and the corrected same-URL note. Source of truth: `client/src/components/AppShell/AppShell.tsx`, `client/src/components/Modal/{Sheet,Modal}.tsx`. |
| 2026-10-11 | Frontend Conventions › Dialog routes, the New menu and ObjectForm; Areas & Trades | #2213 (P1.7). Companies were listed as an interim `?create=1` surface until 5.10b, and the New menu's Company row opened `/companies?create=1`; the section had no way to create an object from a picker outside an ObjectForm. | `companyNew` (`/companies/new`) joins `DIALOG_ROUTE_IDS` (parent `companies`); the Company row opens it as a dialog; `?create=1` on `/companies` is replaced by it. New `CompanyCreateProvider` bullet for picker create. Trade management paragraph added. |
| 2026-10-11 | App shell and top bar › Bar stacking; Frontend Conventions › Grammar foundations (Dialog stacking) | #2213 dev-team-lead review. The bar-stacking note put portaled page menus at the sheet's level (`--z-overlay`) below modals, and the page had no rule for one dialog opened over another: stacked dialogs shared one layer, so which one painted on top depended on DOM position, and nothing said which open dialog handles Escape and Tab. | #2213 adds `dialogLayer.ts` (open-order levels: first dialog keeps its layer, level n at `calc(var(--z-modal) + 2n)`), a stacked `useFocusTrap` (topmost dialog only), and moves the `OverflowMenu` portal and `AnchoredPanel` to `calc(var(--z-modal) + 100)`. Note and new Dialog stacking bullet updated. Source of truth: `client/src/components/Modal/dialogLayer.ts`, `useFocusTrap.ts`, `OverflowMenu.module.css`, `AnchoredPanel.module.css`. |
| 2026-10-16 | Internationalization › Form of address | #2298 introduced an owner rule (informal "du" in German UI text) that no architecture page recorded; the PR first stored it as an unvalidated `_meta.germanAddressForm` string. | Decision recorded: the rule is part of the glossary schema as `_meta.addressForm` (per locale, validated by `glossary.ts`), with the third-party formal exceptions. Source of truth: `client/src/i18n/glossary.json`, `client/src/i18n/glossary.ts`, CLAUDE.md › Internationalization & Translation. |
| 2026-10-18 | Authentication › Frontend auth, Initial Setup Flow (step 5); Command search › Session expiry | PR #2302. The page said only that the app calls `GET /api/auth/me` on start. `AuthGuard` actually ran its own check and treated every failure, including an aborted request, as signed out, and `AuthContext` cleared the user when a refresh failed; the old guard also ignored the context, so the documented search-401 sign-out never happened. Setup step 5 omitted the context refresh the fix adds. | Code fixed by #2302; page now documents the single `AuthContext` check (abort on supersede and unmount), the `status` values, the rule that only `user: null` or a 401 signs out, the guard's retry panel, `signingOut`, and the refresh after setup. Session expiry now holds as written and notes the transient-failure case. Source: `client/src/contexts/AuthContext.tsx`, `client/src/components/AuthGuard/AuthGuard.tsx`, `client/src/lib/authFailure.ts`, `client/src/pages/SetupPage/SetupPage.tsx`. |
| 2026-10-18 | Configuration › Settings › Integrations (new) | #2217 design. The page listed every environment variable but not where an operator can see their effect, and nothing recorded that `PHOTO_MAX_FILE_SIZE_MB` above 50 never takes effect because of the multipart 50 MiB cap in `server/src/app.ts`. | New subsection: the Integrations page as the single place for variable names, the two-endpoint design, the secret rule, the server-side `env` lists, and the effective photo limit with the startup warning #2217 adds. |
| 2026-10-19 | Frontend Conventions › interim page content; Areas & Trades | #2218 (P1.11). The interim-content paragraph named Project setup's Areas card as the current example; nothing said where areas are managed after EPIC-21. | Paragraph updated (no interim page content left; the card is deleted by #2218). New "Area management" paragraph: Areas index, direct counts with client roll-up, sibling-group reorder, append on create/move, delete Undo. |
| 2026-10-19 | Construction Diary (Immutability rules) | #2220 (P2.1, API contract 5). Decision change: a draft's entry type can change until it is saved (ADR-022 §7 superseded). The bullet also never said that any household member may edit a manual entry or that its author never changes. | Bullet updated. Source of truth after #2220: `server/src/services/diaryService.ts`. |
| 2026-10-19 | Undo snapshots and delete impact; Backup & Restore | #2221 design: photo delete becomes undoable (API contract 11 › Photo delete snapshots). Neither paragraph described delete snapshots or a photo trash. | Added the restore-kind snapshots, the `discard` hook and the startup sweep to the Undo bullet, and the `.trash/` exclusion to the backup archive rules. |
| 2026-10-19 | Frontend Conventions › Dialog routes (new `TagCreateProvider` and capture upload engine bullets) | #2221 (P2.2 capture screen). The page documented no client-side persistence and no in-place tag creation; the capture screen adds an IndexedDB-backed upload engine with an app-wide provider and a second App-root create provider. | Bullets added. Source of truth: `client/src/capture/`, `client/src/objectForms/TagCreateProvider.tsx`. |
| 2026-10-19 | Frontend Conventions › `CreateMenu`, Context pre-fill (Diary entry row, `carries` note), new Log now tiles bullet | #2222 (P2.3 entry points). The New sheet gains the Log now tiles and `?start=`; the Diary entry target now accepts `areaId`. The pre-fill table still listed only `date` for Diary entry, and the `carries` note still called `areaId` reserved for a planned capture screen (built in #2221). | Table row and note updated; Log now tiles bullet added. Source of truth: `client/src/navigation/createEntries.ts`, `createQuery.ts`, `components/CreateMenu/`. |
| 2026-10-19 | Frontend Conventions › Openers (context-free openers) | PR #2314 round 2: the Site diary's "Log today" header and empty-state buttons link with `routeUrl('diaryEntryNew')` plus `originStateFor(location)` instead of `useCreateEntryLink`, so a page create context can never set the date. The openers rule allowed only the two hooks or a plain deep-link `href`. | Decision change: context-free openers documented as an allowed form for non-dialog targets, with the Site diary buttons as the only current use. |
| 2026-10-19 | Construction Diary (system events bullet); Diary Drafts (`DIARY_AUTO_EVENTS`) | #2223 design (story 2.4). The page had no note on how system events are rendered or filtered, and the variable note left the startup behaviour after removal open. | Bullet added; variable note states the one-line startup warning (ADR-040 §8). |
| 2026-10-19 | Construction Diary (system events bullet); Diary Drafts (`DIARY_AUTO_EVENTS`) | #2223 implementation spec: rendering goes through the shared `FeedRow`; the list gains `showHidden`/`hiddenCount`; the variable note still read as planned. | Bullet and note updated. |
| 2026-10-19 | Construction Diary (History page, `FeedRow` `actions`); Command search › Destinations (`INTERIM_UNTIL`) | #2224 (story 2.5) serves `/history`. The page described the History API only as a consumer of the display rules, had no note on the History page, its object-filter data source or the reserved `FeedRow` actions slot, and still listed `History` → `history` as a live interim search extra. | Added the History page and `FeedRow` `actions` bullets (object filter: search API plus client-matched grants, no new endpoint); the `History` interim extra is recorded as deleted by #2224. |
| 2026-10-19 | Construction Diary (new Site diary list bullet; History page bullet); Command search (⌘K, `/`, Search everywhere); Frontend Conventions › Grammar foundations (`AnchoredPanel` and SearchPicker) | #2225 (story 2.6). The page had no note on the Site diary list's grouping, row component, drafts or Filters; the Command search bullets named `DiaryFilterBar`, which #2225 retires; `AnchoredPanel` treated a press in a portaled SearchPicker dropdown as an outside press. | Site diary list bullet added (week groups, `FeedGroup`, `FeedRow variant="entry"` via `DiaryEntryFeedRow`, Unfinished row, Filters fed by `GET /api/diary-entries/filter-options`, the seven retired components); History bullet names `FeedGroup` / `DiaryEntryFeedRow`; `DiaryFilterBar` replaced by "the Site diary search field"; new `AnchoredPanel` bullet. Source of truth: `client/src/pages/DiaryPage/`, `client/src/components/FeedRow/`, `client/src/components/Modal/AnchoredPanel.tsx`. |
| 2026-10-19 | Construction Diary (Site diary list bullet) | #2225 review: the entry page's Areas chips cannot link to `routeUrl('area', { id })` while route `area` is planned (P5.7); the bullet did not say where they go meanwhile. | Sentence added: the chips link to the Areas index (`routeUrl('areas')`) as an interim, switched when `/areas/:id` is served. |
| 2026-10-19 | Construction Diary (Photo attachments, Site diary list bullet; new Photos bullet); Undo snapshots; Frontend Conventions › App shell and top bar (new Immersive pages bullet) | #2226 (story 2.7). The page had no section on the Photos page: the 'No area' group, its select mode and bulk tagging, the D-31 group URL, the shared photo details panel, the App-root photo dialogs and the interim `AreaLink` were undocumented, and the shell section had no way for a page to drop the phone bars. | Design change: added the Photos bullet and the Immersive pages bullet, named `AreaLink` beside the entry page's area chips as an interim consumer of route `area`, listed the tag-change Undo under Undo snapshots, and corrected "No new photo endpoints". `PhotoMetadataSidepanel` is retired. Source of truth: `client/src/components/photos/PhotoDetailsPanel.tsx`, `client/src/components/AreaLink/AreaLink.tsx`, `client/src/photos/PhotoDialogsProvider.tsx`, `client/src/hooks/useImmersiveShell.ts`, `client/src/components/AppShell/AppShell.tsx`. |
| 2026-10-19 | Frontend Conventions › App shell and top bar (`useFocusTrap`) | #2226 review. An Escape that closed a dialog over a photo viewer also reached the viewer's own window keydown handler, which closed or left the viewer in the same keystroke; the bullet did not say how an outer handler can tell the trap already handled the key. | Design change: `useFocusTrap` calls `preventDefault()` on the Escape it handles, and outer key handlers (`PhotoViewer`, `SpotViewer`) skip events with `defaultPrevented`. Bullet updated. Source of truth: `client/src/components/Modal/useFocusTrap.ts`, `client/src/components/photos/PhotoViewer.tsx`, `client/src/components/photos/SpotViewer.tsx`. |
| 2026-10-19 | Frontend Conventions › Dialog routes › Capture upload engine (new Leave rule and Camera extras bullets) | #2227 (story 2.8, rapid camera). The engine bullet said only that in-app navigation is never blocked and that `beforeunload` covers memory-only items. It did not record why no in-app blocker exists, the shutter's saving window, the camera's wait-on-exit, or that a draft created after the screen unmounted navigated the user back to the capture page (a latent bug). | Design change: `onShot(frame: Promise<File>)` with `savingCount`, Review (n)/Close waiting for stored shots with a 10 s cap, `beforeunload` extended to saving shots, the dropped in-app leave dialog and why (BrowserRouter has no `useBlocker`; the App-root queue keeps the write), `handleCreated` no longer navigating once unmounted, and the 8 MP low-resolution hint. Source of truth: `client/src/components/RapidCamera/RapidCamera.tsx`, `client/src/components/RapidCamera/resolution.ts`, `client/src/components/diary/CaptureScreen/useCapturePhotos.ts`, `client/src/components/diary/CaptureScreen/CaptureScreen.tsx`. |
| 2026-10-19 | Key Architectural Patterns (new "Money service" subsection); UX Restructure (ADR-039 row) | #2228 (story 3.1). The page had no section on where money figures come from; ADR-039 was listed as planned only, and five grant computations lived in four services. | New subsection: engine/service split, one engine call per request, integer cents, largest-remainder pro rata, scenario naming, the shared helpers (Ready to submit = `getDrawDownSet`, Still to pay = `computeOpenAmounts`), and the rule that a new money figure is added to the money service, never computed in a route or another service. ADR-039 row marked server-implemented. |
| 2026-10-20 | Key Architectural Patterns › Money service (Shared helpers bullet) | #2228 review round 2: the bullet said `getSourceReport` shares `combineSourceContributions`; it shares that function's parts (merge, per-invoice rounding, total) plus the Rail A filter and Rail B loader. | Bullet names the shared parts. No behaviour change. |
| 2026-10-20 | Key Architectural Patterns › new Attention service section; Money service (per-record figures bullet) | #2229 (story 3.2). The page had no attention service, and the Money service section listed no per-record "not yet split" or per-due-date open payments, which the attention rules need. ADR-040 §1 said system events appear "when actionable, as one attention row". | New section: modules (`attentionService` reads; pure `attentionRules`, `holdsUp`, `attentionLinks`), one projection and one money run per request, contract 4's `isLate` as the one Late definition, `computeHoldsUp` as the one holds-up definition that stories 5.2 and 5.3 must call, the critical-line rule (the former Critical Path card), no UI words from the server, links as route ids with the interim targets kept in `attentionLinkOf`, facts not blame, and system events never as rows (ADR-040 Deviation Log). Money service bullet lists `notYetSplitByInvoice` and `listOpenPayments`. Documented as built. |
| 2026-10-22 | Key Architectural Patterns › Attention service (Critical line; new Deliveries bullet) | #2229 changed after the 2026-10-20 pass: the critical line's tie-break is the first task in stored order (`ORDER BY rowid`), as in the former card, not id ascending as implied; N10 became date-based and no longer reads `household_items.is_late`. | Critical-line bullet names the tie-break; new bullet states N10 is derived from delivery dates. Contract 1 has the detail. Documented as built. |
| 2026-10-22 | Key Architectural Patterns › Attention service (purchase Late bullet, Not now bullet) | #2229 review: the earlier 2026-10-22 bullet said N10 is date-based and never reads `is_late`; purchase Late is now defined once (`isPurchaseLate`) and stored by the reschedule. The Not-now bullet named only the 500-key cap. | Bullet replaced by "One purchase Late definition" (not arrived, no actual delivery date, and planned date (`latest_delivery_date ?? earliest_delivery_date`) before today — `isPurchaseLate`, `server/src/services/shared/purchaseLate.ts`); Not-now bullet names the 16 KB cap and that the new entry is never evicted. |
| 2026-10-22 | Dashboard & User Preferences; Internationalization (file structure); Page identity (views); Attention service (modules, holds-up bullet); new Key Architectural Patterns › Home; UX Restructure (API Contract row) | #2230 (story 3.3). The page still described the dashboard grid at `/` with client-side per-card fetches and `dashboard.hiddenCards`, called the preference store fully open, listed a `dashboard` i18n namespace (and only 11 of today's 16 namespaces), named `dashboard` as an interim view alias, had no "held up by" function and no Home section, and said the EPIC-21 contracts were "18 plus 2a and 19". | Dashboard paragraph marked retired and pointed at Home; preference notes name the strict keys; namespace list updated (`home` replaces `dashboard`); the `dashboard` alias is now a redirect; new Home section documents section order and data sources, set-up mode, the one-definition rules (`heldUpCauseOf` shared with N2 folding, money only from the money service, progress from `listWorkItems`, links via `attentionLinkOf`), the interim targets (Reschedule → `#constraints` until 5.2, needs-setup → `budgetSources` until 4.10, Left to spend → Money › Overview until 4.5, Still to pay → `openOnly` until 4.6) and the shared components (`AttentionList`, `StatTile`, `FeedRow variant="object"`, `FeedGroup` props, `FilterChipGroup variant="navigate"`, `PageLayout` column/subtitle). Source of truth: `client/src/pages/HomePage/`, `server/src/services/homeService.ts`. |
| 2026-10-22 | Frontend Conventions › Grammar foundations (new bullet: toasts above dialogs, Undo in the Tab cycle) | #2230 review: the page said only the topmost dialog handles Tab and that popovers (`--z-modal` + 100) sit above every dialog; it did not say where toasts stack or whether a toast's Undo is reachable by keyboard while a dialog is open. #2230 raised `--z-toast` to 1200 and made `useFocusTrap` include `[data-toast-container]` buttons. | New bullet documents the toast layer (1200, above dialogs and popovers) and the trap's toast-inclusive, try-and-verify Tab stepping (skip elements that refuse focus; unlisted non-body focus left to the browser; body → first/last). Source of truth: `client/src/components/Modal/useFocusTrap.ts`, `client/src/styles/tokens.css`, `client/src/components/Toast/Toast.tsx`. |
| 2026-10-22 | Frontend Conventions › Grammar foundations (toasts above dialogs, Undo in the Tab cycle) | #2230 review (PR #2327): the earlier bullet described a trap that stepped every Tab through its own list. That gave each radio of a group its own Tab stop and skipped natively focusable elements outside the selector. The trap was changed. | Bullet rewritten as built: Tab inside the dialog is native; the trap steps in only at the joins (last/first stop ↔ toast buttons, wrap when no toast, `body` → first/last); an edge radio group counts as one stop; targets that refuse focus are skipped. Source of truth: `client/src/components/Modal/useFocusTrap.ts`. |
| 2026-10-22 | App shell and top bar (intro, Structure, Bottom bar, `useFocusTrap`; new Attention state and bell bullet); Page identity › Title options; Frontend Conventions › Grammar foundations (Dialog stacking; new `AnchoredPanel` options and nesting bullet); Key Architectural Patterns › Home | #2231 (story 3.4). The page described the bell as an inert placeholder, `homeBadge` as unwired and Home as owning `useAttention()`. `AnchoredPanel` was a popover-only panel that closed on any press outside it (including a nested status menu, a stacked dialog and the Undo toast), and its Escape also closed a trapping host. There was no title prefix, and Title options did not list the `overlay` option that #2212 added (ObjectForm). | One shell attention state (`AttentionProvider` / `useShellAttention`, refresh policy, count rule), the desktop bell and its focus rules, `CountBadge` on the Home slot, `useDocumentTitle` `overlay` (documented late) and `prefix` (Home only; `RouteTitleFallback` unchanged, with the reason), `AnchoredPanel` `placement` / `layer="dialog"` / outside-press exclusions (except a container that holds the panel anchor) / capture-phase nested Escape with `markEscapeHandled`. Source of truth: `client/src/attention/`, `components/TopBar/AttentionBell.tsx`, `components/Badge/CountBadge.tsx`, `components/Modal/AnchoredPanel.tsx`, `useFocusTrap.ts`, `hooks/useDocumentTitle.ts`. |
| 2026-10-22 | Key Architectural Patterns › new Figure consistency section; Money service (Shared helpers); Attention service (One holds-up definition); Home (Interim targets) | #2232 (story 3.5). The page had no rule for keeping figures equal across screens beyond the server consistency test. The Money service section did not mention that the Invoices `summary.claimable` was a separate Ready-to-submit computation, the Attention section named only future callers of `computeHoldsUp` while the Schedule tooltips counted their own "Holds up", and Home's Left to spend link led to a page that showed a different figure under its former name. | New section: the closed `FigureKind` list, the `data-figure` marker rule, the server and rendered consistency tests, the guard test, and the contract that later surfaces register themselves (AC3). Money service: `getReadyToSubmit(db)` feeds `summary.claimable` too. Attention: the timeline is a caller. Home: the link target now shows the same figure (interim row). |
| 2026-10-22 | Internationalization (new user-content language paragraph); Frontend Conventions › Sidebar from NavConfig (No tab rows), App shell and top bar (`Sheet`), Grammar foundations (StatusMenu `className`, unlink with Undo), new Detail template subsection; Undo snapshots | #2233 (P4.1). The No tab rows bullet said `SubNav` stays, without consumers, until the `ObjectTabs` story extends it and relaxes the guard. #2233 deleted `SubNav` instead: `ObjectTabs` is a new ARIA tabs component, and keeping both would be a parallel implementation. The page had no rule for the language of user-typed text, and `Sheet` had no side variant. | Decision change: `SubNav` and `EditableField` deleted; the guard now flags any `SubNav` import. Documented the five template components (the one-primary rule and `PrimaryControl`, the fact kinds, the `?tab=` rules with the first tab as the no-param state, `SectionCard` + `SectionCardScope`, `useDocumentsPanel` and the interim `DocumentsPanelButton`), the print rules, `Sheet variant="side"` and `focusTitleOnOpen`, StatusMenu `className`, the `useUserText` rule and the document-link Undo snapshot. Source of truth: `client/src/components/{ObjectHeader,SummaryStrip,ObjectTabs,SectionCard,DocumentsPanel}/`, `client/src/components/Modal/Sheet.tsx`, `client/src/hooks/useUserText.ts`. |
| 2026-10-22 | Frontend Conventions › Detail template (`DocumentsPanel`) | PR #2330 architect review. The section gave `useDocumentsPanel` an `options?` argument and said a pending panel has a fact with an empty value. The shipped hook takes `(entityType, entityId)` (the row name goes to `DocumentsPanelButton`'s `contextName`), returns `fact: null` while pending, and ignores `open()` until the mode is resolved. | Wiki outdated, corrected to the code. Source of truth: `client/src/components/DocumentsPanel/useDocumentsPanel.tsx`. |
| 2026-10-22 | Frontend Conventions › new Object list section; Command search (`data-page-search` fields) | #2234 (P4.2). The page had no list template: each list page composed `DataTable` with numbered pages and a page-size select, its own chips and its own Filters surface. | New Object list section: parts, the two surfaces switched by a container query, URL-state rules (replace, absent = default, unknown values removed, `page`/`pageSize` dropped), load-all up to 100 then infinite scroll, the heading count, searching all (with `GET /api/invoices` `chipCounts`), the grouping rule (client grouping off above 100 rows; the `server: true` contract for Tasks' Time window, P5.1), selection, Esc, focus and announcement rules, the no-DataTable-imports baseline rule, `ObjectListFiltersPanel` (adopted by the Site diary), the `ReferenceList` search from 8 rows, and the PO's per-list defaults for the adopter stories (P4.6, P5.1, P5.2). The `/` paragraph lists the `ObjectList` field. |
| 2026-10-22 | Frontend Conventions › Object list (per-list defaults table; Parts › `renderSecondary`; Selection) | PR #2331 review. The per-list table copied the PO's first #2234 table, which the PO corrected: Purchases' default Group by is Status (not None) with Delivered collapsed while other groups have rows, and Tasks has no starting chip with only Done collapsed. The section also said `renderSecondary` renders on both surfaces and that the note-row "Select all" is hidden by a container query. | Table rebuilt from the corrected ruling and cross-checked against #2238 AC1/AC9, #2245 AC1/AC4/AC8–AC10 and #2246 AC1/AC2/AC5–AC6 (new "Starts collapsed" column). `renderSecondary` is table-only (cards carry chips in `facts`); the note-row "Select all" is rendered only while the list is narrow (`useContainerWide` false). |
| 2026-10-24 | Undo snapshots and delete impact | #2236 (P4.4) design: relation deletes become undoable. The bullet listed only area, photo and document-link delete snapshots and said Undo never reschedules. | Added the twelve relation DELETE routes, `UndoableDeleteResponse` and the `afterRestore` hook with its rescheduling exception. API contract 11 › Relation unlink snapshots holds the per-route table. Mirrors the API Contract Deviation Log row of the same date. |
| 2026-10-24 | Frontend Conventions › Create from a picker, Create a tag from a chip; Cost lines (Parts, new Header bullet, Row actions); Entity picker and related lists (new) | #2236 (P4.4). Cost lines said Delete, Remove and Unlink all confirm with `ConfirmDialog` and that "Undo for saved lines arrives with P4.4", and listed `CostLineTargetPicker` as a part. The two provider bullets named `SearchPicker` as the company picker and listed only the area and orientation tag kinds. Nothing described the entity picker, the SearchPicker extension or the related list. | Decision delivered, not drift. Row actions rewritten (Unlink and Remove apply at once with Undo, Delete keeps `ConfirmDialog`, focus from `useRelatedListFocus`); `CostLineTargetPicker` replaced by `EntityPicker`; Header bullet added; provider bullets updated (EntityPicker, trade and category kinds, `name` pre-fill). New subsection documents the SearchPicker props and 44 px rule, `EntityPicker` kinds and search sources, Who encoding, create modes, `EntityPickerDialog`, the nine retired pickers, and `RelatedList` anatomy, Undo, focus and the adopting page stories. Source of truth: `client/src/components/EntityPicker/`, `client/src/components/RelatedList/`, `client/src/components/SearchPicker/SearchPicker.tsx`, `client/src/components/CostLineTable/CostLinesSection.tsx`. |
| 2026-10-24 | Undo snapshots and delete impact | #2236 (P4.4) review: the bullet did not say how a delete-side reschedule failure behaves or where the `{ undo }` response schema lives. | Added the post-token `autoRescheduleLogged` rule (failure logged, still `200 { undo }`) and the shared `undoableDeleteResponse` schema. Mirrors the API Contract Deviation Log row of the same date. |
| 2026-10-25 | Money service (Two modules, One engine call, new Paid and Still to pay per cost line, Legacy fields removed); Figure consistency (marker list, Parts are not figures, Money headline); Home › Interim targets; new Money › Overview section; Detail template › `SummaryStrip`; Object list › `ObjectListFiltersPanel` | #2237 (P4.5) implemented. The page still described the legacy overview and breakdown fields as kept until 4.5, the interim Left to spend row of `CostBreakdownTable` as the Money figure surface, and Home's "Left to spend with a verdict" interim link; no section described the Money page, `MoneyFigure`, the `static` fact kind, `columns` or the new Filters panel props. | Code is the source: legacy fields and `budgetBreakdownService.ts` are recorded as removed; `moneyBreakdown.ts` and per-line payment attribution are in Money service; the headline and its Paid / Still to pay facts are the registered Money surface and breakdown rows carry no `data-figure`; the Home interim row is deleted (the link target is now the built headline); the Money › Overview section documents the page, its URL settings and the shared-component extensions. |
| 2026-10-25 | Object list › `ObjectListFiltersPanel` | PR #2335 round-2 review: round 1 changed the wide panel footer's Clear from `btnText` to `btnSecondary`, but the bullet still said the footer matches the sheet, whose Clear stays `btnText`. | Bullet names the classes: the panel footer's Clear and Done are both `btnSecondary`; the sheet keeps Clear as `btnText`. Source of truth: `client/src/components/ObjectList/ObjectListFiltersPanel.tsx`. |
| 2026-10-25 | Object list › `ObjectListFiltersPanel` | PR #2335 round-2 UX review: the sheet's Clear (`${p}-sheet-clear`) also becomes `btnSecondary`, but only for hosts that pass `panelFooter` (the Money funding-source filter); the bullet said the sheet keeps Clear as `btnText` for every host. | Bullet now states the rule: with `panelFooter`, Clear is `btnSecondary` in both the panel footer and the sheet; hosts without it (ObjectList, Site diary) keep the sheet's `btnText` Clear. Source of truth: `client/src/components/ObjectList/ObjectListFiltersPanel.tsx`. |
| 2026-10-26 | Object list (intro, Columns new-key rule, new Template extensions, `StatusMenu` `nameSuffix` and Invoices bullets, per-list Invoices row); Figure consistency (marker list, server level, AC3 list, new Invoices surface bullet); Home (Money bullet, Interim targets: Still to pay row removed); Money › Overview (facts links) | #2238 (P4.6) implemented. The page still named the Invoices summary cards (Still to pay, Ready to submit) as a registered figure surface, Home's and Money's Still to pay links as the interim `?openOnly=true`, and Still to pay as equal to the Invoices "Open payable" card; the Object list section had no host above-list slot, note slot, per-view hidden columns, filter fieldsets, child status cells, All-chip label or rule for columns added after a saved layout, and `StatusMenu` had no accessible-name suffix. | Code is the source: the stat cards are retired (D-30) and the To pay footer is the Invoices surface (marked only on the unfiltered To pay chip; narrowed totals and the Offers summary are parts); Ready to submit is shown nowhere in the UI until 4.10; both links are `routeUrl('invoices')` and the page serves old `?openOnly=true` URLs with one replace; template extensions, the `useColumnPreferences` new-key rule (new keys follow `defaultVisible`) and `nameSuffix` documented; Invoices is the first adopter. Source of truth: `client/src/components/ObjectList/`, `client/src/hooks/useColumnPreferences.ts`, `client/src/components/StatusMenu/StatusMenu.tsx`, `client/src/pages/InvoicesPage/`. |
| 2026-10-26 | Object list › Columns (New-key rule) | PR #2339 round 2 (#2238). The bullet applied the new-key rule to any stored `order`; `useColumnPreferences` applies it only when the stored order is non-empty, because with `order: []` every column would count as new and a hidden column would reappear. | Bullet narrowed: the rule needs a non-empty stored `order`; an empty one is read like the legacy plain array (stored `visible` authoritative, default order). Source of truth: `client/src/hooks/useColumnPreferences.ts`. |
| 2026-10-27 | Shared object page › `ObjectHeader` (primary union) | PR #2341 review (#2240, P4.8). The `kind: 'link'` bullet said an offer's primary is **Convert to invoice** (the page's own link, P4.7). Since #2239 the offer's primary is Add progress payment and Convert is only ever the secondary (`invoiceHeaderActions.ts`); #2240 turned that secondary from a dialog button into a link to the Convert page. | Code is the source. Moved the offer case to the `kind: 'button'` bullet: primary Add progress payment; Convert to final invoice is the secondary `NavAnchor` (`.convertLink`, `btnSecondary`) to `routeUrl('invoiceConvert', { id })` = `/budget/invoices/:id/convert`. Source of truth: `client/src/pages/InvoiceDetailPage/InvoiceDetailPage.tsx`, `invoiceHeaderActions.ts`. |
| 2026-10-27 | Frontend Conventions › ObjectForm, Interim `?create=1` surfaces, New invoice / New offer (new), Entity picker kinds | #2241 (P4.9). Invoices and Offers were listed as an interim `?create=1` surface opening a hand-built create modal or the Paperless picker modal; the ObjectForm bullet had no multi-value update, function hints or `mapError` details; the entity picker had no document kind. | Decision delivered, not drift. Invoices and Offers open the ObjectForm through `InvoiceCreateProvider` (`useOpenInvoiceForm`); ObjectForm gains function hints, `setValues`, `step`/`inputMode` and `mapError` details; `EntityPicker` gains `kind="document"`; `InvoicePaperlessPickerModal`, `InvoiceEditModal` and the VendorDetail create modal are retired. Source of truth: `client/src/objectForms/`, `client/src/components/ObjectForm/`, `client/src/components/EntityPicker/`. |
| 2026-10-27 | Frontend Conventions › Entity picker and related lists (`SearchPicker` consumers, Retired) | PR #2342 architect review (#2241). The `SearchPicker` bullet still listed the deleted `InvoicePaperlessPickerModal`'s correspondent search as a live consumer; the Retired bullet did not name that modal (now guarded by `retiredPickers.test.ts`) and spoke of the invoice create and edit modals as if they still existed. | Code is the source: consumer removed; `invoices/InvoicePaperlessPickerModal` added to the Retired list (replaced by `EntityPicker` `kind="document"`); the invoice create and edit modals are described as replaced by the invoice `ObjectForm` (`InvoiceCreateProvider`, `InvoiceEditDialog`). Source of truth: `client/src/components/EntityPicker/retiredPickers.test.ts`, `client/src/objectForms/`. |
| 2026-10-28 | Frontend Conventions › Route map/NavConfig (Interim views), Interim `?create=1` surfaces, Detail template (new adopters, `DocumentsPanel` interim trigger), Command search, Attention links, Home Interim targets, Figure consistency | #2242 (P4.10). The page listed Money's Funding sources, Grants and Bank report as interim NavConfig views, the Funding sources and Grants lists as interim `?create=1` surfaces, N11 / S1 and the "needs setup" tile as interim links to the old pages, and Financing as a pending figure surface. | Design change: `financing`, `fundingSource` and `grant` are served; the three interim views, `BudgetSourcesPage` and `SubsidyProgramsPage` are deleted (old URLs redirect in one hop). Updated each paragraph, added the funding source and grant page adopters (D2 tables), `ObjectHistorySection`, `EntityMultiPicker`, `GrantChips`, the `DocumentsPanel` `openLink` / `linkAction`, the `fetchFailure` helper and the Financing figure markers. Source of truth: `client/src/pages/BudgetSourcesPage/`, `client/src/pages/SubsidyProgramsPage/`, `client/src/navigation/`, `shared/src/routes/routeMap.ts`. |
| 2026-10-28 | History page (submission link row), FeedRow `actions` slot, Detail template adopters (funding source primary), Money overview (bank-report preset) | PR #2344 architect review (#2243, P4.11). The page still said a submission row opens the funding source's bank report, that no surface passes `actions`, that the funding source's Prepare bank report sends only `sourceId`, and that the wizard applies `?type=` through `useReportTypePreset`. That hook is deleted. | Corrected to the implementation. Submission rows link to the funding source page, and revert rows and the Reverted badge are described. `useRevertSubmission` and `ObjectHistorySection renderRowActions` are documented, with their two hosts. The primary sends `type=claim&sourceId`. `useReportPreset` / `resolveReportPreset` and the landing rule are named. Mirrors the ADR-040 #2243 row. No contract change. |
| 2026-10-28 | Object list (adopters, Grouping, Focus, Template extensions #2245, Tasks, Per-list defaults), Attention service (One Late definition, Task time windows, Home late count, holds-up / waits-for), Figure consistency (marker list, Tasks list surface) | #2245 (P5.1). The page said a row that moves to another group keeps focus ("the row itself comes first"), which dropped focus to the h1 when the row moved into a collapsed group; described the server time-window option as a P5.1 feasibility note over `listWorkItems`; had no `isTaskLate` function (each consumer tested `isLate`); planned a column-id migration; listed no Tasks surface in Figure consistency. | Focus now stays in the row's former group (row at its former index, else the next group's toggle, else the h1), for every list. Server grouping is built in `listWorkItemRows` (`listWorkItems` unchanged). `isTaskLate` and `taskTimeWindowOf` (`services/shared/taskTimeWindow.ts`) are the one Late predicate and the one window rule; Home's late count (attention rows) and the Tasks Late group (every late task) can differ by design (AC5 note). Column ids are mapped on read (`legacyColumnKeys`), no migration. Tasks rows' holds-up sentence is a registered `holds-up` surface; per-row Expected cost is a part. Template extensions: `headingCount`, group `last`, badge replaces the label, `announcement`, `setCounts`, `legacyColumnKeys`, shared range filters. UX deviations kept for the ux-designer review: "Holds up n tasks" instead of "Holds up ‹title› +n" (D5), bulk Set area through `EntityPickerDialog` without a Cancel + Apply footer (D19), the template's cell order instead of Status second (D23), the template's "Done collapsed" announcement (D24). |
| 2026-10-28 | Frontend Conventions › DataTable dual mount (remaining host); Object list (adopters, Template extensions #2246, Purchases / Companies / Milestones, Per-list defaults); Money service (Purchases list money); Attention service (One holds-up definition); Figure consistency (marker list, Milestones list, Purchases parts) | #2246 (P5.2). The per-list table still offered Status grouping on Milestones and described Purchases and Companies as planned; the template had no way to offer chip values beyond the visible chips, no host-supplied ⋯ trigger, no shared select filter, and every list copied its own row link, footer and delete flow; the money service had no per-purchase list figures; the holds-up callers did not include the milestones list. | Milestones has no Group by (AC6 wins); Purchases' Status grouping is `server: true`; Companies shows the top four trades plus `chips.overflow` "More trades" (a filter definition on the chip's own param would break the chip model). New template parts: `chips.overflow`, `menuTriggerRef`, `ObjectListSelectFilter`, shared `.rowLink` / `.listFooter*`, `useListRowDelete` (Tasks' delete moved onto it). `getHouseholdItemListMoney` is the one source of the Purchases list's Expected cost, grants and Paid. `DataTable` stays intact with Settings › Users as its only host (D21: pruning its unused filters is outside the adopter ACs). |
| 2026-10-28 | Frontend Conventions › new Schedule page section; Attention service (One holds-up definition); Figure consistency (marker list, Contract for later stories, new Schedule surfaces bullet) | #2247 (P5.3). The page had no Schedule conventions (side panel, view state, scroll), listed the Reschedule preview as a future `computeHoldsUp` caller and the Schedule's only figure surface as the tooltips. | New section documents `SidePanel` in `components/Modal/` (docked `<aside>` at 1440 px, `Sheet` side/bottom below), view state in the URL (`zoom`, `show`, `group`, `areaId`) over the `schedule.view` preference over the default, the legacy `?filter=` conversion, the date-anchored scroll (once-per-mount first positioning, `schedule.scroll:<location.key>` in `sessionStorage`), stale-while-revalidate `useTimeline`, the row-label keyboard model, the panel content, `ReschedulePanel` (preview, Save, client Undo), the `SchedulePrefill` child, the phone agenda helper and the Subscribe link. The preview is a `computeHoldsUp` caller; the side panel and the preview's first line are registered `holds-up` surfaces, the "Moves …" summary is not. |
| 2026-10-28 | Schedule page (`SidePanel`) — UX deviation D4 | #2247. The UX spec asked for a new `components/SidePanel/` component and a 24rem overlay width. | `SidePanel` is a helper in `components/Modal/` (a new shared-component directory would raise the pattern baseline, and a `role="dialog"` outside `Modal/` would raise `handRolledDialogs`). The overlay below 1440 px uses `Sheet`'s existing `--side-sheet-width` (30rem) so the app keeps one side-sheet width; the docked width is the new token `--side-panel-width` (22rem). For the ux-designer review. |
| 2026-10-28 | Schedule page (`SidePanel` breakpoint) — UX deviation D5 | #2247. The UX spec asked for a `--breakpoint-2xl` token for 1440 px. | No token: CSS custom properties cannot be used in `@media`, and `tokens.css` has no breakpoint tokens. The breakpoint is the exported constant `SIDE_PANEL_DOCKED_QUERY = '(min-width: 1440px)'` in `SidePanel.tsx` (no CSS rule uses it as built); the Style Guide breakpoint list records it. For the ux-designer review. |
| 2026-10-28 | Schedule page (Subscribe in calendar app) — UX deviation D13 | #2247. The UX spec opened the calendar feed in a Modal from ⋯ › Subscribe in calendar app. | It is an in-app link to Settings › Profile `#calendar-sync`: `DavAccessCard` manages tokens and opens two `ConfirmDialog`s, which would stack inside a Modal, and the card already focuses and scrolls to its heading on the deep link. For the ux-designer review. |
| 2026-10-28 | Schedule page (phone toggle) — UX deviation D21 | #2247. The UX spec labelled the phone toggle "Agenda \| Gantt". | It reads "Agenda \| Chart": the glossary bans "Gantt" as an English label (it stays a search alias for Schedule). For the ux-designer review. |
| 2026-10-28 | Frontend Conventions › Detail template (SummaryStrip `trailing`, SectionCard `SectionCardFields`), Create targets (Diary entry `companyId`), Entity picker kinds (`milestone`, `grant`), Retired (DependencySentenceBuilder), RelatedList adoption, Schedule page (`ReschedulePanel` host), new Task page section; Attention service (holds-up bullet); Home › Interim targets (Reschedule); Figure consistency (contract for later stories) | #2248 (P5.4). The page said the task page "will" use `computeHoldsUp`, that the Home Reschedule link targets `#constraints` until story 5.2, that `DependencySentenceBuilder` and the task page's milestone selects awaited P5.4, and that `diaryEntryNew` carries `areaId`, `date` and `start` only. | The task page is built on the Detail template (new Task page section); its strip figures come from `GET /api/work-items/:id` (`WorkItemPageDetail`); the Reschedule link is `?tab=timing#reschedule`; `DependencySentenceBuilder` is deleted; `EntityPicker` gains `milestone` and `grant`; `SummaryStrip` facts gain `trailing`; `SectionCardFields.tsx` (`FieldShell`, `DetailRow`) is shared by the company and task pages; `diaryEntryNew` carries `companyId` (daily-log pre-select). The Where fact links to `routeUrl('areas')` until route `area` is served (P5.7). |
| 2026-10-28 | Frontend Conventions › Entity picker and related lists (`SearchPicker` bullet: when the results list opens) | #2248 CI (PR #2349, `72c2c10d`). SearchPicker opened its results list on any focus, so a picker that was a dialog's first field covered the dialog footer with its portaled list. The page did not say when the list opens. | The list opens only on user intent: click or tap, typing, ArrowDown, or Tab / Shift+Tab arrival (a per-picker capture `keydown` listener on `window`, cleared by `setTimeout(0)`). Programmatic focus never opens it. Documented in the SearchPicker bullet. |
| 2026-10-28 | Frontend Conventions › Entity picker kinds (`taskOrMilestone`), Retired; Task page (source files, Cost and Site diary bullets); new Shared object-page building blocks and Purchase page sections | #2249 (P5.5). The Task page section said `BudgetCostOverview` and `SubsidyLinkSection` "stay on the purchase page" and listed `useTaskDiary.ts` / `TaskDiaryPanel.tsx`; story AC7 and the UX spec asked for a purchase to wait for "a task or a purchase" with milestones removed; the UX spec asked for a plain "Late" badge, no primary once Delivered, an "Expected ‹target›" Delivery value, a "Planned: ‹window›" line and a history feed. | Code is the source: `BudgetCostOverview`, `SubsidyLinkSection`, the payback client call and `HouseholdItemEditPage` are deleted; the task page uses the extracted `useObjectRecord`, `useObjectDiary` / `ObjectDiaryPanel`, `GrantLinksList`, `useCardDraft`, `objectPage.module.css` and `lib/actionError.ts`. Waits for = tasks or milestones (PO ruling: `household_item_deps` has no purchase predecessor; EntityPicker `taskOrMilestone`). The Late badge is the shared "Late · n d" schedule-signal badge plus a derived reason (PO ruling, option A); Delivered shows Log as the primary (the header requires one); the Delivery value reads "Target ‹date›"; no Planned line (the Earliest and Latest rows are the plan); History is the created / updated line only (no purchase history events). Both purchase edit URLs are live redirects to `?edit=overview`. |
| 2026-11-13 | Construction Diary (Site diary list bullet), Shared object-page building blocks (`AreaLink`), Task page and Purchase page (strip Where) | #2251 (P5.7). The bullets said route `area` is planned and that the area links (diary entry chips, `AreaLink`, the Task and Purchase strip Where facts) target the Areas index until "the story that serves it" switches them. | #2251 serves `/areas/:id` (`stage: 'done'`) and switches every interim consumer (AreaLink, command-search area results, diary entry chips, Task and Purchase strip Where) to `routeUrl('area', { id })`. Text updated to the served state. The Area page's contract (summary, cost lines, `include=counts` `expectedCost`) is in API Contract › EPIC-21 contract 10, whose Deviation Log row of the same date records the shape change. |
| 2026-11-15 | Frontend Conventions › Page identity (new `extraParents` bullet, Back suppression), Detail template (`ObjectHeader` `titleLeading`, new `SectionCardFrame`, pattern-baseline note), Entity picker and related lists (`RelatedList` `leading`, adoption), new Area page section; Construction Diary (`DiaryEntryFeedRow` `hideAreas`, Photos `?areaId=` filter); Home (`FilterChipGroup` link `leading`); Areas & Trades (Areas index Expected cost column and name links, `lib/areaTree.ts`) | #2251 review F1 (PR #2358). The story added shared-component APIs (`SectionCardFrame`, `extraParents` with a changed Back-suppression rule, `titleLeading`, `leading` on chips and related-list rows, `hideAreas`, `AreaColorDot`), the Area page, the Photos subtree filter and the Areas index cost column, and none was on this page. Review F2 moved `areaTree.ts` from `pages/AreasPage/` to `lib/`. | Documented as built. Back suppression compares the origin with the last of chain + `extraParents`. The Area page's ⋯ keeps Copy link and Print (no Delete). Its strip sets no `figureKind`: the registered figure is the inline `data-figure="paid"` remark (`AREA_PAID_SURFACE`). Source of truth: `client/src/pages/AreaDetailPage/`, `client/src/components/SectionCard/SectionCardFrame.tsx`, `client/src/navigation/usePageBreadcrumbs.ts`, `client/src/pages/PhotosPage/PhotosPage.tsx`, `client/src/pages/AreasPage/AreasPage.tsx`, `client/src/lib/areaTree.ts`. |
| 2026-11-15 | Frontend Conventions › Object list (intro, Parts › `ObjectListHeader`, Pattern baseline closure), Detail template › One counted primary (element set), Command search (`usePaperlessBaseUrl` removed, document results), Entity picker and related lists (`DocumentsPanel` Browse all, `RelatedList` copy props), new Documents page section | #2252 (P5.8). The page said every object list has exactly one primary, measured the `ObjectList` closure at 2 primaryButtons (the Filters count bubble counted as a primary), described command-search document results as external Paperless links needing `usePaperlessBaseUrl()`, showed Browse all only while route `documents` was served (it was planned), and had no Documents page. | Decision delivered, not drift. `primary` is optional on `ObjectList`/`ObjectListHeader` (at most one; Documents has none); the baseline counter counts a primary class only on a component, a built-in `button`/`a`/`input`/`label`/`summary`, or a built-in tag with a literal interactive `role` or `onClick` (decorative sites re-baselined down); document results open `/documents?doc=<id>`; Browse all is unconditional; `RelatedList` gains `removeLabel`/`removedMessage`; new `ObjectListCheckboxFilter`. Source of truth: `client/src/pages/DocumentsPage/`, `client/src/components/ObjectList/`, `client/src/components/RelatedList/`, `client/src/navigation/searchResultTarget.ts`, `plan/restructure/scripts/build-baseline.mjs`. |
| 2026-11-16 | Frontend Conventions › App shell and top bar (More sheet, Shortcut registry), Dialog routes › Shortcuts, Command search (`/` and `data-page-search`), Task page and Purchase page (Shortcuts) | #2253 (P5.9). The registry had no groups, no reserved keys and no off switch; the user menu and the More sheet each rendered their own `KeyboardShortcutsHelp` from a snapshot, and the task, purchase and milestone pages registered `?` and rendered a third, page-only overlay. The Command search bullet still said `WorkItemsPage` and `MilestonesPage` build their `?` help from the snapshot, which they no longer did. | Design change: `ShortcutGroup` (`page`/`global`/`goTo`); `RESERVED_SHORTCUT_KEYS` `g`, `?`, `/` dropped from page-group registrations with a `console.error`, never thrown (architect ruling on the spec, which had proposed throwing); derived single-key rule; per-browser off switch in localStorage `singleKeyShortcuts`; one shell-owned overlay via `ShortcutsHelpProvider` with the global `?`; `g` go-to sequences with a 1.5 s window via `navHref`. Pages no longer render overlays. Source of truth: `client/src/hooks/shortcutRegistry.tsx`, `client/src/hooks/useKeyboardShortcuts.ts`, `client/src/hooks/useGoToShortcuts.ts`, `client/src/lib/shortcutPreference.ts`, `client/src/components/KeyboardShortcutsHelp/`. |
| 2026-11-16 | Frontend Conventions › Dialog routes (ObjectForm `id`/`testId`, `ObjectFormResult.incomplete`, new One schema per object bullet), Detail template (`SectionCardFields` consumers), Task page (Deep links, New task form), Purchase page (Overview edit order, new Deep links bullet) | #2254 (P5.10a). The page said the field `name` is always the DOM id, that the task page's cards use `FieldShell`, that the New task form's only follow-up failure is `depError`, and listed no `depError` handling on the purchase page; the create schemas were described as 1:1 ports, separate from the card fields, and "Add another" dropped a follow-up failure. | Design change, documented as built: one schema per object renders the create dialog and the page cards through `ObjectFormFields` (dialog markup, per-card `useId()` id prefix, `scope: 'create' \| 'edit'` field filter, schema hooks mounted only in card edit mode, pure `validate…Values` shared by both); `ObjectFormResult.incomplete` bypasses Add another; Planned cost creates the first cost line with `includesVat` sent explicitly (`false`, the server defaults to `true`); route map `carries` gains `costLineFailed` (`workItem`) and `depError` (`householdItem`), no route changed. Source of truth: `client/src/components/ObjectForm/{ObjectFormFields.tsx,ObjectFormField.tsx,objectFormState.ts,types.ts,ObjectForm.tsx}`, `client/src/objectForms/{taskForm,purchaseForm,milestoneForm}.tsx`, the task / purchase / milestone page cards, `shared/src/routes/routeMap.ts`. |
| 2026-11-16 | Frontend Conventions › Dialog routes (One schema per object: edit-scope reference-data loads), Shared styles (`objectPage.module.css` row) | #2254 review round 2 (W1, W2). The edit-scope bullet listed only `users`, `knownCompany` and the purchase vendors skip, so the per-card `load` option and `useAreas({ enabled })` added by the review fix were undocumented; the `objectPage.module.css` row lacked `pageEndClearance` (pre-existing gap) and the banner classes `depError` / `depErrorMessage` / `dismiss` moved there to break the circular composes between the task and purchase panel modules. | Code is the source: documented the `load` option (task `{ areas }`, purchase `{ areas, categories }`), which cards load what (Details / Dates / Constraints / Delivery nothing, Who/where areas, purchase Overview and create dialogs all), that the edit scope never loads members itself, and `useAreas({ enabled })`. Added the four classes to the row and the rule that object-page modules compose only from `objectPage.module.css` and `shared.module.css`. |
| 2026-11-16 | Frontend Conventions › Dialog routes (ObjectForm extensions, One schema per object: money and company schemas, `TagCreateProvider` placement), Shared object-page building blocks (`useCardDraft` consumers), Financing pages (edit cards) | #2255 (P5.10b). The page said `TagCreateProvider` is rendered "beside `CompanyCreateProvider`"; it was nested inside it, so the provider-hosted New company dialog and the invoice company step had no "New trade". The one-schema rule covered only task, purchase and milestone; the company, funding source and grant cards had hand-rolled fields; the custom render context had no `testId`; there was no way to mark a field invalid from another field's error; `useTrades` always fetched. | Code is the source: `TagCreateProvider` now wraps `CompanyCreateProvider` (and the invoice and financing providers); documented `ObjectFormRenderContext.testId`, field `errorFrom` / `ObjectFormField` `linkedErrorId`, `useTrades({ enabled })`, the company cards (per-card `load: { trades }`, `knownTrade`, "New trade" kept in the About card), the funding source edit scope (`isDiscretionary`: no Type, amount `>= 0`, Status create-only) and the grant edit scope (`fixed`, Status and Covered items create-only). Source of truth: `client/src/App.tsx`, `client/src/components/ObjectForm/{types.ts,ObjectFormField.tsx,ObjectForm.tsx,ObjectFormFields.tsx}`, `client/src/hooks/useTrades.ts`, `client/src/objectForms/{companyForm,contactPersonForm,fundingSourceForm,grantForm}.tsx`, the company, funding source and grant page cards. Mirrors the API Contract's `PATCH /api/budget-sources/:id` correction. |
| 2026-11-25 | Frontend Conventions › Dialog routes (ObjectForm field kinds, One schema per object: new Reference and user schemas bullet) | #2256 (P5.10c). The field-kind list named only `text`, `textarea`, `number`, `date`, `url`, `select`, `custom` (it missed `tel`, `email` and `color`, already in `ObjectFormField['kind']`), and there was no `password` kind or `lang`. Project setup used its own `ReferenceListDialog`, Settings › Users its own create and edit Modals, and the Trades sheet its own name limit and messages. | Field kinds now list every member of `ObjectFormField['kind']` plus `password` and `lang`. New bullet documents the `mode`-based reference schemas (`costCategoryForm`, `purchaseCategoryForm`, `orientationForm`) and `referenceForm.ts` helpers, `ReferenceList.renderForm` (`ReferenceListDialog` retired), the Trades sheet's reuse of `validateTradeValues` without ObjectForm, and the `userForm` schema. Source of truth: `client/src/components/ObjectForm/types.ts`, `client/src/objectForms/*`, `client/src/components/ReferenceList/ReferenceList.tsx`. |
| 2026-11-25 | Frontend Conventions › DataTable dual mount (Popovers, new bullet); Dialog containers (`Modal` variants: `variant="viewer"`); Grammar foundations (Destructive actions: `DeleteConfirmDialog`, no key deletes a record, confirmation sweep guard; bank-report wizard tone); `AnchoredPanel` options (`focusFirstOnOpen`); ObjectHeader; Object list › `useListRowDelete`; Tasks list; Task page; Purchase page | #2257 (P5.11) PR #2371 review. The PR's wiki commit changed only the Style Guide; this page still said every delete renders `ConfirmDialog` + `useDeleteImpact`, that story 4.11 would move the bank-report wizard to a planned `tone="primary"`, listed only the `palette` and `side` Modal variants, and did not describe the DataTable popovers or `focusFirstOnOpen`. | Documented the design change: record deletes render `DeleteConfirmDialog` (one call shape, "Delete ‹name›?" title, counts only from delete-impact; `useDeleteImpact` is called directly only by `ReferenceList`, `AttentionList` and the wrapper); the wizard keeps the danger tone and no `tone="primary"` is added; the Delete/Backspace key never deletes a record (PhotoAnnotator and keyCaps allowlisted); `confirmationSweep.test.ts` guards all of it; `variant="viewer"`; DataTable filter and column-settings popovers are `AnchoredPanel`s with `focusFirstOnOpen`. Source of truth: `client/src/components/ConfirmDialog/{DeleteConfirmDialog.tsx,confirmationSweep.test.ts}`, `client/src/components/Modal/{Modal.tsx,AnchoredPanel.tsx}`, `client/src/components/DataTable/{DataTableFilterPopover.tsx,DataTableColumnSettings.tsx}`. |
| 2026-11-25 | Frontend Conventions › new Term hints section; Internationalization (locale detection order, step 3) | #2258 (P6.1a). The page had no rule for in-place term definitions (the Submitted chip and the Money overview Range each carried their own one-off definition), and step 3 of the locale detection order read only `navigator.language`, so a browser listing an unsupported language first and German second opened in English. | Design change: one term-hint registry (`client/src/lib/termHints.ts`, keys through `I18N_UNION_KEYS.termHintTerm` / `termHintDefinition`), `TermHint` and `TermHintPopover` in the counted `Tooltip/` folder, the placement, form, never-nested and no-locale-markup rules, the optional shared-component props and the `SummaryStrip` id hand-off. Step 3 now walks `navigator.languages` through the shared `detectBrowserLocale()` (`client/src/i18n/detectLocale.ts`). |
| 2026-11-25 | Internationalization (dead-key guard, canonical common labels) | #2259 (P6.1b) PR #2374 review: the PR added `deadKeys.test.ts` and `consolidatedKeys.test.ts`, but the page did not say what counts as a reference, how to fix a dynamic key, or that generic labels use the common keys. | Design change documented. Source of truth: `client/src/i18n/{deadKeys,consolidatedKeys}.test.ts`, `client/src/i18n/unionKeys.ts`. |
| 2026-11-25 | Frontend Conventions › Accessibility (44 px hit areas: overlay rule, exemption (d) marker) | #2261 (P6.2) review: exemption (d) named the BudgetBar by `data-testid="budget-bar"`, a constant test id that is duplicated on pages that render several BudgetBars. The overlay rule said an overlay counts only when its host has `overflow: visible`, which skipped overlays whose overflow-clipped host is not their containing block and so does not clip them. | Marker is now `data-chart="budget-bar"`, with the rule that exemption markers on shared components that render more than once per page use a `data-*` attribute other than `data-testid`. Overlay rule corrected: an overlay counts unless it has `pointer-events: none`, or its host is both its containing block (positioned, transformed, filtered or contained) and overflow-clipped. Source of truth: `client/src/components/BudgetBar/BudgetBar.tsx`, `e2e/fixtures/a11y.ts`. |
| 2026-11-25 | UX Restructure (heading, status, records table), Frontend Conventions › Phone bar (New sheet), Openers, Context pre-fill, Detail template (`DocumentsPanelButton`), Money service (legacy fields), Home (interim targets), Figure consistency (rendered level, standing rule) | #2262 (P6.3) final pass. The section was titled "in progress" and called most of the epic planned; the phone bar said Diary entry is the New sheet's first row "until P2.3"; the openers list named Home and Schedule menus "until 3.3" / "until its story" that no longer exist; context pre-fill said "area pages arrive with story 1.11" and omitted the purchase page and the Schedule chart; `DocumentsPanelButton` was described as the trigger of the task, purchase and invoice pages; `subsidySummary` was kept "for `SubsidyProgramsPage` (until story 4.10)"; the Home interim-targets table still had an "Until" column; the figure consistency rule listed per-story progress and "moves its `PENDING_SURFACES` entry"; the records table counted contracts 19–24. | Every statement checked against the code and made final: Log now tiles (#2222); openers list as shipped; pre-fill providers `useCreateContext` on the company, task, purchase, area pages, Calendar and Schedule; `DocumentsPanelButton` hosts are only `FinancingSourceCard` / `FinancingGrantCard`; no client reads `subsidySummary` since #2242; former interim targets kept as a record; `PENDING_SURFACES` empty, standing rule names `PROJECT_SURFACES` / `SUBJECT_SURFACES` and the guard list; contracts 19–26 with 12 and 15 not implemented. |
| 2026-11-27 | Frontend Conventions › One schema per object (cost category hook), Figure consistency › Schedule surfaces (#2247); re-audit of Accessibility (#2261) | #2262 (P6.3). The Schedule surfaces bullet said the `PENDING_SURFACES` "Reschedule preview" entry "moves into the registry", as future work. The owner decision on inline category create (PLT-105) was not recorded. | The bullet states that the Reschedule preview is registered (`SCHEDULE_RESCHEDULE_PREVIEW_SURFACE`) and `PENDING_SURFACES` is empty (`e2e/fixtures/figureSurfaces.ts` line 533). Owner decision (#2262, 2026-11-27, PLT-105) added next to the cost category hook: cost categories are created only in Project setup; the cost line form keeps a category select without inline create. Accessibility (#2261) re-checked against `e2e/fixtures/a11y.ts` and `client/src/components/BudgetBar/BudgetBar.tsx` on `beta` (44 px rule, overlay rule, exemption (d) `data-chart="budget-bar"`): no drift. |
| 2026-12-06 | Authentication (cookie flags, authentication hook, new Personal API tokens), Documents page (Linked filter) | #2394 and #2393 design. The page said `SameSite=Strict` and a `preHandler` hook; the code sets `Lax` and uses `preValidation`. | Wiki was outdated: both corrected. Token conventions and the Linked filter mapping added ahead of the implementation. |
| 2026-12-06 | App shell and top bar (why the top bar sits outside `.mainContent`), Home (page frame, extended shared components) | #2391. The page named `PageLayout maxWidth="column"` (an 880 px column) and had no way to make a column sticky inside `.mainContent`. | Design change: `PageLayout` has one width and no `maxWidth` prop, Home splits into two stacks from a 64rem page, and `data-sticky-column` opts a page out of the `.mainContent` overflow from 1024 px. Source of truth: `PageLayout.tsx`, `HomePage.module.css`, `AppShell.module.css`. Layout rules: Style Guide › Page widths. |
| 2026-12-06 | Frontend Conventions › Object list (Parts, URL state, new Fixed grouping, Template extensions, Companies, Per-list defaults), Documents page (route, List, `ObjectListCheckboxFilter`) | #2393, owner decision. The page described the Companies trade chips, More trades menu, optional Group by, Trade column and Sort by trade, and the Documents Tags and Hide already linked filters. It said a card row has exactly three facts. | Companies is always grouped by trade through `fixedGroup`, which loads every row and opens all groups during a search; Documents has Type and Linked. `retiredParams` and filter `values` clean old URLs; `chips.overflow` and `ObjectListCheckboxFilter` are deleted; a card row has two or three facts. |
| 2026-12-06 | Grammar foundations (`DeleteConfirmDialog`), `GrantChips`, Entity picker kinds | #2395. The grant form used picker kind `category` (purchase categories) for cost categories, so every pick failed with 400. The page said rejected grants are never sent to `GrantChips`, and that the dialog learns about a blocking reference only from the `409`. | Bug fix and design change: new kind `costCategory` without a create row; chips include rejected grants, last and marked; `blockers` from contract 19 disable Delete before the click. |
| 2026-12-07 | Plugin Registration Order (both), Authentication hook, Dialog routes (`ApiTokenCreateProvider`, form button text, `SecretReveal`) | #2394. The registration order left out cookie, multipart, helmet and rate-limit. | Order corrected; `auth` now registers after `rate-limit`. Token status changed to implemented and the new client parts documented. |
| 2026-12-07 | Backup & Restore (env table, restore, Download and upload) | #2405 (decision, not drift). | New conventions added; pending migrations run before the swap. |
| 2026-12-19 | Authentication (new MCP server and OAuth subsection, sign-in flows line), Configuration (`MCP_ENABLED`, `EXTERNAL_URL`) | ADR-043 design (decision, not drift). | Documented ahead of the implementation. |
| 2026-12-20 | MCP server and OAuth, Configuration (`MCP_ENABLED`) | ADR-043 owner decisions (decision, not drift): MCP on by default; grants and refresh tokens without time limit. | Enable rule, default and token lifetimes updated before implementation. |
| 2026-12-20 | Backend plugin order (`auth`), Configuration (`AUTH_RATE_LIMIT_MAX`, `AUTH_RATE_LIMIT_WINDOW`) | Drift found in the PR #2427 review: the rows named only failed API tokens, but the one failure counter also counts failed OAuth access tokens and failed `POST /oauth/token` grants. | Rows and plugin-order note now name all three. |
| 2026-12-20 | MCP server and OAuth (Layout, Tools) | #2423 implementation spec (decision, not drift). | `server/src/mcp/` file list completed; policy checks the static catalog with registry ⊆ policy; fail closed in every environment; role filter for `tools/list` (ADR-043 §11). |
| 2026-12-20 | Entity picker and related lists (`RelatedList` anatomy) | #2422 (decision, not drift): Connected apps shows the translated "Unnamed app" when a client has no name, but RelatedList marked every title as user text (`lang` + `.userText`), which the user-text rule forbids on translated strings. | New optional row flag `RelatedListRow.titleIsUserText` (default `true`); `false` renders the title without `useUserText`. CLAUDE.md RelatedList bullet updated. |
| 2026-12-20 | MCP server and OAuth (status), Static Asset Serving (dev proxy) | PR #2429 review: the section still called ADR-043 "not yet implemented" after #2421 merged; the dev proxy line named only `/api/*`, so `/oauth/*`, the OAuth discovery documents and `/mcp` hit the SPA dev server. | Status line lists shipped (#2421, #2422) and open (#2423, #2424) parts; the dev proxy line lists the four path filters added in #2422. |
| 2026-12-20 | Static Asset Serving (dev proxy) | PR #2429 round-2 review: the dev proxy line did not say which `EXTERNAL_URL` makes the OAuth flow work under `npm run dev` (round-1 finding 1 asked for it). | Added the dev settings `EXTERNAL_URL=http://localhost:5173` and `SECURE_COOKIES=false` with the reason. |
| 2026-12-20 | MCP server and OAuth (status, dependency, layout, `/mcp` pipeline, audit and logging) | #2424 shipped the `/mcp` endpoint; the section still listed #2423 as in review and #2424 as open, named no endpoint modules, and did not state the hook order or the request-log rule. | Status updated; `server/src/mcp/` endpoint modules listed; pipeline recorded as built (plugin-level 404/Origin hook, 405 route, `onRequest` chain `[limitRoute, authenticate, requireJson]`, why the rate limit is placed by hand and why auth is in `onRequest`); logging rule (marker-matched request-log suppression, error lines without URL or body). |
| 2026-12-20 | MCP server and OAuth (`/mcp` request pipeline, audit and logging) | PR #2430 review: the pipeline bullet listed six methods for the `405` route, but the code refuses every method in `fastify.supportedMethods` except `POST`; it did not say how `/mcp/…` sub-paths are answered; the logging bullet omitted the SDK diagnostics rule. | Bullet states the full method set (incl. WebDAV methods, `QUERY`, `TRACE`, `HEAD` via the GET route, refused in `onRequest` before body parsing), the JSON `404` `ROUTE_NOT_FOUND` for `/mcp/…` in both not-found handlers, and SDK diagnostics at `debug` with the error name only. Source: `server/src/mcp/mcpEndpoint.ts`, `server/src/app.ts`, `server/src/mcp/mcpBridge.ts`. |
| 2026-12-20 | Fastify Database Plugin (test-only migrated template), Plugin Registration Order (Updated) (route plugin registration) | PR #2435 review (#2431): the Jest speed-up added a test-only migrated-template shortcut to the db plugin and registers every route plugin through `withDisplayName`, and neither was documented. | Documented who switches the template hook on, when it replays (existing file, production, `setMigratedTemplateForTesting(false)`, after `jest.resetModules()`), and the route rule (`withDisplayName(xRoutes)`, count pinned in `app.pluginNames.test.ts`). Source: `server/src/db/migrationTemplate.ts`, `server/src/plugins/db.ts`, `server/src/plugins/pluginDisplayName.ts`, `server/src/app.ts`. |
| 2026-12-20 | Internationalization › Union-derived keys | #2426 PR A moved `REPORT_SKIP_REASONS` and the report key sets to `shared/src/lib/reportKeys.ts`; the paragraph still named it as the client-local example at `client/src/lib/reportContent/types.ts`. | Example is now `ATTENTION_KIND_WORDS` (`client/src/lib/attention/kinds.ts`); the shared report key sets and their registration by reference are named. |
| 2026-12-20 | MCP server and OAuth (status, server-side bank report) | #2426 shipped; the section still listed the report PDF tool as open and did not say where the server reads its report strings. | Status updated; new bullet: route, shared builders and Node engine, the `copy-report-locales` build step, the Jest fallback and the dev-restart rule for locale changes. |
| 2026-12-20 | Fastify Database Plugin (test-only better-sqlite3 rebind) | PR #2435 (#2431): the better-sqlite3 addon bound `SqliteError` to the first test file of a Jest worker, so `instanceof Error` failed depending on file order; the per-file rebind added to fix it was undocumented. | Documented `rebindSqliteAddonForTestFile()` (`server/src/test/sqliteAddonRealm.ts`, called from `server/src/test/setupTests.ts`) and its guarantee. |
