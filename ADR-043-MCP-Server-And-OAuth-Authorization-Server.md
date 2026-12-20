# ADR-043: MCP Server and OAuth Authorization Server

## Status

Accepted (owner decisions of 2026-12-20 recorded in §15). Implemented: OAuth server (#2421), consent page
and Connected apps (#2422), tool registry (#2423), the `/mcp` endpoint (§10, #2424) and the server-side
report PDF (§13, #2426).

Extends [ADR-010](ADR-010-Authentication-Architecture) and amends [ADR-041](ADR-041-Personal-API-Tokens) (see §12).

Designed against the **MCP specification revision 2026-07-28** (the current revision; authorization in
`basic/authorization/*`, transport in `basic/transports/streamable-http`). Where 2026-07-28 differs from
2025-11-25, both are served (§9), because the primary client may still speak 2025-era MCP.

## Context

The owner wants AI agents to work with Cornerstone through the Model Context Protocol (MCP). The primary
client is the Docker sandboxes (`sbx`) MCP gateway on the owner's host. `sbx mcp add <name> --url
https://<host>/mcp` discovers RFC 9728 and RFC 8414 metadata, **requires a `registration_endpoint`**
(Dynamic Client Registration) unless a client id is supplied by hand, treats the client as public only
when `token_endpoint_auth_methods_supported` contains `none`, runs an authorization-code flow with a
loopback redirect in the host browser, stores and refreshes the tokens, validates `--scope` values against
`scopes_supported`, and calls the server's revocation through its `<name>-revoke-auth` tool. Claude clients
(desktop, claude.ai, Claude Code) are secondary.

Confirmed product decisions (owner): one remote MCP server in the Fastify process at `/mcp` (Streamable
HTTP, stateless); tool calls dispatched in-process through `app.inject()` as the consenting user;
Cornerstone is its own OAuth 2.1 authorization server (RFC 9728, RFC 8414, code + PKCE S256, RFC 7591 for
public clients, loopback redirects with any port, refresh rotation, RFC 7009, `scopes_supported`); login
and consent through the normal app login and a consent page in the SPA; Connected apps with Revoke on
Settings › Account; two scopes ("All project data", default; "Administration", admins only, off by
default); one tool per REST route plus a hand-written catalog and a parity test; no file bytes through
MCP; existing REST routes, sessions and personal API tokens unchanged.

Facts this design rests on (latest `beta`): 233 non-HEAD `/api` routes (206 token-allowed, 18
session-only, 9 public, `server/src/test-helpers/apiTokenRoutes.ts`; 237 after #2421 added 4
session-only OAuth routes), none with `summary`; the auth hook
(`server/src/plugins/auth.ts`) only looks at `/api/*` routes; helmet sets CSP `form-action 'self'`; no
CORS; no `application/x-www-form-urlencoded` parser; `EXTERNAL_URL`/`TRUST_PROXY` logic in
`server/src/services/publicAddress.ts`.

## Decision

### 1. Dependencies

| Package | Version | Use |
| --- | --- | --- |
| `@modelcontextprotocol/server` | `2.6.0` (exact pin, `server` `dependencies`) | MCP protocol: `createMcpHandler`, `isLegacyRequest`, `WebStandardStreamableHTTPServerTransport`, low-level `Server`, `ProtocolError` |
| `@modelcontextprotocol/client` | `2.6.0` (exact pin, **`e2e` `devDependencies`** only) | The E2E test's MCP client (both protocol eras), instead of hand-built JSON-RPC |

The server package brings `@modelcontextprotocol/core` (same version), `zod` `^4.2.0` (4.6.7 today) and
`@opentelemetry/api` `~1.9.0` — 4 packages, all pure JavaScript, no Express, Hono or native binary, ajv
bundled in its dist; engines `node >=20`; ESM with types; Apache-2.0. All are runtime (`server`
`dependencies`), so `npm audit --omit=dev` must stay at 0 (verified 0 on 2026-12-20, #2424). The client
package (jose, cross-spawn, eventsource, pkce-challenge, …) is dev-only and never enters the image.

**Bridge (verified by probe at #2424).** `createMcpHandler(factory, { legacy: 'stateless', responseMode:
'json' })`, the configuration first designed here, answers 2025-era requests as **SSE**: `responseMode`
applies only to the 2026-07-28 leg. The bridge is therefore wired by hand (§10): the handler with
`legacy: 'reject'` for 2026-07-28 traffic, and for requests where `isLegacyRequest(request, parsedBody)`
is true a per-request `WebStandardStreamableHTTPServerTransport({ sessionIdGenerator: undefined,
enableJsonResponse: true })` connected to a fresh `Server` from the same factory. Both eras then answer
`application/json` with no `Mcp-Session-Id`. The SDK's own scope-challenge helpers work only for
`McpServer` (zod tools), not the low-level `Server`, and send the OAuth JSON error body, so the step-up
check is our code (§10).

**Not used:**

- **`@modelcontextprotocol/sdk` 1.x (1.32.3).** Its latest protocol is 2025-11-25, and it pulls Express 5,
  Hono, `cors`, `express-rate-limit`, `jose` and more into the runtime image. Its OAuth server helpers
  (`server/auth/router.js`: `mcpAuthRouter`, `authorizationHandler`, `tokenHandler`,
  `clientRegistrationHandler`, `revocationHandler`) are **Express routers** — verified in the package.
- **`@modelcontextprotocol/node`** (`toNodeHandler`): depends on `hono` and `@hono/node-server`. The bridge
  from Fastify to the SDK's web-standard handler is about 30 lines of our own code (§9).
- **`@modelcontextprotocol/fastify`**: only creates a Fastify app and adds Host-header validation; it does
  not implement MCP.
- **A hand-written JSON-RPC handler**: the 2026-07-28 revision removed `initialize`, added
  `server/discover`, per-request `_meta` envelopes, `Mcp-Method`/`Mcp-Name` header checks, `resultType`,
  `CacheableResult` and new error codes, while 2025-era clients still need the old handshake. Keeping two
  protocol eras correct by hand is more code and more risk than one pure-JS dependency.
- **No OAuth library.** The authorization server is our own code on Fastify (§4–§7). The SDK v2 server
  package has no authorization-server helpers, the v1 helpers need Express, and `openid-client` is a
  client library. The required subset (code + PKCE S256, refresh rotation, DCR for public clients,
  revocation, two metadata documents) is small and is specified here exactly.
- **No `@fastify/cors`, no `@fastify/formbody`.** The two CORS headers (§10) and the form parser (§5) are
  set by hand, scoped to the routes that need them.

### 2. Enablement, issuer and resource

- New environment variable **`MCP_ENABLED`** (`true`/`false`, case-insensitive, **default `true`**; any
  other value fails startup, like `OIDC_JIT_PROVISIONING`).
- `EXTERNAL_URL` is **usable** when it parses, has no path other than `/`, no query or fragment, and is
  `https:` — or `http:` while `SECURE_COOKIES=false` (the operator's existing "no TLS" switch; startup logs
  a warning).
- **Effective rule:** MCP and the OAuth server are **active** when `MCP_ENABLED` is not `false` **and**
  `EXTERNAL_URL` is usable. The app always starts; MCP never stops it:

  | `MCP_ENABLED` | `EXTERNAL_URL` | Result | Startup log (one line) |
  | --- | --- | --- | --- |
  | `false` | any | inactive | none |
  | unset | unset | inactive | `info`: MCP inactive, set `EXTERNAL_URL` to enable it |
  | unset | set, not usable | inactive | `warn`: MCP inactive, with the reason (path, scheme) |
  | `true` (explicit) | unset or not usable | inactive | `error`: MCP was requested but is inactive, with the reason |
  | unset or `true` | usable | active | `info`: MCP active at `<EXTERNAL_URL>/mcp` |

  **Why an explicit `true` without `EXTERNAL_URL` is an error line, not a failed start:** MCP is an
  optional feature; refusing to start would take the whole app (and the household's data) offline for a
  configuration slip in an add-on. The error level makes it visible in logs and monitoring, and the
  Connected apps card shows that MCP is inactive (`mcpUrl: null`).
- Inactive means: `/.well-known/oauth-*`, `/oauth/*` and `/mcp` answer `404` (standard error body) before
  any other check; the consent API (`/api/oauth/*`) passes the auth hook first (`401` without credential,
  `403 SESSION_REQUIRED` with a token) and then answers `404`; `csat_` tokens get `401` everywhere; the
  Connected apps list and Revoke keep working (§8), so old grants can be revoked.
- **Consent URL:** the consent page is the route id `oauthConsent` (`/connect`) of the shared route
  map; the server builds the consent URL with `routeUrl('oauthConsent', …)` (#2422).
- **Why `EXTERNAL_URL` is required.** The issuer and the resource identifier must be stable: tokens are
  bound to the resource (RFC 8707) and clients key their registration by issuer. The request-derived
  fallback used by OIDC depends on `TRUST_PROXY` and can yield the container's internal origin
  (Architecture › Configuration).
- `base` = `EXTERNAL_URL` origin without trailing slash. **Issuer** = `base`. **Resource** (canonical MCP
  server URI) = `base + "/mcp"`.

### 3. Endpoints and the `/api/` convention

| Path | Why outside `/api/` |
| --- | --- |
| `/.well-known/oauth-protected-resource/mcp` and `/.well-known/oauth-protected-resource` (same document) | RFC 9728 fixes the path |
| `/.well-known/oauth-authorization-server` | RFC 8414 fixes the path |
| `/oauth/authorize`, `/oauth/token`, `/oauth/register`, `/oauth/revoke` | OAuth protocol endpoints: OAuth error shape (`{ "error", "error_description" }`), form bodies, no session |
| `/mcp` | MCP endpoint: JSON-RPC bodies, Bearer only |

These are a documented exception to "all endpoints under `/api/`": they are protocol endpoints whose shapes
are fixed by RFCs or the MCP spec. The auth hook only handles `/api/*`, so none of them is in
`PUBLIC_ROUTES`; each does its own authentication. The SPA-facing consent and Connected apps endpoints
**are** under `/api/` with the standard error shape (§7, §8). The SPA fallback is unaffected: the paths are
registered routes.

### 4. Client registration (RFC 7591) and its hardening

`POST /oauth/register`, JSON body. Public clients only.

- **Accepted metadata:** `redirect_uris` (required, 1 to 10, each at most 2000 characters),
  `client_name` (optional), `grant_types` (default `["authorization_code","refresh_token"]`; must include
  `authorization_code`; only those two; **enforced**, see §5), `response_types` (default/only `["code"]`),
  `token_endpoint_auth_method` (default/only `none`), `application_type` (`native` default, or `web`).
  All other fields (`client_uri`, `logo_uri`, `software_id`, `scope`, `contacts`, …) are accepted and
  **ignored**, not stored, and not echoed. No `client_secret`, no `registration_access_token`, no RFC 7592
  management.
- **Redirect URI rules:**
  - Loopback: `http://127.0.0.1:<port>/<path>`, `http://[::1]:<port>/<path>`, `http://localhost:<port>/<path>`.
    At authorization time the **port is ignored** (RFC 8252 §7.3); scheme, host and path must match.
  - `https://<host>/<path>` (web clients such as claude.ai): exact string match.
  - Private-use schemes (RFC 8252 §7.1, e.g. `cursor://…`): scheme `^[a-z][a-z0-9+.-]*$`, not one of
    `http`, `https`, `javascript`, `data`, `file`, `vbscript`, `about`, `blob`, `ws`, `wss`, `ftp`; exact match.
  - Never: a fragment, userinfo, whitespace or control characters, plain `http` to a non-loopback host,
    or a relative URI.
  - Errors: `redirect_uris` missing or not an array → `invalid_client_metadata`; an array with 0 or more
    than 10 entries, or any bad entry → `invalid_redirect_uri`.
- **`client_name` sanitising:** trimmed; C0 and C1 control characters, bidi controls (U+202A–U+202E,
  U+2066–U+2069), LRM/RLM/ALM (U+200E, U+200F, U+061C) and zero-width characters (U+200B–U+200D, U+2060,
  U+FEFF) removed; 1 to 100 characters, else
  stored as NULL ("Unnamed app" in the UI). It is never trusted (§7).
- **Client id:** `csc_` + 16 random bytes hex. Not a secret.
- **Abuse limits** (the endpoint is open to the internet):
  - Rate limit 10 registrations per hour per client key (the global `normalizeIP` key, `/64` for IPv6).
  - Body limit 64 KiB (larger: `400 invalid_client_metadata`).
  - At most **50 pending clients** (never used in an authorization) at a time; above that `429`
    `{ "error": "temporarily_unavailable" }` with `Retry-After: 3600`.
  - Cleanup (§6) deletes a pending client 24 h after registration, and a client without grants 90 days
    after its last use.
- **Client ID Metadata Documents (CIMD) are left out for now.** CIMD is a SHOULD in 2026-07-28 and DCR
  is deprecated there, but DCR stays in the spec for at least 12 months and every target client (sbx,
  Claude clients) still registers dynamically when the metadata does not advertise
  `client_id_metadata_document_supported`. CIMD makes the server fetch arbitrary HTTPS URLs on request of
  an unauthenticated party, which on a self-hosted server in a home network is a server-side request
  forgery surface (private ranges, DNS rebinding, slow servers) that needs its own hardening. The schema
  leaves room for it (`oauth_clients.registration_type`). Revisit when a primary client stops supporting
  DCR.

### 5. Authorization endpoint, consent and tokens

**`GET /oauth/authorize`** (server route, no session needed):

1. Unknown `client_id`, or `redirect_uri` that does not match a registered one (or missing while more
   than one is registered) → **no redirect**: `302` to the SPA `/connect?error=invalid_client` or
   `?error=invalid_redirect_uri` (RFC 6749 §4.1.2.1).
   **Stored redirect URIs are re-validated before use**, with the same classification as at registration
   (§4: https, loopback http, or an allowed private scheme): a given `redirect_uri` is classified before it
   is matched; without `redirect_uri` and with exactly one registered URI, that stored URI must pass the
   classification, else `302 /connect?error=invalid_redirect_uri` and no request is created.
2. Further errors redirect to the `redirect_uri` with `error`, `state` (when given) and `iss`:
   `response_type` not `code` → `unsupported_response_type`; `code_challenge` missing or
   `code_challenge_method` not `S256` → `invalid_request`; unknown scope value → `invalid_scope`;
   `resource` given and not equal to the resource (scheme and host compared case-insensitively, one
   trailing slash ignored) → `invalid_target`; a parameter given twice → `invalid_request`.
3. Otherwise store an `oauth_authorization_requests` row (15 minutes) and `302` to
   `/connect?request=<id>` (SPA route `oauthConsent`).

- Missing `scope` means `project`. Missing `resource` means the resource (2026-07-28 makes it a client
  MUST; we accept its absence). `state` is optional and echoed unchanged. Other parameters (`prompt`,
  `nonce`, …) are ignored.
- **The consent page is in the SPA**, behind `AuthGuard`. A signed-out user is sent to
  `/login?next=/connect?request=…` and comes back after local or OIDC sign-in.
- The page reads `GET /api/oauth/authorization-requests/:id` and submits
  `POST /api/oauth/authorization-requests/:id/decision`, which returns `{ "redirectUrl" }`; the page then
  calls `window.location.assign(redirectUrl)`.
  - **No form POST, so CSP `form-action 'self'` is not involved** (it governs form submissions and, in
    some browsers, their redirects; a script navigation is not one). Helmet's CSP stays unchanged.
  - **CSRF:** the decision is a JSON `POST` with the `SameSite=Lax` session cookie, like every other
    mutation of the app. A cross-site page cannot send the cookie with a `POST`, and a `text/plain` form
    body fails the route's object schema. Clickjacking is blocked by `X-Frame-Options: SAMEORIGIN`.
  - The request id (`csq_` + 32 random bytes hex) is bound to the first signed-in user who reads it;
    for anyone else it is `404`.
  - Both routes are **session-only** (not in the token policy, so an API token or an OAuth token gets
    `403 SESSION_REQUIRED`): an agent can never approve its own consent.
- **Redirect re-check at consent:** `GET /api/oauth/authorization-requests/:id` and the decision
  (`allow` and `deny`) classify the request's stored redirect URI again. If it fails, the request is
  deleted and the answer is `404 OAUTH_REQUEST_NOT_FOUND`: the page never renders it, no `redirectUrl` is
  returned and no grant is created.
- **Consent is shown on every authorization.** There is no silent re-approval of a known client, because
  with open registration any client can claim any name.
- **Allow** creates an `oauth_grants` row (not yet active) and an authorization code, deletes the request
  and returns `redirect_uri?code=…&state=…&iss=<issuer>`. **Deny** returns `…?error=access_denied&state=…&iss=…`.
  `iss` is always sent (RFC 9207); the metadata says `authorization_response_iss_parameter_supported: true`.
- **Scopes at consent:** `project` is always granted. `admin` is offered only when the client requested it
  **and** the user is an admin; the box is **unchecked** by default. A decision that names `admin` when it
  is not grantable (member, or not requested) has it **dropped silently**; the grant gets `project` and the
  token response's `scope` tells the client. There is no error code for this.

**`POST /oauth/token`** (`application/x-www-form-urlencoded`; parser registered only in the OAuth plugin's
encapsulated context, duplicate parameters → `invalid_request`; body limit 16 KiB; responses carry
`Cache-Control: no-store`). Every check below runs **before** the code or refresh token is marked used, so a
malformed request never consumes a valid one. Unknown `client_id` → `invalid_client`; a code or refresh token
issued to another client → `invalid_grant` (RFC 6749 §5.2):

| `grant_type` | Required | Checks |
| --- | --- | --- |
| `authorization_code` | `code`, `client_id`, `code_verifier`; `redirect_uri` if it was in the authorization request | Code live and unused, issued to this client; `BASE64URL(SHA-256(code_verifier))` equals the challenge; `redirect_uri` equal; `resource`, if given, equal to the grant's |
| `refresh_token` | `refresh_token`, `client_id` | Token live and unused, of this client; `scope`, if given, a subset of the grant's (narrows the new access token only); `resource`, if given, equal |

Success: `200 { "access_token", "token_type": "Bearer", "expires_in": 3600, "refresh_token", "scope" }`.
**`grant_types` is enforced:** a client registered without `refresh_token` gets no refresh token at code
exchange (`refresh_token` absent from the response) and `400 unauthorized_client` on a refresh request. That
check runs after the unknown-client check and before anything is consumed, and it does not count as a
failed credential. An active grant of such a client stops working when its last access token expires (1 h); the hourly dead-grant rule (§6) then removes it, so it never lingers in Connected apps.
Exchanging a code activates the grant and **deletes the user's other grants for the same client** (a
re-authorization replaces the old connection instead of piling up rows).

### 6. Token model

**Opaque tokens, SHA-256 hashed, looked up in SQLite** — the ADR-041 model. JWTs were rejected: every
request already reads the user row (live role and deactivation), so a self-contained token saves nothing,
revocation would still need a lookup, and a signing key would need storage and rotation.

| Credential | Format | Stored | Lifetime |
| --- | --- | --- | --- |
| Client id | `csc_` + 32 hex | plain (`oauth_clients.id`) | §4 cleanup |
| Authorization request id | `csq_` + 64 hex | plain (`oauth_authorization_requests.id`), like session ids | 15 min |
| Authorization code | `csac_` + 64 hex | SHA-256 hex | 2 min, single use |
| Access token | `csat_` + 64 hex | SHA-256 hex | 1 h |
| Refresh token | `csrt_` + 64 hex | SHA-256 hex | no time limit; single use (rotated); only for clients registered with the `refresh_token` grant type (§5) |
| Grant | — | `oauth_grants` row | **indefinite**: until the user revokes it, the user is deactivated or deleted, or reuse detection deletes it |

- All prefixes differ from `cst_` (personal API tokens), so the auth hook and secret scanners can tell
  them apart. 256-bit random secrets need no slow hash and no constant-time compare (ADR-041 §1 applies
  unchanged).
- **Rotation and reuse detection:** a refresh request marks the presented refresh token `used_at` and
  issues a new access and refresh token. Presenting a **used** refresh token (or a used code) is treated
  as theft: the whole grant is deleted, `invalid_grant`. There is no grace window; a client that lost the
  response of a refresh must ask the user again. Simple, and acceptable for 1-5 users.
- **Limits:** 20 grants per user (consent answers `409 OAUTH_GRANT_LIMIT_REACHED`); 50 pending clients (§4).
  Because grants never expire by time, this limit is the only bound on how many live connections a user
  accumulates; together with "a code exchange deletes the user's other grants of the same client" (§5) it
  keeps the list short. Only Revoke frees a slot.
- **Revoke** (Connected apps, or RFC 7009 with a refresh token) deletes the grant; its codes, access and
  refresh tokens go with it (`ON DELETE CASCADE`), so the next `/mcp` call gets `401`. RFC 7009 with an
  access token deletes only that token; with an authorization code it is a no-op `200` (the code expires
  within 2 minutes). A token of another client → `invalid_client` (RFC 7009 §2.1). `/oauth/revoke` is rate
  limited to 60 per minute per client. The client row stays (other grants, cleanup).
- **Deactivated user:** validation joins `users.deactivated_at IS NULL`, so every token stops at once; the
  rows stay (as ADR-041). Deleting the user row cascades.
- **Role downgrade:** the effective scope is the token's scope ∩ the grant's scope, and admin routes
  still run `requireRole('admin')`. **Demoting an admin removes `admin` from all of that user's grants in
  the same transaction** (`userService.updateUserById`), so a later re-promotion does not silently revive
  the agent's admin access; it needs a new consent.
- **Cleanup** runs in the existing hourly session cleanup and deletes: expired authorization requests;
  expired codes and access tokens; superseded (used) refresh tokens 30 days after their `used_at` (until
  then a replay is recognised as reuse and deletes the grant; afterwards it is just an unknown token,
  `invalid_grant`); grants never activated 15 minutes after consent; clients per §4 (pending 24 h,
  without grants 90 days after last use); and dead grants (below). It never deletes a grant that holds a
  live token, so a refresh-capable grant is never removed by time.
- **Dead-grant rule:** the hourly cleanup deletes an **activated** grant (`activated_at IS NOT NULL`) that
  has **no live access token and no live refresh token**. *Live access token* = a `kind = 'access'` row with
  `expires_at > now`. *Live refresh token* = a `kind = 'refresh'` row with `used_at IS NULL` (refresh tokens
  have no expiry). Codes are not considered. The rule only ever matches grants of clients registered without
  `refresh_token` in `grant_types`: a refresh-capable grant gets a refresh token at activation, rotation marks
  the old one used and inserts the new one in one transaction, and reuse detection deletes the whole grant, so
  an activated refresh-capable grant always holds exactly one unused refresh token. The indefinite-grant
  decision (§15) is unaffected. **Order:** the rule is independent of the other cleanup steps, because it
  compares `expires_at > now` itself instead of relying on expired access tokens having been deleted first; it
  may run before or after them, in the same transaction or not. The cascade removes the grant's remaining
  (expired or used) token rows. **Precondition:** the code exchange sets `activated_at` and inserts the
  access (and refresh) token in one transaction, and refresh rotation does the same, so the rule never sees
  a grant between activation and its first token.

  Exact statement (SQLite; `:now` is the cleanup's ISO 8601 timestamp, the format all `expires_at` values use):

  ```sql
  DELETE FROM oauth_grants
  WHERE activated_at IS NOT NULL
    AND NOT EXISTS (
      SELECT 1 FROM oauth_tokens t
      WHERE t.grant_id = oauth_grants.id
        AND ((t.kind = 'access' AND t.expires_at > :now)
          OR (t.kind = 'refresh' AND t.used_at IS NULL))
    );
  ```
- **Password change, OIDC changes:** no effect on grants (ADR-041 §6).
- **Restore:** a local restore brings back the grants of the archive; an uploaded backup brings back none
  ([ADR-042](ADR-042-Backup-Download-And-Upload) §6: tokens, grants, pending authorization requests and
  clients are deleted), so every client must register and authorize again (sbx: `sbx mcp auth rm <name>`,
  then authorize, or re-add the server). After a local restore a client's newest refresh token is
  usually unknown (it was rotated after the backup), so clients re-authorize, and grants revoked after the
  backup exist again — review Connected apps after a restore, as for API tokens.

### 7. Consent page content (unverified client names)

The SPA shows, in this order: "‹client name›" as plain text (React text node, no markup, no link) with
the note "Name given by the app itself — Cornerstone cannot verify it"; where the browser will be sent
(loopback: "an app on this computer" plus the address; https: the host in bold; private scheme: the
scheme); when the client registered ("today", or the date); the scopes with the Administration box; Allow
and Deny. No logo, no `client_uri` link. The page never auto-submits.

### 8. Scopes and the route policy

| Scope | Meaning | Reaches |
| --- | --- | --- |
| `project` | All project data (default, always granted) | Every route the personal-token policy allows (`apiTokenPolicy.ts`), **minus** the file-transfer routes (§11), **plus** `GET /api/config` (public) |
| `admin` | Administration (admins only, unchecked by default) | `POST /api/users`, `PATCH /api/users/:id`, `DELETE /api/users/:id`, `POST /api/users/:id/unlock`, `POST /api/backups`, `DELETE /api/backups/:filename`, `POST /api/backups/:filename/restore` |

**Never reachable with an OAuth token** (403 `SESSION_REQUIRED`): `POST /api/users/me/password`,
`PATCH /api/users/me`, `/api/users/me/api-tokens*`, `/api/users/me/dav/*`, `GET
/api/backups/:filename/download`, `POST /api/backups/upload`, `/api/oauth/*`,
`/api/users/me/oauth-grants*` — and **`PATCH /api/users/:id` when `:id` is the caller's own id** (that is an
own-account edit through the admin route: an e-mail change could take the account over through OIDC
linking). The check sits in the auth hook, which sees `request.params` at `preValidation`.

- New `server/src/plugins/oauthPolicy.ts`: `isOAuthRouteAllowed(method, route, scopes, params, userId)`
  → `'allowed' | 'insufficient_scope' | 'session_required'`. A route is allowed only if it is a **tool
  route** and its scope is held. "Tool route" is checked against the **static** catalog
  (`isToolRouteKey` in `server/src/mcp/toolRoutes.ts`: key in `toolCatalog.ts` and not in
  `toolExclusions.ts`), not the per-app registry, so the policy stays a pure function; a non-tool route →
  `session_required`. In turn the registry exposes a route only when this policy allows it with
  `['project','admin']`, so the registry is always a subset of the policy (§11). `project` routes reuse `isApiTokenRouteAllowed`; the admin
  list and the self-edit rule are explicit. Role checks stay in the routes (`requireRole`).
- `scopes_supported` is `["project","admin"]` in **both** metadata documents. Listing `admin` in the
  resource metadata makes a client without `--scope` request both; consent still grants `admin` only when
  the admin ticks it. This also keeps `sbx mcp add … --scope admin` valid whichever document sbx checks.
  `offline_access` is not used: refresh tokens are always issued.

### 9. Auth integration and in-process dispatch

**`/mcp` authentication** (own `onRequest` hook, before the body is read — §10; not the `/api` hook): `Authorization: Bearer csat_…` only.
Missing, other scheme, `cst_` token, unknown, expired or revoked → `401` with
`WWW-Authenticate: Bearer resource_metadata="<base>/.well-known/oauth-protected-resource/mcp", scope="project"`
(plus `error="invalid_token"` only when the header is `Bearer <non-empty value>`, any value incl. `cst_…`; a missing header, a bare `Bearer` or another scheme gets the plain challenge). Only such `Bearer <value>` failures count on the ADR-041 failure
limiter (`AUTH_RATE_LIMIT_*`, 429 + `Retry-After`). A valid token records `last_used_at` on the grant and the
client (at most every 5 minutes).

**Dispatch: re-present the bearer, plus a process-local dispatch marker.**
A `tools/call` runs `app.inject({ method, url, query, payload, headers })` with
`Authorization: Bearer <the same csat_ token>`, `x-cornerstone-mcp-dispatch: <secret>` and
`remoteAddress: <the caller's IP>`; no cookie.

- The `/api` auth hook gains a third Bearer kind: a `csat_` value decides alone (the cookie is not read,
  as for `cst_`). It is accepted **only** when the request also carries the dispatch header equal to a
  32-byte secret generated at boot and held in memory (compared with `timingSafeEqual`); otherwise `401`.
  It then validates the token exactly as `/mcp` does, applies `isOAuthRouteAllowed`, and sets
  `request.user`, `request.authMethod = 'oauth'` and `request.oauth = { grantId, clientId, scopes }`.
- **Why re-present instead of a trusted internal identity:** the route policy, scope check and live user
  lookup run in the same hook for every request, so there is one enforcement point. A trusted header that
  *carries* a user id would let any bug that forwards a client header impersonate any user. The marker
  carries nothing; leaking it alone grants nothing, because a valid token is still required.
- **Why the marker at all:** audience binding. A token issued for `<base>/mcp` must not work as a general
  REST credential (2026-07-28 "Token Handling"); without the marker a `csat_` token sent straight to
  `/api/*` gets `401`.
- `remoteAddress` makes per-route rate limits key on the real client, not on `127.0.0.1`.
- Never log the marker, the token or `request.headers` (ADR-041 §6).

### 10. MCP endpoint

- `POST /mcp` only. Any other method → `405` with `Allow: POST` and body
  `{ error: { code: "VALIDATION_ERROR", message: "Method not allowed; use POST" } }` (the error handler's
  generic 4xx code; no new `ErrorCode`). 2026-07-28 removed the GET stream; 2025-era stateless servers
  answer 405.
- **Check order** (first failing check answers; #2424):
  1. MCP inactive → `404` (§2).
  2. `Origin` header present and not `base` → `403 FORBIDDEN` (the spec MUST; it blocks browser pages).
  3. Method not `POST` → `405`.
  4. Route rate limit (**300 requests per minute** per client key) → `429`.
  5. Authentication (§9) → `401`, or `429` from the failure limiter.
  6. Content type not JSON → `415`.
  7. Body over 1 MiB → `413`; malformed JSON → `400`.
  8. Scope step-up (below) → `403`.
  9. The SDK.

  Steps 1–5 run before Fastify reads the body (an `onRequest` hook, not a `preHandler`): **the body of an
  unauthenticated request is never parsed.**
- **Bridge:** build a web `Request`: URL `base + "/mcp"`, method always `POST`, body the parsed JSON, and
  only the allow-listed headers `content-type`, `accept` and `mcp-*` (never `authorization`, `host`,
  `cookie` or the dispatch marker; the SDK gets the caller through `authInfo`). If
  `isLegacyRequest(request, parsedBody)`, connect a fresh `Server` from the factory to a per-request
  `WebStandardStreamableHTTPServerTransport({ sessionIdGenerator: undefined, enableJsonResponse: true })`
  and let it handle the request; otherwise call `handler.fetch(request, { parsedBody, authInfo })` of
  `createMcpHandler(factory, { legacy: 'reject', responseMode: 'json', maxSubscriptions: 0,
  keepAliveMs: 0 })`. Copy status, headers and body to the reply. No SSE in either era, no
  `Mcp-Session-Id` (§1).
- **Protocol versions:** whatever the SDK serves, unfiltered: 2026-07-28 (per-request `_meta`,
  `server/discover`, `MCP-Protocol-Version` and `Mcp-Method`/`Mcp-Name` header checks) and, statelessly
  with `initialize`, 2025-11-25, 2025-06-18, 2025-03-26, 2024-11-05 and 2024-10-07.
- **SDK answers besides `200`/`202`/`400`:** `406` on the 2025-era leg when `Accept` lacks
  `text/event-stream` (spec-conformant for those revisions); `404` with JSON-RPC `-32601` for a method
  2026-07-28 does not have (`initialize`, `ping`, `resources/list`, …); `400` with `-32020` for a header/body
  mismatch. Accepted as is.
- Capabilities: `tools` without `listChanged`; no resources, prompts, logging or sampling.
  `subscriptions/listen` is refused in-band: `maxSubscriptions: 0` (verified as accepted by 2.6.0; the
  SDK answers `-32603`), `keepAliveMs: 0`.
- **Batches.** The 2025-era leg accepts JSON-RPC batches of up to 100 messages (the SDK limit,
  `MAX_BATCH_SIZE` in its legacy transport); a batch is
  one request on the route rate limit. **Accepted, with this reasoning:** the token holder has the same
  reach as a `cst_` personal token, which has no general rate limit on `/api/*`; every dispatched call
  still passes the `/api` auth hook, the route policy and the route's own limits keyed on the caller's
  `remoteAddress` (§9); expensive work (file transfer, backups) is excluded from the catalog (§11). The
  step-up pre-check scans every message of a batch.
- **Scope step-up:** a `tools/call` of an admin-scope tool by an **admin** whose token lacks `admin` gets
  HTTP `403` with `WWW-Authenticate: Bearer error="insufficient_scope", scope="project admin",
  resource_metadata="…"` and body `OAUTH_INSUFFICIENT_SCOPE`, so the client can re-authorize. This is
  our check before the SDK. **Every other tool the caller cannot see** — unknown, excluded, hidden by role
  (a member calling an admin tool, or an admin demoted since `tools/list`), hidden by scope for a member —
  gets JSON-RPC `-32602`; visibility is re-checked at call time with the live role. No `FORBIDDEN` tool
  error is produced for a hidden tool.
- **CORS:** none on `/mcp`, `/oauth/token`, `/oauth/register`, `/oauth/revoke` and `/oauth/authorize`. The
  three metadata documents send `Access-Control-Allow-Origin: *` (GET only, no credentials): they are
  public and contain no secrets. Browser-based MCP clients are therefore not supported (the Origin check
  would refuse them anyway); all target clients are native or server-side.
- **Logging/audit:** one info line per `tools/call`: tool name, `clientId`, `grantId`, `userId`, HTTP status
  of the inject, duration. Never argument values or results; an argument error names **argument names**
  only. Fastify's own "incoming request" / "request completed" lines are **off** for a dispatched inject
  (one that carries the **matching** dispatch marker of §9), because its URL carries the arguments; error
  lines for such a request carry only `err` and the request id, never `request.url` or the body. History records the **user** as actor, as for API tokens and sessions; it does **not**
  record the client. Recording it would need a column on every history-bearing table; the Connected apps
  list shows last use per client instead.
- **No response size cap.** The bound is structural: routes that move file bytes are excluded
  (`file-transfer`, §11; the parity test keeps every new route classified), and list routes are paged
  (`pageSize` ≤ 100) or small by nature. A JSON response is held twice in memory (inject payload and tool
  result), a few MB at most. A route that can return an unbounded JSON body needs paging or an exclusion,
  not a cap here.

### 11. Tool registry

- **Collection:** `buildApp()` adds an `onRoute` hook **before** the first route registration; it records
  every route under `/api/` (method, pattern without trailing slash, `schema.params`, `schema.querystring`,
  `schema.body`, and the roles of a `requireRole()` preHandler). The registry freezes at `onReady`.
- **Files:** `server/src/mcp/types.ts` (definitions), `toolCatalog.ts`, `toolExclusions.ts`,
  `toolRoutes.ts` (`toolRouteKey`, `isToolRouteKey`), `toolNames.ts` (name derivation),
  `toolSchema.ts` (input schema and `splitToolArguments`), `toolRegistry.ts` (collector, freeze,
  `isToolVisible`, `app.mcpTools`).
- **Catalog:** `server/src/mcp/toolCatalog.ts`, keyed `'METHOD /api/pattern'`:
  `{ summary: string; scope?: 'admin'; hints?: { readOnlyHint?, destructiveHint?, idempotentHint?,
  openWorldHint? }; input?: JSONSchema | 'none' }`. English only (agent-facing, not UI; i18n rules do
  not apply).
  - **Summary rules:** one line, starts with an upper-case letter, 8–100 characters, no trailing period,
    no `TODO`. Nouns use the glossary's English canon first and the API word once in parentheses where it
    differs ("List tasks (work items) with filters, sorting and paging"); status words use the canon.
  - `hints` lists only the hints that differ from the method default.
- **Exclusions:** `server/src/mcp/toolExclusions.ts`, same key, `{ reason, note }`, `reason` one of
  `file-transfer`, `session-only`, `auth-flow`, `infrastructure`.
  - `file-transfer`: `GET /api/photos/:id/file`, `GET /api/photos/:id/thumbnail`, `POST /api/photos`,
    `PUT /api/photos/:id/annotation`, `GET /api/paperless/documents/:id/thumb`,
    `GET /api/paperless/documents/:id/preview`, `POST /api/paperless/documents`.
    `DELETE /api/photos/:id/annotation` stays a tool: it moves no bytes.
  - `session-only`: every route in the never list (§8), including `GET /api/users/me/dav/profile`.
  - `auth-flow`: `/api/auth/*`. `infrastructure`: `GET /api/health`, `GET /api/health/ready`.
- **Name:** derived, never hand-written: lower-case method + the literal path segments after `/api/`
  (kebab-case and camelCase → snake_case, joined by `_`; parameter segments dropped) + `_by_id` when the
  path ends in a parameter. Examples: `GET /api/work-items` → `get_work_items`;
  `GET /api/work-items/:id` → `get_work_items_by_id`;
  `DELETE /api/vendors/:vendorId/invoices/:invoiceId/deposits/:id` → `delete_vendors_invoices_deposits_by_id`;
  `POST /api/undo/:token` → `post_undo_by_id`. Over the 237 routes of #2423 the scheme is collision-free and the
  longest name has 43 characters. Limit: `^[a-z0-9_]{1,48}$` (48 leaves room for a client-side server
  prefix within the common 64-character model limit).
- **Input schema:** `{ type: 'object', properties, required, additionalProperties: false }` merged from
  path params (each required; any path parameter without a property schema — no `params` schema, or a
  `params` schema that lacks it — becomes `{ "type": "string" }`), then querystring properties, then the
  body:
  - an object body whose property names do not collide with params or query is flattened (always, also
    when it has body-level combinators); body-level `anyOf`/`oneOf`/`allOf`/`not`/`if`/`then`/`else`/
    `minProperties`/`maxProperties`/`dependentRequired` are **dropped** from the tool schema, because some
    model APIs reject combinators at a tool's top level. The route's validation still enforces them, and
    the summary states such a rule in words;
  - any other body (array, primitive, or a name collision) goes under the property `body`. `body` is the
    wrapper only when the body is **not** flattened: a flattened body may itself contain a field named
    `body` (the diary routes do). The registry's input map, not the property name, decides where an
    argument goes.
  - The tool keeps the route's real parameter names (`token`, not `id`), and the registry remembers
    which property goes where.
  - **Schema-less** = the route declares neither `schema.querystring` nor `schema.body` (a `params`
    schema does not count). For those the catalog's `input` is required — `'none'` (no inputs besides
    path params) or a hand-written schema for a handler that reads undocumented query or body fields. A
    route with a querystring or body schema must not carry `input` (one source of truth).
  - The route's own AJV validation still runs on dispatch; the tool schema is guidance. Because AJV is
    configured with `removeAdditional: true`, unknown top-level arguments would be silently dropped, so
    `splitToolArguments` rejects them first (below).
- **Argument split:** `splitToolArguments(tool, args)` (pure, `toolSchema.ts`) maps arguments to path,
  query and payload via the input map; it fails with `not-an-object`, `unknown-argument` (all unknown
  top-level names, checked first), `missing-path-param` or `bad-path-param`. Nested objects are left to the
  route. A path argument of `.` or `..` is refused (`bad-path-param`): URL normalisation would route the
  call to a different endpoint. The caller (§10) turns a failure into a tool error.
- **Annotations:** all four hints are **always emitted** (MCP's own defaults for omitted hints are
  `destructiveHint: true`, `openWorldHint: true`). Defaults from the method:

  | Method | `readOnlyHint` | `destructiveHint` | `idempotentHint` | `openWorldHint` |
  | --- | --- | --- | --- | --- |
  | `GET` | true | false | true | false |
  | `POST` | false | false | false | false |
  | `PUT`, `PATCH` | false | false | true | false |
  | `DELETE` | false | true | true | false |

  The catalog overrides them (e.g. `openWorldHint: true` for `/api/paperless/*`, the LLM routes,
  `GET /api/search` and `GET /api/document-links`; `readOnlyHint: true` for POSTs that write nothing such
  as `POST /api/schedule`; `destructiveHint: true` for restore, merge, Undo, batch revert and
  auto-itemize). A `GET` tool is always read-only, and a read-only tool is never destructive. `title` =
  summary.
- **Description:** `summary` + newline + `METHOD /api/pattern` + "Requires the Administration scope." for
  admin tools.
- **`tools/list`:** only the tools the caller may call (scope ∩ current role; admin tools need both),
  decided by `isToolVisible(tool, { scopes, role })` (`toolRegistry.ts`): the tool's `requiredScope`
  (`admin` for the §8 admin routes, else `project`) must be held, and its `requiredRoles` must include the
  caller's role. `requiredRoles` comes from the route's `requireRole()` preHandler, which records its roles
  in a module `WeakMap` (`requiredRolesOf(fn)` in `plugins/auth.ts`; `null` = any role). Three
  `project`-scope tools are admin-role only (`GET /api/backups`, `GET /api/backups/scheduler-status`,
  `GET /api/settings/integrations`). The registry is `app.mcpTools` (`list()`, `get(name)`). The visible tools
  are sorted by name, **50 per page**, opaque `nextCursor` (base64url of JSON `{ o, h }`: the offset and the first 16 hex characters of the
  SHA-256 of the visible tool names; a stale or invalid cursor → JSON-RPC `-32602`). 2026-07-28 cache hints: `cacheScope: "private"`,
  `ttlMs: 300000`.
- **`tools/call` result:** dispatch per §9, then:
  - 2xx with a JSON body: `content: [{ type: "text", text: <body as JSON> }]`, `structuredContent:
    <body>`. On 2025-era requests `structuredContent` is **omitted** when the body is not an object (the SDK
    would wrap it as `{ result: … }`); the text block carries it. On 2026-07-28 the value is sent as is.
    Undo tokens in bodies pass through.
  - Empty body (`204`, or any 2xx without a body): `content: [{ type: "text", text: "{\"status\":<status>}" }]`,
    `structuredContent: { status: <actual status> }` (204 for every current empty route).
  - Argument errors (`problem` `unknown-argument`, `missing-path-param` or `bad-path-param`): `isError: true`, `{ status: 400, error:
    { code: "VALIDATION_ERROR", message: "<phrase>: <names>", details: { problem, arguments: <names> } } }`;
    the route is not called. `arguments` lists names, never values. (MCP: input errors are tool
    execution errors, not protocol errors.)
  - 4xx/5xx: `isError: true`, text and `structuredContent` = `{ status, error: { code, message, details? } }`
    (the standard error shape), so the model can correct its input.
  - A non-JSON success body → `isError: true` with `{ status, error: { code: "NON_JSON_RESPONSE" } }`;
    it means the route belongs on the exclusion list.
  - Unknown or hidden tool name → JSON-RPC `-32602` (the admin step-up exception is in §10).
- **Parity test** (`server/src/mcp/toolRegistry.test.ts`, builds the app): every collected non-HEAD `/api`
  route is in exactly one of catalog and exclusions; no catalog or exclusion key without a route; names
  unique and within the limit; every schema-less catalog entry has `input`; every `GET` tool is
  `readOnlyHint: true`; every admin-scope tool is one of the §8 admin routes and vice versa; every
  `session-only` exclusion is refused by `isOAuthRouteAllowed`.
- **Fail closed, the same in every environment** (no `NODE_ENV` branch): at `onReady` every registry
  defect hides that route and logs one `error` line (`mcpTool`, `problem`, `detail`); startup never fails.
  Problem codes: `both-lists`, `no-entry`, `unsupported-method`, `bad-summary`, `input-missing`,
  `input-not-allowed`, `scope-mismatch`, `bad-hints`, `schema-collision`, `unsupported-schema`,
  `bad-name`, `policy-refused` (§8 does not allow it), `duplicate-name` (every route sharing the name is
  hidden) and `stale-entry` (a catalog or exclusion key without a route). An unexpected error while
  freezing exposes no tools. The parity test is the development gate; the log line is the production
  signal.
- **Counts at #2423:** 237 non-HEAD `/api` routes = 207 tools + 30 exclusions (file-transfer 7,
  session-only 15, auth-flow 6, infrastructure 2). **With #2426:** 238 routes = 208 tools + 30 exclusions
  (`POST /api/source-reports/paperless-upload` is a tool, `openWorldHint: true`).

### 12. Amendments to ADR-041

- §2 rule 3 ("a Bearer value without the `cst_` prefix is ignored") now has one exception: a `csat_`
  value is an OAuth access token and decides alone (§9 above).
- §3's policy is reused as the `project` scope of OAuth; `apiTokenPolicy.ts` remains the single list of
  what tokens reach. Backups create/delete/restore and user administration stay session-only for
  personal tokens; they are reachable only through OAuth with the `admin` scope.
- §6 CORS note: CORS is now sent on the three OAuth metadata documents only. `/api/*` still sends none.
- Context: "OAuth is out of scope" is superseded by this ADR.

### 13. Server-side report PDF (#2426)

**Shipped (#2426).** Server modules: `server/src/services/reportPaperlessUploadService.ts` (check order,
guard, budget, upload, response mapping), `server/src/services/reportPdf/reportPdfEngine.ts` (Node engine,
policies, lazy fonts), `reportPdf/reportLocales.ts` (report-language `ReportT`, its own i18next instance),
`reportPdf/paperlessDocumentFetcher.ts` (filter-tag check + preview bytes, 25 MB / 15 s, `AbortError` on a
preparation abort, `null` otherwise), `paperlessService.ts` (`fetchDocumentPreviewBytes` with
`redirect: 'error'` and a byte counter, `assertPaperlessMetadataIds`, upload with tag/correspondent/
document-type ids), and `server/scripts/copyReportLocales.mjs` (the `copy-report-locales` build step). The
route is in `server/src/routes/sourceReports.ts`; it sets `Retry-After` from `ReportGenerationBusyError`.
The 45 s budget starts at the one-at-a-time guard (step 4 of the contract's check order).

- **One implementation, engine injected.** The report builders (data → `ReportContent` → pdfmake
  definition, column geometry, part plan, naming) **and** the two render orchestrations (single PDF with
  attachments; split into parts: estimate, plan, render, verify, shift) and the attachment acquisition move
  to `shared/src/reportPdf/`, published as the **subpath export `@cornerstone/shared/reportPdf`**, not the
  main barrel. The shared code imports no renderer, no i18n library, no DOM and no `fetch`; it receives
  `engine: ReportPdfEngine` (`renderDocument(definition) → Uint8Array`, pdf-lib's `PDFDocument`),
  `fetchDocument(documentId, signal?) → Uint8Array | null`, `reportT: ReportT` and `ReportFormatters` (the
  existing injection-only locale contract). Browser engine: `client/src/lib/reportPdf/loader.ts` (pdfmake
  browser build + vfs fonts, lazy, as before). Server engine:
  `server/src/services/reportPdf/reportPdfEngine.ts` (pdfmake Node printer). A second, server-only layout
  implementation was rejected: about 2,400 lines of layout code would drift on the next fix.
- **Subpath, not the main barrel:** every page imports `@cornerstone/shared`; the layout code and the
  pdfmake types stay out of it (the client's main chunk does not grow; `shared/dist/index.d.ts` has no
  `pdfmake` reference). Small app-wide pieces (report key sets, skip reasons, `formatCurrency` /
  `formatDate`, locale tags) go to the main barrel. Resolution: `moduleResolution: "bundler"` (TypeScript,
  all workspaces) and webpack 5 honour `exports`; Node resolves it at runtime; Jest maps the subpath to
  `shared/src/reportPdf/index.ts` in the client and shared projects (`moduleNameMapper`, listed **before** the
  `^@cornerstone/shared$` entry), while the server project resolves the built `shared/dist` as it does for
  the main barrel.
- **The document definition is built in-process, not serialised:** it carries pdfmake's `header`/`footer`
  **functions**. (This section first called it "plain JSON"; nothing crosses a process boundary, so
  functions are fine.)
- **Server engine configuration (required):** `setUrlAccessPolicy(() => false)` (no remote image, font or
  file is ever fetched by pdfmake; SSRF) and `setLocalAccessPolicy((path) => FONT_PATHS.has(path))` with
  the 4 Roboto TTF paths only (no local file read through an `image` node; LFI). The builders never put
  request text anywhere but `text` nodes, but the policies hold even if one did. Fonts are the Roboto files
  of pdfmake's package (`node_modules/pdfmake/fonts/Roboto/`, no asset in git), **resolved lazily at the
  first render** and cached (not at startup: `buildApp()` runs in hundreds of test files); a missing font
  file is a `500` at that call plus one `error` log line.
- **Dependencies:** `server` `dependencies` gain `pdfmake` **0.3.16**, `pdf-lib` **1.17.1** and `i18next`
  **27.2.16**, exact pins, the same versions as `client` (`@types/pdfmake` 0.3.6 in client and shared dev).
  All pure JS and already in the runtime image through `client` `dependencies`; `npm audit --omit=dev` stays
  0. CI's `check-single-dep-version.sh` also checks `pdfmake pdf-lib i18next`: parity needs one version on
  both sides. The parity test's text extractor `unpdf` **3.1.0** is a root `devDependency` (MIT, no
  dependencies; its peers `pdfjs-dist` and the native `@napi-rs/canvas` are optional and must not be
  installed — `npm ls @napi-rs/canvas` stays empty).
- **Strings:** `i18next` on the server, not a hand-written translator: the report strings use plurals,
  interpolation, `ns` options and the `en` fallback, and parity needs the client's exact semantics. The
  server loads the same `client/src/i18n/{en,de}/{budget,common}.json` files: a server build step copies
  them to `server/dist/i18n/`; under Jest the loader reads `client/src/i18n/`. No duplicate locale files.
- **Parity test:** the same synthetic fixtures (en and de; attachments; parts; cover letter on/off; a hidden
  column) are rendered in Node by pdfmake's **browser bundle** (`pdfmake/build/pdfmake` + `vfs_fonts`, the
  files the wizard loads) and by the server engine, and compared by page count, per-page text (`unpdf`),
  part count, part file names and attachment page count. It also asserts that the vfs font bytes equal the
  TTF files the server reads (same metrics, so same line breaks). Real-browser output stays covered by the
  wizard's E2E suite.
- **Endpoint:** `POST /api/source-reports/paperless-upload` (data family: session, `cst_` token, or `csat_`
  with `project`; no `requireRole`, as the wizard). Request = the wizard's report input as structured fields
  (`coverLetter` object, `usageTexts` map; AI texts come from `POST /api/source-reports/generate-content`
  first) + `{ title (1–100), tags?, correspondent?, documentType? }` (Paperless numeric ids, checked before
  generation). Response **`202`** `{ taskIds, parts: [{ fileName, sizeBytes }], invoiceCount,
  skippedDocuments, warnings }`: 202 because Paperless consumes the files asynchronously and nothing is
  created in Cornerstone. No PDF bytes, base64 or file URL, ever. Contract: API Contract ›
  `POST /api/source-reports/paperless-upload`.
- **Synchronous, bounded.** No job table. Every part is rendered before the first upload, so any failure up
  to then stores nothing; uploads run in part order and a failure answers `502` with
  `details.uploadedTaskIds` and `details.failedPart` (no rollback: consumption is asynchronous). Limits
  (constants, not settings): **25 MB** per attached document (counted while reading; a larger one is skipped
  as `footnoteFetchFailed`); **75 MB** of attachments in total → `413`, nothing stored; **one generation per
  process** → `429` with `Retry-After: 30`; timeouts **5 s** per metadata check, **15 s** per document
  fetch, **20 s** per part upload; and a **45 s budget** from the request's start to the last rendered part,
  after which the call answers `502 PAPERLESS_UNREACHABLE` (`details.stage: "prepare"`) with nothing stored.
  Reasoning: the memory peak of a render is a few times the attachment bytes (raw bytes, pdf-lib's parsed
  objects, the merged output), so 75 MB keeps it at a few hundred MB beside the app in one container; and
  the budget keeps the part of the call that cannot be retried safely (no idempotency: every call files new
  documents) inside the common 60 s reverse-proxy read timeout. Uploads are short (Paperless only queues
  them). A call with many parts on a slow Paperless can still exceed a proxy timeout; the server then
  finishes and files the report, and the docs say to check Paperless before repeating a call.
- **No history row and no system event**, as the wizard's Paperless upload; never marks invoices
  submitted. One `info` log line (parts, total bytes, skipped count, duration), never titles, names, ids or
  content.

### 14. Implementation order

1. OAuth server: migration 0051, metadata, DCR, authorize, token, revoke, cleanup, consent and
   Connected apps API, auth hook `csat_` path.
2. SPA: consent page (`oauthConsent`) and the Connected apps card on Settings › Account.
3. MCP endpoint, tool registry, catalog, exclusions, parity test.
4. Server-side report PDF (§13).

### 15. Owner decisions (2026-12-20)

| # | Question | Decision |
| --- | --- | --- |
| 1 | Client ID Metadata Documents | Left out; DCR only (§4) |
| 2 | `MCP_ENABLED` default | **On** (`true`); active only with a usable `EXTERNAL_URL` (§2). **Accepted risk:** the open registration endpoint is reachable on every instance with `EXTERNAL_URL` set; the §4 hardening (rate limit, 50 pending cap, unused-client expiry) stays |
| 3 | `EXTERNAL_URL` required | Yes (§2) |
| 4 | Personal `cst_` tokens at `/mcp` | Not accepted (§9) |
| 5 | Grant lifetime | **Indefinite**: no idle expiry and no maximum age. A grant ends only by Revoke, user deactivation or deletion, or reuse detection. Refresh tokens have no time limit (still rotated, single use, reuse deletes the grant); access tokens 1 h, codes 2 min. The 20-grants limit stays. **Accepted risk:** a leaked live refresh token works until revoked or until the real client refreshes |
| — | Consent on every authorization; `admin` scope risks | Confirmed as designed (§5, §8, threat table) |
| — | #2421 contract defaults (2026-12-20) | Confirmed: `redirect_uris` error split (§4); non-grantable `admin` dropped silently, no `OAUTH_SCOPE_NOT_GRANTABLE` (§5); `invalid_grant` for another client's code or refresh token (§5); inactive-MCP check order (§2); hardening: revoke rate limit, name sanitising, validation before consumption, code revoke no-op, body limits 16 KiB / 64 KiB |

## Threats for security review

| Threat | Design answer |
| --- | --- |
| Open DCR abuse (row flooding, resource use) | §4 rate limit, 50 pending cap, 24 h expiry, small accepted metadata, no stored URLs other than redirects. Endpoint open on every instance with `EXTERNAL_URL` (MCP on by default): owner-accepted |
| Consent phishing via client names | §7: name marked unverified, redirect target shown, consent on every authorization, never auto-submits, sanitised names |
| Redirect URI attacks (open redirect, code interception) | Exact match except the loopback port; invalid client or URI never redirects; PKCE S256 mandatory; `iss` in every response (mix-up) |
| Code or refresh token theft and replay | Hashed storage; 2-min single-use codes bound to client, PKCE and redirect; refresh rotation with reuse → grant deleted. Refresh tokens and grants have no time limit: owner-accepted; Connected apps shows last use for review |
| Crafted backup upload carrying a known refresh-token hash on an admin grant (the uploader knows the secret, so the grant would work after restore) | ADR-042 §5 step 8: an uploaded backup loses every OAuth token, grant and pending authorization request, and the count check refuses a file where any remains. Only local backups keep grants |
| Crafted `oauth_clients` rows (e.g. a `javascript:` redirect URI or an unsanitised name, inserted by editing the database or an uploaded backup) | **Client rows are trusted only when they came through DCR or a local (trusted) restore.** Uploads delete all clients (ADR-042 §5 step 8). Defence in depth: stored redirect URIs are classified again at `/oauth/authorize`, on the consent view and on the decision (§5), so a bad row yields `invalid_redirect_uri` or `404`, never a navigation |
| Access token replay against `/api/*` (audience) | §9 dispatch marker; `resource` checked at authorize and token time |
| Confused deputy (tokens passed through to other services) | `/mcp` accepts only our own `csat_` tokens; the server never forwards a client token to Paperless or the LLM |
| Scope escalation after a role change | Admin routes keep `requireRole`; demotion strips `admin` from grants (§6); `admin` offered only to admins |
| Agent reaching credential-management routes | Never list (§8) incl. own-account edit via `PATCH /api/users/:id`; consent routes session-only, so an agent cannot approve itself |
| CSRF on consent | JSON POST + `SameSite=Lax`; request bound to the first viewer; frame-busting via `SAMEORIGIN` |
| DNS rebinding / browser access to `/mcp` | Origin check; no CORS; Bearer only, cookies ignored |
| Spoofed dispatch marker | Carries no identity; needs a valid token too; random per boot; never logged |
| Mass agent actions with `admin` | Owner accepted: an admin agent can create users (with passwords) and create, delete and restore backups (ADR-041 §3 listed why these were session-only). Revoke is immediate; Connected apps shows last use |

## Alternatives considered

- **Authorization page rendered by the server** (HTML form posting to `/oauth/authorize`): a second UI
  stack, and the redirect after the POST runs into CSP `form-action 'self'`, which would need relaxing to
  arbitrary loopback and https targets.
- **JWT access tokens:** see §6.
- **Trusted internal identity for the inject:** see §9.
- **Accepting personal API tokens (`cst_`) at `/mcp`:** convenient for header-configured clients, but it
  mixes two credential models on one resource, bypasses consent and scopes, and breaks the audience rule.
  Left out; a header-based client can still use OAuth.
- **CIMD now:** see §4.
- **Hand-picked tool names:** readable, but drift-prone across 200+ routes; the derived scheme is
  mechanical and collision-checked.

## Consequences

- Any MCP client that supports DCR and PKCE connects without manual client setup; sbx works with
  `sbx mcp add cornerstone --url https://cornerstone.example.com/mcp`.
- 207 tools at #2423 (206 token-allowed routes minus 7 file routes, plus 7 admin routes and
  `GET /api/config`) and 30 exclusions, over 237 routes (208 tools over 238 routes with #2426); a new `/api` route fails the parity test until it
  has a catalog entry or an exclusion, and until then is neither a tool nor reachable with an OAuth token.
- MCP is on by default and becomes active as soon as `EXTERNAL_URL` is set (§2), which exposes the open
  registration endpoint on every such instance. Owner-accepted (§15).
- A lost refresh response forces a new consent (no grace window).
- A connected app keeps working until it is revoked; a stolen live refresh token stays usable until the
  user revokes the grant or the legitimate client refreshes (which makes the thief's next use a reuse and
  deletes the grant). Owner-accepted (§15).
- An OAuth token cannot be used with `curl` against `/api/*`; scripts keep using personal API tokens.
- New wiki surfaces: [API Contract › MCP and OAuth](API-Contract#mcp-and-oauth-adr-043),
  [Schema › OAuth](Schema#oauth-adr-043), [Architecture › MCP server and OAuth](Architecture#mcp-server-and-oauth).

## Deviation Log

| Date | Section | What changed | Why |
| --- | --- | --- | --- |
| 2026-12-20 | Context, §8, §11, Consequences | #2423 implementation spec (decision, not drift): schema-less definition; body-level keywords dropped on flatten; per-parameter string default for path params; `requiredRoles` from `requireRole()`; static-catalog policy check with registry ⊆ policy; fail closed in every environment with problem codes; all four hints; `body` wrapper rule; unknown arguments rejected; summary rules; seams `splitToolArguments` / `isToolVisible`; counts 237 routes, 207 tools, 30 exclusions | §11 left these open or ambiguous; #2421 added 4 routes after the design count of 233 |
| 2026-12-20 | §11 (argument split) | #2423 dev-team-lead review: a path argument of `.` or `..` would be normalised into a different endpoint | `splitToolArguments` refuses it with `bad-path-param` |
| 2026-12-20 | §2 (Seam), §5 | #2422 added the route id `oauthConsent` (decision, not drift). | The seam is closed: the server builds `/connect?request=…` and `/connect?error=…` with `routeUrl('oauthConsent', …)`; bullet renamed "Consent URL". |
| 2026-12-20 | Status, §1, §9, §10, §11 | #2424 implementation spec and probe of `@modelcontextprotocol/server` 2.6.0 (decision, not drift): the §10 bridge config answers 2025-era requests as SSE; the check order left 405/415/413/400 unplaced; the member case (`FORBIDDEN` tool error) is unreachable because hidden tools are `-32602`; 2024 revisions, batches, request logs of dispatched injects, empty 2xx bodies, non-object bodies on 2025-era and the response size were unstated | §1: client package (e2e dev), verified footprint, hand-wired bridge. §10: rewritten — 405 body, check order with auth before body parsing, bridge with `legacy: 'reject'` + per-request JSON transport, `maxSubscriptions: 0`/`keepAliveMs: 0`, revisions incl. 2024, extra SDK statuses, batches accepted with reasoning, `-32602` for every invisible tool except the admin step-up, request-log suppression for marker-matched injects, no response cap with reasoning. §9: `/mcp` auth is an `onRequest` hook; `error="invalid_token"` and the failure count only for `Bearer <non-empty value>`. §11: `structuredContent` rule, `{ status: <actual> }`, argument-error shape (names only), cursor format |
| 2026-12-20 | §10 (Logging/audit) | #2424 as built: the error handler logs only `err` (plus the request id binding), so no error line carries a URL at all; the earlier amendment said error lines of dispatched requests log the route pattern. | Correction to the earlier §10 amendment of this date: error lines carry only `err` and the request id, never `request.url` or the body. The safety goal is unchanged. |
| 2026-12-20 | §10 (Bridge, Batches) | PR #2430 review: the Bridge bullet said the web `Request` carries "method, headers without `cookie`"; the code (`mcpBridge.ts` `isForwardedHeader`, `toWebRequest`) forwards only `content-type`, `accept` and `mcp-*` and always uses `POST`. | Bridge bullet states the header allow-list (never `authorization`, `host`, `cookie` or the dispatch marker) and the fixed method; Batches names the SDK constant that enforces 100. |
| 2026-12-20 | §11 (counts), §13, Consequences | #2426 implementation spec (decision, not drift). §13 was an outline: it called the document definition plain JSON (it carries header/footer functions), read fonts at startup, named only pdfmake and pdf-lib, stated no limits, no partial-upload rule and a 2-field response | §13 rewritten: shared subpath `@cornerstone/shared/reportPdf` with injected engine, fetcher and translator (orchestrations included); definition built in-process; required URL/local access policies; fonts resolved lazily; `i18next` 27.2.16 as a server dependency with the client locale files copied at build; pdfmake 0.3.16 / pdf-lib 1.17.1 / `@types/pdfmake` 0.3.6, single-version CI check, `unpdf` 3.1.0 root dev; parity test incl. font-byte equality; 202 response with `invoiceCount`, `skippedDocuments`, `warnings`; limits 25 MB / 75 MB / one at a time / 5-15-20 s / 45 s pre-upload budget; 502 with `uploadedTaskIds`/`failedPart`. Counts 238 routes = 208 tools + 30 exclusions |
| 2026-12-20 | Status, §13 | #2426 shipped (as built). | Status line and a Shipped paragraph with the server modules; the 45 s budget is counted from the one-at-a-time guard, not from the request's arrival (the steps before it are auth, schema and a config check). |
