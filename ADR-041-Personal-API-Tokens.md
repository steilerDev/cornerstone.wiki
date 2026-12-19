# ADR-041: Personal API Tokens

## Status

Accepted (implemented: #2394)

Extends [ADR-010](ADR-010-Authentication-Architecture), which knew only the session cookie.

**Amended by [ADR-043](ADR-043-MCP-Server-And-OAuth-Authorization-Server)** (MCP server with OAuth, proposed): a `Bearer csat_…` value is an OAuth access token and is no longer ignored by rule 3 of §2; the §3 policy doubles as the OAuth `project` scope; CORS is sent on the OAuth metadata documents only (§6); "OAuth is out of scope" below is superseded. See ADR-043 §12.

## Context

An agent or script can call `/api/*` only with a browser session, which needs a password or an OIDC sign-in. The DAV token is no alternative: it is limited to `/dav/*`, one per user, stored in plain text (an Apple profile must be able to show it again) and has no expiry. The owner wants a user to create a token that lets an agent act as that user.

Scope: own tokens only, the user's full current role, optional "No expiry". Scoped or read-only tokens and OAuth are out of scope.

## Decision

### 1. Token format and storage

- Secret: `cst_` + `randomBytes(32).toString('hex')`, 68 characters, 256 bits. Pattern `^cst_[0-9a-f]{64}$`. The prefix makes a leaked token recognisable to people and secret scanners.
- Stored in a new table `api_tokens` (migration 0050, [Schema](Schema#api_tokens)) as the hex **SHA-256 of the whole secret**, plus the last 4 characters as `token_hint`. The hint leaves 240 unknown bits.
- **Why a fast hash is enough.** A slow, salted hash protects secrets that people choose, because those can be guessed. A uniformly random 256-bit secret cannot be enumerated at any hash speed, so scrypt would add no protection. It would cost about 128 MiB per API call (ADR-010), and a per-row salt would rule out the indexed lookup.
- **Why no constant-time comparison.** The lookup is an equality match on the unique index of `token_hash`. Its timing can only reveal something about the hash of the submitted value. An attacker cannot choose a secret that steers that hash, so nothing about a stored secret leaks.
- No pepper: the app has no secret store separate from its data.

### 2. Where the Bearer check sits

The check is in the existing global `preValidation` hook (`server/src/plugins/auth.ts`), for matched `/api/*` routes only:

1. **Public route** (`PUBLIC_ROUTES`): the `Authorization` header is ignored; only the cookie is read, as today. A token therefore never makes `GET /api/auth/me` report a user, and never creates or ends a session.
2. **`Authorization: Bearer cst_…`** (scheme case-insensitive): the token is the request's only credential. The cookie is **not** read, also when the token is invalid. A valid token passes to the route policy (§3).
3. **Anything else** (no header, `Basic`, a Bearer value without the `cst_` prefix): the header is ignored and the session cookie decides.

Rule 3 exists because a forward-auth proxy may add its own Bearer or Basic value to every browser request. Rejecting those would lock out signed-in users. A foreign value without a session still gets `401`.

Validation is one indexed join of `api_tokens` and `users`: hash matches, not expired (`expires_at IS NULL OR expires_at > now`), `users.deactivated_at IS NULL`. The live user row goes into `request.user`, so role changes and deactivation apply to the next request, and every record shows the user as its actor.

`request.authMethod` (`'session' | 'api_token' | null`) tells the two apart. Route handlers do not need it.

### 3. Session-only routes: deny by default

`server/src/plugins/apiTokenPolicy.ts` holds the complete list of what a token may call. The auth hook checks it, so no route opts out or in on its own. A route that is not listed answers `403 SESSION_REQUIRED` to a token.

- **Allowed families** (first path segment after `/api/`): `areas`, `attention`, `budget`, `budget-categories`, `budget-lines`, `budget-sources`, `delete-impact`, `diary-entries`, `document-links`, `history`, `home`, `household-item-categories`, `household-items`, `invoices`, `milestones`, `orientations`, `paperless`, `photos`, `schedule`, `search`, `settings`, `source-reports`, `subsidy-programs`, `timeline`, `trades`, `undo`, `vendors`, `work-items`.
- **Allowed single routes**: `GET /api/users`, `GET /api/users/me`, `GET`/`PATCH /api/users/me/preferences`, `DELETE /api/users/me/preferences/:key`, `GET /api/backups`, `GET /api/backups/scheduler-status`.
- The match uses the route pattern (`routeOptions.url`, trailing slash removed) and the method; `HEAD` counts as `GET`.

Session-only as a result:

| Routes | Why |
| --- | --- |
| `/api/users/me/api-tokens` (all) | A leaked token must not create, list or revoke tokens |
| `POST /api/users/me/password`, `PATCH /api/users/me` | Account and credentials |
| `/api/users/me/dav/*` (all) | `profile` contains the DAV token; the others manage it |
| `POST /api/users`, `PATCH`/`DELETE /api/users/:id`, `POST /api/users/:id/unlock` | An admin token could create a second admin with a known password, or change an email and take the account over through OIDC linking. Either would outlive the revoked token |
| `GET /api/backups/:filename/download`, `POST /api/backups/upload` (#2405) | A backup contains all data and credentials; an uploaded one can be restored |
| `POST /api/backups`, `DELETE /api/backups/:filename`, `POST /api/backups/:filename/restore` | Backups are the way back from a misbehaving agent. Creating is included because `BACKUP_RETENTION` deletes the oldest archives, so repeated creation can push out every good one |

Login, logout, setup and the OIDC routes are public routes: they ignore the token (§2, rule 1).

A test goes through all registered `/api/*` routes and compares them with an explicit list of allowed, session-only and public routes, so a new route family needs a decision.

### 4. Failures and rate limiting

- Unknown, malformed, revoked and expired tokens, and tokens of deactivated users, all get the same `401 UNAUTHORIZED` "Authentication required" as a request with no credential.
- Failed `cst_` attempts are counted per client with the login limits (`AUTH_RATE_LIMIT_MAX` / `AUTH_RATE_LIMIT_WINDOW`, same `normalizeIP` key, separate counter). Above the limit a failed attempt gets `429 RATE_LIMIT_EXCEEDED` with `Retry-After`.
- **The token is checked first, and only failures count.** A valid token is never blocked by someone else's failures. Behind one NAT or proxy, one agent with a revoked token would otherwise stop all others. Guessing 256 bits is not a threat that blocking would have to stop; the limit exists to slow a broken client down.
- Per-route limits apply to token requests as to session requests.

### 5. `last_used_at`

Written after a successful validation, only when the stored value is `NULL` or at least 5 minutes old. The read value decides, so most requests issue no write. A failing write is logged and never fails the request.

### 6. Interactions

- **DAV**: separate credentials. `/dav/*` accepts only the DAV token through Basic; `/api/*` accepts only API tokens through Bearer. Both lookups refuse deactivated users, so deactivation cuts off all of a user's credentials.
- **CSRF**: the session cookie is `SameSite=Lax`. A browser never adds a Bearer token by itself, so token requests have no CSRF exposure. No CORS headers are sent, so a page on another origin cannot send the header. Enabling CORS later needs a review of this ADR.
- **Undo tokens**: bound to the user id, not to the credential. A user can undo in the browser what their agent did, and the reverse. Both are the same person with the same rights.
- **Logs**: Fastify's request serializer logs no headers. Code must never log `request.headers`, the secret or its hash.
- **Password change and OIDC**: neither revokes tokens. Disabling a person at the identity provider does not either; an admin deactivates the account in Cornerstone.
- **Restore**: a restore of a local backup brings back the API and DAV tokens of the archive, as it does for passwords. Sessions are not part of a backup, and an uploaded backup loses its tokens ([ADR-042](ADR-042-Backup-Download-And-Upload) §6). A token revoked after the backup works again, so tokens must be reviewed after a restore. Purging them was rejected: it would stop every agent in a normal recovery.

### 7. Limits and administration

At most 20 tokens per user, expired ones included; revoking deletes the row. Admins neither see nor revoke other users' tokens; they deactivate the user. There is no reactivation endpoint today. If one is added, unexpired tokens work again because validity is read live.

## Alternatives considered

- **Reuse `users.dav_token`**: plain text, one per user, no expiry, and a calendar client's password would open the whole API.
- **JWT**: cannot be revoked without a server-side lookup, and needs a signing key to manage.
- **A `sessionOnly` flag per route**: a forgotten flag fails open.
- **Bearer and cookie as fallback for each other**: a request with a revoked token would silently run as the session user.

## Consequences

- An agent works without OIDC, and is revocable on its own.
- A leaked token gives the user's data access, including deletes, until it is revoked or expires. "No expiry" is the user's choice.
- Someone with a hijacked session can create a lasting token. The list shows it; there is no re-authentication step.
- A reverse proxy that enforces its own sign-in in front of Cornerstone, or that uses the `Authorization` header itself, must let `/api/*` through for agents.
- A new route family answers tokens with 403 until it is added to the policy.
