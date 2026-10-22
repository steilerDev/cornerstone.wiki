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

`GET /api/health` is a liveness check only: it touches neither the database nor password hashing.

### Readiness Check

```
GET /api/health/ready
```

**Auth required**: No

**Response** (200 OK):

```json
{
  "status": "ready",
  "timestamp": "2026-02-07T12:00:00.000Z"
}
```

**Error responses:**

| HTTP Status | Error Code            | When                                                                                          |
| ----------- | --------------------- | --------------------------------------------------------------------------------------------- |
| 429         | `RATE_LIMIT_EXCEEDED` | The first (uncached) self-check found the password-hashing queue full; the next probe retries |
| 500         | `INTERNAL_ERROR`      | The database query or the password-hashing self-check fails                                   |

**Behavior:**

- Every call runs `SELECT 1` against the database.
- The password-hashing self-check (hash a fixed string with the current scrypt parameters, then verify
  it) runs **once per process**, on the first call, and only a success is cached. A failure clears the
  cache, so the next call retries it. Concurrent first calls share one self-check. One hash costs about
  128 MiB (ADR-010, Amendments), which is why it is not repeated on every probe.
- The Docker image's `HEALTHCHECK` calls this endpoint every 30 seconds (`Dockerfile`). The sample
  `docker-compose.yml` healthcheck calls `GET /api/health` instead.

---

### Application Configuration

```
GET /api/config
```

**Auth required**: No

Returns deployment-level configuration that the client needs for rendering. This endpoint is public because the client needs configuration (e.g., display currency) before authentication.

**Response** (200 OK):

```json
{
  "currency": "EUR",
  "vatRate": 0.19,
  "autoItemizeEnabled": false,
  "llmEnabled": false
}
```

| Field                | Type    | Description                                                                                                               |
| -------------------- | ------- | ------------------------------------------------------------------------------------------------------------------------- |
| `currency`           | string  | ISO 4217 currency code configured via the `CURRENCY` environment variable.                                                |
| `vatRate`            | number  | VAT/sales-tax rate as a fraction (e.g. `0.19` = 19%) configured via the `VAT_RATE` environment variable. Default: `0.19`. |
| `autoItemizeEnabled` | boolean | `true` when `LLM_BASE_URL`, `LLM_API_KEY`, and `LLM_MODEL` are all set. Controls visibility of the auto-itemize UI.       |
| `llmEnabled`         | boolean | Same condition as `autoItemizeEnabled`, under a name that is not auto-itemize-specific. Story #1901.                      |

> **Which flag to use.** `llmEnabled` and `autoItemizeEnabled` are always equal — both mean "`LLM_BASE_URL`, `LLM_API_KEY`, and `LLM_MODEL` are all set". `llmEnabled` is the preferred field for any new LLM-backed feature; `autoItemizeEnabled` is retained only for the existing auto-itemize UI and should be treated as deprecated. New code must not introduce a third alias — if the two ever need to diverge (per-feature LLM toggles), that is a contract change requiring an ADR, not a new boolean.

**Environment variables:**

| Variable                 | Default | Description                                                                                                              |
| ------------------------ | ------- | ------------------------------------------------------------------------------------------------------------------------ |
| `CURRENCY`               | `EUR`   | ISO 4217 currency code for display formatting (e.g., `EUR`, `USD`, `CHF`).                                               |
| `VAT_RATE`               | `0.19`  | VAT/sales-tax rate as a fraction for budget-line gross-up math (e.g., `0.19`, `0.20`).                                   |
| `LLM_BASE_URL`           | —       | Base URL of an OpenAI-compatible LLM API (e.g., `https://api.openai.com/v1`). Required to enable auto-itemize.           |
| `LLM_API_KEY`            | —       | Bearer token for the LLM provider. Required to enable auto-itemize.                                                      |
| `LLM_MODEL`              | —       | Model identifier (e.g., `gpt-4o`, `claude-haiku-4-5`, `gemini-2.5-flash`). Required to enable auto-itemize.              |
| `LLM_REQUEST_TIMEOUT_MS` | `30000` | LLM request timeout in milliseconds.                                                                                     |
| `LLM_MAX_TOKENS`         | `16384` | Maximum output tokens per LLM call. Increase if extraction returns `LLM_INVALID_RESPONSE` with `finishReason: "length"`. |
| `LLM_PROVIDER`           | (auto)  | Provider hint: `openai`, `anthropic`, `gemini`, `ollama`, or `generic`. Auto-detected from `LLM_BASE_URL` when unset.    |

**Notes:**

- This endpoint always returns 200. It cannot fail.
- The currency value is set at deployment time and applies to all users in the instance.
- The client fetches this once at startup and uses the value for all `Intl.NumberFormat` currency formatting.
- `autoItemizeEnabled` is `false` by default. All three LLM env vars (`LLM_BASE_URL`, `LLM_API_KEY`, `LLM_MODEL`) must be set to enable auto-itemize. The LLM API key is never returned to the client; only the boolean flag is surfaced.
- See ADR-031 for the full LLM integration design and security posture.

---

## EPIC-01: Authentication & User Management

### Authentication Flow Overview

Cornerstone supports two authentication methods:

1. **Local authentication** -- Email/password login for the initial admin account (setup flow) and as a fallback
2. **OIDC authentication** -- OpenID Connect sign-in for **existing** accounts. By default OIDC never creates accounts (opt-in just-in-time provisioning of `member` accounts via `OIDC_JIT_PROVISIONING`, default `false`; see ADR-035's #2142 amendment): a first OIDC login links the provider identity to the existing account whose email matches the provider's verified email claim (see `GET /api/auth/oidc/callback` and [ADR-035](ADR-035-OIDC-Account-Linking))

All authenticated API requests use a server-side session. The session token is delivered as an HttpOnly cookie (`cornerstone_session`). There are no bearer tokens or API keys.

### Session Cookie

| Property | Value                                                                            |
| -------- | -------------------------------------------------------------------------------- |
| Name     | `cornerstone_session`                                                            |
| HttpOnly | `true`                                                                           |
| SameSite | `Strict`                                                                         |
| Secure   | Configurable via `SECURE_COOKIES` env var (default: `true`)                      |
| Path     | `/`                                                                              |
| Max-Age  | Configurable via `SESSION_DURATION` env var (default: `604800` seconds = 7 days) |

The cookie is set on successful login (local or OIDC) and cleared on logout.

### Environment Variables (Auth)

| Variable                 | Default      | Description                                                                           |
| ------------------------ | ------------ | ------------------------------------------------------------------------------------- |
| `SESSION_DURATION`       | `604800`     | Session lifetime in seconds (default: 7 days)                                         |
| `SECURE_COOKIES`         | `true`       | Set `Secure` flag on cookies; set to `false` for local dev without TLS                |
| `TRUST_PROXY`            | `false`      | Trust `X-Forwarded-*` headers from a reverse proxy                                    |
| `AUTH_RATE_LIMIT_MAX`    | `20`         | Login endpoint rate limit: max requests per IP per window (positive integer)          |
| `AUTH_RATE_LIMIT_WINDOW` | `15 minutes` | Login endpoint rate limit: time window (`ms`-library format, e.g. `15 minutes`, `1h`) |
| `OIDC_ISSUER`            | (none)       | OIDC provider issuer URL (e.g., `https://auth.example.com/realms/main`)               |
| `OIDC_CLIENT_ID`         | (none)       | OIDC client ID                                                                        |
| `OIDC_CLIENT_SECRET`     | (none)       | OIDC client secret                                                                    |
| `OIDC_JIT_PROVISIONING`  | `false`      | Opt-in: create a `member` account when an OIDC sign-in matches no account             |
| `EXTERNAL_URL`           | (none)       | Public base URL (e.g., `https://cornerstone.example.com`); OIDC callback origin       |

OIDC is enabled when the **three** variables `OIDC_ISSUER`, `OIDC_CLIENT_ID`, and
`OIDC_CLIENT_SECRET` are set (`server/src/plugins/config.ts`, `oidcEnabled`). If any of the three is
missing, `GET /api/auth/oidc/login` returns `404 OIDC_NOT_CONFIGURED`,
`GET /api/auth/oidc/callback` redirects to `/login?error=oidc_not_configured`, and `POST /api/users`
with `authProvider: "oidc"` (an SSO-only account) returns `400 OIDC_NOT_CONFIGURED`.

`OIDC_JIT_PROVISIONING` does not take part in enabling OIDC and has no effect while OIDC is disabled.
It accepts `true` or `false` (case-insensitive); any other value fails startup. With `true`, an OIDC
sign-in that resolves to no account creates a `member` account (see the callback's Behavior, step 8).
**Enable it only with a provider that restricts who can sign in**: there is no domain or email
allow-list, so with an open provider such as consumer Google anyone who finds the login URL can
register.

**The callback URL is not configured through a dedicated environment variable** — there is no
`OIDC_REDIRECT_URI`, and the server never reads one. The redirect URI sent to the provider is derived
per request as `<EXTERNAL_URL>/api/auth/oidc/callback`, falling back to the incoming request's own
origin (`request.protocol` + `request.host`) when `EXTERNAL_URL` is unset. Behind a reverse proxy,
set `EXTERNAL_URL`: **both halves of the fallback are gated on `TRUST_PROXY`** — `request.protocol`
reads `X-Forwarded-Proto` and `request.host` reads `X-Forwarded-Host` only when `TRUST_PROXY=true`,
so with it unset the fallback yields the container's own internal scheme and host, not the public
one. A correct scheme is therefore not sufficient to make the fallback safe. The redirect URI
registered with the OIDC provider must match the derived value exactly.

### Rate Limiting (Auth)

`POST /api/auth/login` is rate limited per client identity (see **Rate-Limit Key** below), configured
via `AUTH_RATE_LIMIT_MAX` and `AUTH_RATE_LIMIT_WINDOW`. Exceeding the limit returns `429` with the
standard error shape and code `RATE_LIMIT_EXCEEDED`, alongside the standard `x-ratelimit-limit`,
`x-ratelimit-remaining`, `x-ratelimit-reset`, and `retry-after` response headers. Behind a reverse
proxy, `TRUST_PROXY=true` is required for the limit to be keyed on the real client address rather
than the proxy's.

#### Password-Hashing Queue

Separately from the login rate limit, every request that runs scrypt (ADR-010) goes through one
in-process queue. That covers `POST /api/auth/setup`, `POST /api/auth/login` (including the dummy
verification for unknown or password-less accounts), `POST /api/users/me/password`, `POST /api/users`
for a local account, and the first `GET /api/health/ready`. At most two derivations run at once.
When 50 callers are already waiting, a further request is rejected immediately with `429
RATE_LIMIT_EXCEEDED` and the message `Too many requests. Please try again shortly.`.

- The body is the same for every account, so it reveals nothing about which accounts exist.
- No rate-limit headers are sent, because this is a capacity limit, not a per-client quota.
- On login, a wrong password is recorded against the account **before** the extra dummy verification
  for legacy hashes runs, so a full queue cannot be used to skip the lockout counter.
- The best-effort rehash after a successful login swallows this error like any other, and the login
  still succeeds.

#### Rate-Limit Key

The key is **not** the raw client IP. It is `request.ip` passed through
`@fastify/rate-limit`'s `normalizeIP`:

| Client address form                     | Key                                                                 |
| --------------------------------------- | ------------------------------------------------------------------- |
| IPv4 (`203.0.113.7`)                    | the address itself, lowercased — one bucket per address             |
| IPv4-mapped IPv6 (`::ffff:203.0.113.7`) | unwrapped to the dotted IPv4 form (`203.0.113.7`)                   |
| Any other IPv6 (`2001:db8:abcd:12::1`)  | the **/64 network prefix** in canonical form (`2001:db8:abcd:12::`) |

The /64 truncation means every address within a client's IPv6 prefix shares a single bucket. This is
required, not incidental: residential and hosting IPv6 allocations hand out a /64 (or larger) to a
single subscriber, so a per-address key lets an attacker rotate through 2^64 addresses and defeat the
limit entirely. A `keyGenerator` returning `request.ip` verbatim reintroduces exactly that bypass —
this was **CVE-2026-15144** (issue #1995).

**The invariant: the rate-limit key must always be `normalizeIP`-normalized, at the same subnet width
the plugin is configured with.** `rateLimitPlugin` satisfies this with an explicit, exported key
generator rather than the library's default:

```ts
const IPV6_SUBNET = 64;

export function rateLimitKeyGenerator(request: Pick<FastifyRequest, 'ip'>): string {
  return normalizeIP(request.ip ?? 'unknown', IPV6_SUBNET);
}
```

The same `IPV6_SUBNET` constant is passed to `normalizeIP` and to the plugin's own `ipv6Subnet`
option, so the two cannot drift. Two hazards make this explicit generator necessary rather than
merely equivalent to the library default:

- **`request.ip` is typed `string` but is genuinely `null`** when the socket carries no address
  metadata. `normalizeIP` dereferences its argument (`ip.toLowerCase()`), so a generator that
  forwards `request.ip` unguarded throws and turns every rate-limited endpoint into a `500`. The
  `?? 'unknown'` fallback puts such requests in one shared bucket instead.
- **`@fastify/rate-limit` gates its own normalization on generator _identity_.** It applies
  `normalizeIP` only when `keyGenerator` is the exact `defaultKeyGenerator` reference; every other
  generator is invoked as `keyGenerator(req)` with no subnet argument and no normalization wrapper.
  So _any_ custom generator — including one that just wraps the default — silently loses the /64
  truncation unless it calls `normalizeIP` itself. That gate is what made CVE-2026-15144 possible.

Invariants any change to `rateLimitKeyGenerator` MUST preserve:

- **Call `normalizeIP` on every return path.** Returning `request.ip` verbatim, or falling through to
  a raw address on a guard/error path, is exactly CVE-2026-15144.
- **Pass the subnet width explicitly, from the same constant given to `ipv6Subnet`.** Relying on
  `normalizeIP`'s own parameter default makes the `ipv6Subnet` option silently ineffective and lets
  the two values drift apart.
- **Keep the null guard.** `request.ip`'s `string` type is a lie at runtime; removing the fallback
  reintroduces the `500`.
- **Never parse `X-Forwarded-For` / `X-Real-IP` by hand.** Redundant — `TRUST_PROXY` already makes
  `request.ip` reflect those headers — and such code typically bypasses `normalizeIP` on the fallback
  path, reintroducing the bypass for proxied requests only, which is harder to spot.

`POST /api/auth/setup` has a separate, fixed limit of 5 requests per 15 minutes (not configurable).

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
    "oidcLinked": false,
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

| Field         | Type   | Validation                       |
| ------------- | ------ | -------------------------------- |
| `email`       | string | Required. Valid email format.    |
| `displayName` | string | Required. 1-100 characters.      |
| `password`    | string | Required. Minimum 12 characters. |

**Response** (201 Created):

```json
{
  "user": {
    "id": "550e8400-e29b-41d4-a716-446655440000",
    "email": "admin@example.com",
    "displayName": "Admin User",
    "role": "admin",
    "authProvider": "local",
    "oidcLinked": false,
    "createdAt": "2026-02-08T10:00:00.000Z"
  }
}
```

The response also sets the `cornerstone_session` cookie (the admin is logged in immediately after setup).

**Error responses:**

| HTTP Status | Error Code            | When                                                                                                                    |
| ----------- | --------------------- | ----------------------------------------------------------------------------------------------------------------------- |
| 400         | `VALIDATION_ERROR`    | Invalid email, password too short, or missing fields                                                                    |
| 403         | `SETUP_COMPLETE`      | At least one user already exists                                                                                        |
| 429         | `RATE_LIMIT_EXCEEDED` | The password-hashing queue is full (see [Password-Hashing Queue](#password-hashing-queue)); same body for every account |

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

| Field      | Type   | Validation |
| ---------- | ------ | ---------- |
| `email`    | string | Required.  |
| `password` | string | Required.  |

**Response** (200 OK):

```json
{
  "user": {
    "id": "550e8400-e29b-41d4-a716-446655440000",
    "email": "admin@example.com",
    "displayName": "Admin User",
    "role": "admin",
    "authProvider": "local",
    "oidcLinked": false,
    "createdAt": "2026-02-08T10:00:00.000Z"
  }
}
```

The response also sets the `cornerstone_session` cookie.

**Error responses:**

| HTTP Status | Error Code            | When                                                                                                                                                                                                           |
| ----------- | --------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 400         | `VALIDATION_ERROR`    | Missing email or password                                                                                                                                                                                      |
| 401         | `INVALID_CREDENTIALS` | Wrong email/password, or the account has no password, deactivated or not (no information leakage about which)                                                                                                  |
| 401         | `ACCOUNT_DEACTIVATED` | Account **with a password** has been deactivated                                                                                                                                                               |
| 423         | `ACCOUNT_LOCKED`      | Too many failed attempts; `details.lockedUntil` carries the unlock timestamp                                                                                                                                   |
| 429         | `RATE_LIMIT_EXCEEDED` | The login rate limit is exceeded (see [Rate Limiting (Auth)](#rate-limiting-auth)), or the password-hashing queue is full (see [Password-Hashing Queue](#password-hashing-queue)); same body for every account |

**Security notes:**

- The `INVALID_CREDENTIALS` error uses a generic message ("Invalid email or password") that does not reveal whether the email exists or the password was wrong.
- Deactivated accounts **that have a password** receive `ACCOUNT_DEACTIVATED` to distinguish from invalid credentials (the user should contact an admin).
- Accounts without a `password_hash` (`authProvider: "oidc"`: OIDC just-in-time provisioned, or admin-created SSO-only via `POST /api/users`) attempting local login receive `INVALID_CREDENTIALS`, **including when they are deactivated**. The no-password branch runs a dummy scrypt verify and returns before the deactivated and lockout checks, so the response (status, code, message and timing) is the same as for an unknown email and does not reveal that the address has an account.
- Unknown emails and accounts without a password are checked against a dummy scrypt hash made once per process with the current parameters, so their timing matches a real verification after the first such request.
- After a successful login, a password hash stored with the legacy scrypt parameters is rehashed with the current ones and saved (best-effort: a failure is logged and the login still succeeds). The response is unaffected. See ADR-010, Amendments.
- Local accounts that have been **linked** to OIDC (`oidcLinked: true`) keep their password and can still sign in here. Linking never changes an account's `id`, `role`, `authProvider`, or `password_hash`.

---

#### `POST /api/auth/logout`

Destroys the current session and clears the session cookie.

**Auth required**: Yes

**Request body**: None

**Response** (204 No Content): Empty body. The `cornerstone_session` cookie is cleared.

**Error responses:**

| HTTP Status | Error Code     | When             |
| ----------- | -------------- | ---------------- |
| 401         | `UNAUTHORIZED` | No valid session |

---

#### `GET /api/auth/oidc/login`

Initiates the OIDC Authorization Code flow by redirecting the user to the OIDC provider.

**Auth required**: No

**Query parameters:**

| Parameter  | Type   | Description                                                                                                            |
| ---------- | ------ | ---------------------------------------------------------------------------------------------------------------------- |
| `redirect` | string | Optional. In-app URL (pathname, search and hash) to land on after a successful sign-in. Default: `/` (the Home path) |

`redirect` is accepted only when `safeAppPath` (`@cornerstone/shared`, `shared/src/routes/safePath.ts`)
returns it unchanged. The value must be a string of 1 to 2048 characters (`MAX_APP_PATH_LENGTH`) that
starts with `/`, does not start with `//`, and contains no `\`, no `://` and no ASCII control
character (U+0000 to U+001F, U+007F). Browsers read `\` as `/` and strip tab and newline inside URLs,
so `/\evil.example` or `/<tab>/evil.example` would otherwise become the off-site `//evil.example`. The
rule validates and never rewrites: there is no decoding or normalization. An absent or rejected value
falls back to the Home path, `/`. The client's sign-in page (`/login?next=`) sends its `next` value
here, so the SSO sign-in lands on the deep link that the signed-out user asked for.

**Response** (302 Found): Redirects to the OIDC provider's authorization endpoint with:

- `response_type=code`
- `client_id` from config
- `redirect_uri` from config
- `scope=openid email profile`
- `state` = cryptographically random value (stored server-side temporarily for CSRF protection)

**Error responses:**

| HTTP Status | Error Code            | When                                   |
| ----------- | --------------------- | -------------------------------------- |
| 404         | `OIDC_NOT_CONFIGURED` | OIDC environment variables are not set |

---

#### `GET /api/auth/oidc/callback`

Handles the OIDC provider's redirect after the user authenticates.

**Auth required**: No

**Query parameters** (set by the OIDC provider):

| Parameter           | Type   | Description                                          |
| ------------------- | ------ | ---------------------------------------------------- |
| `code`              | string | Authorization code from the provider                 |
| `state`             | string | CSRF state parameter to validate                     |
| `error`             | string | Error code from the provider (if auth failed)        |
| `error_description` | string | Error description from the provider (if auth failed) |

**Response** (302 Found): On success, redirects to the app (the `redirect` value validated by `GET /api/auth/oidc/login` and stored with the state, or `/`). The `cornerstone_session` cookie is set.

**Behavior:**

1. Validates the `state` parameter against the stored value
2. Exchanges the `code` for tokens using the OIDC token endpoint. The `redirect_uri` sent in this
   exchange is derived by the **same expression** as the login leg (`<EXTERNAL_URL>` or the request
   origin, + `/api/auth/oidc/callback`, keeping the callback's query string) — see
   [Environment Variables (Auth)](#environment-variables-auth)
3. Extracts `sub`, `email`, `email_verified`, `name` and `preferred_username` from the ID token (only
   a boolean `true` counts as verified; an absent claim is unverified). The two name claims are used
   only by step 8 (provisioning)
4. **Subject match.** Looks up the user by `oidc_subject = sub` (any `auth_provider`). If found, that
   account signs in — neither an email claim nor `email_verified` is required on this path (the
   subject is already bound)
5. **Email present.** No subject match: an empty or missing email claim redirects with
   `missing_email` (error code `OIDC_MISSING_EMAIL`)
6. **Verified-email gate.** If `email_verified !== true`, redirects with
   `oidc_email_unverified`. This check runs **before any email lookup**, so an unverified token can
   never probe which emails have accounts
7. **Email match.** Looks up the account by email, **case-insensitively**. An exact (case-sensitive)
   match is preferred. If there is no exact match and more than one account matches case-insensitively,
   the result is ambiguous and treated as no match. A match continues at step 9; no match continues at
   step 8
8. **No match: reject or provision.** With `OIDC_JIT_PROVISIONING` unset or `false` (the default),
   redirects with `oidc_no_matching_account`: OIDC does not create the account, which only initial
   setup (`POST /api/auth/setup`) or an admin (`POST /api/users`) can do. With the flag `true`, the
   callback creates the account (outcome `provisioned`), except that it still redirects with
   `oidc_no_matching_account` when the email was **ambiguous** in step 7 (fail closed) or the `users`
   table is **empty** (initial setup has not run; provisioning a member first would permanently block
   `POST /api/auth/setup`). The new account has `role = 'member'` (never `admin`),
   `authProvider = 'oidc'`, `oidc_subject = sub`, the claim's `email`, and no password. `displayName`
   is the first non-empty of `name`, `preferred_username`, then the email, trimmed and capped at 100
   code points. The insert runs in the step 7 transaction. Transactions serialize within the process,
   so a second sign-in for the same `sub` finds the account at step 4 and never inserts. If a write
   from outside the process (another instance or an external tool) already bound the `sub`, the insert
   hits the unique index on `oidc_subject`. The violation is caught, the account is re-read by
   subject, and it signs in as a subject match. The server logs provisioning at `info` with the new
   `userId` only. Continues at step 11
9. **Deactivated.** If the matched account is deactivated, redirects with `account_deactivated` and
   does **not** link. (A deactivated account found in step 4 is refused the same way.) A deactivated
   match is never replaced by a provisioned account
10. **Link.** Sets the matched account's `oidc_subject` to `sub`. If the account was already linked to a
    different subject, the re-bind is accepted (gated by step 6) and logged at `warn`. `id`, `role`,
    `authProvider`, and `password_hash` are unchanged
11. Creates a session and sets the cookie
12. Redirects to the app

**Error responses** (all via redirect to `/login?error=<code>`, plus `&next=<path>` when the sign-in state is known):

`next` is the app redirect stored with the state, URL-encoded. It is appended only after a valid
`state` was consumed (`account_deactivated`, `missing_email`, `oidc_email_unverified`,
`oidc_no_matching_account`, and `oidc_error` from the token exchange), or on the provider-error branch
when the provider's redirect carries a valid `state`. That branch now consumes the state, so the state
can no longer be reused. `next` is never appended for `oidc_not_configured` or `invalid_state` (or a
missing state), never when the stored value is the Home path `/`, and never when it fails `safeAppPath`.
The key order is `error`, then `next`, so a redirect without `next` stays exactly
`/login?error=<code>`. The login page keeps `next` for the next sign-in attempt; its error banner does
not depend on it.

| Redirect Error             | When                                                                                  |
| -------------------------- | ------------------------------------------------------------------------------------- |
| `oidc_not_configured`      | OIDC env vars not set                                                                 |
| `oidc_error`               | OIDC provider returned an error, or the token exchange failed                         |
| `invalid_state`            | State parameter mismatch (CSRF)                                                       |
| `missing_email`            | No account is bound to this subject and the ID token has no (or an empty) email claim |
| `oidc_email_unverified`    | No account is bound to this subject and the token's `email_verified` is not `true`    |
| `oidc_no_matching_account` | No subject or email match, and provisioning is off, ambiguous, or blocked (step 8)    |
| `account_deactivated`      | The matched account has been deactivated                                              |

The redirect codes are exactly the `OIDC_LOGIN_ERROR_CODES` tuple in `@cornerstone/shared` (`OidcLoginErrorCode`). The server builds every redirect through a helper typed against it, and the login page translates only codes in the tuple (an unknown `?error=` value renders no banner). Adding a code means adding it to the tuple; the client's `I18N_UNION_KEYS.oidcLoginError` locale-parity test then requires its translation.

**Notes:**

- OIDC callback errors redirect to the login page with a query parameter rather than returning JSON, because this endpoint is called via browser redirect (not AJAX).
- The three OIDC account-resolution rejections map to the error codes `OIDC_MISSING_EMAIL` (403), `OIDC_EMAIL_UNVERIFIED` (403), and `OIDC_NO_MATCHING_ACCOUNT` (403) in the [Error Codes](#error-codes) table; the endpoint surfaces them only as the redirect codes above.
- The earlier `email_conflict` redirect (and the `EMAIL_CONFLICT` error code) no longer exist: an OIDC identity whose verified email matches a local account is linked to it rather than rejected.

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
  "oidcLinked": false,
  "createdAt": "2026-02-08T10:00:00.000Z",
  "updatedAt": "2026-02-08T10:00:00.000Z"
}
```

**Error responses:**

| HTTP Status | Error Code     | When             |
| ----------- | -------------- | ---------------- |
| 401         | `UNAUTHORIZED` | No valid session |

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

| Field         | Type   | Validation                  |
| ------------- | ------ | --------------------------- |
| `displayName` | string | Required. 1-100 characters. |

**Response** (200 OK):

```json
{
  "id": "550e8400-e29b-41d4-a716-446655440000",
  "email": "admin@example.com",
  "displayName": "New Display Name",
  "role": "admin",
  "authProvider": "local",
  "oidcLinked": false,
  "createdAt": "2026-02-08T10:00:00.000Z",
  "updatedAt": "2026-02-08T12:00:00.000Z"
}
```

**Error responses:**

| HTTP Status | Error Code         | When                           |
| ----------- | ------------------ | ------------------------------ |
| 400         | `VALIDATION_ERROR` | Invalid or missing displayName |
| 401         | `UNAUTHORIZED`     | No valid session               |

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

| Field             | Type   | Validation                        |
| ----------------- | ------ | --------------------------------- |
| `currentPassword` | string | Required. Must match stored hash. |
| `newPassword`     | string | Required. Minimum 12 characters.  |

**Response** (204 No Content): Empty body.

**Error responses:**

| HTTP Status | Error Code            | When                                                                                                                    |
| ----------- | --------------------- | ----------------------------------------------------------------------------------------------------------------------- |
| 400         | `VALIDATION_ERROR`    | Missing fields or newPassword too short                                                                                 |
| 401         | `UNAUTHORIZED`        | No valid session                                                                                                        |
| 401         | `INVALID_CREDENTIALS` | Current password is incorrect                                                                                           |
| 403         | `FORBIDDEN`           | User's `authProvider` is `oidc` (no local password)                                                                     |
| 429         | `RATE_LIMIT_EXCEEDED` | The password-hashing queue is full (see [Password-Hashing Queue](#password-hashing-queue)); same body for every account |

**Notes:**

- The `403` covers every `authProvider: "oidc"` account: OIDC just-in-time provisioned and admin-created
  SSO-only (`POST /api/users` with `authProvider: "oidc"`). It runs in the handler, after body schema
  validation, so such a user sending an invalid body gets `400`, not `403`.
- This is the only password endpoint, and it requires the current password. No endpoint sets a password
  for an account that has none, and `authProvider` never changes, so an SSO-only account stays SSO-only
  (#2122).

---

#### `GET /api/users`

Returns a list of all users. Supports search filtering.

**Auth required**: Yes (any authenticated user; the route has no role check, so members can list users
too)

**Query parameters:**

| Parameter | Type   | Description                                                                    |
| --------- | ------ | ------------------------------------------------------------------------------ |
| `q`       | string | Optional. Search filter matching email or display_name (case-insensitive LIKE) |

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
      "oidcLinked": false,
      "createdAt": "2026-02-08T10:00:00.000Z",
      "updatedAt": "2026-02-08T10:00:00.000Z",
      "deactivatedAt": null,
      "lockedUntil": null
    },
    {
      "id": "660e8400-e29b-41d4-a716-446655440001",
      "email": "member@example.com",
      "displayName": "Member User",
      "role": "member",
      "authProvider": "oidc",
      "oidcLinked": true,
      "createdAt": "2026-02-08T11:00:00.000Z",
      "updatedAt": "2026-02-08T11:00:00.000Z",
      "deactivatedAt": null,
      "lockedUntil": "2026-02-09T08:15:00.000Z"
    }
  ]
}
```

The example is an **admin** caller's response. For a `member` caller the `lockedUntil` key is absent from
every row.

**Lock state (admin callers only) — Implemented (#2219)** 🔒: each row is a `UserListItem` (`shared/src/types/user.ts`),
a `UserResponse` plus `lockedUntil?: string | null`.

- `lockedUntil` is present **only when the caller's role is `admin`**. Its value is the ISO 8601 end of an
  active login lockout (10 failed local password logins lock the account for 15 minutes, see
  `POST /api/auth/login` `423 ACCOUNT_LOCKED`), or `null` when the account is not locked or the lock has
  expired. It is derived on read with `userService.getAccountLockStatus`; the stored `locked_until` is not
  cleared when it passes.
- For `member` callers the key is **omitted**, not `null`: members use this endpoint for assignee
  pickers and never learn another user's lock state.
- It is independent of `deactivatedAt`; both may be set. The client shows "Deactivated" when both are set.
- `failed_login_attempts` is never exposed. It is not reset when a lock expires, so the next wrong password
  after an expired lock locks the account again; `POST /api/users/:id/unlock` resets it.

**Notes:**

- Returns both active and deactivated users (deactivated users have `deactivatedAt` set)
- No pagination needed for <5 users; will be revisited if the user count model changes
- The `password_hash` and `oidc_subject` fields are never exposed in API responses
- `lockedUntil` is never part of `UserResponse`: `GET /api/users/me`, `PATCH /api/users/me`,
  `PATCH /api/users/:id`, `POST /api/users` and the auth responses never carry it

**Error responses:**

| HTTP Status | Error Code         | When                                          |
| ----------- | ------------------ | --------------------------------------------- |
| 401         | `UNAUTHORIZED`     | No valid session                              |

Unknown query parameters are silently dropped, not rejected: the querystring schema declares
`additionalProperties: false`, and Fastify's default AJV configuration (`removeAdditional: true`) strips
the extra keys before the handler runs.

---

#### `POST /api/users` (Admin only)

Creates a local account with a password, or (with `authProvider: "oidc"`) an SSO-only account with no
password. Besides initial setup (`POST /api/auth/setup`) and opt-in OIDC just-in-time provisioning
(`OIDC_JIT_PROVISIONING`, see [ADR-035](ADR-035-OIDC-Account-Linking)), this is the only way an account
is created.

**Auth required**: Yes (admin role)

**Request body** (`email`, `displayName` and `role` are required; `password` is required for a local
account and forbidden for an SSO-only one; unknown properties are stripped, not rejected):

```json
{
  "email": "member@example.com",
  "displayName": "Member User",
  "password": "a-long-password",
  "role": "member"
}
```

SSO-only account (requires OIDC to be enabled):

```json
{
  "email": "member@example.com",
  "displayName": "Member User",
  "role": "member",
  "authProvider": "oidc"
}
```

| Field          | Type   | Validation                                                                                                      |
| -------------- | ------ | --------------------------------------------------------------------------------------------------------------- |
| `email`        | string | Required. `format: email`, max 255 characters                                                                   |
| `displayName`  | string | Required. 1-100 characters                                                                                      |
| `password`     | string | 12-255 characters. Required when `authProvider` is `"local"` or absent; forbidden when it is `"oidc"`           |
| `role`         | string | Required. `"admin"` or `"member"` (no default applied)                                                          |
| `authProvider` | string | Optional. `"local"` (default) or `"oidc"`. `"oidc"` creates an SSO-only account and requires OIDC to be enabled |

Lengths are counted in code points (AJV `minLength`/`maxLength`).

**Response** (201 Created): the new user wrapped in a `user` key (unlike `PATCH /api/users/:id`, which
returns the bare object). The shape is the [User Response Shape](#user-response-shape).

```json
{
  "user": {
    "id": "770e8400-e29b-41d4-a716-446655440002",
    "email": "member@example.com",
    "displayName": "Member User",
    "role": "member",
    "authProvider": "local",
    "createdAt": "2026-10-01T10:00:00.000Z",
    "updatedAt": "2026-10-01T10:00:00.000Z",
    "deactivatedAt": null,
    "oidcLinked": false
  }
}
```

An SSO-only account is returned with `"authProvider": "oidc"` and `"oidcLinked": false`.

**Error responses:**

| HTTP Status | Error Code            | When                                                                                                                                                                           |
| ----------- | --------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| 400         | `VALIDATION_ERROR`    | Schema failure: missing/invalid field, or an `authProvider` other than `"local"`/`"oidc"` (`details.fields[]` lists the failures)                                              |
| 400         | `VALIDATION_ERROR`    | `password` sent with `authProvider: "oidc"`, or `password` missing for a local account (`details: { "field": "password" }`)                                                    |
| 400         | `OIDC_NOT_CONFIGURED` | `authProvider: "oidc"` while OIDC is disabled (`OIDC_ISSUER`, `OIDC_CLIENT_ID` and `OIDC_CLIENT_SECRET` not all set)                                                           |
| 401         | `UNAUTHORIZED`        | No valid session                                                                                                                                                               |
| 403         | `FORBIDDEN`           | User is not an admin                                                                                                                                                           |
| 409         | `CONFLICT`            | `email` exactly matches an existing account's email (`details.email` echoes it)                                                                                                |
| 429         | `RATE_LIMIT_EXCEEDED` | A local account (`authProvider` `"local"` or absent) while password-hashing queue is full (see [Password-Hashing Queue](#password-hashing-queue)); same body for every account |

**Notes:**

- Check order: the authentication hook runs at `preValidation` (401), then body schema validation (400),
  then the admin role check at `preHandler` (403). A non-admin sending an invalid body therefore gets
  `400`, not `403`. The handler then applies, in this order: the password rule (`400 VALIDATION_ERROR`),
  the OIDC configuration check for `"oidc"` (`400 OIDC_NOT_CONFIGURED`), and the email conflict check
  (`409`). An `"oidc"` request that also carries a password gets `VALIDATION_ERROR` even while OIDC is
  disabled. No row is written on any error.
- The password rule is enforced in the handler, not in the JSON schema, so its two failures carry
  `details.field` rather than the schema's `details.fields[]`. Omitting `password` never silently creates
  an SSO-only account: `authProvider: "oidc"` must be explicit.
- `OIDC_NOT_CONFIGURED` is `400` here (the request is well-formed but the instance cannot satisfy it),
  unlike `GET /api/auth/oidc/login`, where the route itself is unavailable and it is `404`.
- A local account's password is hashed with scrypt (ADR-010) before storage. No session is created for
  the new user and the calling admin's session is unchanged.
- **SSO-only accounts** are stored with `auth_provider = 'oidc'`, `password_hash = NULL` and
  `oidc_subject = NULL`. They have `oidcLinked: false` until the user's first OIDC sign-in with a
  verified email that matches the account, which binds the subject (`GET /api/auth/oidc/callback`,
  link step). Until then, and whenever OIDC is disabled, the account cannot sign in at all. Local login
  answers `INVALID_CREDENTIALS` (see `POST /api/auth/login`), and `POST /api/users/me/password` answers
  `403`.
- **SSO-only is permanent.** No endpoint sets a password for an account without one, and `PATCH
  /api/users/:id` cannot change `authProvider`. Because emails are never released (deactivation is a soft
  delete and the conflict check includes deactivated accounts), switching a person to a local account
  means: change the SSO-only account's email to a placeholder, deactivate it, then create a new local
  account with the real email. History stays on the old account. See ADR-035, Amendment (#2122).
- The uniqueness check is an exact, case-sensitive comparison (`findByEmail`), and it includes
  deactivated accounts: an email held by a deactivated user returns `409`. Case variants
  (`Member@example.com` vs `member@example.com`) can coexist, consistent with
  [ADR-035](ADR-035-OIDC-Account-Linking).
- The limits match the rest of the API: `displayName` 1-100 as on `PATCH /api/users/me` and
  `PATCH /api/users/:id`, and a 12-character password minimum as on `POST /api/users/me/password`. This
  endpoint has no route-specific rate limit.

---

#### `PATCH /api/users/:id` (Admin only)

Updates a user's role or display name. Admins can also update a user's email.

**Auth required**: Yes (admin role)

**Path parameters:**

| Parameter | Type   | Description |
| --------- | ------ | ----------- |
| `id`      | string | User UUID   |

**Request body** (all fields optional, at least one required):

```json
{
  "displayName": "Updated Name",
  "email": "new-email@example.com",
  "role": "admin"
}
```

| Field         | Type   | Validation              |
| ------------- | ------ | ----------------------- |
| `displayName` | string | 1-100 characters        |
| `email`       | string | Valid email format      |
| `role`        | string | `"admin"` or `"member"` |

**Response** (200 OK):

```json
{
  "id": "660e8400-e29b-41d4-a716-446655440001",
  "email": "new-email@example.com",
  "displayName": "Updated Name",
  "role": "admin",
  "authProvider": "oidc",
  "oidcLinked": true,
  "createdAt": "2026-02-08T11:00:00.000Z",
  "deactivatedAt": null
}
```

**Error responses:**

| HTTP Status | Error Code         | When                                          |
| ----------- | ------------------ | --------------------------------------------- |
| 400         | `VALIDATION_ERROR` | Invalid fields or no fields provided          |
| 401         | `UNAUTHORIZED`     | No valid session                              |
| 403         | `FORBIDDEN`        | User is not an admin                          |
| 404         | `NOT_FOUND`        | User ID does not exist                        |
| 409         | `LAST_ADMIN`       | Attempting to demote the last admin to member |
| 409         | `CONFLICT`         | Email already in use by another user          |

---

#### `DELETE /api/users/:id` (Admin only)

Deactivates a user account (soft delete). Sets `deactivated_at` and invalidates all active sessions.

**Auth required**: Yes (admin role)

**Path parameters:**

| Parameter | Type   | Description |
| --------- | ------ | ----------- |
| `id`      | string | User UUID   |

**Response** (204 No Content): Empty body.

**Error responses:**

| HTTP Status | Error Code          | When                                      |
| ----------- | ------------------- | ----------------------------------------- |
| 401         | `UNAUTHORIZED`      | No valid session                          |
| 403         | `FORBIDDEN`         | User is not an admin                      |
| 404         | `NOT_FOUND`         | User ID does not exist                    |
| 409         | `SELF_DEACTIVATION` | Admin attempting to deactivate themselves |
| 409         | `LAST_ADMIN`        | Attempting to deactivate the last admin   |

**Notes:**

- This is a soft delete: the user record is retained with `deactivated_at` set to the current timestamp
- All active sessions for the deactivated user are deleted immediately
- Deactivated users cannot log in. Local login returns `ACCOUNT_DEACTIVATED` for an account with a password and `INVALID_CREDENTIALS` for one without (OIDC-provisioned or SSO-only, see `POST /api/auth/login`); the OIDC callback redirects with `account_deactivated`
- An already-deactivated user can be "re-deleted" without error (idempotent)

---

#### `POST /api/users/:id/unlock` (Admin only)

Clears a login lockout. Local login locks an account for 15 minutes after 10 consecutive failed
attempts (`423 ACCOUNT_LOCKED`, see the Error Codes table); this endpoint resets
`failed_login_attempts` to `0` and `locked_until` to `NULL` immediately.

Settings › Users shows the action as the row menu's Unlock item while the admin view of
[`GET /api/users`](#get-apiusers) reports `lockedUntil` (#2219). The route itself accepts any existing
user, locked or not, and always answers `204`.

**Auth required**: Yes (admin role)

**Path parameters:**

| Parameter | Type   | Description |
| --------- | ------ | ----------- |
| `id`      | string | User UUID   |

**Request body**: None (the route declares no body schema; a body, if sent, is ignored).

**Response** (204 No Content): Empty body.

**Error responses:**

| HTTP Status | Error Code     | When                   |
| ----------- | -------------- | ---------------------- |
| 401         | `UNAUTHORIZED` | No valid session       |
| 403         | `FORBIDDEN`    | User is not an admin   |
| 404         | `NOT_FOUND`    | User ID does not exist |

**Notes:**

- Idempotent: unlocking an account that is not locked also returns `204` (and bumps `updated_at`).
- The endpoint does not check `deactivated_at`; unlocking a deactivated account returns `204` but does
  not reactivate it.
- Sessions are not touched.

---

### Route Protection

All `/api/*` routes are protected by a Fastify `preValidation` hook (`server/src/plugins/auth.ts`), so an
unauthenticated request gets `401` before body validation runs. Role checks (`requireRole`) run later, at
`preHandler`, after validation. The hook skips these routes (`PUBLIC_ROUTES`, matched on the route pattern):

| Unprotected Routes            | Reason                                                 |
| ----------------------------- | ------------------------------------------------------ |
| `GET /api/config`             | Client needs currency config before auth               |
| `GET /api/health`             | Health check for Docker/monitoring                     |
| `GET /api/health/ready`       | Readiness check for Docker/monitoring                  |
| `GET /api/auth/me`            | Must work without auth to detect setup state           |
| `POST /api/auth/setup`        | Must work without auth (no users exist yet)            |
| `POST /api/auth/login`        | Must work without auth (logging in)                    |
| `POST /api/auth/logout`       | Must succeed even when the session has already expired |
| `GET /api/auth/oidc/login`    | Must work without auth (initiating OIDC flow)          |
| `GET /api/auth/oidc/callback` | Must work without auth (OIDC provider callback)        |

Admin-only routes additionally check `user.role === 'admin'` via a `requireRole('admin')` decorator.

---

## EPIC-03: Work Items Core CRUD & Properties

Work items are the central entity of the application. All endpoints in this section require authentication. Both admin and member roles can perform all work item operations (no role restriction).

### Work Item Response Shapes

**Work item summary** (used in list responses):

```typescript
interface WorkItemSummary {
  id: string;
  title: string;
  status: WorkItemStatus;
  startDate: string | null; // PLANNED start (stored, never floored to today); null for an undated task
  endDate: string | null; // PLANNED end
  projectedStartDate: string | null; // Forecast start (after the today floor); equals startDate unless late/held up; start of the forecast for an undated task
  projectedEndDate: string | null; // Forecast end; equals endDate unless late/held up
  isLate: boolean; // The today floor moved this item itself (never for completed or undated)
  lateDays: number | null; // >= 1 exactly when isLate
  isHeldUp: boolean; // Not late itself, but moved by an unfinished late predecessor
  actualStartDate: string | null; // Actual start date (YYYY-MM-DD)
  actualEndDate: string | null; // Actual end date (YYYY-MM-DD)
  durationDays: number | null;
  assignedUser: UserSummary | null;
  assignedVendor: VendorSummary | null;
  area: AreaSummary | null;
  createdAt: string;
  updatedAt: string;
}
```

**Work item detail** (used in single-item responses):

```typescript
interface WorkItemDetail {
  id: string;
  title: string;
  description: string | null;
  status: WorkItemStatus;
  startDate: string | null; // PLANNED start (stored, never floored to today); null for an undated task
  endDate: string | null; // PLANNED end
  projectedStartDate: string | null; // Forecast start (after the today floor); equals startDate unless late/held up; start of the forecast for an undated task
  projectedEndDate: string | null; // Forecast end; equals endDate unless late/held up
  isLate: boolean; // The today floor moved this item itself (never for completed or undated)
  lateDays: number | null; // >= 1 exactly when isLate
  isHeldUp: boolean; // Not late itself, but moved by an unfinished late predecessor
  actualStartDate: string | null; // Actual start date (YYYY-MM-DD)
  actualEndDate: string | null; // Actual end date (YYYY-MM-DD)
  durationDays: number | null;
  startAfter: string | null;
  startBefore: string | null;
  assignedUser: UserSummary | null;
  assignedVendor: VendorSummary | null;
  area: AreaSummary | null;
  createdBy: UserSummary | null;
  subtasks: SubtaskResponse[];
  dependencies: {
    predecessors: DependencyResponse[];
    successors: DependencyResponse[];
  };
  budgets: WorkItemBudgetLine[];
  createdAt: string;
  updatedAt: string;
}
```

**Supporting types:**

```typescript
type WorkItemStatus = 'not_started' | 'in_progress' | 'completed';
type DependencyType = 'finish_to_start' | 'start_to_start' | 'finish_to_finish' | 'start_to_finish';
type ConfidenceLevel = 'own_estimate' | 'professional_estimate' | 'quote' | 'invoice';

interface UserSummary {
  id: string;
  displayName: string;
  email: string;
}

interface AreaAncestor {
  id: string;
  name: string;
  color: string | null;
}

interface AreaSummary {
  id: string;
  name: string;
  color: string | null;
  /** Root-first ancestor chain. Does NOT include the area itself. Empty array for root-level areas. */
  ancestors: AreaAncestor[];
}

interface SubtaskResponse {
  id: string;
  title: string;
  isCompleted: boolean;
  sortOrder: number;
  createdAt: string;
  updatedAt: string;
}

interface DependencyResponse {
  workItem: WorkItemSummary;
  dependencyType: DependencyType;
  leadLagDays: number; // Lead (negative) or lag (positive) offset in days; default 0
}

interface WorkItemBudgetLine {
  id: string;
  workItemId: string;
  description: string | null;
  plannedAmount: number;
  confidence: ConfidenceLevel;
  confidenceMargin: number; // Computed: 0.20, 0.10, 0.05, or 0.00
  budgetCategory: BudgetCategoryResponse | null;
  budgetSource: BudgetSourceSummary | null;
  vendor: VendorSummary | null;
  actualCost: number; // Computed: sum of itemized amounts from ALL linked invoices, including quotations. See "Quotation handling for `actualCost`" below.
  actualCostPaid: number; // Computed: aggregates per-deposit 'paid'/'claimed' contributions (proportional split) + residual when parent invoice is 'paid'/'claimed'. Excludes quotations.
  invoiceCount: number; // Computed: count of linked invoices
  invoiceLink: BudgetLineInvoiceLink | null; // The (at most one) linked invoice; null if unlinked
  createdBy: UserSummary | null;
  createdAt: string;
  updatedAt: string;
}

interface BudgetLineInvoiceLink {
  invoiceBudgetLineId: string;
  invoiceId: string;
  invoiceNumber: string | null;
  invoiceDate: string;
  invoiceStatus: InvoiceStatus;
  itemizedAmount: number;
  vendorId: string | null; // Denormalized from the invoice's vendor
  vendorName: string | null; // Denormalized from the invoice's vendor (may be null only if the vendor row has no name)
}

interface BudgetSourceSummary {
  id: string;
  name: string;
  sourceType: string;
}

interface VendorSummary {
  id: string;
  name: string;
  trade: TradeSummary | null;
}

interface TradeSummary {
  id: string;
  name: string;
  color: string | null;
}
```

**Notes on the detail response:**

- `area` is the spatial location of the work item (nullable). Only id, name, and color are embedded.
- `assignedVendor` is the vendor assigned to this work item (nullable, mutually exclusive with `assignedUser`).
- `subtasks` are always embedded, sorted by `sortOrder` ascending.
- `dependencies.predecessors` lists work items that this item depends on. `dependencies.successors` lists work items that depend on this item. Both include a summary of the related work item.
- `budgets` are always embedded, listing all budget lines for the work item. Each budget line includes computed fields (`confidenceMargin`, `actualCost`, `actualCostPaid`, `invoiceCount`) derived from linked invoices and the confidence level enum.
- Notes are NOT embedded in the detail response. They are fetched separately via `GET /api/work-items/:id/notes` to allow independent pagination if needed in the future.
- The work item's trade is derived transitively: `work_item.assignedVendor.trade`. There is no direct trade field on work items.

---

### Work Item Endpoints

#### `GET /api/work-items`

Returns a paginated, filterable, sortable list of work items.

`startDate`/`endDate` are the **planned** dates. The forecast fields (`projectedStartDate`, `projectedEndDate`,
`isLate`, `lateDays`, `isHeldUp`) come from the same read-time projection as `GET /api/timeline` (contract 4,
#2199). `start_date`/`end_date` sorting and the four date filters use the **shown** date, `actualStartDate ?? projectedStartDate` (respectively end): the date every client surface displays. Rows without a shown date sort last in both directions; ties break on `createdAt` then `id`. A bounded date filter excludes rows without a shown date.

**Auth required**: Yes

**Query parameters:**

| Parameter          | Type    | Default      | Description                                                                                                                                                                                                                                                                                                                                                                                                 |
| ------------------ | ------- | ------------ | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `page`             | integer | `1`          | Page number (1-indexed)                                                                                                                                                                                                                                                                                                                                                                                     |
| `pageSize`         | integer | `25`         | Items per page (max 100)                                                                                                                                                                                                                                                                                                                                                                                    |
| `status`           | string  | (none)       | Filter by status. One of: `not_started`, `in_progress`, `completed`                                                                                                                                                                                                                                                                                                                                         |
| `assignedUserId`   | string  | (none)       | Filter by assigned user UUID                                                                                                                                                                                                                                                                                                                                                                                |
| `assignedVendorId` | string  | (none)       | Filter by assigned vendor UUID                                                                                                                                                                                                                                                                                                                                                                              |
| `areaId`           | string  | (none)       | Filter by area UUID or comma-separated list of area UUIDs. For each supplied ID the server expands descendants server-side; results are the union of all matching subtrees. Use the sentinel value `__none__` to include items with no area assignment (e.g., `?areaId=__none__` returns only unassigned items; `?areaId=__none__,<uuid>` returns unassigned items OR items in the specified area subtree). |
| `q`                | string  | (none)       | Search title and description (case-insensitive substring match)                                                                                                                                                                                                                                                                                                                                             |
| `budgetLinesMin`   | number  | (none)       | Filter: minimum budget line count (inclusive)                                                                                                                                                                                                                                                                                                                                                               |
| `budgetLinesMax`   | number  | (none)       | Filter: maximum budget line count (inclusive)                                                                                                                                                                                                                                                                                                                                                               |
| `startDateFrom`    | string  | (none)       | Filter: shown start date >= value (YYYY-MM-DD, inclusive; 400 `VALIDATION_ERROR` if malformed) |
| `startDateTo`      | string  | (none)       | Filter: shown start date <= value (YYYY-MM-DD, inclusive) |
| `endDateFrom`      | string  | (none)       | Filter: shown end date >= value (YYYY-MM-DD, inclusive) |
| `endDateTo`        | string  | (none)       | Filter: shown end date <= value (YYYY-MM-DD, inclusive) |
| `sortBy`           | string  | `created_at` | Sort field. One of: `title`, `status`, `start_date`, `end_date`, `created_at`, `updated_at`                                                                                                                                                                                                                                                                                                                 |
| `sortOrder`        | string  | `desc`       | Sort direction: `asc` or `desc`                                                                                                                                                                                                                                                                                                                                                                             |

**Response** (200 OK):

```json
{
  "items": [
    {
      "id": "a1b2c3d4-e5f6-7890-abcd-ef1234567890",
      "title": "Foundation Work",
      "status": "in_progress",
      "startDate": "2026-03-01",
      "endDate": "2026-03-15",
      "actualStartDate": "2026-03-02",
      "actualEndDate": null,
      "durationDays": 14,
      "assignedUser": {
        "id": "550e8400-e29b-41d4-a716-446655440000",
        "displayName": "Admin User",
        "email": "admin@example.com"
      },
      "assignedVendor": null,
      "area": {
        "id": "area-kitchen",
        "name": "Kitchen",
        "color": "#F59E0B",
        "ancestors": [
          { "id": "area-ground-floor", "name": "Ground Floor", "color": "#3B82F6" },
          { "id": "area-living-spaces", "name": "Living Spaces", "color": "#10B981" }
        ]
      },
      "createdAt": "2026-02-15T10:00:00.000Z",
      "updatedAt": "2026-02-15T10:00:00.000Z"
    }
  ],
  "pagination": {
    "page": 1,
    "pageSize": 25,
    "totalItems": 1,
    "totalPages": 1
  },
  "filterMeta": {
    "budgetLines": { "min": 0, "max": 5 }
  }
}
```

The `filterMeta` object contains min/max bounds for each numeric filterable column, computed from all rows matching the current non-numeric filters. Used by the frontend to set appropriate slider ranges on number filters. Returns `{ "min": 0, "max": 0 }` per column when no rows match.

**Error responses:**

| HTTP Status | Error Code         | When                                                                            |
| ----------- | ------------------ | ------------------------------------------------------------------------------- |
| 400         | `VALIDATION_ERROR` | Invalid query parameters (e.g., invalid status value, page < 1, pageSize > 100) |
| 401         | `UNAUTHORIZED`     | No valid session                                                                |

---

#### `POST /api/work-items`

Creates a new work item.

**Auth required**: Yes

**Request body:**

```json
{
  "title": "Foundation Work",
  "description": "Excavation and concrete pouring for the foundation",
  "status": "not_started",
  "startDate": "2026-03-01",
  "endDate": "2026-03-15",
  "durationDays": 14,
  "startAfter": "2026-02-28",
  "startBefore": "2026-03-10",
  "assignedUserId": "550e8400-e29b-41d4-a716-446655440000",
  "areaId": "area-kitchen"
}
```

| Field              | Type    | Required | Validation                                                                          |
| ------------------ | ------- | -------- | ----------------------------------------------------------------------------------- |
| `title`            | string  | Yes      | 1-500 characters                                                                    |
| `description`      | string  | No       | Max 10000 characters                                                                |
| `status`           | string  | No       | One of: `not_started`, `in_progress`, `completed`. Default: `not_started`           |
| `startDate`        | string  | No       | ISO 8601 date (YYYY-MM-DD)                                                          |
| `endDate`          | string  | No       | ISO 8601 date (YYYY-MM-DD). Must be >= `startDate` if both provided                 |
| `actualStartDate`  | string  | No       | ISO 8601 date (YYYY-MM-DD) or null. Overrides auto-population on status transition. |
| `actualEndDate`    | string  | No       | ISO 8601 date (YYYY-MM-DD) or null. Overrides auto-population on status transition. |
| `durationDays`     | integer | No       | >= 0                                                                                |
| `startAfter`       | string  | No       | ISO 8601 date (YYYY-MM-DD)                                                          |
| `startBefore`      | string  | No       | ISO 8601 date (YYYY-MM-DD). Must be >= `startAfter` if both provided                |
| `assignedUserId`   | string  | No       | Must be a valid, active user UUID. Mutually exclusive with `assignedVendorId`.      |
| `assignedVendorId` | string  | No       | Must be a valid vendor UUID. Mutually exclusive with `assignedUserId`.              |
| `areaId`           | string  | No       | Must be a valid area UUID                                                           |

The `createdBy` field is automatically set to the authenticated user's ID.

**Response** (201 Created):

Returns a `WorkItemDetail` object (same shape as `GET /api/work-items/:id`).

**Error responses:**

| HTTP Status | Error Code         | When                                                                                                                                                                                               |
| ----------- | ------------------ | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 400         | `VALIDATION_ERROR` | Empty title, invalid status, invalid date format, startDate > endDate, startAfter > startBefore, non-existent assignedUserId/assignedVendorId/areaId, both assignedUserId and assignedVendorId set |
| 401         | `UNAUTHORIZED`     | No valid session                                                                                                                                                                                   |

---

#### `GET /api/work-items/:id`

Returns a single work item with full detail including tags, subtasks, and dependencies.

**Auth required**: Yes

**Path parameters:**

| Parameter | Type   | Description    |
| --------- | ------ | -------------- |
| `id`      | string | Work item UUID |

**Response** (200 OK):

```json
{
  "id": "a1b2c3d4-e5f6-7890-abcd-ef1234567890",
  "title": "Foundation Work",
  "description": "Excavation and concrete pouring for the foundation",
  "status": "in_progress",
  "startDate": "2026-03-01",
  "endDate": "2026-03-15",
  "actualStartDate": "2026-03-02",
  "actualEndDate": null,
  "durationDays": 14,
  "startAfter": "2026-02-28",
  "startBefore": "2026-03-10",
  "assignedUser": {
    "id": "550e8400-e29b-41d4-a716-446655440000",
    "displayName": "Admin User",
    "email": "admin@example.com"
  },
  "assignedVendor": null,
  "area": { "id": "area-kitchen", "name": "Kitchen", "color": "#F59E0B", "ancestors": [] },
  "createdBy": {
    "id": "550e8400-e29b-41d4-a716-446655440000",
    "displayName": "Admin User",
    "email": "admin@example.com"
  },
  "subtasks": [
    {
      "id": "s1",
      "title": "Excavate site",
      "isCompleted": true,
      "sortOrder": 0,
      "createdAt": "2026-02-15T10:00:00.000Z",
      "updatedAt": "2026-02-16T08:00:00.000Z"
    },
    {
      "id": "s2",
      "title": "Pour concrete",
      "isCompleted": false,
      "sortOrder": 1,
      "createdAt": "2026-02-15T10:00:00.000Z",
      "updatedAt": "2026-02-15T10:00:00.000Z"
    }
  ],
  "dependencies": {
    "predecessors": [
      {
        "workItem": {
          "id": "prev-item-id",
          "title": "Site Survey",
          "status": "completed",
          "startDate": "2026-02-20",
          "endDate": "2026-02-22",
          "actualStartDate": "2026-02-20",
          "actualEndDate": "2026-02-22",
          "durationDays": 2,
          "assignedUser": null,
          "assignedVendor": null,
          "area": null,
          "createdAt": "2026-02-10T10:00:00.000Z",
          "updatedAt": "2026-02-22T10:00:00.000Z"
        },
        "dependencyType": "finish_to_start",
        "leadLagDays": 0
      }
    ],
    "successors": []
  },
  "budgets": [
    {
      "id": "b1",
      "workItemId": "a1b2c3d4-e5f6-7890-abcd-ef1234567890",
      "description": "Foundation concrete materials",
      "plannedAmount": 8500.0,
      "confidence": "quote",
      "confidenceMargin": 0.05,
      "budgetCategory": {
        "id": "bc-materials",
        "name": "Materials",
        "description": "Raw materials and building supplies",
        "color": "#3B82F6",
        "sortOrder": 0,
        "createdAt": "2026-02-20T10:00:00.000Z",
        "updatedAt": "2026-02-20T10:00:00.000Z"
      },
      "budgetSource": {
        "id": "bs-1",
        "name": "ABC Bank Mortgage",
        "sourceType": "bank_loan"
      },
      "vendor": {
        "id": "v1",
        "name": "ABC Concrete",
        "trade": { "id": "trade-masonry", "name": "Masonry", "color": "#78716C" }
      },
      "actualCost": 2500.0,
      "actualCostPaid": 2500.0,
      "invoiceCount": 1,
      "createdBy": {
        "id": "550e8400-e29b-41d4-a716-446655440000",
        "displayName": "Admin User",
        "email": "admin@example.com"
      },
      "createdAt": "2026-02-15T10:00:00.000Z",
      "updatedAt": "2026-02-15T10:00:00.000Z"
    }
  ],
  "createdAt": "2026-02-15T10:00:00.000Z",
  "updatedAt": "2026-02-16T08:00:00.000Z"
}
```

**Error responses:**

| HTTP Status | Error Code     | When                        |
| ----------- | -------------- | --------------------------- |
| 401         | `UNAUTHORIZED` | No valid session            |
| 404         | `NOT_FOUND`    | Work item ID does not exist |

---

#### `PATCH /api/work-items/:id`

Updates a work item. All fields are optional; only provided fields are updated. The `updatedAt` timestamp is set automatically.

**Auth required**: Yes

**Path parameters:**

| Parameter | Type   | Description    |
| --------- | ------ | -------------- |
| `id`      | string | Work item UUID |

**Request body** (all fields optional, at least one required):

```json
{
  "title": "Updated Foundation Work",
  "description": "Updated description",
  "status": "completed",
  "startDate": "2026-03-01",
  "endDate": "2026-03-20",
  "actualStartDate": "2026-03-02",
  "actualEndDate": "2026-03-18",
  "durationDays": 19,
  "startAfter": null,
  "startBefore": null,
  "assignedUserId": "550e8400-e29b-41d4-a716-446655440000",
  "areaId": "area-kitchen"
}
```

| Field              | Type            | Validation                                                                              |
| ------------------ | --------------- | --------------------------------------------------------------------------------------- |
| `title`            | string          | 1-500 characters                                                                        |
| `description`      | string \| null  | Max 10000 characters; null clears the description                                       |
| `status`           | string          | One of: `not_started`, `in_progress`, `completed`                                       |
| `startDate`        | string \| null  | ISO 8601 date or null to clear                                                          |
| `endDate`          | string \| null  | ISO 8601 date or null to clear. Must be >= `startDate` if both are set                  |
| `actualStartDate`  | string \| null  | ISO 8601 date or null to clear. Overrides auto-population on status transition.         |
| `actualEndDate`    | string \| null  | ISO 8601 date or null to clear. Overrides auto-population on status transition.         |
| `durationDays`     | integer \| null | >= 0 or null to clear                                                                   |
| `startAfter`       | string \| null  | ISO 8601 date or null to clear                                                          |
| `startBefore`      | string \| null  | ISO 8601 date or null to clear. Must be >= `startAfter` if both are set                 |
| `assignedUserId`   | string \| null  | Valid active user UUID or null to unassign. Mutually exclusive with `assignedVendorId`. |
| `assignedVendorId` | string \| null  | Valid vendor UUID or null to unassign. Mutually exclusive with `assignedUserId`.        |
| `areaId`           | string \| null  | Valid area UUID or null to clear                                                        |

**Notes:**

- Nullable fields can be explicitly set to `null` to clear the value.
- **Actual dates auto-population:** When `status` changes, actual dates are auto-populated as follows:
  - `not_started` -> `in_progress`: sets `actualStartDate` to today (if not explicitly provided)
  - `in_progress` -> `completed`: sets `actualEndDate` to today (if not explicitly provided)
  - `not_started` -> `completed`: sets `actualEndDate` to today (if not explicitly provided and not already set), and sets a missing `actualStartDate` to the **resolved actual end date**, the `actualEndDate` the work item has after the call (#2209; before, it was always today, which stored start > end for "Mark done" with a past date)
  - If `actualStartDate` or `actualEndDate` is explicitly included in the request body (even as `null`), the explicit value is used and auto-population is skipped for that field.
  - Backward moves (`completed` -> `in_progress`, `in_progress` -> `not_started`) keep both actual dates. Actual dates later than today are accepted.

**Response** (200 OK):

Returns the updated `WorkItemDetail` object. When the call changed `status`, `actualStartDate` or `actualEndDate`, the body also carries a top-level `undo` token ([contract 11](#11-status-undo-by-snapshot--implemented-2209-story-13-)).

**Error responses:**

| HTTP Status | Error Code         | When                                                                                                                                                                                       |
| ----------- | ------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| 400         | `VALIDATION_ERROR` | Invalid field values, startDate > endDate, startAfter > startBefore, non-existent assignedUserId/assignedVendorId/areaId, both assignedUserId and assignedVendorId set (in the request, or one in the request and the other already stored), no fields provided |
| 401         | `UNAUTHORIZED`     | No valid session                                                                                                                                                                           |
| 404         | `NOT_FOUND`        | Work item ID does not exist                                                                                                                                                                |

---

#### `DELETE /api/work-items/:id`

Deletes a work item. Cascades to notes, subtasks, budget lines, and dependencies.

**Auth required**: Yes

**Path parameters:**

| Parameter | Type   | Description    |
| --------- | ------ | -------------- |
| `id`      | string | Work item UUID |

**Response** (204 No Content): Empty body.

**Error responses:**

| HTTP Status | Error Code     | When                        |
| ----------- | -------------- | --------------------------- |
| 401         | `UNAUTHORIZED` | No valid session            |
| 404         | `NOT_FOUND`    | Work item ID does not exist |

---

### ~~Tag Endpoints~~ (REMOVED — EPIC-18)

**All tag endpoints have been removed in EPIC-18.** Tags are replaced by structured [Area](#area-endpoints) and [Trade](#trade-endpoints) dimensions. See [ADR-028](ADR-028-Areas-Trades-Structured-Dimensions).

---

### Area Endpoints

Areas provide hierarchical spatial organization of the construction project. The area list is expected to remain small (fewer than ~100 areas) so no pagination is used. All area endpoints require authentication. Both admin and member roles can perform all area operations.

#### `GET /api/areas`

Returns all areas as a flat list sorted by `sort_order` ascending, then `name` ascending. The client builds the tree structure using `parentId` references.

**Auth required**: Yes

**Query parameters:**

| Parameter | Type   | Default | Description                                       |
| --------- | ------ | ------- | ------------------------------------------------- |
| `search`  | string | (none)  | Filter by name (case-insensitive substring match) |
| `include` | string | (none)  | Only the value `counts` (#2218, EPIC-21 contract 10): every area gains `counts`. Any other value → `400 VALIDATION_ERROR`. Combines with `search` |

**Response** (200 OK, without `include`):

```json
{
  "areas": [
    {
      "id": "area-ground",
      "name": "Ground Floor",
      "parentId": null,
      "color": "#3B82F6",
      "description": "Main living level",
      "sortOrder": 0,
      "createdAt": "2026-03-19T10:00:00.000Z",
      "updatedAt": "2026-03-19T10:00:00.000Z"
    },
    {
      "id": "area-kitchen",
      "name": "Kitchen",
      "parentId": "area-ground",
      "color": "#F59E0B",
      "description": null,
      "sortOrder": 0,
      "createdAt": "2026-03-19T10:00:00.000Z",
      "updatedAt": "2026-03-19T10:00:00.000Z"
    }
  ]
}
```

**Response type:**

```typescript
interface AreaResponse {
  id: string;
  name: string;
  parentId: string | null;
  color: string | null;
  description: string | null;
  sortOrder: number;
  createdAt: string;
  updatedAt: string;
}
```

With `include=counts` each element is an `AreaWithCounts` (`AreaResponse` plus `counts`, see EPIC-21
contract 10). 🔒

**Error responses:**

| HTTP Status | Error Code         | When                                     |
| ----------- | ------------------ | ---------------------------------------- |
| 400         | `VALIDATION_ERROR` | `include` is a value other than `counts` |
| 401         | `UNAUTHORIZED`     | No valid session                         |

---

#### `GET /api/areas/:id`

Returns a single area.

**Auth required**: Yes

**Path parameters:**

| Parameter | Type   | Description |
| --------- | ------ | ----------- |
| `id`      | string | Area UUID   |

**Response** (200 OK):

```json
{
  "area": {
    "id": "area-kitchen",
    "name": "Kitchen",
    "parentId": "area-ground",
    "color": "#F59E0B",
    "description": null,
    "sortOrder": 0,
    "createdAt": "2026-03-19T10:00:00.000Z",
    "updatedAt": "2026-03-19T10:00:00.000Z"
  }
}
```

**Error responses:**

| HTTP Status | Error Code     | When                   |
| ----------- | -------------- | ---------------------- |
| 401         | `UNAUTHORIZED` | No valid session       |
| 404         | `NOT_FOUND`    | Area ID does not exist |

---

#### `POST /api/areas`

Creates a new area.

**Auth required**: Yes

**Request body:**

```json
{
  "name": "Kitchen",
  "parentId": "area-ground",
  "color": "#F59E0B",
  "description": "Main kitchen area",
  "sortOrder": 0
}
```

| Field         | Type           | Required | Validation                                                         |
| ------------- | -------------- | -------- | ------------------------------------------------------------------ |
| `name`        | string         | Yes      | 1-200 characters. Must be unique among siblings under same parent. |
| `parentId`    | string \| null | No       | Must be a valid area UUID if provided. Default: null (top-level).  |
| `color`       | string \| null | No       | Hex color code matching `/^#[0-9A-Fa-f]{6}$/`, or null             |
| `description` | string \| null | No       | Max 2000 characters                                                |
| `sortOrder`   | integer        | No       | >= 0. Default (#2218): appended after its siblings, `MAX(sort_order) + 1` among areas with the same `parentId` (`IS NULL` at top level), or 0 when it has none |

**Response** (201 Created):

```json
{
  "area": {
    "id": "area-kitchen",
    "name": "Kitchen",
    "parentId": "area-ground",
    "color": "#F59E0B",
    "description": "Main kitchen area",
    "sortOrder": 0,
    "createdAt": "2026-03-19T10:00:00.000Z",
    "updatedAt": "2026-03-19T10:00:00.000Z"
  }
}
```

**Error responses:**

| HTTP Status | Error Code         | When                                                                   |
| ----------- | ------------------ | ---------------------------------------------------------------------- |
| 400         | `VALIDATION_ERROR` | Empty name, name too long, invalid color format, non-existent parentId |
| 401         | `UNAUTHORIZED`     | No valid session                                                       |
| 409         | `CONFLICT`         | An area with the same name already exists under the same parent        |

---

#### `PATCH /api/areas/:id`

Updates an area. All fields are optional; only provided fields are updated.

**Auth required**: Yes

**Path parameters:**

| Parameter | Type   | Description |
| --------- | ------ | ----------- |
| `id`      | string | Area UUID   |

**Request body** (at least one field required):

```json
{
  "name": "Updated Kitchen",
  "color": "#FFAA00"
}
```

| Field         | Type           | Validation                                                                     |
| ------------- | -------------- | ------------------------------------------------------------------------------ |
| `name`        | string         | 1-200 characters. Must be unique among siblings under the same parent.         |
| `parentId`    | string \| null | Valid area UUID or null. Cannot create circular references (self or ancestor). |
| `color`       | string \| null | Hex color code or null to clear                                                |
| `description` | string \| null | Max 2000 characters; null clears the field                                     |
| `sortOrder`   | integer        | >= 0                                                                           |

**Rules (#2218):** 🔒

- **Sibling names.** Whenever `name` **or** `parentId` changes, the (new) name is checked against the
  siblings under the (new) parent, case-insensitively (`LOWER()`, which folds ASCII letters only),
  excluding the area itself → `409 CONFLICT`. Before #2218 a `parentId`-only move skipped the check.
- **Move appends.** A `parentId` that differs from the stored one, sent without `sortOrder`, sets
  `sort_order` to `MAX(sort_order) + 1` among the new siblings (0 when there are none). With `sortOrder`
  the given value wins. A `parentId` equal to the stored one changes nothing.

**Response** (200 OK):

```json
{
  "area": {
    "id": "area-kitchen",
    "name": "Updated Kitchen",
    "parentId": "area-ground",
    "color": "#FFAA00",
    "description": "Main kitchen area",
    "sortOrder": 0,
    "createdAt": "2026-03-19T10:00:00.000Z",
    "updatedAt": "2026-03-19T11:00:00.000Z"
  }
}
```

**Error responses:**

| HTTP Status | Error Code         | When                                                                                   |
| ----------- | ------------------ | -------------------------------------------------------------------------------------- |
| 400         | `VALIDATION_ERROR` | Invalid fields, no fields provided, circular parentId reference, non-existent parentId |
| 401         | `UNAUTHORIZED`     | No valid session                                                                       |
| 404         | `NOT_FOUND`        | Area ID does not exist                                                                 |
| 409         | `CONFLICT`         | An area with the new name already exists under the same parent                         |

---

#### `DELETE /api/areas/:id`

Deletes an area. Fails with 409 Conflict if the area or any of its descendant areas are referenced by work items or household items.

**Auth required**: Yes

**Path parameters:**

| Parameter | Type   | Description |
| --------- | ------ | ----------- |
| `id`      | string | Area UUID   |

**Response** (200 OK, #2218; `204` before): `DeleteAreaResponse`, always with a token. 🔒

```json
{ "undo": { "token": "u_6f1c0d9e2a7b4c5d8e9f0a1b2c3d4e5f", "expiresAt": "2026-10-19T09:00:30.000Z" } }
```

`POST /api/undo/:token` restores the deleted subtree and the photos' area links (EPIC-21 contract 11 ›
Delete snapshots).

**Error responses:**

| HTTP Status | Error Code     | When                                                                |
| ----------- | -------------- | ------------------------------------------------------------------- |
| 401         | `UNAUTHORIZED` | No valid session                                                    |
| 404         | `NOT_FOUND`    | Area ID does not exist                                              |
| 409         | `AREA_IN_USE`  | Area or a descendant is referenced by work items or household items |

**Notes:**

- `AREA_IN_USE`: `details` is **not sent**: the error is raised with `suppressDetails` (#315 hardening), so its counts reach only the server log and the response carries `code` and `message` alone. Server-side counts (log only): `workItemCount`, `householdItemCount`.
- Deletion cascades to all descendant areas (via ON DELETE CASCADE on `parent_id`), but only if the entire subtree has no item references.
- The Areas index shows the blocked state **before** the user confirms, from the client roll-up of the
  `include=counts` totals (`workItems.total + householdItems.total` over the subtree, open or not, which
  is exactly the server's `AREA_IN_USE` condition). A `409 AREA_IN_USE` that still arrives (another user
  booked an item meanwhile) makes the page refetch the tree and switch the dialog to its blocked state.

---

#### `PATCH /api/areas/reorder`

Saves the order of one sibling group (implemented by #2218). Specified under Reference List Reorder › Areas: one sibling
group. 🔒

---

### Trade Endpoints

Trades provide flat craft/skill classification. Trades are assigned to vendors and transitively to work items via vendor assignment. The trade list is expected to remain small (fewer than ~50 trades) so no pagination is used. All trade endpoints require authentication. Both admin and member roles can perform all trade operations.

#### `GET /api/trades`

Returns all trades sorted by `sort_order` ascending, then `name` ascending. Each item carries
`vendorCount` (#2213), the number of companies whose `trade_id` is this trade; the Trades sheet shows it
("‹n› companies"), states it in the Merge dialog ("‹n› companies move to ‹kept trade›") and uses it to
show Delete as blocked before the user confirms. Clients that display trades A–Z by their translated
name sort client-side.

**Auth required**: Yes

**Query parameters:**

| Parameter | Type   | Default | Description                                       |
| --------- | ------ | ------- | ------------------------------------------------- |
| `search`  | string | (none)  | Filter by name (case-insensitive substring match) |

**Response** (200 OK):

```json
{
  "trades": [
    {
      "id": "trade-plumbing",
      "name": "Plumbing",
      "color": "#0EA5E9",
      "description": "Water supply, drainage, gas piping",
      "translationKey": "trades.plumbing",
      "sortOrder": 0,
      "createdAt": "2026-03-19T10:00:00.000Z",
      "updatedAt": "2026-03-19T10:00:00.000Z",
      "vendorCount": 3
    }
  ]
}
```

**Response type:**

```typescript
interface TradeResponse {
  id: string;
  name: string;
  color: string | null;
  description: string | null;
  translationKey: string | null; // built-in trades only; the client shows t(translationKey) with `name` as fallback
  sortOrder: number;
  createdAt: string;
  updatedAt: string;
}

// GET /api/trades items (#2213)
interface TradeListItem extends TradeResponse {
  vendorCount: number;
}

interface TradeListResponse {
  trades: TradeListItem[];
}
```

`color`, `description` and `sortOrder` stay in the data and the API, but since #2213 no view renders the
colour or description and no screen edits the three (Architecture › Areas & Trades).

**Error responses:**

| HTTP Status | Error Code     | When             |
| ----------- | -------------- | ---------------- |
| 401         | `UNAUTHORIZED` | No valid session |

---

#### `GET /api/trades/:id`

Returns a single trade.

**Auth required**: Yes

**Path parameters:**

| Parameter | Type   | Description |
| --------- | ------ | ----------- |
| `id`      | string | Trade UUID  |

**Response** (200 OK):

```json
{
  "trade": {
    "id": "trade-plumbing",
    "name": "Plumbing",
    "color": "#0EA5E9",
    "description": "Water supply, drainage, gas piping",
    "sortOrder": 0,
    "createdAt": "2026-03-19T10:00:00.000Z",
    "updatedAt": "2026-03-19T10:00:00.000Z"
  }
}
```

**Error responses:**

| HTTP Status | Error Code     | When                    |
| ----------- | -------------- | ----------------------- |
| 401         | `UNAUTHORIZED` | No valid session        |
| 404         | `NOT_FOUND`    | Trade ID does not exist |

---

#### `POST /api/trades`

Creates a new trade.

**Auth required**: Yes

**Request body:**

```json
{
  "name": "Custom Trade",
  "color": "#FF5733",
  "description": "Description of the trade",
  "sortOrder": 15
}
```

| Field         | Type           | Required | Validation                                             |
| ------------- | -------------- | -------- | ------------------------------------------------------ |
| `name`        | string         | Yes      | 1-200 characters. Must be unique (case-insensitive).   |
| `color`       | string \| null | No       | Hex color code matching `/^#[0-9A-Fa-f]{6}$/`, or null |
| `description` | string \| null | No       | Max 2000 characters                                    |
| `sortOrder`   | integer        | No       | >= 0. Default: 0                                       |

**Response** (201 Created):

```json
{
  "trade": {
    "id": "trade-uuid",
    "name": "Custom Trade",
    "color": "#FF5733",
    "description": "Description of the trade",
    "sortOrder": 15,
    "createdAt": "2026-03-19T10:00:00.000Z",
    "updatedAt": "2026-03-19T10:00:00.000Z"
  }
}
```

**Error responses:**

| HTTP Status | Error Code         | When                                                         |
| ----------- | ------------------ | ------------------------------------------------------------ |
| 400         | `VALIDATION_ERROR` | Empty name, name too long, invalid color format              |
| 401         | `UNAUTHORIZED`     | No valid session                                             |
| 409         | `CONFLICT`         | A trade with the same name already exists (case-insensitive) |

---

#### `PATCH /api/trades/:id`

Updates a trade. All fields are optional; only provided fields are updated.

**Auth required**: Yes

**Path parameters:**

| Parameter | Type   | Description |
| --------- | ------ | ----------- |
| `id`      | string | Trade UUID  |

**Request body** (at least one field required):

```json
{
  "name": "Updated Trade Name",
  "color": "#FFAA00"
}
```

| Field         | Type           | Validation                                           |
| ------------- | -------------- | ---------------------------------------------------- |
| `name`        | string         | 1-200 characters. Must be unique (case-insensitive). |
| `color`       | string \| null | Hex color code or null to clear                      |
| `description` | string \| null | Max 2000 characters; null clears the field           |
| `sortOrder`   | integer        | >= 0                                                 |

**Renaming a built-in trade (#2213).** When `name` is given and its trimmed value differs from the stored
`name` (case-sensitive), the server also sets `translation_key` to `NULL`, in the same `UPDATE`. Without
it the client keeps showing `t(translationKey)` and the rename has no visible effect in any locale. The
new name then shows as typed in every locale. A `name` equal to the stored one keeps the key. The same
rule applies to `PATCH /api/budget-categories/:id` and `PATCH /api/household-item-categories/:id`.

**Response** (200 OK):

```json
{
  "trade": {
    "id": "trade-plumbing",
    "name": "Updated Trade Name",
    "color": "#FFAA00",
    "description": "Water supply, drainage, gas piping",
    "sortOrder": 0,
    "createdAt": "2026-03-19T10:00:00.000Z",
    "updatedAt": "2026-03-19T11:00:00.000Z"
  }
}
```

**Error responses:**

| HTTP Status | Error Code         | When                                                        |
| ----------- | ------------------ | ----------------------------------------------------------- |
| 400         | `VALIDATION_ERROR` | Invalid fields or no fields provided                        |
| 401         | `UNAUTHORIZED`     | No valid session                                            |
| 404         | `NOT_FOUND`        | Trade ID does not exist                                     |
| 409         | `CONFLICT`         | A trade with the new name already exists (case-insensitive) |

---

#### `DELETE /api/trades/:id`

Deletes a trade. Fails with 409 Conflict if the trade is referenced by any vendors.

**Auth required**: Yes

**Path parameters:**

| Parameter | Type   | Description |
| --------- | ------ | ----------- |
| `id`      | string | Trade UUID  |

**Response** (204 No Content): Empty body.

**Error responses:**

| HTTP Status | Error Code     | When                           |
| ----------- | -------------- | ------------------------------ |
| 401         | `UNAUTHORIZED` | No valid session               |
| 404         | `NOT_FOUND`    | Trade ID does not exist        |
| 409         | `TRADE_IN_USE` | Trade is referenced by vendors |

**Notes:**

- `TRADE_IN_USE`: `details` is **not sent**: the error is raised with `suppressDetails` (#315 hardening), so its counts reach only the server log and the response carries `code` and `message` alone. Server-side counts (log only): `vendorCount`.
- Trades with no vendor references can be freely deleted.
- The Trades sheet shows Delete as blocked up front from the list's `vendorCount`; the `409` above stays
  the authority (another user may have assigned the trade since the list loaded). Trades have no
  `GET /api/delete-impact` entry (EPIC-21 contract 19): a delete that succeeds affects nothing else.

---

#### `POST /api/trades/:id/merge`

Merges the trade `:id` (the duplicate) into `targetTradeId` (the trade to keep), #2213: every company
whose `trade_id` is `:id` gets `targetTradeId`, then `:id` is deleted. Nothing else references
`trades` (`vendors.trade_id` is the only foreign key), so no data is lost. Not undoable (no snapshot,
no `undo` token); the confirm dialog states the consequence with the duplicate's `vendorCount`.

**Auth required**: Yes (member or admin)

**Path parameters:**

| Parameter | Type   | Description                         |
| --------- | ------ | ----------------------------------- |
| `id`      | string | Trade UUID of the trade to remove   |

**Request body:**

```json
{ "targetTradeId": "trade-electrical" }
```

| Field           | Type   | Required | Validation                                         |
| --------------- | ------ | -------- | -------------------------------------------------- |
| `targetTradeId` | string | Yes      | Non-empty; an existing trade; not equal to `:id`   |

**Behaviour.** One transaction:
1. `:id` must exist (`404`), `targetTradeId` must exist and differ from `:id` (`400`).
2. `UPDATE vendors SET trade_id = :targetTradeId, updated_at = :now WHERE trade_id = :id` (the moved
   companies' `updated_at` changes, like any edit of their trade).
3. `DELETE FROM trades WHERE id = :id`.

The kept trade's `name`, `translationKey`, `color`, `description` and `sortOrder` are unchanged.

**Response** (200 OK):

```json
{
  "trade": {
    "id": "trade-electrical",
    "name": "Electrical",
    "color": null,
    "description": null,
    "translationKey": "trades.electrical",
    "sortOrder": 1,
    "createdAt": "2026-03-19T10:00:00.000Z",
    "updatedAt": "2026-03-19T10:00:00.000Z",
    "vendorCount": 5
  },
  "movedVendorCount": 2
}
```

```typescript
interface TradeMergeRequest {
  targetTradeId: string;
}

interface TradeMergeResponse {
  trade: TradeListItem; // the kept trade, vendorCount after the merge
  movedVendorCount: number; // companies moved from :id (0 is valid)
}
```

**Error responses:**

| HTTP Status | Error Code         | When                                                                  |
| ----------- | ------------------ | --------------------------------------------------------------------- |
| 400         | `VALIDATION_ERROR` | `targetTradeId` missing or empty; equals `:id`; target trade does not exist |
| 401         | `UNAUTHORIZED`     | No valid session                                                      |
| 404         | `NOT_FOUND`        | Trade `:id` does not exist                                            |

A missing target is `400`, not `404`, matching how other bodies treat an unknown referenced id (e.g.
`tradeId` on `POST /api/vendors`). A second merge of the same `:id` (double submit) returns `404`.

---

### Note Endpoints

Notes are nested under work items. All note endpoints require the parent work item to exist.

#### `GET /api/work-items/:workItemId/notes`

Returns all notes for a work item, sorted by `created_at` descending (newest first).

**Auth required**: Yes

**Path parameters:**

| Parameter    | Type   | Description    |
| ------------ | ------ | -------------- |
| `workItemId` | string | Work item UUID |

**Response** (200 OK):

```json
{
  "notes": [
    {
      "id": "n1",
      "content": "Foundation concrete has cured successfully.",
      "createdBy": {
        "id": "550e8400-e29b-41d4-a716-446655440000",
        "displayName": "Admin User"
      },
      "createdAt": "2026-02-16T14:00:00.000Z",
      "updatedAt": "2026-02-16T14:00:00.000Z"
    }
  ]
}
```

The `createdBy` object contains `id` and `displayName` only (not the full user response). If the creating user has been deleted (SET NULL), `createdBy` is `null`.

**Error responses:**

| HTTP Status | Error Code     | When                        |
| ----------- | -------------- | --------------------------- |
| 401         | `UNAUTHORIZED` | No valid session            |
| 404         | `NOT_FOUND`    | Work item ID does not exist |

---

#### `POST /api/work-items/:workItemId/notes`

Adds a note to a work item. The `createdBy` is automatically set to the authenticated user.

**Auth required**: Yes

**Path parameters:**

| Parameter    | Type   | Description    |
| ------------ | ------ | -------------- |
| `workItemId` | string | Work item UUID |

**Request body:**

```json
{
  "content": "Foundation concrete has cured successfully."
}
```

| Field     | Type   | Required | Validation         |
| --------- | ------ | -------- | ------------------ |
| `content` | string | Yes      | 1-10000 characters |

**Response** (201 Created):

```json
{
  "id": "n1",
  "content": "Foundation concrete has cured successfully.",
  "createdBy": {
    "id": "550e8400-e29b-41d4-a716-446655440000",
    "displayName": "Admin User"
  },
  "createdAt": "2026-02-16T14:00:00.000Z",
  "updatedAt": "2026-02-16T14:00:00.000Z"
}
```

**Error responses:**

| HTTP Status | Error Code         | When                        |
| ----------- | ------------------ | --------------------------- |
| 400         | `VALIDATION_ERROR` | Empty content               |
| 401         | `UNAUTHORIZED`     | No valid session            |
| 404         | `NOT_FOUND`        | Work item ID does not exist |

---

#### `PATCH /api/work-items/:workItemId/notes/:noteId`

Updates a note's content. Only the note's author or an admin can edit a note.

**Auth required**: Yes

**Path parameters:**

| Parameter    | Type   | Description    |
| ------------ | ------ | -------------- |
| `workItemId` | string | Work item UUID |
| `noteId`     | string | Note UUID      |

**Request body:**

```json
{
  "content": "Updated note content."
}
```

| Field     | Type   | Required | Validation         |
| --------- | ------ | -------- | ------------------ |
| `content` | string | Yes      | 1-10000 characters |

**Response** (200 OK): Returns the updated note object.

**Error responses:**

| HTTP Status | Error Code         | When                                              |
| ----------- | ------------------ | ------------------------------------------------- |
| 400         | `VALIDATION_ERROR` | Empty content                                     |
| 401         | `UNAUTHORIZED`     | No valid session                                  |
| 403         | `FORBIDDEN`        | Non-admin user trying to edit another user's note |
| 404         | `NOT_FOUND`        | Work item or note does not exist                  |

---

#### `DELETE /api/work-items/:workItemId/notes/:noteId`

Deletes a note. Only the note's author or an admin can delete a note.

**Auth required**: Yes

**Path parameters:**

| Parameter    | Type   | Description    |
| ------------ | ------ | -------------- |
| `workItemId` | string | Work item UUID |
| `noteId`     | string | Note UUID      |

**Response** (204 No Content): Empty body.

**Error responses:**

| HTTP Status | Error Code     | When                                                |
| ----------- | -------------- | --------------------------------------------------- |
| 401         | `UNAUTHORIZED` | No valid session                                    |
| 403         | `FORBIDDEN`    | Non-admin user trying to delete another user's note |
| 404         | `NOT_FOUND`    | Work item or note does not exist                    |

---

### Subtask Endpoints

Subtasks are nested under work items. All subtask endpoints require the parent work item to exist.

#### `GET /api/work-items/:workItemId/subtasks`

Returns all subtasks for a work item, sorted by `sort_order` ascending.

**Auth required**: Yes

**Path parameters:**

| Parameter    | Type   | Description    |
| ------------ | ------ | -------------- |
| `workItemId` | string | Work item UUID |

**Response** (200 OK):

```json
{
  "subtasks": [
    {
      "id": "s1",
      "title": "Excavate site",
      "isCompleted": true,
      "sortOrder": 0,
      "createdAt": "2026-02-15T10:00:00.000Z",
      "updatedAt": "2026-02-16T08:00:00.000Z"
    },
    {
      "id": "s2",
      "title": "Pour concrete",
      "isCompleted": false,
      "sortOrder": 1,
      "createdAt": "2026-02-15T10:00:00.000Z",
      "updatedAt": "2026-02-15T10:00:00.000Z"
    }
  ]
}
```

**Error responses:**

| HTTP Status | Error Code     | When                        |
| ----------- | -------------- | --------------------------- |
| 401         | `UNAUTHORIZED` | No valid session            |
| 404         | `NOT_FOUND`    | Work item ID does not exist |

---

#### `POST /api/work-items/:workItemId/subtasks`

Adds a subtask to a work item. If `sortOrder` is not provided, the subtask is appended to the end (max sort_order + 1).

**Auth required**: Yes

**Path parameters:**

| Parameter    | Type   | Description    |
| ------------ | ------ | -------------- |
| `workItemId` | string | Work item UUID |

**Request body:**

```json
{
  "title": "Excavate site",
  "sortOrder": 0
}
```

| Field       | Type    | Required | Validation       |
| ----------- | ------- | -------- | ---------------- |
| `title`     | string  | Yes      | 1-500 characters |
| `sortOrder` | integer | No       | >= 0             |

**Response** (201 Created):

```json
{
  "id": "s1",
  "title": "Excavate site",
  "isCompleted": false,
  "sortOrder": 0,
  "createdAt": "2026-02-15T10:00:00.000Z",
  "updatedAt": "2026-02-15T10:00:00.000Z"
}
```

**Error responses:**

| HTTP Status | Error Code         | When                               |
| ----------- | ------------------ | ---------------------------------- |
| 400         | `VALIDATION_ERROR` | Empty title, non-integer sortOrder |
| 401         | `UNAUTHORIZED`     | No valid session                   |
| 404         | `NOT_FOUND`        | Work item ID does not exist        |

---

#### `PATCH /api/work-items/:workItemId/subtasks/:subtaskId`

Updates a subtask's title, completion status, and/or sort order.

**Auth required**: Yes

**Path parameters:**

| Parameter    | Type   | Description    |
| ------------ | ------ | -------------- |
| `workItemId` | string | Work item UUID |
| `subtaskId`  | string | Subtask UUID   |

**Request body** (at least one field required):

```json
{
  "title": "Updated subtask title",
  "isCompleted": true,
  "sortOrder": 2
}
```

| Field         | Type    | Validation       |
| ------------- | ------- | ---------------- |
| `title`       | string  | 1-500 characters |
| `isCompleted` | boolean | true or false    |
| `sortOrder`   | integer | >= 0             |

**Response** (200 OK): Returns the updated subtask object.

**Error responses:**

| HTTP Status | Error Code         | When                                 |
| ----------- | ------------------ | ------------------------------------ |
| 400         | `VALIDATION_ERROR` | Invalid fields or no fields provided |
| 401         | `UNAUTHORIZED`     | No valid session                     |
| 404         | `NOT_FOUND`        | Work item or subtask does not exist  |

---

#### `DELETE /api/work-items/:workItemId/subtasks/:subtaskId`

Deletes a subtask.

**Auth required**: Yes

**Path parameters:**

| Parameter    | Type   | Description    |
| ------------ | ------ | -------------- |
| `workItemId` | string | Work item UUID |
| `subtaskId`  | string | Subtask UUID   |

**Response** (204 No Content): Empty body.

**Error responses:**

| HTTP Status | Error Code     | When                                |
| ----------- | -------------- | ----------------------------------- |
| 401         | `UNAUTHORIZED` | No valid session                    |
| 404         | `NOT_FOUND`    | Work item or subtask does not exist |

---

#### `PATCH /api/work-items/:workItemId/subtasks/reorder`

Bulk reorders all subtasks for a work item. Accepts an ordered array of subtask IDs and updates the `sort_order` of each subtask to match the array index.

**Auth required**: Yes

**Path parameters:**

| Parameter    | Type   | Description    |
| ------------ | ------ | -------------- |
| `workItemId` | string | Work item UUID |

**Request body:**

```json
{
  "subtaskIds": ["s2", "s1", "s3"]
}
```

| Field        | Type     | Required | Validation                                                                                               |
| ------------ | -------- | -------- | -------------------------------------------------------------------------------------------------------- |
| `subtaskIds` | string[] | Yes      | Array of subtask UUIDs. Must contain ALL subtask IDs belonging to this work item (no subset reordering). |

Each subtask's `sort_order` is set to its index in the array (0-indexed). All subtask `updatedAt` timestamps are updated.

**Response** (200 OK):

```json
{
  "subtasks": [
    {
      "id": "s2",
      "title": "Pour concrete",
      "isCompleted": false,
      "sortOrder": 0,
      "createdAt": "...",
      "updatedAt": "..."
    },
    {
      "id": "s1",
      "title": "Excavate site",
      "isCompleted": true,
      "sortOrder": 1,
      "createdAt": "...",
      "updatedAt": "..."
    },
    {
      "id": "s3",
      "title": "Inspect foundation",
      "isCompleted": false,
      "sortOrder": 2,
      "createdAt": "...",
      "updatedAt": "..."
    }
  ]
}
```

**Error responses:**

| HTTP Status | Error Code         | When                                                                                                                                    |
| ----------- | ------------------ | --------------------------------------------------------------------------------------------------------------------------------------- |
| 400         | `VALIDATION_ERROR` | Empty array, any subtask ID does not belong to this work item, array does not contain all subtask IDs for this work item, duplicate IDs |
| 401         | `UNAUTHORIZED`     | No valid session                                                                                                                        |
| 404         | `NOT_FOUND`        | Work item ID does not exist                                                                                                             |

---

### Dependency Endpoints

Dependencies define predecessor/successor relationships between work items for scheduling.

#### `GET /api/work-items/:id/dependencies`

Returns both predecessors and successors for a work item.

**Auth required**: Yes

**Path parameters:**

| Parameter | Type   | Description    |
| --------- | ------ | -------------- |
| `id`      | string | Work item UUID |

**Response** (200 OK):

```json
{
  "predecessors": [
    {
      "workItem": {
        "id": "prev-item-id",
        "title": "Site Survey",
        "status": "completed",
        "startDate": "2026-02-20",
        "endDate": "2026-02-22",
        "actualStartDate": "2026-02-20",
        "actualEndDate": "2026-02-22",
        "durationDays": 2,
        "assignedUser": null,
        "assignedVendor": null,
        "area": null,
        "createdAt": "2026-02-10T10:00:00.000Z",
        "updatedAt": "2026-02-22T10:00:00.000Z"
      },
      "dependencyType": "finish_to_start",
      "leadLagDays": 0
    }
  ],
  "successors": [
    {
      "workItem": {
        "id": "next-item-id",
        "title": "Framing",
        "status": "not_started",
        "startDate": null,
        "endDate": null,
        "actualStartDate": null,
        "actualEndDate": null,
        "durationDays": null,
        "assignedUser": null,
        "assignedVendor": null,
        "area": null,
        "createdAt": "2026-02-10T10:00:00.000Z",
        "updatedAt": "2026-02-10T10:00:00.000Z"
      },
      "dependencyType": "finish_to_start",
      "leadLagDays": 0
    }
  ]
}
```

**Error responses:**

| HTTP Status | Error Code     | When                        |
| ----------- | -------------- | --------------------------- |
| 401         | `UNAUTHORIZED` | No valid session            |
| 404         | `NOT_FOUND`    | Work item ID does not exist |

---

#### `POST /api/work-items/:id/dependencies`

Adds a dependency to a work item. The work item identified by `:id` becomes the **successor** (it depends on `predecessorId`).

**Auth required**: Yes

**Path parameters:**

| Parameter | Type   | Description                                                         |
| --------- | ------ | ------------------------------------------------------------------- |
| `id`      | string | Successor work item UUID (the item that depends on the predecessor) |

**Request body:**

```json
{
  "predecessorId": "prev-item-id",
  "dependencyType": "finish_to_start",
  "leadLagDays": 3
}
```

| Field            | Type    | Required | Validation                                                                                                     |
| ---------------- | ------- | -------- | -------------------------------------------------------------------------------------------------------------- |
| `predecessorId`  | string  | Yes      | Must be a valid work item UUID, different from `:id`                                                           |
| `dependencyType` | string  | No       | One of: `finish_to_start`, `start_to_start`, `finish_to_finish`, `start_to_finish`. Default: `finish_to_start` |
| `leadLagDays`    | integer | No       | Lead (negative) or lag (positive) offset in days. Default: `0`                                                 |

**Circular dependency detection:** Before creating the dependency, the server performs a depth-first traversal of the dependency graph starting from the predecessor, following the successor direction. If the traversal reaches the current work item (`:id`), a cycle would be created and the request is rejected.

**Response** (201 Created):

```json
{
  "predecessorId": "prev-item-id",
  "successorId": "a1b2c3d4-e5f6-7890-abcd-ef1234567890",
  "dependencyType": "finish_to_start",
  "leadLagDays": 3
}
```

**Error responses:**

| HTTP Status | Error Code             | When                                                                                                                                                              |
| ----------- | ---------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 400         | `VALIDATION_ERROR`     | Missing predecessorId, self-referencing dependency (predecessorId === :id), invalid dependencyType                                                                |
| 401         | `UNAUTHORIZED`         | No valid session                                                                                                                                                  |
| 404         | `NOT_FOUND`            | Either work item (successor or predecessor) does not exist                                                                                                        |
| 409         | `CIRCULAR_DEPENDENCY`  | Adding this dependency would create a cycle. `details` is `{ cycle }` (array of work item IDs in the detected cycle) and nothing else; there is no `details.code` |
| 409         | `DUPLICATE_DEPENDENCY` | A dependency between these two work items already exists                                                                                                          |

---

#### `PATCH /api/work-items/:id/dependencies/:predecessorId`

Updates a dependency's properties (dependency type and/or lead/lag days).

**Auth required**: Yes

**Path parameters:**

| Parameter       | Type   | Description                |
| --------------- | ------ | -------------------------- |
| `id`            | string | Successor work item UUID   |
| `predecessorId` | string | Predecessor work item UUID |

**Request body** (at least one field required):

```json
{
  "dependencyType": "start_to_start",
  "leadLagDays": -2
}
```

| Field            | Type    | Validation                                                                         |
| ---------------- | ------- | ---------------------------------------------------------------------------------- |
| `dependencyType` | string  | One of: `finish_to_start`, `start_to_start`, `finish_to_finish`, `start_to_finish` |
| `leadLagDays`    | integer | Lead (negative) or lag (positive) offset in days                                   |

**Response** (200 OK):

```json
{
  "predecessorId": "prev-item-id",
  "successorId": "a1b2c3d4-e5f6-7890-abcd-ef1234567890",
  "dependencyType": "start_to_start",
  "leadLagDays": -2
}
```

**Error responses:**

| HTTP Status | Error Code         | When                                                            |
| ----------- | ------------------ | --------------------------------------------------------------- |
| 400         | `VALIDATION_ERROR` | No fields provided, invalid dependencyType                      |
| 401         | `UNAUTHORIZED`     | No valid session                                                |
| 404         | `NOT_FOUND`        | The dependency (this predecessor/successor pair) does not exist |

---

#### `DELETE /api/work-items/:id/dependencies/:predecessorId`

Removes a dependency from a work item.

**Auth required**: Yes

**Path parameters:**

| Parameter       | Type   | Description                |
| --------------- | ------ | -------------------------- |
| `id`            | string | Successor work item UUID   |
| `predecessorId` | string | Predecessor work item UUID |

**Response** (204 No Content): Empty body.

**Error responses:**

| HTTP Status | Error Code     | When                                                            |
| ----------- | -------------- | --------------------------------------------------------------- |
| 401         | `UNAUTHORIZED` | No valid session                                                |
| 404         | `NOT_FOUND`    | The dependency (this predecessor/successor pair) does not exist |

---

### Budget Line Endpoints

Budget lines are nested under work items. Each budget line represents a cost estimate or allocation with its own confidence level, optional vendor, budget category, and budget source. All budget line endpoints require the parent work item to exist. Budget lines are NOT paginated (a work item typically has fewer than ~20 budget lines).

#### `GET /api/work-items/:workItemId/budgets`

Returns all budget lines for a work item.

**Auth required**: Yes

**Path parameters:**

| Parameter    | Type   | Description    |
| ------------ | ------ | -------------- |
| `workItemId` | string | Work item UUID |

**Response** (200 OK):

```json
{
  "budgets": [
    {
      "id": "b1",
      "workItemId": "a1b2c3d4-e5f6-7890-abcd-ef1234567890",
      "description": "Foundation concrete materials",
      "plannedAmount": 8500.0,
      "confidence": "quote",
      "confidenceMargin": 0.05,
      "budgetCategory": {
        "id": "bc-materials",
        "name": "Materials",
        "description": "Raw materials and building supplies",
        "color": "#3B82F6",
        "sortOrder": 0,
        "createdAt": "2026-02-20T10:00:00.000Z",
        "updatedAt": "2026-02-20T10:00:00.000Z"
      },
      "budgetSource": {
        "id": "bs-1",
        "name": "ABC Bank Mortgage",
        "sourceType": "bank_loan"
      },
      "vendor": {
        "id": "v1",
        "name": "ABC Concrete",
        "trade": { "id": "trade-masonry", "name": "Masonry", "color": "#78716C" }
      },
      "actualCost": 2500.0,
      "actualCostPaid": 2500.0,
      "invoiceCount": 1,
      "createdBy": {
        "id": "550e8400-e29b-41d4-a716-446655440000",
        "displayName": "Admin User",
        "email": "admin@example.com"
      },
      "createdAt": "2026-02-15T10:00:00.000Z",
      "updatedAt": "2026-02-15T10:00:00.000Z"
    }
  ]
}
```

**Error responses:**

| HTTP Status | Error Code     | When                        |
| ----------- | -------------- | --------------------------- |
| 401         | `UNAUTHORIZED` | No valid session            |
| 404         | `NOT_FOUND`    | Work item ID does not exist |

---

#### `POST /api/work-items/:workItemId/budgets`

Creates a new budget line for a work item. The `createdBy` is automatically set to the authenticated user.

**Auth required**: Yes

**Path parameters:**

| Parameter    | Type   | Description    |
| ------------ | ------ | -------------- |
| `workItemId` | string | Work item UUID |

**Request body:**

```json
{
  "description": "Foundation concrete materials",
  "plannedAmount": 8500.0,
  "confidence": "quote",
  "budgetCategoryId": "bc-materials",
  "budgetSourceId": "bs-1",
  "vendorId": "v1"
}
```

| Field              | Type           | Required | Validation                                                                                   |
| ------------------ | -------------- | -------- | -------------------------------------------------------------------------------------------- |
| `description`      | string \| null | No       | Max 500 characters                                                                           |
| `plannedAmount`    | number         | Yes      | Must be >= 0                                                                                 |
| `confidence`       | string         | No       | One of: `own_estimate`, `professional_estimate`, `quote`, `invoice`. Default: `own_estimate` |
| `budgetCategoryId` | string \| null | No       | Must be a valid budget category UUID if provided                                             |
| `budgetSourceId`   | string \| null | No       | Must be a valid budget source UUID if provided                                               |
| `vendorId`         | string \| null | No       | Must be a valid vendor UUID if provided                                                      |

**Response** (201 Created):

```json
{
  "budget": {
    "id": "b1",
    "workItemId": "a1b2c3d4-e5f6-7890-abcd-ef1234567890",
    "description": "Foundation concrete materials",
    "plannedAmount": 8500.0,
    "confidence": "quote",
    "confidenceMargin": 0.05,
    "budgetCategory": {
      "id": "bc-materials",
      "name": "Materials",
      "description": "Raw materials and building supplies",
      "color": "#3B82F6",
      "sortOrder": 0,
      "createdAt": "2026-02-20T10:00:00.000Z",
      "updatedAt": "2026-02-20T10:00:00.000Z"
    },
    "budgetSource": {
      "id": "bs-1",
      "name": "ABC Bank Mortgage",
      "sourceType": "bank_loan"
    },
    "vendor": {
      "id": "v1",
      "name": "ABC Concrete",
      "trade": { "id": "trade-masonry", "name": "Masonry", "color": "#78716C" }
    },
    "actualCost": 0,
    "actualCostPaid": 0,
    "invoiceCount": 0,
    "createdBy": {
      "id": "550e8400-e29b-41d4-a716-446655440000",
      "displayName": "Admin User",
      "email": "admin@example.com"
    },
    "createdAt": "2026-02-20T14:00:00.000Z",
    "updatedAt": "2026-02-20T14:00:00.000Z"
  }
}
```

**Error responses:**

| HTTP Status | Error Code         | When                                                                                                                                          |
| ----------- | ------------------ | --------------------------------------------------------------------------------------------------------------------------------------------- |
| 400         | `VALIDATION_ERROR` | Missing plannedAmount, negative amount, invalid confidence value, non-existent budgetCategoryId/budgetSourceId/vendorId, description too long |
| 401         | `UNAUTHORIZED`     | No valid session                                                                                                                              |
| 404         | `NOT_FOUND`        | Work item ID does not exist                                                                                                                   |

---

#### `PATCH /api/work-items/:workItemId/budgets/:budgetId`

Updates a budget line. All fields are optional; only provided fields are updated. The `updatedAt` timestamp is set automatically. This endpoint supports same-table moves only (move within work items) — to move a budget line to a household item, use `PATCH /api/invoices/:invoiceId/budget-lines/:id` instead.

**Auth required**: Yes

**Path parameters:**

| Parameter    | Type   | Description      |
| ------------ | ------ | ---------------- |
| `workItemId` | string | Work item UUID   |
| `budgetId`   | string | Budget line UUID |

**Request body** (all fields optional, at least one required):

```json
{
  "description": "Updated description",
  "plannedAmount": 9000.0,
  "confidence": "invoice",
  "budgetCategoryId": "bc-materials",
  "budgetSourceId": null,
  "vendorId": "v1"
}
```

| Field              | Type           | Validation                                                          |
| ------------------ | -------------- | ------------------------------------------------------------------- |
| `description`      | string \| null | Max 500 characters; null clears the description                     |
| `plannedAmount`    | number         | Must be >= 0                                                        |
| `confidence`       | string         | One of: `own_estimate`, `professional_estimate`, `quote`, `invoice` |
| `budgetCategoryId` | string \| null | Valid budget category UUID or null to clear                         |
| `budgetSourceId`   | string \| null | Valid budget source UUID or null to clear                           |
| `vendorId`         | string \| null | Valid vendor UUID or null to clear                                  |

**Response** (200 OK):

Returns the updated `WorkItemBudgetLine` object wrapped in `{ "budget": ... }`.

**Error responses:**

| HTTP Status | Error Code         | When                                                                                                                                       |
| ----------- | ------------------ | ------------------------------------------------------------------------------------------------------------------------------------------ |
| 400         | `VALIDATION_ERROR` | No fields provided, negative amount, invalid confidence value, non-existent budgetCategoryId/budgetSourceId/vendorId, description too long |
| 401         | `UNAUTHORIZED`     | No valid session                                                                                                                           |
| 404         | `NOT_FOUND`        | Work item or budget line does not exist, or budget line does not belong to this work item                                                  |

**Notes:**

- Cross-table moves (work item to household item or vice versa) are not supported by this endpoint. Use `PATCH /api/invoices/:invoiceId/budget-lines/:id` to move budget lines between work items and household items.

---

#### `DELETE /api/work-items/:workItemId/budgets/:budgetId`

Deletes a budget line. Fails with 409 Conflict if the budget line has invoices linked to it.

**Auth required**: Yes

**Path parameters:**

| Parameter    | Type   | Description      |
| ------------ | ------ | ---------------- |
| `workItemId` | string | Work item UUID   |
| `budgetId`   | string | Budget line UUID |

**Response** (204 No Content): Empty body.

**Error responses:**

| HTTP Status | Error Code           | When                                                                                      |
| ----------- | -------------------- | ----------------------------------------------------------------------------------------- |
| 401         | `UNAUTHORIZED`       | No valid session                                                                          |
| 404         | `NOT_FOUND`          | Work item or budget line does not exist, or budget line does not belong to this work item |
| 409         | `BUDGET_LINE_IN_USE` | Budget line has linked invoices and cannot be deleted                                     |

**Notes:**

- `BUDGET_LINE_IN_USE`: `details` is **not sent**: the error is raised with `suppressDetails` (#315 hardening), so its counts reach only the server log and the response carries `code` and `message` alone. Server-side counts (log only): `invoiceCount`.
- Budget lines with no linked invoices can be freely deleted.
- The budget line must belong to the specified work item. If the budget line exists but belongs to a different work item, a 404 is returned.

---

#### `GET /api/work-items/:workItemId/subsidy-payback`

Returns the work item's share of every non-rejected grant linked to it, and the totals of the counted grants. Computed by the money engine (ADR-039, since #2228), so the figures equal the item's grant share on the budget overview and breakdown.

**Auth required**: Yes

**Path parameters:**

| Parameter    | Type   | Description    |
| ------------ | ------ | -------------- |
| `workItemId` | string | Work item UUID |

**Response** (200 OK):

```json
{
  "workItemId": "a1b2c3d4-e5f6-7890-abcd-ef1234567890",
  "minTotalPayback": 5400.0,
  "maxTotalPayback": 6600.0,
  "expectedTotalPayback": 6000.0,
  "subsidies": [
    {
      "subsidyProgramId": "sp-001",
      "name": "Grant A",
      "reductionType": "percentage",
      "reductionValue": 15,
      "minPayback": 5400.0,
      "maxPayback": 6600.0,
      "expectedPayback": 6000.0,
      "counted": true
    },
    {
      "subsidyProgramId": "sp-002",
      "name": "Grant B",
      "reductionType": "percentage",
      "reductionValue": 10,
      "minPayback": 3600.0,
      "maxPayback": 4400.0,
      "expectedPayback": 4000.0,
      "counted": false
    }
  ]
}
```

**Response type definitions:**

```typescript
interface WorkItemSubsidyPaybackResponse {
  workItemId: string;
  /** Σ minPayback of the counted (approved / received) grants: best scenario. */
  minTotalPayback: number;
  /** Σ maxPayback of the counted grants: worst scenario. */
  maxTotalPayback: number;
  /** Σ expectedPayback of the counted grants: expected scenario. */
  expectedTotalPayback: number;
  /** One entry per non-rejected linked grant, ordered by name, id. Empty when none is linked. */
  subsidies: WorkItemSubsidyPaybackEntry[];
}

/** = SubsidyPaybackEntry (shared/src/types/budget.ts) */
interface WorkItemSubsidyPaybackEntry {
  subsidyProgramId: string;
  name: string;
  reductionType: 'percentage' | 'fixed';
  reductionValue: number;
  /** The item's share in the best scenario. */
  minPayback: number;
  /** The item's share in the worst scenario. */
  maxPayback: number;
  /** The item's share in the expected scenario. */
  expectedPayback: number;
  /** true for approved / received grants; the totals count only these. */
  counted: boolean;
}
```

**Error responses:**

| HTTP Status | Error Code     | When                     |
| ----------- | -------------- | ------------------------ |
| 401         | `UNAUTHORIZED` | No valid session         |
| 404         | `NOT_FOUND`    | Work item does not exist |

**Notes** (rules: ADR-039 §2–§3, [EPIC-21 contract 2](#2-money-service-fields--implemented-2228-story-31-)):

- Every non-`rejected` grant linked to the item is listed. Only `approved` and `received` grants (`counted: true`) add to the totals; `eligible` and `applied` grants are listed with `counted: false` as possible grants.
- Each entry is the item's **pro-rata share** of the grant's project-wide payout: the grant is computed over all its linked items' eligible lines (category filter as before), **capped** at `maximum_amount`, then spread over those lines by cost (largest remainder in cents). The share therefore depends on the other items linked to the same grant.
- Line cost: a line linked to an invoice or offer (any status) costs its itemized amounts at face value in every scenario; an unlinked line costs its VAT-effective planned amount (net lines × `1 + VAT_RATE`), at the low (best) or high (worst) end of its confidence margin (own estimate ±20%, professional estimate ±10%, quote ±5%, invoice 0%).
- `minPayback` / `maxPayback` name the **best / worst scenarios**, not an order. For a capped grant the best-scenario share can be larger than the worst-scenario one, so `minPayback > maxPayback` (and `minTotalPayback > maxTotalPayback`) is possible.
- Legacy **fixed** grants are shown unchanged: per linked item, `reduction_value` is split equally over that item's eligible lines (largest remainder, ties by line id) and each part is capped at the line's cost in the scenario; the sum is the uncapped payout; `maximum_amount` (if set) caps the payout, spread over the lines weighted by their capped parts (largest remainder); a linked item with no eligible line pays 0. So an uncapped fixed grant gives an item `reductionValue` (less where its lines cost less), and an item with no eligible line gets 0 (before #2228 this endpoint showed the flat `reductionValue` for it).
- When no grant is linked to the item, all totals are 0 and `subsidies` is an empty array.

---

#### `GET /api/work-items/:workItemId/dependent-household-items`

Returns all household items that depend on this work item (via `household_item_deps`). This is the reverse direction of the `GET /api/household-items/:id/dependencies` endpoint. Not paginated.

**Auth required**: Yes

**Path parameters:**

| Parameter    | Type   | Description    |
| ------------ | ------ | -------------- |
| `workItemId` | string | Work item UUID |

**Response** (200 OK):

```json
{
  "householdItems": [
    {
      "id": "hi-001",
      "name": "Kitchen Faucet",
      "category": "hic-fixtures",
      "status": "ordered",
      "targetDeliveryDate": "2026-05-15",
      "earliestDeliveryDate": "2026-05-10",
      "latestDeliveryDate": "2026-05-20"
    }
  ]
}
```

**Response type definitions:**

```typescript
interface WorkItemDependentHouseholdItemsResponse {
  householdItems: WorkItemLinkedHouseholdItemSummary[];
}

interface WorkItemLinkedHouseholdItemSummary {
  id: string;
  name: string;
  category: HouseholdItemCategory;
  status: HouseholdItemStatus;
  targetDeliveryDate: string | null; // Computed by scheduling engine from constraints & dependencies
  earliestDeliveryDate: string | null; // User-editable constraint
  latestDeliveryDate: string | null; // User-editable constraint
}
```

**Error responses:**

| HTTP Status | Error Code     | When                     |
| ----------- | -------------- | ------------------------ |
| 401         | `UNAUTHORIZED` | No valid session         |
| 404         | `NOT_FOUND`    | Work item does not exist |

**Notes:**

- Returns an empty array when no household items depend on this work item.
- The response shape is a lightweight summary (no vendor, area, quantity, or budget info). Use `GET /api/household-items/:id` for full details on a specific household item.

---

## EPIC-05: Budget Management

Budget management endpoints for tracking construction costs, vendors, invoices, financing sources, and subsidy programs. All endpoints in this section require authentication. Both admin and member roles can perform all budget operations (no role restriction).

### Budget Category Response Shape

```typescript
interface BudgetCategoryResponse {
  id: string;
  name: string;
  description: string | null;
  color: string | null;
  sortOrder: number;
  createdAt: string; // ISO 8601
  updatedAt: string; // ISO 8601
}
```

---

### Budget Category Endpoints

Budget categories are a small, finite collection (typically 10-20 items). They are NOT paginated.

#### `GET /api/budget-categories`

Returns all budget categories sorted by `sort_order` ascending, then `name` ascending (#2215: the
`name` tie-break makes the order deterministic when rows share a `sort_order`).

**Auth required**: Yes

**Response** (200 OK):

```json
{
  "categories": [
    {
      "id": "bc-materials",
      "name": "Materials",
      "description": "Raw materials and building supplies",
      "color": "#3B82F6",
      "sortOrder": 0,
      "createdAt": "2026-02-20T10:00:00.000Z",
      "updatedAt": "2026-02-20T10:00:00.000Z"
    },
    {
      "id": "bc-labor",
      "name": "Labor",
      "description": "Contractor and worker labor costs",
      "color": "#EF4444",
      "sortOrder": 1,
      "createdAt": "2026-02-20T10:00:00.000Z",
      "updatedAt": "2026-02-20T10:00:00.000Z"
    }
  ]
}
```

**Error responses:**

| HTTP Status | Error Code     | When             |
| ----------- | -------------- | ---------------- |
| 401         | `UNAUTHORIZED` | No valid session |

---

#### `POST /api/budget-categories`

Creates a new budget category.

**Auth required**: Yes

**Request body:**

```json
{
  "name": "Appliances",
  "description": "Kitchen and household appliances",
  "color": "#F472B6",
  "sortOrder": 10
}
```

| Field         | Type    | Required | Validation                                             |
| ------------- | ------- | -------- | ------------------------------------------------------ |
| `name`        | string  | Yes      | 1-100 characters. Must be unique (case-insensitive).   |
| `description` | string  | No       | Max 500 characters.                                    |
| `color`       | string  | No       | Hex color code matching `/^#[0-9A-Fa-f]{6}$/`, or null |
| `sortOrder`   | integer | No       | >= 0. Default: appended (see below)                    |

**Default position (#2215).** When `sortOrder` is omitted the new category is appended:
`sort_order = MAX(sort_order) + 1` over the list (0 when the list is empty). Before #2215 the default
was `0`, which put a new row at the top among the rows sharing `0`.

**Response** (201 Created):

```json
{
  "budgetCategory": {
    "id": "a1b2c3d4-e5f6-7890-abcd-ef1234567890",
    "name": "Appliances",
    "description": "Kitchen and household appliances",
    "color": "#F472B6",
    "translationKey": null,
    "sortOrder": 10,
    "createdAt": "2026-02-20T14:00:00.000Z",
    "updatedAt": "2026-02-20T14:00:00.000Z"
  }
}
```

**Error responses:**

| HTTP Status | Error Code         | When                                                                                      |
| ----------- | ------------------ | ----------------------------------------------------------------------------------------- |
| 400         | `VALIDATION_ERROR` | Empty name, name too long, description too long, invalid color format, negative sortOrder |
| 401         | `UNAUTHORIZED`     | No valid session                                                                          |
| 409         | `CONFLICT`         | A category with the same name already exists (case-insensitive)                           |

---

#### `PATCH /api/budget-categories/reorder`

Saves the whole order of the list in one request (#2215). Body `{ "ids": string[] }` with every id of the
list exactly once; `200 OK` with `{ "categories": [...] }` in the new order; `409 REORDER_SET_MISMATCH` when the
ids are not exactly the current set. Full specification: [Reference List Reorder](#reference-list-reorder).

---

#### `GET /api/budget-categories/:id`

Returns a single budget category.

**Auth required**: Yes

**Path parameters:**

| Parameter | Type   | Description          |
| --------- | ------ | -------------------- |
| `id`      | string | Budget category UUID |

**Response** (200 OK):

```json
{
  "budgetCategory": {
    "id": "bc-materials",
    "name": "Materials",
    "description": "Raw materials and building supplies",
    "color": "#3B82F6",
    "translationKey": "budgetCategories.materials",
    "sortOrder": 0,
    "createdAt": "2026-02-20T10:00:00.000Z",
    "updatedAt": "2026-02-20T10:00:00.000Z"
  }
}
```

**Error responses:**

| HTTP Status | Error Code     | When                              |
| ----------- | -------------- | --------------------------------- |
| 401         | `UNAUTHORIZED` | No valid session                  |
| 404         | `NOT_FOUND`    | Budget category ID does not exist |

---

#### `PATCH /api/budget-categories/:id`

Updates a budget category's name, description, color, and/or sort order.

**Auth required**: Yes

**Path parameters:**

| Parameter | Type   | Description          |
| --------- | ------ | -------------------- |
| `id`      | string | Budget category UUID |

**Request body** (at least one field required):

```json
{
  "name": "Building Materials",
  "description": "Updated description",
  "color": "#2563EB",
  "sortOrder": 0
}
```

| Field         | Type           | Validation                                           |
| ------------- | -------------- | ---------------------------------------------------- |
| `name`        | string         | 1-100 characters. Must be unique (case-insensitive). |
| `description` | string \| null | Max 500 characters; null clears the description      |
| `color`       | string \| null | Hex color code or null to clear                      |
| `sortOrder`   | integer        | >= 0                                                 |

**Renaming a built-in category (#2213).** Same rule as `PATCH /api/trades/:id`: when `name` is given and
its trimmed value differs from the stored `name` (case-sensitive), the server sets `translation_key` to
`NULL` in the same `UPDATE`, so the typed name shows in every locale. A `name` equal to the stored one
keeps the key.

**Response** (200 OK):

```json
{
  "budgetCategory": {
    "id": "bc-materials",
    "name": "Building Materials",
    "description": "Updated description",
    "color": "#2563EB",
    "translationKey": null,
    "sortOrder": 0,
    "createdAt": "2026-02-20T10:00:00.000Z",
    "updatedAt": "2026-02-20T15:00:00.000Z"
  }
}
```

**Error responses:**

| HTTP Status | Error Code         | When                                                           |
| ----------- | ------------------ | -------------------------------------------------------------- |
| 400         | `VALIDATION_ERROR` | Invalid fields or no fields provided                           |
| 401         | `UNAUTHORIZED`     | No valid session                                               |
| 404         | `NOT_FOUND`        | Budget category ID does not exist                              |
| 409         | `CONFLICT`         | A category with the new name already exists (case-insensitive) |

---

#### `DELETE /api/budget-categories/:id`

Deletes a budget category. Fails with 409 Conflict if the category is referenced by work item budget lines (via `work_item_budgets.budget_category_id`), by household item budget lines (via `household_item_budgets.budget_category_id`) or by subsidy programs (via `subsidy_program_categories`).

**Auth required**: Yes

**Path parameters:**

| Parameter | Type   | Description          |
| --------- | ------ | -------------------- |
| `id`      | string | Budget category UUID |

**Response** (204 No Content): Empty body.

**Error responses:**

| HTTP Status | Error Code        | When                                                                             |
| ----------- | ----------------- | -------------------------------------------------------------------------------- |
| 401         | `UNAUTHORIZED`    | No valid session                                                                 |
| 404         | `NOT_FOUND`       | Budget category ID does not exist                                                |
| 409         | `CATEGORY_IN_USE` | Category is referenced by budget lines or subsidy programs and cannot be deleted |

**Notes:**

- `CATEGORY_IN_USE`: `details` is **not sent**: the error is raised with `suppressDetails` (#315 hardening), so its counts reach only the server log and the response carries `code` and `message` alone. Server-side counts (log only): `subsidyProgramCount`, `budgetLineCount`, `householdBudgetCount`.

---

### Vendor Response Shapes

**Vendor summary** (used in list responses):

```typescript
interface VendorResponse {
  id: string;
  name: string;
  trade: TradeSummary | null;
  phone: string | null;
  email: string | null;
  address: string | null;
  notes: string | null;
  createdBy: UserSummary | null;
  createdAt: string; // ISO 8601
  updatedAt: string; // ISO 8601
}
```

**Vendor detail** (used in single-item responses, adds computed fields):

```typescript
interface VendorDetailResponse extends VendorResponse {
  invoiceCount: number;
  outstandingBalance: number;
}
```

**Notes on computed fields:**

- `invoiceCount` is the total number of invoices for this vendor (all statuses).
- `outstandingBalance` is ADR-039 "Still to pay": pending invoices minus their non-refund progress payments, plus pending progress payments (also on offers). Paid and claimed (submitted) invoices never count. Uses the same helper as the Invoices page open-payable figure. Returns `0` if nothing is left to pay. (changed in #2194, D-06; previously summed `pending` + `claimed` invoice amounts)

---

### Vendor Endpoints

Vendors/contractors are a core budget management entity. The vendor list may grow to dozens of entries for a large construction project, so pagination is used. All vendor endpoints require authentication. Both admin and member roles can perform all vendor operations (no role restriction).

#### `GET /api/vendors`

Returns a paginated, searchable list of vendors (companies) sorted by name ascending. The Companies
list (`/companies`, story 1.7, #2213) reads it.

**Auth required**: Yes

**Query parameters:**

| Parameter   | Type    | Default | Description                                                                                       |
| ----------- | ------- | ------- | ------------------------------------------------------------------------------------------------- |
| `page`      | integer | `1`     | Page number (1-indexed)                                                                           |
| `pageSize`  | integer | `25`    | Items per page (max 100)                                                                          |
| `q`         | string  | (none)  | Folded search over the company and its contact persons (see **Search** below). At most 500 characters before trimming (`SEARCH_QUERY_RAW_MAX_LENGTH`), else `400 VALIDATION_ERROR` (#2213) |
| `tradeIds`  | string  | (none)  | Comma-separated trade ids the client matched `q` against by translated name; ORed into the `q` match (see **Trade ids** below). Ignored without a non-empty `q` |
| `tradeId`   | string  | (none)  | Filter by trade UUID. An unknown id is not an error; it matches no company. Combines with `q` (AND) |
| `sortBy`    | string  | `name`  | Sort field. One of: `name`, `trade`, `last_on_site`, `created_at`, `updated_at`                   |
| `sortOrder` | string  | `asc`   | Sort direction: `asc` or `desc`                                                                   |

**Search (`q`, #2213).** The list uses the same matcher as the `vendor` group of `GET /api/search`
(EPIC-21 contract 6), with one field list shared by both, so a company the command search finds for a
text is also in the list for that text. After trimming, an empty `q` is no filter. A company matches when
`fold(q)` is a substring of `fold()` of any of: its name, its trade's stored `name`, its phone, its e-mail,
or the name, phone or e-mail of any of its contact persons. When `q` holds at least 3 digits, it also
matches when `digits(q)` is a substring of `digits()` of the company's phone or of any contact person's
phone, so a digit run typed without spaces or separators finds a number stored with them. `fold`/`digits` are the SQL functions in Architecture › SQL
functions (ä/ae, ö/oe, ü/ue, ß/ss and case fold alike); the client does no folding. `q` filters only;
it does not change the sort (no relevance rank, unlike `/api/search`). The trade text matched is the
stored `trades.name`; translated names are covered by `tradeIds`.

**Trade ids (`tradeIds`, #2213).** The translated display name of a built-in trade (`t(translationKey)`)
exists only in the client, so the server cannot match it. The client therefore folds the typed text with
`foldSearchText` and compares it (substring) with the folded display name of every trade it holds
(`useTrades`), and sends the ids of the trades that match as `tradeIds`. The server then treats a company
as matching `q` when the text match above holds **or** `vendors.trade_id IN (tradeIds)`. Rules (shared with
`GET /api/search`, one parser):

- Comma-separated; entries trimmed, empties dropped, duplicates removed. Absent or empty = no trade term.
- At most **50** entries after de-duplication and each 1–64 characters; otherwise `400 VALIDATION_ERROR`
  with `details.tradeIds`. (Trades are a small list, see Trade Endpoints; 50 bounds the `IN (…)` list.)
- Ids are bound parameters. Unknown ids are **ignored** (they match no company); no existence check, no
  error.
- Only used together with a non-empty `q`. It widens the text match; it never filters on its own.
  `tradeId` stays the filter and still combines with AND, so `tradeId=A&q=x&tradeIds=B` returns companies
  of trade A that match `x` by text (`B` can't add any, since they are not in A).
- The client sends it whenever at least one trade matches; an English stored name matching twice (text
  and id) is harmless.

**Sort.** `last_on_site` sorts by `lastOnSite`; companies without one come **last in both directions**.
Every sort breaks ties by `name` ascending, then `id` ascending, so paging is stable.

**Response** (200 OK):

```json
{
  "vendors": [
    {
      "id": "v1",
      "name": "ABC Plumbing",
      "trade": { "id": "trade-plumbing", "name": "Plumbing", "color": "#0EA5E9" },
      "phone": "+1-555-0100",
      "email": "info@abcplumbing.com",
      "address": "123 Main St, Springfield",
      "notes": "Licensed and insured",
      "firstContactPhone": null,
      "contactCount": 2,
      "lastOnSite": "2026-02-18",
      "createdBy": {
        "id": "550e8400-e29b-41d4-a716-446655440000",
        "displayName": "Admin User",
        "email": "admin@example.com"
      },
      "createdAt": "2026-02-20T10:00:00.000Z",
      "updatedAt": "2026-02-20T10:00:00.000Z"
    }
  ],
  "pagination": {
    "page": 1,
    "pageSize": 25,
    "totalItems": 1,
    "totalPages": 1
  }
}
```

`firstContactPhone` (string | null): phone of the first contact person (by creation order) with a non-blank phone; `null` when none has one. List endpoint only. The UI shows it when the vendor has no phone of its own (a `phone` that is `null` or blank after trimming).

List-only fields (`VendorListItem`, `shared/src/types/vendor.ts`; story 1.7, #2213; always sent by this endpoint, optional in the type like `firstContactPhone`):

| Field          | Type             | Meaning |
| -------------- | ---------------- | ------- |
| `contactCount` | number           | Number of contact persons (`vendor_contacts` rows) of the company. `0` when none |
| `lastOnSite`   | string \| null   | `YYYY-MM-DD`: the latest `entry_date` of a **saved** (`status = 'saved'`) `daily_log` diary entry whose `metadata.vendorId` is this company; `null` when there is none |

`lastOnSite` source: `daily_log` is the only diary entry type that links a company (`DailyLogMetadata.vendorId`,
validated against `vendors` on write). `delivery` entries carry the supplier as free text (`metadata.vendor`),
which links nothing and is not used; drafts and automatic entries never count. The date is taken as
stored (no cap at today). Computed in SQL (`MAX(entry_date)` grouped by `json_extract(metadata, '$.vendorId')`, joined to
`vendors`) so `sortBy=last_on_site` sorts before paging; no index or schema change, a scan of the
`daily_log` rows is cheap at this scale.
Work-item actual dates are deliberately **not** a fallback: a task's actual start or end says when work was
recorded as started or done, not that the company was on site, and mixing the two would make the column
mean two things.

**Error responses:**

| HTTP Status | Error Code         | When                                                                      |
| ----------- | ------------------ | ------------------------------------------------------------------------- |
| 400         | `VALIDATION_ERROR` | Invalid query parameters (e.g., page < 1, pageSize > 100, invalid sortBy) |
| 401         | `UNAUTHORIZED`     | No valid session                                                          |

---

#### `POST /api/vendors`

Creates a new vendor.

**Auth required**: Yes

**Request body:**

```json
{
  "name": "ABC Plumbing",
  "tradeId": "trade-plumbing",
  "phone": "+1-555-0100",
  "email": "info@abcplumbing.com",
  "address": "123 Main St, Springfield",
  "notes": "Licensed and insured"
}
```

| Field     | Type   | Required | Validation                                          |
| --------- | ------ | -------- | --------------------------------------------------- |
| `name`    | string | Yes      | 1-200 characters                                    |
| `tradeId` | string | No       | Must be a valid trade UUID                          |
| `phone`   | string | No       | Max 50 characters                                   |
| `email`   | string | No       | Max 255 characters. Valid email format if provided. |
| `address` | string | No       | Max 500 characters                                  |
| `notes`   | string | No       | Max 10000 characters                                |

The `createdBy` field is automatically set to the authenticated user's ID.

**Response** (201 Created):

```json
{
  "vendor": {
    "id": "v1",
    "name": "ABC Plumbing",
    "trade": { "id": "trade-plumbing", "name": "Plumbing", "color": "#0EA5E9" },
    "phone": "+1-555-0100",
    "email": "info@abcplumbing.com",
    "address": "123 Main St, Springfield",
    "notes": "Licensed and insured",
    "createdBy": {
      "id": "550e8400-e29b-41d4-a716-446655440000",
      "displayName": "Admin User",
      "email": "admin@example.com"
    },
    "createdAt": "2026-02-20T14:00:00.000Z",
    "updatedAt": "2026-02-20T14:00:00.000Z"
  }
}
```

**Error responses:**

| HTTP Status | Error Code         | When                                                                           |
| ----------- | ------------------ | ------------------------------------------------------------------------------ |
| 400         | `VALIDATION_ERROR` | Empty name, name too long, invalid email format, other field length violations |
| 401         | `UNAUTHORIZED`     | No valid session                                                               |

---

#### `GET /api/vendors/:id`

Returns a single vendor with full details including computed invoice statistics.

**Auth required**: Yes

**Path parameters:**

| Parameter | Type   | Description |
| --------- | ------ | ----------- |
| `id`      | string | Vendor UUID |

**Response** (200 OK):

```json
{
  "vendor": {
    "id": "v1",
    "name": "ABC Plumbing",
    "trade": { "id": "trade-plumbing", "name": "Plumbing", "color": "#0EA5E9" },
    "phone": "+1-555-0100",
    "email": "info@abcplumbing.com",
    "address": "123 Main St, Springfield",
    "notes": "Licensed and insured",
    "createdBy": {
      "id": "550e8400-e29b-41d4-a716-446655440000",
      "displayName": "Admin User",
      "email": "admin@example.com"
    },
    "invoiceCount": 3,
    "outstandingBalance": 4500.0,
    "createdAt": "2026-02-20T10:00:00.000Z",
    "updatedAt": "2026-02-20T10:00:00.000Z"
  }
}
```

**Error responses:**

| HTTP Status | Error Code     | When                     |
| ----------- | -------------- | ------------------------ |
| 401         | `UNAUTHORIZED` | No valid session         |
| 404         | `NOT_FOUND`    | Vendor ID does not exist |

---

#### `PATCH /api/vendors/:id`

Updates a vendor's information. All fields are optional; only provided fields are updated. The `updatedAt` timestamp is set automatically.

**Auth required**: Yes

**Path parameters:**

| Parameter | Type   | Description |
| --------- | ------ | ----------- |
| `id`      | string | Vendor UUID |

**Request body** (all fields optional, at least one required):

```json
{
  "name": "ABC Plumbing Co.",
  "tradeId": "trade-hvac",
  "phone": "+1-555-0101",
  "email": "contact@abcplumbing.com",
  "address": "456 Oak Ave, Springfield",
  "notes": "Updated notes"
}
```

| Field     | Type           | Validation                                                                 |
| --------- | -------------- | -------------------------------------------------------------------------- |
| `name`    | string         | 1-200 characters                                                           |
| `tradeId` | string \| null | Valid trade UUID or null to clear                                          |
| `phone`   | string \| null | Max 50 characters; null clears the field                                   |
| `email`   | string \| null | Max 255 characters. Valid email format if provided. null clears the field. |
| `address` | string \| null | Max 500 characters; null clears the field                                  |
| `notes`   | string \| null | Max 10000 characters; null clears the field                                |

**Response** (200 OK):

```json
{
  "vendor": {
    "id": "v1",
    "name": "ABC Plumbing Co.",
    "trade": { "id": "trade-hvac", "name": "HVAC", "color": "#8B5CF6" },
    "phone": "+1-555-0101",
    "email": "contact@abcplumbing.com",
    "address": "456 Oak Ave, Springfield",
    "notes": "Updated notes",
    "createdBy": {
      "id": "550e8400-e29b-41d4-a716-446655440000",
      "displayName": "Admin User",
      "email": "admin@example.com"
    },
    "invoiceCount": 3,
    "outstandingBalance": 4500.0,
    "createdAt": "2026-02-20T10:00:00.000Z",
    "updatedAt": "2026-02-20T15:00:00.000Z"
  }
}
```

**Error responses:**

| HTTP Status | Error Code         | When                                 |
| ----------- | ------------------ | ------------------------------------ |
| 400         | `VALIDATION_ERROR` | Invalid fields or no fields provided |
| 401         | `UNAUTHORIZED`     | No valid session                     |
| 404         | `NOT_FOUND`        | Vendor ID does not exist             |

---

#### `DELETE /api/vendors/:id`

Deletes a vendor. Fails with 409 Conflict if the vendor has invoices or is referenced by work item budget lines (via `work_item_budgets.vendor_id`).

**Auth required**: Yes

**Path parameters:**

| Parameter | Type   | Description |
| --------- | ------ | ----------- |
| `id`      | string | Vendor UUID |

**Response** (204 No Content): Empty body.

**Error responses:**

| HTTP Status | Error Code      | When                                                                       |
| ----------- | --------------- | -------------------------------------------------------------------------- |
| 401         | `UNAUTHORIZED`  | No valid session                                                           |
| 404         | `NOT_FOUND`     | Vendor ID does not exist                                                   |
| 409         | `VENDOR_IN_USE` | Vendor has invoices or is referenced by budget lines and cannot be deleted |

**Notes:**

- `VENDOR_IN_USE`: `details` is **not sent**: the error is raised with `suppressDetails` (#315 hardening), so its counts reach only the server log and the response carries `code` and `message` alone. Server-side counts (log only): `invoiceCount`, `budgetLineCount`.
- Vendors with no invoices and no budget line references can be freely deleted.

---

### Invoice Response Shape

```typescript
type InvoiceStatus = 'pending' | 'paid' | 'claimed';
type InvoiceDepositStatus = 'pending' | 'paid' | 'claimed';
type InvoiceDepositEntryType = 'deposit' | 'refund';

interface InvoiceBudgetLineSummary {
  id: string; // invoice_budget_lines.id
  workItemBudgetId: string | null;
  householdItemBudgetId: string | null;
  itemizedAmount: number;
  budgetLineDescription: string | null; // from the linked budget line
  categoryName: string | null; // from the linked budget line's category
  categoryColor: string | null;
  plannedAmount: number; // from the linked budget line
}

interface InvoiceDeposit {
  id: string;
  invoiceId: string;
  amount: number; // > 0
  dueDate: string; // YYYY-MM-DD
  paidDate: string | null; // YYYY-MM-DD when status is paid or claimed
  claimedDate: string | null; // YYYY-MM-DD when status is claimed
  description: string | null; // max 500 chars
  status: InvoiceDepositStatus;
  entryType: InvoiceDepositEntryType; // 'deposit' | 'refund', default 'deposit', immutable after creation (Story #1876)
  budgetSourceId: string | null; // Story #1891: optional direct link to a budget source; tagged deposits contribute 100% to their source
  createdBy: UserSummary | null;
  createdAt: string; // ISO 8601 datetime
  updatedAt: string; // ISO 8601 datetime
}

interface InvoiceResponse {
  id: string;
  vendorId: string;
  vendorName: string; // Resolved from vendors table
  invoiceNumber: string | null;
  amount: number;
  date: string; // ISO 8601 date (YYYY-MM-DD)
  dueDate: string | null; // ISO 8601 date
  status: InvoiceStatus;
  notes: string | null;
  budgetLines: InvoiceBudgetLineSummary[]; // Linked budget lines with itemized amounts
  remainingAmount: number; // amount - SUM(budgetLines[].itemizedAmount)
  deposits: InvoiceDeposit[]; // ordered by dueDate ASC, createdAt ASC
  finalPaymentAmount: number; // amount - SUM(deposits[].amount), >= 0
  openAmount?: number; // Story #2046: only present on GET /api/invoices rows when openOnly=true
  createdBy: UserSummary | null;
  createdAt: string; // ISO 8601
  updatedAt: string; // ISO 8601
}
```

**Notes on `budgetLines` and `remainingAmount`:**

- `budgetLines` is always included in invoice responses (empty array if no budget lines are linked).
- `remainingAmount` is computed server-side: `invoice.amount - SUM(budgetLines[].itemizedAmount)`. It represents the portion of the invoice not yet attributed to any budget line.
- The previous `workItemBudgetId` field has been removed from the invoice response (EPIC-15). Budget line linkage is now exclusively managed through the `invoice_budget_lines` junction table.

**Notes on `deposits` and `finalPaymentAmount`:**

- `deposits` is ordered by `dueDate` ascending, then `createdAt` ascending. In list responses (`GET /api/vendors/:vendorId/invoices`), this field is always an empty array. On `GET /api/invoices`, it is also always an empty array **except** when `openOnly=true` (Story #2046), in which case it is populated with the invoice's full deposit list (not filtered to pending — see the `openOnly` note above). In all cases `finalPaymentAmount` is refund-aware (computed from the full deposits data) regardless of whether `deposits` itself is populated.
- `finalPaymentAmount` is computed server-side: `invoice.amount - Σ(deposit-type entries) - Σ(refund-type entries where status is paid or claimed)`. It represents the amount still awaiting payment after all deposit installments and received refunds. With no refund entries, this is identical to the pre-refund formula. `openAmount` (Story #2046, see the `openOnly` note above) is a separate, additive figure — it is not a replacement for `finalPaymentAmount`.

**Notes on invoice status:**

- `pending`: Invoice received, payment not yet made (default)
- `paid`: Payment has been completed
- `claimed`: Invoice has been submitted for reimbursement (e.g., to a subsidy program or financing source)
- `quotation`: A quote, not yet a bill. It is converted into the final invoice in place (new amount, lines and status `pending` or `paid`) with `POST /api/invoices/:invoiceId/convert-quotation` (Story #2107). `paid` is only a status: the invoice records no payment date.

The previous `overdue` status has been removed. Overdue detection is better handled as a computed state by comparing `dueDate` to the current date, rather than a manually-set status.

---

### Invoice Endpoints

Invoices are nested under vendors and track payments for construction work. All invoice endpoints require authentication. Both admin and member roles can perform all invoice operations (no role restriction). All invoice endpoints require the parent vendor to exist.

The invoice list is NOT paginated. A vendor typically has fewer than ~50 invoices; pagination adds complexity without benefit at this scale.

#### `GET /api/vendors/:vendorId/invoices`

Returns all invoices for a vendor, sorted by `date` descending (newest first).

**Auth required**: Yes

**Path parameters:**

| Parameter  | Type   | Description |
| ---------- | ------ | ----------- |
| `vendorId` | string | Vendor UUID |

**Response** (200 OK):

```json
{
  "invoices": [
    {
      "id": "inv-1",
      "vendorId": "v1",
      "vendorName": "ABC Construction",
      "invoiceNumber": "INV-2026-001",
      "amount": 2500.0,
      "date": "2026-03-15",
      "dueDate": "2026-04-15",
      "status": "pending",
      "notes": "First payment for foundation work",
      "budgetLines": [
        {
          "id": "ibl-1",
          "workItemBudgetId": "b1",
          "householdItemBudgetId": null,
          "itemizedAmount": 2500.0,
          "budgetLineDescription": "Foundation concrete materials",
          "categoryName": "Materials",
          "categoryColor": "#3B82F6",
          "plannedAmount": 8500.0
        }
      ],
      "remainingAmount": 0,
      "createdBy": {
        "id": "550e8400-e29b-41d4-a716-446655440000",
        "displayName": "Admin User",
        "email": "admin@example.com"
      },
      "createdAt": "2026-03-15T10:00:00.000Z",
      "updatedAt": "2026-03-15T10:00:00.000Z"
    }
  ]
}
```

**Error responses:**

| HTTP Status | Error Code     | When                     |
| ----------- | -------------- | ------------------------ |
| 401         | `UNAUTHORIZED` | No valid session         |
| 404         | `NOT_FOUND`    | Vendor ID does not exist |

---

#### `POST /api/vendors/:vendorId/invoices`

Creates a new invoice for a vendor. The `createdBy` is automatically set to the authenticated user. Budget line linking is done separately via the `POST /api/invoices/:invoiceId/budget-lines` endpoint (EPIC-15).

**Auth required**: Yes

**Path parameters:**

| Parameter  | Type   | Description |
| ---------- | ------ | ----------- |
| `vendorId` | string | Vendor UUID |

**Request body:**

```json
{
  "invoiceNumber": "INV-2026-001",
  "amount": 2500.0,
  "date": "2026-03-15",
  "dueDate": "2026-04-15",
  "status": "pending",
  "notes": "First payment for foundation work"
}
```

| Field           | Type   | Required | Validation                                                                                                                                      |
| --------------- | ------ | -------- | ----------------------------------------------------------------------------------------------------------------------------------------------- |
| `invoiceNumber` | string | No       | Max 100 characters                                                                                                                              |
| `amount`        | number | Yes      | Must be > 0                                                                                                                                     |
| `date`          | string | Yes      | ISO 8601 calendar date (YYYY-MM-DD); impossible dates such as `2026-02-31` are rejected with `VALIDATION_ERROR`                                 |
| `dueDate`       | string | No       | ISO 8601 calendar date (YYYY-MM-DD); impossible dates such as `2026-02-31` are rejected with `VALIDATION_ERROR`. Must be >= `date` if provided. |
| `status`        | string | No       | One of: `pending`, `paid`, `claimed`, `quotation`. Default: `pending`                                                                           |
| `notes`         | string | No       | Max 10000 characters                                                                                                                            |

**Response** (201 Created):

```json
{
  "invoice": {
    "id": "inv-1",
    "vendorId": "v1",
    "vendorName": "ABC Construction",
    "invoiceNumber": "INV-2026-001",
    "amount": 2500.0,
    "date": "2026-03-15",
    "dueDate": "2026-04-15",
    "status": "pending",
    "notes": "First payment for foundation work",
    "budgetLines": [],
    "remainingAmount": 2500.0,
    "createdBy": {
      "id": "550e8400-e29b-41d4-a716-446655440000",
      "displayName": "Admin User",
      "email": "admin@example.com"
    },
    "createdAt": "2026-03-15T10:00:00.000Z",
    "updatedAt": "2026-03-15T10:00:00.000Z"
  }
}
```

**Error responses:**

| HTTP Status | Error Code         | When                                                                                     |
| ----------- | ------------------ | ---------------------------------------------------------------------------------------- |
| 400         | `VALIDATION_ERROR` | Missing amount or date, amount <= 0, invalid date format, dueDate < date, invalid status |
| 401         | `UNAUTHORIZED`     | No valid session                                                                         |
| 404         | `NOT_FOUND`        | Vendor ID does not exist                                                                 |

---

#### `PATCH /api/vendors/:vendorId/invoices/:invoiceId`

Updates an invoice. All fields are optional; only provided fields are updated. The `updatedAt` timestamp is set automatically.

**Auth required**: Yes

**Path parameters:**

| Parameter   | Type   | Description                                                       |
| ----------- | ------ | ----------------------------------------------------------------- |
| `vendorId`  | string | **Source** vendor UUID — used to locate the invoice being updated |
| `invoiceId` | string | Invoice UUID                                                      |

**Request body** (all fields optional, at least one required):

```json
{
  "invoiceNumber": "INV-2026-001-REV",
  "amount": 2750.0,
  "date": "2026-03-16",
  "dueDate": "2026-04-16",
  "status": "paid",
  "notes": "Updated after revision",
  "vendorId": "v2"
}
```

| Field           | Type           | Validation                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                               |
| --------------- | -------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `invoiceNumber` | string \| null | Max 100 characters; null clears the field                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                |
| `amount`        | number         | Must be > 0. When the new amount is **lower** than the current one (compared in cents), the sum of linked `itemizedAmount` values must not exceed the new amount (`ITEMIZED_SUM_EXCEEDS_INVOICE`). Deposits are never checked: net deposits may exceed the new amount (#2188). An unchanged or raised amount is not checked. The check and the write run in one transaction. |
| `date`          | string         | ISO 8601 calendar date (YYYY-MM-DD); impossible dates such as `2026-02-31` are rejected with `VALIDATION_ERROR`                                                                                                                                                                                                                                                                                                                                                                                                                                          |
| `dueDate`       | string \| null | ISO 8601 calendar date (YYYY-MM-DD); impossible dates such as `2026-02-31` are rejected with `VALIDATION_ERROR`; null clears the field. Must be >= `date` if both are set (uses existing date if not being updated).                                                                                                                                                                                                                                                                                                                                     |
| `status`        | string         | One of: `pending`, `paid`, `claimed`, `quotation`                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                        |
| `notes`         | string \| null | Max 10000 characters; null clears the field                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                              |
| `vendorId`      | string         | Min length 1. **Target** vendor to reassign the invoice to. Omit to leave the vendor unchanged (backward compatible). If it references a vendor that does not exist, the endpoint returns 404 and the invoice is left unchanged.                                                                                                                                                                                                                                                                                                                         |

**Response** (200 OK):

When the call changed `status`, the body also carries a top-level `undo` sibling of `invoice` ([contract 11](#11-status-undo-by-snapshot--implemented-2209-story-13-)).

```json
{
  "invoice": {
    "id": "inv-1",
    "vendorId": "v1",
    "vendorName": "ABC Construction",
    "invoiceNumber": "INV-2026-001-REV",
    "amount": 2750.0,
    "date": "2026-03-16",
    "dueDate": "2026-04-16",
    "status": "paid",
    "notes": "Updated after revision",
    "budgetLines": [
      {
        "id": "ibl-1",
        "workItemBudgetId": "b1",
        "householdItemBudgetId": null,
        "itemizedAmount": 2500.0,
        "budgetLineDescription": "Foundation concrete materials",
        "categoryName": "Materials",
        "categoryColor": "#3B82F6",
        "plannedAmount": 8500.0
      }
    ],
    "remainingAmount": 250.0,
    "createdBy": {
      "id": "550e8400-e29b-41d4-a716-446655440000",
      "displayName": "Admin User",
      "email": "admin@example.com"
    },
    "createdAt": "2026-03-15T10:00:00.000Z",
    "updatedAt": "2026-03-20T14:00:00.000Z"
  }
}
```

**Error responses:**

| HTTP Status | Error Code                      | When                                                                                                                                                                                                                                                                                                                                    |
| ----------- | ------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 400         | `VALIDATION_ERROR`              | No fields provided, amount <= 0, malformed or impossible date (e.g. `2026-02-31`), dueDate < date, invalid status                                                                                                                                                                                                                       |
| 400         | `ITEMIZED_SUM_EXCEEDS_INVOICE`  | `amount` is lowered below the sum of linked itemized amounts. `details`: `{ invoiceTotal, itemizedTotal }`, where `invoiceTotal` is the requested new amount                                                                                                                                                                            |
| 401         | `UNAUTHORIZED`                  | No valid session                                                                                                                                                                                                                                                                                                                        |
| 404         | `NOT_FOUND`                     | Source vendor (path `vendorId`) or invoice ID does not exist, the invoice does not belong to the source vendor, or the target vendor (body `vendorId`) does not exist (message: "Vendor not found")                                                                                                                                     |

**Notes:**

- The invoice must belong to the specified **source** vendor (path `vendorId`). If the invoice exists but belongs to a different vendor, a 404 is returned (not 403) to avoid leaking information about other vendors' invoices.
- **Vendor reassignment**: The path `vendorId` identifies the **source** vendor (used to locate the invoice); the optional `vendorId` in the request **body** is the **target** vendor to reassign the invoice to. If the body `vendorId` references a vendor that does not exist, the endpoint returns `404` (`NOT_FOUND`, "Vendor not found") and the invoice is left unchanged. Omitting the body `vendorId` leaves the vendor unchanged (backward compatible). Reassignment preserves the invoice's budget-line links.

---

#### `DELETE /api/vendors/:vendorId/invoices/:invoiceId`

Deletes an invoice.

**Auth required**: Yes

**Path parameters:**

| Parameter   | Type   | Description  |
| ----------- | ------ | ------------ |
| `vendorId`  | string | Vendor UUID  |
| `invoiceId` | string | Invoice UUID |

**Response** (204 No Content): Empty body.

**Error responses:**

| HTTP Status | Error Code     | When                                                                              |
| ----------- | -------------- | --------------------------------------------------------------------------------- |
| 401         | `UNAUTHORIZED` | No valid session                                                                  |
| 404         | `NOT_FOUND`    | Vendor ID or invoice ID does not exist, or invoice does not belong to this vendor |

**Notes:**

- Deleting an invoice will update the vendor's computed `outstandingBalance` and `invoiceCount` fields (visible in subsequent `GET /api/vendors/:id` responses).
- The invoice must belong to the specified vendor. If the invoice exists but belongs to a different vendor, a 404 is returned.

---

### Source Reports

Source reports provide detailed cost tracking for a specific budget source, filtered by status. Reports include invoices linked to the source through budget lines, their allocations, and associated documents (Paperless-ngx references with archive serial numbers and titles). Reports degrade gracefully when Paperless-ngx is unreachable—documents show with null metadata rather than failing the entire request.

All source report endpoints require authentication. Both admin and member roles can perform all operations (no role restriction).

#### `GET /api/source-reports`

Generate a source report for a given budget source and report type.

**Auth required**: Yes

**Query parameters:**

| Parameter  | Type   | Required | Description                                                                                            |
| ---------- | ------ | -------- | ------------------------------------------------------------------------------------------------------ |
| `type`     | string | Yes      | Report type: `budget-overview` (all statuses), `claim` (pending+paid), `proof-of-funds` (claimed only) |
| `sourceId` | string | Yes      | Budget source UUID                                                                                     |

**Response** (200 OK):

```json
{
  "report": {
    "type": "claim",
    "source": {
      "id": "src-1",
      "name": "Bank Loan A",
      "sourceType": "bank_loan",
      "reference": "Loan #2026-001",
      "contactAddress": "123 Finance St, City"
    },
    "invoices": [
      {
        "invoiceId": "inv-1",
        "vendorId": "v-1",
        "vendorName": "Builder Co",
        "invoiceNumber": "INV-2026-001",
        "date": "2026-03-01",
        "status": "paid",
        "invoiceAmount": 5000.0,
        "allocatedAmount": 2500.0,
        "lineKind": "invoice",
        "isSplit": false,
        "splitKind": null,
        "documents": [
          {
            "documentId": 42,
            "archiveSerialNumber": 1042,
            "title": "Invoice from Builder Co",
            "attachmentType": "invoice"
          }
        ],
        "budgetLinesForSource": [
          {
            "id": "ibl-1",
            "description": "Foundation works",
            "allocatedPortion": 2500.0,
            "linkedItem": {
              "type": "work_item",
              "id": "wi-1",
              "name": "Foundation",
              "areaId": "area-1",
              "areaName": "Basement"
            }
          }
        ],
        "depositsVisibleToSource": []
      }
    ],
    "totalAmount": 2500.0,
    "unallocatedInvoices": [
      {
        "invoiceId": "inv-2",
        "vendorId": "v-2",
        "vendorName": "Supplier B",
        "invoiceNumber": "INV-2026-002",
        "date": "2026-03-05",
        "status": "pending",
        "invoiceAmount": 1000.0
      }
    ],
    "generatedAt": "2026-03-20T14:30:00.000Z"
  }
}
```

| Field                                                   | Type                                      | Description                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                 |
| ------------------------------------------------------- | ----------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `type`                                                  | string                                    | Echoed report type (`budget-overview`, `claim`, or `proof-of-funds`)                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                        |
| `source`                                                | object                                    | Budget source summary (id, name, sourceType, reference, contactAddress)                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                     |
| `invoices`                                              | array                                     | Invoices with budget lines linked to this source, filtered by report status slice                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                           |
| `invoices[].invoiceId`                                  | string                                    | Invoice UUID                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                |
| `invoices[].vendorId`                                   | string                                    | Vendor UUID                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                 |
| `invoices[].vendorName`                                 | string                                    | Vendor display name                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                         |
| `invoices[].invoiceNumber`                              | string \| null                            | Invoice number from the vendor (may be null)                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                |
| `invoices[].date`                                       | string                                    | Invoice date (YYYY-MM-DD)                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                   |
| `invoices[].status`                                     | string                                    | Invoice status (unchanged; shows the invoice's own status, not per-piece status)                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                            |
| `invoices[].invoiceAmount`                              | number                                    | Total invoice amount                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                        |
| `invoices[].allocatedAmount`                            | number                                    | Net contribution to this source for the report's status slice, rounded to 2dp. Negative for refund-adjustment lines. Combines Rail A (line-derived pro-rata; tagged deposits omitted from the line apportionment but still reducing the residual) + Rail B (tagged deposits 100% to source).                                                                                                                                                                                                                                                                                                                                                                                                                                                |
| `invoices[].lineKind`                                   | string                                    | `invoice` if allocatedAmount > 0, `refund-adjustment` if < 0                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                |
| `invoices[].isSplit`                                    | boolean                                   | True iff the invoice's funding spans 2+ distinct budget sources, counted across **both** budget lines (via `work_item_budgets`/`household_item_budgets`) **and** deposits tagged with a `budgetSourceId`. A deposit-only invoice with two differently-tagged deposits is split; an invoice whose lines and tagged deposit all point at the same source is not.                                                                                                                                                                                                                                                                                                                                                                              |
| `invoices[].splitKind`                                  | `'lines' \| 'deposits' \| 'both' \| null` | Discriminates _why_ the invoice is split. The predicate per arm is "does this arm contain a source ≠ the requested `sourceId`" — **not** "does this arm contain ≥2 distinct sources". `'lines'`: a budget line resolves to a foreign source. `'deposits'`: a tagged deposit references a foreign source. `'both'`: at least one of each. `null`: not split. A deposit-only foreign source paired with exactly one line-source (the requested source itself) still yields `'deposits'` — the single-line arm is not exempt from the foreign-source check. `splitKind !== null` iff `isSplit === true` (structural invariant, not runtime-asserted). Never discloses the other source's identity, only the categorical value (#1911).         |
| `invoices[].budgetLinesForSource`                       | array                                     | Budget line subtraction rows **scoped to the requested `sourceId`** — not all of the invoice's lines. Lines funded by another source are **absent**, not present with `allocatedPortion: 0`. **Absence semantics:** `[]` means "none of this invoice's lines belong to this source" (or, for `claim` reports, none contributes a non-zero amount) — **not** "this invoice has no lines"; invoices included only via a tagged deposit (Rail B) are always `[]`. Used client-side for exclusions (client subtracts from allocatedAmount). Never the basis for an unscoped conclusion such as "is this invoice split?" — use `isSplit`/`splitKind` ([ADR-036](ADR-036-Scoped-Projections-And-Predicate-Scope)). See "Budget Line Scope" below. |
| `invoices[].budgetLinesForSource[].id`                  | string                                    | Budget line ID                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                              |
| `invoices[].budgetLinesForSource[].description`         | string \| null                            | Budget line description or null                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             |
| `invoices[].budgetLinesForSource[].allocatedPortion`    | number                                    | Contribution of this line to the source in this report's status slice (subtraction-only, never independently summed)                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                        |
| `invoices[].budgetLinesForSource[].linkedItem`          | object \| null                            | Linked work item or household item: `{ type: 'work_item' \| 'household_item', id, name, areaId, areaName }` or null if unassigned                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                           |
| `invoices[].budgetLinesForSource[].linkedItem.areaId`   | string \| null                            | ID of the item's own leaf area (the direct area assignment), or null if the item has no area assignment                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                     |
| `invoices[].budgetLinesForSource[].linkedItem.areaName` | string \| null                            | Name of the item's own leaf area (the direct area assignment), or null if the item has no area assignment. Never a parent-area path — always the leaf area name only.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                       |
| `invoices[].documents`                                  | array                                     | Paperless-ngx document references for this invoice (filtered by the attachment-tier rule below, Story #1930)                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                |
| `invoices[].documents[].documentId`                     | number                                    | Paperless-ngx document ID                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                   |
| `invoices[].documents[].archiveSerialNumber`            | number \| null                            | Archive serial number from Paperless-ngx (null if Paperless unreachable/unconfigured)                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                       |
| `invoices[].documents[].title`                          | string \| null                            | Document title from Paperless-ngx (null if Paperless unreachable/unconfigured)                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                              |
| `invoices[].documents[].attachmentType`                 | string \| null                            | Attachment tier: `quotation`, `deposit`, `invoice`, or null for untagged (see Attachment Tier Rule below)                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                   |
| `invoices[].depositsVisibleToSource`                    | array                                     | Deposit rows **visible to the requested `sourceId`**: the invoice's untagged deposits plus those tagged to this source. Deposits tagged to another source are **absent**. **Absence semantics:** `[]` means "no untagged and no this-source-tagged deposits" — **not** "this invoice has no deposits". Same-scope predicates (e.g. "does _this_ source hold a tagged deposit?") are sound over this array; unscoped ones are not ([ADR-036](ADR-036-Scoped-Projections-And-Predicate-Scope)). Informational (never summed).                                                                                                                                                                                                                 |
| `invoices[].depositsVisibleToSource[].id`               | string                                    | Deposit ID                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                  |
| `invoices[].depositsVisibleToSource[].amount`           | number                                    | Deposit/refund amount (stored positive; display logic applies sign from entryType)                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                          |
| `invoices[].depositsVisibleToSource[].status`           | string                                    | Deposit status: `pending`, `paid`, `claimed`                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                |
| `invoices[].depositsVisibleToSource[].entryType`        | string                                    | `deposit` or `refund` (Story #1876)                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                         |
| `invoices[].depositsVisibleToSource[].dueDate`          | string                                    | Due date (YYYY-MM-DD)                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                       |
| `invoices[].depositsVisibleToSource[].paidDate`         | string \| null                            | Paid date (YYYY-MM-DD) or null                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                              |
| `invoices[].depositsVisibleToSource[].claimedDate`      | string \| null                            | Claimed date (YYYY-MM-DD) or null                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                           |
| `invoices[].depositsVisibleToSource[].budgetSourceId`   | string \| null                            | Always either the requested `sourceId` (tagged to this source) or `null` (untagged). Never another source's ID — foreign-tagged deposits are filtered out of the array entirely. Story #1891.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                               |
| `totalAmount`                                           | number                                    | Sum of all `allocatedAmount` values, computed from rounded per-line values (Rail A + Rail B)                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                |
| `unallocatedInvoices`                                   | array                                     | Invoices matching the status slice with zero budget lines for this source AND no tagged deposits to this source                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             |
| `generatedAt`                                           | string                                    | ISO 8601 timestamp when the report was generated                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                            |

**Source Scope — `budgetLinesForSource[]` and `depositsVisibleToSource[]` are scoped projections:**

Both arrays are **projections scoped to the requested `sourceId`**, and their names say so (#2017). Neither is the invoice's full contents, and an empty array is never evidence that the invoice has no lines or no deposits.

`invoices[].budgetLinesForSource[]` contains **only the invoice's budget lines funded by the requested `sourceId`**, never the invoice's full set of lines. The Rail A query in `sourceReportService.ts` filters on `work_item_budgets.budget_source_id = :sourceId` / `household_item_budgets.budget_source_id = :sourceId` before any per-line detail is built, so a line belonging to a different source is absent from the array entirely — it is not present with `allocatedPortion: 0`.

`invoices[].depositsVisibleToSource[]` contains the invoice's **untagged** deposits plus those **tagged to the requested `sourceId`**. A deposit tagged to a different source is absent entirely, so every row's `budgetSourceId` is either `null` or the requested `sourceId`.

Consequences that consumers must not get wrong:

- **`budgetLinesForSource[]` is a subtraction basis, not an inventory.** It exists so the client can subtract excluded lines from `allocatedAmount` (which is itself this-source-only). Summing it does not reconstruct `invoiceAmount`, and its length is not the invoice's line count.
- **Absence of a second line (or of a foreign-tagged deposit) is not evidence that the invoice is single-source.** Whether an invoice's funding spans multiple sources is answered _only_ by `invoices[].isSplit`, which is computed by a separate UNION over budget lines **and** tagged deposits across all sources, and _why_ it is split only by `invoices[].splitKind`. Inferring either from `budgetLinesForSource.length`, from `depositsVisibleToSource`, or from `sum(allocatedPortion) < invoiceAmount` is a proxy that misclassifies deposit-only splits and invoices with unfunded remainders. This distinction is load-bearing for the split/deposit-reduced legend annotations (#1898, #1965) and for the `splitKind` discriminator (#1911).
- **Same-scope predicates over these arrays are correct.** "Does _this_ source hold a tagged deposit on this invoice?" is a question about the requested source, so `depositsVisibleToSource.some((d) => d.budgetSourceId === sourceId)` answers it exactly (`hasOwnTaggedDeposit` in `buildReportContent.ts`). The rule is scope-matching, not a ban on reading the arrays — see [ADR-036: Scoped Projections and Predicate Scope](ADR-036-Scoped-Projections-And-Predicate-Scope).

**Breaking rename (#2017).** These fields were previously named `budgetLines` and `deposits`. The rename changed the JSON field names on this endpoint with no compatibility shim: the only consumer is the bundled client, which ships in the same container from the same repository, and no reference exists in `docs/` or outside this repository.

One further filter applies to **`claim` reports only**: a this-source line whose contribution rounds to exactly `0` is omitted. This drops structurally-present-but-fully-offset lines (a quotation invoice whose bank-funded portion is eliminated by invoiced-but-untagged sweepable deposits). For `budget-overview` and `proof-of-funds`, zero-contribution lines of the requested source are retained.

**Attachment Tier Rule (Story #1930):**

Documents form an ordered evidentiary tier, and each report type declares a tier floor. A document is embedded in the report iff its tier is at or above the report type's floor:

| Tier          | `attachmentType` |
| ------------- | ---------------- |
| 1 (weakest)   | `quotation`      |
| 2             | `deposit`        |
| 3 (strongest) | `invoice`        |

| Report type       | Tier floor    | Embeds                                   |
| ----------------- | ------------- | ---------------------------------------- |
| `budget-overview` | quotation (1) | `quotation`, `deposit`, `invoice`        |
| `claim`           | deposit (2)   | `deposit`, `invoice` — never `quotation` |
| `proof-of-funds`  | invoice (3)   | `invoice` only                           |

`attachmentType: null` (untagged/legacy) is treated as **tier `invoice` (3)** — the strongest tier — so untagged documents are included in every report type. This is deliberate: null links are legacy/ambiguous data (pre-Story-#1877 links, or the invoice detail page's "Add Document" picker when the user skipped the type choice), not known-weak evidence; treating null as the weakest tier would silently drop attachments from claim/proof-of-funds reports for existing data.

The rule depends only on the report `type` and the document's own `attachmentType` — it does **not** consult the invoice's status, the deposit split, or the report's target-status slice. Implemented once, in `server/src/services/shared/attachmentTierUtils.ts` (`isDocumentIncludedForReportType`) — do not hard-code a report type's floor at a second site.

If an invoice has no documents or none survive filtering, the `documents` array is empty. Documents are never omitted for any other reason; they always appear (with null metadata if Paperless is unreachable, if the document does not carry the configured filter tag, or if that tag cannot be resolved).

**Paperless-ngx Degradation:**

- If Paperless-ngx is unreachable or unconfigured, or the configured `PAPERLESS_FILTER_TAG` cannot be resolved, all document fields (`archiveSerialNumber`, `title`) are `null`
- With `PAPERLESS_FILTER_TAG` configured, a document that does not carry the tag gets `null` `archiveSerialNumber` and `title`, like a missing one
- The endpoint returns 200 OK; it never returns 5xx due to Paperless failures
- Documents are never omitted; they always appear with null metadata

**Error responses:**

| HTTP Status | Error Code         | When                                        |
| ----------- | ------------------ | ------------------------------------------- |
| 400         | `VALIDATION_ERROR` | Invalid report type or missing query params |
| 401         | `UNAUTHORIZED`     | No valid session                            |
| 404         | `NOT_FOUND`        | Budget source does not exist                |

---

#### `POST /api/source-reports/mark-claimed`

Mark invoices as claimed within a budget source scope, with source-scoped deposit sweep. Updates both invoices and their deposits in a single transaction. All work is atomic—any error rolls back all changes.

**Auth required**: Yes

**Request body:**

```json
{
  "sourceId": "src-123",
  "invoiceIds": ["inv-1", "inv-2"],
  "depositIds": ["dep-1", "dep-2", "dep-3"]
}
```

| Field        | Type   | Required | Validation                                                                                                                                         |
| ------------ | ------ | -------- | -------------------------------------------------------------------------------------------------------------------------------------------------- |
| `sourceId`   | string | Yes      | Budget source UUID (1+ chars). Must exist in the system.                                                                                           |
| `invoiceIds` | array  | Yes      | Array of invoice UUIDs. May be empty (see validation rules below).                                                                                 |
| `depositIds` | array  | Yes      | Array of deposit UUIDs. May be empty (always required field). Server filters to sweep-eligible deposits (budgetSourceId === null OR === sourceId). |

**Response** (200 OK):

```json
{
  "claimedInvoiceIds": ["inv-1", "inv-2"],
  "claimedDepositIds": ["dep-1", "dep-3"]
}
```

| Field               | Type  | Description                                                  |
| ------------------- | ----- | ------------------------------------------------------------ |
| `claimedInvoiceIds` | array | Invoice UUIDs that were flipped from pending/paid to claimed |
| `claimedDepositIds` | array | Deposit UUIDs that were flipped to claimed status            |

**Claimability Rules:**

An invoice (from `invoiceIds`) is claimable if:

1. Status is `pending` or `paid`, OR
2. It has ≥1 sweep-eligible deposit whose current status allows claiming (per ALLOWED_TRANSITIONS)

This makes quotation invoices with sweepable deposits claimable (Story #1896), and already-claimed invoices with claimable deposits claimable.

**Other-Source Budget Line Interest:**

The "other-source budget line interest" check (used to determine the invoice flip rule in **Behavior** below) examines only budget lines with a non-null `budget_source_id` that differs from the operation's `sourceId`. Budget lines with a NULL `budget_source_id` (unattributed to any specific source) are deliberately NOT counted as "other-source interest" — they do not prevent the invoice from being claimed.

**Deposit Sweep Scope:**

Only deposits with `budgetSourceId === null` (untagged) OR `budgetSourceId === sourceId` (tagged to this source) are swept. Deposits tagged to another budget source are never modified by this operation.

**Behavior:**

- **Invoices with status `pending` or `paid` AND no other-source budget line interest** → flipped to `claimed`; diary event fired (if enabled)
- **Invoices with status `pending` or `paid` BUT other-source budget line interest** → left unchanged; only sweep-eligible deposits flipped (deposit-only close-out; see Story #1895)
- **Quotation-status invoices** → left unchanged; only sweep-eligible deposits flipped (deposit-only close-out; see Story #1896)
- **Already-claimed invoices** → left unchanged; only sweep-eligible deposits flipped (deposit-only close-out)
- **All sweep-eligible deposits whose ALLOWED_TRANSITIONS include `claimed`** → flipped to `claimed`; `claimedDate = today()` (YYYY-MM-DD); `paidDate` preserved (never cleared); diary event fired (if enabled)

**Request Validation Rules:**

- At least one of `invoiceIds` or `depositIds` must be non-empty; it is an error to provide both as empty arrays.
- `sourceId` must refer to an existing budget source; if not found, the request returns 404.

**Error responses:**

| HTTP Status | Error Code               | When                                                                                                                                     |
| ----------- | ------------------------ | ---------------------------------------------------------------------------------------------------------------------------------------- |
| 400         | `VALIDATION_ERROR`       | Both `invoiceIds` and `depositIds` arrays are empty, or missing required field                                                           |
| 401         | `UNAUTHORIZED`           | No valid session                                                                                                                         |
| 404         | `NOT_FOUND`              | `sourceId` does not refer to an existing budget source                                                                                   |
| 409         | `INVOICES_NOT_CLAIMABLE` | One or more invoices are not claimable. Details: `{ invoiceIds: [...offending IDs...] }` — NO rows are modified if this error is thrown. |

---

#### `POST /api/source-reports/generate-content`

Generate AI-assisted report content: a cover letter and factual descriptions for invoices. Story #1901, revised by #1931.

**Auth required**: Yes

**Request body:**

```json
{
  "type": "budget-overview",
  "sourceId": "src-123",
  "language": "en",
  "includedInvoiceIds": ["inv-1", "inv-2"],
  "excludedLineIds": ["line-a"]
}
```

| Field                | Type   | Required | Validation                                                                                                           |
| -------------------- | ------ | -------- | -------------------------------------------------------------------------------------------------------------------- |
| `type`               | string | Yes      | Enum: `budget-overview`, `claim`, `proof-of-funds`                                                                   |
| `sourceId`           | string | Yes      | Budget source UUID. Must exist (1-100 chars).                                                                        |
| `language`           | string | Yes      | Enum: `en` (English), `de` (German)                                                                                  |
| `includedInvoiceIds` | array  | Yes      | Array of invoice UUIDs to include (1-200 items, each 1-100 chars). Filtered server-side to report's actual invoices. |
| `excludedLineIds`    | array  | No       | Budget line IDs to exclude from descriptions and amount calculation (≤500 items).                                    |

**Response** (200 OK):

```json
{
  "letterSubject": "Construction Project Financial Report — 2024",
  "letterBody": "Please find attached our construction project financial report...",
  "descriptions": {
    "inv-1": "Foundation excavation and site preparation",
    "inv-2": "Concrete foundation pour and curing"
  }
}
```

| Field           | Type   | Description                                                                                                                                                                                                                                                                                                                          |
| --------------- | ------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `letterSubject` | string | Professional cover letter subject line.                                                                                                                                                                                                                                                                                              |
| `letterBody`    | string | Formal cover letter body only, generated in the requested language. Excludes the salutation, the closing formula and the signature, which the client prints around it. A German body starts lowercase after the comma-terminated salutation (`Sehr geehrte Damen und Herren,`), unless its first word is a noun or the formal `Sie`. |
| `descriptions`  | object | Map of `invoiceId` → usage description. Only included invoices appear.                                                                                                                                                                                                                                                               |

**Behavior:**

- Server-side re-fetches the report to avoid trusting client-provided invoice data
- `includedInvoiceIds` are filtered to the report's actual invoice IDs server-side
- Throws `EMPTY_SELECTION` if no included invoices overlap with the report
- Budget line amounts are excluded from the total when their line ID is in `excludedLineIds`
- Linked work-item and household-item descriptions are fetched and enriched
- All invoice notes and item descriptions are truncated (500/300 chars)
- Output descriptions are filtered to only included invoice IDs (defense-in-depth)
- Generated content is NOT persisted; it is returned for client preview/editing

**Error responses:**

| HTTP Status | Error Code             | When                                                                 |
| ----------- | ---------------------- | -------------------------------------------------------------------- |
| 400         | `VALIDATION_ERROR`     | Invalid request structure or enum values                             |
| 400         | `EMPTY_SELECTION`      | No included invoices overlap with the report's actual invoice IDs    |
| 401         | `UNAUTHORIZED`         | No valid session                                                     |
| 404         | `NOT_FOUND`            | Budget source does not exist                                         |
| 502         | `LLM_INVALID_RESPONSE` | LLM returned malformed JSON or missing required fields               |
| 502         | `LLM_UNREACHABLE`      | LLM provider is unreachable (network error, timeout, or invalid URL) |
| 502         | `LLM_UPSTREAM_ERROR`   | LLM provider returned HTTP error (non-2xx status)                    |
| 503         | `LLM_NOT_CONFIGURED`   | LLM gateway is not configured (all LLM env vars not set)             |

**Notes:**

- All LLM errors suppress details in the HTTP response to avoid leaking prompt data or LLM-returned vendor/amount information to the client
- Generate-content is a read-only operation. No database modifications occur
- Language selection controls the generated letter's language, independent of input data language
- Currency is sourced from the `CURRENCY` environment variable (exposed via `/api/config`)
- `descriptions` is keyed by the invoice IDs the server accepted from `includedInvoiceIds`; a client must not assume a key exists for an ID that was filtered out
- Length limits: `letterSubject` 150, `letterBody` 2000, per-invoice `description` 200 characters. The limit stated in the prompt and the limit enforced by the response validator are the same value by construction — both derive from `REPORT_CONTENT_LIMITS` in `server/src/services/llmGateway/contentLimits.ts` (#1931). An overlong field is truncated to the limit, never rejected; a response omitting any requested invoice ID is rejected with `LLM_INVALID_RESPONSE`
- `letterBody`, `letterSubject`, and each `descriptions[].description` are stripped of markdown and HTML markup server-side by the response validator before length truncation (#1952), so a field that exceeds its cap only because of markup characters is not truncated unnecessarily. Removed: emphasis markers (`**`, `__`, `*`, `_`) when genuinely flanked as emphasis, ATX heading markers (`# ` through `###### `) at a line start, bullet markers (`- `, `* `, `+ `) at a line start, numbered markers (`1. `, `1) `) at a line start when the line belongs to a run of two or more consecutive numbered lines, and HTML tags (`<b>`, `</p>`, `<br/>`, etc.). Inner text is always preserved, as are all `\n`/`\n\n` line and paragraph breaks — a stripped marker never merges two lines. The stripped value is trimmed, so tag removal leaves no stray leading or trailing whitespace. If stripping would leave a field empty or whitespace-only, the original value is returned unchanged.
- Stripping is deliberately conservative: a false positive that silently alters a reference number is worse than the markup it removes, because the reader has no way to know a character went missing. Emphasis markers follow CommonMark flanking rules — an opening marker must be followed by a non-space and a closing marker preceded by one, and `_` additionally must not be intraword — so unpaired footnote markers (`5 EUR* zzgl. MwSt`), asterisks used for multiplication (`3 * 2 Einheiten`), and underscores inside identifiers, reference numbers, or e-mail addresses (`budget_line_id`, `RE_2024_117`, `max_mustermann_bau@example.com`) all pass through unchanged. Numbered markers are run-gated because German writes ordinals and dates with a trailing period, so a lone `15. Mai 2026 …` or `2. Rate in Höhe von …` at a line start is prose, not a list, and keeps its number; bullet markers are not run-gated, since a leading `- ` is not idiomatic prose. Mid-line hyphens (`Pos. 3 - Dachstuhl`, `Mo-Fr`, `2024-117`), `#` inside a line (`Rechnung #2024-117`), a `<` not opening a well-formed tag (`Beträge < 500 EUR`), and German characters (umlauts, ß, €) are likewise untouched. An already-compliant plain-prose field passes through byte-identical.
- The prompt-level plain-prose instruction (`REPORT_CONTENT_SYSTEM_PROMPT` rule 4 in `server/src/services/llmGateway/prompts.ts`, #1932) remains in place and is complementary, not redundant: the prompt keeps the common case clean and cheap, the validator makes the guarantee hard. Clients render all three fields literally with no markup parsing (`coverLetterPdf.ts`, `ReportContentEditor.tsx`).
- The `letterBody` exclusions (no salutation, closing formula or signature; German lowercase start) are enforced **only by the prompt** (`REPORT_CONTENT_SYSTEM_PROMPT` rule 4 and the output-format line in `server/src/services/llmGateway/prompts.ts`, #2159), not by the response validator. A model that ignores the instruction can still return a body that opens with a greeting or ends with a sign-off, which the client then prints next to its own salutation and closing. Clients must not assume the guarantee is hard; the user reviews and edits the body in `ReportContentEditor.tsx` before the PDF is generated.
- Requires the LLM gateway to be configured. Clients should gate the UI on `llmEnabled` from `GET /api/config` rather than relying on the `LLM_NOT_CONFIGURED` error path

---

### Invoice Deposits

Invoice deposits track staged partial payments within a single invoice. A deposit goes through a state machine: `pending → paid`, `paid → claimed`, `paid → pending`, `claimed → paid`. As of Story #1878, `pending → claimed` is also allowed (deposits can be claimed directly without going through `paid` first). Deposits are ordered by `dueDate` ascending, then `createdAt` ascending in response bodies.

All deposit endpoints require authentication. Both admin and member roles can perform all operations (no role restriction).

**Refund cap (#2188):** deposit-type entries are **never** checked against `invoice.amount`; net deposits (`Σ deposit-type − Σ refund-type`) may exceed it. The only sum rule is a refund cap, applied on refund-type `POST` and on a refund-type `PATCH` that **increases** the amount (compared in cents): rejected with `REFUND_EXCEEDS_INVOICE` when `Σ refund-type (other entries + requested amount) > max(invoice.amount, Σ deposit-type)`. Both sums include entries in **every** status and use the tolerant `exceedsAmount` comparison (cent precision). Refund decreases/deletes, deposit-type creates/increases/decreases/deletes and amount-neutral edits (status, dates, description, source) are never checked. The cap is checked only at refund write time; it is not re-checked when deposits are decreased or deleted or when the invoice amount is lowered.

Every check reads the sums and writes the change in the same transaction.

#### `GET /api/invoices/:invoiceId/deposits`

Returns all deposits for a given invoice.

**Auth required**: Yes

**Path parameters:**

| Parameter   | Type   | Description  |
| ----------- | ------ | ------------ |
| `invoiceId` | string | Invoice UUID |

**Response** (200 OK):

```json
{
  "deposits": [
    {
      "id": "dep-1",
      "invoiceId": "inv-1",
      "amount": 500.0,
      "dueDate": "2026-04-01",
      "paidDate": null,
      "claimedDate": null,
      "description": "First installment",
      "status": "pending",
      "createdBy": {
        "id": "550e8400-e29b-41d4-a716-446655440000",
        "displayName": "Admin User",
        "email": "admin@example.com"
      },
      "createdAt": "2026-03-15T10:00:00.000Z",
      "updatedAt": "2026-03-15T10:00:00.000Z"
    }
  ]
}
```

**Error responses:**

| HTTP Status | Error Code     | When                      |
| ----------- | -------------- | ------------------------- |
| 401         | `UNAUTHORIZED` | No valid session          |
| 404         | `NOT_FOUND`    | Invoice ID does not exist |

---

#### `POST /api/invoices/:invoiceId/deposits`

Creates a new deposit or refund for an invoice. The `createdBy` is automatically set to the authenticated user. Refunds are entered as positive amounts; the application treats them as negative contributions in aggregations (Story #1876).

**Auth required**: Yes

**Path parameters:**

| Parameter   | Type   | Description  |
| ----------- | ------ | ------------ |
| `invoiceId` | string | Invoice UUID |

**Request body:**

```json
{
  "amount": 500.0,
  "dueDate": "2026-04-01",
  "description": "First installment",
  "entryType": "deposit",
  "status": "pending",
  "paidDate": null,
  "claimedDate": null,
  "budgetSourceId": null
}
```

| Field            | Type   | Required | Validation                                                                                                                                                     |
| ---------------- | ------ | -------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `amount`         | number | Yes      | Must be > 0 (refunds stored positive; negation is display-time)                                                                                                |
| `dueDate`        | string | Yes      | ISO 8601 calendar date (YYYY-MM-DD); impossible dates such as `2026-02-31` are rejected with `VALIDATION_ERROR`                                                |
| `description`    | string | No       | Max 500 characters                                                                                                                                             |
| `entryType`      | string | No       | One of: `deposit`, `refund`. Default: `deposit`. Immutable after creation.                                                                                     |
| `status`         | string | No       | One of: `pending`, `paid`, `claimed`. Default: `pending`                                                                                                       |
| `paidDate`       | string | No       | ISO 8601 calendar date (YYYY-MM-DD); impossible dates such as `2026-02-31` are rejected with `VALIDATION_ERROR`. Only valid when status is `paid` or `claimed` |
| `claimedDate`    | string | No       | ISO 8601 calendar date (YYYY-MM-DD); impossible dates such as `2026-02-31` are rejected with `VALIDATION_ERROR`. Only valid when status is `claimed`           |
| `budgetSourceId` | string | No       | Budget source UUID or null. Links this deposit to a source for aggregations (Story #1891).                                                                     |

**Invariants** (see "Refund cap" in the section intro):

- Deposit-type entry: never checked against `invoice.amount` (#2188).
- Refund-type entry: `Σ refund-type (existing) + amount ≤ max(invoice.amount, Σ deposit-type)` (gross, all statuses).

**Response** (201 Created):

```json
{
  "deposit": {
    "id": "dep-1",
    "invoiceId": "inv-1",
    "amount": 500.0,
    "dueDate": "2026-04-01",
    "paidDate": null,
    "claimedDate": null,
    "description": "First installment",
    "entryType": "deposit",
    "status": "pending",
    "createdBy": {
      "id": "550e8400-e29b-41d4-a716-446655440000",
      "displayName": "Admin User",
      "email": "admin@example.com"
    },
    "createdAt": "2026-03-15T10:00:00.000Z",
    "updatedAt": "2026-03-15T10:00:00.000Z"
  }
}
```

**Error responses:**

| HTTP Status | Error Code                          | When                                                                                                                                                                                                                                                                                                                                                                        |
| ----------- | ----------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 400         | `VALIDATION_ERROR`                  | Missing amount or dueDate, amount <= 0, malformed or impossible date (e.g. `2026-02-31`) in `dueDate`/`paidDate`/`claimedDate`                                                                                                                                                                                                                                              |
| 400         | `REFUND_EXCEEDS_INVOICE`            | Refund-type entry: gross sum of refunds would exceed `max(invoiceTotal, depositTotal)`. `details`: `{ invoiceTotal, depositTotal, refundCap, currentRefundSum, requestedAmount, availableHeadroom }`, where `depositTotal` is the gross sum of deposit-type entries, `refundCap = max(invoiceTotal, depositTotal)` and `availableHeadroom = max(0, refundCap − currentRefundSum)`, all rounded to cents |
| 400         | `INVALID_DEPOSIT_STATUS_TRANSITION` | Status transition not allowed (e.g., creating with status `claimed`)                                                                                                                                                                                                                                                                                                        |
| 400         | `INVALID_DEPOSIT_DATE_FOR_STATUS`   | paidDate/claimedDate set when status doesn't support them                                                                                                                                                                                                                                                                                                                   |
| 401         | `UNAUTHORIZED`                      | No valid session                                                                                                                                                                                                                                                                                                                                                            |
| 404         | `NOT_FOUND`                         | Invoice ID does not exist                                                                                                                                                                                                                                                                                                                                                   |

---

#### `PATCH /api/invoices/:invoiceId/deposits/:depositId`

Updates a deposit. All fields are optional; only provided fields are updated. The `updatedAt` timestamp is set automatically. **Note**: `entryType` is immutable after creation. Fastify's default `removeAdditional: true` AJV setting silently strips any `entryType` field from the PATCH body before validation — the request succeeds (200) but the stored value is unchanged, it is never rejected with a 400.

**Auth required**: Yes

**Path parameters:**

| Parameter   | Type   | Description  |
| ----------- | ------ | ------------ |
| `invoiceId` | string | Invoice UUID |
| `depositId` | string | Deposit UUID |

**Request body** (all fields optional, at least one required):

```json
{
  "amount": 600.0,
  "dueDate": "2026-04-05",
  "description": "Revised first installment",
  "status": "paid",
  "paidDate": "2026-04-02",
  "budgetSourceId": null
}
```

| Field            | Type           | Validation                                                                                                                                                                                                                                     |
| ---------------- | -------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `amount`         | number         | Must be > 0. When the amount **increases**, only a refund-type entry is checked, against the refund cap from the section intro (the sums exclude this entry's current amount). A deposit-type entry, a decrease and an unchanged amount are never checked. |
| `dueDate`        | string         | ISO 8601 calendar date (YYYY-MM-DD); impossible dates such as `2026-02-31` are rejected with `VALIDATION_ERROR`                                                                                                                                |
| `description`    | string \| null | Max 500 characters; null clears the field                                                                                                                                                                                                      |
| `status`         | string         | One of: `pending`, `paid`, `claimed`. Transitions must be allowed.                                                                                                                                                                             |
| `paidDate`       | string \| null | ISO 8601 calendar date (YYYY-MM-DD); impossible dates such as `2026-02-31` are rejected with `VALIDATION_ERROR`. Only valid when status is `paid` or `claimed`                                                                                 |
| `claimedDate`    | string \| null | ISO 8601 calendar date (YYYY-MM-DD); impossible dates such as `2026-02-31` are rejected with `VALIDATION_ERROR`. Only valid when status is `claimed`                                                                                           |
| `budgetSourceId` | string \| null | Budget source UUID or null. Editable regardless of deposit status or edit-mode (Story #1891).                                                                                                                                                  |

**State Machine & Date Side-Effects:**

Allowed transitions:

- `pending → paid`: Auto-sets `paidDate = today()` unless `paidDate` is supplied in the request. Clears `claimedDate`.
- `pending → claimed` (Story #1878): Auto-sets both `paidDate = today()` and `claimedDate = today()` unless supplied in the request.
- `paid → claimed`: Auto-sets `claimedDate = today()` unless `claimedDate` is supplied in the request. Preserves `paidDate`.
- `paid → pending`: Clears both `paidDate` and `claimedDate`.
- `claimed → paid`: Clears `claimedDate`, preserves `paidDate`.

Any other transition (`claimed → pending`) is disallowed and returns 400 `INVALID_DEPOSIT_STATUS_TRANSITION`. Sending the current status again (e.g. `pending → pending`) is not a transition: it is accepted, changes no status or date, and writes no event. The allowed targets come from the shared `PROGRESS_PAYMENT_TRANSITIONS` map (`shared/src/lib/statusTransitions.ts`, #2209); the error's `details.allowedTargets` keeps the order `pending: [paid, claimed]`, `paid: [claimed, pending]`, `claimed: [paid]`.

Dates later than today are accepted for `paidDate` and `claimedDate`.

**Response** (200 OK):

When the call changed `status`, `paidDate` or `claimedDate`, the body also carries a top-level `undo` sibling of `deposit` ([contract 11](#11-status-undo-by-snapshot--implemented-2209-story-13-)). The vendor-scoped twin behaves identically.

```json
{
  "deposit": {
    "id": "dep-1",
    "invoiceId": "inv-1",
    "amount": 600.0,
    "dueDate": "2026-04-05",
    "paidDate": "2026-04-02",
    "claimedDate": null,
    "description": "Revised first installment",
    "entryType": "deposit",
    "status": "paid",
    "createdBy": {
      "id": "550e8400-e29b-41d4-a716-446655440000",
      "displayName": "Admin User",
      "email": "admin@example.com"
    },
    "createdAt": "2026-03-15T10:00:00.000Z",
    "updatedAt": "2026-03-15T10:30:00.000Z"
  }
}
```

**Error responses:**

| HTTP Status | Error Code                          | When                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             |
| ----------- | ----------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 400         | `VALIDATION_ERROR`                  | Invalid field values (amount <= 0, malformed or impossible date such as `2026-02-31`, etc.)                                                                                                                                                                                                                                                                                                                                                                                                                                                                                      |
| 400         | `REFUND_EXCEEDS_INVOICE`            | Refund-type entry, amount increased: gross sum of refunds would exceed the refund cap. `details` as on `POST` (`currentRefundSum` excludes this entry) |
| 400         | `INVALID_DEPOSIT_STATUS_TRANSITION` | Transition not allowed                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                           |
| 400         | `INVALID_DEPOSIT_DATE_FOR_STATUS`   | paidDate/claimedDate set when status doesn't support them                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                        |
| 401         | `UNAUTHORIZED`                      | No valid session                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                 |
| 404         | `NOT_FOUND`                         | Invoice or deposit does not exist, or deposit does not belong to invoice                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                         |

---

#### `DELETE /api/invoices/:invoiceId/deposits/:depositId`

Deletes a deposit. Deletions are never checked against the invoice amount or the refund cap (#2188).

**Auth required**: Yes

**Path parameters:**

| Parameter   | Type   | Description  |
| ----------- | ------ | ------------ |
| `invoiceId` | string | Invoice UUID |
| `depositId` | string | Deposit UUID |

**Response** (204 No Content): Empty body.

**Error responses:**

| HTTP Status | Error Code                      | When                                                                                                                                                                                                                              |
| ----------- | ------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 401         | `UNAUTHORIZED`                  | No valid session                                                                                                                                                                                                                  |
| 404         | `NOT_FOUND`                     | Invoice or deposit does not exist, or deposit does not belong to invoice                                                                                                                                                          |

---

### Vendor-Scoped Deposit Endpoints

The same deposit operations are also available under vendor scope for consistency:

- `GET   /api/vendors/:vendorId/invoices/:invoiceId/deposits`
- `POST   /api/vendors/:vendorId/invoices/:invoiceId/deposits`
- `PATCH  /api/vendors/:vendorId/invoices/:invoiceId/deposits/:depositId`
- `DELETE /api/vendors/:vendorId/invoices/:invoiceId/deposits/:depositId`

These endpoints follow the exact same specifications as their `/api/invoices` counterparts. The only difference is the URL path includes `vendorId` for consistency with vendor-scoped invoice operations. Both URL prefixes are equivalent and served by identical handlers.

---

### Standalone Invoice Endpoints

These endpoints provide cross-vendor access to invoices. They complement the vendor-scoped endpoints above and are useful for listing all invoices across all vendors or fetching a single invoice without knowing its vendor.

All standalone invoice endpoints require authentication. Both admin and member roles can perform all operations (no role restriction).

#### `GET /api/invoices`

Returns a paginated list of all invoices across all vendors. Supports filtering by status, vendor, and text search on invoice number, company name, or description.

**Auth required**: Yes

**Query parameters:**

| Parameter     | Type                                                          | Default | Constraints | Description                                                                                                                                        |
| ------------- | ------------------------------------------------------------- | ------- | ----------- | -------------------------------------------------------------------------------------------------------------------------------------------------- |
| `page`        | integer                                                       | `1`     | >= 1        | Page number (1-indexed)                                                                                                                            |
| `pageSize`    | integer                                                       | `25`    | 1-100       | Items per page                                                                                                                                     |
| `q`           | string                                                        | --      | Max 200     | Search in invoice number, company (vendor) name, or description (case-insensitive)                                                                                                      |
| `status`      | `pending` \| `paid` \| `claimed`                              | --      | --          | Filter by invoice status                                                                                                                           |
| `vendorId`    | string                                                        | --      | --          | Filter by vendor UUID                                                                                                                              |
| `amountMin`   | number                                                        | --      | --          | Filter: minimum invoice amount (inclusive)                                                                                                         |
| `amountMax`   | number                                                        | --      | --          | Filter: maximum invoice amount (inclusive)                                                                                                         |
| `dateFrom`    | string (YYYY-MM-DD)                                           | --      | --          | Filter: earliest invoice date (inclusive)                                                                                                          |
| `dateTo`      | string (YYYY-MM-DD)                                           | --      | --          | Filter: latest invoice date (inclusive)                                                                                                            |
| `dueDateFrom` | string (YYYY-MM-DD)                                           | --      | --          | Filter: earliest due date (inclusive)                                                                                                              |
| `dueDateTo`   | string (YYYY-MM-DD)                                           | --      | --          | Filter: latest due date (inclusive)                                                                                                                |
| `sortBy`      | `date` \| `amount` \| `status` \| `vendor_name` \| `due_date` | `date`  | --          | Sort field. See note below on `openOnly`'s default ordering.                                                                                       |
| `sortOrder`   | `asc` \| `desc`                                               | `desc`  | --          | Sort direction                                                                                                                                     |
| `openOnly`    | boolean                                                       | `false` | --          | Story #2046: return only open items — invoices with `status = 'pending'` or at least one deposit with `status = 'pending'` (of either `entryType`) |

**Response** (200 OK):

```json
{
  "invoices": [
    {
      "id": "inv-1",
      "vendorId": "v1",
      "vendorName": "ABC Construction",
      "invoiceNumber": "INV-2026-001",
      "amount": 2500.0,
      "date": "2026-03-15",
      "dueDate": "2026-04-15",
      "status": "pending",
      "notes": "First payment for foundation work",
      "budgetLines": [
        {
          "id": "ibl-1",
          "workItemBudgetId": "b1",
          "householdItemBudgetId": null,
          "itemizedAmount": 2500.0,
          "budgetLineDescription": "Foundation concrete materials",
          "categoryName": "Materials",
          "categoryColor": "#3B82F6",
          "plannedAmount": 8500.0
        }
      ],
      "remainingAmount": 0,
      "createdBy": {
        "id": "550e8400-e29b-41d4-a716-446655440000",
        "displayName": "Admin User",
        "email": "admin@example.com"
      },
      "createdAt": "2026-03-15T10:00:00.000Z",
      "updatedAt": "2026-03-15T10:00:00.000Z"
    }
  ],
  "pagination": {
    "page": 1,
    "pageSize": 25,
    "totalItems": 42,
    "totalPages": 2
  },
  "summary": {
    "pending": { "count": 5, "totalAmount": 12500.0 },
    "paid": { "count": 30, "totalAmount": 75000.0 },
    "claimed": { "count": 7, "totalAmount": 17500.0 },
    "quotation": { "count": 0, "totalAmount": 0.0 },
    "overdue": { "count": 2, "totalAmount": 5000.0 },
    "claimable": { "count": 5, "totalAmount": 12500.0 },
    "quotationCoveredByDeposits": 0.0,
    "openPayable": { "count": 5, "totalAmount": 25310.0 },
    "refundsDue": { "count": 1, "totalAmount": 1200.0 }
  },
  "filterMeta": {
    "amount": { "min": 150.0, "max": 25000.0 }
  }
}
```

**Notes:**

- The `summary` field is always the **global** unfiltered summary across all invoices, regardless of the current filter or search parameters. This provides consistent dashboard-level totals. This also applies to `summary.openPayable` and `summary.refundsDue` (Story #2046) — they do not change when `openOnly` or any other filter is applied.
- **`summary.claimable` is Ready to submit (#2232):** the money service's `getReadyToSubmit(db)`, i.e. `{ count: money.readyToSubmit.count, totalAmount: money.readyToSubmit.amount }` of `GET /api/budget/overview` (EPIC-21 contract 2, rule 9): the bank report's draw-down set over `bank_loan` / `credit_line` sources, `count` = distinct invoices. Own-funds and unfunded invoices never count. Global, like the rest of `summary`. `summary.quotationCoveredByDeposits` is unchanged (`computeQuotationCoveredByDeposits`).
- `summary.overdue` includes pending invoices with a `dueDate` before today (local time). This is a subset of `summary.pending` and helps highlight invoices requiring immediate attention.
- Results are sorted by `date` descending by default (newest invoices first). **Exception**: when `openOnly=true` and `sortBy` is omitted, results are instead sorted **ascending by earliest open due date** — the minimum of the invoice's own `dueDate` (when the invoice is `pending`) and the `dueDate`s of its `pending` deposits. Invoices with no dated open item sort last. Passing an explicit `sortBy` overrides this and behaves as usual.
- The `q` parameter matches the invoice number, the company (vendor) name, or the invoice description (notes) using case-insensitive substring matching; `%`, `_` and `\` match literally.
- **Story #2046 — `openOnly`:** when `true`, only invoices that are themselves `pending` or that carry at least one `pending` deposit (either `entryType`) are returned. Pagination (`totalItems`/`totalPages`) counts invoices only — deposits never consume page capacity. On these responses only, each invoice's `deposits` array is populated (see the note on `deposits` above) and each invoice carries an additional `openAmount` field:
  - `openAmount` = `(status === 'pending' ? max(0, amount − Σ deposit-type entries of any status) : 0) + Σ (pending deposit-type entries)`. Pending refunds are excluded from `openAmount` — they are reported separately via `summary.refundsDue`.
  - `summary.openPayable` = `{ count, totalAmount }` over **all** invoices (not just the current page/filter): `totalAmount` is the sum of every invoice's `openAmount`, `count` is the number of invoices with `openAmount > 0`. This total is computed from the exact same per-invoice figures returned in `openAmount` — summing `invoices[].openAmount` across every page of an `openOnly=true` result set, **with no other filters applied**, reproduces `summary.openPayable.totalAmount` exactly. If `q`, `vendorId`, or a date/amount range filter narrows the visible invoices, the summed `openAmount` values are only a subset and will not equal the (always global/filter-independent) `summary.openPayable.totalAmount`.
  - `summary.refundsDue` = `{ count, totalAmount }`: `totalAmount` is the sum of pending refund-type deposit amounts (positive), `count` is the number of invoices carrying at least one pending refund. Refunds are never netted into `openPayable`.
  - A `quotation` invoice with a pending deposit is returned (its pending deposit is an open item), but the invoice's own amount contributes nothing to `openAmount` or `openPayable`.

**Error responses:**

| HTTP Status | Error Code         | When                                                             |
| ----------- | ------------------ | ---------------------------------------------------------------- |
| 400         | `VALIDATION_ERROR` | Invalid query parameters (page < 1, pageSize out of range, etc.) |
| 401         | `UNAUTHORIZED`     | No valid session                                                 |

---

#### `GET /api/invoices/:invoiceId`

Returns a single invoice by ID, regardless of which vendor it belongs to.

**Auth required**: Yes

**Path parameters:**

| Parameter   | Type   | Description  |
| ----------- | ------ | ------------ |
| `invoiceId` | string | Invoice UUID |

**Response** (200 OK):

```json
{
  "invoice": {
    "id": "inv-1",
    "vendorId": "v1",
    "vendorName": "ABC Construction",
    "invoiceNumber": "INV-2026-001",
    "amount": 2500.0,
    "date": "2026-03-15",
    "dueDate": "2026-04-15",
    "status": "pending",
    "notes": "First payment for foundation work",
    "budgetLines": [
      {
        "id": "ibl-1",
        "workItemBudgetId": "b1",
        "householdItemBudgetId": null,
        "itemizedAmount": 2500.0,
        "budgetLineDescription": "Foundation concrete materials",
        "categoryName": "Materials",
        "categoryColor": "#3B82F6",
        "plannedAmount": 8500.0
      }
    ],
    "remainingAmount": 0,
    "createdBy": {
      "id": "550e8400-e29b-41d4-a716-446655440000",
      "displayName": "Admin User",
      "email": "admin@example.com"
    },
    "createdAt": "2026-03-15T10:00:00.000Z",
    "updatedAt": "2026-03-15T10:00:00.000Z"
  }
}
```

**Error responses:**

| HTTP Status | Error Code     | When                      |
| ----------- | -------------- | ------------------------- |
| 401         | `UNAUTHORIZED` | No valid session          |
| 404         | `NOT_FOUND`    | Invoice ID does not exist |

---

#### `POST /api/invoices/:invoiceId/convert-quotation`

Story #2107. Converts an invoice with `status: 'quotation'` into the final invoice **in place**. The call can set the final amount, dates, number, notes and status, re-amount the existing budget lines, and optionally link the final Paperless document. It is one atomic operation: every validation runs before any write, and all writes happen in a single SQLite transaction. The invoice keeps its `id`, vendor, deposits and budget-line links.

**Auth required**: Yes. Both admin and member roles may call it; there is no role restriction.

**Path parameters:**

| Parameter   | Type   | Description  |
| ----------- | ------ | ------------ |
| `invoiceId` | string | Invoice UUID |

**Request body** (`ConvertQuotationRequest` in `@cornerstone/shared`):

> The schema declares `additionalProperties: false`, but Fastify's default AJV options include `removeAdditional: true`. Unknown properties are therefore **silently dropped, not rejected**: the request proceeds as if they were absent.

```json
{
  "amount": 11800.0,
  "date": "2026-09-28",
  "invoiceNumber": "RE-2026-0412",
  "dueDate": "2026-10-12",
  "notes": "Final invoice after site measurement",
  "status": "pending",
  "conversionNote": "Converted from quotation (quoted 12,500.00 €) on 30.09.2026.",
  "budgetLines": [
    { "id": "ibl-1", "itemizedAmount": 7300.0 },
    { "id": "ibl-2", "itemizedAmount": 4500.0 }
  ],
  "paperlessDocumentId": 412
}
```

| Field                          | Type           | Required | Validation / semantics                                                                                                                                                                                   |
| ------------------------------ | -------------- | -------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `amount`                       | number         | Yes      | Final invoice amount, major units, > 0                                                                                                                                                                   |
| `date`                         | string         | Yes      | Final invoice date, ISO 8601 (YYYY-MM-DD). Must be a real calendar date: impossible dates such as `2026-02-31` are rejected (round-trip check)                                                           |
| `invoiceNumber`                | string \| null | No       | Max 100 characters. **Omitted** = keep the quotation's number; `null` = clear. The value is trimmed and a blank string is stored as `null`.                                                              |
| `dueDate`                      | string \| null | No       | ISO 8601, real calendar date. **Omitted** = keep the stored due date; `null` = clear. The effective due date (sent or stored) must be ≥ `date`, otherwise 400.                                           |
| `notes`                        | string \| null | No       | Max 10000 characters. The user's final notes **before** the history line. **Omitted** = keep the quotation's notes; `null` = clear them. See "Notes and the history line" below.                         |
| `status`                       | string         | Yes      | Target status, one of `pending`, `paid`. `paid` is a **status only**: the conversion records no payment date, and the `invoices` table has no paid-date column. `claimed` and `quotation` are rejected.  |
| `conversionNote`               | string         | Yes      | 1-1000 characters, and non-blank after trim. A **localized** history line composed by the client (the server has no i18n). Always appended to the notes.                                                 |
| `budgetLines`                  | array          | No       | Max 200 entries. Partial re-amounting of **existing** lines, see below. Omitted or `[]` = keep the current itemization unchanged.                                                                        |
| `budgetLines[].id`             | string         | Yes      | `invoice_budget_lines.id` (the `id` of an entry in `Invoice.budgetLines`). Must belong to this invoice; must not repeat within the array.                                                                |
| `budgetLines[].itemizedAmount` | number         | Yes      | New itemized amount for that line, major units, > 0                                                                                                                                                      |
| `paperlessDocumentId`          | integer        | No       | >= 1. Paperless-ngx document to link to the invoice with `attachmentType: 'invoice'`, see the document-link table below. Paperless is **not** contacted, so this works when Paperless is not configured. |

**Notes and the history line:**

The stored `notes` is `base + "\n\n" + conversionNote.trim()`, where `base` is the trimmed `notes` from the request (or the stored notes when `notes` is omitted). When `base` is empty or `null`, the stored value is the trimmed `conversionNote` alone. The **combined** value must be at most 10000 characters, otherwise the call returns `400 VALIDATION_ERROR`. Because `conversionNote` is required, every conversion made through the API leaves a trace in the invoice notes. Anything the client wants to record about the conversion (for example the quoted amount, or that the final payment was marked paid) goes into this free-text line. There is no structured field for it.

**Budget lines (partial update):**

- Only the lines listed in `budgetLines` change. Every other line of the invoice keeps its `itemizedAmount`.
- Lines cannot be added or removed here. To itemize new lines, use `POST /api/invoices/:invoiceId/budget-lines` or auto-itemize after the conversion.
- The itemized-sum rule is checked against the **resulting** itemization (each listed line's new amount plus every unlisted line's current amount) and the new `amount`. It uses the tolerant `exceedsAmount` comparison. This applies even when `budgetLines` is omitted: a final amount below the existing itemized total is rejected with `ITEMIZED_SUM_EXCEEDS_INVOICE`.

**Deposits:**

Deposits are never modified and never block conversion; net deposits may exceed `amount` (#2188).

**Document link (`paperlessDocumentId`):**

The endpoint looks up an existing link with `entityType: 'invoice'`, this `invoiceId` and this `paperlessDocumentId`:

| Existing link                                | Result                                                                                                                   |
| -------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------ |
| None                                         | A new link is created with `attachmentType: 'invoice'`                                                                   |
| `attachmentType: 'invoice'`                  | No-op                                                                                                                    |
| `attachmentType: null` (untagged)            | Upgraded in place to `'invoice'`                                                                                         |
| `attachmentType: 'quotation'` or `'deposit'` | `409 DUPLICATE_DOCUMENT_LINK`, and the whole conversion is rolled back. The quotation or deposit link is left unchanged. |

**Atomicity and side effects:**

- The whole operation runs in one transaction. It re-reads the invoice and runs every check, including the document-link tier decision, before the first write. Only then does it write the invoice, the line amounts and the document link. If any step fails, **nothing** is changed; there is no half-converted invoice.
- The status check runs inside the transaction, so a second concurrent conversion of the same invoice gets `409 INVOICE_NOT_QUOTATION`.
- The `invoice_status` diary auto-event (`quotation` → the target status) is written **after** the transaction commits, as for `PATCH`. From #2223 the event is always written (`DIARY_AUTO_EVENTS` is removed, ADR-040 §8) and carries the converting user in `created_by`. Diary write failures are swallowed and logged, so they can neither roll back the conversion nor fail the request.
- The endpoint is not idempotent: once the invoice is converted, a repeat call returns `409 INVOICE_NOT_QUOTATION`.

**Response** (200 OK): `{ "invoice": Invoice }`, the full invoice (see Invoice Response Shape) re-read after commit. `status`, `amount`, `date`, `dueDate`, `invoiceNumber`, `notes`, `budgetLines[].itemizedAmount`, `remainingAmount`, `deposits` and `finalPaymentAmount` reflect the conversion.

**Error responses:**

| HTTP Status | Error Code                      | When                                                                                                                                                                                                                                                         |
| ----------- | ------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| 400         | `VALIDATION_ERROR`              | Schema failure (missing required field, `status` not `pending`/`paid`, bad date format, length limits), impossible calendar date, effective due date (sent or stored) < `date`, blank `conversionNote`, combined notes > 10000, duplicate `budgetLines[].id` |
| 400         | `ITEMIZED_SUM_EXCEEDS_INVOICE`  | The resulting itemized total exceeds `amount`. `details`: `{ invoiceTotal, itemizedTotal }`                                                                                                                                                                  |
| 401         | `UNAUTHORIZED`                  | No valid session                                                                                                                                                                                                                                             |
| 404         | `NOT_FOUND`                     | The invoice does not exist, or a `budgetLines[].id` is not a line of this invoice ("Invoice budget line not found in this invoice")                                                                                                                          |
| 409         | `INVOICE_NOT_QUOTATION`         | The invoice's current status is not `quotation`. `details`: `{ status }` (the current status)                                                                                                                                                                |
| 409         | `DUPLICATE_DOCUMENT_LINK`       | `paperlessDocumentId` is already linked to this invoice on the `quotation` or `deposit` tier                                                                                                                                                                 |

Checks run in this order. When a request breaks several rules, the first failure in this order is returned:

1. Request-schema validation (Fastify/AJV, before the handler runs): `400 VALIDATION_ERROR`. For example, `status: 'claimed'` sent to an already-converted invoice gets 400, not 409.
2. Invoice exists: `404 NOT_FOUND`.
3. Invoice status is `quotation`: `409 INVOICE_NOT_QUOTATION`.
4. Fields (amount, calendar dates, effective due date ≥ `date`): `400 VALIDATION_ERROR`.
5. Notes (non-blank `conversionNote`, combined length ≤ 10000): `400 VALIDATION_ERROR`.
6. Budget lines (duplicate ids: `400`; id not on this invoice: `404`).
7. Itemized sum: `400 ITEMIZED_SUM_EXCEEDS_INVOICE`.
8. Document-link lookup and tier decision: `409 DUPLICATE_DOCUMENT_LINK`.

Only then are the invoice, the line amounts and the document link written. Every check precedes every write.

---

### Budget Source Response Shape

```typescript
type BudgetSourceType = 'bank_loan' | 'credit_line' | 'savings' | 'other' | 'discretionary';
type BudgetSourceStatus = 'active' | 'exhausted' | 'closed';

interface BudgetSourceResponse {
  id: string;
  name: string;
  sourceType: BudgetSourceType;
  totalAmount: number;
  usedAmount: number; // Computed: SUM(planned_amount) of linked budget lines (planned allocation perspective)
  availableAmount: number; // Computed: totalAmount - usedAmount (planned perspective)
  claimedAmount: number; // Computed: aggregates per-deposit 'claimed' contributions (proportional split) + residual when parent invoice is 'claimed'
  actualAvailableAmount: number; // Computed: totalAmount - claimedAmount (actual perspective)
  paidAmount: number; // Computed: aggregates per-deposit 'paid'+'claimed' (everything-non-pending) contributions (proportional split) + residual when parent invoice is 'paid'/'claimed'
  projectedAmount: number; // Computed: blended projection using confidence margins for non-invoiced lines
  isDiscretionary: boolean; // true for the system-managed Discretionary Funding source
  interestRate: number | null;
  terms: string | null;
  notes: string | null;
  reference: string | null; // Reference identifier (e.g., account number, contract ID) for Bank Report Wizard; Story #1877
  contactAddress: string | null; // Contact address for the source (e.g., bank address) for Bank Report Wizard; Story #1877
  status: BudgetSourceStatus;
  createdBy: UserSummary | null;
  createdAt: string; // ISO 8601
  updatedAt: string; // ISO 8601
}
```

**Notes on computed fields:**

- `usedAmount` represents the **planned allocation perspective** -- summed over all `work_item_budgets` and `household_item_budgets` rows referencing this source: an invoiced line contributes its `itemized_amount`, a non-invoiced line its VAT-effective `planned_amount` (a net line, `includes_vat = 0`, is grossed up by `1 + VAT_RATE` (server config `vatRate`, default `0.19`, exposed by `GET /api/config`), rounded to cents, exactly like `projectedAmount`). It reflects how much of the source has been earmarked for budget lines, on the same gross basis as `totalAmount`.
- `availableAmount` is `totalAmount - usedAmount`, showing how much planned capacity remains (VAT-effective, because `usedAmount` is).
- `claimedAmount` represents the **actual drawdown perspective** -- the sum of `claimed` contributions from invoices linked (via `invoice_budget_lines`) to budget lines referencing this source. When an invoice has deposits, contributions are split proportionally across deposit statuses and the residual amount (see "Deposit-aware aggregation" below).
- `unclaimedAmount` represents the sum of `paid` contributions (non-claimed, non-pending) from linked invoices, using the same proportional split.
- `paidAmount` equals `claimedAmount + unclaimedAmount` (i.e., all non-pending contributions).
- For the own-funds source (`isDiscretionary: true`), `paidAmount` and `claimedAmount` (and so `unclaimedAmount`) include the lines **assigned to it by id** (`budget_source_id` = its id), plus lines without a source and invoice remainders. Before #2228 the lines assigned by id were left out (bug fix). The money service's `sources[].paid` / `submitted` use the same figures.
- `actualAvailableAmount` is `totalAmount - claimedAmount`, showing how much of the source's funds remain after actual drawdowns.
- `projectedAmount` is a blended projection: invoiced budget lines use actual cost, non-invoiced lines apply confidence margins to `planned_amount`. A net line (`includes_vat = 0`) has its planned amount grossed up by `1 + VAT_RATE` (server config `vatRate`, default `0.19`, exposed by `GET /api/config`) before the margin is applied, the same as the budget overview and breakdown.
- `isDiscretionary` is `true` only for the system-managed "Discretionary Funding" source (seeded by migration 0021). This source captures invoice remainder amounts and budget lines with no assigned source. It cannot be deleted or have its `sourceType` changed.

**Deposit-aware aggregation:** When an invoice has deposits, each `invoice_budget_lines` row's contribution is split proportionally:

- Each deposit `d` contributes `ibl.itemizedAmount × (d.amount / invoice.amount)` under `d.status` (e.g., a 5000€ deposit on a 10000€ invoice contributes 50% of the itemized amount under that deposit's status).
- The residual contributes `ibl.itemizedAmount × ((invoice.amount − Σ d.amount) / invoice.amount)` under the parent invoice's `status`.
- Zero-deposit invoices behave identically to before: 100% of `ibl.itemizedAmount` contributes under the parent invoice's `status`.
- Implemented in `server/src/services/shared/depositAggregateUtils.ts`.

**Tagged-deposit aggregation (Story #1891):** Source reports use two independent aggregation rails:

- **Rail A (line-derived, pro-rata; tagged deposits omitted from the line apportionment only)**: Each `invoice_budget_lines` row's contribution for the source uses the pro-rata split above, BUT deposits with non-null `budget_source_id` do **not** receive a pro-rata apportionment across the invoice's budget lines — Rail B already credits them 100% to their own source. A tagged deposit **remains in the residual denominator**: the residual is `(invoice.amount − Σ non-refund deposit amounts) / invoice.amount` over **all** deposits, tagged or not, exactly as in the untagged pro-rata formula above. Omitting a tagged deposit from the residual as well would let the residual re-absorb money Rail B has already counted, double-counting it (fixed in #1894; the pre-fix text described that buggy behaviour). Note the residual fraction is invoice-level, so a deposit tagged to source A also reduces the Rail A share of a line belonging to source B on the same invoice — this is what makes the rails reconcile. This rail produces zero contribution to the source if the invoice has zero budget lines for that source and only tagged deposits to other sources.
- **Rail B (deposit-direct, 100% to source)**: The sum of all `invoice_deposits` rows where `budget_source_id = sourceId`, signed by `entryType` (`deposit` = +, `refund` = -), filtered to the report's target status slice (e.g., `claimed`, `paid`, or `pending` depending on report type). These deposits contribute 100% of their amount to their source, independent of budget lines. A deposit-only invoice (zero ibls for source) appears in the report if it has ≥1 tagged deposit.
- **Combined**: `allocatedAmount = round2dp(railA + railB)`. `lineKind` derives from the combined sign. `unallocatedInvoices` excludes invoices with ≥1 tagged deposit to the source.
- **Reconciliation invariant**: for a single invoice fully covered by budget lines, summing `allocatedAmount` across **all** sources reconstructs the invoice amount exactly. Example — a 1000€ paid invoice with a 600€ line to source A, a 400€ line to source B, and a 150€ deposit tagged to A: residual fraction is `(1000 − 150) / 1000 = 0.85`, so A gets `600 × 0.85 + 150 = 660` and B gets `400 × 0.85 = 340`, totalling 1000.

---

### Budget Source Endpoints

Budget sources represent financing sources for the construction project (e.g., bank loans, credit lines, savings). Budget sources are a small collection and are NOT paginated. All budget source endpoints require authentication. Both admin and member roles can perform all budget source operations (no role restriction).

#### `GET /api/budget-sources`

Returns all budget sources. Non-discretionary sources are sorted alphabetically by name first, followed by the discretionary source last.

**Auth required**: Yes

**Response** (200 OK):

```json
{
  "budgetSources": [
    {
      "id": "bs-1",
      "name": "ABC Bank Mortgage",
      "sourceType": "bank_loan",
      "totalAmount": 350000.0,
      "usedAmount": 125000.0,
      "availableAmount": 225000.0,
      "claimedAmount": 45000.0,
      "actualAvailableAmount": 305000.0,
      "paidAmount": 30000.0,
      "projectedAmount": 140000.0,
      "isDiscretionary": false,
      "interestRate": 3.5,
      "terms": "30-year fixed, monthly payments",
      "notes": "Primary financing source",
      "status": "active",
      "createdBy": {
        "id": "550e8400-e29b-41d4-a716-446655440000",
        "displayName": "Admin User",
        "email": "admin@example.com"
      },
      "createdAt": "2026-02-20T10:00:00.000Z",
      "updatedAt": "2026-02-20T10:00:00.000Z"
    }
  ]
}
```

**Error responses:**

| HTTP Status | Error Code     | When             |
| ----------- | -------------- | ---------------- |
| 401         | `UNAUTHORIZED` | No valid session |

---

#### `POST /api/budget-sources`

Creates a new budget source.

**Auth required**: Yes

**Request body:**

```json
{
  "name": "ABC Bank Mortgage",
  "sourceType": "bank_loan",
  "totalAmount": 350000.0,
  "interestRate": 3.5,
  "terms": "30-year fixed, monthly payments",
  "notes": "Primary financing source",
  "status": "active"
}
```

| Field            | Type           | Required | Validation                                                                                    |
| ---------------- | -------------- | -------- | --------------------------------------------------------------------------------------------- |
| `name`           | string         | Yes      | 1-200 characters                                                                              |
| `sourceType`     | string         | Yes      | One of: `bank_loan`, `credit_line`, `savings`, `other` (note: `discretionary` is not allowed) |
| `totalAmount`    | number         | Yes      | Must be > 0                                                                                   |
| `interestRate`   | number \| null | No       | 0-100 if provided                                                                             |
| `terms`          | string \| null | No       | Free text                                                                                     |
| `notes`          | string \| null | No       | Free text                                                                                     |
| `reference`      | string \| null | No       | 0-200 characters; reference identifier (account number, contract ID) for Bank Report Wizard   |
| `contactAddress` | string \| null | No       | 0-500 characters; contact address (e.g., bank address) for Bank Report Wizard                 |
| `status`         | string         | No       | One of: `active`, `exhausted`, `closed`. Default: `active`                                    |

The `createdBy` field is automatically set to the authenticated user's ID. The `discretionary` source type is reserved for the system-seeded Discretionary Funding source and cannot be used in create requests.

**Response** (201 Created):

```json
{
  "budgetSource": {
    "id": "bs-1",
    "name": "ABC Bank Mortgage",
    "sourceType": "bank_loan",
    "totalAmount": 350000.0,
    "usedAmount": 0,
    "availableAmount": 350000.0,
    "claimedAmount": 0,
    "actualAvailableAmount": 350000.0,
    "paidAmount": 0,
    "projectedAmount": 0,
    "isDiscretionary": false,
    "interestRate": 3.5,
    "terms": "30-year fixed, monthly payments",
    "notes": "Primary financing source",
    "status": "active",
    "createdBy": {
      "id": "550e8400-e29b-41d4-a716-446655440000",
      "displayName": "Admin User",
      "email": "admin@example.com"
    },
    "createdAt": "2026-02-20T14:00:00.000Z",
    "updatedAt": "2026-02-20T14:00:00.000Z"
  }
}
```

**Error responses:**

| HTTP Status | Error Code         | When                                                                                                               |
| ----------- | ------------------ | ------------------------------------------------------------------------------------------------------------------ |
| 400         | `VALIDATION_ERROR` | Empty name, name too long, missing/invalid sourceType, totalAmount <= 0, interestRate out of range, invalid status |
| 401         | `UNAUTHORIZED`     | No valid session                                                                                                   |

---

#### `GET /api/budget-sources/:id`

Returns a single budget source with computed allocation and drawdown fields.

**Auth required**: Yes

**Path parameters:**

| Parameter | Type   | Description        |
| --------- | ------ | ------------------ |
| `id`      | string | Budget source UUID |

**Response** (200 OK):

```json
{
  "budgetSource": {
    "id": "bs-1",
    "name": "ABC Bank Mortgage",
    "sourceType": "bank_loan",
    "totalAmount": 350000.0,
    "usedAmount": 125000.0,
    "availableAmount": 225000.0,
    "claimedAmount": 45000.0,
    "actualAvailableAmount": 305000.0,
    "paidAmount": 30000.0,
    "projectedAmount": 140000.0,
    "isDiscretionary": false,
    "interestRate": 3.5,
    "terms": "30-year fixed, monthly payments",
    "notes": "Primary financing source",
    "status": "active",
    "createdBy": {
      "id": "550e8400-e29b-41d4-a716-446655440000",
      "displayName": "Admin User",
      "email": "admin@example.com"
    },
    "createdAt": "2026-02-20T10:00:00.000Z",
    "updatedAt": "2026-02-20T10:00:00.000Z"
  }
}
```

**Error responses:**

| HTTP Status | Error Code     | When                            |
| ----------- | -------------- | ------------------------------- |
| 401         | `UNAUTHORIZED` | No valid session                |
| 404         | `NOT_FOUND`    | Budget source ID does not exist |

---

#### `PATCH /api/budget-sources/:id`

Updates a budget source's fields. All fields are optional; only provided fields are updated. The `updatedAt` timestamp is set automatically.

**Auth required**: Yes

**Path parameters:**

| Parameter | Type   | Description        |
| --------- | ------ | ------------------ |
| `id`      | string | Budget source UUID |

**Request body** (all fields optional, at least one required):

```json
{
  "name": "ABC Bank Mortgage (Updated)",
  "sourceType": "bank_loan",
  "totalAmount": 400000.0,
  "interestRate": 3.25,
  "terms": "Updated terms",
  "notes": "Updated notes",
  "status": "active"
}
```

| Field            | Type           | Validation                                                                                    |
| ---------------- | -------------- | --------------------------------------------------------------------------------------------- |
| `name`           | string         | 1-200 characters                                                                              |
| `sourceType`     | string         | One of: `bank_loan`, `credit_line`, `savings`, `other` (note: `discretionary` is not allowed) |
| `totalAmount`    | number         | Must be > 0                                                                                   |
| `interestRate`   | number \| null | 0-100 if provided; null clears the field                                                      |
| `terms`          | string \| null | null clears the field                                                                         |
| `notes`          | string \| null | null clears the field                                                                         |
| `reference`      | string \| null | 0-200 characters; null clears the field                                                       |
| `contactAddress` | string \| null | 0-500 characters; null clears the field                                                       |
| `status`         | string         | One of: `active`, `exhausted`, `closed`                                                       |

**Response** (200 OK):

Returns the updated `BudgetSourceResponse` object wrapped in `{ "budgetSource": ... }`. When the call changed `status`, the body also carries a top-level `undo` sibling of `budgetSource` ([contract 11](#11-status-undo-by-snapshot--implemented-2209-story-13-)); Undo restores `status` and `updatedAt` only.

**Error responses:**

| HTTP Status | Error Code         | When                                     |
| ----------- | ------------------ | ---------------------------------------- |
| 400         | `VALIDATION_ERROR` | No fields provided, invalid field values |
| 401         | `UNAUTHORIZED`     | No valid session                         |
| 404         | `NOT_FOUND`        | Budget source ID does not exist          |

---

#### `DELETE /api/budget-sources/:id`

Deletes a budget source. Fails with 409 Conflict if the source is referenced by budget lines (via `work_item_budgets.budget_source_id` or `household_item_budgets.budget_source_id`), or if the source is the system-managed discretionary source.

**Auth required**: Yes

**Path parameters:**

| Parameter | Type   | Description        |
| --------- | ------ | ------------------ |
| `id`      | string | Budget source UUID |

**Response** (204 No Content): Empty body.

**Error responses:**

| HTTP Status | Error Code             | When                                                              |
| ----------- | ---------------------- | ----------------------------------------------------------------- |
| 401         | `UNAUTHORIZED`         | No valid session                                                  |
| 404         | `NOT_FOUND`            | Budget source ID does not exist                                   |
| 409         | `BUDGET_SOURCE_IN_USE` | Budget source is referenced by budget lines and cannot be deleted |
| 409         | `DISCRETIONARY_SOURCE` | The discretionary funding source cannot be deleted                |

**Notes:**

- The `DISCRETIONARY_SOURCE` error is returned when attempting to delete the system-managed Discretionary Funding source:
  ```json
  {
    "error": {
      "code": "DISCRETIONARY_SOURCE",
      "message": "The discretionary funding source cannot be deleted"
    }
  }
  ```
- `BUDGET_SOURCE_IN_USE`: `details` is **not sent**: the error is raised with `suppressDetails` (#315 hardening), so its counts reach only the server log and the response carries `code` and `message` alone. Server-side counts (log only): `budgetLineCount`.
- Budget sources with no budget line references can be freely deleted.

---

#### `GET /api/budget-sources/:sourceId/budget-lines`

Retrieves all budget lines allocated to a specific budget source, grouped by parent entity type (work item vs household item).

**Auth required**: Yes

**Path parameters:**

| Parameter  | Type   | Description        |
| ---------- | ------ | ------------------ |
| `sourceId` | string | Budget source UUID |

**Response** (200 OK):

```typescript
interface BudgetSourceBudgetLine extends BaseBudgetLine {
  parentId: string;
  parentName: string;
  area: AreaSummary | null;
  hasClaimedInvoice: boolean;
}

interface BudgetSourceBudgetLinesResponse {
  workItemLines: BudgetSourceBudgetLine[];
  householdItemLines: BudgetSourceBudgetLine[];
}
```

**Response shape** (JSON):

```json
{
  "workItemLines": [
    {
      "id": "budget-line-uuid",
      "description": "Optional description",
      "plannedAmount": 1500.0,
      "confidence": "quote",
      "confidenceMargin": 0.05,
      "budgetCategory": {
        "id": "cat-uuid",
        "name": "Materials",
        "description": "Building materials",
        "color": "#FF5733",
        "translationKey": "category.materials",
        "sortOrder": 1,
        "createdAt": "2026-02-07T12:00:00.000Z",
        "updatedAt": "2026-02-07T12:00:00.000Z"
      },
      "budgetSource": {
        "id": "source-uuid",
        "name": "Bank Loan",
        "sourceType": "bank_loan"
      },
      "vendor": {
        "id": "vendor-uuid",
        "name": "Home Depot",
        "trade": null
      },
      "actualCost": 500.0,
      "actualCostPaid": 250.0,
      "invoiceCount": 2,
      "invoiceLink": {
        "invoiceBudgetLineId": "ibl-uuid",
        "invoiceId": "invoice-uuid",
        "invoiceNumber": "INV-001",
        "invoiceDate": "2026-02-05T00:00:00.000Z",
        "invoiceStatus": "claimed",
        "itemizedAmount": 250.0,
        "vendorId": "vendor-uuid",
        "vendorName": "Home Depot"
      },
      "quantity": 10,
      "unit": "pieces",
      "unitPrice": 150.0,
      "includesVat": true,
      "createdBy": {
        "id": "user-uuid",
        "displayName": "John Doe",
        "email": "john@example.com"
      },
      "createdAt": "2026-02-07T12:00:00.000Z",
      "updatedAt": "2026-02-07T12:00:00.000Z",
      "parentId": "work-item-uuid",
      "parentName": "Foundation Work",
      "area": {
        "id": "area-uuid",
        "name": "Foundation",
        "color": "#FF5733"
      },
      "hasClaimedInvoice": true
    }
  ],
  "householdItemLines": []
}
```

**Field notes:**

- `BaseBudgetLine` extends with four additional fields:
  - `parentId`: The work item or household item ID that owns this budget line
  - `parentName`: The title (work item) or name (household item) of the parent entity
  - `area`: The area that the parent entity is assigned to (null if parent has no area)
  - `hasClaimedInvoice`: Boolean — `true` if any linked invoice has `status = 'claimed'` OR any deposit on a linked invoice has `status = 'claimed'`. This is a status-existence check (not an amount threshold): a pending invoice with a claimed deposit returns `true`; a claimed invoice whose residual is fully absorbed by non-claimed deposits also returns `true`. Fixed in #1897 to be deposit-aware.
- `actualCost`: Sum of itemized amounts from all linked invoices including quotations (any status). For quotation-linked lines, treat as a point estimate and apply ±5% (`CONFIDENCE_MARGINS.quote`) when surfacing a min/max range. See "Quotation handling for `actualCost`".
- `actualCostPaid`: Deposit-aware proportional sum for 'paid'/'claimed' statuses. Each linked invoice's itemized amount is split proportionally across its deposits; each portion is counted if its contributing status is 'paid' or 'claimed'. When an invoice has no deposits the full itemized amount counts if the invoice's own status is 'paid' or 'claimed'. Quotations are always excluded. Fixed in #1897 to be deposit-aware (was previously whole-invoice-by-parent-status).
- `invoiceLink`: The first linked invoice summary (null if no invoices linked); reflects the primary invoice for the budget line. Includes denormalized `vendorId` / `vendorName` so callers do not need a separate vendor fetch.
- The `area` field in the response is null if the parent work item/household item has no area assignment
- All invoice and related data is computed at query time (not stored)

**Sorting:**

Lines within each group (`workItemLines`, `householdItemLines`) are sorted by:

1. **Area name** (ascending, nulls last)
2. **Parent item name** (ascending)
3. **Created at** (ascending)

**Error responses:**

| HTTP Status | Error Code     | When                            |
| ----------- | -------------- | ------------------------------- |
| 401         | `UNAUTHORIZED` | No valid session                |
| 404         | `NOT_FOUND`    | Budget source ID does not exist |

---

#### `PATCH /api/budget-sources/:sourceId/budget-lines/move`

Move budget lines from the current budget source to a target budget source.

**Auth required**: Yes

**Path parameters:**

| Parameter  | Type   | Description        |
| ---------- | ------ | ------------------ |
| `sourceId` | string | Source budget UUID |

**Request body:**

```typescript
interface MoveBudgetLinesRequest {
  workItemBudgetIds: string[];
  householdItemBudgetIds: string[];
  targetSourceId: string;
}
```

```json
{
  "workItemBudgetIds": ["budget-line-uuid-1", "budget-line-uuid-2"],
  "householdItemBudgetIds": ["household-budget-line-uuid"],
  "targetSourceId": "target-source-uuid"
}
```

**Response** (200 OK):

```typescript
interface MoveBudgetLinesResponse {
  movedWorkItemLines: number;
  movedHouseholdItemLines: number;
}
```

```json
{
  "movedWorkItemLines": 2,
  "movedHouseholdItemLines": 1
}
```

**Validation order:**

The endpoint validates in this specific order:

1. Source budget source exists (404 if missing)
2. Target source ID is different from source ID (400 SAME_SOURCE if equal)
3. Target budget source exists (404 if missing)
4. At least one budget line ID is provided (400 EMPTY_SELECTION if both arrays empty)
5. All budget line IDs belong to the source (409 STALE_OWNERSHIP if any missing or belong to different source)

**Error responses:**

| HTTP Status | Error Code        | When                                                               |
| ----------- | ----------------- | ------------------------------------------------------------------ |
| 400         | `SAME_SOURCE`     | targetSourceId equals sourceId                                     |
| 400         | `EMPTY_SELECTION` | Both workItemBudgetIds and householdItemBudgetIds are empty arrays |
| 401         | `UNAUTHORIZED`    | No valid session                                                   |
| 404         | `NOT_FOUND`       | Source or target budget source does not exist                      |
| 409         | `STALE_OWNERSHIP` | Any budget line ID is missing or belongs to a different source     |

**Behavior:**

- The operation is atomic: either all budget lines are moved or none are (wrapped in a transaction).
- Budget lines retain all their properties (planned amount, category, vendor, etc.) and only their `budget_source_id` and `updated_at` are changed.
- Both empty arrays are allowed only if at least one is non-empty; providing two empty arrays triggers EMPTY_SELECTION.

---

### Subsidy Program Response Shape

A subsidy program (UI: "grant") as returned by every endpoint below (`SubsidyProgram`, `shared/src/types/subsidyProgram.ts`):

```json
{
  "id": "sp-1",
  "name": "Efficient heating grant",
  "description": "Grant for replacing an old boiler",
  "eligibility": "Owner-occupied homes",
  "reductionType": "percentage",
  "reductionValue": 20,
  "applicationStatus": "applied",
  "applicationDeadline": "2026-12-31",
  "notes": null,
  "maximumAmount": 5000,
  "applicableCategories": [{ "id": "bc-1", "name": "Heating", "...": "Budget Category shape" }],
  "includesNoCategoryItems": false,
  "createdBy": { "id": "u-1", "displayName": "Example User", "email": "user@example.com" },
  "createdAt": "2026-03-01T10:00:00.000Z",
  "updatedAt": "2026-03-02T09:30:00.000Z"
}
```

| Field | Type | Description |
| --- | --- | --- |
| `reductionType` | string | `percentage` or `fixed` |
| `reductionValue` | number | > 0; at most 100 when `reductionType` is `percentage` |
| `applicationStatus` | string | `eligible`, `applied`, `approved`, `received`, `rejected` |
| `applicationDeadline` | string \| null | Stored as sent (not validated as a date) |
| `maximumAmount` | number \| null | Cap on the grant amount, > 0, or null for no cap |
| `applicableCategories` | `BudgetCategory[]` | The budget categories the grant applies to ([Budget Category Response Shape](#budget-category-response-shape)), ordered by category `sortOrder`, then name |
| `includesNoCategoryItems` | boolean | Whether cost lines without a budget category also qualify |
| `createdBy` | `UserSummary` \| null | null when the creating user was deleted |

### Subsidy Program Endpoints

All endpoints require a valid session (member or admin).

#### `GET /api/subsidy-programs`

Lists all subsidy programs, sorted by name ascending. Not paginated.

**Response** (200 OK): `{ "subsidyPrograms": SubsidyProgram[] }`

**Error responses:** `401 UNAUTHORIZED`.

---

#### `POST /api/subsidy-programs`

Creates a subsidy program. Request fields are those of `PATCH` below; `name`, `reductionType` and `reductionValue` are required, `applicationStatus` defaults to `eligible`, `includesNoCategoryItems` to `false`, and the other fields to `null` / no categories. `createdBy` is the requesting user.

**Response** (201 Created): `{ "subsidyProgram": SubsidyProgram }`

**Error responses:** `400 VALIDATION_ERROR` (as for `PATCH`, plus a missing required field); `401 UNAUTHORIZED`.

---

#### `GET /api/subsidy-programs/:id`

**Response** (200 OK): `{ "subsidyProgram": SubsidyProgram }`

**Error responses:** `401 UNAUTHORIZED`; `404 NOT_FOUND` (no program with that id).

---

#### `PATCH /api/subsidy-programs/:id`

Updates a subsidy program. All fields are optional; only provided fields change, and `updatedAt` is set on every successful call.

**Path parameters:**

| Parameter | Type   | Description          |
| --------- | ------ | -------------------- |
| `id`      | string | Subsidy program UUID |

**Request body** (at least one field):

```json
{
  "applicationStatus": "approved",
  "maximumAmount": 4000,
  "categoryIds": ["bc-1", "bc-2"]
}
```

| Field | Type | Validation |
| --- | --- | --- |
| `name` | string | 1–200 characters after trimming; stored trimmed |
| `reductionType` | string | `percentage` or `fixed` |
| `reductionValue` | number | > 0. The percentage cap is checked on the effective pair: when the resulting `reductionType` (the request's, else the stored one) is `percentage`, the resulting `reductionValue` (the request's, else the stored one) must be at most 100. So a request that only switches `reductionType` to `percentage` is rejected while the stored value is over 100 |
| `description` | string \| null | No length limit; null clears |
| `eligibility` | string \| null | No length limit; null clears |
| `applicationStatus` | string | `eligible`, `applied`, `approved`, `received`, `rejected`. Any status may follow any other (no transition rules) |
| `applicationDeadline` | string \| null | Not validated as a date; null clears |
| `notes` | string \| null | No length limit; null clears |
| `maximumAmount` | number \| null | > 0, or null for no cap |
| `categoryIds` | string[] | **Replaces** all applicable categories (`[]` removes them all). Every id must be an existing budget category |
| `includesNoCategoryItems` | boolean | |

Unknown fields are stripped by AJV (`removeAdditional`), not rejected; a body left empty after stripping returns `400 VALIDATION_ERROR`.

**Side effects:**

- When `applicationStatus` changes, a `subsidy_status` system event is written (ADR-020; de-duplicated per ADR-040 W1 and W3). Sending the current status again writes nothing.
- When `applicationStatus` changes, the body carries an Undo token ([contract 11](#11-status-undo-by-snapshot--implemented-2209-story-13-)); Undo restores `applicationStatus` and `updatedAt` only.

**Response** (200 OK): `{ "subsidyProgram": SubsidyProgram }`, plus a top-level `undo` sibling when a token was issued:

```json
{
  "subsidyProgram": { "id": "sp-1", "applicationStatus": "approved", "...": "SubsidyProgram" },
  "undo": { "token": "u_6f1c0d9e2a7b4c5d8e9f0a1b2c3d4e5f", "expiresAt": "2026-10-06T09:00:30.000Z" }
}
```

`undo` is absent (never `null`) when `applicationStatus` did not change.

**Error responses:**

| HTTP Status | Error Code | When |
| --- | --- | --- |
| 400 | `VALIDATION_ERROR` | No fields; a field fails its rule above (bad enum, `reductionValue` ≤ 0 or a percentage over 100, `maximumAmount` ≤ 0, name blank or over 200 characters, unknown or duplicate `categoryIds`) |
| 401 | `UNAUTHORIZED` | No valid session |
| 404 | `NOT_FOUND` | No program with that id |

---

#### `DELETE /api/subsidy-programs/:id`

Deletes a subsidy program, its category links, its purchase links (`household_item_subsidies`) and its document links. `GET /api/delete-impact/subsidy_program/:id` (contract 19) returns these counts in advance.

**Response** (204 No Content): Empty body.

**Error responses:**

| HTTP Status | Error Code | When |
| --- | --- | --- |
| 401 | `UNAUTHORIZED` | No valid session |
| 404 | `NOT_FOUND` | No program with that id |
| 409 | `SUBSIDY_PROGRAM_IN_USE` | Tasks are linked to the program (`work_item_subsidies`); `details` not sent (#315, `workItemCount` is logged only) |

---

### Budget Overview Response Shape

The budget overview provides aggregated project-level budget data. All fields are **computed** (not stored in the database). The response is `{ overview: BudgetOverview; money: MoneySummary }`; `money` is the money service's figure set (ADR-039, [EPIC-21 contract 2](#2-money-service-fields--implemented-2228-story-31-)) and is what new UI reads. `overview` holds the legacy fields, kept until their last consumer moves.

```typescript
type ConfidenceLevel = 'own_estimate' | 'professional_estimate' | 'quote' | 'invoice';

// Margin factors: own_estimate=0.20, professional_estimate=0.10, quote=0.05, invoice=0.00
const CONFIDENCE_MARGINS: Record<ConfidenceLevel, number>;

interface BudgetOverviewResponse {
  overview: BudgetOverview;
  money: MoneySummary; // EPIC-21 contract 2 (#2228)
}

interface BudgetOverview {
  availableFunds: number; // SUM(total_amount) of active budget sources
  sourceCount: number; // Count of active budget sources

  minPlanned: number; // legacy cost figure (unchanged by #2228)
  maxPlanned: number; // legacy cost figure (unchanged by #2228)

  actualCost: number; // Sum of itemized amounts from all linked invoices (any status, INCLUDING quotations)
  actualCostPaid: number; // Paid/claimed invoices only (excludes quotations)
  actualCostClaimed: number; // Claimed invoices only (subset of actualCostPaid)

  remainingVsMinPlanned: number; // availableFunds - minPlanned
  remainingVsMaxPlanned: number; // availableFunds - maxPlanned
  remainingVsActualCost: number; // availableFunds - actualCost
  remainingVsActualPaid: number; // availableFunds - actualCostPaid
  remainingVsActualClaimed: number; // availableFunds - actualCostClaimed

  remainingVsMinPlannedWithPayback: number; // availableFunds + minTotalPayback - minPlanned
  remainingVsMaxPlannedWithPayback: number; // availableFunds + maxTotalPayback - maxPlanned

  subsidySummary: {
    totalReductions: number; // money.expectedGrants.expected
    activeSubsidyCount: number; // Count of non-rejected subsidy programs
    minTotalPayback: number; // money.expectedGrants.best (best scenario)
    maxTotalPayback: number; // money.expectedGrants.worst (worst scenario)
    oversubscribedSubsidies: OversubscribedSubsidy[]; // grants with capped = true
  };
}

interface OversubscribedSubsidy {
  subsidyProgramId: string;
  name: string;
  maximumAmount: number;
  maxPayout: number; // payout in the worst scenario
  uncappedMinPayback: number; // uncapped payout, best scenario
  uncappedMaxPayback: number; // uncapped payout, worst scenario
  minExcess: number; // max(0, uncappedMinPayback - payout in the best scenario)
  maxExcess: number; // uncappedMaxPayback - maxPayout
}
```

**Notes on the legacy cost fields:**

- `minPlanned`, `maxPlanned`, `actualCost*` and the `remainingVs*` fields without payback are the pre-EPIC-21 figures. #2228 leaves them unchanged; they are removed when their last consumer moves (plan stories 3.3 and 4.5). They are **not** the money service's Expected cost.
- Planned amounts of net lines (`includesVat: false`) are grossed up by `1 + VAT_RATE` (server config `vatRate`, default `0.19`, exposed by `GET /api/config`) before margins apply. Gross lines are used as stored.

**Notes on subsidy (grant) figures** (derived from the money service since #2228, ADR-039 §3):

- A grant counts only when its status is `approved` or `received`. `eligible` and `applied` grants are **possible**, not counted (`money.possibleGrants`); `rejected` grants are ignored everywhere. `activeSubsidyCount` still counts every non-rejected grant.
- A grant applies to the lines of the work items **and household items** linked to it, narrowed by its categories (none = every line; otherwise the line's category is in the set, or the line has no category and the grant `includes_no_category_items`). A grant with no linked items pays 0.
- Percentage grants pay `rate × min(eligible cost, maximum_amount)`. Legacy fixed grants are shown unchanged: per linked item, `reduction_value` is split equally over that item's eligible lines (largest remainder, ties by line id) and each part is capped at the line's cost in the scenario; the sum is the uncapped payout; `maximum_amount` (if set) caps the payout, spread over the lines weighted by their capped parts (largest remainder); a linked item with no eligible line pays 0.
- `minTotalPayback` / `maxTotalPayback` are the **best / worst scenarios** (unlinked lines at the low / high end of their margin; linked lines at face value), not a min and a max of separate computations. `totalReductions` is the expected scenario. A grant is listed in `oversubscribedSubsidies` when its uncapped payout exceeds its payout in the worst scenario.

**Notes on payback-adjusted remaining perspectives:**

- `remainingVsMinPlannedWithPayback = availableFunds + minTotalPayback − minPlanned`, and the same for max. The formula is unchanged; the payback inputs now come from the money service. New UI uses `money.leftToSpend` instead.

---

### Budget Overview Endpoint

#### `GET /api/budget/overview`

Returns aggregated project-level budget data for the dashboard. This endpoint computes all values on-the-fly from the underlying tables (budget sources, budget lines, invoices, subsidy programs). The money service runs **once** per request and feeds both `money` and the grant-derived `overview` fields.

**Auth required**: Yes

**Response** (200 OK):

```json
{
  "overview": {
    "availableFunds": 500000.0,
    "sourceCount": 2,
    "minPlanned": 280000.0,
    "maxPlanned": 370000.0,
    "actualCost": 85000.0,
    "actualCostPaid": 70000.0,
    "actualCostClaimed": 25000.0,
    "remainingVsMinPlanned": 220000.0,
    "remainingVsMaxPlanned": 130000.0,
    "remainingVsActualCost": 415000.0,
    "remainingVsActualPaid": 430000.0,
    "remainingVsActualClaimed": 475000.0,
    "remainingVsMinPlannedWithPayback": 235000.0,
    "remainingVsMaxPlannedWithPayback": 147500.0,
    "subsidySummary": {
      "totalReductions": 15000.0,
      "activeSubsidyCount": 2,
      "minTotalPayback": 15000.0,
      "maxTotalPayback": 17500.0,
      "oversubscribedSubsidies": []
    }
  },
  "money": { "...": "MoneySummary, see EPIC-21 contract 2" }
}
```

**Error responses:**

| HTTP Status | Error Code     | When             |
| ----------- | -------------- | ---------------- |
| 401         | `UNAUTHORIZED` | No valid session |

**Notes:**

- Returns zero-valued fields when there is no budget data (no sources, no budget lines, no invoices). The response shape is always the same regardless of whether data exists.
- The overview endpoint has no query parameters -- it always returns the full project-level summary.
- `money` (since #2228) is the `MoneySummary` of [EPIC-21 contract 2](#2-money-service-fields--implemented-2228-story-31-); the full example is there. With no data it holds zeros, empty arrays and `leftToSpend.verdict: null`.

---

### Budget Breakdown Response Shape

The budget breakdown provides an itemized cost breakdown grouped by hierarchical areas, with individual budget lines per item. Used by the expandable cost breakdown table on the budget dashboard.

```typescript
type CostDisplay = 'actual' | 'projected' | 'mixed' | 'quoted';
// - 'actual': all budget lines have invoices (display actualCost only)
// - 'projected': no budget lines have invoices (display projectedMin–projectedMax range)
// - 'mixed': some lines invoiced, some not (display both actual and projected)
// - 'quoted': the item has quotation-linked lines (display projectedMin–projectedMax separately)

interface BreakdownBudgetLine {
  id: string;
  description: string | null;
  plannedAmount: number;
  confidence: ConfidenceLevel; // 'own_estimate' | 'professional_estimate' | 'quote' | 'invoice'
  actualCost: number;
  actualCostPaid: number; // deposit-aware paid + claimed portion of actualCost; 0 for non-invoiced lines
  actualCostPending: number; // actualCost - actualCostPaid; 0 for non-invoiced lines
  hasInvoice: boolean;
  isQuotation: boolean;
  budgetSourceId: string | null;
  origin: 'manual' | 'auto'; // how this budget line was created
}

interface BreakdownWorkItem {
  workItemId: string;
  title: string;
  projectedMin: number; // legacy cost figure, minus subsidyPayback
  projectedMax: number; // legacy cost figure, minus subsidyPayback
  actualCost: number;
  actualCostPaid: number;
  actualCostPending: number;
  subsidyPayback: number; // counted grant share, worst scenario (money engine, filtered run)
  rawProjectedMin: number; // gross projected min (no subsidy deduction)
  rawProjectedMax: number; // gross projected max (no subsidy deduction)
  minSubsidyPayback: number; // counted grant share, best scenario (money engine, filtered run)
  costDisplay: CostDisplay;
  budgetLines: BreakdownBudgetLine[];
}

interface BreakdownHouseholdItem {
  householdItemId: string;
  name: string;
  // same money fields as BreakdownWorkItem
  projectedMin: number;
  projectedMax: number;
  actualCost: number;
  actualCostPaid: number;
  actualCostPending: number;
  subsidyPayback: number;
  rawProjectedMin: number;
  rawProjectedMax: number;
  minSubsidyPayback: number;
  costDisplay: CostDisplay;
  budgetLines: BreakdownBudgetLine[];
}

interface BreakdownArea<TItem> {
  areaId: string | null; // null = synthetic "Unassigned" bucket
  name: string;
  parentId: string | null; // null = root node
  color: string | null;
  projectedMin: number; // rolled-up across subtree
  projectedMax: number;
  actualCost: number;
  actualCostPaid: number;
  actualCostPending: number;
  subsidyPayback: number;
  rawProjectedMin: number;
  rawProjectedMax: number;
  minSubsidyPayback: number;
  items: TItem[]; // items directly assigned to this area (not descendants)
  children: BreakdownArea<TItem>[]; // pre-pruned child nodes
}

interface BreakdownTotals {
  projectedMin: number;
  projectedMax: number;
  actualCost: number;
  actualCostPaid: number;
  actualCostPending: number;
  subsidyPayback: number;
  rawProjectedMin: number;
  rawProjectedMax: number;
  minSubsidyPayback: number;
}

/** A capped grant of the filtered run (uncapped payout above its worst-scenario payout). */
interface SubsidyAdjustment {
  subsidyProgramId: string;
  name: string;
  maximumAmount: number;
  maxPayout: number; // payout, worst scenario
  minExcess: number; // max(0, uncapped best - payout best)
  maxExcess: number; // uncapped worst - payout worst
}

interface BudgetSourceSummaryBreakdown {
  id: string; // source id, or 'unassigned' for lines without a source
  name: string;
  totalAmount: number; // 0 for 'unassigned'
  projectedMin: number; // UNFILTERED
  projectedMax: number; // UNFILTERED
  actualCost: number; // UNFILTERED
  actualCostPaid: number; // UNFILTERED
  actualCostPending: number; // UNFILTERED
  subsidyPaybackMin: number; // Σ best-scenario counted line shares of the filtered run; 0 when deselected
  subsidyPaybackMax: number; // Σ worst-scenario counted line shares of the filtered run; 0 when deselected
}

interface BudgetBreakdown {
  workItems: {
    areas: BreakdownArea<BreakdownWorkItem>[];
    totals: BreakdownTotals;
  };
  householdItems: {
    areas: BreakdownArea<BreakdownHouseholdItem>[];
    totals: BreakdownTotals;
  };
  subsidyAdjustments: SubsidyAdjustment[];
  budgetSources: BudgetSourceSummaryBreakdown[];
  money: BreakdownMoney; // EPIC-21 contract 2 (#2228): unfiltered, keyed by item id
}
```

**Notes on `costDisplay`:**

- Determined per item based on its budget lines. If all lines have invoices, the cost is fully `'actual'`. If none have invoices, it is `'projected'`. If a mix exists, it is `'mixed'`; quotation-linked lines give `'quoted'`.
- The frontend uses this field to decide which cost columns to render in the breakdown table.

**Notes on grant fields** (`subsidyPayback`, `minSubsidyPayback`, `subsidyAdjustments`, `subsidyPaybackMin/Max`; from the money engine since #2228, rules as in [Budget Overview Response Shape](#budget-overview-response-shape)):

- `subsidyPayback` is an item's share of the **counted** (`approved` / `received`) grants in the **worst** scenario, `minSubsidyPayback` in the **best** scenario. The names are legacy: they name scenarios, not an order. For an item under a capped grant the best-scenario share can be **larger** than the worst-scenario one (in the worst scenario the other items' costs grow too, so the capped payout is spread thinner), so `minSubsidyPayback > subsidyPayback` is possible.
- Shares are pro rata over the grant's eligible lines (largest remainder in cents), so the item shares add up to the grant's payout.
- `projectedMin` and `projectedMax` both subtract `subsidyPayback` (floored at 0), as before.
- Area and total figures sum their items.
- **Source filter.** `?deselectedSources=` (comma-separated source ids and/or `unassigned`) applies **before** aggregation and the grant engine: the engine runs again over the lines that survive the filter, so grants are recomputed, capped and spread on those lines. The grant fields above come from that filtered run. A deselected source's `subsidyPaybackMin/Max` is 0.
- The legacy item rows list only lines of existing items; orphan work-item lines (ADR-030) appear only in `money.orphanLines`.

**Notes on `money`** (`BreakdownMoney`, EPIC-21 contract 2):

- `money` is always the **unfiltered** project run, identical to `money` on `GET /api/budget/overview`: `workItems` and `householdItems` map item ids to `{ expectedCost, expectedGrants, afterGrants }` (each a `MoneyRange`), plus `orphanLines` and `notYetSplit`. It does not change with `deselectedSources`, and it does not change any existing row type.

---

### Budget Breakdown Endpoint

#### `GET /api/budget/breakdown`

Returns an itemized cost breakdown of all work items and household items, grouped by hierarchical areas. Each item includes its individual budget lines with planned amounts, confidence levels, and actual costs.

**Auth required**: Yes

**Response** (200 OK):

```json
{
  "breakdown": {
    "workItems": {
      "areas": [
        {
          "areaId": null,
          "name": "Unassigned",
          "parentId": null,
          "color": null,
          "projectedMin": 5000.0,
          "projectedMax": 7000.0,
          "actualCost": 0,
          "subsidyPayback": 0,
          "rawProjectedMin": 5500.0,
          "rawProjectedMax": 6500.0,
          "minSubsidyPayback": 0,
          "items": [],
          "children": []
        },
        {
          "areaId": "area-foundation",
          "name": "Foundation",
          "parentId": null,
          "color": "#3B82F6",
          "projectedMin": 110000.0,
          "projectedMax": 145000.0,
          "actualCost": 45000.0,
          "subsidyPayback": 5000.0,
          "rawProjectedMin": 115000.0,
          "rawProjectedMax": 150000.0,
          "minSubsidyPayback": 4800.0,
          "items": [
            {
              "workItemId": "wi-foundation",
              "title": "Foundation Work",
              "projectedMin": 80000.0,
              "projectedMax": 105000.0,
              "actualCost": 45000.0,
              "subsidyPayback": 5000.0,
              "rawProjectedMin": 85000.0,
              "rawProjectedMax": 110000.0,
              "minSubsidyPayback": 4800.0,
              "costDisplay": "mixed",
              "budgetLines": [
                {
                  "id": "bl-1",
                  "description": "Concrete supply",
                  "plannedAmount": 50000.0,
                  "confidence": "invoice",
                  "actualCost": 45000.0,
                  "hasInvoice": true,
                  "isQuotation": false,
                  "budgetSourceId": "src-1"
                },
                {
                  "id": "bl-2",
                  "description": "Rebar and forms",
                  "plannedAmount": 30000.0,
                  "confidence": "professional_estimate",
                  "actualCost": 0,
                  "hasInvoice": false,
                  "isQuotation": false,
                  "budgetSourceId": null
                }
              ]
            }
          ],
          "children": []
        }
      ],
      "totals": {
        "projectedMin": 115000.0,
        "projectedMax": 152000.0,
        "actualCost": 45000.0,
        "subsidyPayback": 5000.0,
        "rawProjectedMin": 120500.0,
        "rawProjectedMax": 156500.0,
        "minSubsidyPayback": 4800.0
      }
    },
    "householdItems": {
      "areas": [
        {
          "areaId": "area-kitchen",
          "name": "Kitchen",
          "parentId": null,
          "color": "#10B981",
          "projectedMin": 8000.0,
          "projectedMax": 9600.0,
          "actualCost": 3500.0,
          "subsidyPayback": 0,
          "rawProjectedMin": 8400.0,
          "rawProjectedMax": 10080.0,
          "minSubsidyPayback": 0,
          "items": [
            {
              "householdItemId": "hi-dishwasher",
              "name": "Dishwasher",
              "projectedMin": 3500.0,
              "projectedMax": 3500.0,
              "actualCost": 3500.0,
              "subsidyPayback": 0,
              "rawProjectedMin": 3500.0,
              "rawProjectedMax": 3500.0,
              "minSubsidyPayback": 0,
              "costDisplay": "actual",
              "budgetLines": [
                {
                  "id": "hbl-1",
                  "description": "Bosch dishwasher",
                  "plannedAmount": 3200.0,
                  "confidence": "invoice",
                  "actualCost": 3500.0,
                  "hasInvoice": true,
                  "isQuotation": false,
                  "budgetSourceId": "src-2"
                }
              ]
            }
          ],
          "children": []
        }
      ],
      "totals": {
        "projectedMin": 8000.0,
        "projectedMax": 9600.0,
        "actualCost": 3500.0,
        "subsidyPayback": 0,
        "rawProjectedMin": 8400.0,
        "rawProjectedMax": 10080.0,
        "minSubsidyPayback": 0
      }
    },
    "budgetSources": [
      {
        "id": "src-1",
        "name": "Primary Bank Loan",
        "totalAmount": 800000.0,
        "projectedMin": 220000.0,
        "projectedMax": 340000.0
      },
      {
        "id": "src-2",
        "name": "Home Improvement Grant",
        "totalAmount": 50000.0,
        "projectedMin": 3500.0,
        "projectedMax": 3500.0
      }
    ]
  }
}
```

**Error responses:**

| HTTP Status | Error Code     | When             |
| ----------- | -------------- | ---------------- |
| 401         | `UNAUTHORIZED` | No valid session |

**Notes:**

- Work items and household items are grouped in hierarchical areas. Root areas (where `parentId === null`) appear at the top level, with their children nested in the `children` array.
- Each area node contains rolled-up totals across its entire subtree (all descendants' items).
- Items in each area are directly assigned to that area only (not descendants).
- A synthetic `"Unassigned"` area node (`areaId: null`) appears first when one or more items have no area assignment.
- Empty-subtree areas (containing no items in the subtree) are pruned from the response.
- Areas are sorted by `sortOrder ASC` then `name ASC` at each level.
- Returns empty area arrays and zero totals when no budget data exists.
- Query parameter `deselectedSources` (optional): comma-separated budget source ids and/or `unassigned`. The listed sources' lines are left out **before** aggregation and the grant engine (see Notes on grant fields above); `budgetSources[]` cost figures and `money` stay unfiltered. Missing or empty = no filter.
- The example above predates `actualCostPaid` / `actualCostPending`, `subsidyAdjustments` and `money` (#2228); the response always carries them (see the shape above).
- Each `BreakdownBudgetLine` includes a `budgetSourceId` (string or null) indicating its assigned budget source, an `origin` field ('manual' | 'auto') indicating how the line was created, and an `isQuotation` boolean flag. Lines with `budgetSourceId === null` are not assigned to any source.
- The `budgetSources` array contains all budget sources that have at least one budget line assigned to them. Aggregate figures (`projectedMin` and `projectedMax`) represent the perspective-dependent cost range across all lines assigned to that source. The frontend computes `allocatedCost` at the active perspective and derives `remaining = totalAmount - allocatedCost`.

---

## EPIC-06: Timeline, Gantt Chart & Dependency Management

Timeline and scheduling endpoints for milestones, auto-scheduling, and aggregated timeline data. All endpoints in this section require authentication. Both admin and member roles can perform all timeline operations (no role restriction).

### Milestone Response Shapes

**Milestone summary** (used in list responses):

```typescript
interface MilestoneSummary {
  id: number;
  title: string;
  description: string | null;
  targetDate: string; // ISO 8601 date
  isCompleted: boolean;
  completedAt: string | null; // ISO 8601 timestamp
  color: string | null;
  workItemCount: number; // Computed: count of linked work items
  createdBy: UserSummary | null;
  createdAt: string; // ISO 8601 timestamp
  updatedAt: string; // ISO 8601 timestamp
}
```

**Milestone detail** (used in single-item responses):

```typescript
interface MilestoneDetail {
  id: number;
  title: string;
  description: string | null;
  targetDate: string; // ISO 8601 date
  isCompleted: boolean;
  completedAt: string | null; // ISO 8601 timestamp
  color: string | null;
  workItems: WorkItemSummary[]; // Linked work items (full summary)
  dependentWorkItems: WorkItemDependentSummary[]; // Work items that require this milestone to complete first
  createdBy: UserSummary | null;
  createdAt: string; // ISO 8601 timestamp
  updatedAt: string; // ISO 8601 timestamp
}
```

**Dependent work item summary** (used in `MilestoneDetail.dependentWorkItems` and the `dependents` endpoints):

```typescript
interface WorkItemDependentSummary {
  id: string;
  title: string;
}
```

---

### Milestone Endpoints

Milestones represent major project progress points. The milestone list is expected to remain small (fewer than ~50 milestones) so no pagination is used.

#### `GET /api/milestones`

Returns all milestones sorted by `target_date` ascending, with linked work item count.

**Auth required**: Yes

**Response** (200 OK):

```json
{
  "milestones": [
    {
      "id": 1,
      "title": "Foundation Complete",
      "description": "All foundation work finished and inspected",
      "targetDate": "2026-04-15",
      "isCompleted": false,
      "completedAt": null,
      "color": "#EF4444",
      "workItemCount": 3,
      "createdBy": {
        "id": "550e8400-e29b-41d4-a716-446655440000",
        "displayName": "Admin User",
        "email": "admin@example.com"
      },
      "createdAt": "2026-02-20T10:00:00.000Z",
      "updatedAt": "2026-02-20T10:00:00.000Z"
    }
  ]
}
```

**Error responses:**

| HTTP Status | Error Code     | When             |
| ----------- | -------------- | ---------------- |
| 401         | `UNAUTHORIZED` | No valid session |

---

#### `POST /api/milestones`

Creates a new milestone. The `createdBy` is automatically set to the authenticated user.

**Auth required**: Yes

**Request body:**

```json
{
  "title": "Foundation Complete",
  "description": "All foundation work finished and inspected",
  "targetDate": "2026-04-15",
  "color": "#EF4444"
}
```

| Field         | Type           | Required | Validation                                             |
| ------------- | -------------- | -------- | ------------------------------------------------------ |
| `title`       | string         | Yes      | 1-200 characters                                       |
| `description` | string \| null | No       | Max 2000 characters                                    |
| `targetDate`  | string         | Yes      | ISO 8601 date (YYYY-MM-DD)                             |
| `color`       | string \| null | No       | Hex color code matching `/^#[0-9A-Fa-f]{6}$/`, or null |

**Response** (201 Created):

```json
{
  "id": 1,
  "title": "Foundation Complete",
  "description": "All foundation work finished and inspected",
  "targetDate": "2026-04-15",
  "isCompleted": false,
  "completedAt": null,
  "color": "#EF4444",
  "workItems": [],
  "createdBy": {
    "id": "550e8400-e29b-41d4-a716-446655440000",
    "displayName": "Admin User",
    "email": "admin@example.com"
  },
  "createdAt": "2026-02-20T10:00:00.000Z",
  "updatedAt": "2026-02-20T10:00:00.000Z"
}
```

**Error responses:**

| HTTP Status | Error Code         | When                                                                                       |
| ----------- | ------------------ | ------------------------------------------------------------------------------------------ |
| 400         | `VALIDATION_ERROR` | Empty title, title too long, missing targetDate, invalid date format, invalid color format |
| 401         | `UNAUTHORIZED`     | No valid session                                                                           |

---

#### `GET /api/milestones/:id`

Returns a single milestone with its linked work items (full summary).

**Auth required**: Yes

**Path parameters:**

| Parameter | Type    | Description          |
| --------- | ------- | -------------------- |
| `id`      | integer | Milestone integer ID |

**Response** (200 OK):

```json
{
  "id": 1,
  "title": "Foundation Complete",
  "description": "All foundation work finished and inspected",
  "targetDate": "2026-04-15",
  "isCompleted": false,
  "completedAt": null,
  "color": "#EF4444",
  "workItems": [
    {
      "id": "a1b2c3d4-e5f6-7890-abcd-ef1234567890",
      "title": "Pour Foundation",
      "status": "in_progress",
      "startDate": "2026-03-15",
      "endDate": "2026-03-25",
      "actualStartDate": "2026-03-16",
      "actualEndDate": null,
      "durationDays": 10,
      "assignedUser": null,
      "assignedVendor": null,
      "area": null,
      "createdAt": "2026-02-15T10:00:00.000Z",
      "updatedAt": "2026-02-15T10:00:00.000Z"
    }
  ],
  "createdBy": {
    "id": "550e8400-e29b-41d4-a716-446655440000",
    "displayName": "Admin User",
    "email": "admin@example.com"
  },
  "createdAt": "2026-02-20T10:00:00.000Z",
  "updatedAt": "2026-02-20T10:00:00.000Z"
}
```

**Error responses:**

| HTTP Status | Error Code     | When                        |
| ----------- | -------------- | --------------------------- |
| 401         | `UNAUTHORIZED` | No valid session            |
| 404         | `NOT_FOUND`    | Milestone ID does not exist |

---

#### `PATCH /api/milestones/:id`

Updates a milestone. All fields are optional; only provided fields are updated. The `updatedAt` timestamp is set automatically.

**Auth required**: Yes

**Path parameters:**

| Parameter | Type    | Description          |
| --------- | ------- | -------------------- |
| `id`      | integer | Milestone integer ID |

**Request body** (all fields optional, at least one required):

```json
{
  "title": "Foundation Complete & Inspected",
  "description": "Updated description",
  "targetDate": "2026-04-20",
  "isCompleted": true,
  "color": "#22C55E"
}
```

| Field         | Type           | Validation                                             |
| ------------- | -------------- | ------------------------------------------------------ |
| `title`       | string         | 1-200 characters                                       |
| `description` | string \| null | Max 2000 characters; null clears the description       |
| `targetDate`  | string         | ISO 8601 date (YYYY-MM-DD)                             |
| `isCompleted` | boolean        | true or false; setting to true auto-sets `completedAt` |
| `color`       | string \| null | Hex color code or null to clear                        |

**Notes:**

- When `isCompleted` is set to `true`, the `completedAt` field is automatically set to the current timestamp.
- When `isCompleted` is set to `false`, the `completedAt` field is automatically cleared to `null`.

**Response** (200 OK):

Returns the updated `MilestoneDetail` object. When the call changed `isCompleted` or `completedAt`, the body also carries a top-level `undo` token ([contract 11](#11-status-undo-by-snapshot--implemented-2209-story-13-)). Setting `isCompleted` to `false` clears `completedAt`; a `completedAt` later than today is accepted.

**Error responses:**

| HTTP Status | Error Code         | When                                 |
| ----------- | ------------------ | ------------------------------------ |
| 400         | `VALIDATION_ERROR` | Invalid fields or no fields provided |
| 401         | `UNAUTHORIZED`     | No valid session                     |
| 404         | `NOT_FOUND`        | Milestone ID does not exist          |

---

#### `DELETE /api/milestones/:id`

Deletes a milestone. Cascades to milestone-work-item associations (the work items themselves are not deleted).

**Auth required**: Yes

**Path parameters:**

| Parameter | Type    | Description          |
| --------- | ------- | -------------------- |
| `id`      | integer | Milestone integer ID |

**Response** (204 No Content): Empty body.

**Error responses:**

| HTTP Status | Error Code     | When                        |
| ----------- | -------------- | --------------------------- |
| 401         | `UNAUTHORIZED` | No valid session            |
| 404         | `NOT_FOUND`    | Milestone ID does not exist |

---

### Milestone-Work Item Link Endpoints

#### `POST /api/milestones/:id/work-items`

Links a work item to a milestone.

**Auth required**: Yes

**Path parameters:**

| Parameter | Type    | Description          |
| --------- | ------- | -------------------- |
| `id`      | integer | Milestone integer ID |

**Request body:**

```json
{
  "workItemId": "a1b2c3d4-e5f6-7890-abcd-ef1234567890"
}
```

| Field        | Type   | Required | Validation                     |
| ------------ | ------ | -------- | ------------------------------ |
| `workItemId` | string | Yes      | Must be a valid work item UUID |

**Response** (201 Created):

```json
{
  "milestoneId": 1,
  "workItemId": "a1b2c3d4-e5f6-7890-abcd-ef1234567890"
}
```

**Error responses:**

| HTTP Status | Error Code             | When                                                                            |
| ----------- | ---------------------- | ------------------------------------------------------------------------------- |
| 400         | `VALIDATION_ERROR`     | Missing workItemId                                                              |
| 401         | `UNAUTHORIZED`         | No valid session                                                                |
| 404         | `NOT_FOUND`            | Milestone or work item does not exist                                           |
| 409         | `DUPLICATE_DEPENDENCY` | Work item is already linked to (contributes to) this milestone                  |
| 409         | `CIRCULAR_DEPENDENCY`  | Work item already depends on this milestone, so it cannot also contribute to it |

---

#### `DELETE /api/milestones/:id/work-items/:workItemId`

Unlinks a work item from a milestone.

**Auth required**: Yes

**Path parameters:**

| Parameter    | Type    | Description          |
| ------------ | ------- | -------------------- |
| `id`         | integer | Milestone integer ID |
| `workItemId` | string  | Work item UUID       |

**Response** (204 No Content): Empty body.

**Error responses:**

| HTTP Status | Error Code     | When                                                          |
| ----------- | -------------- | ------------------------------------------------------------- |
| 401         | `UNAUTHORIZED` | No valid session                                              |
| 404         | `NOT_FOUND`    | Milestone, work item, or the link between them does not exist |

---

### Milestone Dependent Endpoints

A milestone has two kinds of work-item relationship. A **linked** work item contributes to the milestone (`milestone_work_items`, managed by the Milestone-Work Item Link Endpoints above). A **dependent** work item requires the milestone to complete before it can start (`work_item_milestone_deps`). A work item cannot be both for the same milestone: that pair would be a cycle, and the second link is rejected with `409 CIRCULAR_DEPENDENCY`. The same two relationships are reachable from the work-item side through the Work Item Milestone Endpoints below.

#### `POST /api/milestones/:id/dependents/:workItemId`

Makes a work item depend on this milestone. Equivalent to `POST /api/work-items/:workItemId/milestones/required/:milestoneId`, with a different response shape.

**Auth required**: Yes

**Path parameters:**

| Parameter    | Type    | Description          |
| ------------ | ------- | -------------------- |
| `id`         | integer | Milestone integer ID |
| `workItemId` | string  | Work item UUID       |

**Request body:** None.

**Response** (201 Created): the milestone's full dependent list after the insert.

```json
{
  "dependentWorkItems": [
    { "id": "a1b2c3d4-e5f6-7890-abcd-ef1234567890", "title": "Pour foundation" }
  ]
}
```

`dependentWorkItems` is `WorkItemDependentSummary[]` (see Milestone Response Shapes).

**Error responses:**

| HTTP Status | Error Code             | When                                                                                           |
| ----------- | ---------------------- | ---------------------------------------------------------------------------------------------- |
| 400         | `VALIDATION_ERROR`     | `id` is not an integer                                                                         |
| 401         | `UNAUTHORIZED`         | No valid session                                                                               |
| 404         | `NOT_FOUND`            | Milestone or work item does not exist                                                          |
| 409         | `DUPLICATE_DEPENDENCY` | Work item already depends on this milestone                                                    |
| 409         | `CIRCULAR_DEPENDENCY`  | Work item already contributes to (is linked to) this milestone, so it cannot also depend on it |

---

#### `DELETE /api/milestones/:id/dependents/:workItemId`

Removes a work item from the milestone's dependents.

**Auth required**: Yes

**Path parameters:** as for `POST /api/milestones/:id/dependents/:workItemId`.

**Response** (204 No Content): Empty body.

**Error responses:**

| HTTP Status | Error Code         | When                                                                |
| ----------- | ------------------ | ------------------------------------------------------------------- |
| 400         | `VALIDATION_ERROR` | `id` is not an integer                                              |
| 401         | `UNAUTHORIZED`     | No valid session                                                    |
| 404         | `NOT_FOUND`        | Milestone, work item, or the dependency between them does not exist |

---

#### `GET /api/milestones/:id/dependent-household-items`

Lists the household items that depend on this milestone (household-item dependencies with `predecessorType: "milestone"`).

**Auth required**: Yes

**Path parameters:**

| Parameter | Type    | Description          |
| --------- | ------- | -------------------- |
| `id`      | integer | Milestone integer ID |

**Response** (200 OK):

```json
{
  "householdItems": [
    {
      "id": "hi-001",
      "name": "Kitchen Cabinets",
      "category": "hic-furniture",
      "status": "planned",
      "targetDeliveryDate": "2026-05-10",
      "earliestDeliveryDate": null,
      "latestDeliveryDate": null
    }
  ]
}
```

`householdItems` is `WorkItemLinkedHouseholdItemSummary[]` (see the work-item household-items response). The milestone's existence is not checked: an unknown `id` returns `200` with an empty list, not `404`.

**Error responses:**

| HTTP Status | Error Code         | When                   |
| ----------- | ------------------ | ---------------------- |
| 400         | `VALIDATION_ERROR` | `id` is not an integer |
| 401         | `UNAUTHORIZED`     | No valid session       |

---

### Work Item Milestone Endpoints

Routes under `/api/work-items/:workItemId/milestones` manage the same two relationships as the milestone-side endpoints, from the work item's side. **Required** milestones are ones the work item depends on (`work_item_milestone_deps`). **Linked** milestones are ones it contributes to (`milestone_work_items`).

**Response shape** (`WorkItemMilestones`, returned by `GET` and both `POST` endpoints):

```typescript
interface WorkItemMilestones {
  required: MilestoneSummaryForWorkItem[]; // Milestones this work item depends on
  linked: MilestoneSummaryForWorkItem[]; // Milestones this work item contributes to
}

interface MilestoneSummaryForWorkItem {
  id: number;
  name: string; // The milestone's `title`
  targetDate: string | null; // ISO 8601 date
}
```

#### `GET /api/work-items/:workItemId/milestones`

Returns the work item's required and linked milestones.

**Auth required**: Yes

**Path parameters:**

| Parameter    | Type   | Description    |
| ------------ | ------ | -------------- |
| `workItemId` | string | Work item UUID |

**Response** (200 OK):

```json
{
  "required": [{ "id": 1, "name": "Permits approved", "targetDate": "2026-03-01" }],
  "linked": [{ "id": 2, "name": "Shell complete", "targetDate": "2026-06-30" }]
}
```

**Error responses:**

| HTTP Status | Error Code     | When                     |
| ----------- | -------------- | ------------------------ |
| 401         | `UNAUTHORIZED` | No valid session         |
| 404         | `NOT_FOUND`    | Work item does not exist |

---

#### `POST /api/work-items/:workItemId/milestones/required/:milestoneId`

Makes the work item depend on the milestone.

**Auth required**: Yes

**Path parameters:**

| Parameter     | Type    | Description          |
| ------------- | ------- | -------------------- |
| `workItemId`  | string  | Work item UUID       |
| `milestoneId` | integer | Milestone integer ID |

**Request body:** None.

**Response** (201 Created): the work item's full `WorkItemMilestones` after the insert.

**Error responses:**

| HTTP Status | Error Code             | When                                                                            |
| ----------- | ---------------------- | ------------------------------------------------------------------------------- |
| 400         | `VALIDATION_ERROR`     | `milestoneId` is not an integer                                                 |
| 401         | `UNAUTHORIZED`         | No valid session                                                                |
| 404         | `NOT_FOUND`            | Work item or milestone does not exist                                           |
| 409         | `DUPLICATE_DEPENDENCY` | Work item already depends on this milestone                                     |
| 409         | `CIRCULAR_DEPENDENCY`  | Work item already contributes to this milestone, so it cannot also depend on it |

---

#### `DELETE /api/work-items/:workItemId/milestones/required/:milestoneId`

Removes the work item's dependency on the milestone.

**Auth required**: Yes

**Path parameters:** as for the `POST` above.

**Response** (204 No Content): Empty body.

**Error responses:**

| HTTP Status | Error Code         | When                                                                     |
| ----------- | ------------------ | ------------------------------------------------------------------------ |
| 400         | `VALIDATION_ERROR` | `milestoneId` is not an integer                                          |
| 401         | `UNAUTHORIZED`     | No valid session                                                         |
| 404         | `NOT_FOUND`        | Work item, milestone, or the work item's dependency on it does not exist |

---

#### `POST /api/work-items/:workItemId/milestones/linked/:milestoneId`

Links the work item to the milestone, so it contributes to the milestone's completion. Equivalent to `POST /api/milestones/:id/work-items`, with a different response shape.

**Auth required**: Yes

**Path parameters:** as for `POST .../milestones/required/:milestoneId`.

**Request body:** None.

**Response** (201 Created): the work item's full `WorkItemMilestones` after the insert.

**Error responses:**

| HTTP Status | Error Code             | When                                                                            |
| ----------- | ---------------------- | ------------------------------------------------------------------------------- |
| 400         | `VALIDATION_ERROR`     | `milestoneId` is not an integer                                                 |
| 401         | `UNAUTHORIZED`         | No valid session                                                                |
| 404         | `NOT_FOUND`            | Work item or milestone does not exist                                           |
| 409         | `DUPLICATE_DEPENDENCY` | Work item is already linked to this milestone                                   |
| 409         | `CIRCULAR_DEPENDENCY`  | Work item already depends on this milestone, so it cannot also contribute to it |

---

#### `DELETE /api/work-items/:workItemId/milestones/linked/:milestoneId`

Unlinks the work item from the milestone.

**Auth required**: Yes

**Path parameters:** as for `POST .../milestones/required/:milestoneId`.

**Response** (204 No Content): Empty body.

**Error responses:**

| HTTP Status | Error Code         | When                                                          |
| ----------- | ------------------ | ------------------------------------------------------------- |
| 400         | `VALIDATION_ERROR` | `milestoneId` is not an integer                               |
| 401         | `UNAUTHORIZED`     | No valid session                                              |
| 404         | `NOT_FOUND`        | Work item, milestone, or the link between them does not exist |

---

### Scheduling Endpoints

#### `POST /api/schedule`

Runs the auto-scheduling engine using the Critical Path Method (CPM). See [ADR-014](ADR-014-Scheduling-Engine-Architecture) for algorithm details.

The endpoint is **read-only** — it returns the computed schedule without persisting any changes to the database. The client displays results for user review, then applies accepted changes via individual `PATCH /api/work-items/:id` calls. This supports what-if analysis and gives users full control over which schedule changes to accept.

**Auth required**: Yes

**Request body:**

```json
{
  "mode": "full",
  "anchorWorkItemId": null
}
```

| Field              | Type           | Required | Validation                                                                        |
| ------------------ | -------------- | -------- | --------------------------------------------------------------------------------- |
| `mode`             | string         | Yes      | One of: `full`, `cascade`                                                         |
| `anchorWorkItemId` | string \| null | No       | Work item UUID. Required when `mode` is `cascade`; ignored when `mode` is `full`. |

**Scheduling modes:**

| Mode      | Description                                                                                    |
| --------- | ---------------------------------------------------------------------------------------------- |
| `full`    | Schedules all work items from scratch based on dependencies, constraints, and the current date |
| `cascade` | Starting from the anchor work item, propagates date changes only to downstream successors      |

**Response** (200 OK):

```json
{
  "scheduledItems": [
    {
      "workItemId": "a1b2c3d4-e5f6-7890-abcd-ef1234567890",
      "previousStartDate": "2026-03-01",
      "previousEndDate": "2026-03-15",
      "scheduledStartDate": "2026-03-05",
      "scheduledEndDate": "2026-03-19",
      "latestStartDate": "2026-03-05",
      "latestFinishDate": "2026-03-19",
      "totalFloat": 0,
      "isCritical": true
    },
    {
      "workItemId": "b2c3d4e5-f6a7-8901-bcde-f12345678901",
      "previousStartDate": null,
      "previousEndDate": null,
      "scheduledStartDate": "2026-03-20",
      "scheduledEndDate": "2026-03-30",
      "latestStartDate": "2026-03-25",
      "latestFinishDate": "2026-04-04",
      "totalFloat": 5,
      "isCritical": false
    }
  ],
  "criticalPath": ["a1b2c3d4-e5f6-7890-abcd-ef1234567890"],
  "warnings": [
    {
      "workItemId": "c3d4e5f6-a7b8-9012-cdef-123456789012",
      "type": "start_before_violated",
      "message": "Scheduled start date (2026-04-10) exceeds start-before constraint (2026-04-01)"
    },
    {
      "workItemId": "d4e5f6a7-b8c9-0123-defa-234567890123",
      "type": "no_duration",
      "message": "Work item has no duration set; scheduled as zero-duration"
    }
  ]
}
```

**Response type definitions:**

```typescript
interface ScheduleResponse {
  scheduledItems: ScheduledItem[];
  criticalPath: string[]; // Array of work item IDs on the critical path (zero float)
  warnings: ScheduleWarning[];
}

interface ScheduledItem {
  workItemId: string;
  previousStartDate: string | null; // Current start_date before scheduling
  previousEndDate: string | null; // Current end_date before scheduling
  scheduledStartDate: string; // Earliest start (ES) - ISO 8601 date
  scheduledEndDate: string; // Earliest finish (EF) - ISO 8601 date
  latestStartDate: string; // Latest start (LS) - ISO 8601 date
  latestFinishDate: string; // Latest finish (LF) - ISO 8601 date
  totalFloat: number; // Days of slack: LS - ES (0 = critical)
  isCritical: boolean; // true if on the critical path
  isLate: boolean; // true when dates were clamped to today (behind schedule)
}

type ScheduleWarningType = 'start_before_violated' | 'no_duration' | 'already_completed';

interface ScheduleWarning {
  workItemId: string;
  type: ScheduleWarningType;
  message: string;
}
```

**Error responses:**

| HTTP Status | Error Code            | When                                                                                                 |
| ----------- | --------------------- | ---------------------------------------------------------------------------------------------------- |
| 400         | `VALIDATION_ERROR`    | Invalid mode, missing anchorWorkItemId for cascade mode                                              |
| 401         | `UNAUTHORIZED`        | No valid session                                                                                     |
| 404         | `NOT_FOUND`           | Anchor work item does not exist (cascade mode)                                                       |
| 409         | `CIRCULAR_DEPENDENCY` | The dependency graph contains a cycle. The `details` field includes `cycle` (array of work item IDs) |

**Notes:**

- The endpoint is read-only — no database changes are made. The client applies accepted changes via `PATCH /api/work-items/:id`.
- Tasks with no dependencies and no constraints retain their current dates (they are not moved by the scheduling engine).
- The scheduling engine only processes work items that have at least one dependency or a `duration_days` value. Orphan work items with no dates and no dependencies are excluded.
- Items with status `completed` are included in the schedule calculation (their dates are fixed), but a warning of type `already_completed` is generated if their dates would change.
- The `criticalPath` array contains work item IDs in topological order (from project start to project end).
- The `isLate` flag indicates that the scheduling engine clamped an item's dates to today because they fell in the past. Rule 2: a `not_started` item whose computed start is before today has its start floored to today. Rule 3: an `in_progress` item whose computed end is before today has its end floored to today. When actual dates are set (Rule 1), they take precedence and `isLate` is `false`.
- `autoReschedule` (server-side, after writes) persists the result of the same engine **without** Rules 2/3; `isLate` here is the preview with the floor. The floor is a read-time projection on the timeline and work-item reads (contract 4, #2199).

---

### Timeline Endpoints

#### `GET /api/timeline`

Returns an aggregated timeline view combining work items (with dates, dependencies, and scheduling metadata), milestones, and critical path information. This endpoint is optimized for rendering the Gantt chart and calendar views.

**Auth required**: Yes

**Query parameters:** none. The endpoint always returns the whole timeline (see Notes).

**Response** (200 OK):

```json
{
  "workItems": [
    {
      "id": "a1b2c3d4-e5f6-7890-abcd-ef1234567890",
      "title": "Foundation Work",
      "status": "in_progress",
      "startDate": "2026-03-01",
      "endDate": "2026-03-15",
      "actualStartDate": "2026-03-02",
      "actualEndDate": null,
      "durationDays": 14,
      "startAfter": "2026-02-28",
      "startBefore": "2026-03-10",
      "assignedUser": {
        "id": "550e8400-e29b-41d4-a716-446655440000",
        "displayName": "Admin User",
        "email": "admin@example.com"
      },
      "area": { "id": "area-kitchen", "name": "Kitchen", "color": "#F59E0B", "ancestors": [] }
    }
  ],
  "dependencies": [
    {
      "predecessorId": "a1b2c3d4-e5f6-7890-abcd-ef1234567890",
      "successorId": "b2c3d4e5-f6a7-8901-bcde-f12345678901",
      "dependencyType": "finish_to_start",
      "leadLagDays": 0
    }
  ],
  "milestones": [
    {
      "id": 1,
      "title": "Foundation Complete",
      "targetDate": "2026-04-15",
      "isCompleted": false,
      "completedAt": null,
      "color": "#EF4444",
      "workItemIds": ["a1b2c3d4-e5f6-7890-abcd-ef1234567890"]
    }
  ],
  "householdItems": [
    {
      "id": "hi-001",
      "name": "Kitchen Faucet",
      "category": "fixtures",
      "status": "ordered",
      "targetDeliveryDate": "2026-05-15",
      "isLate": false,
      "earliestDeliveryDate": "2026-03-16",
      "latestDeliveryDate": "2026-04-01",
      "actualDeliveryDate": null,
      "area": { "id": "area-kitchen", "name": "Kitchen", "color": "#F59E0B", "ancestors": [] },
      "dependencyIds": [
        { "predecessorType": "work_item", "predecessorId": "a1b2c3d4-e5f6-7890-abcd-ef1234567890" }
      ]
    }
  ],
  "criticalPath": ["a1b2c3d4-e5f6-7890-abcd-ef1234567890"],
  "dateRange": {
    "earliest": "2026-03-01",
    "latest": "2026-12-15"
  },
  "holdsUp": {
    "workItems": {
      "a1b2c3d4-e5f6-7890-abcd-ef1234567890": { "count": 2, "startingWithin14Days": 1 }
    },
    "milestones": { "1": { "count": 0, "startingWithin14Days": 0 } }
  }
}
```

**Response type definitions:**

```typescript
interface TimelineResponse {
  workItems: TimelineWorkItem[];
  dependencies: TimelineDependency[];
  milestones: TimelineMilestone[];
  householdItems: TimelineHouseholdItem[];
  criticalPath: string[]; // Work item IDs on the critical path
  dateRange: TimelineDateRange | null; // null when no work items have dates
  holdsUp?: TimelineHoldsUp; // Always sent by the server (#2232); optional in the type only so older mocks stay valid
}

/** Holds-up counts from `computeHoldsUp` (EPIC-21 contract 1, the one definition), per timeline subject (#2232). */
interface TimelineHoldsUp {
  workItems: Record<string, AttentionHoldsUp>; // keyed by work item id; one entry per item in `workItems` (zero counts included)
  milestones: Record<string, AttentionHoldsUp>; // keyed by milestone id as a string; one entry per item in `milestones`
}

// AttentionHoldsUp (shared/src/types/attention.ts): { count: number; startingWithin14Days: number }

interface TimelineWorkItem {
  id: string;
  title: string;
  status: WorkItemStatus;
  startDate: string | null; // PLANNED start (stored); null for an undated task
  endDate: string | null; // PLANNED end (stored)
  projectedStartDate: string | null; // Forecast start (after the today floor); equals startDate unless late/held up; start of the forecast for an undated task
  projectedEndDate: string | null; // Forecast end; equals endDate unless late/held up
  isLate: boolean; // The today floor moved this item itself (never for completed or undated)
  lateDays: number | null; // >= 1 exactly when isLate
  isHeldUp: boolean; // Not late itself, but moved by an unfinished late predecessor
  actualStartDate: string | null; // Actual start date for delay tracking
  actualEndDate: string | null; // Actual end date for delay tracking
  durationDays: number | null;
  startAfter: string | null; // Earliest start constraint (scheduling)
  startBefore: string | null; // Latest start constraint (scheduling)
  assignedUser: UserSummary | null;
  assignedVendor: VendorSummary | null;
  area: AreaSummary | null;
}

interface TimelineDependency {
  predecessorId: string;
  successorId: string;
  dependencyType: DependencyType;
  leadLagDays: number;
}

interface TimelineMilestone {
  id: number;
  title: string;
  targetDate: string;
  isCompleted: boolean;
  completedAt: string | null; // ISO 8601 timestamp when completed
  color: string | null;
  workItemIds: string[]; // IDs of linked work items
  projectedDate: string | null; // Forecast: latest projectedEndDate among contributing work items; null when none
  isLate: boolean; // Not completed and projectedDate > targetDate
  lateDays: number | null; // projectedDate - targetDate in days when isLate, else null
  isEarly: boolean; // Not completed and projectedDate < targetDate
  earlyDays: number | null; // targetDate - projectedDate in days when isEarly, else null
  isCritical: boolean; // On the (forecast) critical path
}

interface TimelineDateRange {
  earliest: string; // ISO 8601 date — minimum over planned and forecast start dates of all returned work items
  latest: string; // ISO 8601 date — maximum over planned and forecast end dates of all returned work items
}

/** Household item entry — zero-duration CPM node scheduled via work item/milestone dependencies. */
interface TimelineHouseholdItem {
  id: string;
  name: string;
  category: HouseholdItemCategory;
  status: HouseholdItemStatus;
  targetDeliveryDate: string | null; // Computed by scheduling engine from constraints & dependencies
  isLate: boolean; // isPurchaseLate: not arrived, no actual delivery, (latestDeliveryDate ?? earliestDeliveryDate) < today
  earliestDeliveryDate: string | null; // User-editable constraint (minimum acceptable date)
  latestDeliveryDate: string | null; // User-editable constraint (hard deadline)
  actualDeliveryDate: string | null; // Actual delivery date (set when item arrives)
  area?: AreaSummary | null; // The purchase's area (#2198); always sent by the server
  dependencyIds: HouseholdItemDepRef[]; // References to work item/milestone predecessors
}

interface HouseholdItemDepRef {
  predecessorType: 'work_item' | 'milestone';
  predecessorId: string;
}
```

**Error responses:**

| HTTP Status | Error Code         | When                                                                                                                            |
| ----------- | ------------------ | ------------------------------------------------------------------------------------------------------------------------------- |
| 401         | `UNAUTHORIZED`     | No valid session                                                                                                                |

**Notes:**

- The timeline endpoint returns ALL work items that have a stored or forecast date (`startDate`, `endDate`, `projectedStartDate` or `projectedEndDate` non-null), ALL dependencies, ALL milestones, and the current critical path.
- The critical path is always computed over the full dataset using the CPM algorithm (same as `POST /api/schedule` but read-only). For the small dataset sizes expected (<200 items), this is performant.
- `startDate`/`endDate` are the stored **planned** dates and are no longer replaced for not-started items (D-38). Forecast dates, `isLate`, `lateDays` and `isHeldUp` come from the one read-time projection (engine run without and with the today floor; contract 4, #2199). The critical path and milestone `projectedDate`/`isLate`/`isEarly` use the forecast run.
- `dateRange` is computed from the returned work items over planned and forecast dates. If no work items have dates set, `dateRange` is `null`.
- **`holdsUp` (#2232)** is `computeHoldsUp` (EPIC-21 contract 1, "Holds up") for every returned work item (node id = work item id) and every returned milestone (node id = `MILESTONE_NODE_PREFIX` + id), run on the same schedule graph, the same `today` (`todayUtc()`) and the same projection as the rest of the response. It is the "Holds up n tasks" figure of the Schedule and Calendar tooltips and equals the `holdsUp` of the subject's `GET /api/attention` row. It counts every unfinished task that moves if the subject slips (chains and milestone gates included), so it can differ from the number of direct successors in `dependencies`.
- This endpoint does not include budget information -- it is purpose-built for the Gantt chart and calendar views. Use `GET /api/work-items/:id` for full work item details including budgets.
- The `householdItems` array contains household items with their computed delivery dates (`earliestDeliveryDate`, `latestDeliveryDate`) and dependency references. Household items are zero-duration CPM nodes positioned on the timeline based on their predecessor work items and milestones. The `isLate` flag is the one purchase Late definition, `isPurchaseLate` (`server/src/services/shared/purchaseLate.ts`, #2229): not arrived, no actual delivery date, and the planned date (`latestDeliveryDate ?? earliestDeliveryDate`) is before today. The daily reschedule stores it in `household_items.is_late`; flooring `targetDeliveryDate` to today no longer sets it.

---

## Conventions

### Base URL

All API endpoints are prefixed with `/api/`.

### Error Response Shape

All error responses conform to the `ApiErrorResponse` interface defined in `@cornerstone/shared`:

```typescript
interface ApiErrorResponse {
  error: {
    code: ErrorCode; // Machine-readable error code (see table below)
    message: string; // Human-readable description
    details?: Record<string, unknown>; // Optional additional context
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

| Error Code                          | HTTP Status | Description                       | When Used                                                                                                                                                                                                                                           |
| ----------------------------------- | ----------- | --------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `NOT_FOUND`                         | 404         | Resource not found                | A specific entity (by ID) does not exist                                                                                                                                                                                                            |
| `ROUTE_NOT_FOUND`                   | 404         | API route not found               | The requested `/api/*` path does not match any registered route                                                                                                                                                                                     |
| `VALIDATION_ERROR`                  | 400         | Request validation failed         | Request body, query params, or path params fail JSON schema validation; business logic validation fails; or an unmapped Fastify/plugin error with a status below 500                                                                                |
| `UNAUTHORIZED`                      | 401         | Not authenticated                 | No valid session/token provided                                                                                                                                                                                                                     |
| `FORBIDDEN`                         | 403         | Not authorized                    | Authenticated but insufficient permissions                                                                                                                                                                                                          |
| `CONFLICT`                          | 409         | Resource conflict                 | Duplicate unique constraint, optimistic locking conflict, or another state conflict that has no more specific code                                                                                                                                  |
| `INTERNAL_ERROR`                    | 500         | Internal server error             | Unhandled/unexpected server errors, and unmapped Fastify/plugin errors with a status of 500 or above                                                                                                                                                |
| `SETUP_COMPLETE`                    | 403         | Setup already done                | `POST /api/auth/setup` called when users already exist                                                                                                                                                                                              |
| `INVALID_CREDENTIALS`               | 401         | Authentication failed             | Wrong email/password on login or password change                                                                                                                                                                                                    |
| `ACCOUNT_DEACTIVATED`               | 401         | Account disabled                  | Deactivated account with a password attempting local login (an account without a password gets `INVALID_CREDENTIALS`)                                                                                                                               |
| `ACCOUNT_LOCKED`                    | 423         | Account temporarily locked        | Local login after too many failed attempts; `details.lockedUntil` carries the unlock timestamp                                                                                                                                                      |
| `RATE_LIMIT_EXCEEDED`               | 429         | Too many requests                 | Login endpoint rate limit exceeded (`AUTH_RATE_LIMIT_MAX` per `AUTH_RATE_LIMIT_WINDOW`), or the password-hashing queue is full on any scrypt endpoint                                                                                               |
| `SELF_DEACTIVATION`                 | 409         | Cannot deactivate self            | Admin trying to deactivate their own account                                                                                                                                                                                                        |
| `LAST_ADMIN`                        | 409         | Cannot remove last admin          | Attempting to demote or deactivate the only remaining admin                                                                                                                                                                                         |
| `OIDC_NOT_CONFIGURED`               | 404 / 400   | OIDC not available                | OIDC env vars not set: `404` on `GET /api/auth/oidc/login`; `400` on `POST /api/users` with `authProvider: "oidc"`                                                                                                                                  |
| `OIDC_MISSING_EMAIL`                | 403         | OIDC email claim missing          | OIDC callback: no account bound to the subject and the ID token has no email claim (surfaced as redirect `missing_email`)                                                                                                                           |
| `OIDC_EMAIL_UNVERIFIED`             | 403         | OIDC email not verified           | OIDC callback: no account bound to the subject and the ID token's `email_verified` is not `true` (surfaced as redirect `oidc_email_unverified`)                                                                                                     |
| `OIDC_NO_MATCHING_ACCOUNT`          | 403         | No account for OIDC identity      | OIDC callback: no subject or unambiguous email match, and JIT provisioning is off, the email is ambiguous, or setup has not run (redirect `oidc_no_matching_account`)                                                                               |
| `CIRCULAR_DEPENDENCY`               | 409         | Link would create a cycle         | Work-item dependency create, the milestone contribute/require link endpoints, and `POST /api/schedule`. `details.cycle` (work item IDs) on work-item dependency create and schedule                                                                 |
| `DUPLICATE_DEPENDENCY`              | 409         | Link already exists               | Work-item and household-item dependency create (same predecessor/successor pair), and the four milestone link endpoints (same work item/milestone pair)                                                                                             |
| `CATEGORY_IN_USE`                   | 409         | Budget category in use            | Budget category is referenced by work items or subsidy programs and cannot be deleted                                                                                                                                                               |
| `VENDOR_IN_USE`                     | 409         | Vendor in use                     | Vendor has invoices or is referenced by budget lines and cannot be deleted                                                                                                                                                                          |
| `BUDGET_SOURCE_IN_USE`              | 409         | Budget source in use              | Budget source is referenced by budget lines and cannot be deleted                                                                                                                                                                                   |
| `DISCRETIONARY_SOURCE`              | 409         | Discretionary source is protected | Attempt to delete the Discretionary Funding budget source                                                                                                                                                                                           |
| `SUBSIDY_PROGRAM_IN_USE`            | 409         | Subsidy program in use            | Subsidy program is referenced by work items and cannot be deleted                                                                                                                                                                                   |
| `BUDGET_LINE_IN_USE`                | 409         | Budget line in use                | Budget line has linked invoices and cannot be deleted                                                                                                                                                                                               |
| `AREA_IN_USE`                       | 409         | Area in use                       | Area is still referenced and cannot be deleted                                                                                                                                                                                                      |
| `TRADE_IN_USE`                      | 409         | Trade in use                      | Trade is still referenced and cannot be deleted                                                                                                                                                                                                     |
| `SAME_SOURCE`                       | 400         | Same source and target            | Budget-line move between sources where source and target are the same budget source                                                                                                                                                                 |
| `EMPTY_SELECTION`                   | 400         | Nothing selected                  | Budget-line move with no budget line IDs, or report-content generation with no invoices selected                                                                                                                                                    |
| `STALE_OWNERSHIP`                   | 409         | Stale budget-line ownership       | Budget-line move where one or more IDs do not exist or no longer belong to the specified source                                                                                                                                                     |
| `REORDER_SET_MISMATCH`             | 409         | Reference list changed            | Reference-list reorder (`PATCH …/reorder` on budget categories, household item categories, orientations, and one sibling group of areas, #2218) whose `ids` are not exactly the current set; `details.missingIds`, `details.unknownIds` |
| `INVOICES_NOT_CLAIMABLE`            | 409         | Invoices not claimable            | Source-report claim where one or more invoices are not in a claimable state; `details.invoiceIds` lists them                                                                                                                                        |
| `PAPERLESS_NOT_CONFIGURED`          | 503         | Paperless-ngx not configured      | `/api/paperless/*` (except `/status`) and invoice auto-itemize when `PAPERLESS_URL`/`PAPERLESS_API_TOKEN` are not set                                                                                                                               |
| `PAPERLESS_UNREACHABLE`             | 502         | Paperless-ngx unreachable         | Network failure connecting to the Paperless-ngx instance                                                                                                                                                                                            |
| `PAPERLESS_ERROR`                   | 502         | Paperless-ngx upstream error      | Paperless-ngx returned a non-success status                                                                                                                                                                                                         |
| `DUPLICATE_DOCUMENT_LINK`           | 409         | Duplicate document link           | The document is already linked to the entity (on `convert-quotation`: on the `quotation`/`deposit` tier)                                                                                                                                            |
| `ITEMIZED_SUM_EXCEEDS_INVOICE`      | 400         | Itemized sum exceeds invoice      | Sum of `invoice_budget_lines.itemized_amount` would exceed the invoice amount                                                                                                                                                                       |
| `BUDGET_LINE_ALREADY_LINKED`        | 409         | Budget line linked elsewhere      | Linking a budget line that is already linked to a different invoice; on auto-itemize commits also the same line twice in one request, or `append` on a line already linked to this invoice (#2149)                                                  |
| `BUDGET_LINE_ALREADY_ASSIGNED`      | 409         | Budget line already assigned      | Assigning an orphan budget line to a parent item when it already has one                                                                                                                                                                            |
| `INVALID_DEPOSIT_STATUS_TRANSITION` | 400         | Invalid deposit status transition | Attempted status transition is not allowed by the state machine                                                                                                                                                                                     |
| `INVALID_DEPOSIT_DATE_FOR_STATUS`   | 400         | Invalid date for deposit status   | `paidDate` or `claimedDate` set when the status does not support it                                                                                                                                                                                 |
| `REFUND_EXCEEDS_INVOICE`            | 400         | Refunds exceed refund cap         | Sum of refund-type entries would exceed the larger of the invoice amount and the deposit-type sum |
| `INVOICE_NOT_QUOTATION`             | 409         | Invoice is not a quotation        | `POST /api/invoices/:invoiceId/convert-quotation` on an invoice whose status is not `quotation` (Story #2107)                                                                                                                                       |
| `INVALID_METADATA`                  | 400         | Invalid diary metadata            | Diary entry `metadata` fails the per-entry-type shape rules (e.g. `daily_log` weather, signatures)                                                                                                                                                  |
| `INVALID_ENTRY_TYPE`                | 400         | Invalid diary entry type          | Creating a diary entry with a non-manual (automatic-only) entry type                                                                                                                                                                                |
| `IMMUTABLE_ENTRY`                   | 403         | Diary entry is immutable          | Updating an automatic entry or a saved diary entry with signatures, mutating a photo (upload, update, delete, reorder, annotation save/clear) on a saved diary entry with signatures (drafts stay editable, #2124), uploading a photo to an automatic diary entry (#2220), or promoting an automatic entry |
| `ALREADY_SAVED`                     | 400         | Diary entry already saved         | Promoting a diary entry whose status is already `saved`                                                                                                                                                                                             |
| `PAYLOAD_TOO_LARGE`                 | 413         | Payload too large                 | Photo upload exceeds `PHOTO_MAX_FILE_SIZE_MB`, or Fastify body/multipart limits are exceeded                                                                                                                                                        |
| `BACKUP_IN_PROGRESS`                | 409         | Backup/restore running            | Another backup or restore is already in progress                                                                                                                                                                                                    |
| `BACKUP_NOT_FOUND`                  | 404         | Backup not found                  | The named backup archive does not exist in `BACKUP_DIR`                                                                                                                                                                                             |
| `BACKUP_FAILED`                     | 500         | Backup failed                     | Creating the backup archive failed                                                                                                                                                                                                                  |
| `RESTORE_FAILED`                    | 500         | Restore failed                    | Restoring from a backup archive failed                                                                                                                                                                                                              |
| `LLM_NOT_CONFIGURED`                | 503         | LLM not configured                | LLM-backed endpoint called while the `LLM_*` variables are not set                                                                                                                                                                                  |
| `LLM_UNREACHABLE`                   | 502         | LLM provider unreachable          | Network failure calling the LLM provider (`details` suppressed from the response)                                                                                                                                                                   |
| `LLM_INVALID_RESPONSE`              | 502         | LLM invalid response              | LLM returned output that cannot be parsed/validated (`details` suppressed)                                                                                                                                                                          |
| `LLM_UPSTREAM_ERROR`                | 502         | LLM upstream error                | LLM provider returned an error status (`details` suppressed)                                                                                                                                                                                        |

**Clients translate by `code`, never by `message`.** `code` is the stable contract. `message` is untranslated English developer text for logs and API consumers, and the UI must not render it. The client maps `code` to copy through `translateApiError()` (`errors.json`), or through a page-specific `t()` key where a generic code (typically `CONFLICT`) has a page-specific meaning. In `client/src`, an ESLint `no-restricted-syntax` rule rejects reading `.error.message` from an API error body, including destructuring `message` from it (#2129). `ApiClientError#message` carries the same server text; the lint rule does not see it, so code review enforces that one.

A specific reason is always the top-level `code`, never nested as `details.code`: the client cannot translate a reason it has to dig for. `details` carries data only (for example `cycle` or `invoiceIds`). The `ErrorCode` union is derived from the runtime tuple `ERROR_CODES` in `@cornerstone/shared`, and a client test fails when any member lacks an `errors.json` key in any locale. A code with no emitting path is deleted rather than kept as "Reserved".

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

| Code | Usage                                                              |
| ---- | ------------------------------------------------------------------ |
| 200  | Successful retrieval or update                                     |
| 201  | Successful creation                                                |
| 204  | Successful deletion or action with no response body                |
| 302  | OIDC redirects                                                     |
| 400  | Validation error (malformed request)                               |
| 401  | Not authenticated or invalid credentials                           |
| 403  | Not authorized (insufficient role) or action not permitted         |
| 404  | Resource not found or route not found                              |
| 409  | Conflict (duplicate, self-deactivation, last admin, entity in use) |
| 413  | Payload too large (upload/body limits)                             |
| 423  | Account temporarily locked                                         |
| 429  | Rate limit exceeded                                                |
| 500  | Internal server error                                              |
| 502  | Bad gateway (Paperless-ngx or LLM upstream failure)                |
| 503  | Optional integration not configured (Paperless-ngx, LLM)           |

### Content Type

All requests and responses use `application/json`, except:

- OIDC redirect endpoints (`GET /api/auth/oidc/login` and `GET /api/auth/oidc/callback`) which return HTTP redirects (302)
- `204 No Content` responses which have no body

### Pagination

Offset-based pagination is used for list endpoints that may return many items. The standard query parameters and response shape are:

**Query parameters:**

| Parameter  | Type    | Default | Constraints | Description             |
| ---------- | ------- | ------- | ----------- | ----------------------- |
| `page`     | integer | `1`     | >= 1        | Page number (1-indexed) |
| `pageSize` | integer | `25`    | 1-100       | Items per page          |

**Response metadata:**

All paginated list responses include a `pagination` object alongside the `items` array:

```json
{
  "items": [...],
  "pagination": {
    "page": 1,
    "pageSize": 25,
    "totalItems": 47,
    "totalPages": 2
  }
}
```

| Field        | Type    | Description                                        |
| ------------ | ------- | -------------------------------------------------- |
| `page`       | integer | Current page number                                |
| `pageSize`   | integer | Items per page (as requested, clamped to 1-100)    |
| `totalItems` | integer | Total number of items matching the filter criteria |
| `totalPages` | integer | Computed: `ceil(totalItems / pageSize)`            |

**Notes:**

- Page numbers are 1-indexed. Requesting page 0 or negative numbers returns a validation error.
- Requesting a page beyond `totalPages` returns an empty `items` array with valid pagination metadata.
- The `GET /api/users` endpoint does not use pagination (fewer than 5 users). The `GET /api/areas` endpoint does not use pagination (areas are expected to be fewer than ~100). The `GET /api/trades` endpoint does not use pagination (trades are expected to be fewer than ~50). The `GET /api/budget-categories` endpoint does not use pagination (budget categories are a small, finite collection). The `GET /api/budget-sources` endpoint does not use pagination (budget sources are a small, finite collection). The `GET /api/work-items/:id/budgets` endpoint does not use pagination (budget lines per work item are a small collection). The `GET /api/vendors/:id/invoices` endpoint does not use pagination (invoices per vendor are typically fewer than ~50). The `GET /api/milestones` endpoint does not use pagination (milestones are expected to be fewer than ~50).
- The `GET /api/invoices` endpoint (standalone, cross-vendor) uses standard pagination since it spans all vendors and may return many items.

### Filtering & Sorting

List endpoints support filtering and sorting via query parameters:

**Filtering:**

- Filter parameters use the exact field name (e.g., `status`, `assignedUserId`, `areaId`)
- Multiple values for the same filter are not supported in a single parameter; use one value per filter
- Multiple different filters are combined with AND logic
- Text search uses the `q` parameter for case-insensitive substring matching

**Sorting:**

- `sortBy` specifies the field to sort by (default varies per endpoint)
- `sortOrder` specifies direction: `asc` or `desc` (default varies per endpoint)
- Only one sort field is supported per request

### User Response Shape

All user objects returned by the API follow a consistent shape. The `password_hash` and `oidc_subject` fields are **never** included in API responses; whether a subject is bound is exposed only as the derived boolean `oidcLinked`.

`authProvider` and `oidcLinked` are independent: `authProvider` records how the account was created (`local` = setup/admin-created with a password, `oidc` = created without a password: OIDC just-in-time provisioning or an admin-created SSO-only account), while `oidcLinked` records whether an OIDC identity is currently bound. An `oidc` account from JIT provisioning is always linked; an admin-created SSO-only account is `oidcLinked: false` until its first OIDC sign-in. A local account that has signed in via OIDC once is `authProvider: "local"`, `oidcLinked: true`, and can use both sign-in methods. See [ADR-035](ADR-035-OIDC-Account-Linking).

```typescript
interface UserResponse {
  id: string;
  email: string;
  displayName: string;
  role: 'admin' | 'member';
  authProvider: 'local' | 'oidc'; // how the account was CREATED — never changes on linking
  oidcLinked: boolean; // derived: oidc_subject IS NOT NULL — the account can sign in via OIDC
  createdAt: string; // ISO 8601
  updatedAt?: string; // ISO 8601 (included in profile endpoints)
  deactivatedAt?: string | null; // ISO 8601 or null (included in admin list)
}
```

The server emits `oidcLinked`, `updatedAt` and `deactivatedAt` on every user object (`toUserResponse` in
`server/src/services/userService.ts` has a single shape); the optional markers above mirror the shared
type, not what any endpoint omits. `oidcLinked` is required in the shared type
(`shared/src/types/user.ts`), so a client never needs to handle an absent value.

The admin view of `GET /api/users` extends each row with `lockedUntil` (`UserListItem` in
`shared/src/types/user.ts`); see [that endpoint](#get-apiusers). `toUserResponse`, used by `/me`, login,
`PATCH` and `POST`, is unchanged (#2219).

---

## EPIC-08: Paperless-ngx Document Integration

### Overview

EPIC-08 adds two groups of endpoints:

1. **Paperless-ngx Proxy** (`/api/paperless/*`) -- proxies requests to a Paperless-ngx instance, transforming responses into Cornerstone's own shapes. Keeps the API token server-side.
2. **Document Links** (`/api/document-links`) -- CRUD for linking Paperless-ngx documents to Cornerstone entities (work items, household items, invoices).

Both groups require authentication. All proxy endpoints return `503 SERVICE_UNAVAILABLE` with error code `PAPERLESS_NOT_CONFIGURED` if the Paperless-ngx integration is not configured (missing `PAPERLESS_URL` or `PAPERLESS_API_TOKEN` environment variables).

### Environment Variables

| Variable              | Default | Description                                |
| --------------------- | ------- | ------------------------------------------ |
| `PAPERLESS_URL`       | (none)  | Base URL of the Paperless-ngx instance     |
| `PAPERLESS_API_TOKEN` | (none)  | API authentication token for Paperless-ngx |
| `PAPERLESS_FILTER_TAG` | (none) | Optional tag name. When set, only documents with this tag are visible through Cornerstone (see Filter tag below) |

#### Filter tag (`PAPERLESS_FILTER_TAG`)

When a filter tag is configured, Cornerstone shows **only** documents that carry it, and it **fails
closed**: it never falls back to unfiltered results.

| Read | Tag configured and resolved | Tag configured but unresolvable (not found, lookup error or timeout) | No tag configured |
| --- | --- | --- | --- |
| `GET /api/paperless/documents` (list and full-text search) | restricted to the tag (`tags__id__all`) | `502 PAPERLESS_ERROR` | unfiltered |
| By-id reads: `GET /api/paperless/documents/:id`, `…/:id/thumb`, `…/:id/preview`, and every read built on the single-document fetch (`getDocument`: invoice auto-itemize and its preview) | a document without the tag returns `404 NOT_FOUND`, the same shape as a missing document | `502 PAPERLESS_ERROR` | any document |
| Command search, Paperless group (EPIC-21 contract 6) | restricted to the tag | group `status: "unavailable"` | unfiltered |
| Linked-document metadata (bulk fetch, `getDocuments`): `GET /api/document-links`, `GET /api/source-reports`, `POST /api/source-reports/generate-content` | a linked document without the tag is treated like a missing one: its metadata is `null` (see each endpoint) | every linked document is treated as missing (all metadata `null`); the request still succeeds | any document |
| Upload: `POST /api/paperless/documents` | the document is tagged with it | `502 PAPERLESS_ERROR`; nothing is sent to Paperless | uploaded untagged |

The `404` for an untagged document is deliberate: a caller cannot tell an existing but hidden document
from a missing one. `GET /api/paperless/status` reports `filterTag: null` when the configured tag does
not resolve.

See [ADR-015](ADR-015-Paperless-ngx-Integration-Architecture) for design rationale.

---

### Paperless-ngx Proxy Endpoints

#### `GET /api/paperless/status`

Returns the current status of the Paperless-ngx integration (configured, reachable).

**Auth required**: Yes

**Response** (200 OK -- configured and reachable):

```json
{
  "configured": true,
  "reachable": true,
  "error": null
}
```

**Response** (200 OK -- configured but unreachable):

```json
{
  "configured": true,
  "reachable": false,
  "error": "Connection refused"
}
```

**Response** (200 OK -- not configured):

```json
{
  "configured": false,
  "reachable": false,
  "error": null
}
```

Every response also carries two fields the examples above omit:

| Field | Type | Meaning |
| --- | --- | --- |
| `paperlessUrl` | string \| null | The browser-facing base URL for document links: `PAPERLESS_EXTERNAL_URL`, else `PAPERLESS_URL`, passed through `publicUrlWithoutCredentials` (user info, query and hash removed, path kept; #2217); `null` when not configured |
| `filterTag` | string \| null | `PAPERLESS_FILTER_TAG` when it resolves to an existing tag; `null` when unset, not found, or unreachable |

**Notes:**

- This endpoint always returns 200 OK. The status is encoded in the response body.
- Unlike other proxy endpoints, this does not return 503 when Paperless-ngx is not configured.
- The `reachable` check makes a lightweight call to the Paperless-ngx API to verify connectivity.
- **Time limit (#2217):** the probe and the filter-tag lookup share one `AbortSignal.timeout(5000)`. When
  it fires, the response is `reachable: false` with `error: "Timed out after 5 s"`; it is never a 5xx.
  Before #2217 the probe had no limit and hung for as long as the upstream did.
- `error` is the upstream failure text with hosts and ports replaced by `<host>`. Clients must not render
  it (Settings › Integrations shows its own sentence); it stays for logs and diagnostics.

---

#### `GET /api/paperless/documents`

Search and browse documents in Paperless-ngx.

**Auth required**: Yes

**Query parameters:**

| Parameter       | Type   | Default   | Description                                                                  |
| --------------- | ------ | --------- | ---------------------------------------------------------------------------- |
| `query`         | string | (none)    | Full-text search query                                                       |
| `tags`          | string | (none)    | Comma-separated Paperless-ngx tag IDs to filter by                           |
| `correspondent` | number | (none)    | Filter by Paperless-ngx correspondent ID                                     |
| `documentType`  | number | (none)    | Filter by Paperless-ngx document type ID                                     |
| `page`          | number | 1         | Page number (1-indexed)                                                      |
| `pageSize`      | number | 25        | Items per page (max 100)                                                     |
| `sortBy`        | string | `created` | Sort field: `created`, `added`, `modified`, `title`, `archive_serial_number` |
| `sortOrder`     | string | `desc`    | Sort direction: `asc` or `desc`                                              |

**Response** (200 OK):

```json
{
  "documents": [
    {
      "id": 42,
      "title": "Invoice from Builder Co",
      "content": "This invoice covers the foundation work...",
      "tags": [
        {
          "id": 5,
          "name": "invoice",
          "color": "#ff0000",
          "documentCount": 15
        }
      ],
      "created": "2026-01-15",
      "added": "2026-01-16T08:30:00Z",
      "modified": "2026-01-16T08:30:00Z",
      "correspondent": "Builder Co",
      "documentType": "Invoice",
      "archiveSerialNumber": 1042,
      "originalFileName": "invoice-2026-001.pdf",
      "pageCount": 2,
      "searchHit": {
        "score": 0.95,
        "highlights": "This <em>invoice</em> covers the foundation work...",
        "rank": 1
      }
    }
  ],
  "pagination": {
    "page": 1,
    "pageSize": 25,
    "totalItems": 142,
    "totalPages": 6
  }
}
```

**Notes:**

- The `searchHit` field is only present when a `query` parameter is provided. It is `null` for non-search listings.
- The `content` field may be truncated for list views. Use the detail endpoint for full content.
- Tag, correspondent, and document type names are resolved server-side (the Paperless-ngx API returns IDs; the proxy resolves them to names).
- **Filter tag:** with `PAPERLESS_FILTER_TAG` set, results are restricted to that tag; if the tag cannot be resolved the request fails with `502 PAPERLESS_ERROR` and never returns unfiltered results (see Filter tag above).
- **Page stability (#2101):** for listings without `query`, the proxy sends Paperless-ngx `ordering=<sortBy>,id` (both keys in the same direction as `sortOrder`). The `id` tiebreaker makes the order total, so consecutive `page` requests neither repeat nor skip documents. This matters because `created` is date-only (API v9+), so ties are common. Full-text searches (`query` set) are ranked by Paperless-ngx's search index, which accepts only a single sort field, so **no tiebreaker is sent and page boundaries are not guaranteed stable**. Clients that accumulate pages (the infinite-scroll document browser) must de-duplicate by `id`.

**Error responses:**

| HTTP Status | Error Code                 | When                                 |
| ----------- | -------------------------- | ------------------------------------ |
| 503         | `PAPERLESS_NOT_CONFIGURED` | Paperless-ngx integration not set up |
| 502         | `PAPERLESS_UNREACHABLE`    | Cannot connect to Paperless-ngx      |
| 502         | `PAPERLESS_ERROR`          | Paperless-ngx returned an error, or the configured filter tag cannot be resolved |

---

#### `GET /api/paperless/documents/:id`

Fetch metadata for a single Paperless-ngx document.

**Auth required**: Yes

**URL parameters:**

| Parameter | Type   | Description               |
| --------- | ------ | ------------------------- |
| `id`      | number | Paperless-ngx document ID |

**Response** (200 OK):

```json
{
  "document": {
    "id": 42,
    "title": "Invoice from Builder Co",
    "content": "Full document text content here...",
    "tags": [
      {
        "id": 5,
        "name": "invoice",
        "color": "#ff0000",
        "documentCount": 15
      }
    ],
    "created": "2026-01-15",
    "added": "2026-01-16T08:30:00Z",
    "modified": "2026-01-16T08:30:00Z",
    "correspondent": "Builder Co",
    "documentType": "Invoice",
    "archiveSerialNumber": 1042,
    "originalFileName": "invoice-2026-001.pdf",
    "pageCount": 2
  }
}
```

**Error responses:**

| HTTP Status | Error Code                 | When                                 |
| ----------- | -------------------------- | ------------------------------------ |
| 404         | `NOT_FOUND`                | Document not found in Paperless-ngx, or (filter tag configured) the document does not carry the filter tag |
| 503         | `PAPERLESS_NOT_CONFIGURED` | Paperless-ngx integration not set up |
| 502         | `PAPERLESS_UNREACHABLE`    | Cannot connect to Paperless-ngx      |
| 502         | `PAPERLESS_ERROR`          | Paperless-ngx returned an error, or the configured filter tag cannot be resolved |

---

#### `GET /api/paperless/documents/:id/thumb`

Fetch the thumbnail image for a Paperless-ngx document. Returns a binary image response (passthrough from Paperless-ngx).

**Auth required**: Yes

**URL parameters:**

| Parameter | Type   | Description               |
| --------- | ------ | ------------------------- |
| `id`      | number | Paperless-ngx document ID |

**Response** (200 OK):

- Content-Type: `image/webp` (or as returned by Paperless-ngx)
- Body: Binary image data

**Error responses:**

| HTTP Status | Error Code                 | When                                 |
| ----------- | -------------------------- | ------------------------------------ |
| 404         | `NOT_FOUND`                | Document not found in Paperless-ngx, or (filter tag configured) the document does not carry the filter tag |
| 503         | `PAPERLESS_NOT_CONFIGURED` | Paperless-ngx integration not set up |
| 502         | `PAPERLESS_UNREACHABLE`    | Cannot connect to Paperless-ngx      |
| 502         | `PAPERLESS_ERROR`          | The configured filter tag cannot be resolved |

---

#### `GET /api/paperless/documents/:id/preview`

Fetch the preview PDF or original document for viewing. Returns a binary response (passthrough from Paperless-ngx).

**Auth required**: Yes

**URL parameters:**

| Parameter | Type   | Description               |
| --------- | ------ | ------------------------- |
| `id`      | number | Paperless-ngx document ID |

**Response** (200 OK):

- Content-Type: `application/pdf` (or as returned by Paperless-ngx)
- Body: Binary document data

**Error responses:**

| HTTP Status | Error Code                 | When                                 |
| ----------- | -------------------------- | ------------------------------------ |
| 404         | `NOT_FOUND`                | Document not found in Paperless-ngx, or (filter tag configured) the document does not carry the filter tag |
| 503         | `PAPERLESS_NOT_CONFIGURED` | Paperless-ngx integration not set up |
| 502         | `PAPERLESS_UNREACHABLE`    | Cannot connect to Paperless-ngx      |
| 502         | `PAPERLESS_ERROR`          | The configured filter tag cannot be resolved |

---

#### `GET /api/paperless/tags`

List all tags from Paperless-ngx.

**Auth required**: Yes

**Response** (200 OK):

```json
{
  "tags": [
    {
      "id": 5,
      "name": "invoice",
      "color": "#ff0000",
      "documentCount": 15
    },
    {
      "id": 12,
      "name": "contract",
      "color": "#0000ff",
      "documentCount": 8
    }
  ]
}
```

**Notes:**

- Tags are not paginated (Paperless-ngx instances typically have fewer than ~100 tags).
- The `documentCount` field indicates how many documents in Paperless-ngx have this tag.

**Error responses:**

| HTTP Status | Error Code                 | When                                 |
| ----------- | -------------------------- | ------------------------------------ |
| 503         | `PAPERLESS_NOT_CONFIGURED` | Paperless-ngx integration not set up |
| 502         | `PAPERLESS_UNREACHABLE`    | Cannot connect to Paperless-ngx      |
| 502         | `PAPERLESS_ERROR`          | Paperless-ngx returned an error      |

---

#### `GET /api/paperless/correspondents`

List all correspondents from Paperless-ngx. Used to populate the searchable correspondent (vendor) filter in the Paperless-first invoice picker.

**Auth required**: Yes

**Response** (200 OK):

```json
{
  "correspondents": [
    { "id": 3, "name": "Builder Co" },
    { "id": 7, "name": "Elektro Müller GmbH" }
  ]
}
```

**Notes:**

- Correspondents are not paginated (Paperless-ngx instances typically have fewer than ~100 correspondents). Sorted by `id` ascending.
- Returns `{ "correspondents": [] }` when the instance has no correspondents (empty-state, not an error).
- Mirrors the `GET /api/paperless/tags` pattern. Not cached — fetched on demand when the picker opens.
- The returned `id` is passed verbatim to the `correspondent` query parameter on `GET /api/paperless/documents` to filter the document list.

**Error responses:**

| HTTP Status | Error Code                 | When                                 |
| ----------- | -------------------------- | ------------------------------------ |
| 503         | `PAPERLESS_NOT_CONFIGURED` | Paperless-ngx integration not set up |
| 502         | `PAPERLESS_UNREACHABLE`    | Cannot connect to Paperless-ngx      |
| 502         | `PAPERLESS_ERROR`          | Paperless-ngx returned an error      |

---

#### `POST /api/paperless/documents`

Upload a PDF document to Paperless-ngx's consumption pipeline for processing and archival.

**Auth required**: Yes

**Content-Type**: `multipart/form-data`

**Request body** (multipart fields):

| Field      | Type   | Required | Description                                     |
| ---------- | ------ | -------- | ----------------------------------------------- |
| `document` | file   | Yes      | PDF file to upload (must be `application/pdf`)  |
| `title`    | string | Yes      | Display title for the document in Paperless-ngx |

**Response** (201 Created):

```json
{
  "taskId": "12345678-1234-5678-1234-567812345678"
}
```

| Field    | Type   | Description                                                                                                                                                       |
| -------- | ------ | ----------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `taskId` | string | Paperless-ngx consumption task UUID. Upload processes asynchronously; no document ID returned. The document appears in Paperless-ngx after consumption completes. |

**Notes:**

- Only PDF files are accepted. Non-PDF uploads return 400 `VALIDATION_ERROR`.
- File must be provided in the `document` multipart field. Missing file returns 400 `VALIDATION_ERROR`.
- Title must be provided in the `title` multipart field. Missing title returns 400 `VALIDATION_ERROR`.
- If `PAPERLESS_FILTER_TAG` is configured, the document is automatically tagged with that tag. If the tag cannot be resolved, the upload fails with `502 PAPERLESS_ERROR` and nothing is sent to Paperless-ngx, so an upload can never land outside the tag (it would be invisible to Cornerstone).
- Documents do NOT appear immediately in Paperless-ngx; they are queued for consumption. Query the consumption task status in Paperless-ngx to track progress.
- File size is limited by the global multipart limit (default 50MB); oversized files return 413 `PAYLOAD_TOO_LARGE`.

**Error responses:**

| HTTP Status | Error Code                 | When                                         |
| ----------- | -------------------------- | -------------------------------------------- |
| 400         | `VALIDATION_ERROR`         | Non-PDF file, missing file, or missing title |
| 401         | `UNAUTHORIZED`             | No valid session                             |
| 413         | `PAYLOAD_TOO_LARGE`        | File exceeds the multipart size limit        |
| 503         | `PAPERLESS_NOT_CONFIGURED` | Paperless-ngx integration not set up         |
| 502         | `PAPERLESS_UNREACHABLE`    | Cannot connect to Paperless-ngx              |
| 502         | `PAPERLESS_ERROR`          | Paperless-ngx returned an error, or the configured filter tag cannot be resolved (nothing uploaded) |

---

### Document Link Endpoints

These endpoints manage the links between Cornerstone entities and Paperless-ngx documents. They operate on the local `document_links` table, not on Paperless-ngx directly.

#### `POST /api/document-links`

Create a link between a Cornerstone entity and a Paperless-ngx document.

**Auth required**: Yes

**Request body:**

```json
{
  "entityType": "invoice",
  "entityId": "550e8400-e29b-41d4-a716-446655440000",
  "paperlessDocumentId": 42,
  "attachmentType": "quotation"
}
```

| Field                 | Type                        | Validation                                                                                                                                                        |
| --------------------- | --------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `entityType`          | string                      | Required. One of: `work_item`, `household_item`, `invoice`, `budget_source`, `subsidy_program`.                                                                   |
| `entityId`            | string                      | Required. Must reference an existing entity of the given type.                                                                                                    |
| `paperlessDocumentId` | number                      | Required. Must be a positive integer.                                                                                                                             |
| `attachmentType`      | string \| null \| undefined | Optional. Only meaningful for `entityType='invoice'`. One of: `quotation`, `deposit`, `invoice`. Ignored for other entity types (normalized to null). Story #1877 |

**Response** (201 Created):

```json
{
  "documentLink": {
    "id": "a1b2c3d4-e5f6-7890-abcd-ef1234567890",
    "entityType": "invoice",
    "entityId": "550e8400-e29b-41d4-a716-446655440000",
    "paperlessDocumentId": 42,
    "attachmentType": "quotation",
    "createdBy": {
      "id": "user-uuid",
      "displayName": "Admin User"
    },
    "createdAt": "2026-03-01T10:00:00.000Z"
  }
}
```

**Error responses:**

| HTTP Status | Error Code                | When                                                      |
| ----------- | ------------------------- | --------------------------------------------------------- |
| 400         | `VALIDATION_ERROR`        | Invalid entity type, missing fields, or invalid ID format |
| 404         | `NOT_FOUND`               | Referenced entity does not exist                          |
| 409         | `DUPLICATE_DOCUMENT_LINK` | This exact link already exists                            |

---

#### `GET /api/document-links`

List all document links for a given entity, enriched with Paperless-ngx document metadata.

**Auth required**: Yes

**Query parameters:**

| Parameter    | Type   | Required | Description                                                                          |
| ------------ | ------ | -------- | ------------------------------------------------------------------------------------ |
| `entityType` | string | Yes      | One of: `work_item`, `household_item`, `invoice`, `budget_source`, `subsidy_program` |
| `entityId`   | string | Yes      | ID of the entity to get links for                                                    |

**Response** (200 OK):

```json
{
  "documentLinks": [
    {
      "id": "a1b2c3d4-e5f6-7890-abcd-ef1234567890",
      "entityType": "invoice",
      "entityId": "550e8400-e29b-41d4-a716-446655440000",
      "paperlessDocumentId": 42,
      "attachmentType": "invoice",
      "createdBy": {
        "id": "user-uuid",
        "displayName": "Admin User"
      },
      "createdAt": "2026-03-01T10:00:00.000Z",
      "document": {
        "id": 42,
        "title": "Invoice from Builder Co",
        "content": null,
        "tags": [
          {
            "id": 5,
            "name": "invoice",
            "color": "#ff0000",
            "documentCount": 15
          }
        ],
        "created": "2026-01-15",
        "added": "2026-01-16T08:30:00Z",
        "modified": "2026-01-16T08:30:00Z",
        "correspondent": "Builder Co",
        "documentType": "Invoice",
        "archiveSerialNumber": 1042,
        "originalFileName": "invoice-2026-001.pdf",
        "pageCount": 2
      }
    }
  ]
}
```

**Notes:**

- Document metadata is fetched from Paperless-ngx on each request (no caching in Phase 1).
- If a linked document has been deleted from Paperless-ngx, the `document` field will be `null`. The link itself is preserved.
- With `PAPERLESS_FILTER_TAG` configured, a linked document that does not carry the tag is treated the same way: `document` is `null` and the link is preserved. If the configured tag cannot be resolved, every `document` is `null` (see Paperless-ngx › Filter tag).
- The `content` field is set to `null` in list responses to reduce payload size. Use `GET /api/paperless/documents/:id` for full content.
- Document links are not paginated (an entity typically has fewer than ~20 linked documents).
- If Paperless-ngx is not configured, document links are returned without metadata (all `document` fields are `null`).

**Error responses:**

| HTTP Status | Error Code         | When                                          |
| ----------- | ------------------ | --------------------------------------------- |
| 400         | `VALIDATION_ERROR` | Missing or invalid `entityType` or `entityId` |

---

#### `GET /api/document-links/linked-ids`

Returns the distinct set of Paperless-ngx document IDs that are linked to any entity in the system (across all entity types and entity IDs). Used by the document picker to implement system-wide "hide already-linked documents" filtering.

**Auth required**: Yes (session cookie)

**Query parameters**: None

**Response** (200 OK):

```json
{
  "paperlessDocumentIds": [42, 99, 137]
}
```

Returns an empty array `[]` when no documents are linked anywhere.

**Error responses:**

| HTTP Status | Error Code     | When             |
| ----------- | -------------- | ---------------- |
| 401         | `UNAUTHORIZED` | No valid session |

---

#### `PATCH /api/document-links/:id`

Tag, retag, or untag (clear) a document link's attachment type. This is used to categorize invoice source documents by their role (quotation, deposit, or invoice) in the cost claim report.

Non-invoice entity types ignore the provided value and always store null (attachment typing is only meaningful for invoices). Story #1877.

**Auth required**: Yes

**URL parameters:**

| Parameter | Type   | Description      |
| --------- | ------ | ---------------- |
| `id`      | string | Document link ID |

**Request body:**

```json
{
  "attachmentType": "quotation"
}
```

| Field            | Type           | Validation                                                                        |
| ---------------- | -------------- | --------------------------------------------------------------------------------- |
| `attachmentType` | string \| null | Required. One of: `quotation`, `deposit`, `invoice`, or `null` to remove the tag. |

**Response** (200 OK):

```json
{
  "documentLink": {
    "id": "a1b2c3d4-e5f6-7890-abcd-ef1234567890",
    "entityType": "invoice",
    "entityId": "550e8400-e29b-41d4-a716-446655440000",
    "paperlessDocumentId": 42,
    "attachmentType": "quotation",
    "createdBy": {
      "id": "user-uuid",
      "displayName": "Admin User"
    },
    "createdAt": "2026-03-01T10:00:00.000Z"
  }
}
```

**Error responses:**

| HTTP Status | Error Code         | When                         |
| ----------- | ------------------ | ---------------------------- |
| 400         | `VALIDATION_ERROR` | Invalid attachmentType value |
| 401         | `UNAUTHORIZED`     | No valid session             |
| 404         | `NOT_FOUND`        | Document link not found      |

---

#### `DELETE /api/document-links/:id`

Remove a link between a Cornerstone entity and a Paperless-ngx document.

**Auth required**: Yes

**URL parameters:**

| Parameter | Type   | Description      |
| --------- | ------ | ---------------- |
| `id`      | string | Document link ID |

**Response** (204 No Content)

**Error responses:**

| HTTP Status | Error Code  | When                    |
| ----------- | ----------- | ----------------------- |
| 404         | `NOT_FOUND` | Document link not found |

---

## EPIC-04: Household Items & Furniture Management

Household items and furniture management endpoints. Household items are a distinct entity from work items (see [ADR-016](ADR-016-Household-Items-Architecture)), with their own purchase status workflow, category system, delivery tracking, and budget integration. All endpoints require authentication. Both admin and member roles can perform all household item operations (no role restriction).

### Household Item Response Shapes

```typescript
/**
 * Household item category is a string ID referencing the household_item_categories table.
 * No longer a fixed enum — categories are user-manageable via CRUD endpoints.
 * Default seeded values: 'hic-furniture', 'hic-appliances', 'hic-fixtures',
 * 'hic-decor', 'hic-electronics', 'hic-outdoor', 'hic-storage', 'hic-other'.
 */
type HouseholdItemCategory = string;

/** Household item category entity (from household_item_categories table). */
interface HouseholdItemCategoryEntity {
  id: string;
  name: string;
  color: string | null;
  sortOrder: number;
  createdAt: string; // ISO 8601
  updatedAt: string; // ISO 8601
}

type HouseholdItemStatus = 'planned' | 'purchased' | 'scheduled' | 'arrived';

/** Returned in list responses (GET /api/household-items). */
interface HouseholdItemSummary {
  id: string;
  name: string;
  description: string | null;
  category: HouseholdItemCategory;
  status: HouseholdItemStatus;
  vendor: VendorSummary | null;
  url: string | null;
  area: AreaSummary | null;
  quantity: number;
  orderDate: string | null; // YYYY-MM-DD
  targetDeliveryDate: string | null; // YYYY-MM-DD (computed by scheduling engine)
  isLate: boolean; // isPurchaseLate: not arrived, no actual delivery, (latestDeliveryDate ?? earliestDeliveryDate) < today
  actualDeliveryDate: string | null; // YYYY-MM-DD
  earliestDeliveryDate: string | null; // YYYY-MM-DD (user-editable constraint)
  latestDeliveryDate: string | null; // YYYY-MM-DD (user-editable constraint)
  createdBy: UserSummary | null;
  createdAt: string; // ISO 8601
  updatedAt: string; // ISO 8601
  /** Number of budget lines. */
  budgetLineCount: number;
  /** Sum of the VAT-effective plannedAmount across all budget lines (net lines grossed up by 1 + VAT_RATE, rounded to cents per line). */
  totalPlannedAmount: number;
  /** Budget aggregates (planned, actual, subsidy, net). `totalPlanned` equals `totalPlannedAmount` (VAT-effective). `subsidyReduction` is the item's share of the **counted** (approved / received) grants in the expected scenario, capped and pro rata, from the money service (ADR-039, #2228; equal to `expectedTotalPayback` of `GET /api/household-items/:id/subsidy-payback`); `netCost = totalPlanned - subsidyReduction`. */
  budgetSummary: HouseholdItemBudgetAggregate;
}

/** Returned in detail responses (GET /api/household-items/:id). */
interface HouseholdItemDetail extends HouseholdItemSummary {
  /** Dependencies on work items and milestones. */
  dependencies: HouseholdItemDepDetail[];
  /** Linked subsidy program summaries. */
  subsidies: SubsidyProgramSummary[];
}

/** A single dependency row with predecessor details. */
interface HouseholdItemDepDetail {
  householdItemId: string;
  predecessorType: 'work_item' | 'milestone';
  predecessorId: string;
  dependencyType: 'finish_to_start' | 'start_to_start' | 'finish_to_finish' | 'start_to_finish';
  leadLagDays: number;
  predecessor: {
    id: string;
    title: string; // work item title or milestone title
    status: string | null; // work item status (null for milestones)
    endDate: string | null; // work item endDate or milestone targetDate
    area: AreaSummary | null; // non-null only when predecessorType === 'work_item'; null for milestone predecessors
  };
}

/** Lightweight subsidy reference embedded in detail response. */
interface SubsidyProgramSummary {
  id: string;
  name: string;
  reductionType: 'percentage' | 'fixed';
  reductionValue: number;
  applicationStatus: SubsidyApplicationStatus;
}
```

### Household Item Endpoints

#### `GET /api/household-items`

Returns a paginated, filterable, sortable list of household items.

**Auth required**: Yes

**Query parameters:**

| Parameter        | Type   | Default      | Description                                                                                                                                                                                                                                                                                                                                                                                                 |
| ---------------- | ------ | ------------ | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `page`           | number | 1            | Page number (1-indexed)                                                                                                                                                                                                                                                                                                                                                                                     |
| `pageSize`       | number | 25           | Items per page (max 100)                                                                                                                                                                                                                                                                                                                                                                                    |
| `category`       | string | (all)        | Filter by category ID (e.g., `hic-furniture`, `hic-appliances`). Must be a valid `household_item_categories.id`.                                                                                                                                                                                                                                                                                            |
| `status`         | string | (all)        | Filter by status (e.g., `planned`, `purchased`)                                                                                                                                                                                                                                                                                                                                                             |
| `vendorId`       | string | (all)        | Filter by vendor UUID                                                                                                                                                                                                                                                                                                                                                                                       |
| `areaId`         | string | (all)        | Filter by area UUID or comma-separated list of area UUIDs. For each supplied ID the server expands descendants server-side; results are the union of all matching subtrees. Use the sentinel value `__none__` to include items with no area assignment (e.g., `?areaId=__none__` returns only unassigned items; `?areaId=__none__,<uuid>` returns unassigned items OR items in the specified area subtree). |
| `q`              | string | (none)       | Full-text search across name, description                                                                                                                                                                                                                                                                                                                                                                   |
| `plannedCostMin` | number | (none)       | Filter: minimum total VAT-effective planned cost (inclusive; same basis as `totalPlannedAmount`)                                                                                                                                                                                                                                                                                                            |
| `plannedCostMax` | number | (none)       | Filter: maximum total VAT-effective planned cost (inclusive; same basis as `totalPlannedAmount`)                                                                                                                                                                                                                                                                                                            |
| `actualCostMin`  | number | (none)       | Filter: minimum total actual cost (inclusive)                                                                                                                                                                                                                                                                                                                                                               |
| `actualCostMax`  | number | (none)       | Filter: maximum total actual cost (inclusive)                                                                                                                                                                                                                                                                                                                                                               |
| `budgetLinesMin` | number | (none)       | Filter: minimum budget line count (inclusive)                                                                                                                                                                                                                                                                                                                                                               |
| `budgetLinesMax` | number | (none)       | Filter: maximum budget line count (inclusive)                                                                                                                                                                                                                                                                                                                                                               |
| `sortBy`         | string | `created_at` | Sort field: `name`, `category`, `status`, `order_date`, `target_delivery_date`, `created_at`, `updated_at`                                                                                                                                                                                                                                                                                                  |
| `sortOrder`      | string | `desc`       | Sort direction: `asc` or `desc`                                                                                                                                                                                                                                                                                                                                                                             |

**Response** (200 OK):

```json
{
  "items": [
    {
      "id": "hi-001",
      "name": "Kitchen Island",
      "description": "Custom maple kitchen island with granite top",
      "category": "hic-furniture",
      "status": "purchased",
      "vendor": {
        "id": "v-ikea",
        "name": "IKEA",
        "trade": null
      },
      "url": "https://example.com/kitchen-island",
      "area": { "id": "area-kitchen", "name": "Kitchen", "color": "#F59E0B", "ancestors": [] },
      "quantity": 1,
      "orderDate": "2026-03-01",
      "targetDeliveryDate": "2026-04-15",
      "isLate": false,
      "actualDeliveryDate": null,
      "earliestDeliveryDate": "2026-04-10",
      "latestDeliveryDate": "2026-04-20",
      "createdBy": {
        "id": "u1",
        "displayName": "Admin User",
        "email": "admin@example.com"
      },
      "createdAt": "2026-02-28T10:00:00.000Z",
      "updatedAt": "2026-03-01T14:30:00.000Z",
      "budgetLineCount": 2,
      "totalPlannedAmount": 3500.0,
      "budgetSummary": {
        "totalPlanned": 3500.0,
        "totalActual": 0,
        "subsidyReduction": 0,
        "netCost": 3500.0
      }
    }
  ],
  "pagination": {
    "page": 1,
    "pageSize": 25,
    "totalItems": 12,
    "totalPages": 1
  },
  "filterMeta": {
    "plannedCost": { "min": 0, "max": 3500.0 },
    "actualCost": { "min": 0, "max": 0 },
    "budgetLines": { "min": 0, "max": 2 }
  }
}
```

**Error responses:**

| HTTP Status | Error Code         | When                     |
| ----------- | ------------------ | ------------------------ |
| 400         | `VALIDATION_ERROR` | Invalid query parameters |
| 401         | `UNAUTHORIZED`     | No valid session         |

**Notes:**

- Planned cost is VAT-effective everywhere on this endpoint: `totalPlannedAmount`, `budgetSummary.totalPlanned`, the `plannedCostMin`/`plannedCostMax` filters and `filterMeta.plannedCost` all sum each budget line's `planned_amount` with net lines (`includes_vat = 0`) grossed up by `1 + VAT_RATE` (server config `vatRate`, default `0.19`, exposed by `GET /api/config`) and rounded to cents per line. This is the same figure the household-item detail page and `GET /api/budget/breakdown` show, so filtering by planned cost matches what the user sees.

---

#### `POST /api/household-items`

Creates a new household item. The `createdBy` is automatically set to the authenticated user.

**Auth required**: Yes

**Request body:**

```json
{
  "name": "Kitchen Island",
  "description": "Custom maple kitchen island with granite top",
  "category": "hic-furniture",
  "status": "planned",
  "vendorId": "v-ikea",
  "url": "https://example.com/kitchen-island",
  "areaId": "area-kitchen",
  "quantity": 1,
  "orderDate": null,
  "earliestDeliveryDate": "2026-04-01",
  "latestDeliveryDate": "2026-04-30",
  "actualDeliveryDate": null
}
```

| Field                  | Type           | Required | Validation                                                                 |
| ---------------------- | -------------- | -------- | -------------------------------------------------------------------------- |
| `name`                 | string         | Yes      | 1-500 characters                                                           |
| `description`          | string \| null | No       | Max 5000 characters                                                        |
| `category`             | string         | No       | A valid `household_item_categories.id`. Default: `hic-other`               |
| `status`               | string         | No       | One of: `planned`, `purchased`, `scheduled`, `arrived`. Default: `planned` |
| `vendorId`             | string \| null | No       | Must be a valid vendor UUID if provided                                    |
| `url`                  | string \| null | No       | Max 2000 characters                                                        |
| `areaId`               | string \| null | No       | Must be a valid area UUID if provided                                      |
| `quantity`             | number         | No       | Integer >= 1. Default: 1                                                   |
| `orderDate`            | string \| null | No       | YYYY-MM-DD format                                                          |
| `earliestDeliveryDate` | string \| null | No       | YYYY-MM-DD format; user-editable constraint (minimum acceptable date)      |
| `latestDeliveryDate`   | string \| null | No       | YYYY-MM-DD format; user-editable constraint (hard deadline)                |
| `actualDeliveryDate`   | string \| null | No       | YYYY-MM-DD format                                                          |

**Response** (201 Created):

```json
{
  "householdItem": {
    "id": "hi-001",
    "name": "Kitchen Island",
    "...": "full HouseholdItemDetail shape"
  }
}
```

**Error responses:**

| HTTP Status | Error Code         | When                            |
| ----------- | ------------------ | ------------------------------- |
| 400         | `VALIDATION_ERROR` | Invalid or missing fields       |
| 401         | `UNAUTHORIZED`     | No valid session                |
| 400         | `VALIDATION_ERROR` | Non-existent vendorId or areaId |

---

#### `GET /api/household-items/:id`

Returns the full detail of a household item, including tags, linked work items, and linked subsidies.

**Auth required**: Yes

**URL parameters:**

| Parameter | Type   | Description         |
| --------- | ------ | ------------------- |
| `id`      | string | Household item UUID |

**Response** (200 OK):

```json
{
  "householdItem": {
    "id": "hi-001",
    "name": "Kitchen Island",
    "description": "Custom maple kitchen island with granite top",
    "category": "hic-furniture",
    "status": "purchased",
    "vendor": { "id": "v-ikea", "name": "IKEA", "trade": null },
    "url": "https://example.com/kitchen-island",
    "area": { "id": "area-kitchen", "name": "Kitchen", "color": "#F59E0B", "ancestors": [] },
    "quantity": 1,
    "orderDate": "2026-03-01",
    "targetDeliveryDate": "2026-04-15",
    "isLate": false,
    "actualDeliveryDate": null,
    "earliestDeliveryDate": "2026-04-10",
    "latestDeliveryDate": "2026-04-20",
    "createdBy": { "id": "u1", "displayName": "Admin User", "email": "admin@example.com" },
    "createdAt": "2026-02-28T10:00:00.000Z",
    "updatedAt": "2026-03-01T14:30:00.000Z",
    "budgetLineCount": 2,
    "totalPlannedAmount": 3500.0,
    "subsidies": [
      {
        "id": "sp-001",
        "name": "Energy Efficiency Grant",
        "reductionType": "percentage",
        "reductionValue": 15,
        "applicationStatus": "approved"
      }
    ]
  }
}
```

**Error responses:**

| HTTP Status | Error Code     | When                        |
| ----------- | -------------- | --------------------------- |
| 401         | `UNAUTHORIZED` | No valid session            |
| 404         | `NOT_FOUND`    | Household item ID not found |

---

#### `PATCH /api/household-items/:id`

Updates an existing household item. All fields are optional; only provided fields are updated.

**Auth required**: Yes

**URL parameters:**

| Parameter | Type   | Description         |
| --------- | ------ | ------------------- |
| `id`      | string | Household item UUID |

**Request body:**

```json
{
  "name": "Updated Kitchen Island",
  "status": "scheduled",
  "areaId": "area-kitchen"
}
```

| Field                  | Type           | Required | Validation                                                                                  |
| ---------------------- | -------------- | -------- | ------------------------------------------------------------------------------------------- |
| `name`                 | string         | No       | 1-500 characters                                                                            |
| `description`          | string \| null | No       | Max 5000 characters                                                                         |
| `category`             | string         | No       | A valid `household_item_categories.id`                                                      |
| `status`               | string         | No       | One of the valid statuses                                                                   |
| `vendorId`             | string \| null | No       | Must be a valid vendor UUID if provided; null clears the vendor                             |
| `url`                  | string \| null | No       | Max 2000 characters                                                                         |
| `areaId`               | string \| null | No       | Valid area UUID or null to clear                                                            |
| `quantity`             | number         | No       | Integer >= 1                                                                                |
| `orderDate`            | string \| null | No       | YYYY-MM-DD format                                                                           |
| `earliestDeliveryDate` | string \| null | No       | YYYY-MM-DD format; user-editable constraint                                                 |
| `latestDeliveryDate`   | string \| null | No       | YYYY-MM-DD format; user-editable constraint                                                 |
| `actualDeliveryDate`   | string \| null | No       | YYYY-MM-DD format. Auto-set to today when `status` changes to "arrived" if not already set. |

**Response** (200 OK):

When the call changed `status` or `actualDeliveryDate`, the body also carries a top-level `undo` sibling of `householdItem` ([contract 11](#11-status-undo-by-snapshot--implemented-2209-story-13-)). Backward status moves keep `actualDeliveryDate`; a date later than today is accepted.

```json
{
  "householdItem": {
    "...": "full HouseholdItemDetail shape"
  }
}
```

**Notes:**

- When `status` is changed to "arrived" and `actualDeliveryDate` is not provided in the request and is currently null, the server auto-populates `actualDeliveryDate` with today's date (YYYY-MM-DD).
- Explicit `actualDeliveryDate` values in the request body are always respected (auto-set does not override).

**Error responses:**

| HTTP Status | Error Code         | When                                                      |
| ----------- | ------------------ | --------------------------------------------------------- |
| 400         | `VALIDATION_ERROR` | Invalid fields or no fields provided                      |
| 401         | `UNAUTHORIZED`     | No valid session                                          |
| 404         | `NOT_FOUND`        | Household item not found; non-existent vendorId or areaId |

---

#### `DELETE /api/household-items/:id`

Deletes a household item and all associated data (notes, budget lines, dependency links, subsidy links). Also cleans up any `document_links` entries for this household item.

**Auth required**: Yes

**URL parameters:**

| Parameter | Type   | Description         |
| --------- | ------ | ------------------- |
| `id`      | string | Household item UUID |

**Response** (204 No Content)

**Error responses:**

| HTTP Status | Error Code     | When                        |
| ----------- | -------------- | --------------------------- |
| 401         | `UNAUTHORIZED` | No valid session            |
| 404         | `NOT_FOUND`    | Household item ID not found |

**Notes:**

- Cascade deletes handle `household_item_notes`, `household_item_budgets`, `household_item_deps`, and `household_item_subsidies` via FK ON DELETE CASCADE.
- `document_links` entries must be cleaned up in application code (no FK constraint on polymorphic table).

---

### Household Item Note Endpoints

Notes are nested under household items. Each note represents a comment or observation about the item. Notes are NOT paginated (a household item typically has fewer than ~50 notes).

#### `GET /api/household-items/:householdItemId/notes`

Returns all notes for a household item, ordered by creation date (newest first).

**Auth required**: Yes

**Path parameters:**

| Parameter         | Type   | Description         |
| ----------------- | ------ | ------------------- |
| `householdItemId` | string | Household item UUID |

**Response** (200 OK):

```json
{
  "notes": [
    {
      "id": "n1",
      "householdItemId": "hi-001",
      "content": "Confirmed color matches kitchen theme",
      "createdBy": {
        "id": "u1",
        "displayName": "Admin User",
        "email": "admin@example.com"
      },
      "createdAt": "2026-03-01T10:00:00.000Z",
      "updatedAt": "2026-03-01T10:00:00.000Z"
    }
  ]
}
```

**Error responses:**

| HTTP Status | Error Code     | When                        |
| ----------- | -------------- | --------------------------- |
| 401         | `UNAUTHORIZED` | No valid session            |
| 404         | `NOT_FOUND`    | Household item ID not found |

---

#### `POST /api/household-items/:householdItemId/notes`

Creates a new note on a household item. The `createdBy` is automatically set to the authenticated user.

**Auth required**: Yes

**Path parameters:**

| Parameter         | Type   | Description         |
| ----------------- | ------ | ------------------- |
| `householdItemId` | string | Household item UUID |

**Request body:**

```json
{
  "content": "Confirmed color matches kitchen theme"
}
```

| Field     | Type   | Required | Validation         |
| --------- | ------ | -------- | ------------------ |
| `content` | string | Yes      | 1-10000 characters |

**Response** (201 Created):

```json
{
  "note": {
    "id": "n1",
    "householdItemId": "hi-001",
    "content": "Confirmed color matches kitchen theme",
    "createdBy": { "id": "u1", "displayName": "Admin User", "email": "admin@example.com" },
    "createdAt": "2026-03-01T10:00:00.000Z",
    "updatedAt": "2026-03-01T10:00:00.000Z"
  }
}
```

**Error responses:**

| HTTP Status | Error Code         | When                        |
| ----------- | ------------------ | --------------------------- |
| 400         | `VALIDATION_ERROR` | Invalid or missing content  |
| 401         | `UNAUTHORIZED`     | No valid session            |
| 404         | `NOT_FOUND`        | Household item ID not found |

---

#### `PATCH /api/household-items/:householdItemId/notes/:noteId`

Updates an existing note. Only the note author or an admin can update a note.

**Auth required**: Yes

**Path parameters:**

| Parameter         | Type   | Description         |
| ----------------- | ------ | ------------------- |
| `householdItemId` | string | Household item UUID |
| `noteId`          | string | Note UUID           |

**Request body:**

```json
{
  "content": "Updated note content"
}
```

| Field     | Type   | Required | Validation         |
| --------- | ------ | -------- | ------------------ |
| `content` | string | Yes      | 1-10000 characters |

**Response** (200 OK):

```json
{
  "note": {
    "...": "full note shape"
  }
}
```

**Error responses:**

| HTTP Status | Error Code         | When                                    |
| ----------- | ------------------ | --------------------------------------- |
| 400         | `VALIDATION_ERROR` | Invalid content                         |
| 401         | `UNAUTHORIZED`     | No valid session                        |
| 403         | `FORBIDDEN`        | User is not the author and not an admin |
| 404         | `NOT_FOUND`        | Household item or note ID not found     |

---

#### `DELETE /api/household-items/:householdItemId/notes/:noteId`

Deletes a note. Only the note author or an admin can delete a note.

**Auth required**: Yes

**Path parameters:**

| Parameter         | Type   | Description         |
| ----------------- | ------ | ------------------- |
| `householdItemId` | string | Household item UUID |
| `noteId`          | string | Note UUID           |

**Response** (204 No Content)

**Error responses:**

| HTTP Status | Error Code     | When                                    |
| ----------- | -------------- | --------------------------------------- |
| 401         | `UNAUTHORIZED` | No valid session                        |
| 403         | `FORBIDDEN`    | User is not the author and not an admin |
| 404         | `NOT_FOUND`    | Household item or note ID not found     |

---

### Household Item Budget Line Endpoints

Budget lines are nested under household items. Each budget line represents a cost estimate or allocation with its own confidence level, optional vendor, budget category, and budget source. Budget lines are NOT paginated. The structure mirrors work item budget lines exactly. As of EPIC-15, household item budget lines **can** be linked to invoices via the `invoice_budget_lines` junction table (same model as work item budget lines).

#### `GET /api/household-items/:householdItemId/budgets`

Returns all budget lines for a household item.

**Auth required**: Yes

**Path parameters:**

| Parameter         | Type   | Description         |
| ----------------- | ------ | ------------------- |
| `householdItemId` | string | Household item UUID |

**Response** (200 OK):

```json
{
  "budgets": [
    {
      "id": "hb-001",
      "householdItemId": "hi-001",
      "description": "Kitchen island base unit",
      "plannedAmount": 2500.0,
      "confidence": "quote",
      "confidenceMargin": 0.05,
      "budgetCategory": {
        "id": "bc-furniture",
        "name": "Furniture",
        "description": "Furniture and fixtures",
        "color": "#8B5CF6",
        "sortOrder": 3,
        "createdAt": "2026-02-20T10:00:00.000Z",
        "updatedAt": "2026-02-20T10:00:00.000Z"
      },
      "budgetSource": {
        "id": "bs-1",
        "name": "Savings Account",
        "sourceType": "savings"
      },
      "vendor": {
        "id": "v-ikea",
        "name": "IKEA",
        "trade": null
      },
      "actualCost": 0,
      "actualCostPaid": 0,
      "invoiceCount": 0,
      "createdBy": {
        "id": "u1",
        "displayName": "Admin User",
        "email": "admin@example.com"
      },
      "createdAt": "2026-02-28T10:00:00.000Z",
      "updatedAt": "2026-02-28T10:00:00.000Z"
    }
  ]
}
```

**Notes:**

- As of EPIC-15, `actualCost`, `actualCostPaid`, and `invoiceCount` are computed from `invoice_budget_lines` for household item budget lines, using the same logic as work item budget lines. The `invoiceLink` field is also populated when a link exists.
- `confidenceMargin` is a computed field: `own_estimate` = 0.20, `professional_estimate` = 0.10, `quote` = 0.05, `invoice` = 0.

**Error responses:**

| HTTP Status | Error Code     | When                        |
| ----------- | -------------- | --------------------------- |
| 401         | `UNAUTHORIZED` | No valid session            |
| 404         | `NOT_FOUND`    | Household item ID not found |

---

#### `POST /api/household-items/:householdItemId/budgets`

Creates a new budget line for a household item. The `createdBy` is automatically set to the authenticated user.

**Auth required**: Yes

**Path parameters:**

| Parameter         | Type   | Description         |
| ----------------- | ------ | ------------------- |
| `householdItemId` | string | Household item UUID |

**Request body:**

```json
{
  "description": "Kitchen island base unit",
  "plannedAmount": 2500.0,
  "confidence": "quote",
  "budgetCategoryId": "bc-furniture",
  "budgetSourceId": "bs-1",
  "vendorId": "v-ikea"
}
```

| Field              | Type           | Required | Validation                                                                                   |
| ------------------ | -------------- | -------- | -------------------------------------------------------------------------------------------- |
| `description`      | string \| null | No       | Max 500 characters                                                                           |
| `plannedAmount`    | number         | Yes      | Must be >= 0                                                                                 |
| `confidence`       | string         | No       | One of: `own_estimate`, `professional_estimate`, `quote`, `invoice`. Default: `own_estimate` |
| `budgetCategoryId` | string \| null | No       | Ignored -- automatically set to `bc-household-items`                                         |
| `budgetSourceId`   | string \| null | No       | Must be a valid budget source UUID if provided                                               |
| `vendorId`         | string \| null | No       | Must be a valid vendor UUID if provided                                                      |

**Response** (201 Created):

```json
{
  "budget": {
    "...": "full budget line shape"
  }
}
```

**Notes:**

- `budgetCategoryId` is automatically assigned to `bc-household-items` (seeded by migration 0016). Any user-supplied value is silently ignored. This ensures all household item budget lines are grouped under the "Household Items" budget category for reporting.

**Error responses:**

| HTTP Status | Error Code         | When                                               |
| ----------- | ------------------ | -------------------------------------------------- |
| 400         | `VALIDATION_ERROR` | Invalid or missing fields                          |
| 401         | `UNAUTHORIZED`     | No valid session                                   |
| 404         | `NOT_FOUND`        | Household item, budget source, or vendor not found |

---

#### `PATCH /api/household-items/:householdItemId/budgets/:budgetId`

Updates an existing budget line. All fields are optional; only provided fields are updated. The `updatedAt` timestamp is set automatically. This endpoint supports same-table moves only (move within household items) — to move a budget line to a work item, use `PATCH /api/invoices/:invoiceId/budget-lines/:id` instead.

**Auth required**: Yes

**Path parameters:**

| Parameter         | Type   | Description         |
| ----------------- | ------ | ------------------- |
| `householdItemId` | string | Household item UUID |
| `budgetId`        | string | Budget line UUID    |

**Request body** (all fields optional, at least one required):

```json
{
  "plannedAmount": 2800.0,
  "confidence": "invoice"
}
```

| Field              | Type           | Validation                                                          |
| ------------------ | -------------- | ------------------------------------------------------------------- |
| `description`      | string \| null | Max 500 characters; null clears the description                     |
| `plannedAmount`    | number         | Must be >= 0                                                        |
| `confidence`       | string         | One of: `own_estimate`, `professional_estimate`, `quote`, `invoice` |
| `budgetCategoryId` | string \| null | Valid budget category UUID or null to clear                         |
| `budgetSourceId`   | string \| null | Valid budget source UUID or null to clear                           |
| `vendorId`         | string \| null | Valid vendor UUID or null to clear                                  |

**Response** (200 OK):

```json
{
  "budget": {
    "...": "full budget line shape"
  }
}
```

**Error responses:**

| HTTP Status | Error Code         | When                                                   |
| ----------- | ------------------ | ------------------------------------------------------ |
| 400         | `VALIDATION_ERROR` | Invalid fields or no fields provided                   |
| 401         | `UNAUTHORIZED`     | No valid session                                       |
| 404         | `NOT_FOUND`        | Household item, budget line, or reference ID not found |

**Notes:**

- Cross-table moves (household item to work item or vice versa) are not supported by this endpoint. Use `PATCH /api/invoices/:invoiceId/budget-lines/:id` to move budget lines between work items and household items.

---

#### `DELETE /api/household-items/:householdItemId/budgets/:budgetId`

Deletes a budget line from a household item.

**Auth required**: Yes

**Path parameters:**

| Parameter         | Type   | Description         |
| ----------------- | ------ | ------------------- |
| `householdItemId` | string | Household item UUID |
| `budgetId`        | string | Budget line UUID    |

**Response** (204 No Content)

**Error responses:**

| HTTP Status | Error Code     | When                                       |
| ----------- | -------------- | ------------------------------------------ |
| 401         | `UNAUTHORIZED` | No valid session                           |
| 404         | `NOT_FOUND`    | Household item or budget line ID not found |

---

### Household Item Dependency Endpoints

Manages dependencies between household items and work items or milestones. Dependencies define scheduling relationships (e.g., "this household item delivery depends on this work item finishing") that the scheduling engine uses to compute `earliestDeliveryDate` and `latestDeliveryDate`. Not paginated.

#### `GET /api/household-items/:id/dependencies`

Returns all dependencies for a household item, with predecessor details.

**Auth required**: Yes

**Path parameters:**

| Parameter | Type   | Description         |
| --------- | ------ | ------------------- |
| `id`      | string | Household item UUID |

**Response** (200 OK):

```json
{
  "dependencies": [
    {
      "householdItemId": "hi-001",
      "predecessorType": "work_item",
      "predecessorId": "wi-001",
      "dependencyType": "finish_to_start",
      "leadLagDays": 3,
      "predecessor": {
        "id": "wi-001",
        "title": "Install Kitchen Cabinets",
        "status": "not_started",
        "endDate": "2026-05-05"
      }
    },
    {
      "householdItemId": "hi-001",
      "predecessorType": "milestone",
      "predecessorId": "1",
      "dependencyType": "finish_to_start",
      "leadLagDays": 0,
      "predecessor": {
        "id": "1",
        "title": "Kitchen Complete",
        "status": null,
        "endDate": "2026-06-01"
      }
    }
  ]
}
```

**Error responses:**

| HTTP Status | Error Code     | When                        |
| ----------- | -------------- | --------------------------- |
| 401         | `UNAUTHORIZED` | No valid session            |
| 404         | `NOT_FOUND`    | Household item ID not found |

---

#### `POST /api/household-items/:id/dependencies`

Creates a dependency between a household item and a work item or milestone.

**Auth required**: Yes

**Path parameters:**

| Parameter | Type   | Description         |
| --------- | ------ | ------------------- |
| `id`      | string | Household item UUID |

**Request body:**

```json
{
  "predecessorType": "work_item",
  "predecessorId": "wi-001",
  "dependencyType": "finish_to_start",
  "leadLagDays": 3
}
```

| Field             | Type   | Required | Validation                                                                                                     |
| ----------------- | ------ | -------- | -------------------------------------------------------------------------------------------------------------- |
| `predecessorType` | string | Yes      | `"work_item"` or `"milestone"`                                                                                 |
| `predecessorId`   | string | Yes      | Must be a valid work item UUID or milestone ID                                                                 |
| `dependencyType`  | string | No       | One of: `finish_to_start`, `start_to_start`, `finish_to_finish`, `start_to_finish`. Default: `finish_to_start` |
| `leadLagDays`     | number | No       | Integer. Positive = lag, negative = lead. Default: 0                                                           |

**Response** (201 Created):

```json
{
  "dependency": {
    "householdItemId": "hi-001",
    "predecessorType": "work_item",
    "predecessorId": "wi-001",
    "dependencyType": "finish_to_start",
    "leadLagDays": 3,
    "predecessor": {
      "id": "wi-001",
      "title": "Install Kitchen Cabinets",
      "status": "not_started",
      "endDate": "2026-05-05"
    }
  }
}
```

**Error responses:**

| HTTP Status | Error Code             | When                                                                                         |
| ----------- | ---------------------- | -------------------------------------------------------------------------------------------- |
| 400         | `VALIDATION_ERROR`     | Missing or invalid fields                                                                    |
| 401         | `UNAUTHORIZED`         | No valid session                                                                             |
| 404         | `NOT_FOUND`            | Household item or predecessor not found                                                      |
| 409         | `DUPLICATE_DEPENDENCY` | A dependency on this predecessor (same `predecessorType` and `predecessorId`) already exists |

---

#### `DELETE /api/household-items/:id/dependencies/:predecessorType/:predecessorId`

Removes a dependency from a household item.

**Auth required**: Yes

**Path parameters:**

| Parameter         | Type   | Description                    |
| ----------------- | ------ | ------------------------------ |
| `id`              | string | Household item UUID            |
| `predecessorType` | string | `work_item` or `milestone`     |
| `predecessorId`   | string | Work item UUID or milestone ID |

**Response** (204 No Content)

**Error responses:**

| HTTP Status | Error Code     | When                                   |
| ----------- | -------------- | -------------------------------------- |
| 401         | `UNAUTHORIZED` | No valid session                       |
| 404         | `NOT_FOUND`    | Household item or dependency not found |

---

### Household Item Subsidy Link Endpoints

Manages the M:N relationship between household items and subsidy programs. Not paginated.

#### `GET /api/household-items/:householdItemId/subsidies`

Returns all subsidy programs linked to a household item.

**Auth required**: Yes

**Path parameters:**

| Parameter         | Type   | Description         |
| ----------------- | ------ | ------------------- |
| `householdItemId` | string | Household item UUID |

**Response** (200 OK):

```json
{
  "subsidies": [
    {
      "id": "sp-001",
      "name": "Energy Efficiency Grant",
      "reductionType": "percentage",
      "reductionValue": 15,
      "applicationStatus": "approved"
    }
  ]
}
```

**Error responses:**

| HTTP Status | Error Code     | When                        |
| ----------- | -------------- | --------------------------- |
| 401         | `UNAUTHORIZED` | No valid session            |
| 404         | `NOT_FOUND`    | Household item ID not found |

---

#### `POST /api/household-items/:householdItemId/subsidies`

Links a subsidy program to a household item.

**Auth required**: Yes

**Path parameters:**

| Parameter         | Type   | Description         |
| ----------------- | ------ | ------------------- |
| `householdItemId` | string | Household item UUID |

**Request body:**

```json
{
  "subsidyProgramId": "sp-001"
}
```

| Field              | Type   | Required | Validation                           |
| ------------------ | ------ | -------- | ------------------------------------ |
| `subsidyProgramId` | string | Yes      | Must be a valid subsidy program UUID |

**Response** (201 Created):

```json
{
  "subsidy": {
    "id": "sp-001",
    "name": "Energy Efficiency Grant",
    "reductionType": "percentage",
    "reductionValue": 15,
    "applicationStatus": "approved"
  }
}
```

**Error responses:**

| HTTP Status | Error Code         | When                                           |
| ----------- | ------------------ | ---------------------------------------------- |
| 400         | `VALIDATION_ERROR` | Missing or invalid subsidyProgramId            |
| 401         | `UNAUTHORIZED`     | No valid session                               |
| 404         | `NOT_FOUND`        | Household item or subsidy program ID not found |
| 409         | `CONFLICT`         | Link already exists                            |

---

#### `DELETE /api/household-items/:householdItemId/subsidies/:subsidyProgramId`

Removes a subsidy program link from a household item.

**Auth required**: Yes

**Path parameters:**

| Parameter          | Type   | Description          |
| ------------------ | ------ | -------------------- |
| `householdItemId`  | string | Household item UUID  |
| `subsidyProgramId` | string | Subsidy program UUID |

**Response** (204 No Content)

**Error responses:**

| HTTP Status | Error Code     | When                                               |
| ----------- | -------------- | -------------------------------------------------- |
| 401         | `UNAUTHORIZED` | No valid session                                   |
| 404         | `NOT_FOUND`    | Household item, subsidy program, or link not found |

---

### Household Item Subsidy Payback Endpoint

#### `GET /api/household-items/:householdItemId/subsidy-payback`

Returns the household item's share of every non-rejected grant linked to it, and the totals of the counted grants. Same rules and same response fields as [`GET /api/work-items/:workItemId/subsidy-payback`](#get-apiwork-itemsworkitemidsubsidy-payback) (money engine, ADR-039, since #2228); household lines use their invoice and offer links too.

**Auth required**: Yes

**Path parameters:**

| Parameter         | Type   | Description         |
| ----------------- | ------ | ------------------- |
| `householdItemId` | string | Household item UUID |

**Response** (200 OK):

```json
{
  "householdItemId": "hi-001",
  "minTotalPayback": 375.0,
  "maxTotalPayback": 525.0,
  "expectedTotalPayback": 450.0,
  "subsidies": [
    {
      "subsidyProgramId": "sp-001",
      "name": "Grant A",
      "reductionType": "percentage",
      "reductionValue": 15,
      "minPayback": 375.0,
      "maxPayback": 525.0,
      "expectedPayback": 450.0,
      "counted": true
    }
  ]
}
```

**Response type definitions:**

```typescript
interface HouseholdItemSubsidyPaybackResponse {
  householdItemId: string;
  /** Σ minPayback of the counted (approved / received) grants: best scenario. */
  minTotalPayback: number;
  /** Σ maxPayback of the counted grants: worst scenario. */
  maxTotalPayback: number;
  /** Σ expectedPayback of the counted grants: expected scenario. */
  expectedTotalPayback: number;
  /** One entry per non-rejected linked grant, ordered by name, id. Empty when none is linked. */
  subsidies: SubsidyPaybackEntry[];
}

/** The same SubsidyPaybackEntry shape as the work item endpoint (min / max / expected = best /
 *  worst / expected scenario share; counted = approved or received). */
interface SubsidyPaybackEntry {
  subsidyProgramId: string;
  name: string;
  reductionType: 'percentage' | 'fixed';
  reductionValue: number;
  minPayback: number;
  maxPayback: number;
  expectedPayback: number;
  counted: boolean;
}
```

**Error responses:**

| HTTP Status | Error Code     | When                        |
| ----------- | -------------- | --------------------------- |
| 401         | `UNAUTHORIZED` | No valid session            |
| 404         | `NOT_FOUND`    | Household item ID not found |

**Notes:**

- Same rules as `GET /api/work-items/:workItemId/subsidy-payback`: counted grants only in the totals, the item's capped pro-rata share of each grant, `min*` / `max*` = best / worst scenario (a capped grant can give min > max), legacy fixed grants as described there (`reductionValue` per item split over its eligible lines, each part capped at the line's cost; an item with no eligible line gets 0).
- A household line linked to an invoice or offer costs its itemized amounts at face value (before #2228 household lines ignored their invoice links here).
- The same share is the item's `budgetSummary.subsidyReduction` on `GET /api/household-items` when the grant is counted (expected scenario).
- When no grants are linked, all totals are 0 and `subsidies` is an empty array.

---

### Household Item Category Endpoints

Household item categories are user-manageable lookup values. Categories are not paginated (expected to remain a small set). All endpoints require authentication; both admin and member roles have access.

#### `GET /api/household-item-categories`

Returns all household item categories, sorted by `sortOrder` ascending, then `name` ascending (#2215).

**Auth required**: Yes

**Response** (200 OK):

```json
{
  "categories": [
    {
      "id": "hic-furniture",
      "name": "Furniture",
      "color": "#8B5CF6",
      "sortOrder": 0,
      "createdAt": "2026-03-06T10:00:00.000Z",
      "updatedAt": "2026-03-06T10:00:00.000Z"
    },
    {
      "id": "hic-appliances",
      "name": "Appliances",
      "color": "#3B82F6",
      "sortOrder": 1,
      "createdAt": "2026-03-06T10:00:00.000Z",
      "updatedAt": "2026-03-06T10:00:00.000Z"
    }
  ]
}
```

**Error responses:**

| HTTP Status | Error Code     | When             |
| ----------- | -------------- | ---------------- |
| 401         | `UNAUTHORIZED` | No valid session |

---

#### `POST /api/household-item-categories`

Creates a new household item category.

**Auth required**: Yes

**Request body:**

```json
{
  "name": "Smart Home",
  "color": "#10B981",
  "sortOrder": 8
}
```

| Field       | Type           | Required | Validation                                          |
| ----------- | -------------- | -------- | --------------------------------------------------- |
| `name`      | string         | Yes      | 1-100 characters; must be unique (case-insensitive) |
| `color`     | string \| null | No       | Hex color code `#RRGGBB` format. Default: null      |
| `sortOrder` | number         | No       | Non-negative integer. Default: appended (#2215)     |

**Response** (201 Created):

```json
{
  "id": "a1b2c3d4-...",
  "name": "Smart Home",
  "color": "#10B981",
  "sortOrder": 8,
  "createdAt": "2026-03-06T12:00:00.000Z",
  "updatedAt": "2026-03-06T12:00:00.000Z"
}
```

**Error responses:**

| HTTP Status | Error Code         | When                                                            |
| ----------- | ------------------ | --------------------------------------------------------------- |
| 400         | `VALIDATION_ERROR` | Invalid or missing fields                                       |
| 401         | `UNAUTHORIZED`     | No valid session                                                |
| 409         | `CONFLICT`         | A category with the same name already exists (case-insensitive) |

---

#### `PATCH /api/household-item-categories/reorder`

Saves the whole order of the list in one request (#2215). Body `{ "ids": string[] }` with every id of the
list exactly once; `200 OK` with `{ "categories": [...] }` in the new order; `409 REORDER_SET_MISMATCH` when the
ids are not exactly the current set. Full specification: [Reference List Reorder](#reference-list-reorder).

---

When `sortOrder` is omitted on create, the category is appended: `sort_order = MAX(sort_order) + 1`
(0 when the list is empty; #2215, previously `0`).

#### `GET /api/household-item-categories/:id`

Returns a single household item category by ID.

**Auth required**: Yes

**URL parameters:**

| Parameter | Type   | Description |
| --------- | ------ | ----------- |
| `id`      | string | Category ID |

**Response** (200 OK):

```json
{
  "id": "hic-furniture",
  "name": "Furniture",
  "color": "#8B5CF6",
  "sortOrder": 0,
  "createdAt": "2026-03-06T10:00:00.000Z",
  "updatedAt": "2026-03-06T10:00:00.000Z"
}
```

**Error responses:**

| HTTP Status | Error Code     | When               |
| ----------- | -------------- | ------------------ |
| 401         | `UNAUTHORIZED` | No valid session   |
| 404         | `NOT_FOUND`    | Category not found |

---

#### `PATCH /api/household-item-categories/:id`

Updates a household item category. All fields are optional; at least one must be provided.

**Auth required**: Yes

**URL parameters:**

| Parameter | Type   | Description |
| --------- | ------ | ----------- |
| `id`      | string | Category ID |

**Request body:**

```json
{
  "name": "Updated Name",
  "color": "#EF4444",
  "sortOrder": 5
}
```

| Field       | Type           | Required | Validation                                          |
| ----------- | -------------- | -------- | --------------------------------------------------- |
| `name`      | string         | No       | 1-100 characters; must be unique (case-insensitive) |
| `color`     | string \| null | No       | Hex color code `#RRGGBB` format; null clears color  |
| `sortOrder` | number         | No       | Non-negative integer                                |

**Renaming a built-in category (#2213).** Same rule as `PATCH /api/trades/:id`: when `name` is given and
its trimmed value differs from the stored `name` (case-sensitive), the server sets `translation_key` to
`NULL` in the same `UPDATE`, so the typed name shows in every locale. A `name` equal to the stored one
keeps the key.

**Response** (200 OK):

```json
{
  "id": "hic-furniture",
  "name": "Updated Name",
  "color": "#EF4444",
  "sortOrder": 5,
  "createdAt": "2026-03-06T10:00:00.000Z",
  "updatedAt": "2026-03-06T14:00:00.000Z"
}
```

**Error responses:**

| HTTP Status | Error Code         | When                                                           |
| ----------- | ------------------ | -------------------------------------------------------------- |
| 400         | `VALIDATION_ERROR` | No fields provided, or invalid field values                    |
| 401         | `UNAUTHORIZED`     | No valid session                                               |
| 404         | `NOT_FOUND`        | Category not found                                             |
| 409         | `CONFLICT`         | A category with the new name already exists (case-insensitive) |

---

#### `DELETE /api/household-item-categories/:id`

Deletes a household item category. Fails if any household items reference this category.

**Auth required**: Yes

**URL parameters:**

| Parameter | Type   | Description |
| --------- | ------ | ----------- |
| `id`      | string | Category ID |

**Response** (204 No Content)

**Error responses:**

| HTTP Status | Error Code        | When                                                  |
| ----------- | ----------------- | ----------------------------------------------------- |
| 401         | `UNAUTHORIZED`    | No valid session                                      |
| 404         | `NOT_FOUND`       | Category not found                                    |
| 409         | `CATEGORY_IN_USE` | Category is referenced by one or more household items |

**Notes:**

- `CATEGORY_IN_USE`: `details` is **not sent**: the error is raised with `suppressDetails` (#315 hardening), so its counts reach only the server log and the response carries `code` and `message` alone. Server-side counts (log only): `householdItemCount`.

---

### Budget Overview Update

The existing `GET /api/budget/overview` endpoint (EPIC-05) must be updated to include household item budget lines in its aggregation. The following changes apply:

- `totalPlanned` includes household item budget lines in addition to work item budget lines.
- `byCategory` breakdowns include household item budget line contributions per category.
- `bySource` breakdowns include household item budget line contributions per source.
- `subsidySummary` includes household items that have linked, non-rejected subsidies. (Since #2228 only `approved` / `received` grants count; see Budget Overview Response Shape.)
- The response shape does not change; the backend aggregates across both `work_item_budgets` and `household_item_budgets` via UNION queries.

---

## EPIC-09: Dashboard & Project Health Center

### User Preferences

User preferences store per-user UI settings as key-value pairs. Values are always strings; complex data (arrays, objects) is JSON-encoded by the client before storage.

#### Shared Types

```typescript
/** A single user preference */
interface UserPreference {
  key: string;
  value: string;
  updatedAt: string;
}

/** Well-known preference keys */
type PreferenceKey =
  | 'dashboard.hiddenCards' // legacy (read only by migration 0048): JSON array of card IDs to hide
  | 'home.hiddenSections' // JSON array of hideable Home section ids (EPIC-21 contract 18)
  | 'home.collapsedSections' // JSON array of collapsed Home section ids (tidy-up only)
  | 'home.movedNoticeSeen' // 'true' once the "what moved where" notice was dismissed
  | 'home.setupDismissed' // 'true' once set-up mode was skipped
  | 'attention.snoozed' // JSON object { "<attention row key>": "YYYY-MM-DD" } (snoozed until, exclusive)
  | 'theme' // 'light' | 'dark' | 'system'
  | 'locale'; // ISO 639-1 language code (e.g., 'en', 'de')

/** Value shape of `attention.snoozed` (JSON-encoded) */
type AttentionSnoozedPreference = Record<string, string>;
```

**Notes on preference keys:**

- Keys use dot-notation namespacing (e.g., `dashboard.hiddenCards`)
- Unknown keys are accepted and stored -- the API does not validate key names, allowing the client to evolve preference keys without backend changes
- Exceptions: `attention.snoozed` and the four `home.*` keys are validated strictly on `PATCH` (EPIC-21 contract 18); other keys keep the free-form behaviour
- `dashboard.hiddenCards` is legacy since #2230: no client reads or writes it; migration 0048 read it once to seed `home.hiddenSections`, and existing rows are kept
- Values are opaque strings from the API perspective; the client is responsible for encoding/decoding

---

#### `GET /api/users/me/preferences`

Returns all preferences for the current user.

**Auth required**: Yes

**Response** (200 OK):

```json
{
  "preferences": [
    {
      "key": "dashboard.hiddenCards",
      "value": "[\"budget-variance\",\"vendor-summary\"]",
      "updatedAt": "2026-03-05T10:00:00.000Z"
    },
    {
      "key": "theme",
      "value": "dark",
      "updatedAt": "2026-03-05T09:30:00.000Z"
    }
  ]
}
```

**Notes:**

- Returns an empty `preferences` array if the user has no saved preferences
- Not paginated (preference count is inherently small per user)

**Error responses:**

| HTTP Status | Error Code     | When             |
| ----------- | -------------- | ---------------- |
| 401         | `UNAUTHORIZED` | No valid session |

---

#### `PATCH /api/users/me/preferences`

Upsert a single preference. Creates the preference if it does not exist, or updates the value if it does.

**Auth required**: Yes

**Request body:**

```json
{
  "key": "dashboard.hiddenCards",
  "value": "[\"budget-variance\"]"
}
```

**Validation:**

- `key`: Required, non-empty string, max 100 characters
- `value`: Required, string, max 4096 characters

**Response** (200 OK):

```json
{
  "key": "dashboard.hiddenCards",
  "value": "[\"budget-variance\"]",
  "updatedAt": "2026-03-05T10:30:00.000Z"
}
```

**Error responses:**

| HTTP Status | Error Code         | When                                |
| ----------- | ------------------ | ----------------------------------- |
| 400         | `VALIDATION_ERROR` | Missing or invalid `key` or `value`; an `attention.snoozed` or `home.*` value that breaks contract 18's rules (`details: { key, reason }`) |
| 401         | `UNAUTHORIZED`     | No valid session                    |

---

#### `DELETE /api/users/me/preferences/:key`

Deletes a single preference by key.

**Auth required**: Yes

**Response** (204 No Content): Empty body.

**Error responses:**

| HTTP Status | Error Code     | When                                                  |
| ----------- | -------------- | ----------------------------------------------------- |
| 401         | `UNAUTHORIZED` | No valid session                                      |
| 404         | `NOT_FOUND`    | No preference with the given key exists for this user |

---

### Household Settings

Application-level settings for household metadata consumed by the Bank Report Wizard and other features. These settings apply to the entire household (not per-user).

#### Shared Types

```typescript
/** Languages the household writes its own entries in (#2215). Runtime tuple; type derived from it. */
export const ENTRIES_LANGUAGES = ['de', 'en'] as const;
export type EntriesLanguage = (typeof ENTRIES_LANGUAGES)[number];
/** Last step of the unset-value resolution (see "Unset value" below). */
export const FALLBACK_ENTRIES_LANGUAGE: EntriesLanguage = 'en';

/** Household-wide settings for Bank Report Wizard and other features. */
interface HouseholdSettings {
  householdName: string | null;
  householdAddress: string | null;
  /** "Language of your entries" (#2215). Never null: resolved as in "Unset value" when no row exists. */
  entriesLanguage: EntriesLanguage;
}

/** Request body for updating household settings. */
interface UpdateHouseholdSettingsRequest {
  householdName?: string | null;
  householdAddress?: string | null;
  entriesLanguage?: EntriesLanguage;
}
```

**Notes on settings:**

- Both fields are nullable and optional in requests (partial updates supported)
- Setting a field to `null` clears it; omitting a field leaves it unchanged
- Settings return nulls before any values have been written (lazy initialization)
- Story #1877: Initial use case is Bank Report Wizard sender metadata
- **`entriesLanguage` (#2215, Settings › Project setup › House, "Language of your entries")**: the
  language the household writes its notes, descriptions and other free text in. It is **not** the UI
  language (that is the per-user `locale` preference, Settings › Account) and not a server env setting
  (so not on `GET /api/config`). Stored in `app_settings` under the key `entries_language` as `de` or `en`;
  **no migration** (rows are lazily created). It is never null, and it cannot be cleared, only changed.
- **Unset value of `entriesLanguage` (owner decision on #2215: "until someone sets it, it matches the
  language of the person who set up the house").** While no valid `entries_language` row exists (no row,
  or a stored value outside `ENTRIES_LANGUAGES`), the server **derives** the value on every read and
  **never writes it**:
  1. **The founder** is the earliest-created user: `SELECT id FROM users ORDER BY created_at ASC, id ASC
     LIMIT 1`, regardless of role and of deactivation. That is the account `POST /api/auth/setup` created
     (OIDC provisioning refuses an empty `users` table, so nothing can precede it).
  2. If the founder's `user_preferences` row with `key = 'locale'` holds `de` or `en`, that is the value.
  3. Otherwise (no founder yet, no stored locale, `system`, or anything else) it is
     `FALLBACK_ENTRIES_LANGUAGE` (`en`). The server cannot see a browser language, so `system` is not
     resolved further.

  **Why it cannot flip because of another user.** The founder is fixed for the life of the database:
  users are never hard-deleted (deactivation keeps the row), `created_at` and `id` never change, and the
  query ignores `role`, so promoting, demoting, adding or deactivating users does not change who the
  founder is. Only the founder's **own** `locale` preference is read, so another user's locale change
  never reaches the derivation. The founder changing their own UI language does move the unset value;
  that is the owner's rule taken literally ("matches the language of the person who set up the house").
  The first `PATCH /api/settings` that carries `entriesLanguage` writes the row, and from then on the
  stored value is returned and nothing is derived. The client never writes the derived value back (the
  House form sends `entriesLanguage` only when the user changed the select), so loading the page does not
  freeze it by accident.

  **Rejected alternatives.** Freezing the value on the first `GET` races with the client's first locale
  sync right after setup (both run on the first page load), so the stored result would depend on request
  order. Writing it during `POST /api/auth/setup` would need the client to send a language to the setup
  endpoint (an auth-route change) and would still leave every existing instance without a row. "Earliest
  admin" would change with role changes. A read-time derivation over a fixed founder is the smallest
  deterministic rule.
- **Client use of `entriesLanguage`**: user-entered text is rendered with `lang={entriesLanguage}` on its
  element so the browser's `hyphens: auto` hyphenates with the right dictionary. The UI reads it from the
  settings it already loads for the house name (one fetch, shared context); no other endpoint carries it.
- **Who may change settings**: any authenticated user, admin or member (the Project setup page is
  member-guarded). This holds for all three fields.

---

#### `GET /api/settings`

Returns current household settings.

**Auth required**: Yes

**Response** (200 OK):

```json
{
  "settings": {
    "householdName": "Johnson Family",
    "householdAddress": "123 Main Street, Springfield, IL 62701, USA",
    "entriesLanguage": "de"
  }
}
```

**Notes:**

- Returns nulls for name and address not yet configured. `entriesLanguage` is always present: the stored
  value, else the founder's stored `de`/`en` locale, else `"en"` (see "Unset value of `entriesLanguage`")
- Does not require prior writes (settings are lazily initialized)

**Error responses:**

| HTTP Status | Error Code     | When             |
| ----------- | -------------- | ---------------- |
| 401         | `UNAUTHORIZED` | No valid session |

---

#### `PATCH /api/settings`

Updates household settings. All fields are optional; only provided fields are updated.

**Auth required**: Yes

**Request body:**

```json
{
  "householdName": "Johnson Family",
  "householdAddress": "123 Main Street, Springfield, IL 62701, USA",
  "entriesLanguage": "en"
}
```

| Field              | Type           | Validation                                                                    |
| ------------------ | -------------- | ----------------------------------------------------------------------------- |
| `householdName`    | string \| null | Optional. Max 200 characters; null clears the field.                          |
| `householdAddress` | string \| null | Optional. Max 500 characters; null clears the field.                          |
| `entriesLanguage`  | string         | Optional. JSON schema `enum: ENTRIES_LANGUAGES` (`de`, `en`); null is a `400`. |

At least one field must be provided (the service's "no fields" check counts `entriesLanguage`).

**Response** (200 OK):

```json
{
  "settings": {
    "householdName": "Johnson Family",
    "householdAddress": "123 Main Street, Springfield, IL 62701, USA",
    "entriesLanguage": "en"
  }
}
```

**Error responses:**

| HTTP Status | Error Code         | When                                                                                      |
| ----------- | ------------------ | ----------------------------------------------------------------------------------------- |
| 400         | `VALIDATION_ERROR` | No fields provided, fields too long, `entriesLanguage` null or not in `ENTRIES_LANGUAGES` |
| 401         | `UNAUTHORIZED`     | No valid session                                       |

---

### Dashboard Data Sources

The dashboard does **not** introduce new data endpoints. It aggregates data from existing endpoints:

| Dashboard Section   | Data Source                              | Existing Endpoint                                                     |
| ------------------- | ---------------------------------------- | --------------------------------------------------------------------- |
| Budget Overview     | Budget aggregation                       | `GET /api/budget/overview`                                            |
| Budget by Source    | Budget source breakdown                  | `GET /api/budget-sources`                                             |
| Subsidy Status      | Subsidy program summaries                | `GET /api/subsidy-programs`                                           |
| Timeline / Upcoming | Timeline data (milestones, work items)   | `GET /api/timeline`                                                   |
| Pending Invoices    | Invoice list filtered by status          | `GET /api/invoices?status=pending`                                    |
| Work Item Progress  | Status counts derived from timeline data | `GET /api/timeline` (client-side aggregation of `workItems[].status`) |

---

## EPIC-15: Budget-Line Invoice Linking Rework

EPIC-15 replaces the 1:1 FK model between invoices and budget lines with a many-to-many junction table. See [ADR-018](ADR-018-Invoice-Budget-Line-Junction-Table) for the architectural rationale.

### Invoice Budget Line Response Shape

```typescript
interface InvoiceBudgetLineResponse {
  id: string;
  invoiceId: string;
  workItemBudgetId: string | null;
  householdItemBudgetId: string | null;
  itemizedAmount: number;

  // Resolved from the linked budget line
  budgetLineDescription: string | null;
  plannedAmount: number;
  confidence: ConfidenceLevel;

  // Resolved from the linked budget line's category
  categoryId: string | null;
  categoryName: string | null;
  categoryColor: string | null;

  // Resolved from the linked budget line's parent item
  parentItemId: string | null; // work item ID, household item ID, or null if unassigned
  parentItemTitle: string | null; // work item title, household item name, or null if unassigned
  parentItemType: 'work_item' | 'household_item' | 'unassigned'; // 'unassigned' when work_item_id/household_item_id is NULL
  parentItemArea: AreaSummary | null; // non-null only when parentItemType === 'work_item'; always null for household-item-linked or unassigned lines

  createdAt: string;
  updatedAt: string;
}
```

### Invoice Budget Line Endpoints

Budget lines are nested under invoices. These endpoints manage the many-to-many relationship between invoices and budget lines (work item or household item). All endpoints require authentication.

#### `GET /api/invoices/:invoiceId/budget-lines`

Returns all budget lines linked to an invoice, with resolved details and the computed remaining amount.

**Auth required**: Yes

**Path parameters:**

| Parameter   | Type   | Description  |
| ----------- | ------ | ------------ |
| `invoiceId` | string | Invoice UUID |

**Response** (200 OK):

```json
{
  "budgetLines": [
    {
      "id": "ibl-1",
      "invoiceId": "inv-1",
      "workItemBudgetId": "b1",
      "householdItemBudgetId": null,
      "itemizedAmount": 1500.0,
      "budgetLineDescription": "Foundation concrete materials",
      "plannedAmount": 8500.0,
      "confidence": "quote",
      "categoryId": "bc-materials",
      "categoryName": "Materials",
      "categoryColor": "#3B82F6",
      "parentItemId": "wi-1",
      "parentItemTitle": "Foundation Work",
      "parentItemType": "work_item",
      "parentItemArea": {
        "id": "area-1",
        "name": "Foundation",
        "color": "#FF6B6B",
        "ancestors": []
      },
      "createdAt": "2026-03-15T10:00:00.000Z",
      "updatedAt": "2026-03-15T10:00:00.000Z"
    },
    {
      "id": "ibl-2",
      "invoiceId": "inv-1",
      "workItemBudgetId": "b2",
      "householdItemBudgetId": null,
      "itemizedAmount": 1000.0,
      "budgetLineDescription": "Foundation labor",
      "plannedAmount": 5000.0,
      "confidence": "professional_estimate",
      "categoryId": "bc-labor",
      "categoryName": "Labor",
      "categoryColor": "#EF4444",
      "parentItemId": "wi-1",
      "parentItemTitle": "Foundation Work",
      "parentItemType": "work_item",
      "parentItemArea": {
        "id": "area-1",
        "name": "Foundation",
        "color": "#FF6B6B",
        "ancestors": []
      },
      "createdAt": "2026-03-15T10:00:00.000Z",
      "updatedAt": "2026-03-15T10:00:00.000Z"
    }
  ],
  "remainingAmount": 0
}
```

**Notes:**

- `remainingAmount` is computed: `invoice.amount - SUM(budgetLines[].itemizedAmount)`.
- Budget lines are sorted by `created_at` ascending (oldest first).
- If the linked budget line has been deleted (both budget FKs are NULL), the row is excluded from the response and should be cleaned up.

**Error responses:**

| HTTP Status | Error Code     | When                      |
| ----------- | -------------- | ------------------------- |
| 401         | `UNAUTHORIZED` | No valid session          |
| 404         | `NOT_FOUND`    | Invoice ID does not exist |

---

#### `POST /api/invoices/:invoiceId/budget-lines`

Links a budget line to an invoice with an itemized amount.

**Auth required**: Yes

**Path parameters:**

| Parameter   | Type   | Description  |
| ----------- | ------ | ------------ |
| `invoiceId` | string | Invoice UUID |

**Request body:**

```json
{
  "workItemBudgetId": "b1",
  "itemizedAmount": 1500.0
}
```

| Field                   | Type           | Required | Validation                                                                   |
| ----------------------- | -------------- | -------- | ---------------------------------------------------------------------------- |
| `workItemBudgetId`      | string \| null | No       | Must be a valid work item budget line UUID. XOR with `householdItemBudgetId` |
| `householdItemBudgetId` | string \| null | No       | Must be a valid HI budget line UUID. XOR with `workItemBudgetId`             |
| `itemizedAmount`        | number         | Yes      | Must be > 0                                                                  |

**Response** (201 Created):

```json
{
  "budgetLine": {
    "id": "ibl-1",
    "invoiceId": "inv-1",
    "workItemBudgetId": "b1",
    "householdItemBudgetId": null,
    "itemizedAmount": 1500.0,
    "budgetLineDescription": "Foundation concrete materials",
    "plannedAmount": 8500.0,
    "confidence": "quote",
    "categoryId": "bc-materials",
    "categoryName": "Materials",
    "categoryColor": "#3B82F6",
    "parentItemId": "wi-1",
    "parentItemTitle": "Foundation Work",
    "parentItemType": "work_item",
    "createdAt": "2026-03-15T10:00:00.000Z",
    "updatedAt": "2026-03-15T10:00:00.000Z"
  },
  "remainingAmount": 1000.0
}
```

**Error responses:**

| HTTP Status | Error Code                     | When                                                                                   |
| ----------- | ------------------------------ | -------------------------------------------------------------------------------------- |
| 400         | `VALIDATION_ERROR`             | Missing or invalid fields, itemizedAmount <= 0, neither or both budget IDs provided    |
| 400         | `ITEMIZED_SUM_EXCEEDS_INVOICE` | Adding this link would cause the sum of itemized amounts to exceed the invoice total   |
| 401         | `UNAUTHORIZED`                 | No valid session                                                                       |
| 404         | `NOT_FOUND`                    | Invoice ID or budget line ID does not exist                                            |
| 409         | `BUDGET_LINE_ALREADY_LINKED`   | The specified budget line is already linked to a different invoice (exclusive linking) |

---

#### `PATCH /api/invoices/:invoiceId/budget-lines/:id`

Updates an existing invoice-budget-line link with full edit + optional parent move. Runs atomically in a single transaction.

**Auth required**: Yes

**Path parameters:**

| Parameter   | Type   | Description              |
| ----------- | ------ | ------------------------ |
| `invoiceId` | string | Invoice UUID             |
| `id`        | string | Invoice budget line UUID |

**Request body** (all fields optional, at least one required):

```json
{
  "itemizedAmount": 2000.0,
  "description": "Materials for kitchen",
  "plannedAmount": 5000.0,
  "confidence": "invoice",
  "budgetCategoryId": "bc-materials",
  "budgetSourceId": null,
  "vendorId": "v-001",
  "quantity": 10,
  "unit": "bags",
  "unitPrice": 250.0,
  "includesVat": true,
  "newWorkItemId": "wi-456",
  "newHouseholdItemId": null
}
```

| Field                | Type           | Validation                                                                                             |
| -------------------- | -------------- | ------------------------------------------------------------------------------------------------------ |
| `itemizedAmount`     | number         | Optional, must be > 0 if provided                                                                      |
| `description`        | string \| null | Optional, max 500 characters; null clears the description                                              |
| `plannedAmount`      | number         | Optional, must be >= 0 if provided                                                                     |
| `confidence`         | string         | Optional, one of: `own_estimate`, `professional_estimate`, `quote`, `invoice`                          |
| `budgetCategoryId`   | string \| null | Optional, valid budget category UUID or null to clear                                                  |
| `budgetSourceId`     | string \| null | Optional, valid budget source UUID or null to clear                                                    |
| `vendorId`           | string \| null | Optional, valid vendor UUID or null to clear                                                           |
| `quantity`           | number \| null | Optional, must be >= 0 if provided                                                                     |
| `unit`               | string \| null | Optional, max 50 characters; null clears the unit                                                      |
| `unitPrice`          | number \| null | Optional, must be >= 0 if provided                                                                     |
| `includesVat`        | boolean        | Optional, true if the unit price includes VAT                                                          |
| `newWorkItemId`      | string \| null | Optional, target work item UUID to move the budget line to; mutually exclusive with newHouseholdItemId |
| `newHouseholdItemId` | string \| null | Optional, target household item UUID to move the budget line to; mutually exclusive with newWorkItemId |

**Response** (200 OK):

```json
{
  "budgetLine": {
    "id": "ibl-001",
    "invoiceId": "inv-001",
    "workItemBudgetId": "wib-456",
    "householdItemBudgetId": null,
    "itemizedAmount": 2000.0,
    "budgetLineDescription": "Materials for kitchen",
    "plannedAmount": 5000.0,
    "confidence": "invoice",
    "categoryId": "bc-materials",
    "categoryName": "Materials",
    "categoryColor": "#FF6B6B",
    "categoryTranslationKey": "budgetCategories.materials",
    "parentItemId": "wi-456",
    "parentItemTitle": "Install Kitchen Cabinets",
    "parentItemType": "work_item",
    "parentItemArea": null,
    "createdAt": "2026-05-22T10:00:00Z",
    "updatedAt": "2026-05-22T11:30:00Z"
  },
  "remainingAmount": 500.0
}
```

**Error responses:**

| HTTP Status | Error Code                     | When                                                                                     |
| ----------- | ------------------------------ | ---------------------------------------------------------------------------------------- |
| 400         | `VALIDATION_ERROR`             | No fields provided, invalid values, or mutually exclusive move fields both provided      |
| 400         | `ITEMIZED_SUM_EXCEEDS_INVOICE` | Updating this amount would cause the sum of itemized amounts to exceed the invoice total |
| 401         | `UNAUTHORIZED`                 | No valid session                                                                         |
| 404         | `NOT_FOUND`                    | Invoice ID, budget line link ID, or target work item/household item does not exist       |

**Notes:**

- All changes to the underlying budget line and the invoice-budget-line link are applied in a single transaction. If any constraint is violated, the entire operation is rolled back.
- The response shape is `InvoiceBudgetLineCreateResponse` with `budgetLine` (full `InvoiceBudgetLineDetailResponse`) and `remainingAmount`.

---

#### `DELETE /api/invoices/:invoiceId/budget-lines/:id`

Removes a budget line link from an invoice. This unlinks the budget line -- it does not delete the budget line itself.

**Auth required**: Yes

**Path parameters:**

| Parameter   | Type   | Description              |
| ----------- | ------ | ------------------------ |
| `invoiceId` | string | Invoice UUID             |
| `id`        | string | Invoice budget line UUID |

**Response** (204 No Content): Empty body.

**Error responses:**

| HTTP Status | Error Code     | When                                                                                      |
| ----------- | -------------- | ----------------------------------------------------------------------------------------- |
| 401         | `UNAUTHORIZED` | No valid session                                                                          |
| 404         | `NOT_FOUND`    | Invoice ID or budget line link ID does not exist, or link does not belong to this invoice |

---

#### `POST /api/invoices/:invoiceId/auto-itemize`

Extracts line items from a Paperless-ngx document using LLM-based OCR and optional dry-run preview. Supports both dry-run preview (extraction only, no DB writes) and commit mode (save extracted lines as invoice budget lines).

**Auth required**: Yes

**Path parameters:**

| Parameter   | Type   | Description  |
| ----------- | ------ | ------------ |
| `invoiceId` | string | Invoice UUID |

**Request body:**

```json
{
  "paperlessDocumentId": 42,
  "mode": "append",
  "dryRun": true,
  "lines": [],
  "invoicePatch": {
    "amount": 1250.5,
    "date": "2026-05-12",
    "dueDate": "2026-06-11",
    "invoiceNumber": "INV-2026-042",
    "notes": "Updated from auto-itemize page"
  }
}
```

| Field                 | Type                         | Required     | Notes                                                                                                                                                                                                                                        |
| --------------------- | ---------------------------- | ------------ | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `paperlessDocumentId` | integer                      | Yes          | Paperless document ID. Must be linked to this invoice via `document_links`. Returns 404 if not linked.                                                                                                                                       |
| `mode`                | `"append"` \| `"replace"`    | Yes          | `append` = add to existing lines; `replace` = first delete the invoice's auto-created budget lines (`work_item_budgets` with `origin = 'auto'`, cascading their junction rows). Links to any other budget line survive; see assignment modes |
| `dryRun`              | boolean                      | Yes          | `true` = LLM extraction only, return `{ lines, warnings }`, no DB writes. `false` = commit extracted.                                                                                                                                        |
| `lines`               | `ExtractedLine[]`            | Yes (commit) | When `dryRun: false`, user-edited extracted line data. Max 200 items. Ignored when `dryRun: true`.                                                                                                                                           |
| `invoicePatch`        | `InvoicePatchForAutoItemize` | No           | Optional invoice metadata patch applied transactionally with line creation. Only honored when `dryRun: false`. Ignored on dry-run. Must contain at least one property when present. Vendor cannot be patched here.                           |

**`InvoicePatchForAutoItemize` shape:**

```typescript
interface InvoicePatchForAutoItemize {
  invoiceNumber?: string | null;
  amount?: number; // exclusiveMinimum: 0
  date?: string; // YYYY-MM-DD
  dueDate?: string | null; // YYYY-MM-DD
  notes?: string | null;
}
```

The patch is a strict subset of `UpdateInvoiceRequest`: `status` and `vendorId` are NOT patchable through this endpoint. Vendor changes go through the existing `PATCH /api/vendors/:vendorId/invoices/:invoiceId` endpoint (and re-parenting an invoice to a different vendor is not currently supported by the API). Status changes go through the same PATCH endpoint.

**Transactional semantics:**

When `dryRun: false` is sent with both `invoicePatch` and `lines`, the patch is applied first and the lines are then created inside the same SQLite transaction. If line creation fails (validation error, `ITEMIZED_SUM_EXCEEDS_INVOICE`, transient DB error), the patch is rolled back — the invoice remains in its prior state. The endpoint never leaves the database in a half-applied state.

**ExtractedLine shape** (`shared/src/types/budgetExtraction.ts`; request schema `lineItemSchema` in `server/src/routes/invoiceAutoItemize.ts`, `additionalProperties: false`):

```typescript
interface ExtractedLine {
  description: string; // Required. 1-1000 chars
  quantity?: number;
  unit?: string; // Max 100 chars
  unitPrice?: number;
  totalAmount: number; // Required. >= 0
  includesVat?: boolean; // false = totalAmount is net; persisted amounts are grossed up (see below)
  vatRate?: number; // Informational; not consulted by persistence
  vendorName?: string;
  confidence: number; // Required. 0..1
  assignedBudgetLineId?: string; // Existing budget line to link (assign-existing)
  assignedBudgetLineType?: 'work_item' | 'household_item'; // FK family of assignedBudgetLineId
  assignmentMode?: 'create-new' | 'assign-existing'; // Absent = inferred from assignedBudgetLineId
  budgetCategoryId?: string | null; // create-new only. Max 36 chars
  budgetSourceId?: string | null; // create-new only. Absent = discretionary source. Max 36 chars
  category?: string | null; // Dry-run output only: raw LLM category name, mapped server-side to budgetCategoryId
}
```

All optional fields also accept `null` on the request.

**Assignment modes (commit):**

- **`create-new`** (or `assignmentMode` absent and no `assignedBudgetLineId`): creates a new `work_item_budgets` row (origin `'auto'`) from the line's `description`, `quantity`, `unit`, `unitPrice`, `totalAmount`, `includesVat`, `budgetCategoryId` and `budgetSourceId`, then an `invoice_budget_lines` junction row.
- **`assign-existing`** (or `assignmentMode` absent and `assignedBudgetLineId` set): **links only.** Both `assignedBudgetLineId` and `assignedBudgetLineType` are required (400 `VALIDATION_ERROR` otherwise); the referenced line must exist (404 `NOT_FOUND` otherwise). The server creates only the `invoice_budget_lines` junction row, with `itemizedAmount` = the VAT-effective `totalAmount` (grossed up when `includesVat: false`). **The referenced budget line is never modified**: the line's `description`, `quantity`, `unit`, `unitPrice`, `budgetCategoryId` and `budgetSourceId` are ignored in this mode. **A budget line is linked at most once** (user decision, #2149): to at most one invoice, and by at most one row per request. The server validates every `assign-existing` row before any write, inside the commit transaction, and rejects the **whole request** with 409 `BUDGET_LINE_ALREADY_LINKED` (nothing is written) when (a) two rows in `lines` reference the same budget line (`reason: 'duplicate_in_request'`), (b) the line is linked to a different invoice (`reason: 'linked_to_other_invoice'`), or (c) in `append` mode, the line is already linked to this invoice (`reason: 'linked_to_this_invoice'`). `details` is `{ budgetLineId, budgetLineType, reason }`. In `replace` mode, a line still linked to this invoice after the `replace` deletion (non-auto links survive it) is not rejected: its single existing junction row's `itemizedAmount` is **overwritten** with the row's VAT-effective `totalAmount` and `updatedAt` is bumped — amounts are never summed, so re-running a `replace` save is idempotent for re-linked lines. Clients should not offer such lines: the review-page picker hides budget lines linked to any invoice in either mode and lines already chosen by another row of the same draft. Every row's VAT-effective `totalAmount` counts toward the `ITEMIZED_SUM_EXCEEDS_INVOICE` check, which compares `amount` against the invoice's total stored `itemizedAmount` after the call: all of the invoice's junction rows that survive any `replace`-mode deletion, plus everything this call inserted or overwrote. (#2149)

VAT-effective amount: `includesVat: false` multiplies `totalAmount` by `1 + VAT_RATE` (server config `vatRate`, default `0.19`, the same value exposed by `GET /api/config`), rounded to cents; any other value uses `totalAmount` as is. The per-line `vatRate` field is not consulted.

**Response (dry-run, 200 OK):**

```json
{
  "lines": [
    {
      "description": "Concrete blocks (50 units @ €5.20)",
      "quantity": 50,
      "unit": "blocks",
      "unitPrice": 5.2,
      "totalAmount": 260.0
    }
  ],
  "warnings": [
    {
      "code": "TOTAL_MISMATCH",
      "extractedTotal": 1200.0,
      "invoiceTotal": 1500.0
    }
  ]
}
```

**Response (commit, 200 OK):**

Full `InvoiceBudgetLineListDetailResponse` shape (same as `GET /api/invoices/:invoiceId/budget-lines`):

```json
{
  "budgetLines": [
    {
      "id": "ibl-1",
      "invoiceId": "inv-1",
      "workItemBudgetId": null,
      "householdItemBudgetId": null,
      "itemizedAmount": 260.0,
      "budgetLineDescription": "Concrete blocks (50 units @ €5.20)",
      "plannedAmount": null,
      "confidence": "unconfirmed",
      "categoryId": null,
      "categoryName": null,
      "categoryColor": null,
      "parentItemId": null,
      "parentItemTitle": null,
      "parentItemType": "unassigned",
      "parentItemArea": null,
      "createdAt": "2026-05-22T14:30:00.000Z",
      "updatedAt": "2026-05-22T14:30:00.000Z"
    }
  ],
  "remainingAmount": 1240.0
}
```

**OCR constraints:**

- Paperless document text must not exceed 32,000 characters. Returns 400 if exceeded.
- LLM extraction is disabled if `PAPERLESS_URL` is not configured. Returns 503 `LLM_NOT_CONFIGURED`.

**Error responses:**

| HTTP Status | Error Code                     | When                                                                                                                                                                                                                                                                                                                  |
| ----------- | ------------------------------ | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 400         | `VALIDATION_ERROR`             | Missing/invalid fields, `dryRun: false` without `lines`, `lines` exceeds 200 items, empty `invoicePatch` (no properties), or `invoicePatch` field fails validation (e.g., negative `amount`, malformed date)                                                                                                          |
| 400         | `ITEMIZED_SUM_EXCEEDS_INVOICE` | When `dryRun: false`, the invoice's total itemized amount after the call (surviving junction rows plus this call's VAT-effective `line.totalAmount` values) would exceed `invoice.amount` (computed against the patched `amount` if `invoicePatch.amount` is also set in the same request)                            |
| 401         | `UNAUTHORIZED`                 | No valid session                                                                                                                                                                                                                                                                                                      |
| 404         | `NOT_FOUND`                    | Invoice ID does not exist, or Paperless document is not linked to this invoice, or (filter tag configured, `dryRun: true`) the document does not carry the filter tag                                                                                                                                                                                                                                        |
| 409         | `BUDGET_LINE_ALREADY_LINKED`   | An `assign-existing` line is referenced twice in `lines`, is linked to a different invoice, or (`append` mode) is already linked to this invoice. `details: { budgetLineId, budgetLineType, reason }`, `reason` ∈ `duplicate_in_request` \| `linked_to_other_invoice` \| `linked_to_this_invoice`. Nothing is written |
| 502         | `LLM_UNREACHABLE`              | LLM service (upstream) is unavailable                                                                                                                                                                                                                                                                                 |
| 502         | `LLM_INVALID_RESPONSE`         | LLM returned malformed or incomplete extraction result                                                                                                                                                                                                                                                                |
| 502         | `LLM_UPSTREAM_ERROR`           | LLM service error during extraction                                                                                                                                                                                                                                                                                   |
| 502         | `PAPERLESS_ERROR`              | `dryRun: true` and the configured filter tag cannot be resolved |
| 503         | `LLM_NOT_CONFIGURED`           | `PAPERLESS_URL` not configured (LLM extraction disabled)                                                                                                                                                                                                                                                              |

**Workflow example:**

1. **Preview**: `POST /api/invoices/:invoiceId/auto-itemize` with `dryRun: true` → client shows `{ lines, warnings }`
2. **Edit**: User edits `lines` (and optionally invoice metadata) on the dedicated auto-itemize page
3. **Commit**: `POST /api/invoices/:invoiceId/auto-itemize` with `dryRun: false, lines: [edited], invoicePatch: { ... }` → applies the patch and creates budget lines in one transaction

On commit (`dryRun: false`), `lines` is always required (may be an empty array if the user excluded every row). `invoicePatch` is independently optional. A commit with `lines: []` and a non-empty `invoicePatch` is valid and applies just the metadata patch; this matches the redesigned auto-itemize page's behavior when the user toggles every extracted row off but still wants to commit metadata edits.

---

#### `POST /api/invoices/auto-itemize/preview`

**Stateless** LLM extraction from a Paperless-ngx document, with **no pre-existing invoice**. This is the entry point for the Paperless-first invoice-creation flow (Story #1679, ADR-032): the user picks a document, this endpoint extracts the line items, document metadata, and the best-matching app vendor, and the client shows a review screen. **No DB writes occur** — nothing is persisted until `POST /api/invoices/auto-itemize/commit`.

Unlike `POST /api/invoices/:invoiceId/auto-itemize` (which is keyed on an existing invoice and only previews/commits against it), this endpoint takes only a document id. The server gathers the list of all app vendors (`{ id, name }`) and injects it into the LLM prompt so the LLM can choose the best-matching vendor.

**Auth required**: Yes

**Request body:**

```json
{
  "paperlessDocumentId": 42,
  "locale": "de-DE"
}
```

| Field                 | Type    | Required | Notes                                                                                                      |
| --------------------- | ------- | -------- | ---------------------------------------------------------------------------------------------------------- |
| `paperlessDocumentId` | integer | Yes      | Paperless document ID to extract from. Does **not** need to be linked to anything (no invoice exists yet). |
| `locale`              | string  | No       | Extraction locale hint (default `de-DE`).                                                                  |

**Response (200 OK):**

```json
{
  "lines": [
    {
      "description": "Concrete blocks (50 units @ €5.20)",
      "quantity": 50,
      "unit": "blocks",
      "unitPrice": 5.2,
      "totalAmount": 260.0,
      "includesVat": true,
      "category": "Materials",
      "budgetCategoryId": "cat-materials",
      "confidence": 0.9
    }
  ],
  "suggestedVendorId": "vendor-123",
  "extractedInvoiceNumber": "INV-2026-042",
  "extractedInvoiceDate": "2026-05-12",
  "extractedDueDate": "2026-06-11",
  "extractedNotes": "Bathroom tile installation, May 2026",
  "extractedVendorName": "Neue Firma GmbH"
}
```

| Field                    | Type              | Notes                                                                                                                                                                                                                                                                                                                                                                                                                                                                                               |
| ------------------------ | ----------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `lines`                  | `ExtractedLine[]` | Same shape as the invoice-keyed dry-run. Category names mapped to `budgetCategoryId` server-side.                                                                                                                                                                                                                                                                                                                                                                                                   |
| `suggestedVendorId`      | `string \| null`  | The app vendor id the LLM matched. `null` when the LLM returned no match or a name that does not **exactly** (case-insensitively) match a known app vendor. The client pre-fills this in the review screen; vendor remains a required, user-overridable field.                                                                                                                                                                                                                                      |
| `extractedInvoiceNumber` | string            | Optional, present only when extracted.                                                                                                                                                                                                                                                                                                                                                                                                                                                              |
| `extractedInvoiceDate`   | string            | Optional ISO `YYYY-MM-DD`, present only when extracted.                                                                                                                                                                                                                                                                                                                                                                                                                                             |
| `extractedDueDate`       | string            | Optional ISO `YYYY-MM-DD`, present only when extracted.                                                                                                                                                                                                                                                                                                                                                                                                                                             |
| `extractedNotes`         | string            | Optional one-sentence summary, present only when extracted.                                                                                                                                                                                                                                                                                                                                                                                                                                         |
| `extractedVendorName`    | string            | Optional. Issuer name as printed on the document (`vendorName`); when the LLM returns no raw issuer name it falls back to the matched existing vendor name (`chosenVendorName`). Trimmed and always at most 200 characters; present only when non-blank after trimming (blank → absent). Independent of `suggestedVendorId` (typically present when it is `null`, i.e. the issuer is not yet an app vendor). The client uses it to prefill inline vendor creation (#2148). Never resolved to an id. |

**Notes:**

- No `warnings` array: there is no invoice total to compare against yet. The review UI computes the extracted-line total locally.
- **Vendor matching is server-side and deterministic.** The LLM is given the canonical app-vendor list and instructed to return a verbatim vendor name (`chosenVendorName`) or `null`. The server resolves that name to an id by exact, case-insensitive match. The LLM never returns an id directly and cannot fabricate one. On ambiguity or no match, `suggestedVendorId` is `null` and the user must pick (AC22). Separately, the LLM returns the raw issuer name as printed (`vendorName`), extracted regardless of the vendor list; it is surfaced as `extractedVendorName` (trimmed, always at most 200 characters) and is **never** resolved to an id — only `chosenVendorName` is. When the LLM returns no `vendorName`, `extractedVendorName` falls back to `chosenVendorName` (the matched existing vendor name), so the field can echo a name that also produced a `suggestedVendorId`. Both top-level keys (and the line-level `category`) are listed in the strict structured-output schema used by the Anthropic profile, so they are returned on every provider (#2148).
- Same 32,000-char OCR cap as the invoice-keyed flow.

**Error responses:**

| HTTP Status | Error Code                 | When                                                      |
| ----------- | -------------------------- | --------------------------------------------------------- |
| 400         | `VALIDATION_ERROR`         | Missing/invalid `paperlessDocumentId`, OCR text too large |
| 401         | `UNAUTHORIZED`             | No valid session                                          |
| 404         | `NOT_FOUND`                | Paperless document ID does not exist, or (filter tag configured) it does not carry the filter tag |
| 502         | `LLM_UNREACHABLE`          | LLM service unavailable                                   |
| 502         | `LLM_INVALID_RESPONSE`     | LLM returned malformed extraction result                  |
| 502         | `LLM_UPSTREAM_ERROR`       | LLM service error                                         |
| 502         | `PAPERLESS_UNREACHABLE`    | Cannot fetch the document from Paperless-ngx              |
| 502         | `PAPERLESS_ERROR`          | The configured filter tag cannot be resolved              |
| 503         | `LLM_NOT_CONFIGURED`       | LLM gateway not configured (`llmEnabled` is false)        |
| 503         | `PAPERLESS_NOT_CONFIGURED` | Paperless-ngx integration not configured                  |

---

#### `POST /api/invoices/auto-itemize/commit`

**Create-on-confirm**: atomically create a new invoice, link the selected Paperless document to it, and itemize the reviewed lines — all in **one transaction** (Story #1679, ADR-032). This is the commit counterpart to `POST /api/invoices/auto-itemize/preview`. There is no draft invoice before this call (AC23); abandoning the review persists nothing (AC25).

**Auth required**: Yes

**Request body:**

```json
{
  "paperlessDocumentId": 42,
  "vendorId": "vendor-123",
  "invoice": {
    "amount": 1250.5,
    "date": "2026-05-12",
    "dueDate": "2026-06-11",
    "invoiceNumber": "INV-2026-042",
    "notes": "Bathroom tile installation, May 2026",
    "status": "pending"
  },
  "lines": [
    {
      "description": "Concrete blocks (50 units @ €5.20)",
      "quantity": 50,
      "unit": "blocks",
      "unitPrice": 5.2,
      "totalAmount": 260.0,
      "includesVat": true,
      "confidence": 0.9,
      "assignmentMode": "create-new",
      "budgetCategoryId": "cat-materials",
      "budgetSourceId": null
    }
  ]
}
```

| Field                 | Type                   | Required | Notes                                                                                                                                                                                                                               |
| --------------------- | ---------------------- | -------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `paperlessDocumentId` | integer                | Yes      | The Paperless document to link to the new invoice.                                                                                                                                                                                  |
| `vendorId`            | string                 | Yes      | Reviewed/overridden vendor. **Required** — the invoice cannot be created without one (AC21). Returns 404 if the vendor does not exist.                                                                                              |
| `invoice`             | `CreateInvoiceRequest` | Yes      | Reviewed invoice metadata (same shape/validation as `POST /api/vendors/:vendorId/invoices`). `amount` > 0, `date`/`dueDate` ISO 8601 calendar dates (impossible dates such as `2026-02-31` rejected), `dueDate` ≥ `date`.           |
| `lines`               | `ExtractedLine[]`      | Yes      | Reviewed line items to itemize. May be empty (creates an un-itemized invoice + document link). Max 200 items. Same per-line assignment semantics as the invoice-keyed commit (each budget line at most once; see Assignment modes). |

**Response (201 Created):**

```json
{
  "invoice": {
    "id": "inv-new-1",
    "vendorId": "vendor-123",
    "vendorName": "Builder Co",
    "invoiceNumber": "INV-2026-042",
    "amount": 1250.5,
    "date": "2026-05-12",
    "dueDate": "2026-06-11",
    "status": "pending",
    "notes": "Bathroom tile installation, May 2026",
    "createdAt": "2026-06-15T10:00:00.000Z",
    "updatedAt": "2026-06-15T10:00:00.000Z"
  },
  "budgetLines": [
    {
      "id": "ibl-1",
      "invoiceId": "inv-new-1",
      "workItemBudgetId": "wib-1",
      "householdItemBudgetId": null,
      "itemizedAmount": 260.0,
      "budgetLineDescription": "Concrete blocks (50 units @ €5.20)",
      "plannedAmount": 260.0,
      "confidence": "invoice",
      "categoryId": "cat-materials",
      "categoryName": "Materials",
      "categoryColor": "#cc8800",
      "parentItemId": null,
      "parentItemTitle": null,
      "parentItemType": "unassigned",
      "parentItemArea": null,
      "createdAt": "2026-06-15T10:00:00.000Z",
      "updatedAt": "2026-06-15T10:00:00.000Z"
    }
  ],
  "remainingAmount": 990.5
}
```

| Field             | Type                                | Notes                                                             |
| ----------------- | ----------------------------------- | ----------------------------------------------------------------- |
| `invoice`         | `Invoice`                           | The newly created invoice.                                        |
| `budgetLines`     | `InvoiceBudgetLineDetailResponse[]` | The itemized budget lines (same shape as `GET .../budget-lines`). |
| `remainingAmount` | number                              | `invoice.amount − Σ itemizedAmount`.                              |

**Transactional semantics (atomicity — AC24/AC26):**

All four steps run inside a single SQLite transaction:

1. Validate `vendorId` exists.
2. Insert the invoice.
3. Insert the `document_links` row (`entity_type='invoice'`, `entity_id=<new invoice id>`, `paperless_document_id`).
4. Itemize `lines` into `invoice_budget_lines` / `work_item_budgets` and validate Σ itemized ≤ `invoice.amount`.

If **any** step throws (validation, `ITEMIZED_SUM_EXCEEDS_INVOICE`, transient DB error), the whole transaction rolls back: **no** invoice, document link, or budget line is persisted. The client surfaces the error and the user can retry. The endpoint is **not idempotent** — each successful call creates a new invoice; the client disables the confirm button while the request is in flight to prevent double-submit.

**Error responses:**

| HTTP Status | Error Code                     | When                                                                                                                                                                                                                                                                      |
| ----------- | ------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 400         | `VALIDATION_ERROR`             | Missing/invalid fields (`amount` ≤ 0, malformed or impossible date such as `2026-02-31`, `dueDate` < `date`), `lines` > 200                                                                                                                                               |
| 400         | `ITEMIZED_SUM_EXCEEDS_INVOICE` | Σ VAT-effective `line.totalAmount` exceeds `invoice.amount`                                                                                                                                                                                                               |
| 401         | `UNAUTHORIZED`                 | No valid session                                                                                                                                                                                                                                                          |
| 404         | `NOT_FOUND`                    | `vendorId`, a referenced budget line, or budget source does not exist                                                                                                                                                                                                     |
| 409         | `BUDGET_LINE_ALREADY_LINKED`   | An `assign-existing` line is referenced twice in `lines` (`reason: 'duplicate_in_request'`) or is linked to another invoice (`reason: 'linked_to_other_invoice'`). `details: { budgetLineId, budgetLineType, reason }`. Nothing is written (no invoice, no document link) |

**Workflow example (Paperless-first):**

1. **Pick**: User opens the picker (`GET /api/paperless/documents` + `GET /api/paperless/correspondents`) and selects a document.
2. **Preview**: `POST /api/invoices/auto-itemize/preview` with `{ paperlessDocumentId }` → client shows the review screen pre-filled with `lines`, metadata, and `suggestedVendorId`.
3. **Review**: User edits lines, metadata, and vendor (vendor required).
4. **Commit**: `POST /api/invoices/auto-itemize/commit` with `{ paperlessDocumentId, vendorId, invoice, lines }` → invoice + document link + itemization created atomically; client navigates to the new invoice.

Abandoning at step 3 persists nothing.

---

#### `POST /api/invoices/auto-itemize/merge-lines`

**Stateless** LLM summarization that consolidates the descriptions of 2+ selected extracted line items into a single unified line (Story #1797, EPIC-19). The LLM only summarizes text — it synthesizes one combined `description` and picks a `category` from the provided candidates. **No DB writes occur**; the only database access is a read of `budget_categories` to map the chosen category name to its id.

This endpoint is **client-orchestrated**: all numeric fields (`totalAmount`, `quantity`, `unitPrice`, etc.) are aggregated in the browser and are **never sent to or returned by** this endpoint. As the shared type notes: _"the LLM only summarizes text (description + category); all numeric fields are aggregated client-side in code and never sent here."_

**Auth required**: Yes

**Request body:**

```json
{
  "descriptions": [
    "Concrete blocks (50 units @ €5.20)",
    "Mortar mix, 12 bags",
    "Delivery surcharge — bulk masonry"
  ],
  "documentSummary": "Masonry materials delivery, May 2026",
  "availableCategories": ["Materials", "Labor", "Delivery"]
}
```

| Field                 | Type             | Required | Notes                                                                                                                                            |
| --------------------- | ---------------- | -------- | ------------------------------------------------------------------------------------------------------------------------------------------------ |
| `descriptions`        | `string[]`       | Yes      | Descriptions of the selected source lines. Min 2, max 200 items; each 1–1000 chars. No numeric values are included.                              |
| `documentSummary`     | `string \| null` | No       | Overall quote/document summary for context. Max 1000 chars.                                                                                      |
| `availableCategories` | `string[]`       | Yes      | Distinct category names present in the extraction (or project categories as fallback) for the LLM to choose from. Max 50 items; each 1–30 chars. |

**Response (200 OK):**

```json
{
  "description": "Masonry materials and bulk delivery (blocks, mortar, surcharge)",
  "category": "Materials",
  "budgetCategoryId": "cat-materials"
}
```

| Field              | Type             | Notes                                                                                                                                         |
| ------------------ | ---------------- | --------------------------------------------------------------------------------------------------------------------------------------------- |
| `description`      | string           | LLM-synthesized unified description for the merged line.                                                                                      |
| `category`         | `string \| null` | Raw category name chosen by the LLM, verbatim from `availableCategories`, or `null` when the LLM chose none.                                  |
| `budgetCategoryId` | `string \| null` | Server-mapped budget category id (via `mapCategoryNameToId`), or `null` if `category` is `null` or no known category matches the chosen name. |

**Error responses:**

| HTTP Status | Error Code             | When                                                                                                                            |
| ----------- | ---------------------- | ------------------------------------------------------------------------------------------------------------------------------- |
| 400         | `VALIDATION_ERROR`     | Missing/invalid fields (`descriptions` < 2 or > 200 items, a description out of 1–1000 chars, `availableCategories` > 50 items) |
| 401         | `UNAUTHORIZED`         | No valid session                                                                                                                |
| 502         | `LLM_UNREACHABLE`      | LLM service unavailable                                                                                                         |
| 502         | `LLM_INVALID_RESPONSE` | LLM returned a malformed summarization result                                                                                   |
| 502         | `LLM_UPSTREAM_ERROR`   | LLM service error                                                                                                               |
| 503         | `LLM_NOT_CONFIGURED`   | LLM gateway not configured (`llmEnabled` is false)                                                                              |

---

#### `POST /api/budget-lines/:id/assign`

Assigns an unassigned (orphan) budget line to a work item or household item. Only works if the budget line is currently unassigned (`work_item_id IS NULL`). After assignment, the line is permanently linked and cannot be reassigned.

**Auth required**: Yes

**Path parameters:**

| Parameter | Type   | Description      |
| --------- | ------ | ---------------- |
| `id`      | string | Budget line UUID |

**Request body:**

```typescript
interface BudgetLineAssignRequest {
  targetType: 'work_item' | 'household_item';
  targetId: string;
  budgetCategoryId?: string | null;
}
```

- `targetType`: Type of parent entity to assign to
- `targetId`: UUID of the target work item or household item
- `budgetCategoryId`: Optional; if provided, updates the budget line's category to this value after assignment

**Response** (200 OK):

Returns the canonical `InvoiceBudgetLineDetailResponse` (see the `GET /api/invoices/:invoiceId/budget-lines` section above for the full shape).

After successful assignment:

- `parentItemType` will be the assigned type (`'work_item'` or `'household_item'`, not `'unassigned'`)
- `parentItemId` and `parentItemTitle` will be populated

**Error responses:**

| HTTP Status | Error Code                     | When                                                             |
| ----------- | ------------------------------ | ---------------------------------------------------------------- |
| 400         | `VALIDATION_ERROR`             | Invalid request body or missing required fields                  |
| 401         | `UNAUTHORIZED`                 | No valid session                                                 |
| 404         | `NOT_FOUND`                    | Budget line ID or target item ID does not exist                  |
| 409         | `BUDGET_LINE_ALREADY_ASSIGNED` | Budget line is already assigned to a work item or household item |

---

### Budget Line Response Shape Changes (EPIC-15)

The existing budget line response shapes for both work item and household item budget lines are updated to include linked invoice information.

**New fields added to the budget line response:**

```typescript
interface BudgetLineInvoiceLink {
  invoiceBudgetLineId: string; // invoice_budget_lines.id
  invoiceId: string;
  invoiceNumber: string | null;
  invoiceDate: string;
  invoiceStatus: InvoiceStatus;
  itemizedAmount: number;
  vendorId: string | null; // Denormalized from invoice's vendor (for the work-item view's vendor display)
  vendorName: string | null;
}

// Added to the existing budget line response shape:
interface WorkItemBudgetLineResponse {
  // ... existing fields ...
  actualCost: number; // NOW: SUM(itemized_amount) from invoice_budget_lines (all statuses, incl. quotations)
  actualCostPaid: number; // SUM(itemized_amount) where invoice status IN ('paid','claimed') — excludes quotations
  invoiceCount: number; // COUNT of distinct invoices linked via invoice_budget_lines
  invoiceLink: BudgetLineInvoiceLink | null; // The linked invoice (null if unlinked)
}
```

**Notes:**

- `invoiceLink` is `null` when the budget line is not linked to any invoice.
- Since each budget line can be linked to at most one invoice (exclusive linking), `invoiceLink` is a single object (not an array).
- `actualCost` and `actualCostPaid` are now computed from `invoice_budget_lines.itemized_amount` instead of the full `invoices.amount`. This is a behavioral change: previously the full invoice amount was attributed to the linked budget line. Now only the itemized portion is attributed.
- `invoiceCount` remains the count of distinct linked invoices (always 0 or 1 under the exclusive linking constraint, but kept as a count for forward compatibility).
- `vendorId` / `vendorName` are denormalized onto the link so the work-item view can render the vendor without a separate `GET /api/invoices/:id`. Added in EPIC-15 follow-up (bug #1441). May be null only when the underlying vendor row has no name.

#### Quotation handling for `actualCost`

`actualCost` includes quotation-status invoices. This means for a budget line linked to a single quotation, `actualCost` is the quoted itemized amount (a point estimate). Consumers that wish to express the quotation's ±5% uncertainty should multiply by `CONFIDENCE_MARGINS.quote` (0.05) when `invoiceLink.invoiceStatus === 'quotation'`:

```
quotedMin = actualCost * (1 - 0.05) = actualCost * 0.95
quotedMax = actualCost * (1 + 0.05) = actualCost * 1.05
```

The "money actually out the door" metric is `actualCostPaid`, which always excludes quotations (a quotation can never be in `paid`/`claimed` status). The subsidy-payback invariant — that only paid invoices count toward payback — is preserved by `actualCostPaid`'s exclusion logic.

### actualCost Computation Changes (EPIC-15)

**Previous behavior (1:1 model):**

```sql
SELECT COALESCE(SUM(amount), 0) AS actualCost
FROM invoices WHERE work_item_budget_id = ?
```

**New behavior (junction table model):**

```sql
SELECT COALESCE(SUM(ibl.itemized_amount), 0) AS actualCost
FROM invoice_budget_lines ibl
JOIN invoices i ON ibl.invoice_id = i.id
WHERE ibl.work_item_budget_id = ?
```

For paid/claimed filtering:

```sql
SELECT COALESCE(SUM(ibl.itemized_amount), 0) AS actualCostPaid
FROM invoice_budget_lines ibl
JOIN invoices i ON ibl.invoice_id = i.id
WHERE ibl.work_item_budget_id = ?
AND i.status IN ('paid', 'claimed')
```

The same pattern applies to `household_item_budget_id`.

### Budget Overview Changes (EPIC-15)

The `GET /api/budget/overview` and `GET /api/budget/breakdown` endpoints update their aggregation to use `invoice_budget_lines`:

- **`actualCost` per category**: `SUM(ibl.itemized_amount)` where the linked budget line's `budget_category_id` matches, joined with invoices.
- **`actualCostPaid`**: Same, but filtered to invoices with status `'paid'` or `'claimed'`.
- **`projectedMin`/`projectedMax` (blended)**: For budget lines with an `invoice_budget_lines` row, the `itemized_amount` is used as actual cost. For lines without, the confidence-adjusted planned amount is used.
- **Subsidy calculations**: When a budget line is linked to an invoice, the `itemized_amount` is used as the cost basis for subsidy reduction calculation (not the `plannedAmount`). When unlinked, `plannedAmount` is still used.

The response shapes do not change -- only the underlying aggregation queries are updated.

### Subsidy Recalculation (EPIC-15)

> **Superseded by ADR-039 (#2228).** Grants are now computed by the money engine: only `approved` / `received` grants count, a percentage grant is capped at `maximum_amount` of eligible cost and spread pro rata, and legacy fixed grants are shown unchanged: the per-line `min(reductionValue share, costBasis)` cap below is **kept** (per linked item `reductionValue` is split equally over its eligible lines, each part capped at the line's cost), `maximum_amount` caps the sum, and an item with no eligible line pays 0. See [EPIC-21 contract 2](#2-money-service-fields--implemented-2228-story-31-). The text below is the EPIC-15 history.

The subsidy calculation engine is updated to use itemized amounts as the cost basis when available:

- **Budget line linked to invoice**: cost basis = `itemized_amount` from `invoice_budget_lines`
- **Budget line NOT linked to invoice**: cost basis = `plannedAmount` from the budget line (unchanged)
- **Percentage subsidy**: reduction = `reductionValue * costBasis / 100`
- **Fixed subsidy**: reduction = `min(reductionValue, costBasis)` (capped at cost basis)
- Subsidy matching is still based on `budgetCategoryId` -- only subsidies whose applicable categories include the budget line's category are applied.

---

## EPIC-13: Construction Diary (Bautagebuch)

The construction diary provides a timeline of manual entries and automatic system events. See [ADR-020](ADR-020-Construction-Diary-Architecture) for architectural rationale.

### Diary Entry Response Shapes

```typescript
interface DiaryEntrySummary {
  id: string;
  entryType: DiaryEntryType;
  /**
   * Lifecycle status. `'saved'` for finalized entries (the default for all
   * pre-existing rows); `'draft'` for in-progress entries created by the
   * auto-draft flow. See ADR-022.
   */
  status: 'draft' | 'saved';
  entryDate: string; // ISO 8601 date (YYYY-MM-DD)
  title: string | null;
  body: string;
  metadata: DiaryEntryMetadata | null;
  isAutomatic: boolean;
  /**
   * True when `metadata.signatures` is non-empty (daily_log, site_visit, issue).
   * Display-only: it does not mean the entry is locked. Edit permission uses
   * `isDiaryEntrySignatureLocked` from `@cornerstone/shared`, which is true only
   * when `isSigned` and `status !== 'draft'` (#2124).
   */
  isSigned: boolean;
  sourceEntityType: DiarySourceEntityType | null; // 'work_item' | 'invoice' | 'milestone' | 'budget_source' | 'subsidy_program' (DIARY_SOURCE_ENTITY_TYPES)
  sourceEntityId: string | null;
  sourceEntityArea: AreaSummary | null; // non-null only when sourceEntityType === 'work_item'
  sourceEntityTitle: string | null;
  photoCount: number; // all photos of the entry (thumbnails holds at most 5 of them)
  /**
   * #2225: the first DIARY_LIST_THUMBNAIL_LIMIT (5) photos in photo order
   * (sort_order ASC, created_at ASC, id ASC). Always sent ([] without photos, also on automatic rows);
   * optional in `shared/` only so older client fixtures compile. "+n" = photoCount - thumbnails.length.
   */
  thumbnails?: DiaryPhotoThumbnail[];
  /**
   * #2225: the distinct areas tagged on the entry's photos, each with its ancestors, sorted by path
   * (ancestor names then the name, joined with ' › ', compared case-insensitively with localeCompare,
   * sensitivity 'base'). Area ids no longer in the area table are skipped. Always sent ([] when none).
   */
  photoAreas?: AreaSummary[];
  createdBy: { id: string; displayName: string } | null;
  createdAt: string;
  updatedAt: string;
  /**
   * Automatic rows only (#2223, ADR-040 §6 R2): set when exact repeats were collapsed into this
   * row (the newest of the run). Absent on manual rows and on rows that stand alone.
   */
  repeat?: { count: number; firstAt: string; lastAt: string };
  /** Only with `showHidden=true`: display rule R1 would hide this row (#2223). */
  hidden?: boolean;
  /**
   * #2223: true/false for `work_item`, `invoice`, `milestone` and `subsidy_program` subjects (false =
   * deleted); absent for other subjects. `sourceEntityTitle` also resolves `subsidy_program` (grant name).
   */
  sourceEntityExists?: boolean;
  /**
   * `GET /api/history` only (#2224): set on a collapsed bank-report submission row
   * (`SystemEventBatchSummary`, see EPIC-21 contract 17). Never set by the diary endpoints.
   */
  batch?: SystemEventBatchSummary;
}

// thumbnails and photoAreas (#2225) come from one photos query per page (the list, GET /api/history)
// or per entry (GET /:id, PATCH /:id, PATCH /:id/promote). POST returns [] for both (a new entry has
// no photos yet).

// DiaryEntryDetail is identical to DiaryEntrySummary (reserved for future expansion)
type DiaryEntryDetail = DiaryEntrySummary;

/** #2225: one photo thumbnail of a diary entry. `DIARY_LIST_THUMBNAIL_LIMIT = 5` (`@cornerstone/shared`). */
interface DiaryPhotoThumbnail {
  id: string;
  /** Same value as `Photo.thumbnailUrl`: `/api/photos/:id/thumbnail?v=<annotatedAt ?? updatedAt>` (URI-encoded). */
  thumbnailUrl: string;
}

type DiaryEntryType =
  | 'daily_log'
  | 'site_visit'
  | 'delivery'
  | 'issue'
  | 'general_note'
  | 'work_item_status'
  | 'invoice_status'
  | 'milestone_delay'
  | 'budget_breach'
  | 'auto_reschedule'
  | 'subsidy_status'
  | 'invoice_created';
```

### Diary Metadata Validation

`POST`, `PATCH` and `PATCH /promote` validate `metadata` per entry type, for drafts and saved entries alike. Every failure returns `400 INVALID_METADATA`. The per-type shapes are documented on the Schema page (`diary_entries.metadata` JSON shapes).

**Work times** (`workStart` / `workEnd` on `daily_log` and, from #2220, `site_visit`): each an `HH:mm` string or `null`; when both are set, `workEnd` must be strictly after `workStart`. Messages name the type (`site_visit workEnd must be strictly after workStart`).

**Type change** (#2220): when a draft's `entryType` changes, metadata keys the new type does not know are dropped before validation (key lists in [contract 5](#5-diary-entry-rules--implemented-2220-story-21-)).

**Signatures** (`metadata.signatures` on `daily_log`, `site_visit` and `issue`) — `DiarySignatureEntry[] | null`, each `{ signerName, signerType, signatureDataUrl, signedAt? }`:

| Rule               | Constraint                                                                                                                                                                                                                                                |
| ------------------ | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Array length       | At most 10 signatures per entry                                                                                                                                                                                                                           |
| Element            | Must be an object (`null` and other non-objects are rejected)                                                                                                                                                                                             |
| `signerName`       | Non-empty after trimming, at most 300 characters after trimming (a 200-character vendor name is composed as `vendor (signatory)`); stored trimmed                                                                                                         |
| `signerType`       | `self` or `vendor`                                                                                                                                                                                                                                        |
| `signatureDataUrl` | Base64 data URL of type `data:image/png`, `data:image/jpeg` or `data:image/webp`; at most 512 KB                                                                                                                                                          |
| `signedAt`         | Optional; when present, a strict ISO-8601 timestamp `YYYY-MM-DDTHH:mm[:ss[.fff]](Z\|±HH:MM)` (e.g. `2026-03-14T10:00:00.000Z`) whose calendar day exists (leap years honoured), with hour 00–23, minute and second 00–59, and an offset of at most ±23:59 |

The limits are exported from `@cornerstone/shared` (`shared/src/lib/diarySignatures.ts`). The server stores `signerName` trimmed, so responses echo the trimmed value.

**Request-body cap:** the JSON request body of these three endpoints is capped at 1 MiB (Fastify's default `bodyLimit`, 1,048,576 bytes). A larger body is rejected before validation with `413 PAYLOAD_TOO_LARGE` (`FST_ERR_CTP_BODY_TOO_LARGE`, mapped by the error handler). Ten signatures at the 512 KB per-signature cap exceed this, so in practice the body cap binds first.

Clients must never send an unfinished signature placeholder (#2088). Signatures lock the entry only once it is saved (#2124) — see `PATCH /api/diary-entries/:id`.

### Diary Endpoints

#### `GET /api/diary-entries`

List diary entries with pagination, filtering, and search. Results ordered by `entry_date` DESC, `created_at` DESC, `id` DESC (the `id` tie-break is from #2223, so paging is total).

**Auth required**: Yes

**Query parameters:**

| Parameter   | Type    | Default | Description                                                                                                                 |
| ----------- | ------- | ------- | --------------------------------------------------------------------------------------------------------------------------- |
| `page`      | integer | `1`     | Page number (1-indexed)                                                                                                     |
| `pageSize`  | integer | `50`    | Items per page (max 100)                                                                                                    |
| `type`      | string  | (all)   | Comma-separated entry types to include                                                                                      |
| `dateFrom`  | string  | (none)  | ISO date — include entries on or after this date                                                                            |
| `dateTo`    | string  | (none)  | ISO date — include entries on or before this date                                                                           |
| `automatic` | boolean | (all)   | `true` = only automatic, `false` = only manual                                                                              |
| `showHidden` | boolean | `false` | #2223: also return the system events display rule R1 hides (delay notes logged after the milestone was reached), each with `hidden: true`. Any signed-in user. R2 (collapse) still applies |
| `status`    | string  | (all)   | `draft` or `saved`. When omitted, both are returned (timeline default — drafts appear with `status: 'draft'`). See ADR-022. |
| `q`         | string  | (none)  | Full-text search on title and body (case-insensitive). System events written from #2223 have no text (`title` NULL, `body` `''`), so `q` matches only manual entries and legacy event rows (accepted by the PO on #2223) |
| `areaId`    | string  | (none)  | #2225: entries with at least one photo (`photos.entity_type = 'diary_entry'`) tagged with this area **or one of its descendants**. 1–64 characters. An unknown id matches nothing (empty list, 200; no 404) |
| `vendorId`  | string  | (none)  | #2225: daily logs whose `metadata.vendorId` is this company, **or** deliveries whose free-text `metadata.vendor` equals the company's name after `fold()` (the contract 6 fold, on both sides; the company rule of contract 12). Every `json_extract` is guarded by `json_valid`. 1–64 characters. An id that is not in `vendors` (e.g. a deleted company) is never a 404: the delivery rule is skipped (there is no name to compare), but the daily-log rule still applies, so daily logs whose `metadata.vendorId` still holds that id are returned; with none, the list is empty (200). The Site diary page URL calls it `companyId` |

**System events (#2223, ADR-040 §6):** automatic rows in the result pass the display rules. R1 hides
`milestone_delay` rows created after their milestone's `completed_at` (`julianday` comparison; a
date-only `completed_at` is the start of that day) unless `showHidden=true`. R2 returns a run of exact
repeats as its newest row with `repeat`; the subject key adds `metadata.depositId` and the R1 flag, and
subject-less automatic rows group by `entry_type`. `pagination` counts the rows after R1/R2, and
`hiddenCount` (always present) counts the R1 rows after collapse that match the filters. Manual rows are
never affected. The rules come from
`server/src/services/systemEventDisplay.ts`, which `GET /api/history` (contract 17) reuses
(there with batch collapse on top; `batch` below is History-only).

**Unknown or empty parameters:** unknown query keys are stripped by the AJV config (`removeAdditional: true`) and ignored (200), never rejected. An empty `areaId=` or `vendorId=` fails `minLength` and returns `400 VALIDATION_ERROR`. `areaId` and `vendorId` combine with every other filter (AND); the display rules R1/R2 and paging apply after them.

**Default-status guidance:** with no `status` filter the endpoint returns drafts and saved entries (ADR-022). Since #2225 the Site diary list does **not** rely on that default: its feed requests `status=saved`, and drafts are fetched separately for the "Unfinished" row (`status=draft&pageSize=3`; `pagination.totalItems` is the count) or listed alone under the page's `?status=draft`. Any caller that surfaces diary entries **outside** the timeline (dashboard "Recent diary" tile, future PDF export, any reporting query) MUST pass `status=saved` explicitly. See ADR-022 for the full read-path checklist.

**Response** (200 OK):

```json
{
  "items": [
    {
      "id": "550e8400-e29b-41d4-a716-446655440000",
      "entryType": "daily_log",
      "status": "saved",
      "entryDate": "2026-03-15",
      "title": "Foundation work day 3",
      "body": "Concrete pour completed for south wall...",
      "metadata": {
        "weather": "sunny",
        "temperatureCelsius": 18,
        "workersOnSite": 5,
        "signatures": [
          {
            "signerName": "Alex Example",
            "signerType": "self",
            "signatureDataUrl": "data:image/png;base64,iVBORw0KGgo...",
            "signedAt": "2026-03-15T17:25:00.000Z"
          }
        ]
      },
      "isAutomatic": false,
      "isSigned": true,
      "sourceEntityType": null,
      "sourceEntityId": null,
      "sourceEntityArea": null,
      "sourceEntityTitle": null,
      "photoCount": 7,
      "thumbnails": [
        { "id": "ph-0001", "thumbnailUrl": "/api/photos/ph-0001/thumbnail?v=2026-03-15T16%3A02%3A11.000Z" },
        { "id": "ph-0002", "thumbnailUrl": "/api/photos/ph-0002/thumbnail?v=2026-03-15T16%3A02%3A40.000Z" },
        { "id": "ph-0003", "thumbnailUrl": "/api/photos/ph-0003/thumbnail?v=2026-03-15T16%3A03%3A05.000Z" },
        { "id": "ph-0004", "thumbnailUrl": "/api/photos/ph-0004/thumbnail?v=2026-03-15T16%3A03%3A30.000Z" },
        { "id": "ph-0005", "thumbnailUrl": "/api/photos/ph-0005/thumbnail?v=2026-03-15T16%3A04%3A12.000Z" }
      ],
      "photoAreas": [
        {
          "id": "area-south-wall",
          "name": "South wall",
          "color": null,
          "ancestors": [{ "id": "area-ground", "name": "Ground floor", "color": "#4a7bd0" }]
        }
      ],
      "createdBy": { "id": "user-1", "displayName": "Alex Example" },
      "createdAt": "2026-03-15T17:30:00.000Z",
      "updatedAt": "2026-03-15T17:30:00.000Z"
    }
  ],
  "pagination": {
    "page": 1,
    "pageSize": 50,
    "totalItems": 42,
    "totalPages": 1
  },
  "hiddenCount": 0
}
```

---

#### `POST /api/diary-entries`

Create a new manual diary entry, either as a fully-validated saved entry or as a relaxed-validation draft. Only manual entry types are accepted. See ADR-022 for the draft model.

**Auth required**: Yes

**Request body (saved entry):**

```json
{
  "entryType": "daily_log",
  "entryDate": "2026-03-15",
  "title": "Foundation work day 3",
  "body": "Concrete pour completed for south wall...",
  "metadata": {
    "weather": "sunny",
    "temperatureCelsius": 18,
    "workersOnSite": 5
  }
}
```

**Request body (draft):**

```json
{
  "entryType": "daily_log",
  "status": "draft"
}
```

| Field       | Type   | Required                | Description                                                                                                                                    |
| ----------- | ------ | ----------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------- |
| `entryType` | string | Yes                     | Must be a manual type: `daily_log`, `site_visit`, `delivery`, `issue`, `general_note`. Changeable while the entry is a draft (`PATCH`, #2220). |
| `status`    | string | No (default: `'saved'`) | `'draft'` for an in-progress entry with relaxed validation. `'saved'` (or omitted) for full validation.                                        |
| `entryDate` | string | Yes when `status=saved` | ISO 8601 date (YYYY-MM-DD), a real calendar date wherever supplied (drafts too, #2220). Optional for drafts; the server defaults to today. |
| `title`     | string | No                      | Optional short title, stored trimmed; blank is stored as `null`.                                                                               |
| `body`      | string | No                      | Free-text content, stored trimmed; omitted is `''`. A saved entry needs a title, text or a photo; a new entry has no photos, so title or text (#2220). |
| `metadata`  | object | No                      | Type-specific structured fields. Shape validation (enum values, types) is always enforced; required-field presence is not enforced for drafts. |

**Response** (201 Created): `DiaryEntryDetail` — note that `status` echoes back as `'draft'` or `'saved'`. `createdBy` is always the signed-in user; a `createdBy` in the request is stripped.

**Error responses:**

| Status | Code                 | When                                                                                  |
| ------ | -------------------- | ------------------------------------------------------------------------------------- |
| 400    | `VALIDATION_ERROR`   | Missing required fields (saved only), invalid field values, or invalid `status`       |
| 400    | `VALIDATION_ERROR`   | Saved entry with no non-blank title and no non-blank body; `details.fields = ["title", "body", "photos"]` (#2220) |
| 400    | `VALIDATION_ERROR`   | `entryDate` not a real calendar date `YYYY-MM-DD`; `details.field = "entryDate"` (#2220) |
| 400    | `INVALID_METADATA`   | Metadata shape does not match schema for the entry type (applies to drafts and saved) |
| 400    | `INVALID_ENTRY_TYPE` | Entry type is an automatic type (not manual)                                          |
| 413    | `PAYLOAD_TOO_LARGE`  | Request body exceeds 1 MiB (see Diary Metadata Validation)                            |

---

#### `GET /api/diary-entries/lookup`

Finds manual entries that already use a date and title (#2220, [contract 5](#5-diary-entry-rules--implemented-2220-story-21-)). The capture screen calls it once date and title are set and offers "Add to that entry instead". Registered before `/:id`.

**Auth required**: Yes (any signed-in user; drafts of every household member are included, as in the timeline, ADR-022 §5)

**Query parameters:**

| Parameter   | Type   | Required | Description |
| ----------- | ------ | -------- | ----------- |
| `entryDate` | string | Yes      | A real calendar date `YYYY-MM-DD` |
| `title`     | string | Yes      | At most 1000 characters; must not be blank after trimming or fold to an empty string |
| `excludeId` | string | No       | An entry id left out of the result (the capture screen's own draft) |

**Matching:** manual entries only (`is_automatic = 0`), drafts and saved, with `entry_date` equal to `entryDate` and a non-null title whose `fold(trim(title))` equals the fold of the trimmed `title` parameter. `fold` is the contract 6 fold (case, accents, `ß`/`ss` and the German letter pairs `ae`/`oe`/`ue` ignored); the comparison is equality, never substring, with bound parameters. Ordered `created_at DESC, id DESC`, at most 5.

**Response** (200 OK): `DiaryEntryLookupResponse` (`shared/src/types/diary.ts`); an empty list when nothing matches.

```json
{
  "matches": [
    { "id": "de-7f3a", "entryType": "daily_log", "title": "Formwork check", "status": "draft", "photoCount": 2 }
  ]
}
```

**Error responses:**

| Status | Code               | When |
| ------ | ------------------ | ---- |
| 400    | `VALIDATION_ERROR` | `entryDate` missing or not a real calendar date (`details.field = "entryDate"`) |
| 400    | `VALIDATION_ERROR` | `title` missing, blank after trimming, folding to an empty string, or longer than 1000 characters (`details.field = "title"`, or the schema error) |

Unknown query parameters are stripped, not rejected.

---

#### `GET /api/diary-entries/filter-options`

The Site diary Filters sheet's sources in one call (#2225, EPIC-21 contract 23): the manual types in use, the areas tagged on diary photos, and the companies used in entries. A household has few of each, so the sheet narrows them on the client. Registered **before** `/:id` (like `/lookup`), so `filter-options` is never read as an entry id.

**Auth required**: Yes (any signed-in user)

**Query parameters:** none. Unknown keys are stripped and ignored, never rejected.

**Scope:** saved manual entries only (`is_automatic = 0 AND status = 'saved'`); drafts and system events never contribute.

**Response** (200 OK): `DiaryFilterOptions` (`shared/src/types/diary.ts`)

```typescript
interface DiaryFilterCompany {
  id: string;
  name: string;
}

interface DiaryFilterOptions {
  /** Manual types with at least one saved entry, in MANUAL_DIARY_ENTRY_TYPES order. */
  types: ManualDiaryEntryType[];
  /** Distinct areas tagged on photos of saved manual entries, with ancestors; sorted by path like `photoAreas`. */
  areas: AreaSummary[];
  /**
   * Companies used in saved entries: vendors whose id is a daily log's `metadata.vendorId`, plus vendors
   * whose fold(name) equals a delivery's fold(`metadata.vendor`) (both json_valid-guarded). Distinct by
   * id, ordered `name COLLATE NOCASE, id`.
   */
  companies: DiaryFilterCompany[];
}
```

```json
{
  "types": ["daily_log", "delivery", "general_note"],
  "areas": [
    { "id": "area-ground", "name": "Ground floor", "color": "#4a7bd0", "ancestors": [] },
    {
      "id": "area-south-wall",
      "name": "South wall",
      "color": null,
      "ancestors": [{ "id": "area-ground", "name": "Ground floor", "color": "#4a7bd0" }]
    }
  ],
  "companies": [{ "id": "vnd-0001", "name": "Example Concrete Co." }]
}
```

Each list is `[]` when nothing qualifies. A company matched by both rules appears once. Picking a company sends `vendorId` to `GET /api/diary-entries`, which applies the same two rules; picking an area sends `areaId` (descendants included).

**Error responses:**

| Status | Code           | When |
| ------ | -------------- | ---- |
| 401    | `UNAUTHORIZED` | No valid session |

---

#### `GET /api/diary-entries/:id`

Get a single diary entry by ID.

**Auth required**: Yes

**Response** (200 OK): `DiaryEntryDetail`

**Error responses:**

| Status | Code        | When                       |
| ------ | ----------- | -------------------------- |
| 404    | `NOT_FOUND` | Diary entry does not exist |

---

#### `PATCH /api/diary-entries/:id`

Update a manual diary entry. Automatic entries cannot be updated. `status` is immutable on this endpoint — use `PATCH /api/diary-entries/:id/promote` to transition a draft to saved. `entryType` can change while the entry is a draft (#2220). `createdBy` never changes. Any signed-in household member may update any manual entry.

**Auth required**: Yes

**Validation behaviour:**

- If the entry is currently `status === 'draft'`, validation is relaxed (same rules as `POST` with `status='draft'`).
- If the entry is `status === 'saved'`, full validation applies: after the update the entry needs a non-blank title, a non-blank body or at least one photo (#2220), and type-specific metadata is still validated. `body: ''` is allowed when a title or photo remains.
- `body: ''` is stored as `''` on drafts and saved entries alike (before #2220 an empty `body` was ignored on a draft). `title` is stored trimmed; blank is `null`.
- `entryType` (drafts only): metadata keys unknown to the new type are dropped, then the result is validated for the new type; `general_note` ends with `metadata: null`.

**Request body:**

```json
{
  "entryDate": "2026-03-15",
  "title": "Foundation work day 3 (updated)",
  "body": "Updated description...",
  "metadata": {
    "weather": "cloudy",
    "temperatureCelsius": 15,
    "workersOnSite": 4
  }
}
```

| Field       | Type   | Required | Description                                          |
| ----------- | ------ | -------- | ---------------------------------------------------- |
| `entryType` | string | No       | A manual type; accepted only while the entry is a draft (#2220) |
| `entryDate` | string | No       | ISO 8601 date (YYYY-MM-DD), a real calendar date     |
| `title`     | string | No       | Short title (set to `null` to clear)                 |
| `body`      | string | No       | Free-text content                                    |
| `metadata`  | object | No       | Type-specific structured fields (validated per type) |

**Response** (200 OK): `DiaryEntryDetail`. When the call changed an issue entry's `metadata.resolutionStatus`, the body also carries a top-level `undo` token ([contract 11](#11-status-undo-by-snapshot--implemented-2209-story-13-)), never when the request carries `entryType` (#2220: a type change drops `resolutionStatus`, and the status snapshot cannot restore the type).

**Error responses:**

| Status | Code                | When                                                                                   |
| ------ | ------------------- | -------------------------------------------------------------------------------------- |
| 400    | `VALIDATION_ERROR`  | Invalid field values (including an automatic `entryType`, schema enum)                 |
| 400    | `VALIDATION_ERROR`  | `entryType` sent for a saved entry, even the stored type; `details.field = "entryType"` (#2220) |
| 400    | `VALIDATION_ERROR`  | Saved entry left with no title, no text and no photo; `details.fields = ["title", "body", "photos"]` (#2220) |
| 400    | `VALIDATION_ERROR`  | `entryDate` not a real calendar date; `details.field = "entryDate"` (#2220)             |
| 400    | `INVALID_METADATA`  | Metadata does not match schema for the (new) entry type                                |
| 403    | `IMMUTABLE_ENTRY`   | Automatic entry, or saved entry with signatures (a signed draft stays editable, #2124); checked before the 400s |
| 404    | `NOT_FOUND`         | Diary entry does not exist                                                             |
| 413    | `PAYLOAD_TOO_LARGE` | Request body exceeds 1 MiB (see Diary Metadata Validation)                             |

**Signature lock:** a draft can be updated freely, including adding, replacing or removing its `metadata.signatures`. The lock starts at promote: once `status` is `'saved'`, an entry with at least one signature rejects every update. See the Schema page's diary immutability rules.

---

#### `PATCH /api/diary-entries/:id/promote`

Promote a draft to a saved entry. Optionally accepts final field overrides that are applied to the draft before validation runs (so the client can save and promote in one call). Returns the entry with `status: 'saved'` on success.

**Auth required**: Yes

**Request body** (all fields optional):

```json
{
  "entryDate": "2026-03-15",
  "title": "Foundation work day 3",
  "body": "Concrete pour completed for south wall...",
  "metadata": {
    "weather": "sunny",
    "temperatureCelsius": 18,
    "workersOnSite": 5
  }
}
```

| Field       | Type   | Required | Description                                                                         |
| ----------- | ------ | -------- | ----------------------------------------------------------------------------------- |
| `entryDate` | string | No       | Final value to set before promotion; falls back to the draft's current `entryDate`. |
| `title`     | string | No       | Final value (or `null` to clear).                                                   |
| `body`      | string | No       | Final value. After merge the entry needs a non-blank title, text or a photo (#2220). |
| `metadata`  | object | No       | Final value; type-specific required fields must be present after merge.             |

**Response** (200 OK): `DiaryEntryDetail` with `status: 'saved'`.

**Error responses:**

| Status | Code                | When                                                                                                                            |
| ------ | ------------------- | ------------------------------------------------------------------------------------------------------------------------------- |
| 400    | `VALIDATION_ERROR`  | Saved-entry validation fails: no title, text or photo (`details.fields = ["title", "body", "photos"]`), missing or invalid entryDate (`details.field = "entryDate"`), missing type-specific required fields. The entry remains a draft. |
| 400    | `INVALID_METADATA`  | Metadata shape does not match schema. The entry remains a draft.                                                                |
| 400    | `ALREADY_SAVED`     | The entry is already `status: 'saved'` — promote is a no-op.                                                                    |
| 403    | `IMMUTABLE_ENTRY`   | Cannot promote an automatic entry.                                                                                              |
| 404    | `NOT_FOUND`         | Diary entry does not exist                                                                                                      |
| 413    | `PAYLOAD_TOO_LARGE` | Request body exceeds 1 MiB (see Diary Metadata Validation). The entry remains a draft.                                          |

**Notes:**

- Promotion is atomic: if validation fails, no fields are persisted and `status` remains `'draft'`.
- A saved entry cannot be reverted to a draft.
- Calling promote on an already-saved entry returns `400 ALREADY_SAVED` to signal client confusion (use `PATCH /api/diary-entries/:id` instead).

---

#### `DELETE /api/diary-entries/:id`

Delete a diary entry and its associated photos. This works for every entry: manual or automatic (story #808), draft or saved, signed or unsigned. The signature lock does not block deletion, and the photo cascade runs through the photo service rather than the guarded photo routes.

**Auth required**: Yes

**Response** (204 No Content)

**Error responses:**

| Status | Code        | When                       |
| ------ | ----------- | -------------------------- |
| 404    | `NOT_FOUND` | Diary entry does not exist |

---

#### `GET /api/diary-entries/export`

> **Not currently exposed.** The PDF export endpoint was removed during EPIC-13 UAT. The endpoint shape and request/response contract documented here are reserved for the future re-introduction of the feature. When re-implemented, it MUST filter to `status = 'saved'` by default to exclude drafts from the export (per ADR-022).

### Photo Attachments for Diary Entries

Photos are attached to diary entries using the existing photo API (`/api/photos`). Use `entity_type = 'diary_entry'` and `entity_id = <diary entry ID>`.

| Operation        | Endpoint                                                                      | Notes                                     |
| ---------------- | ----------------------------------------------------------------------------- | ----------------------------------------- |
| Upload photo     | `POST /api/photos` (multipart, `entityType=diary_entry`, `entityId`)          | Existing photo upload endpoint            |
| List photos      | `GET /api/photos?entityType=diary_entry&entityId=<id>`                        | Returns photos for a specific diary entry |
| Update photo     | `PATCH /api/photos/:id` (`{ caption?, areaId?, orientationId?, sortOrder? }`) | Returns an `undo` token when the area or orientation changed (#2226) |
| Delete photo     | `DELETE /api/photos/:id`                                                      | Returns an `undo` token (#2221)           |
| Set tags (bulk)  | `PATCH /api/photos/tags` (`{ photoIds, areaId?, orientationId? }`)              | One value for the selection; returns an `undo` token (#2226, contract 7) |
| Reorder photos   | `PATCH /api/photos/reorder` (`{ entityType, entityId, photoIds }`)            | Existing reorder endpoint                 |
| Annotate photo   | `PUT /api/photos/:id/annotation`                                              | See below                                 |
| Clear annotation | `DELETE /api/photos/:id/annotation`                                           | See below                                 |

Bulk tagging uses `PATCH /api/photos/tags` (EPIC-21 contract 7, #2226). Cross-entry browsing by spot (area × orientation) is served by `GET /api/photos/spots` and `GET /api/photos/spots/photos` (see [Photo Spots](#photo-spots-story-2162)).

**Signature lock on photos (#2124, #2125):** every photo mutation above (upload, `PATCH /:id`, delete, reorder, annotation `PUT`/`DELETE`) returns `403 IMMUTABLE_ENTRY` when the photo's entity is a diary entry that is **saved with at least one signature**. Photos on a signed **draft** can still be uploaded, deleted, annotated, re-captioned and reordered. Photos on unsigned entries and non-diary entities are unaffected. `GET` endpoints are never blocked, and deleting the whole diary entry still removes its photos.

**Upload target (#2220):** an upload also requires an existing manual entry: `404 NOT_FOUND` for a missing entry, `403 IMMUTABLE_ENTRY` for an automatic one. The other photo mutations are unchanged, so photos that already sit on a missing or automatic entry stay manageable and deletable.

| Status | Code              | When                                                                           |
| ------ | ----------------- | ------------------------------------------------------------------------------ |
| 403    | `IMMUTABLE_ENTRY` | Photo mutation on a diary entry that is saved with signatures (drafts allowed); upload to an automatic entry (#2220) |
| 404    | `NOT_FOUND`       | Upload to a diary entry id that does not exist (#2220)                         |

### Automatic System Event Creation (Internal) — Implemented (#2223, story 2.4) 🔒

System events (`is_automatic = 1`) are written inside the server by the event writer
(`diaryAutoEventService.ts`, ADR-040). They have no create endpoint; the diary list returns them (the site
diary passes `automatic=false`).

**Events that are written:**

| Event | Written by | `entry_type` | Subject (`source_entity_type`) | `metadata.event` |
| --- | --- | --- | --- | --- |
| Task status change | `workItemService` (and the status routes) | `work_item_status` | `work_item` | `status_changed` |
| Invoice status change (incl. quotation conversion, bank report) | `invoiceService`, `quotationConversionService`, `sourceReportService` | `invoice_status` | `invoice` | `status_changed` |
| Progress-payment (deposit) status change, `→ paid` and `→ claimed` only | `invoiceDepositService`, `sourceReportService` | `invoice_status` | `invoice` + `metadata.depositId` (D-16) | `status_changed` |
| Grant application status change | `subsidyProgramService` | `subsidy_status` | `subsidy_program` | `status_changed` |
| Milestone projected beyond its target | `schedulingEngine` (`autoReschedule`), `workItemService` | `milestone_delay` | `milestone` | `milestone_delayed` |
| Invoice created | `POST /api/vendors/:vendorId/invoices` (`routes/invoices.ts`, the only create path) | `invoice_created` | `invoice` | `invoice_created` |

`budget_breach` and `auto_reschedule` have no writer; they remain only on legacy rows.

**Row content (from #2223):** `metadata` holds the v1 parameters (Schema › `diary_entries` › Metadata
JSON shapes; ADR-040 §2); `title` is `NULL` and `body` is `''`. The client renders the sentence from
`metadata` in the UI language, with the live subject name (`sourceEntityTitle`) and
`metadata.subjectLabel` as the fallback when the subject was deleted. `createdBy` is the acting user
(status routes, bank report, conversion, deposit and invoice create); milestone delays have none. A
deposit event links to the payment itself, `routeUrl('invoice', { id }, { payment: depositId })`; the
invoice page scrolls to, focuses and highlights that payment and then removes `payment` (`replace`), or
says "That progress payment no longer exists." Bank-report events carry `metadata.batchId` (W5) and,
from #2224, `metadata.budgetSourceId` (the funding source the batch was submitted for; a snapshot, no
FK), written by `markInvoicesClaimed` on every event of the batch. Canonical key order of
`status_changed` metadata: `v, event, from, to, subjectLabel, amount, depositEntryType, depositId,
batchId, budgetSourceId, revertOf` (R2 compares the JSON text).

**Write rules** (ADR-040 §4): nothing for a no-op (`from === to`, W1); nothing for a completed or
not-later milestone, or for the same projected date as the latest delay event (W2); `B → A` by the same
user within `UNDO_WINDOW_MS` (30 s) of `A → B` deletes the `A → B` row and writes nothing (W3); an Undo
token deletes the events its operation wrote (W4). At most one event per real state change.

**Always written:** `DIARY_AUTO_EVENTS` is removed (#2223). A deployment that still sets it starts
normally, logs one warning, and the value has no effect (ADR-040 §8). The writer stays fire-and-forget:
a failure is logged at `warn` level and never fails the triggering request.

---

## Photo Endpoints

Photos are polymorphic attachments addressed by `entity_type` + `entity_id`. They are uploaded once and may be referenced by diary entries, rooms, surfaces, and other entities. Each photo is persisted on disk as `original.<ext>` plus a derived `thumbnail.webp`; an optional `annotated.webp` variant carries a baked-in markup overlay.

### Photo Response Shape

```typescript
interface Photo {
  id: string;
  entityType: string; // e.g. 'diary_entry', 'room', 'surface'
  entityId: string;
  originalFilename: string;
  mimeType: string;
  fileSize: number;
  width: number | null;
  height: number | null;
  takenAt: string | null; // ISO timestamp from EXIF, if available
  caption: string | null;
  areaId: string | null;
  orientationId: string | null;
  orientation: OrientationSummary | null; // { id, name, description }; null when orientationId is null
  sortOrder: number;
  createdBy: { id: string; displayName: string } | null;
  createdAt: string;
  updatedAt: string;
  annotatedAt: string | null; // ISO timestamp of the last successful annotation save; non-null means an annotated variant exists
  fileUrl: string; // `/api/photos/:id/file` (no cache-buster)
  thumbnailUrl: string; // `/api/photos/:id/thumbnail?v=<annotatedAt ?? updatedAt>` (server-supplied cache-buster)
}
```

`annotatedAt` mirrors the `photos.annotated_at` database column. Clients use it to:

- decide whether to show an "annotated" badge on the photo card;
- determine whether `DELETE /api/photos/:id/annotation` should be offered;
- bust browser caches on `fileUrl` (e.g. `?v=<annotatedAt-millis>`) after an annotation save or clear. `thumbnailUrl` already carries a server-supplied `?v=` derived from `annotatedAt ?? updatedAt`.

### `POST /api/photos`

Upload a photo and attach it to an entity. The server auto-rotates the image from its EXIF orientation, re-encodes it (HEIC/HEIF become JPEG; JPEG, PNG and WebP keep their format), stores it as `original.<ext>`, and generates a `thumbnail.webp` that fits inside 300 × 300 px.

**Auth:** any authenticated user.

**Request:** `multipart/form-data`. The text fields must come **before** the `file` part in the multipart stream, because the server reads the fields that have arrived when it reaches the file.

| Field           | Type   | Required | Description                                                                                     |
| --------------- | ------ | -------- | ----------------------------------------------------------------------------------------------- |
| `entityType`    | string | Yes      | Owning entity type, e.g. `diary_entry` (1–50 chars; free-form, not an enum)                     |
| `entityId`      | string | Yes      | Owning entity id (1–36 chars)                                                                   |
| `caption`       | string | No       | Photo caption                                                                                   |
| `areaId`        | string | No       | Area id                                                                                         |
| `orientationId` | string | No       | Orientation id                                                                                  |
| `file`          | blob   | Yes      | The image. MIME type one of `image/jpeg`, `image/png`, `image/webp`, `image/heic`, `image/heif` |

For `entityType = 'diary_entry'` the target must be an existing **manual** diary entry that is not signature-locked (#2220): a missing entry returns `404 NOT_FOUND`, an automatic entry `403 IMMUTABLE_ENTRY`. Other entity types are free-form and not checked (no table backs them); only their lengths are validated. New photos get `sortOrder: 0`, and `takenAt` is always `null` (EXIF capture dates are not extracted).

**Success:** `201 Created`

```json
{ "photo": { "id": "…", "entityType": "diary_entry", "…": "…" } }
```

**Errors** (checked in this order):

| Status | Code                | When                                                                                                                                                                 |
| ------ | ------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 401    | `UNAUTHORIZED`      | No active session                                                                                                                                                    |
| 400    | `VALIDATION_ERROR`  | No `file` part; `entityType`/`entityId` missing or empty; or `entityType` longer than 50 chars or `entityId` longer than 36 chars ("Invalid entityType or entityId") |
| 404    | `NOT_FOUND`         | `entityType` is `diary_entry` and no diary entry has `entityId` (#2220)                                                                                              |
| 403    | `IMMUTABLE_ENTRY`   | `entityType` is `diary_entry` and the entry is automatic (#2220, "Automatic diary entries cannot be modified"), or saved with signatures (drafts allowed)        |
| 413    | `PAYLOAD_TOO_LARGE` | The file exceeds `PHOTO_MAX_FILE_SIZE_MB` (the multipart parser hard-caps at 50 MB)                                                                                  |
| 400    | `VALIDATION_ERROR`  | MIME type not allowed, then `areaId` names no area ("Area not found"), then `orientationId` names no orientation ("Orientation not found")                           |

### `GET /api/photos`

List the photos attached to one entity.

**Auth:** any authenticated user.

**Query parameters:**

| Parameter    | Type   | Required | Description              |
| ------------ | ------ | -------- | ------------------------ |
| `entityType` | string | Yes      | Entity type (1–50 chars) |
| `entityId`   | string | Yes      | Entity id (1–36 chars)   |

**Success:** `200 OK` with `{ "photos": Photo[] }`, ordered `sort_order ASC, created_at ASC`. An entity with no photos (or an unknown entity) returns `[]`.

**Errors:**

| Status | Code               | When                                                   |
| ------ | ------------------ | ------------------------------------------------------ |
| 400    | `VALIDATION_ERROR` | `entityType` or `entityId` missing, empty, or too long |
| 401    | `UNAUTHORIZED`     | No active session                                      |

### `GET /api/photos/:id`

Fetch one photo's metadata.

**Auth:** any authenticated user.

**Success:** `200 OK` with `{ "photo": Photo }`.

**Errors:**

| Status | Code               | When                          |
| ------ | ------------------ | ----------------------------- |
| 400    | `VALIDATION_ERROR` | `:id` is not a lowercase UUID |
| 401    | `UNAUTHORIZED`     | No active session             |
| 404    | `NOT_FOUND`        | Photo does not exist          |

### `GET /api/photos/:id/file`

Serve the photo binary as a stream.

**Auth:** any authenticated user.

**Query parameters:**

| Parameter | Type   | Required | Description                                                                                                                                                                                                                                    |
| --------- | ------ | -------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `variant` | string | No       | Only `original` is accepted; it forces serving the original even when an annotated variant exists. Omitted returns the annotated variant if `annotated_at` is set, else the original. Any other value is rejected with 400 `VALIDATION_ERROR`. |

`v` (any string, e.g. `?v=<timestamp>` for cache-busting) is accepted and ignored. Other unknown query parameters are stripped.

**Response headers:**

- `Content-Type`: `image/webp` when serving `annotated.webp`; otherwise the photo's stored `mime_type`.
- `Cache-Control`: `public, max-age=31536000, immutable`. Because the URL itself is stable, clients SHOULD append a cache-buster (e.g. `?v=<annotatedAt-millis>` or `?v=<updatedAt-millis>`) when the annotated variant is saved or cleared, so the previously cached body is bypassed.

**Errors:**

| Status | Code           | When                                                  |
| ------ | -------------- | ----------------------------------------------------- |
| 401    | `UNAUTHORIZED` | No active session                                     |
| 404    | `NOT_FOUND`    | Photo record missing, or the requested file is absent |

### `GET /api/photos/:id/thumbnail`

Serve the photo's WebP thumbnail as a stream. After an annotation save the thumbnail is regenerated from the annotated image, so it always shows the current markup.

**Auth:** any authenticated user.

**Query parameters:** `v` (optional, any string) is a cache-buster and is ignored by the server. `Photo.thumbnailUrl` already includes it.

**Response headers:**

- `Content-Type`: `image/webp`.
- `Cache-Control`: `public, max-age=31536000, immutable`.

**Errors:**

| Status | Code           | When                                                  |
| ------ | -------------- | ----------------------------------------------------- |
| 401    | `UNAUTHORIZED` | No active session                                     |
| 404    | `NOT_FOUND`    | Photo record missing, or the thumbnail file is absent |

### `PATCH /api/photos/:id`

Update a photo's metadata. Bumps `updatedAt`, which also changes the `thumbnailUrl` cache-buster when the photo is not annotated.

**Auth:** any authenticated user.

**Request body** (at least one property; unknown properties are stripped):

```typescript
interface UpdatePhotoRequest {
  caption?: string | null;
  areaId?: string | null; // null clears the area
  orientationId?: string | null; // null clears the orientation
  sortOrder?: number; // integer >= 0
}
```

**Success:** `200 OK` with `UpdatePhotoResponse` (`@cornerstone/shared`, #2226):

```typescript
interface UpdatePhotoResponse {
  photo: Photo;
  undo?: UndoToken; // only when the stored areaId or orientationId changed
}
```

`undo` is present when the stored `area_id` or `orientation_id` differs after the call (the viewer's
"Edit tags", shown as "Photo moved … Undo"), and **absent** (never `null`) otherwise: a caption-only or
`sortOrder`-only edit, or sending the current tags again. Undo restores only the two tags; a caption
changed in the same request stays (API contract 11 › Photo tag snapshots). For several photos at once use
`PATCH /api/photos/tags` (EPIC-21 contract 7).

```json
{
  "photo": { "id": "photo-a", "areaId": "area-1", "orientationId": null, "...": "the rest of Photo" },
  "undo": { "token": "u_0a1b2c3d4e5f60718293a4b5c6d7e8f9", "expiresAt": "2026-10-19T09:00:30.000Z" }
}
```

**Errors:**

| Status | Code               | When                                                                                                                                                                              |
| ------ | ------------------ | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 400    | `VALIDATION_ERROR` | Malformed `:id`, empty body, wrong field type, negative `sortOrder`, `areaId` names no area ("Area not found"), or `orientationId` names no orientation ("Orientation not found") |
| 401    | `UNAUTHORIZED`     | No active session                                                                                                                                                                 |
| 403    | `IMMUTABLE_ENTRY`  | Photo belongs to a diary entry saved with signatures (drafts allowed)                                                                                                             |
| 404    | `NOT_FOUND`        | Photo does not exist                                                                                                                                                              |

### `PATCH /api/photos/reorder`

Set the display order of an entity's photos.

**Auth:** any authenticated user.

**Request body:**

```typescript
interface ReorderPhotosRequest {
  entityType: string; // 1–50 chars
  entityId: string; // 1–36 chars
  photoIds: string[]; // each 1–36 chars; may be empty
}
```

In one transaction, each photo in `photoIds` gets `sortOrder` = its array index and a new `updatedAt`. Ids that don't belong to the given entity are silently skipped, and the entity's photos that are left out keep their current `sortOrder`.

**Success:** `204 No Content`.

**Errors:**

| Status | Code               | When                                                                                  |
| ------ | ------------------ | ------------------------------------------------------------------------------------- |
| 400    | `VALIDATION_ERROR` | A required field is missing or a field violates its length/type rule                  |
| 401    | `UNAUTHORIZED`     | No active session                                                                     |
| 403    | `IMMUTABLE_ENTRY`  | `entityType` is `diary_entry` and the entry is saved with signatures (drafts allowed) |

### `DELETE /api/photos/:id`

Delete a photo record. Its storage directory (original, annotated variant, thumbnail) moves to the photo
trash and is removed when the Undo window ends, unless the delete is undone (#2221, see
[contract 11 › Photo delete snapshots](#photo-delete-snapshots-restore-kind--implemented-2221-story-22-)).

**Auth:** any authenticated user.

**Success:** `200 OK` with `DeletePhotoResponse` `{ "undo": UndoToken }` (#2221; `204 No Content` before).
The token is always present and restores the photo with its id, caption, tags, annotation, sort order and
entity link through `POST /api/undo/:token`.

```json
{ "undo": { "token": "u_6f1c0d9e2a7b4c5d8e9f0a1b2c3d4e5f", "expiresAt": "2026-10-19T09:00:30.000Z" } }
```

**Errors:**

| Status | Code               | When                                                                  |
| ------ | ------------------ | --------------------------------------------------------------------- |
| 400    | `VALIDATION_ERROR` | `:id` is not a lowercase UUID                                         |
| 401    | `UNAUTHORIZED`     | No active session                                                     |
| 403    | `IMMUTABLE_ENTRY`  | Photo belongs to a diary entry saved with signatures (drafts allowed) |
| 404    | `NOT_FOUND`        | Photo does not exist                                                  |

### `PUT /api/photos/:id/annotation`

Save (or replace) the annotated variant for a photo. The client uploads the fully-baked WebP image produced by the annotation editor — the server does not compose the overlay, it only persists what it is given and regenerates the thumbnail.

**Auth:** any authenticated user.

**Request:** `multipart/form-data` with a single field:

| Field  | Type | Required | Description                                                             |
| ------ | ---- | -------- | ----------------------------------------------------------------------- |
| `file` | blob | Yes      | The annotated image as WebP. The part's MIME type must be `image/webp`. |

**Constraints:**

- File size MUST NOT exceed `PHOTO_MAX_FILE_SIZE_MB` (default 20 MB) — the same limit used by `POST /api/photos`.

**Success:** `200 OK`

```json
{
  "photo": { "id": "…", "annotatedAt": "2026-05-17T13:42:11.503Z", "…": "…" }
}
```

The returned `Photo` carries the freshly-updated `annotatedAt`.

**Side effects:**

- Writes `annotated.webp` into the photo's storage directory, atomically replacing any prior annotated file.
- Regenerates `thumbnail.webp` from the annotated image so list views immediately reflect the markup.
- Sets `photos.annotated_at = NOW()` in the database.

**Errors:**

| Status | Code                | When                                                                  |
| ------ | ------------------- | --------------------------------------------------------------------- |
| 400    | `VALIDATION_ERROR`  | `file` missing, or its MIME type is not `image/webp`                  |
| 401    | `UNAUTHORIZED`      | No active session                                                     |
| 403    | `IMMUTABLE_ENTRY`   | Photo belongs to a diary entry saved with signatures (drafts allowed) |
| 404    | `NOT_FOUND`         | Photo record does not exist                                           |
| 413    | `PAYLOAD_TOO_LARGE` | The uploaded file exceeds `PHOTO_MAX_FILE_SIZE_MB`                    |

### `DELETE /api/photos/:id/annotation`

Clear the annotated variant for a photo. The original file and metadata are untouched.

**Auth:** any authenticated user.

**Request body:** none.

**Success:** `204 No Content`.

**Side effects:**

- Deletes `annotated.webp` from the photo's storage directory (idempotent — succeeds even if no annotated variant exists).
- Regenerates `thumbnail.webp` from the original image (`original.<ext>`).
- Sets `photos.annotated_at = NULL`.

**Errors:**

| Status | Code              | When                                                                  |
| ------ | ----------------- | --------------------------------------------------------------------- |
| 401    | `UNAUTHORIZED`    | No active session                                                     |
| 404    | `NOT_FOUND`       | Photo record does not exist                                           |
| 403    | `IMMUTABLE_ENTRY` | Photo belongs to a diary entry saved with signatures (drafts allowed) |

> The annotation endpoints are available to any caller that owns a photo entity (diary, room, surface, …) — they are not diary-specific.

### Photo Spots (Story #2162)

A **spot** is an (area × orientation) combination. Spot endpoints cover **only photos attached to diary entries whose status is `saved`** (`entity_type = 'diary_entry'`, drafts excluded per ADR-022). Photos of other entity types and photos whose diary entry no longer exists are never counted. Every date is the **diary entry's `entryDate`**, never the photo's EXIF `takenAt` or `createdAt`.

**Canonical ordering (newest first)** used by both endpoints: `diary_entries.entry_date DESC, diary_entries.created_at DESC, photos.sort_order ASC, photos.created_at ASC, photos.id ASC`. It is total, so `latestPhotoId` in the aggregate always equals `photos[0].id` of the spot listing.

**Sentinels**: `__none__` (exported from `@cornerstone/shared` as `PHOTO_SPOT_NONE`) selects photos with a `NULL` area or orientation, matching the `areaId=__none__` convention used by list filters. `__any__` (`PHOTO_SPOT_ANY`, #2226) is accepted for `orientationId` only and means no orientation filter: the Photos page's 'No area' group lists every photo without an area with `areaId=__none__&orientationId=__any__` (D-31).

#### `GET /api/photos/spots`

Aggregates diary photos per spot, plus the full area and orientation lists the client needs to lay out the matrix (areas with no photos still render as rows).

**Auth:** any authenticated user. **Query parameters:** none.

**Success:** `200 OK`

```typescript
interface PhotoSpotsResponse {
  spots: PhotoSpotSummary[]; // one per spot with >= 1 photo; no ordering guarantee — key by (areaId, orientationId)
  areas: AreaResponse[]; // ALL areas, sort_order ASC, name ASC (same as GET /api/areas)
  orientations: OrientationResponse[]; // ALL orientations, sort_order ASC, name ASC (same as GET /api/orientations)
}

interface PhotoSpotSummary {
  areaId: string | null; // null = photos without an area (explicit, never omitted)
  orientationId: string | null; // null = photos without an orientation (explicit, never omitted)
  photoCount: number; // >= 1
  latestEntryDate: string; // YYYY-MM-DD — diary entry date of the latest photo
  latestPhotoId: string;
  latestThumbnailUrl: string; // `/api/photos/:id/thumbnail?v=<annotatedAt ?? updatedAt>`
}
```

When no diary photos exist, `spots` is `[]` (areas/orientations are still returned).

**Errors:**

| Status | Code           | When              |
| ------ | -------------- | ----------------- |
| 401    | `UNAUTHORIZED` | No active session |

#### `GET /api/photos/spots/photos`

Lists every diary photo of exactly one spot (no descendant-area expansion), newest first. With `orientationId=__any__` it lists every diary photo of the area (or of no area) across all orientations, in the same order.

**Auth:** any authenticated user.

**Query parameters:**

| Parameter       | Type   | Required | Description                                                                  |
| --------------- | ------ | -------- | ---------------------------------------------------------------------------- |
| `areaId`        | string | Yes      | Area id, or `__none__` for photos without an area (1–36 chars); `__any__` is rejected with 400 |
| `orientationId` | string | Yes      | Orientation id, `__none__` for photos without an orientation, or `__any__` for no orientation filter (#2226) (1–36 chars) |

**Success:** `200 OK`

```typescript
interface PhotoSpotPhotosResponse {
  area: AreaSummary | null; // null when areaId=__none__; ancestors root-first (for the area path)
  orientation: OrientationSummary | null; // null when orientationId=__none__ or __any__
  photos: PhotoSpotPhoto[]; // canonical order, newest first; [] if the spot exists but has no photos
}

interface PhotoSpotPhoto {
  id: string;
  caption: string | null;
  width: number | null;
  height: number | null;
  fileUrl: string; // `/api/photos/:id/file?v=<annotatedAt ?? updatedAt>`
  thumbnailUrl: string; // `/api/photos/:id/thumbnail?v=<annotatedAt ?? updatedAt>`
  areaId: string | null; // #2226
  orientationId: string | null; // #2226
  orientation: OrientationSummary | null; // #2226, this photo's orientation (the list may span orientations)
  annotatedAt: string | null; // #2226, ISO timestamp; set when an annotated variant exists (View original toggle)
  diaryEntry: PhotoSpotDiaryEntry;
}

interface PhotoSpotDiaryEntry {
  id: string;
  entryType: DiaryEntryType;
  title: string | null;
  entryDate: string; // YYYY-MM-DD
  isSigned: boolean; // #2226, the entry is saved with signatures: its photos' tags and annotation are locked
}
```

The #2226 fields are additive and always sent. Spot photos come only from saved entries, so `isSigned` equals the signature lock: clients show Edit tags and Annotate as unavailable and make such photos unselectable for bulk tagging (`PATCH /api/photos/tags` would answer `403`). Unparseable entry metadata fails open (`isSigned: false`), like the lock check of the mutating routes. Unknown query parameters are ignored.

**Errors:**

| Status | Code               | When                                                                                                                                                                                         |
| ------ | ------------------ | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 400    | `VALIDATION_ERROR` | `areaId` or `orientationId` missing, empty, or longer than 36 chars; `areaId` is `__any__` ("areaId cannot be __any__": an unfiltered all-photos list is not offered)                     |
| 401    | `UNAUTHORIZED`     | No active session                                                                                                                                                                            |
| 404    | `NOT_FOUND`        | `areaId` is not `__none__` and no such area exists ("Area not found"), or `orientationId` is neither `__none__` nor `__any__` and no such orientation exists ("Orientation not found"). Area is checked first. |

`GET /api/photos` (requires `entityType` + `entityId`) is unchanged.

---

## Orientation Endpoints

Orientations are a user-configurable lookup entity (e.g. compass directions such as "North", "South") that photos may reference via `orientation_id`. Introduced with the mobile photo capture work (Issue #1674 / PR #1676).

### Orientation Response Shape

```jsonc
{
  "id": "uuid",
  "name": "South",
  "description": "Faces the street", // string | null
  "sortOrder": 0,
  "createdAt": "2026-06-15T10:00:00.000Z",
  "updatedAt": "2026-06-15T10:00:00.000Z",
}
```

### `GET /api/orientations`

Returns all orientations, sorted by `sortOrder` ascending, then `name` ascending. Not paginated (small collection).

**Auth:** any authenticated user.

**Query parameters:**

| Parameter | Type   | Default | Description                                                                         |
| --------- | ------ | ------- | ----------------------------------------------------------------------------------- |
| `search`  | string | (none)  | Filter by **name or description** (case-insensitive substring match against either) |

**Success:** `200 OK` with `{ "orientations": OrientationResponse[] }`.

### `POST /api/orientations`

Create an orientation. **Auth:** any authenticated user. Body: `{ name (required, 1–200), description? (string|null, ≤2000), sortOrder? (integer ≥0) }`. When `sortOrder` is omitted the orientation is appended: `sort_order = MAX(sort_order) + 1`, 0 when the list is empty (#2215; previously `0`). **Success:** `201 Created` with `{ "orientation": OrientationResponse }`.

### `PATCH /api/orientations/reorder`

Saves the whole order of the orientations in one request (#2215). Body `{ "ids": string[] }`; `200 OK` with
`{ "orientations": OrientationResponse[] }` in the new order; `409 REORDER_SET_MISMATCH` when the ids are
not exactly the current set. Full specification: [Reference List Reorder](#reference-list-reorder).

### `GET /api/orientations/:id`

Get a single orientation. **Auth:** any authenticated user. **Success:** `200 OK`. **Errors:** `404 NOT_FOUND`.

### `PATCH /api/orientations/:id`

Update name, description, and/or sortOrder (at least one property required). **Auth:** any authenticated user. **Success:** `200 OK`. **Errors:** `404 NOT_FOUND`.

### `DELETE /api/orientations/:id`

Delete an orientation. Photos referencing it have their `orientation_id` set to `NULL`. **Auth:** any authenticated user. **Success:** `204 No Content`. **Errors:** `404 NOT_FOUND`.

---

## Reference List Reorder

**Implemented by #2215 (EPIC-21 story 1.9, Settings › Project setup).** The area sibling group is
implemented by #2218 (story 1.11), see Areas: one sibling group below.

One request saves the whole order of a reference list, so a failure can never leave a half-saved order.
The `ReferenceList` component (drag, keyboard reorder, row ⋯ Move up / Move down) sends it once per
completed move. The three lists share one request shape, one validation rule and one error code:

| List (UI name)        | Table                       | Endpoint                                     | Response body                                     |
| --------------------- | --------------------------- | -------------------------------------------- | ------------------------------------------------- |
| Cost categories       | `budget_categories`         | `PATCH /api/budget-categories/reorder`       | `{ "categories": BudgetCategory[] }`              |
| Purchase categories   | `household_item_categories` | `PATCH /api/household-item-categories/reorder` | `{ "categories": HouseholdItemCategory[] }`     |
| Photo orientations    | `orientations`              | `PATCH /api/orientations/reorder`            | `{ "orientations": OrientationResponse[] }`       |

The response body is exactly what the list's `GET` returns (for orientations: without a `search` filter),
so the client replaces its list with it. The three tables already have `sort_order INTEGER NOT NULL
DEFAULT 0` and a sort-order index; **no schema change, no migration**.

**Auth:** any authenticated user (member or admin), the same as the lists' create, edit and delete. 🔒

**Shared type** (`shared/src/types/referenceList.ts`, exported from `@cornerstone/shared`):

```typescript
/** Body of PATCH /api/{budget-categories|household-item-categories|orientations}/reorder. */
export interface ReorderReferenceListRequest {
  /** Every id of the list exactly once, in the new order (index 0 first). */
  ids: string[];
}
```

**Request body:**

```json
{ "ids": ["bc-labor", "bc-materials", "bc-permits"] }
```

| Field | Type     | Required | Validation (JSON schema, `400 VALIDATION_ERROR`)                                 |
| ----- | -------- | -------- | -------------------------------------------------------------------------------- |
| `ids` | string[] | Yes      | `minItems: 1`, `maxItems: 500`, `uniqueItems: true`; each item 1–64 characters  |

`additionalProperties: false` (Fastify's AJV removes unknown properties rather than rejecting them).

**Behaviour.** In one `better-sqlite3` transaction (the read and the writes in the same transaction):

1. Read the ids of every row of the list.
2. Compare as sets. When `ids` is not exactly that set, nothing is written and the server answers
   `409 REORDER_SET_MISMATCH` with
   `details: { "missingIds": string[], "unknownIds": string[] }` (`missingIds`: rows the request left
   out; `unknownIds`: request ids with no row). A length mismatch always shows up in one of the two.
3. For each position `i` of `ids`, set `sort_order = i` and `updated_at = now` on that row **when its
   `sort_order` differs from `i`**; rows already in place are not written.
4. Return the list as its `GET` does: `sort_order` ascending, then `name` ascending.

After a reorder the list's `sort_order` values are exactly `0 … n-1`, which also closes gaps left by
deletes. The per-row `sortOrder` field of `POST` and `PATCH /:id` stays in the contract for compatibility;
the Project setup page does not use it.

**Why 409 and not 400.** The body is well formed; it is stale against the server, typically because another
user added or deleted a row since the list was loaded (the `STALE_OWNERSHIP` precedent). The client
rolls back its optimistic order, shows "Could not save the new order. Try again.", and **re-fetches the
list** before the next move.

**Routing.** `/reorder` is a static segment registered in the same plugin as `/:id`; Fastify matches the
static route first, so `PATCH /:id` is never reached with `id = "reorder"`. No list id is the string
`reorder` (ids are UUIDs or the seeded `bc-…` / `hic-…` slugs).

**Error responses:**

| HTTP Status | Error Code             | When                                                                                         |
| ----------- | ---------------------- | -------------------------------------------------------------------------------------------- |
| 400         | `VALIDATION_ERROR`     | `ids` missing or not an array, empty, more than 500 items, a duplicate id, an id of a bad length |
| 401         | `UNAUTHORIZED`         | No valid session                                                                             |
| 409         | `REORDER_SET_MISMATCH` | `ids` is not exactly the list's current set of ids; `details.missingIds` / `details.unknownIds` |

There is no Undo for these lists (Style Guide › Project setup); a wrong move is corrected by moving again.

### Areas: one sibling group — Implemented (#2218) 🔒

`PATCH /api/areas/reorder` saves the order of **one sibling group** of the area tree: the children of one
parent, or the top-level areas. Everything above applies (one transaction, set comparison, writes only
where `sort_order` differs, `409 REORDER_SET_MISMATCH`, no Undo, static `/reorder` segment registered
before `/:id`), with these differences:

- **Body** (`ReorderAreasRequest extends ReorderReferenceListRequest { parentId: string | null }`):
  `{ "parentId": "area-ground", "ids": ["area-kitchen", "area-living", "area-hall"] }`. `parentId` is
  **required**, `string | null` (`null` = top level), at most 64 characters; `ids` as above.
- **The set** is the current children of `parentId` (`parent_id = ?`, or `parent_id IS NULL` for
  `null`). Only that group is written; reorder never re-parents (a move goes through
  `PATCH /api/areas/:id` with `parentId`).
- **Unknown parent:** a non-null `parentId` with no area → `400 VALIDATION_ERROR` "Parent area does not
  exist" (the create wording), checked before the set comparison.
- **Response 200:** `{ "areas": AreaResponse[] }`, the whole list exactly as `GET /api/areas` returns it
  (no `search`, no `counts`). The page merges it into the tree it holds; counts do not change.

| HTTP Status | Error Code | When |
| --- | --- | --- |
| 400 | `VALIDATION_ERROR` | as for the other lists, plus `parentId` missing, not a string or null, or longer than 64 characters; a non-null `parentId` with no area |
| 401 | `UNAUTHORIZED` | No valid session |
| 409 | `REORDER_SET_MISMATCH` | `ids` is not exactly the current children of `parentId`; `details.missingIds` / `details.unknownIds` |

**Deleting from these lists on Project setup (#2215, decision E1).** Orientations use
`GET /api/delete-impact/orientation/:id` (effect `photosLoseOrientation`). The two category lists have
**no** delete-impact type: anything that references them blocks the DELETE, so a successful delete affects
nothing else. Their ConfirmDialog calls `DELETE /api/budget-categories/:id` /
`DELETE /api/household-item-categories/:id` and, on `409 CATEGORY_IN_USE`, switches to its blocked state
with a **fixed sentence per list and no counts**: the error's `details` are suppressed since the #315
hardening and stay suppressed (no server change). The client branches on `error.code` only.

---

## EPIC-17: CalDAV/CardDAV Server

A read-only CalDAV/CardDAV server lets calendar and address-book apps (iOS/macOS, Thunderbird, DAVx5)
subscribe to the project schedule and the company contacts. It is registered under the **`/dav`** prefix
(`server/src/routes/dav.ts`, outside `/api/`), and the DAV token is managed under `/api/users/me/dav`
(`server/src/routes/davTokens.ts`). It replaced the unauthenticated `/feeds/cal.ics` and
`/feeds/contacts.vcf` endpoints in PR #936 (see Security Audit); those paths no longer exist.

### Authentication

- Every `/dav/*` route except `OPTIONS` requires **HTTP Basic** auth: `Authorization: Basic base64(<username>:<token>)`.
  The username is ignored (clients send the user's e-mail); the password is the user's **DAV token**, looked
  up in `users.dav_token`. The session cookie is not used (`/dav/*` is outside the session-auth hook, which
  guards `/api/*` only).
- Any failure (no header, not `Basic`, no `:token` part, unknown token) is `401` with the standard error
  shape (`UNAUTHORIZED`) and the header `WWW-Authenticate: Basic realm="Cornerstone DAV"` (required by iOS).
- Every signed-in user can create their own token; DAV access is not role-restricted (members and admins
  see the same read-only data).

### Discovery

| Method             | Path                                          | Auth | Response |
| ------------------ | --------------------------------------------- | ---- | -------- |
| `GET`, `PROPFIND`  | `/.well-known/caldav`, `/.well-known/carddav` | No   | `301` → `/dav/` |
| `OPTIONS`          | `/dav/*`                                      | No   | `200`, `DAV: 1, 2, 3, calendar-access, addressbook`, `Allow: OPTIONS, GET, HEAD, PROPFIND, PROPPATCH, REPORT` |
| `PROPFIND`         | `/dav/`                                       | Yes  | `207`; root collection (`current-user-principal` = `/dav/principals/default/`); `Depth: 1` adds `/dav/principals/`, `/dav/calendars/`, `/dav/addressbooks/` |
| `PROPFIND`         | `/dav/principals/default/`                    | Yes  | `207`; principal (display name = the user's e-mail), `calendar-home-set` `/dav/calendars/`, `addressbook-home-set` `/dav/addressbooks/` |
| `PROPFIND`         | `/dav/calendars/`, `/dav/addressbooks/`       | Yes  | `207`; the home set; `Depth: 1` adds its single `default` collection |

Both collections are read-only (`current-user-privilege-set` = `read`). Only the methods in `Allow`
are implemented. Any other method on a `/dav/*` path (`PUT`, `DELETE`, `POST`, ...) answers `405 Method Not Allowed`
with `Allow: OPTIONS, GET, HEAD, PROPFIND, PROPPATCH, REPORT` and an empty body (never the SPA fallback, never a
JSON 404); authentication runs first, so an unauthenticated request is `401` before it is `405`. An implemented
method on an unknown `/dav/*` path answers `404` `ROUTE_NOT_FOUND` (authenticated; `401` otherwise). Multistatus bodies are `application/xml; charset=utf-8`; `PROPFIND`, `REPORT`
and `PROPPATCH` bodies are accepted as `application/xml` or `text/xml`.

### Calendar: `/dav/calendars/default/`

Display name "Cornerstone Project Calendar"; supported components `VEVENT`, `VTODO`; reports
`calendar-multiget` and `calendar-query`.

| Method      | Path                              | Response |
| ----------- | --------------------------------- | -------- |
| `PROPFIND`  | `/dav/calendars/default/`         | `207`; collection props (`getetag` and `CS:getctag` = the calendar ETag); `Depth: 1` lists one `<uid>.ics` per event with `getetag` and `displayname` |
| `REPORT`    | `/dav/calendars/default/`         | `207`; `calendar-query` returns every event with `calendar-data`; `calendar-multiget` returns the requested hrefs (an unknown href gets a `404` propstat for `getetag`) |
| `GET`       | `/dav/calendars/default/:uid.ics` | `200`, `text/calendar; charset=utf-8`, header `ETag`; a one-event iCalendar. `404` (`NOT_FOUND`) for an unknown or malformed uid |
| `PROPPATCH` | `/dav/calendars/default/`         | `207`; every property the client tries to set is acknowledged `200` and ignored (iOS sets colour, name, alarms) |

Every calendar request first runs the daily auto-reschedule check (`ensureDailyReschedule`) and reads the
timeline. Events have `uid` `wi-{id}`, `milestone-{id}` or `hi-{id}` (iCalendar `UID` `{uid}@cornerstone`),
are all-day, and carry `DESCRIPTION` when the record has a description:

| Entity         | Summary             | Dates | Listed when |
| -------------- | ------------------- | ----- | ----------- |
| Work item      | Work item title     | Shown dates: `actual ?? forecast` start and end (#2199, `shownWorkItemDates`) | both shown dates exist |
| Milestone      | Milestone title     | `completedAt` date if set, else `targetDate` (single day) | `targetDate` or `completedAt` set |
| Household item | `{name} (Delivery)` | `actualDeliveryDate` if set; else `earliestDeliveryDate`–`latestDeliveryDate`, each falling back to `targetDeliveryDate` | a delivery date exists |

Calendar name "Cornerstone Project", `PRODID` `//Cornerstone//Project Calendar//EN`.

### Address book: `/dav/addressbooks/default/`

Display name "Cornerstone Contacts"; reports `addressbook-multiget` and `addressbook-query`.

| Method      | Path                                 | Response |
| ----------- | ------------------------------------ | -------- |
| `PROPFIND`  | `/dav/addressbooks/default/`         | `207`; collection props (`getetag`/`CS:getctag` = the address-book ETag); `Depth: 1` lists `vendor-{id}.vcf` per company and `contact-{id}.vcf` per contact person |
| `REPORT`    | `/dav/addressbooks/default/`         | `207`; `addressbook-query` returns every vCard with `address-data`; `addressbook-multiget` returns the requested hrefs (unknown → `404` propstat) |
| `GET`       | `/dav/addressbooks/default/:uid.vcf` | `200`, `text/vcard; charset=utf-8`, header `ETag`; `404` (`NOT_FOUND`) for an unknown uid, company or contact |
| `PROPPATCH` | `/dav/addressbooks/default/`         | `207`; acknowledged and ignored, as for the calendar |

vCard 3.0 fields:

| Source           | Company vCard (`vendor-{id}`)                        | Contact vCard (`contact-{id}`)                      |
| ---------------- | ---------------------------------------------------- | --------------------------------------------------- |
| Name             | `FN`/`N` and `ORG` = company name; `KIND:org`        | `FN`/`N` from last and first name; `ORG` = the company's name |
| `email`, `phone` | `EMAIL;TYPE=work`, `TEL;TYPE=work` (omitted if null) | same                                                |
| `address`        | `ADR;TYPE=work` (street)                             | —                                                   |
| `role`           | —                                                    | `TITLE`                                             |
| `notes`          | `NOTE`                                               | `NOTE`                                              |
| Identity         | `UID:urn:uuid:vendor-{id}`, `REV` = `updated_at`     | `UID:urn:uuid:contact-{id}`, `REV` = `updated_at`   |

### Links back to the app (permanent, ADR-038 §3.4)

When `EXTERNAL_URL` is set, every event carries `URL` = `{EXTERNAL_URL}/project/work-items/:id`,
`/project/milestones/:id` or `/project/household-items/:id`, and every company and contact vCard carries a
work `URL` = `{EXTERNAL_URL}/companies/:id` (the contact's company). All are built with `routeUrl()` from
the shared route map. vCards written before #2201 carry `/budget/vendors/:id`, which stays valid forever
and lands on the company in one hop. None of these URLs is ever removed or retargeted beyond one hop.

### ETags and caching

- **Calendar ETag**: SHA-256 of `MAX(updated_at)` over `work_items`, `milestones` and `household_items`
  plus **today's UTC date**, first 16 hex chars. The date is part of the hash because forecast dates move
  daily without a row changing (#2199). **Address-book ETag**: the same hash over `vendors` and
  `vendor_contacts`, without the date.
- Per-resource ETags are the type-prefixed collection ETag (`"wi-<etag>"`, `"vendor-<etag>"`, …),
  identical in `PROPFIND`, `REPORT` and `GET`, so any change invalidates every resource of that
  collection. `getctag` equals the collection ETag; clients poll it to detect changes.
- The server does not evaluate `If-None-Match` (no `304`) and sets no `Cache-Control` on DAV responses.

### Rate limiting

`/dav/*` has no rate limit: the rate-limit plugin is opt-in per route (`global: false`) and no DAV route
opts in. Token creation is limited (below).

### DAV token management (`/api/users/me/dav`, session auth)

| Method   | Path                        | Response |
| -------- | --------------------------- | -------- |
| `GET`    | `/api/users/me/dav/token`   | `200` `{ "hasToken": boolean, "createdAt"?: string, "davUrl": string }`. `davUrl` (#2217) is the server address for manual setup, `buildDavUrl(EXTERNAL_URL, request origin)` (API Contract › EPIC-21 contract 9, secret and URL rules): the same value Settings › Integrations shows, never with credentials. The token itself is never returned here |
| `POST`   | `/api/users/me/dav/token`   | `200` `{ "token": string }` (64 hex chars); creates or replaces the token, so the old one stops working. Rate limit **10 per hour** (`429 RATE_LIMIT_EXCEEDED`) |
| `DELETE` | `/api/users/me/dav/token`   | `204`; revokes the token |
| `GET`    | `/api/users/me/dav/profile` | `200` `application/x-apple-aspen-config` with `Content-Disposition: attachment; filename="Cornerstone.mobileconfig"`: an Apple configuration profile with CalDAV and CardDAV accounts (host, port and TLS from `EXTERNAL_URL`, else from the request; principal `/dav/principals/default/`; the token as password). `404` (`NOT_FOUND`) when the user has no token |

All four return `401` without a session.

---

## Backup & Restore Endpoints

All backup endpoints require admin role. Backups are always enabled: `BACKUP_DIR` defaults to `/backups` (an empty value is treated as unset and also falls back to `/backups`). There is no "not configured" state and no enablement guard, so no backup endpoint returns 503. A backup directory that cannot be created or written fails the backup itself with a 500 when it runs. A `BACKUP_DIR` that equals or sits inside the app data directory is rejected at startup (config validation error), not at request time.

### `POST /api/backups`

Create a manual backup of the application data.

**Auth required**: Yes (admin only)

**Request body**: None

**Response** (201 Created):

```json
{
  "backup": {
    "filename": "cornerstone-backup-2026-03-22T020000Z.tar.gz",
    "createdAt": "2026-03-22T02:00:00.000Z",
    "sizeBytes": 1234567
  }
}
```

**Backup process**: Takes a consistent SQLite `backup()` snapshot inside the app data directory and writes a `cornerstone-backup-manifest.json` naming it, then creates a `.tar.gz` archive of the app data directory (assets and sub-folders included) in format v2 ([ADR-037](ADR-037-Backup-Archive-Format-And-In-Place-Restore)): the snapshot is the only database in the archive. The live database file and its `-wal`/`-shm`/`-journal` sidecars, stray snapshots from earlier crashed backups, and the restore-reserved names (`.restore-*`, `.pre-restore-*`, `lost+found`) are excluded. The snapshot and manifest are removed from the data directory afterwards, and a partial archive is removed on failure. Applies retention policy if `BACKUP_RETENTION` is configured.

**Error responses**:

| Status | Code                 | Condition                                                                                              |
| ------ | -------------------- | ------------------------------------------------------------------------------------------------------ |
| 403    | `FORBIDDEN`          | Non-admin user                                                                                         |
| 409    | `BACKUP_IN_PROGRESS` | Another backup/restore is running                                                                      |
| 500    | `BACKUP_FAILED`      | `BACKUP_DIR` cannot be created or written, the SQLite snapshot fails, or the archive cannot be created |

---

### `GET /api/backups`

List all available backup archives, sorted newest-first.

**Auth required**: Yes (admin only)

**Response** (200 OK):

```json
{
  "backups": [
    {
      "filename": "cornerstone-backup-2026-03-22T020000Z.tar.gz",
      "createdAt": "2026-03-22T02:00:00.000Z",
      "sizeBytes": 1234567
    }
  ]
}
```

**Error responses**:

| Status | Code        | Condition      |
| ------ | ----------- | -------------- |
| 403    | `FORBIDDEN` | Non-admin user |

---

### `GET /api/backups/scheduler-status`

Returns the automatic backup scheduler's status: whether it is enabled, the outcome of its most recent run, and its next scheduled run times.

**Auth required**: Yes (admin only)

**Response** (200 OK):

```json
{
  "scheduler": {
    "enabled": true,
    "lastRun": {
      "timestamp": "2026-03-22T02:00:00.000Z",
      "success": true
    },
    "nextRuns": ["2026-03-23T02:00:00.000Z", "2026-03-24T02:00:00.000Z"]
  }
}
```

When scheduler is disabled (no valid `BACKUP_CADENCE`):

```json
{
  "scheduler": {
    "enabled": false,
    "lastRun": null,
    "nextRuns": []
  }
}
```

**Error responses**:

| Status | Code        | Condition      |
| ------ | ----------- | -------------- |
| 403    | `FORBIDDEN` | Non-admin user |

---

### `POST /api/backups/:filename/restore`

Restore application data from a backup archive. The server will restart after initiating the restore.

**Auth required**: Yes (admin only)

**Path parameters**:

| Parameter  | Type   | Description             |
| ---------- | ------ | ----------------------- |
| `filename` | string | Backup archive filename |

**Response** (202 Accepted):

```json
{
  "message": "Restore initiated. Server is restarting."
}
```

**Restore process**: The request is validated before any reply is sent: the filename must match the backup naming pattern, no other backup or restore may hold the operation lock, and the archive must pass a read-access check (`fs.access` with `R_OK`), so a file that exists but cannot be read is rejected here. Every error in the table below is returned at this stage, and on any of them nothing has changed. Only after validation passes does the server take the operation lock and reply `202`. The rest runs asynchronously and cannot reach the client, because the `202` has already been sent ([ADR-037](ADR-037-Backup-Archive-Format-And-In-Place-Restore)). First the archive's headers are pre-checked without extracting anything: an archive with more than 1,000,000 entries, or whose declared extracted size (plus per-entry and safety margins) exceeds the free space on the data volume, is rejected and logged like any other failure at this stage. Then the archive is extracted into a staging directory **inside** the app data directory and the staged database is validated (integrity check, `_migrations` table present, migration level not newer than the running code) while the live database stays open. A rejection at this stage (corrupt or unsafe archive, too many entries or not enough free disk space, invalid manifest, no database, a backup from a newer version) is logged as `RESTORE_FAILED`, the staging directory is removed, the operation lock is released and the server keeps serving the existing data. Then the database connection is closed and the data directory's contents are swapped with same-filesystem renames; the data directory itself is never renamed. On success the previous contents are deleted (no undo copy is kept) and the process exits with code `0`. If the swap fails, it is rolled back, the original data is reinstated and the process exits with code `1`; a crash during the swap is finished or rolled back by startup recovery on the next start. Either way the container's restart policy brings the application back up, so it must be `unless-stopped` or `always` (`on-failure` does not restart after exit code `0`). Restore is a full replacement of the data directory. Archives created before format v2 still restore, preferring their consistent snapshot.

**Error responses**:

| Status | Code                 | Condition                                                                                                       |
| ------ | -------------------- | --------------------------------------------------------------------------------------------------------------- |
| 403    | `FORBIDDEN`          | Non-admin user                                                                                                  |
| 404    | `BACKUP_NOT_FOUND`   | Filename does not match the backup naming pattern (including any path separator), or the archive does not exist |
| 409    | `BACKUP_IN_PROGRESS` | Another backup/restore holds the operation lock                                                                 |
| 500    | `RESTORE_FAILED`     | The archive exists but fails an access (read) check for a reason other than not found                           |

---

### `DELETE /api/backups/:filename`

Delete a specific backup archive.

**Auth required**: Yes (admin only)

**Path parameters**:

| Parameter  | Type   | Description             |
| ---------- | ------ | ----------------------- |
| `filename` | string | Backup archive filename |

**Response**: 204 No Content

**Error responses**:

| Status | Code               | Condition                              |
| ------ | ------------------ | -------------------------------------- |
| 403    | `FORBIDDEN`        | Non-admin user                         |
| 404    | `BACKUP_NOT_FOUND` | Archive file does not exist or invalid |

---

### Backup Type Definitions

```typescript
interface BackupMeta {
  filename: string; // e.g., "cornerstone-backup-2026-03-22T020000Z.tar.gz"
  createdAt: string; // ISO 8601 UTC timestamp
  sizeBytes: number; // Archive file size in bytes
}

interface BackupResponse {
  backup: BackupMeta;
}

interface BackupListResponse {
  backups: BackupMeta[];
}

interface RestoreInitiatedResponse {
  message: string;
}

interface BackupSchedulerLastRun {
  timestamp: string; // ISO 8601 UTC timestamp
  success: boolean; // true if the most recent run completed successfully
}

interface BackupSchedulerStatus {
  enabled: boolean; // Whether the automatic scheduler is currently active
  lastRun: BackupSchedulerLastRun | null; // Outcome of most recent run, or null if none
  nextRuns: string[]; // Upcoming scheduled run times (ISO 8601 UTC), ascending order; empty when disabled
}

interface BackupSchedulerStatusResponse {
  scheduler: BackupSchedulerStatus;
}
```

### Configuration

| Variable           | Default    | Description                                                             |
| ------------------ | ---------- | ----------------------------------------------------------------------- |
| `BACKUP_DIR`       | `/backups` | Backup destination directory (must not be app data dir or subdirectory) |
| `BACKUP_CADENCE`   | (none)     | Cron expression for automatic backups (e.g., `0 2 * * *`)               |
| `BACKUP_RETENTION` | (none)     | Maximum number of backup archives to retain                             |

---

## EPIC-21 (UX restructure): Planned contracts

> **Status: Planned — EPIC-21 (UX restructure, [#2190](https://github.com/steilerDev/cornerstone/issues/2190)). Only the entries marked "Implemented" (1, 2, 4, 5, 6, 7, 9, 11, 17, 19, 20, 21, 22, 23, 24, the list-count part of 10, and the `attention.snoozed` and `home.*` keys and migration 0048 of 18) exist; entries marked "Specified" are designed for a story in progress; the rest do not exist yet.** Each entry
> is replaced by its final, implemented specification in the story that ships it (and the "Planned" marker
> removed). Story ids are the plan's ids (`plan/restructure`); the matching GitHub issue numbers are on
> the EPIC-21 epic. Design records: [ADR-038](ADR-038-Information-Architecture-v2) (routes, navigation),
> [ADR-039](ADR-039-One-Money-Service) (money figures), [ADR-040](ADR-040-System-Events) (History).
>
> **🔒 Security review** marks entries that read or write household data; the security-engineer reviews
> the PR that implements them.
>
> All entries follow the [Conventions](#conventions): session auth (`401 UNAUTHORIZED` without a valid
> session, omitted from the tables below), the standard error shape, offset pagination (ADR-012) where a
> list is paginated, camelCase JSON, ISO dates (`YYYY-MM-DD`) and ISO timestamps. Money amounts are
> numbers in the configured currency, gross, rounded to cents. No entry needs a schema change (Q3);
> ADR-040 adds one **data-only** migration (contract 17), and contract 18 another (0048, #2230).

| #   | Contract                                                         | Kind              | Plan story        | 🔒  |
| --- | ---------------------------------------------------------------- | ----------------- | ----------------- | --- |
| 1   | `GET /api/attention` + Not-now endpoints — implemented (#2229)   | new endpoints     | 3.2               | yes |
| 2   | Money-service fields on `GET /api/budget/overview` and `/breakdown` — implemented (#2228) | additive fields | 3.1 | yes |
| 2a  | `PUT /api/subsidy-programs/:id/items` (grant-side linking)       | new endpoint      | 4.10              | yes |
| 3   | `POST /api/schedule` with `overrides`                            | additive request  | 5.3               | yes |
| 4   | Timeline and work-item lists: `isLate`, planned vs projected dates | additive fields + engine semantics | 0.8 | yes |
| 5   | Diary entry rules — implemented (#2220), see [Diary Endpoints](#diary-endpoints) | changed validation + new lookup | 2.1 | yes |
| 6   | `GET /api/search` (command search) — implemented (#2210)         | new endpoint      | 1.4               | yes |
| 7   | `PATCH /api/photos/tags` (bulk area/orientation tags) — implemented (#2226) | new endpoint | 2.7 | yes |
| 8   | Companies list fields on `GET /api/vendors` (1.7 part specified, #2213) | additive fields | 1.7, 4.12 | yes |
| 9   | `GET /api/settings/integrations` (admin) — implemented (#2217)    | new endpoint      | 1.10              | yes |
| 10  | Area counts (1.11 part implemented, #2218) and `GET /api/areas/:id/summary` | additive + new | 1.11, 5.7 | yes |
| 11  | Status Undo by snapshot (`undo` token, `POST /api/undo/:token`) — implemented (#2209); area delete Undo implemented (#2218); photo delete Undo implemented (#2221); photo tag Undo implemented (#2226) | additive + new | 1.3, 1.11 | yes |
| 12  | `GET /api/diary-entries/related` (derived Site diary)            | new endpoint      | 4.12, 5.4, 5.5    | yes |
| 13  | `GET /api/vendors/:id/relations`                                 | new endpoint      | 4.12              | yes |
| 14  | `POST /api/source-reports/batches/:batchId/revert`               | new endpoint      | 4.11              | yes |
| 15  | `GET /api/paperless/documents/:id/prefill`                       | new endpoint      | 4.9               | yes |
| 16  | `expectedCost` on `GET /api/work-items`                          | additive field    | 5.1               | yes |
| 17  | `GET /api/history` + event metadata + backfill migration — implemented (#2223, #2224) | new endpoint + data migration | 2.4, 2.5 | yes |
| 18  | Preference keys: "Not now" (`attention.snoozed` implemented, #2229), Home keys + migration 0048 (implemented, #2230), migrated column ids | new keys + data migration | 3.2, 3.3, 5.1 | yes |
| 19  | `GET /api/delete-impact/:entityType/:id` (delete counts for ConfirmDialog) — implemented (#2209) | new endpoint | 1.3 | yes |
| 20  | `entriesLanguage` on `GET`/`PATCH /api/settings` — implemented (#2215), see [Household Settings](#household-settings) | additive field | 1.9 | no |
| 21  | `PATCH …/reorder` for budget categories, household item categories, orientations — implemented (#2215); areas implemented (#2218), see [Reference List Reorder](#reference-list-reorder) | new endpoints | 1.9 | yes |
| 22  | `lockedUntil` on `GET /api/users` (admin callers) — implemented (#2219), see [GET /api/users](#get-apiusers) | additive field | 1.12 | yes |
| 23  | Site diary list fields and filters (`thumbnails`, `photoAreas`, `areaId`, `vendorId`, `GET /api/diary-entries/filter-options`) — implemented (#2225), see [Diary Endpoints](#diary-endpoints) | additive fields + new endpoint | 2.6 | yes |
| 24  | `GET /api/home/week`, `/pulse`, `/setup` (Home aggregates) — implemented (#2230) | new endpoints | 3.3 | yes |

Contract 2a is not in the plan's list of 18; it is the API half of §2.0 #15 ("a grant lists its eligible
tasks and purchases", linked from the grant page) and is added here so story 4.10 has a contract.
Contracts 20 and 21 are not in the plan's list either; story 1.9 (#2215) added them for "Language of
your entries" and for saving a list order atomically (orchestrator decisions 2 and 7 on #2215).
Contract 19 is not in the plan's list either; story 1.3 (#2209) added it because a DELETE response cannot
inform a confirmation dialog before the user confirms, and the dialog's counts must match the server.
Contract 22 is not in the plan's list either; story 1.12 (#2219) needs the lock state for the Users list.
Contract 23 is not in the plan's list either; story 2.6 (#2225) needs thumbnails and photo areas on the
list rows and the Filters sheet's sources (types in use, areas on diary photos, companies used). No schema
change (Q3): every field is derived from `photos`, `areas`, `vendors` and the entries' `metadata`.
Contract 24 is not in the plan's list either; story 3.3 (#2230) needs the dated items of the next three
weeks, the Pulse figures and the set-up state, which no existing endpoint returns in one place. It reads
only what contracts 1, 2 and 4 already compute (no schema change).

---

### 1. `GET /api/attention` and "Not now" — Implemented (#2229, story 3.2) 🔒

Computes the Home "Needs attention" and "Tidy up" rows, the standing figures, the This-week critical line
and the attention count, in one place (wiki Architecture › Attention service). Read-only apart from the
caller's own "Not now" snoozes; no schema change, no migration. Rows are **complete** (never sampled, no
limit) and carry **no UI words**: ids, stored values, dates, amounts and counts only. The client (story
3.3) renders the sentence and the tier label in the UI language, as for system events (ADR-040).

**Auth:** session required (`401 UNAUTHORIZED`), member or admin alike. Rows are household-wide (every
user sees the same rows); only "Not now" is per user.

#### `GET /api/attention`

**Query:** `includeSnoozed` (boolean, default `false`) — also return the caller's snoozed rows, flagged
with `snoozedUntil`. Unknown query keys are stripped (Fastify's AJV `removeAdditional`, repo-wide), not
rejected. Before computing, the route runs `ensureDailyReschedule`, so tasks and purchases carry that
day's rescheduled dates and stored purchase late flags (N10 applies the same purchase Late predicate
itself).

**Response 200 — `AttentionResponse`** (synthetic example):

```json
{
  "today": "2026-03-10",
  "count": 2,
  "snoozedCount": 1,
  "rows": [
    {
      "key": "N1:work_item:wi-1",
      "rule": "N1",
      "tier": "late",
      "severity": "red",
      "subject": { "type": "work_item", "id": "wi-1", "label": "Task A",
                   "area": { "id": "a-2", "name": "Ground floor", "color": null,
                             "ancestors": [{ "id": "a-1", "name": "Building", "color": null }] } },
      "date": "2026-03-05",
      "amount": null,
      "holdsUp": { "count": 3, "startingWithin14Days": 2 },
      "params": { "rule": "N1", "plannedEndDate": "2026-03-05", "projectedEndDate": "2026-03-10",
                  "daysLate": 5, "companyName": "Company A" },
      "actions": ["mark_done", "reschedule"],
      "link": { "route": "workItem", "params": { "id": "wi-1" }, "query": {} },
      "snoozedUntil": null
    },
    {
      "key": "N4:progress_payment:dep-3",
      "rule": "N4",
      "tier": "overdue",
      "severity": "red",
      "subject": { "type": "progress_payment", "id": "dep-3", "label": "INV-0042", "area": null },
      "date": "2026-03-01",
      "amount": 1200,
      "holdsUp": null,
      "params": { "rule": "N4", "recordKind": "invoice", "paymentKind": "progress", "invoiceId": "inv-4",
                  "companyId": "v-2", "invoiceNumber": "INV-0042", "companyName": "Company B", "invoiceDate": "2026-02-01",
                  "dueDate": "2026-03-01", "dueInDays": -9, "daysOpen": 37 },
      "actions": ["mark_paid"],
      "link": { "route": "invoice", "params": { "id": "inv-4" }, "query": { "payment": "dep-3" } },
      "snoozedUntil": null
    }
  ],
  "tidyUp": [
    { "key": "H2:invoice:inv-9", "rule": "H2", "tier": "tidy", "severity": "none",
      "subject": { "type": "invoice", "id": "inv-9", "label": "Q-0007", "area": null },
      "date": "2026-02-20", "amount": 120.5, "holdsUp": null,
      "params": { "rule": "H2", "recordKind": "offer", "invoiceNumber": "Q-0007",
                  "companyName": "Company C", "invoiceAmount": 800 },
      "actions": ["split"],
      "link": { "route": "invoice", "params": { "id": "inv-9" }, "query": {} },
      "snoozedUntil": null }
  ],
  "standing": [
    { "key": "S1:budget_source:src-2", "rule": "S1",
      "subject": { "type": "budget_source", "id": "src-2", "label": "Loan B", "area": null },
      "amount": 4900, "params": { "rule": "S1", "allocated": 5000, "sourceAmount": 100 },
      "link": { "route": "budgetSources", "params": {}, "query": {} } }
  ],
  "criticalLine": { "workItemId": "wi-7", "label": "Task B", "area": null, "mustEndBy": "2026-03-20",
                    "daysLeft": 10, "level": "warning", "criticalCount": 4 },
  "catchUp": null
}
```

| Field | Rule |
| --- | --- |
| `today` | The server's UTC date for this computation — the same "today" the scheduling engine uses (`todayUtc()`, exported from `schedulingEngine.ts`). Every day count uses it. |
| `count` | Entries of `rows` with `snoozedUntil === null`; a grouped N2 row counts 1. The badge, the Home heading and the browser title use it. |
| `snoozedCount` | Rows (N and H) hidden by the caller's live snoozes, always computed (also with `includeSnoozed=false`). A snoozed N2 group counts 1. |
| `rows` | Needs-attention rows (N1–N6, N8–N12), ordered (see Ordering). Snoozed rows are omitted unless `includeSnoozed=true`, then included with `snoozedUntil` set. |
| `tidyUp` | Chores H1, H2, H4: same row shape, `tier: "tidy"`, `severity: "none"`, `holdsUp: null`. Never counted in `count`. |
| `standing` | S1 only: funding sources with `overAllocated > 0` from the money service (`MoneySummary.sources[]`). Never counted, never snoozable, no actions; shown on Money only. |
| `key` | `<rule>:<subjectType>:<subjectId>` (see Row keys); the "Not now" key. |
| `rule` / `tier` / `severity` | From the shared tuples `ATTENTION_RULES`, `ATTENTION_TIERS` (`late` · `overdue` · `due` · `ready` · `follow_up` · `tidy`) and `ATTENTION_SEVERITIES` (`red` · `amber` · `none`). The tier is the text label; never colour alone. |
| `subject` | `{ type, id, label, area }`: `type` from `ATTENTION_SUBJECT_TYPES`; `label` is the record's own name, title or number (`null` when it has none, and for a group); `area` is an `AreaSummary` (with ancestors) for tasks and purchases, else `null`. |
| `date` / `amount` | Per rule (table below). Amounts are major units, gross, rounded to cents. |
| `holdsUp` | N1, N2, a grouped N2 (the union of its members' sets) **and N3** (a milestone holds up the tasks that wait for it). `null` for every other rule. Defined once (`computeHoldsUp`, below). |
| `params` | Discriminated by `params.rule` (`AttentionParams` in `shared/src/types/attention.ts`). Record facts only (see Facts, not blame). |
| `actions` | 0–2 of `ATTENTION_ACTIONS`, fixed per rule (table below); each maps to an existing write endpoint. A grouped N2 row has none (`[]`). "Not now" is implicit for every `rows`/`tidyUp` entry and is not listed. |
| `link` | `{ route, params, query }`: a route id from `ATTENTION_LINK_ROUTES` (declared `satisfies readonly ServedRouteId[]`, so only served routes compile) plus its params; the client builds the URL with `routeUrl(link.route, link.params, link.query)`. Never a path string. |
| `snoozedUntil` | `null`, or the snooze end date for a snoozed row returned with `includeSnoozed=true`. |
| `criticalLine` | See Critical line; `null` when no unfinished critical-path task has an end date, or the graph has a cycle. |
| `catchUp` | `{ lateTaskCount }` when the not-snoozed late tasks (N1 rows plus N2 tasks, individual or inside a live group) number 3 or more; else `null`. |

**Rules** (T = `today`; "task" = a `work_items` row; projection fields come from **one**
`projectSchedule(loadScheduleGraph(db), T)` call; "late" for tasks is exactly contract 4's `isLate`):

| Rule | Tier · severity | Predicate | `date` | `amount` | Actions | Link |
| --- | --- | --- | --- | --- | --- | --- |
| **N1** Task late to finish | `late` · red | `status = 'in_progress'` and projection `isLate` (no actual end, planned end < T). | planned end | null | `mark_done`, `reschedule` | `workItem {id}` |
| **N2** Task late to start | `late` · red | `status = 'not_started'`, projection `isLate` (planned start < T), and **not folded**: folded when an unfinished direct predecessor is late or held up (`isLate \|\| isHeldUp`). Direct predecessors = work-item predecessors plus, for each milestone the task waits for, that milestone's contributors — a reached milestone no longer gates, so it never folds a late task. A folded task gets no row (it is inside its predecessor's `holdsUp`). **Grouping:** after folding and after removing snoozed N2 rows, 4 or more N2 rows with the same planned start become one row: key `N2:group:<date>`, `subject {type:'group', id:<date>, label:null, area:null}`, `params.items[]`, `holdsUp` = union, `actions: []`. With `includeSnoozed=true`, individually snoozed N2 rows stay individual (flagged) and are not grouped. | planned start | null | `start`, `reschedule` (group: none) | `workItem {id}`; group → `workItems` |
| **N3** Late milestone | `late` · red | Not reached (`isCompleted` false and `completedAt` null) and (`targetDate < T` or projection milestone `isLate`). Milestones are read from the schedule graph (`graph.milestones`, the same `loadScheduleGraph` call); one row per milestone, never derived from `milestone_delay` events. | target date | null | `change_target`, `open` | `milestone {id}` |
| **N4** Payment overdue | `overdue` · red | An open-payment item (below) with `dueDate < T`. | due date | item amount | `mark_paid` | final → `invoice {id}`; progress → `invoice {id: invoiceId}`, query `{ payment: depositId }` |
| **N5** Payment due soon | `due` · amber | Open-payment item with `T <= dueDate <= T+7`. | due date | item amount | `mark_paid` | as N4 |
| **N6** Long unpaid | `due` · amber | Open-payment item of kind `final` on a `pending` invoice, no due date, `invoiceDate <= T−30`. | invoice date | item amount | `mark_paid` | `invoice {id}` |
| **N8** Ready to submit | `ready` · amber | Funding source of type `bank_loan` or `credit_line` with `readyToSubmit.count > 0` and `.amount > 0` (the money service's figure, the bank report's draw-down set). One row per source. | null | `readyToSubmit.amount` | `prepare_bank_report` | `bankReport`, query `{ sourceId }` |
| **N9** Offer due | `follow_up` · amber | An offer — an `invoices` row with `status = 'quotation'` (not converted) — with a due date `<= T+7` (past dates included). | due date | offer amount | `open`, `convert` | `invoice {id}` |
| **N10** Delivery due or late | late: `late` · red; due: `due` · amber | Purchase not arrived and no actual delivery date. **Late** (red) = `isPurchaseLate` (`server/src/services/shared/purchaseLate.ts`), the one purchase Late definition: planned date `latest_delivery_date ?? earliest_delivery_date` < T. The daily reschedule stores the same predicate in `household_items.is_late`, so the Purchases badge, the timeline and Home agree. **Due** (amber) = not late and any of `target_delivery_date`, `earliest_delivery_date`, `latest_delivery_date` lies in T…T+7. `params.isLate` = late; `params.dueInDays` = row date − T (a number). | `latest ?? earliest ?? target` delivery date | null | `mark_delivered` | `householdItem {id}` |
| **N11** Grant deadline | `follow_up` · amber | `application_status IN ('eligible','applied')` and `T <= application_deadline <= T+14` (a passed deadline is no row). | deadline | null | `open` | `budgetSubsidies` (interim while route `grant` is `planned`) |
| **N12** Open defect | `follow_up` · amber | `entry_type = 'issue' AND status = 'saved' AND is_automatic = 0`, metadata `resolutionStatus` `open`, `in_progress` or missing (reported as `open`; read behind `json_valid`). | entry date | null | `open` | `diaryEntry {id}` |
| **H1** Unfinished log | `tidy` · none | Draft entry, `is_automatic = 0`, `updated_at` more than 24 h before the instant `today` was taken from. | entry date | null | `continue`, `discard` | `diaryEntryEdit {id}` |
| **H2** Not fully split | `tidy` · none | Invoice or offer (any status) whose unsplit remainder is at least 1.00 — the money engine's per-record "not yet split" (`MoneyResult.notYetSplitByInvoice`, cents). | invoice date | remainder | `split` | `invoice {id}` |
| **H4** Ended, not marked done | `tidy` · none | `status = 'in_progress'` and `actual_end_date < T` (disjoint from N1). | actual end | null | `mark_done` | `workItem {id}` |
| **S1** Over-allocated (standing) | — | `sources[i].overAllocated > 0`. | — | `overAllocated` | none | `budgetSources` (interim while `fundingSource` is `planned`) |

**Not rows (by decision):** no `H3` and nothing about photos (`photos` is never read; §2.0 #24); no "over
budget" row (Home's Pulse carries it); no grant-at-maximum row; `N7` does not exist; and **no system-event
rows** — the service reads objects, never `diary_entries` with `is_automatic = 1` (see the ADR-040
Deviation Log entry of 2026-10-20). Offers are not a separate table: "offer" means an `invoices` row with status `quotation`, and
`params.recordKind` (`offer` · `invoice`) on N4–N6 and H2 tells them apart.

**Open-payment items (N4–N6)** come from the money service (`listOpenPayments(db)` →
`computeOpenPaymentItems`, the per-due-date decomposition of `computeOpenAmounts`, integer cents): a
`final` item for a `pending` invoice with a residual `amount − Σ non-refund entries > 0` (due date = the
invoice's), and a `progress` item for every pending non-refund entry on an invoice of any status (offers
included; due date = the entry's). Pending refunds produce no item. Per invoice the items sum to
`computeOpenAmounts`, so all items sum to `MoneySummary.stillToPay`. N4–N6 `params.companyId` (#2230) is the
invoice's `vendor_id` (`OpenPaymentItem.vendorId`): the `:vendorId` that Mark paid needs for
`PATCH /api/vendors/:vendorId/invoices/:id`. It follows `invoiceId`; `companyName` stays the display name.

**Holds up** — `computeHoldsUp(index, subjectNodeId, ctx)` in `server/src/services/shared/holdsUp.ts` is the
**only** definition. Breadth-first over the schedule graph's successor edges from the subject, not entering
completed tasks or reached milestones, passing through unreached milestone nodes (milestone gates); cycle-safe.
`count` = visited unfinished work items (never milestones, never the subject); `startingWithin14Days` = those
not started whose planned start (`start_date ?? projectedStartDate`) is on or before T+14 (past starts
included). A group uses `summarizeHoldsUp` on the union of its members' sets. **The task page (story 5.2)
and the Reschedule preview (story 5.3, contract 3) must call `computeHoldsUp`; no surface counts its own.**
Callers today: the attention rows and `GET /api/timeline` `holdsUp` (#2232, the Schedule and Calendar tooltips).

**Held up by** — `heldUpCauseOf(index, workItemId, projection)` (same module, #2230) returns the unfinished
direct predecessor (a real predecessor, or a contributor of an unreached milestone gate) that is late or held
up, choosing the latest `projectedEndDate` (null last), ties by id ascending; `null` when there is none. N2
folding is `isFoldedLateStart` = `heldUpCauseOf(…) !== null`, and Home's "Waits for" line (contract 24,
`heldUpBy`) calls the same function, so folding and "Waits for" share one definition.

**Critical line** — the former Critical Path card's rule, computed on the server: among
`projection.criticalPath` tasks not completed with a shown end (`actual_end_date ?? projectedEndDate`), the
earliest end; on a tie, the first such task in stored order (`ORDER BY rowid`), the card's tie-break. `mustEndBy` = that end; `daysLeft` = `mustEndBy − T`; `criticalCount` =
`criticalPath.length`; `level` (`CRITICAL_LINE_LEVELS`): `overdue` if `daysLeft < 0`, `critical` if `< 7`,
`warning` if `<= 14`, else `on_track`.

**Ordering:** `rows` — `red` before `amber`, then `holdsUp.count` descending (null = 0), then `date`
ascending (null last), then rule order in `ATTENTION_RULES`, then `key` (total order). `tidyUp` — `date`
ascending (null last), rule order, key. `standing` — amount descending, key. A group's `params.items` —
holds-up count descending, then label, then id.

**Facts, not blame:** `params` carry stored statuses, dates, signed day counts, amounts, the record's own
name or number, and the record's **company** name (a task's assigned company, an invoice's or purchase's
vendor) as an attribute. Never a user name, user id, e-mail or role, and never a field saying who should
act. The client shows the company as an attribute ("· Company A"), never as the subject of a verb.

**Errors:** `500 INTERNAL_ERROR` only (plus `401`).

#### Row keys

`<rule>:<subjectType>:<subjectId>`, e.g. `N1:work_item:<id>`, `N3:milestone:12`, `N4:invoice:<id>`,
`N4:progress_payment:<depositId>`, `N8:budget_source:<id>`, `N2:group:2026-03-02` (group id = the shared
planned start), `H1:diary_entry:<id>`. Pattern (`ATTENTION_ROW_KEY_PATTERN`, with `attentionRowKey()` and
`isAttentionRowKey()` in `@cornerstone/shared`):

```
^(?:N(?:[1-6]|8|9|1[0-2])|H[124]):(?:work_item|milestone|invoice|progress_payment|household_item|budget_source|subsidy_program|diary_entry|group):[A-Za-z0-9._-]{1,64}$
```

A key carries its rule, so a payment that moves from N5 (due soon) to N4 (overdue) is a new key and shows
again; N10 keeps its key when it turns late. `S1` keys are not snoozable (the pattern rejects them).

#### `POST /api/attention/not-now`

Body `{ "key": "<row key>" }` (`key` required, string, at most 100 characters, matches the pattern).
Snoozes the key for the caller until `today + 7` (`ATTENTION_NOT_NOW_DAYS`); re-snoozing resets it. The key
need not currently be a row (no existence oracle; rows are household-wide anyway).

**Response 200:** `{ "key": "N1:work_item:wi-1", "snoozedUntil": "2026-03-17" }`.

**Errors:** `400 VALIDATION_ERROR` (missing or invalid `key`). The body schema sets
`additionalProperties: false`, which with the repo-wide AJV `removeAdditional` strips unknown properties
rather than rejecting them.

#### `DELETE /api/attention/not-now/:key`

Removes the caller's snooze for `key` (the Undo of "Not now"). Idempotent: **204** whether or not it was
snoozed. **Errors:** `400 VALIDATION_ERROR` when `:key` does not match the pattern.

**Storage:** the caller's `attention.snoozed` preference (contract 18). Every write (POST, DELETE) runs read →
prune → modify → write in **one** `db.transaction` on the caller's row only: entries with `until <= today`
are dropped; then, while the value would exceed 500 entries (`ATTENTION_SNOOZE_MAX_KEYS`) or 16 KB of JSON
(`ATTENTION_SNOOZE_MAX_BYTES`), whichever is reached first, the entry with the earliest `until` (ties: key
ascending) is evicted — the entry being added is never evicted; a write that leaves `{}` deletes the
preference row.
A snooze is live while `today < until` (exclusive: a snooze made on day D shows the row again on D + 7).
Reads are lenient: a missing row, unparsable JSON, a non-object value, or entries with a bad key or date
are ignored, never a 500.

**Additions to the planned entry:** `link` (route id + params), `standing` (S1), `snoozedCount`, `holdsUp`
on N3, `catchUp: null` instead of an absent field, `criticalLine.level`, `subject.area` (an `AreaSummary`)
instead of `areaPath`, `params` discriminated by `rule`, and the two Not-now endpoints.

---

### 2. Money-service fields — Implemented (#2228, story 3.1) 🔒

The money service (ADR-039, `server/src/services/moneyService.ts` over the pure engine
`server/src/services/shared/moneyEngine.ts`) computes every money figure once per request. Its HTTP
surface is additive:

- `GET /api/budget/overview` returns `{ overview, money }`: `money` is a `MoneySummary` (below). The
  existing `overview` fields stay; their **grant-derived** fields now come from the money service (see
  [Budget Overview Response Shape](#budget-overview-response-shape)).
- `GET /api/budget/breakdown` returns `breakdown.money`, a `BreakdownMoney` (below), always unfiltered
  (see [Budget Breakdown Response Shape](#budget-breakdown-response-shape)).
- `GET /api/work-items/:workItemId/subsidy-payback` and `GET /api/household-items/:householdItemId/subsidy-payback`
  gain `counted`, `expectedPayback` and `expectedTotalPayback` and are computed by the engine.
- `GET /api/household-items` (list and detail) `budgetSummary.subsidyReduction` is the item's counted
  expected-scenario grant share.

No new route, query parameter, error code or schema change. Types live in `shared/src/types/money.ts`.

```typescript
/** Item types of a cost line. Runtime source of truth for the union. */
export const MONEY_ITEM_TYPES = ['work_items', 'household_items'] as const;
export type MoneyItemType = (typeof MONEY_ITEM_TYPES)[number];

/** A money figure in the three scenarios (ADR-039 §2). Fields name scenarios, not an order. */
interface MoneyRange {
  expected: number;
  best: number;
  worst: number;
}

interface LeftToSpend extends MoneyRange {
  /** Strict rule: over_budget iff expected < 0; null without an active funding source or a cost. */
  verdict: BudgetVerdict | null; // BUDGET_VERDICTS = ['on_budget', 'over_budget']
}

interface NotYetSplit {
  amount: number;
  recordCount: number;
}

interface ReadyToSubmit {
  count: number;
  amount: number;
}

interface MoneyRecordTotals {
  count: number;
  amount: number;
  paid: number;
  stillToPay: number;
}

interface MoneyOfferTotals extends MoneyRecordTotals {
  remainingOnOffer: number;
}

interface MoneyCostFigures {
  expectedCost: MoneyRange;
  expectedGrants: MoneyRange;
  afterGrants: MoneyRange;
}

interface MoneyAreaFigures extends MoneyCostFigures {
  /** null = items without an area and orphan lines */
  areaId: string | null;
}

interface MoneySourceFigures {
  id: string;
  name: string;
  sourceType: BudgetSourceType;
  status: BudgetSourceStatus;
  isDiscretionary: boolean;
  amount: number;
  allocated: number;
  unallocated: number;
  overAllocated: number;
  paid: number;
  submitted: number;
  readyToSubmit: ReadyToSubmit;
}

interface MoneyGrantFigures {
  id: string;
  name: string;
  /** never 'rejected' */
  status: SubsidyApplicationStatus;
  reductionType: SubsidyReductionType;
  /** reduction_value: percent for 'percentage', amount per linked item for legacy 'fixed' */
  rate: number;
  /** maximum_amount: eligible-costs cap (percentage) / payout cap (fixed) */
  eligibleCostCap: number | null;
  eligibleItemCount: number;
  eligibleCost: MoneyRange;
  uncappedPayout: MoneyRange;
  expected: MoneyRange;
  capped: boolean;
  /** true for approved / received */
  counted: boolean;
}

interface MoneySummary {
  leftToSpend: LeftToSpend;
  fundingTotal: number;
  activeSourceCount: number;
  expectedCost: MoneyRange;
  expectedGrants: MoneyRange;
  possibleGrants: MoneyRange;
  afterGrants: MoneyRange;
  paid: number;
  stillToPay: number;
  /** Records (offers + invoices) with something still to pay (#2230). */
  stillToPayCount: number;
  notYetPaid: MoneyRange;
  notYetSplit: NotYetSplit;
  readyToSubmit: ReadyToSubmit;
  records: { offers: MoneyOfferTotals; invoices: MoneyRecordTotals };
  sources: MoneySourceFigures[];
  grants: MoneyGrantFigures[];
  byType: Record<MoneyItemType, MoneyCostFigures>;
  byArea: MoneyAreaFigures[];
}

/** Unfiltered per-item money of the breakdown (same run as MoneySummary). */
interface BreakdownMoney {
  /** keyed by work item id; every work item with at least one line */
  workItems: Record<string, MoneyCostFigures>;
  /** keyed by household item id; every household item with at least one line */
  householdItems: Record<string, MoneyCostFigures>;
  /** work-item lines without a work item (ADR-030) */
  orphanLines: MoneyCostFigures;
  notYetSplit: NotYetSplit;
}
```

**Example** (`GET /api/budget/overview`; synthetic amounts; `sources`, `grants` and `byArea` are
shortened, so they do not add up to the totals):

```json
{
  "overview": { "...legacy fields...": "see Budget Overview Response Shape" },
  "money": {
    "leftToSpend": { "expected": -1200, "best": 9000, "worst": -11000, "verdict": "over_budget" },
    "fundingTotal": 500000,
    "activeSourceCount": 2,
    "expectedCost": { "expected": 541200, "best": 530500, "worst": 551900 },
    "expectedGrants": { "expected": 40000, "best": 39500, "worst": 40900 },
    "possibleGrants": { "expected": 5000, "best": 4800, "worst": 5200 },
    "afterGrants": { "expected": 501200, "best": 491000, "worst": 511000 },
    "paid": 180000,
    "stillToPay": 20000,
    "stillToPayCount": 4,
    "notYetPaid": { "expected": 361200, "best": 350500, "worst": 371900 },
    "notYetSplit": { "amount": 900, "recordCount": 2 },
    "readyToSubmit": { "count": 1, "amount": 12000 },
    "records": {
      "offers": { "count": 3, "amount": 90000, "paid": 15000, "stillToPay": 0, "remainingOnOffer": 75000 },
      "invoices": { "count": 12, "amount": 185000, "paid": 165000, "stillToPay": 20000 }
    },
    "sources": [
      { "id": "bs-1", "name": "Loan A", "sourceType": "bank_loan", "status": "active",
        "isDiscretionary": false, "amount": 200000, "allocated": 250000, "unallocated": 0,
        "overAllocated": 50000, "paid": 140000, "submitted": 130000,
        "readyToSubmit": { "count": 1, "amount": 12000 } }
    ],
    "grants": [
      { "id": "sp-1", "name": "Grant A", "status": "approved", "reductionType": "percentage", "rate": 20,
        "eligibleCostCap": 60000, "eligibleItemCount": 4,
        "eligibleCost": { "expected": 70000, "best": 63000, "worst": 77000 },
        "uncappedPayout": { "expected": 14000, "best": 12600, "worst": 15400 },
        "expected": { "expected": 12000, "best": 12000, "worst": 12000 },
        "capped": true, "counted": true },
      { "id": "sp-3", "name": "Grant C", "status": "applied", "reductionType": "percentage", "rate": 10,
        "eligibleCostCap": null, "eligibleItemCount": 2,
        "eligibleCost": { "expected": 50000, "best": 48000, "worst": 52000 },
        "uncappedPayout": { "expected": 5000, "best": 4800, "worst": 5200 },
        "expected": { "expected": 5000, "best": 4800, "worst": 5200 },
        "capped": false, "counted": false }
    ],
    "byType": {
      "work_items": {
        "expectedCost": { "expected": 490300, "best": 480000, "worst": 500600 },
        "expectedGrants": { "expected": 38000, "best": 37600, "worst": 38800 },
        "afterGrants": { "expected": 452300, "best": 442400, "worst": 461800 }
      },
      "household_items": {
        "expectedCost": { "expected": 50000, "best": 49600, "worst": 50400 },
        "expectedGrants": { "expected": 2000, "best": 1900, "worst": 2100 },
        "afterGrants": { "expected": 48000, "best": 47700, "worst": 48300 }
      }
    },
    "byArea": [
      { "areaId": "ar-1",
        "expectedCost": { "expected": 120000, "best": 114000, "worst": 126000 },
        "expectedGrants": { "expected": 13000, "best": 12800, "worst": 13300 },
        "afterGrants": { "expected": 107000, "best": 101200, "worst": 112700 } },
      { "areaId": null,
        "expectedCost": { "expected": 4000, "best": 3600, "worst": 4400 },
        "expectedGrants": { "expected": 0, "best": 0, "worst": 0 },
        "afterGrants": { "expected": 4000, "best": 3600, "worst": 4400 } }
    ]
  }
}
```

**Rules** (ADR-039 is normative; this table condenses it; # = the formula number of the #2228 spec):

| # | Figure | Rule |
| --- | --- | --- |
| 1 | Units | The engine computes in integer cents (`toCents()`, `Math.round` per margin and rate, integer sums) and returns `cents / 100`. |
| 1 | Lines | Every `work_item_budgets` row (orphans included, ADR-030) and every `household_item_budgets` row. **Linked** = at least one `invoice_budget_lines` row, any status. Unlinked line cost = `effectivePlannedAmount` (net lines × `1 + VAT_RATE`; NULL `includes_vat` = gross). Linked line cost = `Σ itemized_amount`, face value. |
| 1 | `best` / `worst` | Scenarios, not an order: every **unlinked** line at `gross × (1 ∓ margin)` (own ±20%, professional ±10%, quote ±5%, invoice 0%; unknown confidence = own estimate). Linked lines are face value in all three. Grants are recomputed per scenario, so a grant figure's `best` is usually below its `worst`, and a per-item share of a capped grant can have `best` above `worst`. |
| 2 | `notYetSplit` | Per record of all four statuses: `amount − Σ itemized_amount`, counted when ≥ 1.00; over-itemized = 0; refunds never touch cost. `recordCount` = counted records. Same in all scenarios. |
| 3 | `expectedCost` | `Σ line cost + notYetSplit.amount`, per scenario. |
| 4 | Grants | Every non-`rejected` grant is computed. Eligible lines = the lines of its linked work items and household items (`work_item_subsidies`, `household_item_subsidies`) that pass its category filter (no categories = every line; else category in the set, or no category and `includes_no_category_items`). No linked items = 0. **Percentage**: `round(min(eligibleCost, cap) × rate / 100)` (cap only when `maximum_amount` is set). **Legacy fixed**: per linked item, `reduction_value` split equally over its eligible lines (largest remainder, ties by line id), each part capped at the line's cost in the scenario; `uncappedPayout` = Σ of these line-capped parts; payout = `min(uncappedPayout, maximum_amount)` when a cap is set. `eligibleItemCount` counts every linked item. `capped` = `uncappedPayout.worst > expected.worst` (for a fixed grant the per-line cap alone never sets it). `counted` = `approved` or `received`. |
| 4 | `grants[]` | Every non-rejected grant, ordered by name, id. |
| 4 | `expectedGrants` / `possibleGrants` | Σ payouts of counted / not-counted grants, per scenario. Possible grants are never added to any other figure. |
| 5 | Pro rata | A payout is split over its eligible lines by cost, largest remainder in cents (ties by line id), so shares add up exactly; zero eligible cost = equal split. Fixed grants: the payout is split over the lines **weighted by their capped parts** (largest remainder, ties by line id); without a cap each line keeps its capped part. A linked item with no eligible line pays 0. Item, area and type shares sum line shares of **counted** grants. `afterGrants = expectedCost − expectedGrants` at every level. |
| 6 | `fundingTotal`, `activeSourceCount` | Σ `total_amount` and count of `status = 'active'` sources, own funds included. |
| 7 | `leftToSpend` | `fundingTotal + expectedGrants − expectedCost` per scenario. **Strict verdict (§2.0 #23):** `null` when `activeSourceCount = 0` or `expectedCost.expected = 0`; else `over_budget` when `expected < 0` (in cents), else `on_budget`. **No `tight` value.** Invariant `best ≥ expected ≥ worst`. |
| 8 | `paid`, `stillToPay`, `notYetPaid` | Over all invoices with their progress payments: `paid` = paid + claimed of `aggregateInvoiceStatusBreakdown` (residual of paid/claimed records; paid/claimed progress payments on any record, offers included; received refunds negative). `stillToPay` = `computeOpenAmounts(…).openPayable` (the Invoices summary / company balance helper; `claimed` never counts). `stillToPayCount` (#2230) = the offers' plus the invoices' `openPayable.count` (records with an open amount; the two sets are disjoint), so it equals `GET /api/invoices` `summary.openPayable.count` (the Invoices "Open payable" card) by construction. It is on `MoneySummary` only, not on `records.*`. `notYetPaid = expectedCost − paid` per scenario. |
| 8 | `records` | `offers` = records with status `quotation`, `invoices` = `pending`/`paid`/`claimed`: count, Σ amount, and the same two helpers on that subset. `offers.remainingOnOffer` = Σ `max(0, amount − Σ non-refund progress payments)`. Invariant: offers + invoices = project `paid` and `stillToPay`. These are the "by record type" figures. |
| 9 | `sources[]` | Every source, any status, ordered by name, id. `allocated` = Σ expected line cost with that `budget_source_id` (equals the funding source's `usedAmount`); `unallocated = max(0, amount − allocated)`; `overAllocated = max(0, allocated − amount)` (standing condition S1). `paid` / `submitted` = today's Rail A / Rail B claimed + unclaimed / claimed (discretionary rails for own funds). `readyToSubmit` only for `bank_loan` / `credit_line`: exactly the bank report's draw-down set (`getDrawDownSet`, statuses `pending`/`paid`, per-invoice rounding, zero rows dropped); `count` = invoice rows. Every other type is `{ count: 0, amount: 0 }`. |
| 9 | `readyToSubmit` (project) | `count` = distinct invoices across the loan / credit-line sets; `amount` = Σ source amounts. Computed once by `getReadyToSubmit(db)` (#2232), which also feeds `sources[].readyToSubmit` and `GET /api/invoices` `summary.claimable`. |
| 10 | `byType` | The "by item type" figures: `work_items` (orphan lines included) and `household_items`. Invariant: Σ `byType.expectedCost` + `notYetSplit.amount` = `expectedCost`. |
| 10 | `byArea` | One entry per area with at least one line in its subtree (an area counts its own items' lines and all descendants'), depth-first tree order by `sort_order`, `name`, `id`; then an `areaId: null` entry (items without an area, orphan lines) when it has lines. Σ root areas + null entry = Σ `byType`. **No `paid` per area.** |
| 11 | Breakdown filter | `breakdown.money` is always the unfiltered project run (identical to the overview's `money`). The legacy breakdown grant fields come from a second run over the lines that survive `deselectedSources`. |

`BreakdownMoney` maps are keyed by item id; their values, plus `orphanLines` and `notYetSplit`, add up
to `money.byType` and `money.expectedCost`.

**Errors:** `500 INTERNAL_ERROR` only (plus the session `401`). **Security:** read-only aggregate of data
every member and admin already reads; same audience as before; all queries are bound; one fixed set of
queries per request (plus a constant number per funding source).

---

### 2a. `PUT /api/subsidy-programs/:id/items` — Planned (story 4.10) 🔒

Sets the eligible items of a grant from the grant page (replaces the full set; idempotent).

**Request:**

```json
{ "workItemIds": ["wi-1", "wi-2"], "householdItemIds": ["hi-4"] }
```

Both arrays required (may be empty), unique ids, at most 500 each.

**Response 200:** `{ "workItemIds": [...], "householdItemIds": [...], "expected": { "expected": 0, "best": 0, "worst": 0 } }`

**Errors:** `400 VALIDATION_ERROR` (shape, duplicates, an id that does not exist — `details.missingWorkItemIds`,
`details.missingHouseholdItemIds`); `404 NOT_FOUND` (grant). Runs in one transaction over
`work_item_subsidies` / `household_item_subsidies`; the existing per-item endpoints
(`/api/work-items/:id/subsidies`, `/api/household-items/:id/subsidies`) stay.

---

### 3. `POST /api/schedule` with `overrides` — Planned (story 5.3) 🔒

The endpoint stays **read-only** (ADR-014). A new optional field previews not-yet-saved changes:

```json
{
  "mode": "cascade",
  "anchorWorkItemId": "wi-1",
  "overrides": [{ "workItemId": "wi-1", "endDate": "2026-10-30" }, { "workItemId": "wi-2", "durationDays": 5 }]
}
```

| Field | Rule |
| --- | --- |
| `overrides` | Optional, 1–50 entries, unique `workItemId`. Each entry sets at least one of `startDate`, `endDate` (`YYYY-MM-DD`), `durationDays` (integer 0–3650). Applied in memory before the engine runs; nothing is persisted. |

**Response:** unchanged `ScheduleResponse`, plus `impact`: `{ "movedItems": [{ "workItemId", "previousEndDate", "newEndDate", "deltaDays" }], "milestones": [{ "milestoneId", "previousProjectedDate", "newProjectedDate" }] }` — what the preview changes compared with the schedule without overrides (the ReschedulePanel's impact list).

**Errors:** existing ones, plus `400 VALIDATION_ERROR` for an override that names an unknown work item
(`details.workItemIds`) or sets `startDate` after `endDate`. A cycle introduced only by an override
cannot occur (overrides change dates, not dependencies).

**Holds up:** where the preview shows how much work a change holds up, it calls `computeHoldsUp`
(`server/src/services/shared/holdsUp.ts`, contract 1) on the previewed projection — the one holds-up
definition, shared with Home and the task page (story 5.2). It never counts its own.

---

### 4. Late and planned dates; one date source — Implemented (#2199) 🔒

**Engine semantics (decision).** Today `autoReschedule` (`schedulingEngine.ts`, step 7) **persists** the
CPM dates including the "today floor" (Rules 2/3), so a late task's stored `start_date` is overwritten with
the day the reschedule ran and the planned date is lost; the list then shows stored dates while the
timeline shows freshly scheduled ones (D-15, D-38). From story 0.8:

1. `autoReschedule` persists dependency-driven dates **without** the today floor. Stored
   `start_date` / `end_date` are the **planned** dates.
2. The today floor becomes a **read-time projection** computed by one function, used by the timeline,
   the work-item list and detail, Home (contract 1) and the calendar feed.
3. Dates already floored before story 0.8 cannot be recovered (no history of them exists); they are
   treated as planned dates from then on. No data migration guesses which of them were user-entered.
   A homeowner clears a task's dates (`PATCH startDate: null`) to make it undated (point 4).
4. **Undated tasks have no plan and are never Late** (architect decision, #2199). A task is *undated*
   when it is not completed, has no predecessor in the scheduling graph (no work-item dependency and
   no milestone dependency), and its stored `start_date` is `NULL`. `autoReschedule` **never writes**
   `start_date` or `end_date` of an undated task, so they stay `NULL` (a user-entered `end_date`
   stays as entered). Its forecast still starts today (engine root fallback) and is returned as
   `projectedStartDate`/`projectedEndDate`; `isLate` and `isHeldUp` are always `false` and
   `lateDays` is `null`. A task **with** a predecessor gets dependency-driven planned dates stored
   as before. These are its plan even when they were computed from an undated predecessor, but they
   follow that predecessor's daily forecast, so they never fall behind it. Result: Late requires a
   plan, and a plan is a user-entered date or one derived from one. A task becomes dated when the
   homeowner sets a start date or adds a predecessor. It becomes undated again only when its start
   date is cleared while it has no predecessor.

**Fields.** `TimelineWorkItem` (`GET /api/timeline`), `WorkItemSummary` (`GET /api/work-items`, dependencies,
milestone work items) and `WorkItemDetail` (`GET /api/work-items/:id`) carry `projectedStartDate`, `projectedEndDate`,
`isLate`, `lateDays`, `isHeldUp` (see the interfaces under [Work Items](#work-items) and
[Timeline Endpoints](#timeline-endpoints)). `TimelineMilestone` carries `projectedDate`, `isLate`, `lateDays`,
`isEarly`, `earlyDays`. `startDate`/`endDate` are the **planned** dates.

**Precise flag definitions** (same as the engine's `ScheduledItem.isLate`):

- `isLate`: the forecast run's floor moved the item **itself**: engine Rule 2 (not started) or Rule 3 (in
  progress, no actual end). Never true for a completed or undated task.
- `isHeldUp`: the forecast differs from the planned run, the item is not late itself and not completed. **Held up
  is not Late**: a task waiting on a late task is Held up even if its own planned start has also passed.
- `lateDays`: only when `isLate`. Not started: forecast start minus planned-run start. In progress: forecast end
  minus planned-run end. Always >= 1, otherwise `null`.
- `projectedStartDate`/`projectedEndDate`: the forecast-run dates when the item moved (late or held up) and for
  an undated task; otherwise the stored dates (also for completed items and when the graph has a cycle).
- Milestones: `projectedDate` is the latest `projectedEndDate` (falling back to the stored `endDate`) among
  contributing work items, `null` when none. When not completed and `projectedDate` exists: `isLate` when later
  than `targetDate`, `isEarly` when earlier (with day counts). Completed milestones: all flags false.

**`GET /api/timeline` membership** is based on the projection: a work item is included when any of
`startDate`, `endDate`, `projectedStartDate` or `projectedEndDate` is non-null. Undated tasks therefore
stay on the Schedule and the calendar feed at their forecast, as they do before story 0.8. Before 0.8
they were included through the today date that the reschedule stored.

**Errors:** none new. ADR-014 amended (#2199).

---

### 5. Diary entry rules — Implemented (#2220, story 2.1) 🔒

Changes to `POST /api/diary-entries`, `PATCH /api/diary-entries/:id` and
`PATCH /api/diary-entries/:id/promote`, plus the new `GET /api/diary-entries/lookup` (ADR-020, ADR-022;
ADR-022 §7 is superseded, see its Deviation Log). No schema change, no migration. The endpoint sections
under [Diary Endpoints](#diary-endpoints) carry the field-level detail.

| Rule | Contract |
| --- | --- |
| **Type changeable until saved** | `PATCH /api/diary-entries/:id` accepts `entryType` (manual types only; an automatic type fails the schema enum, `400 VALIDATION_ERROR`) while `status = 'draft'`. On a saved entry, any `entryType`, even the stored one, returns `400 VALIDATION_ERROR` with `details.field = "entryType"`. The `403 IMMUTABLE_ENTRY` locks (automatic entry, saved signed entry) are checked first. On a type change, metadata keys that the new type does not know are dropped, and the result is validated for the new type (`400 INVALID_METADATA`). Known keys: `daily_log` `weather`, `temperatureCelsius`, `workersOnSite`, `vendorId`, `workStart`, `workEnd`, `signatures`; `site_visit` `inspectorName`, `outcome`, `workStart`, `workEnd`, `signatures`; `delivery` `vendor`, `materials`, `deliveryConfirmed`; `issue` `severity`, `resolutionStatus`, `signatures`; `general_note` none, so the result is `metadata: null`. An empty result is stored as SQL `NULL`. A PATCH that carries `entryType` never returns an `undo` token. `created_by` is unchanged. |
| **An entry saves with a title, text or a photo (§2.0 #21)** | A saved entry (create with `status` `saved` or omitted, PATCH of a saved entry, promote) needs **at least one of** a non-blank `title`, a non-blank `body`, or one photo, else `400 VALIDATION_ERROR` with `details.fields = ["title", "body", "photos"]`. A new entry has no photos, so create needs a title or text. Checked on entry writes only: deleting a photo is never blocked by it. `body` may be omitted or `''` (stored as `''`; the column is `NOT NULL`). `title` is stored trimmed, and a blank title is stored as `NULL`. Type-specific required metadata on promote is unchanged. |
| **Draft on first content** | Unchanged API (`status: 'draft'`). The capture screen creates the draft on the first character or photo (client rule, #2221). The server keeps accepting content-free drafts: the photo-first path needs the entry id before the upload. |
| **Same-date-and-title lookup** | New [`GET /api/diary-entries/lookup`](#get-apidiary-entrieslookup): manual entries (drafts and saved) on the same `entryDate` whose folded, trimmed title equals the folded, trimmed `title` parameter (the `fold` of contract 6; equality, not substring), optionally leaving out `excludeId`, newest first, at most 5. Powers "Add to that entry instead". |
| **Editable entry date** | `entryDate` is accepted on update for manual entries, including saved ones that are not signature-locked. Wherever it is supplied (POST draft or saved, PATCH, promote) it must be a real calendar date `YYYY-MM-DD`, else `400 VALIDATION_ERROR` with `details.field = "entryDate"`. Photo dates follow the entry: the spot endpoints date every diary photo by `diary_entries.entry_date`, and no per-photo date is stored (`photos.taken_at` is always `NULL`). |
| **Site visit Start and End (§2.0 #10)** | `site_visit` metadata accepts `workStart` / `workEnd` with the `daily_log` rules (`HH:mm` string or `null`, end strictly after start, `400 INVALID_METADATA`). The duration is derived, never stored. |
| **Authorisation** | Session required on every diary endpoint (`401`). `createdBy` is always the signed-in user at creation (a client-sent `createdBy` is stripped by the schema) and is never changed by PATCH, a type change or promote. Any signed-in household member (admin or member) may edit any manual entry: the household-shared model of ADR-022 §5 is kept. Automatic entries and saved signed entries stay locked (`403 IMMUTABLE_ENTRY`). Photo uploads to a diary entry require an existing manual entry (`404 NOT_FOUND` / `403 IMMUTABLE_ENTRY`, see [`POST /api/photos`](#post-apiphotos)). |

**Errors:** existing (`403 IMMUTABLE_ENTRY` for locked or automatic entries, `400 ALREADY_SAVED` on promoting
a saved entry), plus the `400` cases above. No new error code.

---

### 6. `GET /api/search` — Implemented (#2210, story 1.4) 🔒

One read-only aggregator for the command search (the search UI is #2211). It searches every household
object type at once and returns a bounded, ranked group per type.

Shared types (`shared/src/types/search.ts`): `SEARCH_RESULT_TYPES`, `SearchResultType`,
`SEARCH_MATCHED_FIELDS`, `SearchMatchedField`, `SEARCH_QUERY_MIN_LENGTH` (2), `SEARCH_QUERY_MAX_LENGTH`
(100), `SEARCH_DEFAULT_LIMIT` (5), `SEARCH_MAX_LIMIT` (20), `SearchAreaRef`, `SearchParentRef`,
`SearchResultItem`, `SearchGroupStatus`, `SearchGroup`, `SearchResponse`, `SearchQuery`. The fold is
`foldSearchText` (with `searchDigits`) in `shared/src/lib/searchFold.ts`.

**Auth required**: yes (member or admin). No searched object is admin-only.

**Query parameters:**

| Parameter | Type    | Required | Rules |
| --------- | ------- | -------- | ----- |
| `q`       | string  | yes      | 2–100 characters **after trimming**, else `400 VALIDATION_ERROR` (`details.q`). The raw value is also capped at 500 characters by the schema (`SEARCH_QUERY_RAW_MAX_LENGTH`, shared with `GET /api/vendors`), else `400 VALIDATION_ERROR`. |
| `types`   | string  | no       | Comma-separated group types (below). Entries are trimmed, empties dropped, duplicates removed. Any unknown value → `400 VALIDATION_ERROR` with `details.unknownTypes: string[]`. Absent or empty = all types. |
| `limit`   | integer | no       | Items per group, 1–20, default 5. Outside that range or not an integer → `400 VALIDATION_ERROR` (schema). |
| `tradeIds` | string | no       | #2213. Comma-separated trade ids the client matched `q` against by translated trade name. Same parser and limits as on `GET /api/vendors` (Vendor Endpoints › Trade ids: ≤ 50 entries, each 1–64 characters, else `400 VALIDATION_ERROR` with `details.tradeIds`; unknown ids ignored). Affects the `vendor` group only: a company whose `trade_id` is in the list matches, with `matchedField: "tradeName"` and the non-label rank (after equals, starts with and contains on the label), unless a better field matched. It counts in `total`. |

Unknown query parameters are dropped silently (AJV `removeAdditional`), not rejected.

**Groups:**

- The response has one group per requested type, always in this fixed order: `work_item`, `milestone`,
  `household_item`, `invoice`, `vendor`, `diary_entry`, `area`, `budget_line`, `paperless_document`. The
  order of `types` in the request does not change it.
- A group with no matches is still present (`total: 0`, `items: []`).
- `paperless_document` is **omitted** when Paperless is not configured, and no outbound call is made, even
  when `types` names it (`types=paperless_document` then returns `groups: []`, not an error).
- `status` is `"ok"`, or `"unavailable"` for the Paperless group only: an upstream error or the 3 s
  timeout. An unavailable group has `total: 0` and `items: []` and never fails the request.
- `total` counts every match before `limit`.

**Response 200** (synthetic values):

```json
{
  "query": "muller",
  "groups": [
    { "type": "work_item", "total": 0, "status": "ok", "items": [] },
    { "type": "vendor", "total": 2, "status": "ok",
      "items": [{ "id": "v-1", "label": "Company A", "sublabel": "Drywall", "matchedField": "contactName",
                  "status": null, "kind": null, "date": null, "phone": "+XX XXX XXXXXX",
                  "areaPath": null, "parent": null }] },
    { "type": "paperless_document", "total": 0, "status": "unavailable", "items": [] }
  ]
}
```

`query` is the trimmed `q`.

**`SearchResultItem` fields** (every field is always present; unused ones are `null`):

| Field | Type | Meaning |
| --- | --- | --- |
| `id` | string | The object id. Milestone and Paperless ids (integers) are stringified. |
| `label` | string \| null | The object's own name (see the group table). `null` for an invoice without a number or a diary entry without a title; the client supplies the fallback. |
| `sublabel` | string \| null | Raw data only, never UI words: the company name for invoices, the trade name for companies; otherwise `null`. |
| `matchedField` | `SearchMatchedField` | The first matching field, in the per-group order of the group table. |
| `status` | string \| null | The object's raw status enum. Set for `work_item`, `household_item` and `invoice` (for invoices, `quotation` is an offer); otherwise `null`. The server never sends UI words for it. |
| `kind` | string \| null | The diary `entryType`; otherwise `null`. |
| `date` | string \| null | ISO date: invoice date, milestone target date, diary entry date, Paperless created date; otherwise `null`. |
| `phone` | string \| null | Companies only: the company phone if non-blank, else the first contact person's phone (by `created_at`, then `id`); otherwise `null`. |
| `areaPath` | `{ id, name }[]` \| null | Root first. `work_item`, `household_item`: the item's area chain including its own area, `null` when it has no area. `area`: the ancestors only (the area itself is the `label`), `[]` for a root area. Otherwise `null`. |
| `parent` | `{ type, id, label }` \| null | `budget_line` only; `type` is `work_item`, `household_item` or `invoice`. A work-item cost line names its work item and a purchase cost line its purchase. An orphan work-item cost line ([ADR-030](ADR-030-Orphan-Budget-Lines-And-Origin-Column)) names its linked invoice, else `parent` is `null`. `label` is the work item title, the purchase name, or the invoice number (else the company name). |

**`matchedField` values:** `title`, `description`, `name`, `invoiceNumber`, `notes`, `companyName`,
`tradeName`, `phone`, `email`, `contactName`, `contactPhone`, `contactEmail`, `body`, `fullText`.

| Group `type` | Fields searched, in `matchedField` order | `label` | Other fields set |
| --- | --- | --- | --- |
| `work_item` | `title`, `description` | title | `status`, `areaPath` |
| `milestone` | `title`, `description` | title | `date` (target date) |
| `household_item` | `name`, `description` | name | `status`, `areaPath` |
| `invoice` | `invoiceNumber`, `notes` (shown as the description), `companyName`. All statuses, offers (`quotation`) included | invoice number | `sublabel` (company), `status`, `date` |
| `vendor` | `name`, `tradeName`, `phone`, `email`, then the contact persons' `contactName`, `contactPhone`, `contactEmail` | name | `sublabel` (trade), `phone` |
| `diary_entry` | `title`, `body`. Manual, saved entries only: drafts (of every author) and automatic entries are excluded | title | `kind`, `date` |
| `area` | `name`, `description` | name | `areaPath` (ancestors) |
| `budget_line` | `description`. Work-item and purchase cost lines; a line without a description never matches | description | `parent` |
| `paperless_document` | `fullText`: Paperless full-text search, only when configured | title | `date` (created) |

**Matching:** a case-, accent- and German-digraph-insensitive substring match. The deterministic SQLite
function `fold(text)` is registered on every app connection (Architecture › Database › SQL functions),
and the query is folded the same way by `foldSearchText`. The fold, in this order:

1. Unicode NFD;
2. lower-case (this turns `ẞ` into `ß`, so it must come before step 3);
3. `ß → ss`;
4. strip combining marks (U+0300–U+036F), so `ä → a`, `é → e`;
5. `ae → a`, `oe → o`, `ue → u`.

So "Müller", "Mueller" and "muller" fold alike, and "fussboden" finds "Fußboden". The query is folded
first, then escaped for `LIKE … ESCAPE '\'` (`%`, `_` and `\` match literally), and every value is bound.
**Known limitation:** a query that starts inside a digraph does not match ("ebel" does not find "Goebel",
which folds to "gobel").

**Phone matching:** besides the folded substring match, the company phone and the contact persons' phones
also match on digits alone when the query holds at least 3 digits: `digits(phone) LIKE %digits(q)%`,
where `digits()` keeps only `0–9`. So "12 34" finds a stored "12-34…" (synthetic).

**Ranking within a group:**

1. the folded `label` equals the folded query;
2. the folded `label` starts with it;
3. the folded `label` contains it;
4. another field matched (the label did not; a `null` label always ranks here).

Rank and `matchedField` are independent: `matchedField` is always the first matching field in the
group's order. In every database group that order starts with the label's field, so ranks 1–3 always
report the label's field (`title`, `name`, `invoiceNumber` or `description`) and rank 4 reports a
later one.

Ties: `updated_at` descending, then `id` ascending. The Paperless group keeps Paperless's own order.

**Paperless:** one `GET /api/documents/?query=…&page=1&page_size=<limit>` to the configured instance,
restricted to the `PAPERLESS_FILTER_TAG` tag like the document browser, with a 3 s timeout (abort). It
runs alongside the database queries. Any failure yields `status: "unavailable"`; the upstream error text,
the request URL and the token are never returned or logged. When `PAPERLESS_FILTER_TAG` is configured
but cannot be resolved (tag not found, lookup error or timeout), the group is `unavailable`: search never
falls back to an unfiltered query. When no filter tag is configured, the search runs unfiltered.

**Performance:** full scans of `fold()` with `LIKE`, no FTS index. The agreed response time is a
**≤ 200 ms median** for the database part, on a synthetic dataset twice a realistic household's size
(`searchService.performance.test.ts`); Paperless is capped separately at 3 s. Revisit (FTS or stored
folded columns, with an ADR) only if that budget is missed.

**Client-side, not in this response:**

- Items carry the group type and id only; the client builds URLs with the route map's `routeUrl()`
  (ADR-038), never from strings in the response (`client/src/navigation/searchResultTarget.ts`). Two
  targets are **interim stopgaps** while their routes are `planned`: an `area` result opens the Areas
  index (`routeUrl('areas')`, from #2218; before it Settings › Manage `?tab=areas`) until route `area`
  (P5.7) is built, and a `paperless_document` result opens the document in
  Paperless itself (`<Paperless browser URL>/documents/<id>/details`) until route `documents` is built.
  The story that builds each route replaces its target.
- **Glossary aliases and destinations** ("Gantt" → Schedule, former names, German names) are matched
  client-side from NavConfig and the glossary (`findSearchDestinations`); the server knows no UI labels.

**Errors:**

| Status | Code | When |
| --- | --- | --- |
| 400 | `VALIDATION_ERROR` | `q` missing, or shorter than 2 / longer than 100 characters after trimming; an unknown `types` value (`details.unknownTypes`); `limit` not an integer 1–20 |
| 401 | `UNAUTHORIZED` | No valid session |

**Security:** read-only across all object types; parameterised queries only (no `sql.raw` with input), and
`LIKE` wildcards are escaped. No user-account data is searched or returned (no users, no `createdBy`, no
author names). Drafts are excluded for every author, the requester included. Backups, DAV tokens and
integration settings are never searched. The Paperless call uses the filter tag like the document
browser, never exposes the token, and never returns the upstream error text.

---

### 7. `PATCH /api/photos/tags` (bulk tags) — Implemented (#2226, story 2.7) 🔒

Sets the area and/or orientation of a selection of photos in one step, with one Undo. The Photos page
uses it inside the 'No area' group (Select photos › Set tags; JRN-051). §2.0 #24 drops the "Unsorted"
mode, the banner and the Tidy-up row but keeps in-place tagging. One request is needed because the
signature lock must be checked for the whole selection **before** anything changes, so a selection is
never left half-tagged. The single-photo "Edit tags" keeps
[`PATCH /api/photos/:id`](#patch-apiphotosid), which gains an Undo token of its own (contract 11 ›
Photo tag snapshots).

**Auth:** member or admin. Fastify's router matches the static segment `/tags` before the parametric
`PATCH /api/photos/:id` whatever the registration order (the route is registered after it), so `/tags`
never reaches the parametric route (`photos.tags.test.ts` › "is not captured by PATCH /:id").

**Request** (`UpdatePhotoTagsRequest`, `@cornerstone/shared`): one value for the whole selection.

```json
{ "photoIds": ["photo-a", "photo-b", "photo-c"], "areaId": "area-1" }
```

```json
{ "photoIds": ["photo-a"], "areaId": null, "orientationId": "orientation-2" }
```

| Field | Type | Rule |
| --- | --- | --- |
| `photoIds` | string[] | Required. 1–1000 entries, unique, each 1–36 chars. |
| `areaId` | string \| null | Optional. 1–36 chars when a string. `null` clears the area; absent leaves it unchanged. |
| `orientationId` | string \| null | Optional; same rules as `areaId`. |

At least one of `areaId` and `orientationId` must be present (`null` counts as present). Unknown body
properties are stripped, not rejected, as everywhere in this API.

**Processing (all-or-nothing, one transaction):**

1. A string `areaId` must name an existing area, then a string `orientationId` an existing orientation
   (area checked first).
2. Every `photoIds` entry must name an existing photo.
3. No photo may belong to a diary entry saved with signatures (drafts are never locked; photos of other
   entity types are not checked).
4. One parameterised `UPDATE` sets only the keys present in the request, plus `updated_at` = now, on every
   listed photo. `updated_at` feeds `thumbnailUrl`'s `?v=` cache key when the photo is not annotated.
5. A restore token is issued **always**, even when no stored value differed (contract 11 › Photo tag
   snapshots).

**Response 200** (`UpdatePhotoTagsResponse`):

```json
{ "updated": 3, "undo": { "token": "u_0a1b2c3d4e5f60718293a4b5c6d7e8f9", "expiresAt": "2026-10-19T09:00:30.000Z" } }
```

| Field | Type | Description |
| --- | --- | --- |
| `updated` | number | `photoIds.length`, including photos whose tags already had the value |
| `undo` | `UndoToken` | Always present |

**Errors** (nothing is changed on any of them):

| Status | Code | When |
| --- | --- | --- |
| 400 | `VALIDATION_ERROR` | Body shape: `photoIds` missing, empty, over 1000, duplicated, or an entry of the wrong length; neither `areaId` nor `orientationId` present; a wrong type. `areaId` names no area: "Area not found", `details: { "unknownAreaIds": ["<areaId>"] }`. `orientationId` names no orientation: "Orientation not found", `details: { "unknownOrientationIds": ["<orientationId>"] }` |
| 401 | `UNAUTHORIZED` | No valid session |
| 403 | `IMMUTABLE_ENTRY` | A photo belongs to a diary entry saved with signatures: "Signed diary entries cannot be modified", `details: { "lockedPhotoIds": [...] }` |
| 404 | `NOT_FOUND` | A photo id does not exist: "Photo not found", `details: { "missingPhotoIds": [...] }` in request order |

The checks run in the order of the processing steps: a request with both an unknown area and a missing
photo answers `400`, one with a missing and a locked photo answers `404`.

**Server shape.** `photoService.updatePhotoTags` (validation, lock check and update in one
`db.transaction`, returning the per-photo snapshot) and `photoService.restorePhotoTags` (the restore
callback). `isDiaryRowSignatureLocked` moved from the route into `photoService` and is exported.
`ImmutableEntryError` takes an optional `details` argument (`lockedPhotoIds`).

---

### 8. Companies list fields — Planned (stories 1.7, 4.12) 🔒

`GET /api/vendors` list items gain (additive; existing query parameters unchanged):

| Field | Story | Meaning |
| --- | --- | --- |
| `contactCount` | 1.7 | **Specified** in Vendor Endpoints › `GET /api/vendors` (#2213) |
| `lastOnSite` | 1.7 | **Specified** in Vendor Endpoints › `GET /api/vendors` (#2213): latest saved `daily_log` with `metadata.vendorId` |
| `stillToPay` | 4.12 | ADR-039 "Still to pay" for the company's offers and invoices (`claimed` never counts). The same figure `VendorDetail.outstandingBalance` returns since #2194 (D-06 fixed there) |
| `offers` | 4.12 | `{ "count": number, "amount": number, "remaining": number }` (Remaining on offer) |
| `paid` | 4.12 | ADR-039 "Paid" for the company |

`sortBy` gains `last_on_site` (1.7, specified with the list) and `still_to_pay` (4.12).
The planned `phoneDisplay` object is **dropped** (#2213): `firstContactPhone` (#2197) already carries the
fallback number, and the client shows `phone`, else `firstContactPhone`. Contract 10's `vendorsHere`
uses the same two fields. Story 1.7 also adds `vendorCount` to `GET /api/trades` and
`POST /api/trades/:id/merge` (Trade Endpoints).
The 1.7 fields (`contactCount`, `lastOnSite`) are **list-only**: `GET /api/vendors/:id` does not gain them
(the Company page has the contacts themselves; its Site diary arrives with contract 12). Story 4.12 adds
`stillToPay`, `offers` and `paid` to the list **and** to `GET /api/vendors/:id` (`VendorDetail`); there
`outstandingBalance` (already ADR-039 "Still to pay" since #2194) stays as an alias of `stillToPay`,
computed by the same `computeOpenAmounts` call, until the client stops reading it.
**Errors:** unchanged.

---

### 9. `GET /api/settings/integrations` — Implemented (#2217, story 1.10) 🔒

Read-only configuration status for **Settings › Integrations** (`/settings/integrations`), the only screen
that shows environment-variable names. **Config only:** the handler reads `fastify.config` and the
in-process backup scheduler, makes no network call and no database query, so it answers at once. The
Paperless card's Connected / Can't connect comes from the existing `GET /api/paperless/status` (capped at
5 s, below), which the page calls separately, so a slow Paperless never delays the page. Nothing here is
writable: every value is set by environment variables at start.

**Auth:** **admin only** (`preHandler: requireRole('admin')`, as the backup endpoints). Members get
`403 FORBIDDEN`; the page answers members with the "No access" page in place (`RoleGuard`).

**Shared types** (`shared/src/types/integrations.ts`, exported from `@cornerstone/shared`):

```typescript
/** Environment variables a card names: required to switch it on, and optional tuning. */
export interface IntegrationEnv {
  required: string[];
  optional: string[];
}

export interface IntegrationsStatusResponse {
  paperless: {
    configured: boolean; // PAPERLESS_URL and PAPERLESS_API_TOKEN both set
    host: string | null; // host of PAPERLESS_EXTERNAL_URL, else of PAPERLESS_URL; null when not configured
    filterTag: string | null; // PAPERLESS_FILTER_TAG as configured (existence is checked by /api/paperless/status)
    env: IntegrationEnv;
  };
  ai: {
    configured: boolean; // config.llmEnabled: LLM_BASE_URL, LLM_API_KEY and LLM_MODEL all set
    provider: 'openai' | 'anthropic' | 'gemini' | 'ollama' | 'generic' | null; // null when not configured
    model: string | null;
    host: string | null; // host of LLM_BASE_URL
    env: IntegrationEnv;
  };
  singleSignOn: {
    configured: boolean; // config.oidcEnabled: issuer, client id and client secret all set
    issuerHost: string | null; // host of OIDC_ISSUER
    jitProvisioning: boolean; // OIDC_JIT_PROVISIONING (inert while not configured)
    redirectUri: string; // buildOidcRedirectUri(publicUrlWithoutCredentials(EXTERNAL_URL), request origin): the value sent to the provider, without embedded credentials
    env: IntegrationEnv;
  };
  calendarContacts: {
    davUrl: string; // buildDavUrl(EXTERNAL_URL, request origin): `${EXTERNAL_URL without credentials || origin}/dav/`; always on
    env: IntegrationEnv; // both lists empty
  };
  backups: {
    enabled: boolean; // scheduler.enabled: a valid BACKUP_CADENCE
    cadence: string | null; // BACKUP_CADENCE as configured (also when invalid, so the admin can see it)
    retention: number | null; // BACKUP_RETENTION; null = keep all
    lastRun: BackupSchedulerLastRun | null; // same value as GET /api/backups/scheduler-status
    nextRun: string | null; // first entry of scheduler nextRuns (ISO 8601 UTC)
    env: IntegrationEnv;
  };
  diaryEvents: {
    enabled: boolean; // always true from #2223 (DIARY_AUTO_EVENTS removed); see the note below
    env: IntegrationEnv;
  };
  money: {
    currency: string; // CURRENCY (ISO 4217)
    vatRate: number; // VAT_RATE as a fraction
    env: IntegrationEnv;
  };
  photos: {
    storagePath: string; // resolved absolute PHOTO_STORAGE_PATH
    maxFileSizeBytes: number; // the limit uploads actually enforce, see below
    env: IntegrationEnv;
  };
  publicAddress: {
    externalUrl: string | null; // EXTERNAL_URL with user info, query and hash removed; null when unset
    trustProxy: boolean;
    secureCookies: boolean;
    env: IntegrationEnv;
  };
}
```

**`env` lists** (built from the names `server/src/plugins/config.ts` reads, so the page and the parser
cannot drift):

| Key | `required` | `optional` |
| --- | --- | --- |
| `paperless` | `PAPERLESS_URL`, `PAPERLESS_API_TOKEN` | `PAPERLESS_EXTERNAL_URL`, `PAPERLESS_FILTER_TAG` |
| `ai` | `LLM_BASE_URL`, `LLM_API_KEY`, `LLM_MODEL` | `LLM_PROVIDER`, `LLM_REQUEST_TIMEOUT_MS`, `LLM_MAX_TOKENS` |
| `singleSignOn` | `OIDC_ISSUER`, `OIDC_CLIENT_ID`, `OIDC_CLIENT_SECRET` | `OIDC_JIT_PROVISIONING` |
| `calendarContacts` | none | none |
| `backups` | `BACKUP_CADENCE` | `BACKUP_RETENTION`, `BACKUP_DIR` |
| `diaryEvents` | none | `DIARY_AUTO_EVENTS` |
| `money` | none | `CURRENCY`, `VAT_RATE` |
| `photos` | none | `PHOTO_STORAGE_PATH`, `PHOTO_MAX_FILE_SIZE_MB` |
| `publicAddress` | none | `EXTERNAL_URL`, `TRUST_PROXY`, `SECURE_COOKIES` |

`LLM_API_KEY` is required because `llmEnabled` needs all three (also for a local provider).

**Response 200** (synthetic values):

```json
{
  "paperless": { "configured": true, "host": "docs.example.test", "filterTag": "house",
    "env": { "required": ["PAPERLESS_URL", "PAPERLESS_API_TOKEN"], "optional": ["PAPERLESS_EXTERNAL_URL", "PAPERLESS_FILTER_TAG"] } },
  "ai": { "configured": false, "provider": null, "model": null, "host": null, "env": { "required": ["LLM_BASE_URL", "LLM_API_KEY", "LLM_MODEL"], "optional": ["LLM_PROVIDER", "LLM_REQUEST_TIMEOUT_MS", "LLM_MAX_TOKENS"] } },
  "singleSignOn": { "configured": true, "issuerHost": "login.example.test", "jitProvisioning": false,
    "redirectUri": "https://house.example.test/api/auth/oidc/callback", "env": { "required": ["OIDC_ISSUER", "OIDC_CLIENT_ID", "OIDC_CLIENT_SECRET"], "optional": ["OIDC_JIT_PROVISIONING"] } },
  "calendarContacts": { "davUrl": "https://house.example.test/dav/", "env": { "required": [], "optional": [] } },
  "backups": { "enabled": true, "cadence": "0 2 * * *", "retention": 10,
    "lastRun": { "timestamp": "2026-10-17T02:00:00.000Z", "success": true }, "nextRun": "2026-10-19T02:00:00.000Z",
    "env": { "required": ["BACKUP_CADENCE"], "optional": ["BACKUP_RETENTION", "BACKUP_DIR"] } },
  "diaryEvents": { "enabled": true, "env": { "required": [], "optional": ["DIARY_AUTO_EVENTS"] } },
  "money": { "currency": "EUR", "vatRate": 0.19, "env": { "required": [], "optional": ["CURRENCY", "VAT_RATE"] } },
  "photos": { "storagePath": "/app/data/photos", "maxFileSizeBytes": 20971520, "env": { "required": [], "optional": ["PHOTO_STORAGE_PATH", "PHOTO_MAX_FILE_SIZE_MB"] } },
  "publicAddress": { "externalUrl": "https://house.example.test", "trustProxy": true, "secureCookies": true,
    "env": { "required": [], "optional": ["EXTERNAL_URL", "TRUST_PROXY", "SECURE_COOKIES"] } }
}
```

**Secret and URL rules (AC4).**
- Never returned: `PAPERLESS_API_TOKEN`, `LLM_API_KEY`, `OIDC_CLIENT_SECRET`, `OIDC_CLIENT_ID`, session or
  DAV tokens, and no "is set" flag for any secret (`configured` is the only signal, and it combines several
  variables).
- **Hosts** are `new URL(value).host` (hostname plus a non-default port): no scheme, user info, path, query
  or hash. A value that does not parse yields `null` (config validation makes this unreachable today).
- **`externalUrl`** is the public address by definition and is returned in full, minus user info, query
  and hash. `redirectUri` and `davUrl` are built from that reduced value (else from the request origin,
  which honours `TRUST_PROXY` exactly as the OIDC flow does), so the page shows the callback the server
  sends to the provider, **without embedded credentials**. A `user:pass@` in `EXTERNAL_URL` is not a
  supported configuration (no provider accepts it in a registered redirect URI); it is stripped for
  display and never reaches the browser.
- **One helper for every URL shown to a browser** (`server/src/services/publicAddress.ts`, #2217):
  `publicUrlWithoutCredentials(value)` parses the URL, removes user info, query and hash, keeps the path,
  drops a trailing `/`, and returns `null` for an empty or unparseable value. `buildDavUrl(externalUrl,
  origin)` returns `${publicUrlWithoutCredentials(externalUrl) ?? origin}/dav/`. The integrations
  endpoint, `GET /api/users/me/dav/token` (`davUrl`) and `GET /api/paperless/status` (`paperlessUrl`) all
  use them.
- `filterTag`, `model`, `cadence` and `storagePath` are operator settings, not secrets; the page is
  admin-only. The security-engineer confirms `storagePath` in review (owner decision 3, #2217).
- The response is built field by field from the typed config, never by spreading `fastify.config`, and
  the route has a response schema with `additionalProperties: false` at every level, so a config field
  added later cannot leak through. Integration tests seed fake secret strings and assert they appear
  nowhere in the serialized body.

**`photos.maxFileSizeBytes`** is the limit uploads really enforce:
`min(PHOTO_MAX_FILE_SIZE_MB, 50) × 1024 × 1024`. The multipart plugin caps every upload at 50 MiB
(`server/src/app.ts`), so a configured value above 50 has never taken effect. From #2217 the config
loader logs a startup warning when `PHOTO_MAX_FILE_SIZE_MB` exceeds 50 (it does not fail startup, to
keep existing deployments running), and the photo routes use the same `min` for their check and message.

**`diaryEvents` and #2223 (implemented).** #2223 removes `DIARY_AUTO_EVENTS` (ADR-040 §8). In the same
PR, `diaryEvents.enabled` becomes the constant `true` and `diaryEvents.env.optional` becomes `[]`, so the
Settings › Integrations › History card always shows "On" with no variable. The field stays in the
response for compatibility; the client card no longer reads `enabled` and shows no docs link.

**Errors:**

| HTTP Status | Error Code | When |
| --- | --- | --- |
| 401 | `UNAUTHORIZED` | No valid session |
| 403 | `FORBIDDEN` | The user is a member |
| 500 | `INTERNAL_ERROR` | Unexpected failure (no partial body) |

The planned `probe` query parameter and the in-response `reachable` fields are **dropped** (owner
decision 1 on #2217): reachability is `GET /api/paperless/status`'s job, and AI and single sign-on are
never probed (a probe would cost money or need a user's sign-in).

---

### 10. Area counts and area summary — Implemented: list counts (#2218); summary Planned (5.7) 🔒

**`GET /api/areas?include=counts`** (story 1.11, #2218). Each area gains its **direct** counts: items
booked on the area itself, never on a descendant. The client adds up a subtree (roll-up rule 1 below), so
a parent row equals its children plus its own direct counts (the Areas index shows those as the quiet
"Whole building (no floor)" row). One request serves the whole tree; there is no per-area endpoint.
Without `include` the response is unchanged.

Shared types (`shared/src/types/area.ts`, exported from `@cornerstone/shared`):

```typescript
export interface AreaCounts {
  workItems: { total: number; open: number };      // area_id = this area; open: status <> 'completed'
  householdItems: { total: number; open: number }; // area_id = this area; open: status <> 'arrived'
  photos: { total: number; latestDate: string | null }; // Photos page scope, see below
}
export interface AreaWithCounts extends AreaResponse { counts: AreaCounts }
export interface AreaListWithCountsResponse { areas: AreaWithCounts[] }
```

```json
{ "areas": [ { "id": "area-ground", "name": "Ground Floor", "parentId": null, "...": "AreaResponse",
  "counts": { "workItems": { "total": 7, "open": 3 }, "householdItems": { "total": 5, "open": 2 },
              "photos": { "total": 12, "latestDate": "2026-10-03" } } } ] }
```

- Every area carries `counts`; an area with nothing booked has zeros and `latestDate: null`.
- **Photos** use the Photos page scope (`DIARY_PHOTO_SCOPE`: photos of **saved** diary entries,
  `photos.entity_type = 'diary_entry'`), so the tree agrees with the Photos page. `latestDate` is
  `MAX(diary_entries.entry_date)` (`YYYY-MM-DD`) over those photos; its roll-up is the maximum over the
  subtree. This is deliberately **not** the set `GET /api/delete-impact/area/:id` reports as
  `photosLoseArea`: that effect counts every photo whose `area_id` the DELETE nulls (draft-entry and
  non-diary photos too), because a confirmation must state exactly what the delete does. The two numbers
  can differ, so the UI never presents them as the same figure.
- **Delete blocking.** The delete dialog cannot read counts from `409 AREA_IN_USE`: its `details` are
  suppressed (#315). It takes its blocked counts from the **client roll-up of these direct counts**
  (`total`, not `open`, of tasks and purchases over the subtree: exactly the server's `AREA_IN_USE`
  condition). Contract 19 is unchanged (decision A5 on #2218).
- Three grouped, parameterised queries (work items, household items, photos joined to `diary_entries`),
  merged in `server/src/services/areaCountsService.ts`.

**`GET /api/areas/:id/summary`** (story 5.7):

```json
{
  "area": { "id": "ar-2", "name": "Ground floor", "ancestors": [{ "id": "ar-1", "name": "Building" }] },
  "counts": { "workItems": { "total": 19, "open": 11, "late": 4 }, "photos": { "total": 410, "latestDate": "2026-09-29" }, "vendors": 5 },
  "nowAndNext": [{ "type": "work_item", "id": "wi-1", "label": "Task A", "status": "in_progress", "isLate": true, "isHeldUp": false, "holdsUpCount": 12 }],
  "latestFromSite": [{ "diaryEntryId": "de-1", "entryDate": "2026-09-29", "title": "Drywall", "photoCountHere": 6 }],
  "vendorsHere": [{ "id": "v-1", "name": "Company A", "phone": "<company phone>", "firstContactPhone": null, "workItemCount": 4 }],
  "children": [{ "id": "ar-5", "name": "Kitchen", "photoCount": 60 }],
  "ancestorContext": { "workItems": 0, "householdItems": 0 },
  "cost": { "expectedCost": 120000, "paid": 29000, "expectedGrants": 13000 }
}
```

Roll-up rules (stated once, used everywhere): (1) an area counts its own items and all descendants';
(2) items booked on an **ancestor** are returned as `ancestorContext` and never added; (3) diary entries
and photos attach to areas through photo tags, so an entry can appear on several areas. `cost` comes
from the money service (ADR-039). Lists are capped (`nowAndNext` 10, `latestFromSite` 3, `vendorsHere` 10);
each links to its filtered home list.
**Errors:** `404 NOT_FOUND`.

---

### 11. Status Undo by snapshot — Implemented (#2209, story 1.3) 🔒

Undo restores the **previous values**, not a reverse transition, because a status change can fill actual
dates, trigger `autoReschedule` and write events. The client never sends values back: it posts the token
only, and the server restores what it recorded.

Shared types (`shared/src/types/undo.ts`, exported from `@cornerstone/shared`): `UNDO_WINDOW_MS`
(`30_000`), `UNDO_SUBJECT_TYPES` (`work_item`, `household_item`, `milestone`, `invoice`, `invoice_deposit`,
`subsidy_program`, `diary_entry`, `budget_source`, from #2218 `area` and from #2221 `photo`, appended in that order), `UndoSubjectType`, `UndoToken`, `UndoRow`, `UndoResponse`, `WithUndo`.

#### Producing a token

Eight existing PATCH routes (the deposit route under both prefixes) add an **`undo`** field to the 200 body
they already return. The field is **additive and top-level**: bare bodies gain an `undo` property next to
the record's own fields, wrapped bodies gain an `undo` sibling of the wrapper key. Nothing else in the body
changes. The field is **absent** (never `null`) when no token was issued.

| Route | 200 body when a token is issued | Subject type | Status columns: a change to any of them issues a token | Snapshot covers rescheduled rows |
| --- | --- | --- | --- | --- |
| `PATCH /api/work-items/:id` | `WorkItemDetail` + `undo` (bare) | `work_item` | `status`, `actualStartDate`, `actualEndDate` | yes |
| `PATCH /api/household-items/:id` | `{ "householdItem": …, "undo": … }` | `household_item` | `status`, `actualDeliveryDate` | yes |
| `PATCH /api/milestones/:id` | `MilestoneDetail` + `undo` (bare) | `milestone` | `isCompleted`, `completedAt` | no |
| `PATCH /api/vendors/:vendorId/invoices/:invoiceId` | `{ "invoice": …, "undo": … }` | `invoice` | `status` | no |
| `PATCH /api/invoices/:invoiceId/deposits/:depositId` and `PATCH /api/vendors/:vendorId/invoices/:invoiceId/deposits/:depositId` | `{ "deposit": …, "undo": … }` | `invoice_deposit` | `status`, `paidDate`, `claimedDate` | no |
| `PATCH /api/subsidy-programs/:id` | `{ "subsidyProgram": …, "undo": … }` | `subsidy_program` | `applicationStatus` | no |
| `PATCH /api/budget-sources/:id` | `{ "budgetSource": …, "undo": … }` | `budget_source` | `status` | no |
| `PATCH /api/diary-entries/:id` | `DiaryEntryDetail` + `undo` (bare) | `diary_entry` | `metadata.resolutionStatus` (issue entries) | no |

A token is issued when the stored value of at least one status column of the subject differs after the
call. A PATCH that only edits other fields, sends the current status again, or fails, returns no `undo`.

```json
{
  "id": "wi-1",
  "title": "Screed ground floor",
  "status": "completed",
  "actualStartDate": "2026-08-03",
  "actualEndDate": "2026-08-07",
  "...": "the rest of WorkItemDetail, unchanged",
  "undo": { "token": "u_6f1c0d9e2a7b4c5d8e9f0a1b2c3d4e5f", "expiresAt": "2026-10-06T09:00:30.000Z" }
}
```

```json
{ "householdItem": { "id": "hi-1", "status": "arrived", "...": "..." }, "undo": { "token": "u_…", "expiresAt": "…" } }
```

`UndoToken`:

| Field | Type | Description |
| --- | --- | --- |
| `token` | string | `u_` followed by 32 lowercase hex characters (128 random bits) |
| `expiresAt` | string | ISO timestamp: issue time + `UNDO_WINDOW_MS` |

#### What the snapshot holds

The route runs the service call between two reads of the **tracked columns** (same request, synchronous,
so no other write interleaves):

| Subject type | Table | Tracked columns (restored by Undo) |
| --- | --- | --- |
| `work_item` | `work_items` | `status`, `start_date`, `end_date`, `actual_start_date`, `actual_end_date`, `updated_at` |
| `household_item` | `household_items` | `status`, `actual_delivery_date`, `target_delivery_date`, `is_late`, `updated_at` |
| `milestone` | `milestones` | `is_completed`, `completed_at`, `updated_at` |
| `invoice` | `invoices` | `status`, `updated_at` |
| `invoice_deposit` | `invoice_deposits` | `status`, `paid_date`, `claimed_date`, `updated_at` |
| `subsidy_program` | `subsidy_programs` | `application_status`, `updated_at` |
| `budget_source` | `budget_sources` | `status`, `updated_at` |
| `diary_entry` | `diary_entries` | `metadata`, `updated_at` |

- **Rows.** The subject's tracked row, before and after. On the two rescheduling routes (work items,
  household items) the snapshot also reads every `work_items` and every `household_items` row before and
  after, and keeps only the rows whose tracked values changed: the effects of `autoReschedule`.
- **Events.** The ids of every system event written during the call (status, milestone delay, invoice
  created), and the full rows of any events that ADR-040 W3 retracted during the call.
- **Only tracked columns are restored.** A PATCH that also edits other fields (a title, a note) keeps those
  edits after Undo. A diary-entry Undo restores the **whole** `metadata` JSON as it was before the request,
  so any other metadata field changed in the same PATCH reverts too.
- **Events.** A funding-source (`budget_source`) status change writes no system event, so its snapshot
  never lists events.
- **Store.** In server memory (single container, ADR-003), keyed by token, bound to the user who made the
  request, single use. Entries older than `UNDO_WINDOW_MS` are pruned on each write and never served. At
  most **500** snapshots are held; when full, the oldest is dropped. A restart clears the store. No schema.

#### `POST /api/undo/:token`

Restores a snapshot. **Auth required**: yes (member or admin). No request body.

| Parameter | Type | Validation |
| --- | --- | --- |
| `token` | string | must match `^u_[0-9a-f]{32}$`, else `400 VALIDATION_ERROR` |

Processing:

1. **Lookup.** The token is unknown, already used, expired (`now − issuedAt ≥ UNDO_WINDOW_MS`) or issued
   to another user → `404 NOT_FOUND`. A token issued to another user is left in place. Otherwise the entry
   is **removed from the store before anything else**, so the token is consumed by the `200` and by the
   `409` alike, and a second call returns `404`.
2. **Conflict check.** Every row in the snapshot is read again. If any row's current tracked values,
   `updated_at` included, differ from its after-state, or the row no longer exists → `409 CONFLICT` with
   `details.changed: [{ "type", "id" }]` listing those rows. Nothing is restored.
3. **Restore, in one transaction.** Every row gets its before-values for the tracked columns, with
   `updated_at` set to the time of the Undo. The system events written by the operation are deleted
   (`id IN (…) AND is_automatic = 1`; ADR-040 W4). Events the operation retracted (W3) are re-inserted
   unchanged.
4. Undo **writes no events** and **does not run `autoReschedule`**: the restored before-values are the
   prior, consistent schedule.

**Response 200** (`UndoResponse`):

```json
{
  "restored": [
    { "type": "work_item", "id": "wi-1" },
    { "type": "work_item", "id": "wi-4" },
    { "type": "household_item", "id": "hi-2" }
  ],
  "retractedEventIds": ["de-77"]
}
```

| Field | Type | Description |
| --- | --- | --- |
| `restored` | `UndoRow[]` | Every row of the snapshot (the subject and any rescheduled rows); order is not significant. `type` is an `UndoSubjectType`; a milestone `id` is its integer id as a string (`"12"`) |
| `retractedEventIds` | string[] | Ids of the operation's system events that still existed and were deleted. Events already gone (for example deleted by hand) are not listed. Re-inserted W3 rows are not listed |

**Error responses:**

| HTTP Status | Error Code | When |
| --- | --- | --- |
| 400 | `VALIDATION_ERROR` | `token` does not match `^u_[0-9a-f]{32}$` |
| 401 | `UNAUTHORIZED` | No valid session |
| 404 | `NOT_FOUND` | Unknown, used, expired, or another user's token. Message: "Undo is no longer available" |
| 409 | `CONFLICT` | A snapshot row changed (or was deleted) after the operation; `details.changed: [{ "type": "work_item", "id": "wi-4" }]`. The token is consumed and nothing is restored |

#### Delete snapshots (restore kind) — Implemented (#2218) 🔒

A second snapshot kind restores a **deleted** record instead of previous column values. Two routes issue
it: `DELETE /api/photos/:id` (below, #2221) and `DELETE /api/areas/:id`, which answers `200 { "undo": UndoToken }` on every successful delete
(subject type `area`). Store, token format, user binding, single use, `UNDO_WINDOW_MS`, pruning and the
500 cap are those above; the status-route rules do not apply.

- **Snapshot**, read in the same transaction as the delete: the full rows of the whole deleted subtree
  (`id`, `name`, `parent_id`, `color`, `description`, `sort_order`, `created_at`, `updated_at`), parents
  first; and every photo whose `area_id` is in the subtree, as `(photoId, areaId)` pairs.
- **`POST /api/undo/:token`**, after the lookup step above (the token is consumed by `200` and `409` alike):
  1. **Conflict check.** `409 CONFLICT` with `details: { "changed": [{ "type": "area", "id": "<root id>" }] }`
     and nothing restored when the root's parent no longer exists, or when an area with the root's name
     (case-insensitive, `LOWER()`) now exists under that parent.
  2. **Restore, in one transaction.** Re-insert the rows parents first with their original `id`,
     `created_at`, `updated_at` and `sort_order` (a sibling group may then hold two equal `sort_order`
     values; `name` breaks the tie until the next reorder).
  3. Set `area_id` back only on snapshot photos whose `area_id` is still `NULL`. Photos deleted or
     re-tagged since are skipped silently: the later action wins and is not a conflict. Their
     `updated_at` is not touched (the delete's set-null did not touch it either).
  4. Respond `{ "restored": [{ "type": "area", "id": "<root id>" }], "retractedEventIds": [] }`. An area
     delete writes no events.
- **Server shape.** `undoService` stays generic: its `Snapshot` is a union of `kind: 'status'` (the shape
  above) and `kind: 'restore'` (`{ subject: UndoRow; restore(tx) }`), issued by `issueRestoreToken`. The
  area-specific code (`deleteArea` returning the snapshot, `restoreDeletedAreas`) lives in `areaService`.
- `AREA_IN_USE` is unchanged (`409`, no `details`): a blocked delete issues no token.

#### Photo delete snapshots (restore kind) — Implemented (#2221, story 2.2) 🔒

`DELETE /api/photos/:id` issues a restore token too (subject type `photo`, appended to
`UNDO_SUBJECT_TYPES` after `area`). The capture screen's photo sheet removes a photo without a confirmation
and shows an Undo toast (JRN-047). Every rule of the delete snapshots above applies; the differences are
the files and the discard step.

- **Snapshot**, read in the same transaction as the delete: the full `photos` row (`id`, `entity_type`,
  `entity_id`, `filename`, `original_filename`, `mime_type`, `file_size`, `width`, `height`, `taken_at`,
  `caption`, `area_id`, `orientation_id`, `sort_order`, `created_by`, `created_at`, `updated_at`,
  `annotated_at`). No other table references `photos`, so nothing else is captured.
- **Files: a trash folder, not deferred deletion.** After the row is deleted and committed, the photo's
  directory `<PHOTO_STORAGE_PATH>/<id>/` (original, `annotated.webp`, `thumbnail.webp`) is moved with one
  `rename` to `<PHOTO_STORAGE_PATH>/.trash/<id>/`. The rename is atomic (same file system), so the live
  directory and the file endpoints never see a half-deleted photo, and nothing in the live tree has to be
  marked or filtered. If the directory is already missing the delete still succeeds. Any other rename
  failure is logged and the directory stays in place; the restore below accepts it there.
- **Discard.** `issueRestoreToken` takes an optional `discard()` callback, run **exactly once** when the
  snapshot leaves the store without a successful restore: when its window ends (a timer set at issue for
  `UNDO_WINDOW_MS`, `unref`'d so it never holds the process open), on lazy expiry pruning, on eviction by
  the 500-entry cap, and after a refused (`409`) or failed restore. For a photo, `discard()` removes
  both `.trash/<id>/` and the live `<id>/` (`rm -r`, errors logged with the photo id, never thrown). The
  live folder is safe to remove because `discard()` runs only when the photo was not restored, so its row
  is gone; this also cleans up after a failed move into the trash and after a restore whose rename
  succeeded but whose transaction rolled back. Paths are built only from the stored id. A successful
  restore does not call it. Areas pass no `discard`.
- **Crash safety.** The store is in memory, so a restart makes every pending token unusable. On startup,
  before routes are registered, the server removes the whole `<PHOTO_STORAGE_PATH>/.trash/` directory.
  The order of the delete (row first, then the move) means a crash between the two steps leaves at most an
  orphan directory in the live tree, the same leak the hard delete already risks, and never a row whose
  files sit in the trash. Without a crash, a failed move is logged and the discard removes the live folder.
- **Backups.** The archive filter excludes `.trash/` under the photo storage directory when it lies inside
  the data directory (the default `{DB_DIR}/photos`), so a backup never carries trashed files. A backup
  taken inside the window has neither the row nor the files, which is consistent. Restoring a backup exits
  the process, so the startup sweep then runs.
- **`POST /api/undo/:token`**, after the lookup step above (the token is consumed by `200` and `409` alike):
  1. **Conflict check** for `entity_type = 'diary_entry'`: `409 CONFLICT` with
     `details: { "changed": [{ "type": "photo", "id": "<photo id>" }] }` when the parent entry no longer
     exists, is automatic, or is saved with signatures (the upload target rule of `POST /api/photos`).
     Other entity types are not checked.
  2. **Files.** If `.trash/<id>/` exists it is moved back to `<id>/` (`renameSync`, inside the
     transaction callback, after the insert). If it does not but `<id>/` exists (the move had failed), the
     files are used in place. If neither exists, the restore fails with `404 NOT_FOUND` "Undo is no longer
     available" and nothing is inserted.
  3. **Row.** Re-insert the snapshot row with its original `id`, `entity_type`/`entity_id`, `caption`,
     `annotated_at`, `sort_order`, `created_at` and `updated_at` (so `thumbnailUrl`'s `?v=` cache key is
     unchanged). `area_id` and `orientation_id` are kept only while that area or orientation still exists,
     otherwise `NULL`; `created_by` likewise. A dropped tag is not a conflict.
  4. Respond `{ "restored": [{ "type": "photo", "id": "<photo id>" }], "retractedEventIds": [] }`.
- **Other photo deletes are unchanged.** `deletePhotosForEntity` (deleting a diary entry, and the orphan
  draft cleanup that calls it) still hard-deletes rows and directories and issues no token. A trashed
  photo has no row, so those paths never see it; if its parent entry is deleted inside the window, the
  photo's Undo answers `409` and the discard removes the files.
- **Server shape.** The photo-specific code (`trashPhoto` returning the snapshot, `restoreTrashedPhoto`,
  `purgeTrashedPhoto`, `purgePhotoTrash` at startup) lives in `photoService`; `undoService` only gains the
  generic `discard` hook. The 30 s token window is longer than the 6 s toast (`UNDO_TOAST_MS`), as for
  every other Undo.

#### Photo tag snapshots (restore kind) — Implemented (#2226, story 2.7) 🔒

Two routes issue a restore-kind token for a change of photo tags (subject type `photo`, in
`UNDO_SUBJECT_TYPES` since #2221; no new member and no change to `undoService`):

| Route | When a token is issued | 200 body |
| --- | --- | --- |
| `PATCH /api/photos/tags` (contract 7) | On every successful call | `{ "updated": n, "undo": UndoToken }` |
| [`PATCH /api/photos/:id`](#patch-apiphotosid) | When the stored `area_id` or `orientation_id` differs after the call | `{ "photo": Photo, "undo": UndoToken }`; `undo` is **absent** (never `null`) otherwise |

Store, token format, user binding, single use, `UNDO_WINDOW_MS`, pruning and the 500 cap are those
above. No `discard` callback is passed (no files are involved).

- **Snapshot**, built in the same transaction as the update: per photo
  `{ photoId, before: { areaId, orientationId }, after: { areaId, orientationId } }`
  (`PhotoTagSnapshotEntry` in `photoService`). The token's subject is `{ "type": "photo", "id": photoIds[0] }`
  (for `PATCH /api/photos/:id`, the photo itself).
- **`POST /api/undo/:token`**, after the lookup step above (the token is consumed by `200` and `409` alike):
  1. **Conflict check.** `409 CONFLICT` with
     `details: { "changed": [{ "type": "photo", "id": "<photo id>" }, ...] }` and nothing restored when any
     snapshot photo no longer exists, its current `area_id` or `orientation_id` differs from `after`, or
     (diary photos) its entry is gone or now saved with signatures. **`updated_at` is not compared**,
     unlike the status snapshots: a caption edit or a reorder after the tag change does not block the Undo.
  2. **Restore, in one transaction.** Each photo's `area_id` and `orientation_id` are set to `before`;
     a `before` area or orientation deleted since becomes `NULL` (a dropped tag is not a conflict).
     `updated_at` is set to the time of the Undo.
  3. Respond `{ "restored": [{ "type": "photo", "id": "<photoIds[0]>" }], "retractedEventIds": [] }`.
     A restore-kind token reports its one subject, so `restored` names only the first photo even when the
     snapshot covers several. A tag change writes no events.
- **Only tags are restored.** A `PATCH /api/photos/:id` that changed the caption together with a tag keeps
  the caption after Undo, as for the status snapshots' tracked columns.
- **Server shape.** `photoService.updatePhotoTags` returns the snapshot and `photoService.restorePhotoTags`
  (typed on `UndoTransaction`) is the restore callback; both routes pass it to `issueRestoreToken`.

#### Rules on the producing routes

- **Allowed moves are a client rule.** The status menus offer only the moves in the shared maps of
  `shared/src/lib/statusTransitions.ts` (`TASK_`, `PURCHASE_`, `MILESTONE_`, `INVOICE_`,
  `PROGRESS_PAYMENT_`, `GRANT_`, `FUNDING_SOURCE_` and `DEFECT_TRANSITIONS`; forward to any later state on
  the main line, backward one step). Only the deposit route enforces its map on the server
  (`INVALID_DEPOSIT_STATUS_TRANSITION`); the grant, funding-source and defect routes accept any value of
  their enum, unchanged by #2209. Grant: eligible → applied · applied → approved, rejected, ←eligible ·
  approved → received, ←applied · received → ←approved · rejected → ←applied. Funding source: active →
  exhausted, closed · exhausted → closed, ←active · closed → ←active. Defect: open → in_progress,
  resolved · in_progress → resolved, ←open · resolved → ←in_progress.
- **A→B→A writes no events** (ADR-040 W1, W3, W4): `from === to` writes nothing; a manual reverse move by
  the same user inside the Undo window retracts the event of the forward move instead of writing a new one;
  Undo retracts the events of the undone call.
- **Future actual dates are accepted.** No route rejects an `actualStartDate`, `actualEndDate`,
  `actualDeliveryDate`, `completedAt`, `paidDate` or `claimedDate` later than today; clients limit their
  date pickers to today. Unchanged by #2209.
- **Reverse moves.** Work items (`completed → in_progress`, `in_progress → not_started`) and household
  items (any backward move) **keep** their actual dates. Milestones clear `completedAt` when
  `isCompleted` becomes `false`. Deposits clear dates as documented under
  [`PATCH …/deposits/:depositId`](#patch-apiinvoicesinvoiceiddepositsdepositid). Undo restores the
  before-values in every case. Unchanged by #2209.
- **Work items, `not_started → completed` (changed in #2209):** a missing `actualStartDate` defaults to the
  resolved actual end date (the `actualEndDate` in the request, else the stored one, else today), no longer
  always to today. See [`PATCH /api/work-items/:id`](#patch-apiwork-itemsid).

---

### 12. `GET /api/diary-entries/related` — Planned (stories 4.12, 5.4, 5.5) 🔒

The "Site diary" tab of a task, purchase or company: **derived** from data that exists (O2 stays out, so
there are no explicit links).

**Query:** `entityType` (`work_item` · `household_item` · `vendor`, required), `entityId` (required),
`page`, `pageSize` (ADR-012).

**Response 200:** paginated `{ items: [{ ...DiaryEntrySummary, "reasons": ["vendor", "area_and_date"] }], pagination }`,
manual **saved** entries only, newest first.

| Subject | An entry is related when |
| --- | --- |
| `vendor` | `metadata.vendorId` (daily log) names the company, or a delivery's free-text `metadata.vendor` equals the company name after folding (contract 6) |
| `work_item` | its company is the task's assigned company and the entry date lies in the task's actual-or-planned window; **or** one of its photos is tagged with the task's area (or a descendant) within that window |
| `household_item` | a delivery entry naming its company (as above) within its delivery window; or a photo tagged with its area within that window |

`reasons` lets the UI label the tab "from company, photo tags and dates". **Errors:** `400
VALIDATION_ERROR`; `404 NOT_FOUND` (subject).

The `vendor` rule and the "photo tagged with the area or a descendant" test already exist as the
`vendorId` and `areaId` filters of `GET /api/diary-entries` (#2225, contract 23); this endpoint reuses
those conditions instead of a second copy.

---

### 13. `GET /api/vendors/:id/relations` — Planned (story 4.12) 🔒

Everything that names a company, for the company page's Work, Payments and Site diary tabs.

**Query:** `sections` (optional, comma-separated, default all), `limit` per section (default 50, max 200).

```json
{
  "workItems": { "total": 4, "items": [{ "id": "wi-1", "title": "Task A", "status": "in_progress", "areaPath": ["Building"] }] },
  "householdItems": { "total": 1, "items": [{ "id": "hi-1", "name": "Purchase A", "status": "planned" }] },
  "invoices": { "total": 6, "items": [{ "id": "inv-1", "kind": "quotation", "number": "0042", "amount": 3000, "status": "quotation", "paid": 1000, "stillToPay": 0, "remainingOnOffer": 2000 }] },
  "budgetLines": { "total": 3, "items": [{ "id": "bl-1", "description": "Line A", "parent": { "type": "work_item", "id": "wi-2", "label": "Task B" }, "expectedCost": 800 }] },
  "diary": { "total": 9, "latestDate": "2026-09-29" },
  "totals": { "paid": 5000, "stillToPay": 1200 }
}
```

Sources: `work_items.assigned_vendor_id`, `household_items.vendor_id`, `invoices.vendor_id`,
`work_item_budgets.vendor_id`, `household_item_budgets.vendor_id`, and contract 12 for the diary count.
Money figures from the money service. **Errors:** `400 VALIDATION_ERROR`; `404 NOT_FOUND`.

---

### 14. `POST /api/source-reports/batches/:batchId/revert` — Planned (story 4.11) 🔒

Reverts a bank-report submission: every invoice and deposit that `POST /api/source-reports/mark-claimed`
moved to `claimed` returns to the status it had before.

- `POST /api/source-reports/mark-claimed` gains `batchId` (UUID) in its response; every system event of
  that call carries `metadata.batchId` and `metadata.from` (ADR-040 W5).
- The revert reads the batch's events to know each item's previous status (`pending` or `paid`). No schema.

**Response 200:** `{ "batchId": "…", "restoredInvoiceIds": [...], "restoredDepositIds": [...] }`. The revert
writes its own events (`claimed → pending|paid`, `metadata.revertOf = batchId`).

**Errors (all-or-nothing):** `404 NOT_FOUND` — no events carry this `batchId` (unknown batch, or a
legacy batch submitted while `DIARY_AUTO_EVENTS=false`, or any batch submitted before #2223, which
started writing `metadata.batchId`); `409 CONFLICT` — an item is no longer `claimed`, or the batch
was already reverted (`details.items: [{ type, id, status }]`).

---

### 15. `GET /api/paperless/documents/:id/prefill` — Planned (story 4.9) 🔒

Document-first invoice creation **without AI**: pre-fills the New invoice / New offer dialog from
Paperless metadata.

**Response 200:**

```json
{
  "documentId": 42,
  "title": "Invoice 0042",
  "invoiceDate": "2026-01-15",
  "correspondent": "Company A",
  "suggestedVendor": { "id": "v-1", "name": "Company A", "match": "exact_folded" },
  "vendorCandidates": []
}
```

`invoiceDate` = the document's `created` date. Vendor matching uses the `fold()` function of contract 6:
an exact folded name match wins (`match: "exact_folded"`); otherwise a single folded substring match
(`"contains"`); several candidates → `suggestedVendor: null` and up to 5 `vendorCandidates`.
**Errors:** as `GET /api/paperless/documents/:id` (`404 NOT_FOUND`, `503 PAPERLESS_NOT_CONFIGURED`,
`502 PAPERLESS_UNREACHABLE`, `502 PAPERLESS_ERROR`). The document content is not returned.

---

### 16. `expectedCost` on `GET /api/work-items` — Planned (story 5.1) 🔒

`WorkItemSummary` gains `expectedCost: number | null` — ADR-039 "Expected cost" of the task's lines
(linked lines at face value, unlinked at planned gross), `null` when the task has no lines — and
`sortBy` gains `expected_cost` (nulls last). Computed for the whole page in one query through the money
service (no N+1). Contract 4's date fields are added to the same summary.

---

### 17. `GET /api/history` + event metadata — Implemented (#2223 story 2.4, #2224 story 2.5) 🔒

The History page's feed: every system event, newest first, with the display rules R1/R2 (ADR-040 §6),
bank-report submissions collapsed into one row, and optionally people's saved site diary entries.
Route `server/src/routes/history.ts`, service `server/src/services/historyService.ts` (`listHistory`).
Shared types (`shared/src/types/history.ts`): `HISTORY_EVENT_TYPES`, `HistoryEventType`,
`HISTORY_OBJECT_TYPES`, `HistoryObjectType`, `HistoryQuery`, `HistoryObjectRef`, `HistoryListResponse`;
`SystemEventBatchSummary` in `shared/src/types/systemEvent.ts`.

**Auth required**: yes (member or admin); `includeHidden` is admin only.

**Query** (`additionalProperties: false`, but Fastify's AJV runs with `removeAdditional: true`, so an
**unknown query key is ignored, never rejected**: `?bogus=1` returns `200` as if it were absent, as on
every route):

| Parameter | Type | Meaning |
| --- | --- | --- |
| `page`, `pageSize` | integer | ADR-012; `page` ≥ 1 (default 1), `pageSize` 1–100 (default 25) |
| `type` | string (≤ 300 chars) | comma-separated `HISTORY_EVENT_TYPES`, in chip order: `work_item_status`, `invoice_status`, `payment`, `submission`, `subsidy_status`, `invoice_created`, `milestone_delay`, `budget_breach`, `auto_reschedule`. Values are trimmed, empty values dropped; several values are OR-ed. The seven stored types match `entry_type`. Two are **derived**: `payment` = an `invoice_status` event with `metadata.to = 'paid'` and no `metadata.batchId` (an invoice or a progress payment / refund marked Paid); `submission` = an `invoice_status` event with a `metadata.batchId` (a bank-report submission, W5). `invoice_status` still matches every invoice-status row, Payment and Submission rows included. Bank-report rows written before #2223 carry no `batchId` and stay plain `invoice_status` rows |
| `entityType`, `entityId` | string | one object's history; **both or neither**. `entityType` is one of `HISTORY_OBJECT_TYPES` (`work_item`, `invoice`, `milestone`, `subsidy_program`); `entityId` 1–64 chars. Matches `source_entity_type` + `source_entity_id` |
| `batchId` | string (1–64 chars) | the events of one bank-report batch (`metadata.batchId`) |
| `dateFrom`, `dateTo` | `YYYY-MM-DD` | inclusive range on `entry_date` |
| `q` | string (≤ 500 chars, `SEARCH_QUERY_RAW_MAX_LENGTH`) | folded contains match (`fold()`, as `GET /api/search`) over `title`, `body`, `metadata.subjectLabel` and `metadata.vendorName`; ignored when it folds to empty. v1 events store no English text, so the snapshot labels are what makes them findable |
| `includeDiary` | boolean | also return people's **saved** site diary entries (drafts excluded, ADR-022). `type`, `entityType`/`entityId` and `batchId` filter system events only; `dateFrom`, `dateTo` and `q` apply to both |
| `showHidden` | boolean | any user: R1 off (those rows carry `hidden: true`); R2 and batch collapse stay on. Same meaning as on `GET /api/diary-entries` |
| `includeHidden` | boolean | admin only: raw rows for diagnostics — R1, R2 and batch collapse all off (R1 rows still carry `hidden: true`) |

All JSON reads of `metadata` are guarded by `json_valid` (a malformed row never fails the query).

**Response 200** (`HistoryListResponse`):

```json
{
  "items": [
    {
      "id": "de-0007",
      "entryType": "invoice_status",
      "status": "saved",
      "entryDate": "2026-05-04",
      "title": null,
      "body": "",
      "metadata": {
        "v": 1,
        "event": "status_changed",
        "from": "paid",
        "to": "claimed",
        "subjectLabel": "Company A · 0042",
        "batchId": "batch-1",
        "budgetSourceId": "src-1"
      },
      "isAutomatic": true,
      "isSigned": false,
      "sourceEntityType": "invoice",
      "sourceEntityId": "inv-1",
      "sourceEntityArea": null,
      "sourceEntityTitle": "0042",
      "sourceEntityExists": true,
      "photoCount": 0,
      "createdBy": { "id": "u-1", "displayName": "User A" },
      "createdAt": "2026-05-04T09:12:00.000Z",
      "updatedAt": "2026-05-04T09:12:00.000Z",
      "batch": {
        "batchId": "batch-1",
        "invoiceCount": 2,
        "amount": 1250.5,
        "invoiceLabels": ["0042", "0043"],
        "budgetSourceId": "src-1",
        "budgetSourceName": "Loan A",
        "budgetSourceExists": true
      }
    }
  ],
  "pagination": { "page": 1, "pageSize": 25, "totalItems": 1, "totalPages": 1 },
  "hiddenCount": 0,
  "object": null
}
```

- **`items`** are `DiaryEntrySummary` objects, exactly as on `GET /api/diary-entries` (same `repeat`,
  `hidden`, `sourceEntityExists` rules), plus the History-only `batch` on submission rows. The client
  renders the sentence from `metadata` with `renderSystemEvent` (one place for event wording, ADR-040).
- **`batch`** (`SystemEventBatchSummary`), only on a collapsed submission row, computed from **all**
  events of the batch (not only those that passed the filters):
  - `invoiceCount`: distinct invoices in the batch;
  - `amount`: per invoice, the sum of its progress-payment events' `amount` when the batch has any
    (`depositId` set; refunds, `depositEntryType = 'refund'`, count negative), else its invoice event's
    `amount`; `null` when any needed `amount` is missing; rounded to cents;
  - `invoiceLabels`: the first three invoices in batch order — the live invoice number when the invoice
    exists, else the event's snapshot `subjectLabel`; `null` for neither;
  - `budgetSourceId`: the first event's `metadata.budgetSourceId`, else `null`; `budgetSourceName` and
    `budgetSourceExists` from `budget_sources` (`budgetSourceExists: false` with a `null` name when the
    source was deleted; both `null` when the batch names no source, i.e. written before #2224).
- **`hiddenCount`** (always present): the R1 rows after collapse that match the filters, as on the diary
  list.
- **`object`** (`HistoryObjectRef | null`): set when `entityType`/`entityId` were given —
  `{ entityType, entityId, title, exists }`, `title` the live name (task or milestone title, invoice
  number, grant name; `null` when gone or unnamed), so the client can name the filter after a reload
  without a second request.

**Batch collapse ("one bank submission is one row", ADR-040 §6).** After R1 and R2, the rows of one
`metadata.batchId` that pass the filters collapse into one representative: the batch's **first** event
(`created_at ASC, id ASC`), which keeps its own place in the order and carries `batch`. Collapse is
**off** when an object filter or `batchId` is set (an object's history shows its own event; a batch filter
lists the members) and with `includeHidden`.

**Order and counts:** `entry_date DESC, created_at DESC, id DESC` (total, so paging is stable).
`pagination` counts the rows after R1, R2 and batch collapse.

**Not returned (deviation from the planned shape, #2224):** the planned item shape (`kind`, `subject`,
`params`, `actor`, `legacyText`) is dropped. Each field already has a home in `DiaryEntrySummary`
(`kind` = `isAutomatic`, `subject` = `sourceEntityType`/`Id`/`Title`/`Exists`, `params` = `metadata`,
`actor` = `createdBy`, `legacyText` = `title`/`body` of legacy rows), and a second shape would need a
second renderer for the same events. `revertible` is not returned; contract 14 (story 4.11) adds it
together with the revert action.

**Story 2.4 part (#2223):** event metadata v1 and the writer (Automatic System Event Creation above), the
data-only backfill `0047` (ADR-040 §5), and the display rules R1/R2 in
`server/src/services/systemEventDisplay.ts`, applied to automatic rows of `GET /api/diary-entries`
(additive `repeat` field) and reused here. No schema change. The site diary list passes
`automatic=false` (#2224); its `?filterMode=automatic|all` URLs are page-served redirects to `/history`
(Route Map › Page-served query maps).

**Errors:**

| HTTP Status | Error Code | When |
| --- | --- | --- |
| 400 | `VALIDATION_ERROR` | an unknown `type` value (`details.unknownTypes` lists them); only one of `entityType`/`entityId`; `entityType` not in `HISTORY_OBJECT_TYPES`; a `dateFrom`/`dateTo` not `YYYY-MM-DD`; a value out of range or too long |
| 401 | `UNAUTHORIZED` | no valid session |
| 403 | `FORBIDDEN` | `includeHidden=true` by a member |

An unknown query **key** is not an error (stripped, see Query); only an unknown **value** of `type` is.

---

### 18. Preference keys — Implemented: `attention.snoozed` (#2229), Home keys and migration 0048 (#2230); column ids Planned (story 5.1) 🔒

`/api/users/me/preferences` (unchanged endpoints) gains well-known keys, validated server-side (known
keys only; other keys keep today's free-form behaviour):

| Key | Value (JSON string) | Story |
| --- | --- | --- |
| `home.hiddenSections` | array of `HOME_HIDEABLE_SECTION_IDS`: `tidy-up` · `this-week` · `pulse` · `latest-from-site` — **implemented (#2230)** | 3.3 |
| `home.collapsedSections` | array of `HOME_COLLAPSIBLE_SECTION_IDS`: `tidy-up` only — **implemented (#2230)** | 3.3 |
| `home.movedNoticeSeen` | `"true"` or `"false"` (`"true"` once the "what moved where" notice was dismissed) — **implemented (#2230)** | 3.3 |
| `home.setupDismissed` | `"true"` or `"false"` (`"true"` once set-up mode was skipped with "Skip setup") — **implemented (#2230)** | 3.3 |
| `attention.snoozed` | object `{ "<row key>": "YYYY-MM-DD" }` (snoozed **until**, exclusive) — **implemented (#2229)** | 3.2 |
| `table.<pageKey>.columns` | unchanged key; column ids renamed where columns are renamed | 5.1 (planned) |

**Home keys (implemented, #2230).** Section ids are `HOME_SECTION_IDS` = `needs-attention` · `tidy-up` ·
`this-week` · `pulse` · `latest-from-site` (`shared/src/lib/homePreferences.ts`, the Home section order).
**`needs-attention` is not a valid `home.hiddenSections` member**: Needs attention always shows (capmap
PLT-049), so there is no "every section hidden" state. Only Tidy up collapses. A direct
`PATCH /api/users/me/preferences` with one of the four keys is validated by `validateHomePreferenceValue`
(shared, so the client and server use one rule), checked in this order:

| Rule | `reason` |
| --- | --- |
| `value` longer than 1024 characters (`HOME_PREFERENCE_MAX_LENGTH`) | `too_large` |
| Boolean keys (`home.movedNoticeSeen`, `home.setupDismissed`): `value` is not exactly the string `true` or `false` (no JSON parsing, so `" true"`, `"\"true\""`, `1` and `TRUE` are rejected) | `not_boolean` |
| Array keys: `value` does not parse as JSON | `not_json` |
| Array keys: the parsed value is not an array | `not_array` |
| Array keys: a member that is not a string in the key's tuple (e.g. `needs-attention` in `home.hiddenSections`, `pulse` in `home.collapsedSections`) | `bad_section` |
| Array keys: a repeated member | `duplicate` |

An empty array is valid (nothing hidden / nothing collapsed). Errors are `400 VALIDATION_ERROR` with
`details: { key, reason }`, e.g. `{ "key": "home.hiddenSections", "reason": "bad_section" }`. To clear a key
the client calls `DELETE /api/users/me/preferences/<key>` (unchanged). Reads are lenient on the client
(`parseHomeSectionIds`: unparsable or non-array → `[]`, unknown and repeated members dropped, result in
tuple order), so a row written before the validation existed never breaks Home; a boolean key counts as set
only when its value is exactly `true`, the same string the server accepts.

**`attention.snoozed` (implemented, #2229).** Written normally by `POST /api/attention/not-now` and
`DELETE /api/attention/not-now/:key` (contract 1), which prune entries with `until <= today` and then
evict the earliest `until` (ties by key) until the value holds at most 500 keys and at most 16 KB, whichever
limit is reached first; the entry being added is never evicted. All in one transaction. A direct
`PATCH /api/users/me/preferences` with this key is validated strictly (`validateSnoozedPreferenceValue`):
the value must be at most 16 KB (`ATTENTION_SNOOZE_MAX_BYTES`, 16 × 1024 UTF-16 code units), parse as JSON,
be a plain object, hold at most 500 entries (`ATTENTION_SNOOZE_MAX_KEYS`), every key must match
`ATTENTION_ROW_KEY_PATTERN` and every value must be a real `YYYY-MM-DD` date — else `400 VALIDATION_ERROR`
with `details: { key: "attention.snoozed", reason }` (`reason`: `too_large` · `not_json` · `not_object` ·
`too_many_keys` · `bad_key` · `bad_date`). PATCH does not prune. `DELETE /api/users/me/preferences/attention.snoozed`
clears every snooze. Reads by the attention service are lenient (bad entries ignored).

**Migration 0048 (implemented, #2230; data only, no schema change).**
`server/src/db/migrations/0048_home_hidden_sections.sql` seeds `home.hiddenSections` from the legacy
`dashboard.hiddenCards` (old card ids). A section is hidden only when **every** old card that maps into it
was hidden:

| Home section | Old dashboard cards (all must be hidden) |
| --- | --- |
| `this-week` | `upcoming-milestones`, `critical-path`, `mini-gantt` |
| `pulse` | `budget-summary`, `work-item-progress`, `invoice-pipeline` |
| `latest-from-site` | `recent-diary` |
| `needs-attention`, `tidy-up` | never hidden by the migration |

The other old cards (`source-utilization`, `subsidy-pipeline`, `quick-actions`) map to no section;
their content moved to Money pages or the top-bar New menu. It runs only for users whose `dashboard.hiddenCards` value is valid
JSON of type array (`json_valid` / `json_type` inside a `CASE`, never a bare `json_each` on unvalidated
text) and who have **no** `home.hiddenSections` row yet, and inserts a row only when at least one section is
hidden. The value is written as `JSON.stringify` would write it, in tuple order (e.g.
`["this-week","pulse"]`), with `created_at`/`updated_at` = `strftime('%Y-%m-%dT%H:%M:%fZ','now')`.
`dashboard.hiddenCards` is never modified or deleted (and no longer read). Re-running changes nothing.

**Migration (planned, story 5.1):** a later data-only migration renames column ids inside
`table.*.columns` values (the old → new id map is fixed in story 5.1). Old keys are left in place.
`theme` and `locale` are unchanged; with no `locale` preference the client follows the browser language
(§2.0 #16).

---

### 19. `GET /api/delete-impact/:entityType/:id` — Implemented (#2209, story 1.3) 🔒

A read-only dry run of a DELETE: it tells the confirmation dialog (ConfirmDialog, Style Guide › Grammar
foundations) what else the delete would remove or detach, **before** the user confirms. Each count mirrors
exactly what the matching DELETE does when it succeeds: its FK cascades and set-nulls, and the rows the
delete service removes itself (polymorphic links). Anything that makes the DELETE fail with `409` (a
reference that blocks it) is **not** an effect; the dialog learns about blockers from the DELETE's own
`409`. Trades, cost categories and purchase categories have no entry: their DELETE returns `409` whenever
anything references them, so a successful delete affects nothing else.

Shared types (`shared/src/types/deleteImpact.ts`): `DELETE_IMPACT_ENTITY_TYPES`, `DeleteImpactEntityType`,
`DELETE_IMPACT_KINDS`, `DeleteImpactKind`, `DeleteImpactEffect`, `DeleteImpactResponse`.

**Auth required**: yes (member or admin).

| Parameter | Type | Validation |
| --- | --- | --- |
| `entityType` | string | one of `area`, `orientation`, `vendor`, `invoice`, `subsidy_program`, `budget_source`, `milestone`, `work_item`, `household_item`, `diary_entry`; else `400 VALIDATION_ERROR` |
| `id` | string | 1–64 characters. For `milestone` it is the integer id; a value that is not an integer → `404 NOT_FOUND` |

**Response 200** (`DeleteImpactResponse`):

```json
{
  "entityType": "area",
  "id": "area-1",
  "effects": [
    { "kind": "childAreas", "count": 2 },
    { "kind": "photosLoseArea", "count": 5 }
  ]
}
```

- `id` echoes the path value (a milestone id as a string).
- Kinds with a zero count are **omitted**; `effects: []` means nothing else is affected.
- Within a type, effects appear in the fixed order of the table below.

| `entityType` | Exists check (else `404`) | Effects, in order (`kind`: what the DELETE does) | Blocks the DELETE (`409`), not an effect |
| --- | --- | --- | --- |
| `area` | `areas.id` | `childAreas`: descendant areas deleted with it (`parent_id` cascade); `photosLoseArea`: photos whose `area_id` is the area or a descendant (set null) | tasks or purchases in the area or a descendant |
| `orientation` | `orientations.id` | `photosLoseOrientation`: photos with this `orientation_id` (set null) | none |
| `vendor` | `vendors.id` | `contacts`: `vendor_contacts` (cascade); `tasksUnassigned`: `work_items.assigned_vendor_id` (set null); `purchasesUnassigned`: `household_items.vendor_id` (set null); `costLinesUnassigned`: `household_item_budgets.vendor_id` (set null) | invoices; `work_item_budgets` lines with this vendor |
| `invoice` | `invoices.id` (any vendor) | `progressPayments`: `invoice_deposits` (cascade); `costLinesUnlinked`: `invoice_budget_lines` rows (cascade; the cost lines themselves stay); `documentLinks`: `document_links` with `entity_type = 'invoice'` (deleted by the service) | none |
| `subsidy_program` | `subsidy_programs.id` | `purchasesUnlinked`: `household_item_subsidies` (cascade); `documentLinks` (`entity_type = 'subsidy_program'`) | `work_item_subsidies` links |
| `budget_source` | `budget_sources.id` | `progressPaymentsUnassigned`: `invoice_deposits.budget_source_id` (set null); `documentLinks` (`entity_type = 'budget_source'`) | work-item and household-item cost lines; the discretionary source |
| `milestone` | `milestones.id` | `tasksUnlinked`: `milestone_work_items` (cascade); `dependencies`: `work_item_milestone_deps`, tasks waiting on the milestone (cascade); `purchaseDependencies`: `household_item_deps` with `predecessor_type = 'milestone'` (deleted by the service) | none |
| `work_item` | `work_items.id` | `costLines`: `work_item_budgets` (cascade); `invoiceLinks`: `invoice_budget_lines` on those cost lines (cascade); `subtasks`: `work_item_subtasks` (cascade); `notes`: `work_item_notes` (cascade); `taskDependencies`: `work_item_dependencies` where the task is predecessor **or** successor (cascade); `milestoneLinks`: `milestone_work_items` (cascade); `milestoneWaits`: `work_item_milestone_deps` (cascade); `purchaseDependencies`: `household_item_deps` with `predecessor_type = 'work_item'` (deleted by the service); `grantLinks`: `work_item_subsidies` (cascade); `documentLinks` (`entity_type = 'work_item'`) | none |
| `household_item` | `household_items.id` | `costLines`: `household_item_budgets` (cascade); `invoiceLinks`: `invoice_budget_lines` on those cost lines (cascade); `notes`: `household_item_notes` (cascade); `taskDependencies`: the purchase's own "waits for" rows in `household_item_deps` (`household_item_id` = this purchase; each predecessor is a task or a milestone; cascade). The kind name is shared with `work_item`, where it counts task-to-task dependencies; on a purchase it counts what the purchase waits for; `grantLinks`: `household_item_subsidies` (cascade); `documentLinks` (`entity_type = 'household_item'`) | none |
| `diary_entry` | `diary_entries.id` | `photos`: photos with `entity_type = 'diary_entry'` (files and rows deleted by the service) | none |

**Blockers stay out of this endpoint (decision A5, #2218).** The Areas index asked for its blocking task
and purchase counts here. They are not added: blockers are not effects, and the page already holds them
exactly (the client roll-up of contract 10's direct `total` counts equals the `AREA_IN_USE` condition). A
stale `409 AREA_IN_USE` makes the page refetch and show the blocked state. A screen that must show
blockers without holding such counts gets a separate `blockers` field through the architect, never a new
effect kind.

Not reported: rows that only belong to the record's own configuration and disappear with it
(`subsidy_program_categories`). A diary entry's effects are returned for automatic entries too, because
their DELETE is allowed (#808).

**Error responses:**

| HTTP Status | Error Code | When |
| --- | --- | --- |
| 400 | `VALIDATION_ERROR` | `entityType` not in the list, or `id` empty or longer than 64 characters |
| 401 | `UNAUTHORIZED` | No valid session |
| 404 | `NOT_FOUND` | No record of that type with that id (for `milestone`, also a non-integer id) |

---

### 24. `GET /api/home/week`, `/pulse`, `/setup` — Implemented (#2230, story 3.3) 🔒

Three read-only aggregates behind the Home page (wiki Architecture › Home). Routes
`server/src/routes/home.ts`, service `server/src/services/homeService.ts`, types
`shared/src/types/home.ts` (exported from `@cornerstone/shared`). No schema change, no write.

**Auth:** session required (`401 UNAUTHORIZED`), member or admin alike. `/week` and `/pulse` are
household-wide (every user sees the same answer); `/setup` omits the admin-only steps for members.
**Request:** no path parameters, no body; unknown query keys are stripped (repo-wide AJV
`removeAdditional`), not rejected. **Errors:** `500 INTERNAL_ERROR` only (plus `401`).
**No UI words:** like contract 1, responses carry ids, stored values, dates, amounts and counts; the client
words them in the UI language. **One "today":** the server's UTC date for the request (the scheduling
engine's `todayUtc()` rule), so `/week` and `GET /api/attention` agree on every day.

#### `GET /api/home/week`

The dated items of the next three weeks: tasks that start or end, payments due, deliveries and milestones,
from today to today + 20 (`HOME_AGENDA_DAYS = 21`). The client shows the first 7 days
(`HOME_WEEK_DAYS`) as "This week" and the rest behind "Next 14 days". Before computing, the route runs
`ensureDailyReschedule` (as `GET /api/attention` does), so tasks and purchases carry that day's dates.

**Response 200 — `HomeWeekResponse`** (synthetic example):

```json
{
  "today": "2026-03-10",
  "from": "2026-03-10",
  "to": "2026-03-30",
  "items": [
    {
      "key": "starts:work_item:wi-5",
      "kind": "starts",
      "date": "2026-03-10",
      "subject": { "type": "work_item", "id": "wi-5", "label": "Task C",
                   "area": { "id": "a-2", "name": "Ground floor", "color": null,
                             "ancestors": [{ "id": "a-1", "name": "Building", "color": null }] } },
      "link": { "route": "workItem", "params": { "id": "wi-5" }, "query": {} },
      "companyName": "Company A",
      "amount": null,
      "recordKind": null,
      "schedule": { "isLate": false, "lateDays": null, "isHeldUp": true, "isCritical": true },
      "heldUpBy": { "id": "wi-4", "label": "Task B" }
    },
    {
      "key": "payment:progress_payment:dep-7",
      "kind": "payment",
      "date": "2026-03-12",
      "subject": { "type": "progress_payment", "id": "dep-7", "label": "INV-0050", "area": null },
      "link": { "route": "invoice", "params": { "id": "inv-6" }, "query": { "payment": "dep-7" } },
      "companyName": "Company B",
      "amount": 1500,
      "recordKind": "invoice",
      "schedule": null,
      "heldUpBy": null
    },
    {
      "key": "milestone:milestone:12",
      "kind": "milestone",
      "date": "2026-03-20",
      "subject": { "type": "milestone", "id": "12", "label": "Milestone A", "area": null },
      "link": { "route": "milestone", "params": { "id": "12" }, "query": {} },
      "companyName": null,
      "amount": null,
      "recordKind": null,
      "schedule": null,
      "heldUpBy": null
    }
  ]
}
```

| Field | Rule |
| --- | --- |
| `today` / `from` / `to` | `from` = `today`; `to` = `today + 20`. Every `items[].date` lies in `[from, to]`. |
| `key` | `<kind>:<subject.type>:<subject.id>`, unique within a response. Not a "Not now" key. |
| `kind` | `HOME_AGENDA_KINDS` = `starts` · `ends` · `payment` · `delivery` · `milestone`. |
| `subject` | The same `AttentionSubject` shape and the same type/id an attention row about that record carries (contract 1), so the client can drop repeats: a task `work_item`, a final payment `invoice` (the invoice id), a progress payment `progress_payment` (the deposit id), a purchase `household_item`, a milestone `milestone` (id as a string). `area` is set for tasks and purchases. |
| `link` | `{ route, params, query }` built by `attentionLinkOf` (`services/shared/attentionLinks.ts`), the one place for attention deep links: a task → `workItem {id}` (as N1), a payment → `invoice {id: invoiceId}` plus `payment: depositId` for a progress payment (as N4/N5), a purchase → `householdItem {id}` (as N10), a milestone → `milestone {id}` (as N3). Never a path string. |
| `companyName` | The task's assigned company, the invoice's or purchase's vendor; `null` for milestones or when none. An attribute, never an actor (Facts, not blame). |
| `amount` / `recordKind` | Payments only: the open-payment item's amount (major units, cents) and `offer` for an `invoices` row with status `quotation`, else `invoice`. `null` for every other kind. |
| `schedule` | `starts` / `ends` only: `isLate`, `lateDays`, `isHeldUp` from the projection (contract 4) and `isCritical` = the task is on `projection.criticalPath`. `null` otherwise. |
| `heldUpBy` | `starts` / `ends` of a task whose projection says `isHeldUp`: `{ id, label }` of `heldUpCauseOf(…)` (contract 1 › Held up by, the N2 folding rule), label = that task's title. `null` otherwise. |

**Items** (T = `today`; one `loadScheduleGraph` + one `projectSchedule(graph, T)`; one query per kind;
never a query per item):

| Kind | Source and predicate | `date` |
| --- | --- | --- |
| `starts` | `work_items` with `status = 'not_started'` and a stored `start_date`, whose shown start (`shownWorkItemDates`: actual start ?? projected start) lies in range | shown start |
| `ends` | `work_items` not `completed`, with a stored `end_date` and no `actual_end_date`, whose shown end (the projected end) lies in range. A task can yield both a `starts` and an `ends` item. | shown end |

A side without a stored planned date is never listed: the projection gives an undated side today's date,
which would put every undated task on today. A task with only an `end_date` yields only its `ends` item;
a task with neither date yields nothing.
| `payment` | Open-payment items (`listOpenPayments`, contract 1's N4–N6 source) with a due date in range | due date |
| `delivery` | `household_items` with `status != 'arrived'` and no `actual_delivery_date`, whose `latest_delivery_date ?? earliest_delivery_date ?? target_delivery_date` (the N10 row date) lies in range | that date |
| `milestone` | `milestones` not reached (`is_completed = 0 AND completed_at IS NULL`) with `target_date` in range | target date |

**Order:** `date` ascending, then kind in `HOME_AGENDA_KINDS` order, then `subject.label`
(case-insensitive), then `subject.id`. **Complete:** never sampled, no limit. **Repeats are not removed
on the server:** the client drops an item whose subject (type + id) is the subject of a `GET /api/attention`
row (not Tidy up), N2 group members counting as `work_item` subjects, so a late task or an overdue payment
shows once, in Needs attention.

#### `GET /api/home/pulse`

The three Pulse tiles. **Response 200 — `HomePulseResponse`** (synthetic):

```json
{
  "leftToSpend": { "expected": 12500, "best": 21000, "worst": 3000, "verdict": "on_budget" },
  "stillToPay": 4200.5,
  "stillToPayCount": 3,
  "progress": { "total": 40, "done": 12, "inProgress": 5 }
}
```

| Field | Rule |
| --- | --- |
| `leftToSpend` | `MoneySummary.leftToSpend` verbatim (contract 2, rule 7), incl. the strict `verdict` (`null` without an active funding source or a cost). |
| `stillToPay` / `stillToPayCount` | `MoneySummary.stillToPay` and `.stillToPayCount` verbatim (contract 2, rule 8): equal to the Invoices page "Open payable" card (`summary.openPayable.totalAmount` / `.count`). |
| `progress` | `total`, `done`, `inProgress` = `listWorkItems(db, { pageSize: 1, status })` `pagination.totalItems` with `status` unset / `completed` / `in_progress` — the same query `GET /api/work-items` runs, so each equals the Tasks list count for that filter by construction. |

One `computeProjectMoney` run per request; no money figure is computed here.

#### `GET /api/home/setup`

The set-up checklist. **Response 200 — `HomeSetupResponse`** (synthetic, admin caller):

```json
{
  "coreComplete": false,
  "steps": [
    { "id": "house", "done": true },
    { "id": "areas", "done": true },
    { "id": "funding", "done": false },
    { "id": "companies", "done": true },
    { "id": "tasks", "done": false },
    { "id": "household", "done": false },
    { "id": "backups", "done": null },
    { "id": "firstLog", "done": false }
  ]
}
```

| Step (`HOME_SETUP_STEPS` order) | `done` when |
| --- | --- |
| `house` | The household name setting is non-empty after trimming. |
| `areas` | At least one `areas` row. |
| `funding` | An `active` funding source with `total_amount > 0`. |
| `companies` | At least one `vendors` row. |
| `tasks` | A task with a `start_date` or `end_date` whose money-service expected cost (`BreakdownMoney.workItems[id].expectedCost.expected`) is above 0. The money run happens only when a dated task exists. |
| `household` (admin only) | More than one user without `deactivated_at`. |
| `backups` (admin only) | `BACKUP_CADENCE` is set, else the backup directory holds at least one archive (`listBackups`). If listing throws, `done` is `null` (could not be checked) and the server logs a warning with the error name only, **never the path**. |
| `firstLog` | A saved, non-automatic diary entry. |

`steps` follows `HOME_SETUP_STEPS` and **omits** `household` and `backups` for members (they are not
returned as `false`). `coreComplete` = the five `HOME_SETUP_CORE_STEPS` (`house` … `tasks`) are all `true`.
Set-up mode is a client rule: Home shows the checklist while `coreComplete` is false and the caller has no
`home.setupDismissed` preference (contract 18); steps 6–8 are listed but never keep Home in set-up mode.

**Security:** read-only aggregates of data every member and admin already reads (tasks, invoices,
purchases, milestones, money summary); no user names, e-mails or ids are returned; the user count and
backup state go to admins only, as booleans; the backup path is never returned or logged; all queries are
bound drizzle `sql` templates with no caller input.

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

| Date       | Page Section                                                                                                                                                                                                                                                                                                                                                                             | Deviation                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                          | Resolution                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                  |
| ---------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 2026-02-23 | Invoice Response Shape, Invoice Endpoints                                                                                                                                                                                                                                                                                                                                                | PR #203 added `vendorName` field to the `Invoice` interface and introduced standalone `GET /api/invoices` and `GET /api/invoices/:invoiceId` endpoints. Wiki was not updated alongside the implementation.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                         | Updated Invoice Response Shape to include `vendorName: string`. Added "Standalone Invoice Endpoints" section documenting both new endpoints. Updated pagination notes.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                      |
| 2026-02-27 | Work Item Response Shapes, Work Item Endpoints, Timeline                                                                                                                                                                                                                                                                                                                                 | PR #308 added `actualStartDate`/`actualEndDate` fields to work items and removed `blocked` from `WorkItemStatus`. Wiki was not updated alongside the implementation.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                               | Updated `WorkItemSummary`, `WorkItemDetail`, and `TimelineWorkItem` types to include `actualStartDate`/`actualEndDate`. Updated `WorkItemStatus` to remove `blocked`. Updated POST/PATCH request bodies and validation. Added auto-population documentation. Updated JSON examples.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                         |
| 2026-03-03 | Household Item Response Shapes, Work Item Link Endpoints, Timeline                                                                                                                                                                                                                                                                                                                       | PR #416 replaced `household_item_work_items` with `household_item_deps` dependency model. Wiki was not updated alongside the implementation.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                       | Replaced `workItems` with `dependencies` on `HouseholdItemDetail`. Added `earliestDeliveryDate`/`latestDeliveryDate`/`budgetSummary` to `HouseholdItemSummary`. Replaced "Work Item Link Endpoints" section with "Dependency Endpoints" (GET/POST/DELETE). Updated reverse endpoint from `/household-items` to `/dependent-household-items`. Added `householdItems` array and `TimelineHouseholdItem` type to `TimelineResponse`.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                           |
| 2026-03-06 | Household Item Response Shapes, Household Item Endpoints, Budget Endpoints                                                                                                                                                                                                                                                                                                               | PR #516 (Issue #509) replaced `HouseholdItemCategory` enum with string type (FK to `household_item_categories` table). Added 5 CRUD endpoints for `/api/household-item-categories`. Updated category field docs in GET/POST/PATCH to reference category IDs. Added `budgetCategoryId` auto-assign note to HI budget POST. Wiki was not updated alongside the implementation.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                       | Updated `HouseholdItemCategory` type from enum to string. Added `HouseholdItemCategoryEntity` interface. Added "Household Item Category Endpoints" section. Updated category filter, POST, and PATCH field docs to reference category IDs. Updated JSON examples. Added `budgetCategoryId` auto-assign note to HI budget POST endpoint.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                     |
| 2026-06-16 | Orientation Endpoints                                                                                                                                                                                                                                                                                                                                                                    | The full `/api/orientations` CRUD surface (added by Issue #1674 / PR #1676) was never documented in the API Contract. PR #1725 (Issue #1723) then expanded the `GET /api/orientations` `search` parameter from name-only to name-OR-description matching, surfacing the gap.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                       | Backfilled the entire "Orientation Endpoints" section (response shape + all five CRUD endpoints) with the current `search` semantics documented as name-or-description, case-insensitive. Source of truth: `server/src/routes/orientations.ts` + `orientationService.listOrientations`.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                     |
| 2026-07-30 | Source Report Response Shape, Tagged-deposit aggregation                                                                                                                                                                                                                                                                                                                                 | PR #1894 review found the wiki's Rail A description encoded the pre-fix, double-counting residual semantics ("deposits with non-null `budget_source_id` are excluded from the pro-rata pool entirely"), and `invoices[].isSplit` was documented as budget-line-derived only, while commit 86a9770a widened it to a UNION over budget lines AND tagged deposits.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                    | Rewrote the Rail A bullet: a tagged deposit loses only its pro-rata line apportionment and stays in the residual denominator (matching legacy `splitByDeposits`); added the cross-source reconciliation invariant with a worked example. Rewrote `isSplit` to the union-of-both-arms definition. Source of truth: `splitByDepositsExcludingTagged` + the isSplit UNION query in `sourceReportService.ts`.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                   |
| 2026-08-02 | `POST /api/source-reports/generate-content` Response Shape                                                                                                                                                                                                                                                                                                                               | PR #1944 review found the page still documented the pre-#1931 two-tier length caps (`letterSubject` 200, `letterBody` 3000, `descriptions` 300) and described the prompt/validator divergence as deliberate ("Length limits are two-tier and deliberately slack"), inviting its reintroduction after PR #1944 collapsed both to a single source of truth.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                          | Updated the response field table to plain descriptions with no restated numbers. Rewrote the length-limits bullet to state the single set of values (150/2000/200) and name `REPORT_CONTENT_LIMITS` in `server/src/services/budgetExtraction/contentLimits.ts` as the sole source of truth. Updated the endpoint's story reference to "Story #1901, revised by #1931". Left the unrelated prompt-input truncation note (500/300 chars, `reportContentGenerationService.ts`) untouched.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                      |
| 2026-08-04 | Source Report Response Shape (`invoices[].budgetLines`)                                                                                                                                                                                                                                                                                                                                  | The PR #1902 review (architect finding M2, deferred to a wiki-only pass and tracked as issue #1914) found `invoices[].budgetLines` documented as "all ibl lines per invoice (even portion 0)". The service filters Rail A on `budget_source_id = :sourceId` before building per-line detail, so lines funded by _other_ sources are absent entirely rather than present with `allocatedPortion: 0`. The "even portion 0" clause was also unconditionally wrong: `claim` reports skip zero-contribution lines. Consumers reading the old text could infer split-funding from `budgetLines.length` or from `sum(allocatedPortion) < invoiceAmount` — both proxies that misclassify deposit-only splits, and both load-bearing for the #1898/#1965 legend annotations and the planned `splitKind` work (#1911).                                                                                                                                                                                                                       | Wiki was outdated; code is correct. Rewrote the field description to state source-scoping and added a "Budget Line Scope" note recording that the array is a subtraction basis rather than an inventory, that `isSplit` (the UNION over lines **and** tagged deposits) is the only answer to multi-source funding, and the `claim`-only zero-contribution filter. Source of truth: the Rail A query and step-h loop in `server/src/services/sourceReportService.ts`.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                        |
| 2026-08-04 | Environment Variables (Auth)                                                                                                                                                                                                                                                                                                                                                             | While documenting the new `AUTH_RATE_LIMIT_MAX`/`AUTH_RATE_LIMIT_WINDOW` variables (PR #1989), the auth env-var table was found to be missing `TRUST_PROXY`, which has existed since the session work and is load-bearing for the per-IP login rate limit. Separately, the table still documents `OIDC_REDIRECT_URI`, which does not exist in `server/src/plugins/config.ts` — the callback URL is derived from `EXTERNAL_URL` (falling back to the request host), and OIDC is enabled by three variables, not four.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                               | Added the `TRUST_PROXY` row plus a "Rate Limiting (Auth)" subsection covering the 429 shape, headers, and the proxy caveat. Source of truth: `server/src/plugins/config.ts`, `server/src/plugins/rateLimitPlugin.ts`, `server/src/routes/auth.ts`. **Resolved by issue #1992** (2026-08-06): the `OIDC_REDIRECT_URI` row was dropped from this page and from Architecture, the gate restated as the three variables `config.ts:142` reads, `EXTERNAL_URL` added to both auth tables, and the derived redirect URI documented (`server/src/routes/oidc.ts:45`). Wiki-only change; no production code touched. **Correction to the observation above:** this entry named "the CLAUDE.md env-var table" as part of the discrepancy. It never was — CLAUDE.md has never documented `OIDC_REDIRECT_URI` and already lists `EXTERNAL_URL`, so the correction was wiki-only and CLAUDE.md needed no edit (source: `CLAUDE.md`, Environment Variables table).                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                       |
| 2026-08-04 | Rate Limiting (Auth)                                                                                                                                                                                                                                                                                                                                                                     | The section stated the login limit is "rate limited per client IP" and "keyed on the real client IP", describing the raw address as the bucket key. That was never accurate for IPv6 under `@fastify/rate-limit` 11.2.0, whose default `keyGenerator` normalizes `request.ip` (IPv4-mapped unwrapping plus /64 truncation). The wording also actively invited the CVE-2026-15144 regression (issue #1995): a custom `keyGenerator` returning `request.ip` verbatim looks like a faithful implementation of the documented behaviour while silently removing the /64 grouping that prevents address-rotation bypass.                                                                                                                                                                                                                                                                                                                                                                                                                | Wiki was outdated and misleading; code (after PR #1998, refined in PR #1999) is correct. Replaced "per client IP" with "per client identity" and added a "Rate-Limit Key" subsection with a per-address-form key table (IPv4 → per-address, IPv4-mapped → dotted IPv4, other IPv6 → /64 prefix in canonical form), the reason the /64 grouping is load-bearing, and the subnet width in force. The first pass of this entry also recorded a "do not add a `keyGenerator`" instruction, which PR #1999 invalidated: `rateLimitPlugin` needs an explicit override, because `request.ip` is typed `string` but can be `null` at runtime (`normalizeIP` dereferences it) and because the library applies its own normalization only for the exact `defaultKeyGenerator` reference. The subsection now documents the actual generator — `rateLimitKeyGenerator`, returning `normalizeIP(request.ip ?? 'unknown', IPV6_SUBNET)` with the same `IPV6_SUBNET` supplied as the plugin's `ipv6Subnet` — plus the invariants any change to it must preserve, rather than telling readers to avoid a generator. Source of truth: `normalizeIP`/`defaultKeyGenerator` and the generator-identity gate in `@fastify/rate-limit` 11.2.0 (`defaultIPv6Subnet = 64`), and `rateLimitKeyGenerator` in `server/src/plugins/rateLimitPlugin.ts`.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                |
| 2026-08-05 | Source Report Response Shape (`invoices[].splitKind`)                                                                                                                                                                                                                                                                                                                                    | Issue #1911: `invoices[].isSplit` told bank reporters _that_ an invoice's funding spans multiple sources but not _why_, forcing readers back to the dead `†`/`‡` footnote-glyph mechanism (removed by #1959) to distinguish a foreign budget line from a foreign tagged deposit. The wiki previously flagged this as "any future `splitKind` discriminator (#1911)" — now implemented.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             | Added `invoices[].splitKind: 'lines' \| 'deposits' \| 'both' \| null` alongside the retained `isSplit`. Documented the per-arm predicate ("a source ≠ the requested `sourceId` exists in this arm", not "this arm has ≥2 distinct sources") and the structural invariant `splitKind !== null` iff `isSplit === true`. Updated the JSON example and the now-implemented forward-reference at the `budgetLines` "Absence of a second line" note. Source of truth: the rewritten split-detection UNION query (with a per-row `origin` literal and two conditional aggregates) in `server/src/services/sourceReportService.ts`.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                 |
| 2026-09-30 | `PATCH /api/vendors/:vendorId/invoices/:invoiceId` (`amount`, `ITEMIZED_SUM_EXCEEDS_INVOICE`)                                                                                                                                                                                                                                                                                            | While documenting #2107, the page said that lowering `amount` below the invoice's itemized total returns `400 ITEMIZED_SUM_EXCEEDS_INVOICE`. `updateInvoice` has never enforced this: the `data.amount` branch in `server/src/services/invoiceService.ts` (lines 580-585) checks only `amount > 0` and writes the value. The check exists only on the budget-line side (`invoiceBudgetLineService.ts` lines 348, 435, 676) and in auto-itemize (`invoiceAutoItemizeService.ts:532`). A PATCH can therefore leave `remainingAmount` negative.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                       | **The contract is the source of truth; the code is wrong.** Every other write path enforces the invariant, including the new `convert-quotation` endpoint. The `amount` row and the error row now say the rule is intended but not currently enforced, and link #2108, which tracks adding the check to `updateInvoice`. When #2108 lands, remove both qualifiers.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                          |
| 2026-09-30 | `POST` / `PATCH /api/vendors/:vendorId/invoices[/:invoiceId]` (`notes`, `status`)                                                                                                                                                                                                                                                                                                        | While documenting #2107, both request tables gave `notes` a maximum of 2000 characters. Both route schemas in `server/src/routes/invoices.ts` (lines 30 and 53) have allowed `maxLength: 10000` since Story #144 (commit `65ec6f23`); 2000 was never implemented. The `POST` table also listed `status` as `pending`, `paid`, `claimed` and omitted `quotation`, which the create schema accepts (line 28). The "Notes on invoice status" list omitted `quotation` as well.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                        | **The code is the source of truth.** Both tables now say 10000, and the `POST` status list and the status notes include `quotation`. The new `convert-quotation` endpoint uses the same 10000 limit, applied to the combined notes plus history line. No code change is needed and no issue was filed.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                      |
| 2026-09-30 | Error Codes table                                                                                                                                                                                                                                                                                                                                                                        | While adding `INVOICE_NOT_QUOTATION` (#2107), a cross-check against the `ErrorCode` union in `shared/src/types/errors.ts` (58 members) found that the central table, which says it lists that union, was missing 33 codes. These included `REFUND_EXCEEDS_INVOICE`, `ITEMIZED_SUM_EXCEEDS_INVOICE` and `DUPLICATE_DOCUMENT_LINK`, which are documented only in per-endpoint tables.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                | Added `ITEMIZED_SUM_EXCEEDS_INVOICE` (400), `DUPLICATE_DOCUMENT_LINK` (409), `REFUND_EXCEEDS_INVOICE` (400) and `INVOICE_NOT_QUOTATION` (409), with statuses verified against `server/src/errors/AppError.ts` and `documentLinkService.ts`. Widened the `DEPOSITS_EXCEED_INVOICE_TOTAL` description to cover the net-of-refunds use. The other 29 codes are tracked in #2110.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                               |
| 2026-09-30 | `POST /api/invoices/:invoiceId/convert-quotation` (request body, `VALIDATION_ERROR`)                                                                                                                                                                                                                                                                                                     | The first version of this section (wiki `ff8c899`) had three errors. It listed "unknown field" as a `400 VALIDATION_ERROR` cause, but Fastify's default AJV `removeAdditional: true` strips unknown properties despite `additionalProperties: false`, and the request succeeds (the QA route test asserts 200). It said an omitted `dueDate` is kept without being checked against the new `date`, which described an interim backend. And it said a date need only "parse", although `new Date()` rolls `2026-02-31` over to March 3.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             | Found in the dev-team-lead round-1 review of #2107. Removed "unknown field" from the 400 row and added a note that unknown properties are silently dropped. The backend now checks the **effective** due date (sent or stored) against `date` and validates dates by round-trip (`toISOString().slice(0, 10) === value`) in `server/src/services/quotationConversionService.ts`. The `date`, `dueDate` and error rows now describe this behaviour.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                          |
| 2026-09-30 | `POST /api/invoices/:invoiceId/convert-quotation` (validation order)                                                                                                                                                                                                                                                                                                                     | The PR #2112 architect review (F1/F2) found two problems in the order list. It started at the status check, leaving out the request-schema validation (400) and the invoice-not-found check (404) that run first. And the implementation looked up the document link and made its 409 decision **after** the invoice and line writes (the transaction still rolled back), so "every validation runs before any write" was false.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                   | Listed all nine checks, with schema validation and not-found at the top. The backend moved the document-link lookup and 409 decision to right after the deposit check, before any write, and the list and the atomicity bullet now say so.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                  |
| 2026-09-30 | Authentication (overview, local login, `GET /api/auth/oidc/callback`, User Response Shape, Error Codes)                                                                                                                                                                                                                                                                                  | Issues #1865 and #2026. The page documented automatic provisioning of a `member` account on first OIDC login, a lookup keyed on `(auth_provider='oidc', oidc_subject)`, and an `email_conflict` redirect / `EMAIL_CONFLICT` (409) code for an OIDC email matching a local account. `EMAIL_CONFLICT` was never emitted by the server, and the conflict behaviour locked the setup admin out of OIDC entirely. Separately (#2026), the callback leg built the token-exchange `redirect_uri` from the request origin only, ignoring `EXTERNAL_URL`, so the "Environment Variables (Auth)" paragraph describing a single derivation was true for the login leg only.                                                                                                                                                                                                                                                                                                                                                                   | Contract changed deliberately (ADR-035): OIDC never self-registers; the callback resolves subject match, then an email-present check (`OIDC_MISSING_EMAIL`, 403, redirect `missing_email` — moved after the subject lookup so a bound subject needs no email claim), then a verified-email gate, then a case-insensitive email match (exact preferred, ambiguous = no match), then links by setting `oidc_subject`. Redirect codes `oidc_email_unverified` and `oidc_no_matching_account` and error codes `OIDC_EMAIL_UNVERIFIED`/`OIDC_NO_MATCHING_ACCOUNT` (403) added; `email_conflict`/`EMAIL_CONFLICT` removed. `oidcLinked: boolean` added to every user response; local login documented as working for linked accounts. For #2026 the Environment Variables (Auth) paragraph needed no rewording — the fix makes it true for both legs; step 2 of the callback behaviour now says so. Source of truth: `server/src/routes/oidc.ts`, `server/src/services/userService.ts`, `shared/src/types/`.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                      |
| 2026-09-30 | `GET /api/auth/oidc/callback` step 3, User Response Shape                                                                                                                                                                                                                                                                                                                                | PR #2121 architect review. Step 3 said the callback extracts `name`/`preferred_username`; the implementation stopped reading any name claim once OIDC no longer creates accounts. The User Response Shape showed `oidcLinked: boolean` without saying that the shared TypeScript type declares it optional.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                        | Step 3 now lists only `sub`, `email` and `email_verified`, and states the strict `true` rule. A note under the User Response Shape says the server always emits `oidcLinked` and that the shared type is optional only for fixture compatibility (#2123 tracks making it required). Source of truth: `server/src/services/oidcService.ts`, `shared/src/types/user.ts`.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                      |
| 2026-09-30 | Invoices and Invoice Deposits (`PATCH /api/vendors/:vendorId/invoices/:invoiceId`, `POST`/`PATCH /api/invoices/:invoiceId/deposits`, `convert-quotation`, auto-itemize commit, Error Codes)                                                                                                                                                                                              | Resolves #2108, #2109 and #2113. The earlier 2026-09-30 #2108 entry marked the invoice `amount` rule as intended but not enforced; this page also described a gross per-type deposit rule with a known gap (#2109), and `isValidIsoDate` accepted impossible dates such as `2026-02-31` because `new Date()` rolls them over (#2113).                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                              | **Code fixed; qualifiers removed.** `updateInvoice` now rejects an amount decrease below the itemized total (`ITEMIZED_SUM_EXCEEDS_INVOICE`) or below deposits net of refunds (`DEPOSITS_EXCEED_INVOICE_TOTAL`), in one transaction with the write. Deposit-type entries use the net rule on create and on amount increase; refunds keep the gross rule; decreases are never checked. `DEPOSITS_EXCEED_INVOICE_TOTAL` details on the deposit endpoints gained `refundTotal`, `netDeposits` and a net `availableHeadroom`. One shared UTC round-trip `isValidIsoDate` now backs invoice, deposit and auto-itemize dates. Residual gap (lowering or deleting a refund) documented in the Invoice Deposits intro.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                              |
| 2026-09-30 | Error Codes (central table), HTTP Status Codes                                                                                                                                                                                                                                                                                                                                           | Issue #2110. The central Error Codes table listed 32 codes against a 60-member `ErrorCode` union: 29 union members were missing (`ACCOUNT_LOCKED`, `RATE_LIMIT_EXCEEDED`, the five `BACKUP_*`/`RESTORE_*` codes, the three `PAPERLESS_*` codes, the four `LLM_*` codes, `PAYLOAD_TOO_LARGE`, the four diary codes, `AREA_IN_USE`, `TRADE_IN_USE`, `DISCRETIONARY_SOURCE`, `SAME_SOURCE`, `EMPTY_SELECTION`, `STALE_OWNERSHIP`, `INVOICES_NOT_CLAIMABLE`, `MUTUALLY_EXCLUSIVE_BUDGET_LINK`, `BUDGET_LINE_ALREADY_LINKED`, `BUDGET_LINE_ALREADY_ASSIGNED`), and one row (`SETUP_REQUIRED`) is not in the union at all — setup state is the `setupRequired` boolean on `GET /api/auth/me`. The rows for `CIRCULAR_DEPENDENCY` and `DUPLICATE_DEPENDENCY` presented them as the top-level `code` of dependency-create responses, but those services throw `ConflictError` with the reason in `details.code`, so the wire `code` is `CONFLICT`. The HTTP Status Codes table omitted 413, 423, 429 and 503, and scoped 502 to OIDC only. | Table re-derived from `shared/src/types/errors.ts` on `beta`; now 60 rows, one per union member, none extra. Each status is taken from the code's `AppError` subclass or `new AppError(...)` call site (`server/src/errors/AppError.ts`, `routes/auth.ts`, `routes/users.ts`, `routes/oidc.ts`, `routes/paperless.ts`, `routes/invoiceAutoItemize.ts`, `services/paperlessService.ts`, `plugins/rateLimitPlugin.ts`), not from per-endpoint tables. Three members have no emitting path and are marked Reserved: `OIDC_ERROR` (provider failures redirect with `oidc_error`), `MUTUALLY_EXCLUSIVE_BUDGET_LINK` (subclass exists, never thrown), and `BACKUP_NOT_CONFIGURED` (guard unreachable, see the Backup row below). `CIRCULAR_DEPENDENCY` is top-level only from `routes/schedule.ts`. `CONFLICT`, `VALIDATION_ERROR` and `INTERNAL_ERROR` rows now mention the `details.code` carrier and the errorHandler's FST_* fallback mapping. HTTP Status Codes table extended. Whether the dependency services should emit the specific code at top level (the client already has `errors.json` keys for both) is a code question, not a doc one, and is left to a follow-up.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                               |
| 2026-09-30 | Backup & Restore Endpoints (intro, five per-endpoint error tables, Configuration)                                                                                                                                                                                                                                                                                                        | Issue #2023. The section said every backup endpoint returns `503 BACKUP_NOT_CONFIGURED` when `BACKUP_DIR` is not set, listed that 503 in each endpoint's error table, and gave `BACKUP_DIR` no default. `server/src/plugins/config.ts` defaults it to `/backups` (`getValue('BACKUP_DIR') ?? '/backups'`, and `getValue` maps an empty string to `undefined`), so `backupEnabled = !!backupDir` is always `true` and the 503 cannot fire from any environment configuration.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                       | User decision 2026-09-30 (issue #2023 AC4): the code is right, the docs are wrong — backups are on by default. Default set to `/backups`; intro rewritten to state backups are always enabled, that the `backupEnabled` guard in `routes/backups.ts` / `services/backupService.ts` is retained only defensively, and that a `BACKUP_DIR` inside the data directory fails at startup; the five unreachable 503 rows removed. `BACKUP_NOT_CONFIGURED` stays in the Error Codes table (it is still a union member) marked Reserved. The stale file header comment in `server/src/routes/backups.ts` ("All endpoints return 503 BACKUP_NOT_CONFIGURED if BACKUP_DIR is not set") and the client `errors.json` message are code-side and not changed by this wiki-only pass. Mirrored on the Architecture page's Deviation Log.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                  |
| 2026-09-30 | Budget Source Reports (`GET /api/source-reports`)                                                                                                                                                                                                                                                                                                                                        | Issue #2017. While renaming `budgetLines`/`deposits` to `budgetLinesForSource`/`depositsVisibleToSource` (the rename itself is recorded in the section, not here), the row for `invoices[].deposits[].budgetSourceId` said the field is `null` "if untagged or tagged to another source". A deposit tagged to another source never reaches the array: the service filters to `budgetSourceId === null \|\| budgetSourceId === sourceId` before building rows, so the field is never `null` for a foreign-tagged deposit — that deposit is absent. The old wording invited exactly the misreading #2017 exists to prevent: that the array contains every deposit, with foreign ones masked.                                                                                                                                                                                                                                                                                                                                         | Wiki was wrong; code is correct. The `budgetSourceId` row now says it is always either the requested `sourceId` or `null` (untagged), and that foreign-tagged deposits are filtered out entirely. The section also gained absence semantics for both arrays and cross-links to ADR-036. Source of truth: `server/src/services/sourceReportService.ts` (deposit filter in the per-invoice deposit fetch, `d.budgetSourceId === null \|\| d.budgetSourceId === sourceId`).                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                    |
| 2026-10-01 | Authentication Flow Overview, `GET /api/auth/oidc/callback` (Behavior, redirect table), Error Codes (`OIDC_NO_MATCHING_ACCOUNT`)                                                                                                                                                                                                                                                         | Issue #2142. The page stated that OIDC never provisions an account and that the callback reads no name claim, both per ADR-035 §1. This was accurate until #2142, which adds opt-in provisioning; the deviation is a decision change, not drift.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                   | Decision changed (ADR-035 amendment #2142, homeowner request). Behavior gains step 8 (reject or provision behind `OIDC_JIT_PROVISIONING`, default `false`), steps 9-12 renumbered, step 3 now reads `name` and `preferred_username`. Provisioning creates a `member`, `oidc` account with no password, refuses on an ambiguous email or an empty `users` table, and resolves a subject-index race by re-reading by subject. The `oidc_no_matching_account` redirect row and the `OIDC_NO_MATCHING_ACCOUNT` Error Codes row now list the three conditions. Mirrored on the Architecture page's Deviation Log.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                |
| 2026-10-01 | User Endpoints (`POST /api/users`, `POST /api/users/:id/unlock`, `GET /api/users`), Route Protection, User Response Shape                                                                                                                                                                                                                                                                | Issue #2120. `server/src/routes/users.ts` implements `POST /api/users` (admin creates a local user) and `POST /api/users/:id/unlock` (admin clears a login lockout), but neither was documented, while ADR-035 and the OIDC callback section named `POST /api/users` as the account-creation path, a dangling reference. Adjacent drift found in the same pass: `GET /api/users` was labelled "Admin only" with a `403 FORBIDDEN` row, but the route has no `requireRole` and any authenticated user may call it; its example duplicated the `oidcLinked` key; Route Protection named a `preHandler` hook (the auth hook is `preValidation`) and omitted `POST /api/auth/logout` and `GET /api/health/ready` from the public list; User Response Shape implied `updatedAt`/`deactivatedAt` are emitted only by some endpoints.                                                                                                                                                                                                     | Page was incomplete or wrong; code is the source of truth (`routes/users.ts`, `services/userService.ts` `createLocalUser`/`findByEmail`/`unlockUser`/`resetLoginAttempts`, `plugins/auth.ts` `PUBLIC_ROUTES`/`requireRole`, `errors/AppError.ts`, on `beta`). Both endpoints added with body schema, response, error table and check order; recorded that `POST /api/users` wraps the user in `{ user }` (PATCH returns it bare), allows 255-char display names (PATCH caps at 100), requires 8-char passwords (self-service change requires 12), and compares email case-sensitively including deactivated accounts. `GET /api/users` relabelled to any authenticated user, `403` row replaced by the `400` an unknown query parameter produces, duplicate key removed. Route Protection rewritten from `PUBLIC_ROUTES`. Whether `GET /api/users` _should_ be admin-only, and whether the two `displayName`/password limits should align, are product questions, not doc ones; the page now states what the code does. Correction to the observation above (2026-10-02, #2122): the resolution documented that an unknown property on `POST /api/users` and an unknown query parameter on `GET /api/users` return `400`. Neither does: both schemas declare `additionalProperties: false`, and Fastify's default AJV configuration (`removeAdditional: true`; `buildApp` in `server/src/app.ts` passes no `ajv` options) strips the extra keys, so the request succeeds without them. Verified with `app.inject` on a probe route; `users.test.ts` already pins the stripping on `PATCH /api/users/me`. Both endpoints now say so, and the `GET /api/users` `400` row is removed. The two product questions are answered by #2122 (see the 2026-10-02 row): the limits are aligned; `GET /api/users` stays open to any authenticated user. |
| 2026-10-01 | Invoice Deposits (intro sum invariants, `PATCH` and `DELETE /api/invoices/:invoiceId/deposits/:depositId` error tables), Error Codes (`DEPOSITS_EXCEED_INVOICE_TOTAL`)                                                                                                                                                                                                                   | Issue #2127 (residual gap closed). The intro documented a "Residual gap (not guarded)": lowering a refund's amount or deleting a refund was not checked against the net rule, so deposits net of refunds could exceed `invoice.amount` and later deposit-type writes were blocked until someone resolved the state. The 2026-09-30 #2108/#2109/#2113 row recorded that gap as documented, not fixed.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                               | **Code fixed; gap paragraph removed.** `invoiceDepositService` now rejects a refund-type `PATCH` that lowers the amount (compared in cents) and a refund-type `DELETE` with `400 DEPOSITS_EXCEED_INVOICE_TOTAL` when `Σ deposit − (Σ other refunds + newAmount) > invoice.amount` (`newAmount = 0` on delete), checked with `exceedsAmount` in the same transaction as the write. Raising a refund (gross `REFUND_EXCEEDS_INVOICE` rule), amount-neutral edits, and deposit-type decreases or deletes are never checked by this rule. New `details` contract: `{ invoiceTotal, currentDepositSum, refundTotal, requestedAmount, netDeposits, minimumRefundAmount }` with `refundTotal` excluding the entry being changed, `requestedAmount: 0` on delete, and `netDeposits` / `minimumRefundAmount = max(0, currentDepositSum − refundTotal − invoiceTotal)` rounded to cents. Intro bullets, both error tables and the Error Codes description updated.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                    |
| 2026-10-01 | Diary Entry Response Shapes, `GET /api/diary-entries` example, `PATCH`/`DELETE /api/diary-entries/:id` error tables, Error Codes (`IMMUTABLE_ENTRY`), Photo Attachments for Diary Entries, `GET /api/photos/:id/file`, `PUT`/`DELETE /api/photos/:id/annotation`                                                                                                                         | Issues #2124/#2125. `DiaryEntrySummary` omitted the `isSigned` field the code returns; the list example used the removed `hasSignature` metadata key and lacked `status`; `PATCH` listed `IMMUTABLE_ENTRY` as 400 (the error class is 403) for any signed entry; `DELETE` claimed automatic entries cannot be deleted (story #808 allows it); the diary photo table listed reorder as `POST` (it is `PATCH`) and omitted `PATCH /:id` and the annotation endpoints; the annotation error tables omitted the existing 409; three photo tables used a non-existent `UNAUTHENTICATED` code (the code is `UNAUTHORIZED`).                                                                                                                                                                                                                                                                                                                                                                                                              | Decision change plus drift. #2124: lock starts at promote, so `PATCH` returns 403 only for automatic or saved+signed entries, and all six photo mutations return 409 only for saved+signed diary entries (drafts allowed). Added `isSigned` with display-only semantics, rewrote the example, fixed DELETE, the reorder method, the 401 codes, and the annotation 409 rows. Source of truth: `shared/src/types/diary.ts`, `server/src/errors/AppError.ts`, `server/src/routes/diary.ts`, `server/src/routes/photos.ts`.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                     |
| 2026-10-01 | `POST /api/vendors` and `PATCH /api/vendors/:id` request-body tables (`email`, `notes`)                                                                                                                                                                                                                                                                                                  | Issue #2148. Both tables documented `email` as max 200 characters and `notes` as max 2000. `createVendorSchema` and `updateVendorSchema` in `server/src/routes/vendors.ts` enforce `maxLength: 255` (email, with `format: 'email'`) and `maxLength: 10000` (notes). Found while specifying client/server validation parity for the inline vendor-creation dialog.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                  | Code is the source of truth: the limits match the rest of the API (`notes` is 10000 everywhere else) and no migration constrains them. Both tables now state 255 and 10000. No code change.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                 |
| 2026-10-01 | `POST /api/invoices/:invoiceId/auto-itemize` (ExtractedLine shape, assignment modes)                                                                                                                                                                                                                                                                                                     | Issue #2149. The ExtractedLine shape listed only 5 fields; the request schema has 14 (`includesVat`, `vatRate`, `vendorName`, `confidence`, `assignedBudgetLineId`, `assignedBudgetLineType`, `assignmentMode`, `budgetCategoryId`, `budgetSourceId` were undocumented), and the page never described what `assign-existing` does. Since #1589, the code's assign-existing branch also overwrote the existing budget line's fields (description, amounts, category, source) from the extracted row, so linking an invoice line silently rewrote planned budget data.                                                                                                                                                                                                                                                                                                                                                                                                                                                               | User decision 2026-10-01: assign-existing **links only** — it creates the `invoice_budget_lines` junction row (VAT-effective `itemizedAmount`) and never modifies the referenced budget line. Orchestrator decision 2026-10-01, pending user confirmation: when the line is already linked to the invoice, by an earlier save or an earlier row of the same request, the amount is added to the existing junction row instead of inserting a second one or rejecting the row; in `replace` mode, a junction that existed before the save is first reset to the first linking row's amount (later rows in the same call add), because `replace` deletes only auto-created lines and summing would double-count a re-linked line. The `ITEMIZED_SUM_EXCEEDS_INVOICE` check also summed only the current request's lines, ignoring junction rows from earlier saves, so repeated saves could itemize past the invoice amount; it now checks the invoice's stored itemized total after the call. Code fixed in #2149; the ExtractedLine shape now lists every field and an Assignment modes subsection states both modes. `POST /api/invoices/auto-itemize/commit` shares the same `persistLines` helper (ADR-032 §4) and inherits the behavior.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                |
| 2026-10-01 | Photo Attachments for Diary Entries (signature lock), `PUT`/`DELETE /api/photos/:id/annotation` error tables, Error Codes (`IMMUTABLE_ENTRY`)                                                                                                                                                                                                                                            | The diary-bundle change (#2124/#2125) switched the six photo mutations on a saved, signed diary entry (upload, `PATCH /:id`, delete, `PATCH /reorder`, annotation `PUT`/`DELETE`) from `409 CONFLICT` to `403 IMMUTABLE_ENTRY`. The page, updated earlier the same day, documented 409.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                            | Decision change: the client renders `CONFLICT` with its generic "may already exist" copy, which misleads users, while `IMMUTABLE_ENTRY` has correct translated copy. Updated the photo section, both annotation error rows, and the `IMMUTABLE_ENTRY` error-code row (now also covers photo mutations). Source of truth: `server/src/routes/photos.ts`.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                     |
| 2026-10-01 | Diary Metadata Validation (new), Photo Attachments for Diary Entries (signature lock)                                                                                                                                                                                                                                                                                                    | PR #2152 architecture and security review. The photo lock rule said a `NULL` `status` counts as saved (impossible since migration 0033's `NOT NULL`), and the page had no diary metadata validation section at all.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                | Removed the `NULL` clause. Added a **Diary Metadata Validation** section with the signature rules, all returning 400 `INVALID_METADATA`: at most 10 per entry; object elements only; `signerName` at most 200 characters after trimming; `signatureDataUrl` a base64 `data:image/(png\|jpeg\|webp)` URL of at most 512 KB; `signedAt` parseable.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                            |
| 2026-10-01 | Diary Metadata Validation (`signerName` row)                                                                                                                                                                                                                                                                                                                                             | Correction to the same-day signature-validation entry: `signerName` was documented as capped at 200 characters after trimming; the enforced cap is 300, because vendor names may be 200 characters and the composed signer name is `vendor (signatory)`.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                           | Changed 200 to 300 with that rationale.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                     |
| 2026-10-01 | Diary Metadata Validation (request-body cap, `signedAt`, `signerName`); error tables of `POST /api/diary-entries`, `PATCH /api/diary-entries/:id`, `PATCH /api/diary-entries/:id/promote`                                                                                                                                                                                                | PR #2152 round-2 architecture review (F4). The diary create/update/promote endpoints listed no 413 although Fastify's default 1 MiB `bodyLimit` applies and the error handler maps `FST_ERR_CTP_BODY_TOO_LARGE` to `413 PAYLOAD_TOO_LARGE`; the same PR tightened `signedAt` from "parseable date" to a strict ISO-8601 timestamp of at most 64 characters and started storing `signerName` trimmed.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                               | Documented the 1 MiB body cap and 413 (row added to each of the three error tables on API-Contract), the strict `signedAt` format with `MAX_SIGNED_AT_LENGTH = 64`, and trimmed `signerName` storage. Source of truth: `shared/src/lib/diarySignatures.ts` (`SIGNED_AT_PATTERN`, `MAX_SIGNED_AT_LENGTH`), `validateMetadata` in `server/src/services/diaryService.ts`, `server/src/plugins/errorHandler.ts`.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                |
| 2026-10-01 | Diary Metadata Validation (`signedAt` row)                                                                                                                                                                                                                                                                                                                                               | PR #2152 round-3 architecture review (finding 1). Correction to the same-day F4 entry: `signedAt` was documented as capped at 64 characters (`MAX_SIGNED_AT_LENGTH`) and required to parse as a date. The implementation now validates the timestamp fields themselves; the length constant and the `Date.parse` check are gone (the anchored pattern bounds the length).                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                          | Rewrote the row to the implemented rule: `YYYY-MM-DDTHH:mm[:ss[.fff]](Z\|±HH:MM)`, an existing calendar day (leap years honoured), hour 00–23, minute/second 00–59, offset at most ±23:59. Source of truth: `shared/src/lib/diarySignatures.ts`.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                            |
| 2026-10-01 | Error Codes (table + note); dependency POSTs (work item, household item); Milestone-Work Item Link Endpoints; new Milestone Dependent and Work Item Milestone Endpoints; Milestone Response Shapes; Backup & Restore intro                                                                                                                                                               | Issues #2131, #2132, #2129. (a) Dependency-create services threw `CONFLICT` with the reason in `details.code`, though work-item dependency create already promised top-level `CIRCULAR_DEPENDENCY`/`DUPLICATE_DEPENDENCY`; the central table had been edited to describe the bug. The milestone link services threw plain `CONFLICT` for both "already linked" and a cycle, so the UI said "already linked" for a cycle. (b) `OIDC_ERROR`, `MUTUALLY_EXCLUSIVE_BUDGET_LINK` and `BACKUP_NOT_CONFIGURED` had no emitting path and were kept as Reserved. (c) Nothing said clients must not render `message`. (d) Found while routing: `POST`/`DELETE /api/milestones/:id/dependents/:workItemId`, `GET /api/milestones/:id/dependent-household-items` and the five `/api/work-items/:workItemId/milestones` endpoints were never documented, and `MilestoneDetail` omitted `dependentWorkItems`; work-item `dependent-household-items` documented an `isLate` it never returns.                                                     | Code changed to match the contract; status stays 409. `DuplicateDependencyError`/`CircularDependencyError` now give top-level codes from both dependency-create endpoints, the four milestone link endpoints (D2) and schedule; work-item dependency `details` is `{ cycle }` only. The three dead codes are deleted from `ErrorCode`, `AppError.ts` and the table, and `backupEnabled` with its guards is gone, so the backup intro states there is no 503. A note under the Error Codes table makes translate-by-`code` the rule, names the ESLint guard and its `ApiClientError#message` blind spot, bans `details.code` as a reason carrier, and records the `ERROR_CODES` lockstep test. The eight endpoints and `WorkItemDependentSummary` are documented from `routes/milestones.ts`, `routes/workItemMilestones.ts` and the services; that `isLate` is removed. Supersedes the Reserved markings and "left to a follow-up" note of the 2026-09-30 #2110 row and the defensive-guard wording of the 2026-09-30 #2023 row. Mirrored in an ADR-009 amendment and on the Architecture page.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             |
| 2026-10-01 | `POST /api/household-items/:id/dependencies`; Error Codes (`CIRCULAR_DEPENDENCY`)                                                                                                                                                                                                                                                                                                        | Issue #2131, same day as the row above. That row added a `409 CIRCULAR_DEPENDENCY` to household-item dependency create and listed it in the central table, mirroring a `detectCycle` call in `householdItemDepService`. The path was dead: household items are terminal nodes (`household_item_deps.predecessor_type` is `work_item` or `milestone`, and nothing can depend on a household item), so no cycle through one can form.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                | Code and wiki corrected together: the backend removed `detectCycle` and the `CircularDependencyError` throw from `householdItemDepService`. The per-endpoint row is removed and the central `CIRCULAR_DEPENDENCY` entry no longer lists household-item dependency create. `DUPLICATE_DEPENDENCY` is unchanged there.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                        |
| 2026-10-01 | `POST /api/invoices/:invoiceId/auto-itemize` (Assignment modes, error table); `POST /api/invoices/auto-itemize/commit` (error table)                                                                                                                                                                                                                                                     | Issue #2149 / PR #2151. The previous row recorded an orchestrator decision, pending user confirmation, that assigning an already-linked budget line (by an earlier save or an earlier row of the same request) **accumulated** into the existing junction row, with a `replace`-mode reset-then-accumulate rule.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                   | User decision 2026-10-01: "a budget line should not be linked twice". Accumulation removed. A budget line is linked to at most one invoice and at most once per request; violations (same line twice in `lines`, line linked to another invoice, `append` on a line already linked to this invoice) reject the whole request with 409 `BUDGET_LINE_ALREADY_LINKED` (`details: { budgetLineId, budgetLineType, reason }`), validated before any write. In `replace` mode a surviving link to this invoice has its `itemizedAmount` overwritten, never summed. The client picker hides lines linked to any invoice and lines chosen by another row of the draft.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                              |
| 2026-10-01 | Photo Endpoints (intro, Photo Response Shape, `GET /api/photos/:id/file`, `PUT`/`DELETE /api/photos/:id/annotation`), Photo Attachments for Diary Entries, new Photo Spots subsection                                                                                                                                                                                                    | Story #2162 architecture pass. `Photo` omitted the `areaId`, `orientationId` and `orientation` fields the code returns, and documented `thumbnailUrl` without the server-supplied `?v=<annotatedAt ?? updatedAt>` cache-buster. The annotated variant was documented as `annotated.png` / `image/png` with the upload MIME type ignored; the code stores and serves `annotated.webp` / `image/webp` and rejects any other part MIME type with 400. The `PUT` error table listed an oversized upload as 400 `VALIDATION_ERROR`; the code throws `PayloadTooLargeError` (413 `PAYLOAD_TOO_LARGE`).                                                                                                                                                                                                                                                                                                                                                                                                                                   | Drift: the code is right. Added the three fields and the real `thumbnailUrl` shape, corrected every `annotated.png`/`image/png` reference and the `PUT` request field, added the 413 row and the non-WebP 400 row, and ordered the error table by status. Added the Photo Spots subsection (`GET /api/photos/spots`, `GET /api/photos/spots/photos`) and a pointer to it from the diary photo section. Source of truth: `shared/src/types/photo.ts`, `server/src/services/photoService.ts` (`toPhoto`), `server/src/routes/photos.ts`, `server/src/errors/AppError.ts`.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                     |
| 2026-10-01 | Photo Endpoints (new `POST /api/photos`, `GET /api/photos`, `GET /api/photos/:id`, `GET /api/photos/:id/thumbnail`, `PATCH /api/photos/:id`, `PATCH /api/photos/reorder`, `DELETE /api/photos/:id` sections; `GET /api/photos/:id/file` `variant` row)                                                                                                                                   | Story #2162 architecture pass. Seven of the ten photo endpoints in `server/src/routes/photos.ts` had no section of their own, only one-line rows in the diary photo table, so their request fields, validation, status codes and ordering were documented nowhere. The `variant` row said any value other than `original` returns the annotated variant; the querystring schema is `enum: ['original']`, so any other value returns 400. `POST /api/photos` does not validate `areaId` (only `orientationId`), and because better-sqlite3 enables foreign keys, an unknown `areaId` fails the `photos.area_id` FK and returns 500 `INTERNAL_ERROR`, while `PATCH /api/photos/:id` returns 400 `VALIDATION_ERROR` "Area not found" for the same input.                                                                                                                                                                                                                                                                              | Drift plus one code defect. Added the seven sections, verified against `server/src/routes/photos.ts`, `server/src/services/photoService.ts`, `server/src/app.ts` (multipart 50 MB cap) and `server/src/plugins/errorHandler.ts`, and corrected the `variant` row and the unknown-query note. The upload `areaId` behaviour was a code bug, not a contract change: fixed in-session on story #2162 — `uploadPhoto` now looks up `areaId` (before `orientationId`) and returns 400 `VALIDATION_ERROR` "Area not found", consistent with `PATCH`. The same fix makes the upload route enforce the `GET`/reorder length limits on `entityType` (50) and `entityId` (36), returning 400 "Invalid entityType or entityId"; entity existence is deliberately not checked.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                          |
| 2026-10-01 | `POST /api/source-reports/generate-content` (response example, `letterBody` field row, Notes)                                                                                                                                                                                                                                                                                            | PR #2163 review (story #2159). The response example showed a `letterBody` opening with a salutation (`Dear Bank Officer,`) and the field row described it only as a "formal cover letter body". Since #2159 the client prints the salutation, closing formula and signature itself, and the prompt instructs the model to return the body only (German: lowercase start after the comma-terminated salutation), so the example contradicted the implementation and invited a client to expect, or a model change to emit, a duplicated greeting.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                   | Wiki was outdated; code is the source of truth. Example replaced with a body-only `letterBody`. Field row now states the salutation/closing/signature exclusion and the German lowercase start. New Notes bullet states that this is a prompt-only guarantee (`server/src/services/llmGateway/prompts.ts`), not enforced by the response validator.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                         |
| 2026-10-01 | `POST /api/invoices/:invoiceId/auto-itemize` and `/auto-itemize/commit` (VAT-effective amount); Budget Source Response Shape (`projectedAmount`); Budget Overview / Breakdown notes; Budget Source `usedAmount`/`availableAmount`; work-item and household-item `subsidy-payback` notes; `GET /api/household-items` (`totalPlannedAmount`, `budgetSummary`, planned-cost filters, Notes) | The page stated that auto-itemize grosses net lines up by a hardcoded 1.19 (the default of `effectiveLineAmount`). The code matched: auto-itemize persistence, budget overview/breakdown aggregation and the client called `effectiveLineAmount`/`effectivePlannedAmount` without a rate, so the configured `VAT_RATE` was ignored; budget-source `projectedAmount` ignored `includes_vat` entirely, under-projecting net lines. PR #2165 review (round 1) found three more VAT-blind aggregations: budget-source `usedAmount` summed raw `planned_amount` (so it disagreed with the now-grossed `projectedAmount`), the per-entity `subsidy-payback` endpoints fed raw net amounts to the subsidy engine (while overview/breakdown fed VAT-effective ones, contradicting the overview note that both use the same rules), and household-item `totalPlannedAmount`/`budgetSummary`/planned-cost filters summed raw `planned_amount` (list showed net, detail page gross).                                                          | Code is wrong. Fixed in the `fix/auto-itemize-vat-rate` PR: every gross-up uses `1 + VAT_RATE` (config `vatRate`, exposed by `GET /api/config`), and budget-source projections gross up net lines like overview/breakdown. Page now states the configured rate and documents the gross-up for overview, breakdown and `projectedAmount`. Same PR: `usedAmount`, both `subsidy-payback` endpoints and all household-item planned-cost aggregates/filters now use the VAT-effective planned amount (SQL `CASE WHEN includes_vat = 0 THEN ROUND(planned_amount * (1 + :vatRate) * 100) / 100.0 ...` with the rate bound, or `effectivePlannedAmount()` in TS); documented on each section.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                     |
| 2026-10-02 | `POST /api/backups` (error table); `POST /api/backups/:filename/restore` (Restore process, error table)                                                                                                                                                                                                                                                                                  | Issues #2129, #2132. `POST /api/backups` listed only 403 and 409, but `createBackup` throws `BackupFailedError` (500 `BACKUP_FAILED`) when `BACKUP_DIR` cannot be created or written (write probe), when the SQLite `backup()` snapshot fails, and when the tar archive cannot be created; the intro already promised "fails the backup itself with a 500" without naming the code. The restore endpoint documented 404 and 409, but the handler replied `202` first and ran every check inside `setImmediate`, so neither error could reach the client: a bad filename, a missing archive or a held lock was only logged.                                                                                                                                                                                                                                                                                                                                                                                                         | Code fixed (restore) and contract completed (backup). The restore route now calls `beginRestore` before replying: 404 `BACKUP_NOT_FOUND` for a filename failing the naming pattern or an archive that does not exist, 409 `BACKUP_IN_PROGRESS` when the lock is held (re-checked after the `stat` await), 500 `RESTORE_FAILED` for a non-`ENOENT` `stat` failure. Only then does it take the lock, send `202`, and run extraction asynchronously; asynchronous failures are logged and release the lock. The 500 `RESTORE_FAILED` row and the `BACKUP_FAILED` row were added and the Restore process paragraph rewritten to state the validate-then-202 order. `BACKUP_FAILED` and `RESTORE_FAILED` were already in the Error Codes table.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                  |
| 2026-10-02 | `POST /api/backups/:filename/restore` (Restore process, `RESTORE_FAILED` row)                                                                                                                                                                                                                                                                                                            | PR #2168 review. The row and paragraph added earlier the same day said the 500 fires for any `stat` failure other than "not found" and that the archive "must exist and be readable". `fs.stat` only needs search permission on the directory, not read permission on the file, so a mode-000 archive passed the check and failed later during asynchronous extraction, where the error never reached the client. The documented readability guarantee was never enforced.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                         | Code fixed: `beginRestore` now calls `fs.access(backupPath, R_OK)`. `ENOENT` maps to 404 `BACKUP_NOT_FOUND`, and any other failure (e.g. `EACCES`) maps to 500 `RESTORE_FAILED`. The row and paragraph now name the read-access check. The earlier 2026-10-02 row stays as written (corrections are made forward).                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                          |
| 2026-10-02 | `POST /api/backups` (Backup process); `POST /api/backups/:filename/restore` (Restore process)                                                                                                                                                                                                                                                                                            | PR #2168 review, Issue 3 (refs #2132). Backup process said the archive is the entire app data directory, which included the live database and its `-wal`/`-shm` copied non-atomically, so restore used a possibly torn copy instead of the consistent snapshot. Restore process said the archive is extracted to a temp directory and the data directory contents are replaced; the temp directory was outside the data volume (`EACCES`/`EXDEV`) and the data directory, a mount point, was renamed (`EBUSY`), so restore failed in the shipped container. The paragraph also said nothing about exit codes or rollback.                                                                                                                                                                                                                                                                                                                                                                                                          | Code fixed, decision recorded in ADR-037 (new). Backup process now describes the v2 archive (snapshot as the only database, manifest, exclusions). Restore process now states in-volume staging and validation with the database still open, that a rejection is logged as `RESTORE_FAILED` while the server keeps serving and the lock is released, that a swap failure is rolled back and exits `1`, that success exits `0` with no undo copy, startup crash recovery, and the restart-policy requirement. No table, shape, status or error-code changes. Mirrored on the Architecture page's Deviation Log.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                              |
| 2026-10-02 | `POST /api/backups/:filename/restore` (Restore process)                                                                                                                                                                                                                                                                                                                                  | PR #2169 review round 1 (security S1). The paragraph described asynchronous extraction and validation with no bound on what the archive could expand to.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                           | Code fixed: a `tar.list` pre-pass now rejects archives with more than 1,000,000 entries or whose header-declared size, plus margins, exceeds the free space on the data volume, before anything is written. Both failures are logged as `RESTORE_FAILED` after the `202`, like every other asynchronous failure. Sentence added; see ADR-037 §4.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                            |
| 2026-10-02 | `POST /api/users`, `POST /api/auth/login` (error table, security notes), `POST /api/users/me/password` (Notes), `GET /api/users` (error table), `DELETE /api/users/:id` (Notes), Authentication Environment Variables, Error Codes (`ACCOUNT_DEACTIVATED`, `OIDC_NOT_CONFIGURED`), User Response Shape                                                                                   | Issue #2122. Not drift: a contract change. `POST /api/users` created only `local` accounts with a password, and documented `displayName` 1-255 and an 8-character password minimum against the 100 and 12 used by every other user endpoint (the open questions in the 2026-10-01 #2120 row). The login section said every deactivated account gets `ACCOUNT_DEACTIVATED`; that was already untrue for passwordless `oidc` accounts (the no-password branch returns first) and becomes the normal case for admin-created SSO-only accounts. The same pass found that unknown body properties and query parameters are stripped, not rejected (correction appended to the #2120 row).                                                                                                                                                                                                                                                                                                                                               | Contract changed deliberately (ADR-035 Amendment #2122, maintainer decisions D1-D3 on #2122). `POST /api/users` gains optional `authProvider` (`"local"` or `"oidc"`, default `"local"`): `"oidc"` creates an SSO-only account (`password_hash` and `oidc_subject` NULL, `oidcLinked: false` until the first verified-email OIDC sign-in), forbids `password` and needs OIDC enabled (`400 OIDC_NOT_CONFIGURED`); `"local"` requires `password`. Both password failures are `400 VALIDATION_ERROR` with `details.field: "password"`. Handler order pinned: password rule, OIDC check, `409`. Limits aligned to `displayName` 1-100 and password 12-255. Login, deactivation and Error Codes text narrowed: `ACCOUNT_DEACTIVATED` only for accounts with a password. `OIDC_NOT_CONFIGURED` is listed as 404 / 400. User Response Shape defines `oidc` as JIT-provisioned or admin-created SSO-only. `me/password` notes that SSO-only is permanent (no endpoint sets a password). Source of truth: `server/src/routes/users.ts`, `server/src/routes/auth.ts`, `server/src/services/userService.ts` (`createSsoOnlyUser`, `findOrLinkOidcUser`).                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                              |
| 2026-10-02 | Health Check, Readiness Check (new), `POST /api/auth/login` (Security notes)                                                                                                                                                                                                                                                                                                             | #2122 password-hashing hardening. `GET /api/health/ready` was listed only in the Route Protection table, with no response shape or behaviour, although the Docker `HEALTHCHECK` depends on it. It now runs its expensive hash self-check once per process. The login section said nothing about the dummy hash or the new rehash-on-login side effect.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             | Partly drift (the readiness endpoint was never documented), partly a deliberate change (ADR-010 Amendment #2122: scrypt N=2^17, legacy N=2^14 still verifies, rehash on login, once-per-process dummy hash and self-check cache). Readiness Check section added with response, `500 INTERNAL_ERROR`, the success-only cache and the per-call `SELECT 1`; the Health Check notes it is liveness only. Two login security notes added. No status, code or response-shape change for login. Source of truth: `server/src/app.ts`, `server/src/routes/auth.ts`, `server/src/services/userService.ts`, `Dockerfile`. Mirrored on the Architecture page's Deviation Log.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                          |
| 2026-10-02 | Password-Hashing Queue (new); error tables of `GET /api/health/ready`, `POST /api/auth/setup`, `POST /api/auth/login`, `POST /api/users/me/password`, `POST /api/users`; Error Codes (`RATE_LIMIT_EXCEEDED`)                                                                                                                                                                             | PR #2170 round 2. The scrypt queue is now capped at 50 waiters, and `PasswordHashingBusyError` returns `429 RATE_LIMIT_EXCEEDED` from every endpoint that hashes or verifies a password. No error table listed that 429. The login table also lacked the existing `423 ACCOUNT_LOCKED` and rate-limit `429` rows.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                  | Added the Password-Hashing Queue subsection, a 429 row on each affected table, the missing login 423 and 429 rows, and the widened Error Codes description.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                 |
| 2026-10-01 | User Response Shape                                                                                                                                                                                                                                                                                                                                                                      | Issue #2123. The note under the shape said `shared/src/types/user.ts` types `oidcLinked` as optional (`oidcLinked?: boolean`) for fixture compatibility, that clients treat an absent value as `false`, and that #2123 tracked making it required.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                 | Code changed, note rewritten. `oidcLinked: boolean` is now required in the shared type and every fixture supplies it; the note now says so. The response shape itself is unchanged (the server always emitted the field). Source of truth: `shared/src/types/user.ts`.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                      |
| 2026-10-02 | Diary entry response shape (`sourceEntityType`); `GET /api/auth/oidc/callback` (error responses)                                                                                                                                                                                                                                                                                         | PR #2171 review. The diary shape typed `sourceEntityType` as `string \| null`, but the shared `DiaryEntrySummary` types it `DiarySourceEntityType \| null`, and PR #2171 removed the client's raw-value fallback for unknown types on the strength of that union. The OIDC redirect table listed the codes, but nothing said the set is a shared, compile-time contract.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                           | Shape now reads `DiarySourceEntityType \| null` with its members. The OIDC section names `OIDC_LOGIN_ERROR_CODES` as the code set and says unknown codes render no banner. Source of truth: `shared/src/types/diary.ts`, `shared/src/types/user.ts`, `server/src/routes/oidc.ts` (`loginErrorPath`).                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                        |
| 2026-10-08 | Diary entry response shape (`sourceEntityType`) | EPIC-21 planning (ADR-040). The shape types `sourceEntityType` as `DiarySourceEntityType \| null` (`work_item`, `invoice`, `milestone`, `budget_source`, `subsidy_program`), but `onDepositStatusChanged` in `server/src/services/diaryAutoEventService.ts` writes deposit status events with `source_entity_type = 'invoice_deposit'` and the deposit id, so `GET /api/diary-entries` can return a value outside the documented union (defect D-16). | Code is wrong; the union is right. Not fixed by this wiki pass: planned story 2.4 (ADR-040 §3) writes deposit events as `invoice` + `metadata.depositId`, and its data-only migration re-links the legacy `invoice_deposit` rows. Until then, clients must tolerate the extra value. Source of truth: `shared/src/types/diary.ts` (`DIARY_SOURCE_ENTITY_TYPES`). |
| 2026-10-09 | `POST /api/invoices/:invoiceId/convert-quotation` diary note; Automatic System Event Creation; planned config summary (contract `diary` block); planned contract 14 (batch revert); Undo snapshot TTL | Owner decision at EPIC-21 approval: `DIARY_AUTO_EVENTS` is removed and system events are always written; the Undo window is fixed at 30 s. The page described the variable as current behaviour and showed `autoEvents` in the planned config response. | Existing sections marked **Planned removal (#2223)**; code still reads the variable until #2223 lands. The planned `diary` config block drops `autoEvents` and the variable from `env`. Contract 14 `404` scoped to legacy batches. "initially 30 s" now "30 s". See ADR-040 §4. |
| 2026-10-09 | Companies list fields — Planned (§8, `stillToPay`, `VendorDetail.outstandingBalance`) | PR #2269 review (#2194). The planned row said `stillToPay` (story 4.12) fixes D-06 and that `outstandingBalance` stays "derived". #2194 fixed D-06 by redefining `outstandingBalance` itself as ADR-039 "Still to pay" via `computeOpenAmounts`, so the planned table credited the fix to the wrong story and left two possible definitions open. | Planned row and the `VendorDetail` sentence now say `outstandingBalance` already is Still to pay and that `stillToPay` is the same figure from the same helper, kept as an alias until the client stops reading the old name. No current shape or status change. Source of truth: `server/src/services/vendorService.ts` (`getVendorStats`). |
| 2026-10-10 | `POST /api/work-items`, `PATCH /api/work-items/:id` (400 `VALIDATION_ERROR`) | Issue #2196 (AC9). Both endpoints documented 400 `VALIDATION_ERROR` when both `assignedUserId` and `assignedVendorId` are set, but the service never checked; the DB triggers `trg_work_items_assignment_insert/update` aborted with a SQLite error and the API returned 500. | Code fixed: `assertSingleAssignee` in `server/src/services/workItemService.ts` throws `ValidationError` before the write (on PATCH it checks the effective pair, request merged over the stored row). PATCH 400 row clarified. No shape or status change vs. the documented contract. |
| 2026-10-10 | `GET /api/vendors` (response example top-level key) | Issue #2197. The example showed `"items"`, but `listVendors` has always returned `"vendors"`. | Wiki corrected to `"vendors"`; `firstContactPhone` documented. No code change for the key. |
| 2026-10-10 | `GET /api/invoices` (`q`) | Issue #2197 (D-21). `q` matched only the invoice number, so searching by company name found nothing. | `q` now also matches company (vendor) name and invoice description; LIKE escaping now also escapes `\`. Documented. |
| 2026-10-10 | `GET /api/work-items` (sorting, date filters) | #2199 first documented planned-date sorting; review of PR #2274 showed the list displays forecast dates, and the date filter params produced by the client were never accepted by the server (WRK-007). | Sort and filter follow the shown date; four filter params added. |
| 2026-10-10 | EPIC-17 CalDAV/CardDAV | #2201 review. The section documented `GET /feeds/cal.ics` and `GET /feeds/contacts.vcf` (no auth, `If-None-Match`/`304`, `Cache-Control: private, max-age=3600`, 60 requests/minute, a vendor `TITLE` from the trade), but PR #936 replaced them with the Basic-auth CalDAV/CardDAV server under `/dav` (`server/src/app.ts`: "replaces legacy /feeds"). The page never caught up: the `/dav` routes, the DAV token endpoints under `/api/users/me/dav`, contact-person vCards and the `URL` links written into events and vCards were undocumented, and the caching, rate-limit and `TITLE` claims were false (no `304`, no `Cache-Control`, no rate limit on `/dav`, no trade in vCards). | Section rewritten from `server/src/routes/dav.ts`, `davTokens.ts`, `calendarIcal.ts` and `vendorVcard.ts`: discovery, calendar and address-book methods, Basic/DAV-token auth, ETags (including #2199's UTC-day term), no rate limit on `/dav`, token management, and the permanent app links (`/companies/:id` from #2201). |
| 2026-10-10 | EPIC-17 CalDAV/CardDAV (Discovery, `OPTIONS`) | #2201 follow-up. `OPTIONS /dav/*` advertised `PUT`, `DELETE` and `POST` although no route handles them: on an `.ics`/`.vcf` path they returned a JSON `404`, and on a collection path the SPA fallback served `index.html`. | Code fixed (`server/src/routes/dav.ts`): `Allow` now lists only `OPTIONS, GET, HEAD, PROPFIND, PROPPATCH, REPORT`; a `/dav`-scoped not-found handler (after auth) returns `405` + `Allow` for other methods and JSON `404 ROUTE_NOT_FOUND` for implemented methods on unknown paths. No new error code (405 has an empty body). Discovery table and the paragraph below it updated. |
| 2026-10-10 | `GET /api/auth/oidc/login` (`redirect`), `GET /api/auth/oidc/callback` (success redirect, error responses) | #2204 (story 0.11c). The `redirect` row said only "URL path" and named no validation rule. The server's `isSafeRedirect` accepted `/\evil.example`, which a browser follows as the off-site `//evil.example` once it is a `Location` header (also tab and newline variants). Error redirects always dropped the app redirect, so a failed SSO attempt lost the deep link. | Deliberate contract change (additive). `redirect` is validated by the shared `safeAppPath` rule (documented under the endpoint), which closes the backslash and control-character open redirect; an invalid or absent value still defaults to `/`. Callback error redirects append `&next=<path>` when the sign-in state is known, and the provider-error branch now consumes a present state. `oidc_not_configured` and `invalid_state` never carry `next`, and the codes are unchanged (`OIDC_LOGIN_ERROR_CODES`). Source of truth: `shared/src/routes/safePath.ts`, `server/src/routes/oidc.ts` (`isSafeRedirect`, `loginErrorPath`). |
| 2026-10-10 | Planned contract 11 (Status Undo by snapshot) | #2209 (story 1.3). The planned example wrapped the work item as `{ "workItem": …, "undo": … }`, but `PATCH /api/work-items/:id` returns the bare `WorkItemDetail`; wrapping it would have broken every client of the route. The entry also left open which columns issue a token, what a snapshot holds, the token format, the store bound and whether a `409` consumes the token. | Contract 11 rewritten as implemented: `undo` is an additive top-level field on each route's existing body (bare for work item, milestone and diary entry; a sibling of `householdItem`, `invoice`, `deposit`, `subsidyProgram`), absent when no token is issued; per-route status columns; tracked columns per table; token `u_` + 32 hex; 500-entry in-memory store; single use, consumed by `200` and `409`; another user's token is a `404` and is not consumed. Pointers added to the seven PATCH sections. |
| 2026-10-10 | `PATCH /api/work-items/:id` (actual dates auto-population) | #2209 (story 1.3). `not_started → completed` set a missing `actualStartDate` to today, so marking a task done with a past date stored a start after its end. | Code changed in #2209: the missing start defaults to the resolved actual end date. The section also now states that backward moves keep actual dates and that future actual dates are accepted (both unchanged behaviour). |
| 2026-10-10 | `PATCH /api/invoices/:invoiceId/deposits/:depositId` (state machine) | #2209 review of the transition rules. The section said `pending → pending` "is disallowed and returns 400 `INVALID_DEPOSIT_STATUS_TRANSITION`"; `updateDeposit` validates only when the status changes, so re-sending the current status has always been accepted as a no-op. | Wiki corrected to the code (no behaviour change): the only rejected transition is `claimed → pending`; the same status is a no-op. The allowed targets now come from the shared `PROGRESS_PAYMENT_TRANSITIONS` map in the same order. |
| 2026-10-10 | Planned contracts table; new contract 19 | #2209 (story 1.3) needed delete counts that match the server before the user confirms, which no endpoint provided. The table header also claimed none of the entries existed although contract 4 shipped in #2199. | Contract 19 `GET /api/delete-impact/:entityType/:id` added (10 entity types; effects mirror each DELETE's cascades and set-nulls; blockers excluded). The header now names the implemented entries (4, 11, 19). |
| 2026-10-10 | Subsidy Program endpoints (new section) | #2209 review. `GET`/`POST`/`PATCH`/`DELETE /api/subsidy-programs[/:id]` had no section at all; the routes were only named in passing (budget overview table, planned contracts 2a and 11). Writing it up from `server/src/routes/subsidyPrograms.ts` and `subsidyProgramService.ts` found two code gaps: duplicate `categoryIds` reach the `subsidy_program_categories` composite primary key and fail with `500`, and a `PATCH` that changes only `reductionType` to `percentage` skips the ≤ 100 check on the stored `reductionValue`. | Section added (response shape and all five endpoints, including the `undo` sibling on `PATCH`). The contract states the intended rules: duplicate `categoryIds` are a `400 VALIDATION_ERROR`, and the percentage cap applies to the effective type and value. Both code gaps are fixed in #2209. |
| 2026-10-10 | Contract 11 (producing routes, snapshot, rules); `PATCH /api/budget-sources/:id` | PR #2285 review round 1 (A2, A3). Funding sources got a StatusMenu with Undo, but `PATCH /api/budget-sources/:id` issued no token; contract 11 did not say that a diary-entry Undo restores all of `metadata`; and the grant, funding-source and defect transition maps were not recorded. | `budget_source` added as an Undo subject (`{ budgetSource, undo? }`, tracked `status` and `updated_at`, no events). The `metadata` sentence and the eight shared transition maps added, with which routes enforce them on the server (deposits only). Pointer added to the budget-source PATCH section. |
| 2026-10-11 | Paperless-ngx Proxy (Environment Variables, new Filter tag subsection), `GET /api/paperless/documents` | #2210 review. `PAPERLESS_FILTER_TAG` was missing from the section's variable table, and the list endpoint said nothing about the tag. In code, when the configured tag could not be resolved (not found, lookup error or timeout), `listDocuments` logged a warning ("All documents will be shown") and returned **unfiltered** results. That broke the user-docs promise that only documents with the tag are visible (`docs/src/getting-started/configuration.md`). | Code wrong, fixed in #2210: the list fails closed with `502 PAPERLESS_ERROR` when a configured tag cannot be resolved; with no tag configured it stays unfiltered. Added the variable row, a Filter tag subsection (one table for list, by-id reads and command search), and a note plus error row on the list endpoint. Uploads are unchanged (they proceed untagged). Source of truth: `server/src/services/paperlessService.ts`. |
| 2026-10-11 | `GET /api/paperless/documents/:id`, `…/:id/thumb`, `…/:id/preview`; `POST /api/invoices/:invoiceId/auto-itemize` (dry run) and `POST /api/invoices/auto-itemize/preview` | #2210 review, orchestrator decision. By-id reads ignored `PAPERLESS_FILTER_TAG` entirely: any document id, tagged or not, could be read, thumbnailed, previewed or sent to LLM extraction, again contradicting the "only documents with the tag are visible" promise. | Code wrong, fixed in #2210: with a filter tag configured, a document without the tag returns `404 NOT_FOUND` with the same shape as a missing document (no existence oracle), and an unresolvable tag returns `502 PAPERLESS_ERROR`. This covers every read built on the single-document fetch (`getDocument`). The 404 and 502 rows of the five endpoints were updated. Source of truth: `server/src/services/paperlessService.ts`, `server/src/routes/paperless.ts`, `server/src/services/invoiceAutoItemizeService.ts`. |
| 2026-10-11 | `GET /api/document-links`, `GET /api/source-reports`, `POST /api/source-reports/generate-content`; Paperless-ngx › Filter tag | #2210 review, orchestrator decision. The bulk document fetch (`getDocuments`) behind linked-document metadata ignored `PAPERLESS_FILTER_TAG`: titles, tags and other metadata of documents without the tag were shown wherever they were linked, contradicting the "only documents with the tag are visible" promise. | Code wrong, fixed in #2210: a linked document without the configured tag is treated like a missing one (`document: null` on document links; `null` `archiveSerialNumber` and `title` in source reports; the link or reference itself is kept). An unresolvable tag degrades like an unreachable Paperless: every linked document is treated as missing (all metadata `null`), and the three endpoints keep their "never 5xx due to Paperless" behaviour; nothing about a document is shown, so this still fails closed. (A first pass of this entry returned `502 PAPERLESS_ERROR` instead; changed by orchestrator decision so the invoice and report pages keep working while Paperless is down.) Filter tag table row and notes added; no error rows change. Source of truth: `server/src/services/paperlessService.ts`, `server/src/services/documentLinkService.ts`, `server/src/services/sourceReportService.ts`. |
| 2026-10-11 | `POST /api/paperless/documents`; Paperless-ngx › Filter tag | #2210 review, orchestrator decision. The upload note said that when the configured filter tag cannot be resolved, the upload proceeds untagged and logs a warning. The code did that, so such a document landed in Paperless outside the tag and was then invisible to Cornerstone. | Decision changed: with a filter tag configured but unresolvable, the upload fails with `502 PAPERLESS_ERROR` and nothing is sent to Paperless-ngx. With no tag configured, uploads stay untagged. Note, error row and Filter tag table row updated; the earlier "uploads proceed untagged" sentence of the Filter tag subsection removed. Source of truth: `server/src/services/paperlessService.ts` (`uploadDocument`). |
| 2026-10-11 | Trade Endpoints (`TradeResponse`, `PATCH /api/trades/:id`); Vendor Endpoints (`GET /api/vendors`); EPIC-21 contracts 8 and 10 | #2213 (story 1.7) design. `TradeResponse` here lacked `translationKey`, which every trade response has sent since migration 0030. Renaming a built-in trade kept its `translation_key`, so the client went on showing the translation and the rename had no visible effect; the page did not say what a rename does to the key. Contract 8 planned a `phoneDisplay` object although `firstContactPhone` (#2197) had already shipped for the same purpose. | `translationKey` documented. Rename rule specified: a changed `name` clears `translation_key` (code change in #2213). `phoneDisplay` dropped in favour of `phone` + `firstContactPhone` (contract 10 example aligned). New: `vendorCount` on `GET /api/trades`, `POST /api/trades/:id/merge`, and on `GET /api/vendors` `contactCount`, `lastOnSite`, `sortBy=last_on_site`, stable tie-breaks and the folded `q` matcher shared with `/api/search` (previously a plain `LIKE` over name and trade name only). |
| 2026-10-11 | `PATCH /api/budget-categories/:id`, `PATCH /api/household-item-categories/:id`; `GET /api/vendors` and `GET /api/search` (`tradeIds`) | #2213 design, orchestrator decisions. Both category PATCH services had the trade bug: a rename kept `translation_key`, so a built-in category kept showing its translation. Search over trade names matched only the stored English `trades.name`, so a German user typing a built-in trade's German name found no company (AC3). | Rename rule (a changed `name` clears `translation_key`) recorded for both category endpoints; code change in #2213. New optional `tradeIds` parameter on both endpoints: the client resolves translated trade names to ids and the server ORs `trade_id IN (…)` into the vendor text match (≤ 50 ids, unknown ids ignored). |
| 2026-10-11 | EPIC-21 contract 8 | #2213 spec review (E5). Contract 8 said `GET /api/vendors/:id` gains "the same fields" as the list, while Vendor Endpoints specified `contactCount`/`lastOnSite` as list-only. | Contract 8 now says the 1.7 fields are list-only; only the 4.12 money fields also go on `VendorDetail`. No code change. |
| 2026-10-11 | `GET /api/vendors` (`q`), EPIC-21 contract 6 (`q`) | PR #2289 round 2. `GET /api/search` already capped the raw `q` at 500 characters in its schema, undocumented; `GET /api/vendors` had no cap at all on the text that now feeds the folded matcher. | Both schemas use the shared `SEARCH_QUERY_RAW_MAX_LENGTH` (500); over it → `400 VALIDATION_ERROR`. Documented on both endpoints. |
| 2026-10-12 | `POST`, `GET /:id`, `PATCH /:id` and `DELETE /api/budget-categories`; budget and household item category lists; orientation, budget and household item category create | #2215 design. (1) Drift: the three single-category responses were documented as a bare object, but `server/src/routes/budgetCategories.ts` wraps them as `{ "budgetCategory": … }` and includes `translationKey`; the `CATEGORY_IN_USE` details omitted `householdBudgetCount` and the DELETE text omitted `household_item_budgets`. (2) Decision change: omitted `sortOrder` on create defaulted to `0`, which puts a new row at the top, while the Project setup spec appends new rows; the two category lists had no tie-break for equal `sort_order`. | (1) Code is right; the examples, details and DELETE text are corrected. (2) Create appends (`MAX(sort_order) + 1`, 0 when empty) on all three lists, and both category lists order by `sort_order`, then `name`, as orientations already do; implemented by #2215. New section Reference List Reorder, error code `REORDER_SET_MISMATCH`, and `entriesLanguage` on Household Settings (contracts 20, 21). |
| 2026-10-13 | Household Settings (`entriesLanguage` unset value) | #2215 owner decision after the first version of contract 20 (commit 0429a8a) fixed the unset value at `de` for every instance. | Decision change: the unset value is derived on read from the founder's (earliest-created user's) stored `locale` (`de`/`en`), else `en`; never written by a read; the first `PATCH` with `entriesLanguage` stores it. `DEFAULT_ENTRIES_LANGUAGE` replaced by `FALLBACK_ENTRIES_LANGUAGE = 'en'`. Mirrored on the Schema page (`app_settings` known keys). |
| 2026-10-15 | Reference List Reorder (deleting from the lists); `DELETE` notes of areas, trades, budget lines, budget categories, vendors, budget sources, subsidy programs, household item categories; EPIC-21 contract 10 | #2215 spec review (E1). Every `*_IN_USE` error is raised with `suppressDetails = true` (`server/src/errors/AppError.ts`, #315 hardening), so `errorHandler` never sends `details`; the route tests assert it is undefined. The page showed `details` JSON for six of them, `details.workItemCount` / `details.householdItemCount` for two more, and the #2215 note (commit 0429a8a) and contract 10 told dialogs to read counts from `details`. | Code is right; the #315 hardening stays (owner decision E1 on #2215). Each note now says `details` is not sent and names the logged counts; the #2215 category dialog shows a fixed blocked sentence per list with no counts; contract 10 takes area numbers from `counts.subtree`. |
| 2026-10-18 | EPIC-21 contract 9; `GET /api/paperless/status` | #2217 design. (1) Contract 9 was planned as `GET /api/integrations/status` with a `probe` parameter and `reachable` fields, and listed a `diary.draftRetentionDays` card that the UX spec does not have. (2) Drift: `GET /api/paperless/status` returns `paperlessUrl` and `filterTag`, which the section never listed, and its probe had no time limit. | (1) Decision change (owner decisions 1 to 4 on #2217): contract 9 is `GET /api/settings/integrations`, config only, admin only, typed `IntegrationsStatusResponse` with per-card `env` lists; reachability stays on `GET /api/paperless/status`. (2) The two fields are documented and the probe is capped at 5 s (implemented by #2217). Also recorded: the effective photo upload limit is `min(PHOTO_MAX_FILE_SIZE_MB, 50)` MiB. |
| 2026-10-18 | EPIC-21 contract 9 (`redirectUri`, `davUrl`, URL rules); DAV token management (`GET /api/users/me/dav/token`); `GET /api/paperless/status` (`paperlessUrl`) | #2217 spec review (escalations D8 and DAV). Contract 9 called `redirectUri` "the exact value sent to the provider", which would carry any `user:pass@` from `EXTERNAL_URL`; `paperlessUrl` was returned to every member unreduced; and Account's calendar card, which every user sees, built the DAV address from the browser origin while the admin-only integrations endpoint built it on the server. | Decision: one helper (`publicUrlWithoutCredentials`, `buildDavUrl`) for every URL shown to a browser; `redirectUri` is the value sent to the provider without embedded credentials; `paperlessUrl` is stripped (in scope for #2217); `GET /api/users/me/dav/token` gains `davUrl` for all signed-in users, built by the same helper. |
| 2026-10-19 | Area Endpoints (`GET`, `POST`, `PATCH /:id`, new `PATCH /reorder`, `DELETE`); EPIC-21 contracts 6, 10, 11, 19, 21; Reference List Reorder; Error Codes (`REORDER_SET_MISMATCH`) | #2218 design (P1.11 Areas index). (1) Contract 10 specified `counts` with a server `subtree` block; the UX needs per-area direct counts with open/total and a latest photo date, rolled up client-side. (2) `POST` defaulted `sortOrder` to 0, so a new area landed first among equal siblings; a `PATCH` that only changed `parentId` kept the old `sort_order` and skipped the sibling-name check. (3) `DELETE` returned `204` with no Undo. (4) Contract 6's `area` target still named Settings › Manage. (5) Contracts 20 and 21 still read "specified" after #2215 merged. | (1) Decision change: direct counts only (`AreaCounts`), `include` enum `counts`, photos in the Photos page scope; blocked counts from the client roll-up; contract 19 unchanged (A5). (2) Decision change: create and move append (`MAX(sort_order) + 1` among the target siblings); the sibling-name check runs on a move too (bug fix in #2218). New `PATCH /api/areas/reorder` scoped to one sibling group. (3) `DELETE` answers `200 { undo }`; `UNDO_SUBJECT_TYPES` gains `area`; new restore snapshot kind with its 409 cases. (4) Now `routeUrl('areas')` until route `area` exists. (5) Marked implemented. |
| 2026-10-19 | `GET /api/users`, User Response Shape, `POST /api/users/:id/unlock`, EPIC-21 contracts table | #2219 (P1.12) shows locked accounts on Settings › Users, but no endpoint exposed lock state. The `GET /api/users` example also omitted `updatedAt`, which `toUserResponse` emits on every user object. | Contract change (additive, role-dependent): `lockedUntil` for admin callers only (`UserListItem`); members get no key; `UserResponse` unchanged. Contract 22 added. Unlock note: the counter survives an expired lock. Example gained `updatedAt`. |
| 2026-10-19 | EPIC-21 contract 5 (rewritten, specified); contracts overview (intro list, row 5); Diary Metadata Validation; `POST`, `PATCH /:id`, `PATCH /:id/promote` and new `GET /api/diary-entries/lookup`; `POST /api/photos`; Photo Attachments for Diary Entries; Error Codes (`IMMUTABLE_ENTRY`) | #2220 design (P2.1). (1) Contract 5's errors line said `409 ALREADY_SAVED`; `AlreadySavedError` is 400, as the promote section and the Error Codes table already said (a drafting error in contract 5). (2) Decision change: a draft's type can change (ADR-022 §7 superseded); a saved entry needs a title, text or a photo instead of a body; `entryDate` is validated on every write; titles are stored trimmed; `site_visit` gains `workStart`/`workEnd`; a type change issues no Undo token. (3) New lookup endpoint with `excludeId`. (4) `POST /api/photos` accepted uploads to a missing or automatic diary entry (orphan photo rows and files; automatic entries are otherwise immutable). (5) The overview intro still listed only 4, 6, 11 and 19 as implemented. | (1) Corrected to `400 ALREADY_SAVED`. (2)–(3) Contract 5 and the endpoint sections rewritten. (4) Upload now requires an existing manual entry for `diary_entry` (`404 NOT_FOUND` / `403 IMMUTABLE_ENTRY`); other entity types stay unchecked. (5) Intro list updated. |
| 2026-10-19 | `DELETE /api/photos/:id`; EPIC-21 contract 11 (new Photo delete snapshots, `UNDO_SUBJECT_TYPES`, overview row); Photo Attachments for Diary Entries | #2221 design (P2.2 capture screen, owner decision E2). JRN-047 promises an Undo toast when a photo is removed, but `DELETE /api/photos/:id` answered `204` and removed the files at once. | Decision change: the delete answers `200 { undo }` through the restore snapshot kind of #2218. Files move to `<PHOTO_STORAGE_PATH>/.trash/<id>/` and are removed by a new generic `discard` hook when the token expires, is evicted or is refused; the startup sweep empties the trash; backups exclude it. Restore re-inserts the row with its original values (dropped area/orientation become `NULL`) and answers `409` when the parent diary entry is gone, automatic or signature-locked. Entry deletion and the draft cleanup keep hard-deleting. `UNDO_SUBJECT_TYPES` gains `photo`. |
| 2026-10-19 | EPIC-21 contract 11 › Photo delete snapshots (Discard, Crash safety) | PR #2308 security review: the discard step removed only `.trash/<id>/`, so a failed move into the trash, or a restore whose rename succeeded before its transaction rolled back, left the photo's files in the live tree with no row. | Decision change (security fix in #2308): `discard()` also removes the live `<id>/` folder, which is safe because it runs only for a photo that was not restored. Failed moves and failed removals are logged with the photo id. Source of truth: `purgeTrashedPhoto` in `server/src/services/photoService.ts`. |
| 2026-10-19 | Automatic System Event Creation (rewritten); Diary Entry Response Shapes (`repeat`); `GET /api/diary-entries` (display rules); EPIC-21 contracts 9, 17 | #2223 design (story 2.4). The automatic-events table listed writers that do not exist (`budgetOverviewService`, `budget_breach`; `auto_reschedule`, a no-op) and omitted deposits and `invoice_created`; it named the milestone source as `milestoneService` (it is `autoReschedule`). Contract 9 left the History card's post-#2223 behaviour to "the story that removes the variable"; contract 17 said the diary list is unchanged by 2.4. | Section rewritten from the current writer and ADR-040 (v1 metadata, `title = NULL`, `body = ''`, write rules, always written). `GET /api/diary-entries` applies R1/R2 to automatic rows with an additive `repeat` field. Contract 9: `enabled` is always `true` and `env.optional` empty. Contract 17's 2.4 part restated. |
| 2026-10-19 | Automatic System Event Creation; Diary Entry Response Shapes; `GET /api/diary-entries`; `POST /api/invoices/:invoiceId/convert-quotation` note; EPIC-21 contracts 9, 14, 17 | #2223 implementation spec. Same-day design (above) linked deposit events to `#payments`, had no user-facing way to see R1 rows or their count, did not split repeats by payment, gave no total list order, and left two "Planned removal (#2223)" notes. Contract 14's 404 note implied every pre-#2223 batch carries events; none carries a `batchId` before #2223. | `?payment=<depositId>`; `showHidden`, `hiddenCount`, `hidden`, `sourceEntityExists` (grants resolve their name); R2 key adds `depositId` and the R1 flag; `id DESC` tie-break; contract 17 gains `showHidden` and keeps admin `includeHidden` (raw); contract 9 notes the card ignores `enabled`; planned-removal notes replaced by the post-#2223 behaviour. |
| 2026-10-19 | Automatic System Event Creation; `GET /api/diary-entries` (`q`); EPIC-21 contracts 9, 17 | PR #2315 (#2223) implements the story-2.4 part. The `q` row did not say that v1 system events carry no searchable text. | Marked implemented; `q` row states it matches manual entries and legacy event rows only (PO decision on #2223). |
| 2026-10-19 | EPIC-21 contract 17 (rewritten, implemented); summary row 17 and status sentence; Automatic System Event Creation (`budgetSourceId`); `DiaryEntrySummary` (`batch`); `GET /api/diary-entries` display-rules note | #2224 (story 2.5) ships `GET /api/history`. Contract 17 planned a separate item shape (`kind`, `subject`, `params`, `actor`, `legacyText`, `revertible`), `type` values limited to five stored types, `entityType` from all of `DIARY_SOURCE_ENTITY_TYPES`, and did not say how a bank-report batch becomes one row or which funding source it names. | Items are `DiaryEntrySummary` (one renderer, ADR-040) plus a History-only `batch` (`SystemEventBatchSummary`); `revertible` moves to contract 14 (story 4.11). `type` takes the nine `HISTORY_EVENT_TYPES` incl. derived `payment`/`submission`; `entityType` takes the four `HISTORY_OBJECT_TYPES` (`budget_source` subjects are legacy `budget_breach` rows whose id is a cost category, nothing resolves them); batch collapse rule documented; new snapshot `metadata.budgetSourceId`; response echoes `object`. |
| 2026-10-19 | EPIC-21 contract 17 (Query, Errors) | #2224 QA: the contract's `additionalProperties: false` could be read as "unknown query keys → 400". The repo's AJV config (`removeAdditional: true`) strips unknown keys; `GET /api/history?bogus=1` returns 200 with the key ignored, as on every route. | Query and Errors now state that unknown keys are ignored (200), and that only an unknown `type` value returns `400 VALIDATION_ERROR`. |
| 2026-10-19 | Diary Entry Response Shapes (`thumbnails`, `photoAreas`, `DiaryPhotoThumbnail`); `GET /api/diary-entries` (`areaId`, `vendorId`, unknown and empty parameters, default-status guidance, example); new `GET /api/diary-entries/filter-options`; EPIC-21 contracts 12 (note) and 23 (new), status sentence | #2225 (story 2.6, Site diary list on the feed row). List rows show thumbnails and photo areas and the page gains Filters (type, area, company, dates); the contract had no fields or sources for them. The default-status guidance said the diary timeline relies on the no-`status` default, which the new list no longer does. The list example used a real-looking first name. | Additive fields and filters plus one read-only endpoint; no schema change. Recorded as contract 23 (implemented). Unknown query keys documented as stripped (AJV `removeAdditional: true`, 200), empty `areaId`/`vendorId` as `400`. Example names replaced with synthetic ones. Source of truth: `shared/src/types/diary.ts`, `server/src/services/diaryService.ts`, `server/src/routes/diary.ts`. |
| 2026-10-19 | `GET /api/diary-entries` (`vendorId` row) | PR #2318 architect review: the row said an unknown `vendorId` matches nothing. The implementation skips only the delivery (name) rule for an id missing from `vendors`; the daily-log rule still matches logs whose `metadata.vendorId` holds the id (a deleted company), covered by `diaryService.photos.test.ts`. | Wiki was wrong; row reworded to the implemented behaviour. Source of truth: `server/src/services/diaryService.ts` (`listDiaryEntries`). |
| 2026-10-19 | EPIC-21 contracts (overview rows 7 and 11, Implemented list; contract 7 rewritten; contract 11 new "Photo tag snapshots" subsection); `PATCH /api/photos/:id` (200 body); Photo Attachments for Diary Entries (rows); Photo Spots (`__any__` sentinel, `PhotoSpotPhoto` and `PhotoSpotDiaryEntry` fields, error rows) | #2226 (story 2.7). Contract 7 was planned with per-photo values and a `previous` array that the client would send back for Undo; that breaks contract 11's rule that the client never sends values back, and the restore-kind token (`issueRestoreToken`) already lets the server restore each photo's own previous tags. The planned 200-item cap had no basis. `PATCH /api/photos/:id` had no Undo, though the viewer's Edit tags shows "Photo moved … Undo". The spot listing could not list all photos without an area across orientations (D-31's 'No area' group), and its rows lacked the per-photo tags, the annotation time and the lock state that Edit tags, Annotate and the select mode need. | Design change: contract 7 implemented as one value for the selection (`photoIds` 1–1000, `areaId?`/`orientationId?`, `null` clears) with an always-issued restore token; `PATCH /api/photos/:id` returns `UpdatePhotoResponse` with an additive `undo` when a tag changed. The tag-snapshot conflict rule compares the two tags, existence and the lock, not `updated_at`, and `restored` names one subject. `GET /api/photos/spots/photos` accepts `orientationId=__any__` (`PHOTO_SPOT_ANY`; `areaId=__any__` → 400) and sends `areaId`, `orientationId`, `orientation`, `annotatedAt` and `diaryEntry.isSigned`. Source of truth: `shared/src/types/photo.ts`, `server/src/routes/photos.ts`, `server/src/services/photoService.ts`, `server/src/services/photoSpotService.ts`. |
| 2026-10-19 | EPIC-21 contract 7 (Auth line) | PR #2323 architect review: the contract said `PATCH /api/photos/tags` is registered before `PATCH /api/photos/:id`; `server/src/routes/photos.ts` registers it after. Routing is still correct because find-my-way gives static segments precedence over parametric ones regardless of order. | Wiki was wrong; the sentence now states the precedence rule and the actual order. Source of truth: `server/src/routes/photos.ts`, `server/src/routes/photos.tags.test.ts`. |
| 2026-10-19 | EPIC-21 contract 2 (rewritten, row 2, Implemented list); Budget Overview Response Shape and Endpoint; Budget Breakdown Response Shape and Endpoint notes; `GET /api/work-items/:workItemId/subsidy-payback`; `GET /api/household-items/:householdItemId/subsidy-payback`; household item `budgetSummary` | #2228 (story 3.1, money service). Contract 2 was a planned sketch: `possibleGrants` as a list, `notYetPaid.low/high`, `byArea[].paid`, per-row `expectedCost` / `expectedGrant` / `afterGrants` on the breakdown, no `records`. The overview and breakdown shapes were stale (the overview listed `projectedMin/Max`, `remainingVsProjected*`, `areaSummaries`, `unassignedSummary`, which the code does not return, and lacked `oversubscribedSubsidies`; the breakdown lacked `actualCostPaid/Pending`, `quoted`, `subsidyAdjustments`, `budgetSources` fields and the `deselectedSources` parameter). The grant notes described the pre-#2228 rules (every non-rejected grant counted, uncapped per-item payback, fixed = flat amount). | Contract 2 now carries the implemented `MoneySummary` / `BreakdownMoney` types and the rules table, marked Implemented. `possibleGrants` is a `MoneyRange` and grants are listed in `grants[]` with `counted`; `notYetPaid` uses `best/worst` (one range type); `byArea[].paid` is dropped (Paid is a whole-record figure); the breakdown additions are one unfiltered `money` object keyed by item id, so no existing row type changes; "by type" is served both by item type (`byType`) and by record type (`records.offers/invoices`). Legacy min/max grant fields are mapped by scenario (min = best, max = worst), so a capped item can show min > max. All five former grant computations are replaced; legacy fixed grants are kept (rule corrected on 2026-10-20, next row). The overview and breakdown shapes were rewritten to match `shared/src/types/budgetOverview.ts` / `budgetBreakdown.ts`; the payback endpoints gained `counted`, `expectedPayback`, `expectedTotalPayback`. |
| 2026-10-20 | `GET /api/work-items/:workItemId/subsidy-payback` (notes); `GET /api/household-items/:householdItemId/subsidy-payback` (notes); Budget Overview Response Shape (grant notes); Subsidy Recalculation (EPIC-15) banner; EPIC-21 contract 2 rules rows 4 and 5; Budget Source computed-field notes | #2228 review: the 2026-10-19 revision described a superseded legacy fixed-grant rule (`reduction_value × linked items`, split equally over items) that the implementation does not use; the Budget Source notes did not say which lines feed the own-funds source's `paidAmount` / `claimedAmount`. | Corrected to the restored rule (owner: existing fixed grants shown unchanged): per linked item `reduction_value` split equally over its eligible lines, each part capped at the line's cost; the sum is the uncapped payout; `maximum_amount` caps it and the capped payout is spread weighted by the capped parts (largest remainder); a linked item with no eligible line pays 0 (visible change: the per-item endpoint used to show the flat value); `capped` only from `uncappedPayout.worst > expected.worst`; `eligibleItemCount` counts every linked item. The EPIC-15 per-line `min(reductionValue, costBasis)` cap is kept. Own funds' `paidAmount` / `claimedAmount` now include lines assigned to it by id (bug fix in #2228), plus no-source lines and remainders. |
| 2026-10-20 | EPIC-21 contract 1 (rewritten, row 1, Implemented list); contract 3 (Holds up); contract 18 (heading, `attention.snoozed`, row 18); User Preferences (Shared Types `PreferenceKey`, notes, PATCH errors) | #2229 (story 3.2, attention service). Contract 1 was a planned sketch: `subject.areaPath`, free-form `params`, `holdsUp` on N1/N2 only, no deep link, no standing figures, no snoozed count, no Not-now endpoints, and `count` defined as red + amber rows. The as-built service also differs from the spec in four details: milestones are read from the schedule graph (`graph.milestones`), offers are `invoices` rows with status `quotation`, a snoozed N2 group counts 1 in `snoozedCount`, and `ATTENTION_LINK_ROUTES` is checked at compile time (`satisfies readonly ServedRouteId[]`). The `PreferenceKey` block also lacked `locale`. | Contract 1 replaced by the implemented specification (shapes, rule table, keys, ordering, holds up incl. N3, critical line with `level`, `link` via route ids, `standing`, `snoozedCount`, `POST /api/attention/not-now`, `DELETE /api/attention/not-now/:key`, storage and errors) documented as built. Contract 3 now requires the Reschedule preview to call `computeHoldsUp`. Contract 18 marks `attention.snoozed` implemented with its strict PATCH validation (16 KB, plain object, ≤ 500 entries, key pattern, real dates; `details.reason`). `PreferenceKey` gains `attention.snoozed` and `locale`. No schema change. |
| 2026-10-22 | EPIC-21 contract 1 (Query paragraph, `actions` field, N10 rule, Critical line) | #2229 changed after the 2026-10-20 pass: (1) N10 no longer reads the stored `is_late` flag — late and due are derived from the delivery dates, and `params` gained `dueInDays`; the Query paragraph still said the route reschedules to write `is_late` for N10. (2) The `actions` field note did not say a grouped N2 row has none. (3) The critical line broke ties by id ascending; it now takes the first task in stored order (`ORDER BY rowid`), matching the former Critical Path card. | Contract 1 updated as built: N10 rule rewritten (expected delivery = target ?? earliest; red when expected < today; amber when target or earliest is within today…today+7; derived `isLate`; `dueInDays`; the daily reschedule floors constrained purchase dates to today, so red mostly appears for a target that passes after that day's reschedule), grouped N2 rows have no actions, critical-line tie-break by stored order. No schema change. |
| 2026-10-22 | EPIC-21 contract 1 (Query paragraph, N2 folding, N10 rule, Storage); contract 18 (`attention.snoozed`); `TimelineHouseholdItem.isLate`; household item `isLate` | #2229 review (on top of the earlier 2026-10-22 row): (1) purchase Late had three meanings — the stored `is_late` (documented as actual delivery after target), the date-based N10 rule of the earlier row, and the Purchases badge. (2) The snooze cap was documented as 500 keys only. (3) The N2 folding note did not say a reached milestone never folds a late task. | Code changed to one definition, `isPurchaseLate` (not arrived, no actual delivery date, and planned date (`latest_delivery_date ?? earliest_delivery_date`) before today — `isPurchaseLate`, `server/src/services/shared/purchaseLate.ts`), which the daily reschedule now stores in `household_items.is_late`; N10 red = `isPurchaseLate`, amber = any of target/earliest/latest within T…T+7, row date `latest ?? earliest ?? target`, `dueInDays` a number. Supersedes the earlier row's N10 text and its note about red appearing mostly after a target passes post-reschedule. Both `isLate` comments updated. Snooze pruning: 500 keys and 16 KB, whichever first; earliest `until` evicted (ties by key); the new entry never. N2 folding note added. |
| 2026-10-22 | Timeline notes (`householdItems` array, `isLate`) | #2229 review (PR #2326): the Timeline notes still described the old flag ("the computed earliest delivery date is in the past and was floored to today"), contradicting `TimelineHouseholdItem.isLate` and contract 1 N10. | Note reworded to `isPurchaseLate` (not arrived, no actual delivery date, planned date `latestDeliveryDate ?? earliestDeliveryDate` before today), stored by the daily reschedule; flooring no longer sets the flag. No schema change. |
| 2026-10-22 | EPIC-21 status sentence and index (rows 18, 24); contract 1 (N4 example, open-payment items, new "Held up by"); contract 2 (`MoneySummary`, example, rule 8); contract 18 (rewritten); new contract 24; User Preferences (`PreferenceKey`, notes, PATCH errors) | #2230 (story 3.3, Home). Contract 18 listed `needs-attention` as a valid `home.hiddenSections` member, gave only a generic "under 16 KB" rule for the planned keys, named no collapse, notice or set-up keys, and left the card → section map open. Attention rows N4–N6 carried only `companyName`, so Mark paid could not build `PATCH /api/vendors/:vendorId/invoices/:id`; `MoneySummary` had no count of records still to pay; no endpoint returned the next weeks' dated items, the Pulse figures or the set-up state; and the N2 folding rule had no function that named the predecessor. | Contract 18 documents the four `home.*` keys as built: section tuples (`needs-attention` is not hideable, only `tidy-up` collapses), `validateHomePreferenceValue` (1024 characters, `details.reason` `too_large` · `not_json` · `not_array` · `bad_section` · `duplicate` · `not_true`) and migration 0048 with its card → section map. Contract 24 documents `GET /api/home/week`, `/pulse` and `/setup` (shapes, item rules, order, admin-only steps, 401/500). Contract 1 gains `params.companyId` on N4–N6 and `heldUpCauseOf` (folding and Home's "Waits for" share it); contract 2 gains `stillToPayCount` (= Invoices `openPayable.count`). `dashboard.hiddenCards` is marked legacy. Source of truth: `shared/src/lib/homePreferences.ts`, `shared/src/types/home.ts`, `server/src/services/homeService.ts`, `server/src/db/migrations/0048_home_hidden_sections.sql`. |
| 2026-10-22 | EPIC-21 contract 24 (`GET /api/home/week` Items table) | #2230 review (PR #2327): the `starts` and `ends` rows said only "shown start/end lies in range", but `homeService.getHomeWeek` also requires a stored `start_date` (starts) or `end_date` (ends), as its tests assert. | Both rows name the stored-date condition, and a note explains it (the projection gives an undated side today's date). No code change. |
| 2026-10-22 | EPIC-21 contract 18 (Home keys table, validation rules) | #2230 review (PR #2327): the boolean keys had two rules. The server accepted any value that JSON-parses to `true` (e.g. `" true"`), and the client read only the exact string `true`. | The server now accepts exactly the strings `true` or `false` for `home.movedNoticeSeen` and `home.setupDismissed`, after the 1024-character check, with no JSON parsing. Anything else is `400` with reason `not_boolean` (renamed from `not_true`). `not_json` applies to the array keys only. The keys table, the rules table and the read note are updated. Source of truth: `shared/src/lib/homePreferences.ts`. |
| 2026-10-22 | `GET /api/timeline` (query parameters, example, `TimelineResponse`, new `TimelineHoldsUp`, errors, Notes); EPIC-21 contract 1 (Holds up, callers) | #2232 (story 3.5, consistency test). The Schedule and Calendar tooltips labelled a client count of **direct** successors (finished ones included, milestone gates excluded; the milestone tooltip counted the tasks requiring it directly) "Holds up", while Home's attention rows show `computeHoldsUp` under the same words. The timeline response carried no holds-up figure, so the client had nothing else to show. | `GET /api/timeline` now returns `holdsUp` (`TimelineHoldsUp`: per work item and milestone, from `computeHoldsUp` on the request's one graph, `today` and projection); the tooltips read it. Contract 1 lists the timeline as a caller of the one definition. Optional in the shared type only for older test mocks. Also corrected while verifying: the section documented `from` / `to` / `milestoneId` query parameters, their filtering rules and a 400 `VALIDATION_ERROR`, but the route (`routes/timeline.ts`) takes no query parameters and `getTimeline(db)` always returns the whole timeline; the parameters, filter notes and the 400 row are removed. |
| 2026-10-22 | `GET /api/invoices` (`summary.claimable` note); EPIC-21 contract 2 (rule 9, project `readyToSubmit`) | #2232 (story 3.5). `summary.claimable` (the Invoices "Ready to submit" card) came from `aggregateClaimableBreakdown`: the residual of **every** pending or paid invoice except discretionary deposits, a second definition of Ready to submit next to the money service's draw-down set over `bank_loan` / `credit_line` sources (ADR-039 §5). Any pending invoice funded by own funds, or by nothing, made the Invoices card differ from Home's "ready to submit" rows. The page never said where the field came from. | `summary.claimable` = `getReadyToSubmit(db)`, the extracted money-service function that also feeds `money.readyToSubmit` and `sources[].readyToSubmit`. `aggregateClaimableBreakdown` lost its claimable half and is now `computeQuotationCoveredByDeposits` (unchanged quotation coverage). Field names and shape unchanged. |
