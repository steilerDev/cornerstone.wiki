# ADR-035: OIDC Account Linking by Verified Email, No Self-Registration

## Status

Accepted (2026-09-30). Amends [ADR-010](ADR-010-Authentication-Architecture): supersedes its
"automatic user provisioning on first OIDC login" requirement.

## Context

ADR-010 specified OIDC as the primary sign-in method with **automatic provisioning**: any OIDC login
whose subject was unknown created a new `member` account. The callback looked users up by
`(auth_provider = 'oidc', oidc_subject)` and rejected an OIDC login whose email matched an existing
local account (`email_conflict`).

Issue #1865 showed that this was wrong in both directions for a self-hosted, single-household app:

1. **Self-registration.** With an open provider (for example Google, which accepts any Google account),
   anyone who found the login URL could create an account in a private household instance.
2. **No linking.** The setup admin, who always has a local account, could never sign in through OIDC
   with the same email. The conflict path ended in a redirect code that the API documented as
   `EMAIL_CONFLICT` (409), but that code was never emitted.

The trust model was decided on the issue: the operator controls the OIDC client configuration, and an
automatic link on a **verified** email match from the provider's ID token is acceptable. The issue does
not allow a password-confirmation or manual linking step.

## Decision

### 1. OIDC never creates accounts

Accounts are created only by initial setup (`POST /api/auth/setup`) or by an admin (`POST /api/users`,
which creates a `local` account with a password). An OIDC
identity that resolves to no account is rejected with `OIDC_NO_MATCHING_ACCOUNT` (403), surfaced as the
redirect `/login?error=oidc_no_matching_account`. There is no opt-in flag to bring provisioning back.
If that is ever needed, it will get its own decision, with an allow-list of domains or emails.

### 2. Resolution order in `GET /api/auth/oidc/callback`

1. **Subject match.** An account with `oidc_subject = sub`, under any `auth_provider`, signs in. The
   callback requires neither an email claim nor `email_verified` here, because the binding was
   established under the gate in step 3 (or by a legacy provisioning row). A deactivated account is
   refused (`account_deactivated`).
2. **Email present.** No subject match and an empty or missing email claim → `OIDC_MISSING_EMAIL`
   (403, redirect `missing_email`). This check sits after the subject lookup on purpose, so a bound
   subject never depends on the provider continuing to send an email.
3. **Verified-email gate.** `email_verified !== true` → `OIDC_EMAIL_UNVERIFIED` (403, redirect
   `oidc_email_unverified`). The gate runs **before any email lookup**, so an unverified token cannot
   tell which emails have accounts. The gate applies to the **link path only**. It has no opt-out flag.
4. **Case-insensitive email match.** An exact match is preferred. If there is no exact match and more
   than one account matches case-insensitively, the match is ambiguous and treated as **no match**
   (`OIDC_NO_MATCHING_ACCOUNT`, 403, redirect `oidc_no_matching_account`). The callback never guesses
   between accounts. Case folding uses SQLite `lower()`, which folds ASCII letters only, so
   emails that differ only in the case of a non-ASCII letter do not match. That fails closed.
5. **Deactivated accounts** are never linked and never signed in (`account_deactivated`).
6. **Link.** The callback sets `oidc_subject = sub` on the matched account. `id`, `role`, `auth_provider`
   and `password_hash` do not change, so local password sign-in keeps working and all data stays
   attached. If the account was already bound to a **different** subject, the callback accepts the
   re-bind and logs it at `warn`. The previous subject then stops resolving.

### 3. `auth_provider` and `oidcLinked` are separate facts

- `auth_provider` records **how the account was created** (`local` means setup, with a password; `oidc`
  means legacy auto-provisioned rows without a password). Linking never changes it. Existing gates keep
  their meaning: the password-change endpoint still refuses `auth_provider = 'oidc'`.
- `oidc_subject IS NOT NULL` records **whether the account can sign in through OIDC**. The API exposes
  it as the derived `oidcLinked: boolean` on every user response. The subject value is never exposed.

### 4. Index: subject is the only correlation key

Migration 0046 rebuilds `idx_users_oidc_lookup` as `UNIQUE (oidc_subject) WHERE oidc_subject IS NOT
NULL` (previously `(auth_provider, oidc_subject)`). Lookups ignore `auth_provider`, so uniqueness must
too. Otherwise one subject could be bound to both a `local` and an `oidc` account. There is no
backfill.

### 5. Removed codes

The `EMAIL_CONFLICT` error code and the `email_conflict` redirect code are removed.

### 6. One redirect-URI expression for both legs (#2026)

The authorization request and the token exchange both derive `redirect_uri` from
`EXTERNAL_URL || request origin` + `/api/auth/oidc/callback`. The callback leg keeps its query string.
Before this change the callback leg ignored `EXTERNAL_URL`, and the exchange failed behind a reverse
proxy without `TRUST_PROXY`.

## Alternatives Considered

- **Keep provisioning behind a flag** (`OIDC_AUTO_PROVISION`). Rejected: the safe default would be off,
  and an allow-list is the only safe form of "on". That is more configuration than current requirements
  justify.
- **Require a password confirmation before linking.** Ruled out by the issue's trust-model decision.
  It also cannot work for `auth_provider = 'oidc'` accounts, which have no password.
- **Switch `auth_provider` to `oidc` on link.** Rejected: `auth_provider` would then stop describing the
  account. The password-change gate would lock a linked admin out of changing a password they still
  use, and unlinking would have to restore the old value. A derived boolean holds no extra state.
- **Reject re-binding to a different subject.** Rejected: providers rotate subjects, for example when
  the operator recreates the OAuth client or switches providers. The link path already requires a
  verified email that matches the account, which is the same evidence that authorized the first
  binding. The `warn` log makes a re-bind visible.
- **Case-sensitive email matching.** Rejected: providers normalise email case inconsistently (Google
  lower-cases, others echo what the user typed). Exact-match preference plus the ambiguity rule covers
  the only hazard: the `users.email` UNIQUE constraint uses `BINARY` collation, and the duplicate-email
  checks in `POST /api/users` / `PATCH /api/users/:id` compare exactly, so case variants can coexist.

## Consequences

### Easier

- The setup admin can use SSO without a second account. Either sign-in method resolves to the same `id`.
- An open provider no longer grants access to a private instance.

### More Difficult

- Adding a household member now requires an admin to create the account first (`POST /api/users`).
  That endpoint always creates a `local` account with a password, so a member who only ever uses SSO
  still gets a password they never use. A passwordless admin-created account is a separate story.
- Providers that do not emit `email_verified: true` (some Azure AD / Entra configurations) cannot
  **link** an account. Accounts they have already linked keep working through the subject path. The
  operator has to fix the provider's claim mapping. Cornerstone offers no bypass on purpose.
- Anyone who controls a verified mailbox at the provider for an account's email can take over that
  account's OIDC binding. This is inherent in the accepted trust model and is bounded by the operator's
  choice of provider.
- There is no unlink operation. An admin can only remove a binding in the database.
