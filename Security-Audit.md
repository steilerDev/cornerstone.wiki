# Security Audit

This page documents all security findings for Cornerstone, maintained by the `security-engineer` agent. Findings are organized by implementation phase.

---

## Audit Summary

| Finding | Severity | Status | PR |
|---------|----------|--------|----|
| [Rate limiting missing on auth endpoints](#medium-rate-limiting-missing-on-auth-endpoints) | Medium | Open | — |
| [Security headers not configured](#low-security-headers-not-configured) | Low | Open | — |
| [Account lockout not implemented](#low-account-lockout-not-implemented) | Low | Open | — |
| [budget_categories.name case-sensitive DB constraint](#low-budget_categoriesname-db-unique-constraint-is-case-sensitive) | Low | Open | #150 |
| [409 error details expose internal counts](#low-409-error-details-expose-internal-counts) | Low | Open | #150 #151 #152 #187 |
| [Vendor email field lacks format validation](#low-vendor-email-field-lacks-format-validation) | Low | Open | #151 |
| [Missing server-side maxLength on text fields](#low-missing-server-side-maxlength-on-text-fields) | Low | Open | #151 #152 |
| [workItemBudgetId cross-vendor boundary not enforced](#low-workitembudgetid-cross-vendor-boundary-not-enforced) | Low | Open | #187 |

---

## Implementation Audit Phase

### [MEDIUM] Rate Limiting Missing on Auth Endpoints

**OWASP Category**: A07 — Identification & Authentication Failures
**Severity**: Medium
**Status**: Open
**Date Found**: 2026-02-16

**Description**:
The `/api/auth/login`, `/api/auth/setup`, and password-change endpoints have no rate limiting. An attacker could attempt credential stuffing or brute-force attacks at unlimited speed.

**Affected Files**:
- `server/src/routes/auth.ts` — no rate limit preHandler on login and setup routes

**Proof of Concept**:
Send unlimited POST requests to `/api/auth/login` with varying passwords; no throttling occurs.

**Remediation**:
Install `@fastify/rate-limit` and apply a preHandler on auth endpoints:
```typescript
await app.register(import('@fastify/rate-limit'), {
  max: 10,
  timeWindow: '1 minute',
  keyGenerator: (req) => req.ip,
});
```
Apply with `{ config: { rateLimit: { max: 5, timeWindow: '1 minute' } } }` on login and setup routes.

**Risk if Unaddressed**:
Credential brute-force is technically possible, though mitigated by bcrypt/Argon2 cost and the self-hosted, low-exposure deployment model.

---

### [LOW] Security Headers Not Configured

**OWASP Category**: A05 — Security Misconfiguration
**Severity**: Low
**Status**: Open
**Date Found**: 2026-02-16

**Description**:
No `Content-Security-Policy`, `Strict-Transport-Security`, `X-Frame-Options`, or `X-Content-Type-Options` headers are set. These are defense-in-depth headers.

**Affected Files**:
- `server/src/app.ts` — no helmet-equivalent plugin registered

**Remediation**:
Install `@fastify/helmet`:
```typescript
await app.register(import('@fastify/helmet'), {
  contentSecurityPolicy: {
    directives: {
      defaultSrc: ["'self'"],
      scriptSrc: ["'self'"],
      styleSrc: ["'self'", "'unsafe-inline'"],
      imgSrc: ["'self'", 'data:'],
    },
  },
});
```

**Risk if Unaddressed**:
Clickjacking and MIME-sniffing risks remain. Low impact given self-hosted deployment.

---

### [LOW] Account Lockout Not Implemented

**OWASP Category**: A07 — Identification & Authentication Failures
**Severity**: Low
**Status**: Open
**Date Found**: 2026-02-16

**Description**:
No account lockout after repeated failed login attempts. Combined with the rate limiting gap, this allows unlimited password attempts per account.

**Affected Files**:
- `server/src/services/userService.ts` — login function has no failed-attempt counter

**Remediation**:
Track failed login attempts in a server-side store (in-memory Map or DB table). After N failures (e.g., 10), require a cooldown period or admin unlock.

**Risk if Unaddressed**:
Brute-force remains theoretically possible. Argon2id hashing significantly limits attack throughput.

---

### [LOW] budget_categories.name DB UNIQUE Constraint Is Case-Sensitive

**OWASP Category**: A04 — Insecure Design
**Severity**: Low
**Status**: Open
**Date Found**: 2026-02-20
**PR**: #150

**Description**:
The `budget_categories.name TEXT UNIQUE NOT NULL` DB constraint is case-sensitive (SQLite default), while the application service enforces case-insensitive uniqueness via a `LOWER()` comparison. A direct database insert (bypassing the application layer) could create duplicate category names differing only by case.

**Affected Files**:
- `server/src/db/migrations/0003_budget_categories.sql` — `name TEXT UNIQUE NOT NULL`
- `server/src/services/budgetCategoryService.ts` — `LOWER()` uniqueness check

**Remediation**:
Change the DB constraint to use a case-insensitive collation:
```sql
name TEXT UNIQUE NOT NULL COLLATE NOCASE
```

**Risk if Unaddressed**:
Very low. Only reachable via direct DB access, which requires physical server access.

---

### [LOW] 409 Error Details Expose Internal Counts

**OWASP Category**: A05 — Security Misconfiguration
**Severity**: Low
**Status**: Open
**Date Found**: 2026-02-20
**PRs**: #150, #151, #152, #187

**Description**:
The 409 conflict error responses from `CATEGORY_IN_USE`, `VENDOR_IN_USE`, `BUDGET_SOURCE_IN_USE`, and `BUDGET_LINE_IN_USE` errors include a `details` field exposing internal relationship counts (e.g., `{ invoiceCount: 3, budgetLineCount: 1 }`). These counts are visible to authenticated clients in the raw API response, though not surfaced in the UI.

**Affected Files**:
- `server/src/errors/AppError.ts` — all `InUse` error constructors

**Proof of Concept**:
Attempt to delete a category/vendor/source in use; the response body includes counts.

**Remediation**:
Remove the `details` field from `InUse` error constructors, or strip it before serialization. The `details` field is intended for debugging but should not expose internal data counts to API consumers.

**Risk if Unaddressed**:
Information disclosure to authenticated users. Low risk given authenticated-only access and self-hosted model.

---

### [LOW] Vendor Email Field Lacks Format Validation

**OWASP Category**: A03 — Injection (stored XSS vector, low severity)
**Severity**: Low
**Status**: Open
**Date Found**: 2026-02-20
**PR**: #151

**Description**:
The `email` field on vendor create/update has no format validation — the AJV schema does not set `format: 'email'` and the service layer has no regex. Any string is accepted and stored. XSS is mitigated by React's auto-escaping, but malformed data could be stored.

**Affected Files**:
- `server/src/routes/vendors.ts` — `email: { type: 'string' }` lacks format constraint

**Remediation**:
Add `format: 'email'` to the AJV schema properties for `email`:
```typescript
email: { type: ['string', 'null'], format: 'email', maxLength: 254 },
```
Note: Fastify must have `ajv.plugins` configured with `ajv-formats` for `format` to be enforced.

**Risk if Unaddressed**:
Malformed email data stored; no direct security exploit path.

---

### [LOW] Missing Server-Side maxLength on Text Fields

**OWASP Category**: A03 — Injection (DoS vector)
**Severity**: Low
**Status**: Open
**Date Found**: 2026-02-20
**PRs**: #151, #152

**Description**:
`budget_sources.terms` and `budget_sources.notes` text fields lack `maxLength` constraints in the AJV request schema. Similarly, `vendors.notes` and `invoices.notes` have AJV-level constraints but no DB-level TEXT length enforcement (SQLite TEXT is unlimited). These omissions allow very large strings to be stored.

**Affected Files**:
- `server/src/routes/budgetSources.ts` — `terms` and `notes` lack maxLength

**Remediation**:
Add `maxLength` to AJV schemas for all free-text fields: `terms: maxLength 500`, `notes: maxLength 2000`.

**Risk if Unaddressed**:
Storage DoS if an authenticated user submits very large text. Low risk in self-hosted deployment.

---

### [LOW] workItemBudgetId Cross-Vendor Boundary Not Enforced

**OWASP Category**: A01 — Broken Access Control (data integrity variant)
**Severity**: Low
**Status**: Open
**Date Found**: 2026-02-21
**PR**: #187

**Description**:
When creating or updating an invoice with a `workItemBudgetId`, the service validates that the referenced budget line exists but does not verify any relationship between the budget line's work item and the invoice's vendor. An authenticated user can link an invoice from Vendor A to a budget line associated with a completely unrelated work item (with no connection to Vendor A). This produces confusing budget aggregation data.

**Affected Files**:
- `server/src/services/invoiceService.ts:131-139` — `createInvoice` FK validation
- `server/src/services/invoiceService.ts:236-246` — `updateInvoice` FK validation

**Proof of Concept**:
1. Create a work item with a budget line (budget line ID = `bl-1`)
2. Create an unrelated vendor (vendor ID = `v-99`)
3. POST `/api/vendors/v-99/invoices` with `{ workItemBudgetId: "bl-1", ... }` — succeeds

**Remediation**:
After verifying the budget line exists, optionally verify the budget line belongs to a work item that references the same vendor:
```typescript
// Check vendor-budget line consistency
if (budgetLine.vendorId && budgetLine.vendorId !== vendorId) {
  throw new ValidationError('Budget line belongs to a different vendor');
}
```
Alternatively, accept as a design decision — the budget line's `vendorId` is optional (a budget line can exist without a vendor) so the cross-link may be intentionally flexible.

**Risk if Unaddressed**:
Data integrity only. No confidentiality breach — all authenticated users can view all work items and invoices. Budget overview aggregation may show unexpected numbers.

---

## Design Review Phase

*No separate design-phase findings; security was reviewed inline with each implementation PR.*

---

## Audit History

| Date | Scope | Reviewer |
|------|-------|----------|
| 2026-02-16 | EPIC-01 Auth (PRs #55–#82) | security-engineer |
| 2026-02-17 | EPIC-03 Work Items (PRs #97–#106) | security-engineer |
| 2026-02-20 | EPIC-05 Budget (PRs #150–#158) | security-engineer |
| 2026-02-21 | EPIC-05 Budget Rework (PR #187) | security-engineer |
