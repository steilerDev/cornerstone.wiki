# ADR-039: One Money Service ("Left to Spend")

## Status

Accepted (2026-10-08); **implemented: EPIC-21** ([#2190](https://github.com/steilerDev/cornerstone/issues/2190)).
Server: [#2228](https://github.com/steilerDev/cornerstone/issues/2228) (plan story 3.1). Consistency test
and the first unified figures: #2232 (story 3.5). UI adoption: Home (#2230, story 3.3), Money › Overview and
the breakdown (#2237, story 4.5), Invoices and the offer and invoice page (#2238, #2239, stories 4.6, 4.7),
Financing and the funding source and grant pages (#2242, story 4.10), the company page and Companies list
(#2244, #2246, stories 4.12, 5.2) and the area page (#2251, story 5.7). Contract 2 of [API Contract › EPIC-21](API-Contract#epic-21-ux-restructure-contracts)
is its HTTP surface; contract 25 (#2237, story 4.5) is the breakdown's. The amendments made when it was
implemented are in the sections below and in the Deviation Log.

Owner decisions: Q4 with the **strict verdict** (§2.0 #23), grants as a percentage of explicitly
eligible items (§2.0 #15, #22), Q3 (no schema change). Builds on
[ADR-029](ADR-029-Quotation-Invoices-In-ActualCost) (offers count as cost),
[ADR-030](ADR-030-Orphan-Budget-Lines-And-Origin-Column) (orphan lines) and
[ADR-036](ADR-036-Scoped-Projections-And-Predicate-Scope) (per-source scoping).

## Context

The same question, "how much money is left?", is answered differently on different screens because the
figures are computed in several places:

- `budgetOverviewService.ts` computes grant payback **twice** in one request: `perSubsidyReductionTotals`
  → `totalReductions` (capped by a second `applySubsidyCaps` call, #1808) and
  `computeSubsidyEffects` + `applySubsidyCaps` → `minTotalPayback` / `maxTotalPayback`.
- `budgetBreakdownService.ts` has a third grant computation whose total differs from both of the
  others (on the owner's data it lands above the capped figure).
- `GET /api/budget/overview` exposes five `remainingVs*` perspectives plus two payback-adjusted ones; the
  client picks different ones on Home and on the Budget page, and Home averages two scenarios and leaves
  grants out.
- An offer or invoice amount that is not yet split onto a task or purchase (`invoices.amount` minus the
  itemized `invoice_budget_lines`) counts nowhere, so the budget looks better than the paperwork.
- Confidence margins apply to offer-linked lines (±5%) although an offer's amount is a signed figure.
- The verdict ("At Risk", "Over Budget") can contradict its own figure and appears with no funding or no
  cost at all.

## Decision

### 1. One service, one computation

A single server module, `server/src/services/moneyService.ts` (new), computes every money figure the UI
shows. Every endpoint that returns a money figure — budget overview, breakdown, Home attention rows, the
companies list, area summaries, the work-items list's expected cost, funding-source and grant pages —
calls it instead of computing its own. The legacy grant paths in `budgetOverviewService.ts` and
`budgetBreakdownService.ts` are deleted when their last consumer moves (story 3.1 keeps the old response
fields, now derived from the money service, so no client breaks mid-epic).

The module is split in two (amended in #2228):

- `server/src/services/shared/moneyEngine.ts`: the **pure** computation (no database access). It works
  in **integer cents**: every stored amount is converted with `toCents()`, every margin and rate is
  applied with `Math.round` to whole cents, and only integers are summed. It converts back to currency
  units (`cents / 100`) only at the output.
- `server/src/services/moneyService.ts`: the database reads, one fixed set of queries per request (one
  per table, never per item, plus a constant number per funding source). It runs the engine once per
  request and assembles the API shapes.

`server/src/services/shared/subsidyCalculationEngine.ts` (`computeSubsidyEffects`, `applySubsidyCaps`)
is **deleted**; the engine replaces both functions. This supersedes the earlier plan that the money
service would reuse `applySubsidyCaps`.

Before #2228 there were **five** grant computations, all replaced by the engine in that story:

1. `budgetOverviewService` `perSubsidyReductionTotals` → `subsidySummary.totalReductions`;
2. `budgetOverviewService` `computeSubsidyEffects` + `applySubsidyCaps` → `minTotalPayback` /
   `maxTotalPayback`;
3. `budgetBreakdownService` (`computeEntitySubsidyPayback`, a per-grant cap block and the per-source
   payback weighting);
4. `shared/subsidyPaybackServiceFactory` (the per-item `GET …/subsidy-payback` endpoints, uncapped);
5. `householdItemService.getTotalSubsidyReduction` (the Purchases list `budgetSummary.subsidyReduction`,
   uncapped, ignoring the grant's categories).

The legacy **cost** fields of the overview and breakdown (`minPlanned`, `maxPlanned`, `actualCost*`,
`remainingVs*` without payback, the breakdown's `projectedMin/Max`, `raw*`, `actualCost*`,
`costDisplay`) are different, retired figures. They are **not** re-derived from the service; they stay
as they are until their last consumer moves and are then removed. Only the **grant-derived** legacy
fields come from the service (see API Contract › Budget Overview and Budget Breakdown).

**Removed in #2237 (story 4.5, amended 2026-10-25).** Money › Overview was the last consumer of both.
`budgetBreakdownService.ts` is deleted: `GET /api/budget/breakdown` is assembled by
`moneyService.getBudgetBreakdown` over the pure module `services/shared/moneyBreakdown.ts`
(`attributePayments`, `computeBreakdown`), API Contract › EPIC-21 contract 25. The legacy cost fields of
`GET /api/budget/overview` are removed; `overview` keeps only the grant-derived `subsidySummary`. Its last
client consumer, the old grants page, was replaced by the Financing pages in #2242 (story 4.10); since then no
client page reads it (Money › Overview reads `money`). With them goes the last ±5 % spread on offer-linked lines
outside the engine: linked lines are face value everywhere (§2).

### 2. Definitions

> **Left to spend = Funding total + Expected grants − Expected cost**

| Term               | Definition                                                                                                                                                                                                                                                                                       |
| ------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| **Funding total**  | `SUM(budget_sources.total_amount)` over sources with `status = 'active'`, own funds included (today's `availableFunds`).                                                                                                                                                                         |
| **Expected cost**  | For every budget line (work-item and household-item lines, orphans included): if it is linked to an offer or invoice through `invoice_budget_lines`, its **itemized amount at face value** (gross); otherwise its **planned amount, gross** (grossed up by `VAT_RATE` when entered net). **Plus the not-yet-split remainder** of every offer and invoice: `amount − SUM(itemized_amount)`, counted when ≥ 1.00 in the configured currency. Refund entries never add cost. |
| **Expected grants**| For grants with `application_status IN ('approved', 'received')` only: `rate × eligible cost`, capped at `maximum_amount × rate` when `maximum_amount` is set (§3). Grants that are `eligible` or `applied` are returned as **possible, not counted**. `rejected` grants are ignored.                    |
| **Range**          | The same formula evaluated twice more, with every **unlinked** line at the low and the high end of its basis margin: own estimate ±20%, professional estimate ±10%, offer ±5%, invoice 0% (`CONFIDENCE_MARGINS`). **Linked lines stay at face value** in all three evaluations. Grants are recomputed per evaluation (a lower cost yields a lower percentage grant). |
| **best / worst**   | `best` = all unlinked lines at their low end; `worst` = all at their high end. `expected` = the planned amounts as entered.                                                                                                                                                                    |

All amounts are computed in integer cents (§1), so every sum is exact.

**Precisions (amended in #2228):**

- **Lines.** The line set is every `work_item_budgets` row, **orphans included** (`work_item_id IS NULL`,
  ADR-030), plus every `household_item_budgets` row. A NULL `includes_vat` counts as gross.
- **Linked** means at least one `invoice_budget_lines` row references the line, whatever the record's
  status (offers included). A linked line costs `Σ itemized_amount` at face value in **all three**
  scenarios; the former ±5% on offer-linked lines is gone. An unknown confidence falls back to the
  own-estimate margin.
- **Not yet split** is computed per record over all four invoice statuses (`quotation`, `pending`,
  `paid`, `claimed`): `amount − Σ itemized_amount`, counted when ≥ 1.00; an over-itemized record counts
  0. It is the same in all three scenarios.
- **Scenarios, not an order.** `expected`, `best` and `worst` name **scenarios**, not a sort order. For a
  cost figure `best ≤ expected ≤ worst`, and for Left to spend `best ≥ expected ≥ worst` (an invariant).
  A grant is recomputed in each scenario, so a grant figure's `best` is usually *below* its `worst` (a
  lower cost gives a lower percentage grant). A **per-item share** of a capped grant can even have
  `best` *above* `worst`: in the worst scenario the other items' costs grow too, so the same capped payout
  is spread over a larger total. Consumers must not assume `best ≤ worst` for grant shares.

### 3. Grants (§2.0 #15, #22)

- **Percentage only.** A grant states its **rate** (`reduction_value`, percent) and an optional
  **eligible-costs cap** (`maximum_amount`, the cap on eligible costs as in the grant letter). The
  expected grant is `min(rate × eligible cost, rate × cap)`. This matches the existing
  `applySubsidyCaps` semantics, where `maximum_amount` of a percentage grant is the eligible-cost cap.
- **Only explicitly listed items are eligible.** Eligible cost = the expected cost of the lines of the
  work items and household items linked to the grant (`work_item_subsidies`,
  `household_item_subsidies`), optionally narrowed by its cost categories
  (`subsidy_program_categories`, with `includes_no_category_items` for uncategorised lines):
  - no categories and the flag off: every line;
  - no categories and the flag on ("No category" alone): **only** lines without a category (#2395);
  - categories: the lines in them, plus lines without a category when the flag is on.

  The same filter applies to percentage and legacy fixed grants. A grant
  with no linked items contributes 0 — there is **no project-wide grant**. The UI requires at least one
  item when a grant is added; the API keeps accepting a grant without items so existing data stays valid.
- **The payout is not tracked.** `received` is a status (the end marker), not an amount; no received
  amount is stored or asked for.
- **Fixed amounts are not offered.** `reduction_type` stays in the schema; the UI never offers `fixed`.
  Existing `fixed` rows, if any, are **kept and shown unchanged** (owner decision; legacy rule restored
  in #2228), per scenario:
  1. For **each linked item**, `reduction_value` is split equally over that item's eligible lines
     (largest remainder in cents, ties by line id ascending).
  2. Each line's part is capped at that line's cost in the scenario. The sum of the capped parts over
     all linked items is the **uncapped payout**.
  3. When `maximum_amount` is set it caps the payout (for a fixed grant it caps the payout, not the
     eligible cost), and the capped payout is spread over the lines **weighted by their capped parts**
     (largest remainder in cents). Without a cap each line keeps its capped part.
  4. A linked item with **no eligible line pays 0** (so no item's cost can go negative).
  5. `eligibleItemCount` still counts every linked item. `capped` is decided as for every grant
     (below); the per-line cap of step 2 alone does not set it.

  Fixed grants are shown read-only, so no stored data is silently ignored.
- **Pro rata per line, item, area and type.** A percentage grant's payout (after the cap) is spread
  over its eligible lines in proportion to their cost in the same scenario (fixed grants: weighted by
  their capped parts, above), with **largest-remainder allocation
  in cents**: each line gets `floor(payout × cost / eligibleCost)`, and the leftover cents go one each
  to the largest fractional remainders, ties broken by line id ascending. The shares therefore add up to
  the payout exactly. When every eligible line costs 0 the payout is split equally. Per-item, per-area
  and per-type "Expected grants" and "After grants" are sums of the line shares of **counted** grants,
  so they always add up to the project total.
- **Capped.** A grant is capped when its uncapped payout exceeds its payout in the worst scenario. The
  legacy `oversubscribedSubsidies` and breakdown `subsidyAdjustments` lists are derived from this.
- **Rejected grants** are ignored by the engine: they count 0 and are not possible grants. They are still
  **listed** on Financing, on an item's Cost tab and in the Tasks and Purchases row chips (#2395).

### 4. The verdict (strict, §2.0 #23)

| Condition                                           | Verdict       |
| --------------------------------------------------- | ------------- |
| no active funding source, or expected cost = 0      | `null` (no verdict is shown) |
| `leftToSpend.expected < 0`                          | `over_budget` |
| otherwise                                           | `on_budget`   |

- There is **no "Tight"** verdict. The range (best / worst) is shown **inside** the figure ("−€X · Over
  budget · range −€Y to +€Z"), so uncertainty is visible without a third verdict.
- A verdict never contradicts its figure: `over_budget` only with a negative figure, `on_budget` only with
  zero or a positive one. This is a unit-tested invariant.

### 5. The label registry (closed list)

Every money figure in the UI renders through one component (`MoneyFigure`) with a label from this closed
registry and the definition as its tooltip. A figure without a registry label is a review finding.

| Label                  | Definition                                                                                                                             |
| ---------------------- | -------------------------------------------------------------------------------------------------------------------------------------- |
| Left to spend          | §2 (with range and verdict)                                                                                                            |
| Funding total          | §2                                                                                                                                     |
| Expected cost          | §2                                                                                                                                     |
| Expected grants        | §2, §3                                                                                                                                 |
| After grants           | Expected cost − expected grants (pro rata)                                                                                             |
| Paid                   | The residual of invoices `paid` or `claimed`, plus progress payments (deposits) `paid` or `claimed` on any record (offers included), minus received refunds (`aggregateInvoiceStatusBreakdown`, whole records) |
| Still to pay           | Invoices `pending` minus their progress payments, plus progress payments `pending` (also on offers). `claimed` never counts (`computeOpenAmounts`, the helper behind the Invoices summary and the company balance) |
| Not yet paid           | Expected cost − Paid, in each scenario                                                                                                 |
| Ready to submit        | Items `pending` or `paid` (not `claimed`) funded by a source of type `bank_loan` or `credit_line`: exactly the set the bank report's draw-down request lists. Own funds never count |
| Remaining on offer     | Offer amount − its progress payments                                                                                                   |
| Not yet split          | Offer or invoice amount − itemized amount (≥ 1.00)                                                                                     |
| Allocated              | Expected cost of the lines funded by a source                                                                                          |
| Unallocated            | Source amount − allocated, when ≥ 0                                                                                                    |
| Over-allocated         | Allocated − source amount, when > 0 (shown as is, §2.0 #18)                                                                            |
| Submitted              | Paid amounts included in a draw-down request (`claimed`), per source                                                                   |
| Amount                 | A record's own amount                                                                                                                  |
| Eligible costs up to   | A grant's `maximum_amount`                                                                                                             |
| Estimate               | The planned amount of an unlinked line, with its basis margin                                                                          |
| Received               | A grant status only; no amount                                                                                                         |

Per-source figures (Allocated, Paid, Submitted, Ready to submit) keep today's tagged-deposit rules
(Rail A / Rail B in `budgetSourceService.ts`) and the scope rules of ADR-036; the money service reuses
that aggregation rather than re-deriving it. The own-funds (discretionary) source's Paid and Submitted
include the lines assigned to it by id, plus lines without a source and invoice remainders (a #2228 fix:
lines assigned by id were missing). **Ready to submit** is the bank report's draw-down set
itself: `sourceReportService.getDrawDownSet` and `getSourceReport(…, 'claim', …)` share one status
predicate (`REPORT_TYPE_STATUSES`), one Rail A filter and Rail B loader (`railALineFilter`,
`loadRailBRows`) and one combine-and-round path (`mergeContributions`, then `roundContributions`:
per-invoice rounding, zero rows dropped; `sumRoundedAmounts` for the total). `getDrawDownSet` reaches
it through `combineSourceContributions`; the report calls the two steps directly because it also needs
the line-level Rail A contributions. Only `bank_loan` and
`credit_line` sources have one; every other source type, own funds included, reports zero.

**"By type" has two readings (amended in #2228)**, and both are served:

- **by item type** (`byType`): work items (orphan lines included) and household items, each with
  Expected cost, Expected grants and After grants. With Not yet split they add up to the project's
  Expected cost.
- **by record type** (`records.offers`, `records.invoices`): count, amount, Paid and Still to pay per
  record type (offers also Remaining on offer). The two record types add up to the project's Paid and
  Still to pay.

**Paid and Still to pay per cost line (amended in #2237, story 4.5).** This replaces the earlier rule
"per area the service returns Expected cost, Expected grants and After grants, but no Paid". Paid and
Still to pay stay whole-record figures; the breakdown **attributes** them to the record's cost lines, so
every breakdown row has them and every view adds up to the project's Paid and Still to pay exactly.
`attributePayments` (pure, `services/shared/moneyBreakdown.ts`), over **all** records (offers and
invoices, every status) and the same deposit rows `computePayments` reads:

1. **Per record** `r`: `P_r = toCents(paid + claimed)` of `aggregateInvoiceStatusBreakdown` over `r`'s
   rows (refunds make it negative), `O_r = toCents(computeOpenAmounts(rows).byInvoice.get(r))` (≥ 0).
   The rows are grouped by record once, never filtered per record.
2. **Reconcile to the project figure.** `computePayments` rounds per record type, not per record, so with
   stored amounts finer than a cent Σ `P_r` can differ from `paidCents` by a few cents. The difference is
   added to the record with the largest `|P_r|` (ties: record id ascending); the same for `O_r` against
   `stillToPayCents`. With cent-exact amounts the difference is 0.
3. **Weights:** each link of `r` weighs its itemized amount in cents (`max(0, …)`); the record's
   not-yet-split remainder weighs `notYetSplitByInvoice.get(r)` from the engine (present only when
   ≥ 1.00, over-itemized records have none). A record with neither gets the single weight
   "Not yet split" 1. Weights that are all 0 split equally (`largestRemainderSplit`).
4. **Tagged shares (owner decision #2237: align with tagged progress payments).** A progress payment
   tagged to a funding source (`invoice_deposits.budget_source_id = s`) goes to `r`'s lines of that
   source, as on the funding-source pages (Rail B), instead of being spread over all of `r`'s lines.
   Per record `r` and tagged source `s`, each progress payment counted once (by id):
   - `TP(r,s)` = Σ `toCents(amount)` of `r`'s payments tagged `s` with status `paid` or `claimed`,
     refunds negative (the Rail B rule: `sumTaggedDepositContributions` with `{paid, claimed}`);
   - `TO(r,s)` = Σ `toCents(amount)` of `r`'s payments tagged `s` with status `pending` and entry type
     not `refund` (pending refunds are not in `O_r`, as in `computeOpenAmounts`).

   `s` is **matched** on `r` when `r` has at least one link to a line whose `budget_source_id = s`
   (the id compared as stored). For a matched `s`, `TP(r,s)` and `TO(r,s)` are split over **those
   lines only**, weighted by their itemized cents (all 0 → equally), never to the remainder or to lines
   of other sources. For an **unmatched** `s` (no line of that source on `r`) the payment is not set
   aside: it stays in the untagged part (step 5) and is split like any other payment.
5. **Untagged part:** `UP_r = P_r − Σ_matched TP(r,s)` and `UO_r = O_r − Σ_matched TO(r,s)`, split over
   **all** weights of step 3 (links and remainder). Tagged shares are per-payment cents and `P_r` /
   `O_r` are the reconciled figures (step 2), so the reconciliation difference and any sub-cent rounding
   land in the untagged part, never in a tagged share. The Not yet split remainder takes part only in
   the untagged split.
6. **Split** every part (`TP`, `TO`, `UP`, `UO`) with `largestRemainderSplit` (cents, ties by key
   ascending) on its absolute value, then re-apply the sign. Any part may be negative (refunds; `UO_r` by
   a cent when step 2 reconciles a record down onto pending tagged payments). The "Not yet split" key is
   a constant that cannot collide with a line id.

Invariant: Σ line shares + the Not yet split share = `money.paid` (and `money.stillToPay`), in cents.
**Not yet paid** per row = its expected cost − its Paid, per scenario; it can be below 0 when a record's
payments exceed its counted cost (overpayment, or a remainder below 1.00, which is not in Expected cost),
and is then shown as is. The source filter of the breakdown does not change the attribution; it drops the
excluded lines' shares, so a filtered breakdown total covers the surviving lines plus Not yet split
(which no filter removes) and is not the project Paid / Still to pay; the Money headline and facts are
never filtered. Rows group lines (area › item › line, item type, cost category, funding source),
and the record remainders with their shares form one **Not yet split** row in every view.

Per record, Σ tagged shares + the untagged part = `P_r` (and `O_r`), so the invariant above holds
unchanged. Canonical fixture (the Rail A/B one): a paid record of 1,000.00, line A 600.00 (source A),
line B 400.00 (source B), a paid progress payment of 150.00 tagged A. `TP(r,A)` = 150.00 → line A;
`UP` = 850.00 → 510.00 / 340.00; line A 660.00, line B 340.00, the same as Rail A + Rail B.

Breakdown rows are **parts** of the project figures, not figure answers: they carry no `data-figure`
marker (Architecture › Figure consistency); the server consistency test asserts their sums instead. The
breakdown's **By funding source** rows are the lines a source funds (Expected cost = Allocated); their
Paid / Still to pay are those lines' attributed payments, tagged progress payments included (step 4).
What still differs from the per-source figures of the funding-source pages (Rail A + Rail B, whose Paid
and Submitted together are the breakdown's Paid):

- **Own funds.** The pages give own funds the lines with no source, the lines assigned to it, every
  record remainder above 0 and the payments tagged to it. The breakdown keeps lines with no source in
  the **Unassigned** row and remainders ≥ 1.00 in **Not yet split**; a remainder below 1.00 has no
  weight, so its payments go to the record's lines. The pages' own funds ≈ the breakdown's own-funds
  row + Unassigned + Not yet split.
- **Unmatched tagged payments.** Rail B counts a tagged payment to its source even when the record has
  no line of that source; the breakdown spreads it with the untagged part (step 4), since a source row
  only holds lines.
- **Over-itemized records.** Rail A gives each line `itemized × fraction`, which can add up to more than
  the record; the breakdown splits only what the record holds.
- **Rounding.** The pages sum floats; the breakdown splits cents with largest remainder.

With cent-exact amounts, every tagged payment matched, no remainder below 1.00, no over-itemized record
and no line without a source, a source row's Paid equals that source's Paid + Submitted on its page.

### 6. No schema change (Q3)

Everything above is computed from existing columns. Explicitly **out** (owner decision Q3, closed, not
parked): an offer entity (O1), a paid date on invoices (O5), several trades per company (O4), a task in
several areas (O6). Their UI answers are in the plan §7.6.

### 7. Verification

- A **synthetic** regression fixture (same shape and arithmetic as a real project, renamed entities,
  scaled amounts — never real data, Q18) pins every registry figure.
- A server-side consistency test (#2228) runs the service and every server consumer on that fixture
  and asserts equal values: the overview's grant-derived fields, the breakdown's grant fields, the
  per-item payback endpoints, the Purchases `subsidyReduction`, each source's `allocated` against its
  `usedAmount`, Ready to submit against the bank report, and Still to pay against the Invoices summary
  and the company balances.
- A consistency test (plan story 3.5, **implemented** in #2232) renders the figure surfaces and asserts
  equal figures for equal labels (Architecture › Figure consistency). Built: every figure element carries
  `data-figure="<kind>"` (closed list `client/src/types/figureKind.ts`); the E2E registry
  `e2e/fixtures/figureSurfaces.ts` reads Home Pulse, Money › Overview, the Invoices summary and a company
  page and compares them with `money` (and the company balance) from the API; a screen shows at most one
  Left to spend figure and none of its former labels. The stories that built the remaining surfaces
  registered them in their own PRs, so `PENDING_SURFACES` is empty. Registered today: project figures
  (`PROJECT_SURFACES`: Home Pulse, Money › Overview headline and facts, the Invoices "To pay" footer) and
  subject figures (`SUBJECT_SURFACES`: company page Still to pay and Paid, Companies list, invoice page
  Paid and Still to pay, funding source Paid and Ready to submit, area page Paid, plus the holds-up
  surfaces of Home, the Tasks and Milestones lists, the task page and the Schedule). The file
  `e2e/fixtures/figureSurfaces.ts` is the authoritative list. The server consistency block gained Home
  Pulse, Invoices `claimable` and the attention N8 rows.
- Two definitions found by 3.5 were unified in #2232: Money › Overview's legacy "Remaining Budget" pair
  was replaced by one interim Left to spend row from `money.leftToSpend` (replaced in turn by the Money
  headline in #2237, story 4.5), and the Invoices
  "Ready to submit" card (`summary.claimable`) now comes from `getReadyToSubmit(db)`, the same function
  as `money.readyToSubmit` (§5).
- #2237 (story 4.5) extends the server consistency block with the breakdown (contract 25), read through
  `GET /api/budget/breakdown`: unfiltered totals equal `money`, every view's rows plus Not yet split equal
  the total, source rows equal `allocated`, offer-linked lines are face value, and a filtered request
  changes only the excluded lines. The Money headline and facts join the rendered registry.

## Consequences

### What becomes easier

- One number per label on every screen; Home and Money can no longer disagree.
- The figure counts everything signed or billed, so it can only get worse by new decisions, not by
  bookkeeping (splitting an offer onto tasks no longer changes Left to spend).
- Grant figures are explainable from the grant letter (rate, cap, listed items).

### What becomes harder

- The figure is stricter than today's: a project whose open estimates make the range cross zero now
  reads "Over budget" as soon as the expected figure dips below zero. This is the owner's explicit choice.
- Removing the project-wide grant behaviour means a grant that relied on category matching alone now
  shows 0 until its items are listed; the grant page must make that visible (an empty "eligible items"
  section with Link items).
- The legacy overview fields must be kept (derived) until every consumer moves, then removed in one
  breaking-change-free sweep (no external API consumers exist).

### Alternatives considered

- **Symmetric verdict with "Tight"** (plan's first recommendation): rejected by the owner (§2.0 #23).
- **Midpoint of today's min/max planned**: ignores unsplit amounts and puts margins on signed offers.
- **Store a computed `left_to_spend` snapshot**: rejected; a derived figure must not be stored (it would
  need invalidation on every money write, for a dataset small enough to compute per request).

## Deviation Log

| Date | Section | Deviation | Resolution |
| ---- | ------- | --------- | ---------- |
| 2026-10-19 | §1 | Five grant computations existed, not three: overview ×2 (`perSubsidyReductionTotals`; `computeSubsidyEffects` + `applySubsidyCaps`), breakdown, the per-item payback factory and the Purchases `budgetSummary.subsidyReduction`. | #2228 replaces all five with the money engine, so no two endpoints can disagree on a grant figure. |
| 2026-10-19 | §1 | The ADR planned to reuse `applySubsidyCaps` beside `subsidyCalculationEngine.ts`. | Implemented as a pure integer-cent engine (`services/shared/moneyEngine.ts`) plus the reading service (`services/moneyService.ts`); `subsidyCalculationEngine.ts` is deleted. |
| 2026-10-19 | §1 | "The old response fields are derived from the money service" read as all legacy fields. | Only the **grant-derived** legacy fields come from the service (`subsidySummary.*`, `remainingVs*WithPayback`, breakdown `subsidyPayback` / `minSubsidyPayback` / `subsidyAdjustments` / per-source `subsidyPaybackMin/Max`, the per-item payback endpoints, Purchases `subsidyReduction`). The legacy **cost** fields are different, retired figures; they stay unchanged until their last consumer moves and are then removed. |
| 2026-10-19 | §2 (Precisions) | Legacy min/max fields assumed an ordering. They are now mapped **by scenario**: `minTotalPayback` / `minSubsidyPayback` / `minPayback` = best scenario, `maxTotalPayback` / `subsidyPayback` / `maxPayback` = worst scenario. | Documented: for a per-item share of a capped grant the best-scenario share can exceed the worst-scenario one, so a capped item can show min > max. Project totals keep min ≤ max. |
| 2026-10-19 | §2 (Precisions) | Orphan lines, "linked" and Not yet split were not pinned down. | Orphan lines count; linked = any `invoice_budget_lines` row, any status; linked lines are face value in all scenarios; Not yet split over all four statuses, over-itemized counts 0. |
| 2026-10-19 | §3 | The fixed-amount rule said only "computed as today". | Legacy fixed grants are **kept and shown unchanged** (owner): per linked item `reduction_value` is split equally over the item's eligible lines, each part capped at the line's cost; the sum is the uncapped payout; `maximum_amount` caps the payout, spread over the lines weighted by their capped parts. All splits are largest remainder in cents. (Corrected 2026-10-20, #2228 review: an earlier revision of this page described a superseded rule — `reduction_value × linked items`, split equally over the items — that the implementation does not use.) |
| 2026-10-20 | §3 | Visible change: before #2228 the per-item payback endpoint showed a fixed grant's flat `reduction_value` for a linked item with no eligible line. | Such an item now pays 0 from a fixed grant, so no item's cost can go negative and every share sits on a line (per item, area, type and source). `eligibleItemCount` still counts it. |
| 2026-10-20 | §5 (per-source Paid, Submitted) | Bug fix in #2228: the own-funds (discretionary) source's Paid and Submitted counted only lines without a source plus invoice remainders, not lines **assigned to it by id**. | Own funds' Paid and Submitted now also include the lines whose `budget_source_id` is the own-funds source. Other sources are unchanged. |
| 2026-10-19 | §3 | Code counted `eligible` and `applied` grants; the user docs already said only Approved and Received grants count. | The code now matches the docs; `eligible` / `applied` grants are returned as possible (`possibleGrants`, `grants[].counted: false`), per item with `counted: false`. |
| 2026-10-19 | §5 | "By type" was ambiguous. | Read both ways: by **item type** (`byType`: work items incl. orphan lines, household items) and by **record type** (`records.offers` / `records.invoices`: count, amount, Paid, Still to pay; offers also Remaining on offer). |
| 2026-10-19 | §5 | Contract 2 listed `paid` per area. | Dropped: Paid is a whole-record figure and cannot be attributed to an area. Story 5.7's area summary defines it if needed. |
| 2026-10-19 | §5 (Paid, Not yet paid) | Paid said "on records not fully paid"; Not yet paid said "per line". | Paid = `aggregateInvoiceStatusBreakdown` paid + claimed (progress payments on any record, offers included; received refunds negative). Not yet paid = Expected cost − Paid per scenario. |
| 2026-10-20 | §5 (Ready to submit) | #2228 review round 2: the page named `combineSourceContributions` as the combiner both the bank report and the draw-down set call; the report calls its two steps instead. | Named the shared helpers precisely: `railALineFilter`, `loadRailBRows`, `mergeContributions`, `roundContributions`, `sumRoundedAmounts`. `getDrawDownSet` goes through `combineSourceContributions`; `getSourceReport` uses the same steps directly because it also needs the line-level Rail A contributions. No behaviour change. |
| 2026-10-22 | §5 (Ready to submit), §7 | #2232 (story 3.5): Ready to submit had a second definition. `GET /api/invoices` `summary.claimable`, shown as the Invoices "Ready to submit" card, counted every pending or paid invoice's residual except discretionary deposits, not the draw-down set over loan and credit-line sources. Money › Overview also still showed the former name of Left to spend ("Remaining Budget", two client-computed values over all sources, any status). §7 named Financing and an Invoices footer, which are not built yet. | `getReadyToSubmit(db)` in `moneyService.ts` is the one computation for `money.readyToSubmit`, `sources[].readyToSubmit` and `summary.claimable`. Money › Overview shows one interim Left to spend row from the money service. §7 records what 3.5 built and which surfaces are registered as pending for 4.5, 4.6, 4.10 and 4.12. |
| 2026-10-25 | §1 | §1 said the legacy breakdown and the legacy overview cost fields stay "until their last consumer moves", with no record of when; both still put a ±5 % spread on offer-linked lines (`quote` margin) that the engine dropped in #2228. | #2237 (story 4.5) moves Money › Overview, their last consumer. `budgetBreakdownService.ts` is deleted, `GET /api/budget/breakdown` is rebuilt on the money service (`moneyBreakdown.ts`, API Contract › EPIC-21 contract 25), and `overview` keeps only `subsidySummary`. |
| 2026-10-25 | §5 (per area, no Paid) | §5 said Paid "cannot be attributed to an area (an invoice can span several)". The breakdown's payment basis (All · Paid · Not yet paid) and its Paid / Still to pay columns need a Paid per row that adds up to `money.paid`. The legacy breakdown had attributed Paid per line (`itemized × paid fraction`), but with float sums that did not reconcile with the project figure. | Amended: each record's Paid and Still to pay are split over its links by itemized amount, with its not-yet-split remainder as one more weight (largest remainder in cents, reconciled to `computePayments`), so every view adds up exactly. Rows are parts, not `data-figure` surfaces. By funding source rows are the lines a source funds, which is not the per-source Paid of the funding-source pages. |
| 2026-10-25 | §5 (per-line Paid, tagged progress payments) | #2237 phase 0 spread a tagged progress payment over all lines of its record, while the funding-source pages (Rail B) count it to the tagged source; escalated as a principle-5 question. | Owner chose to align with tagged payments. Steps 4–6: a tagged payment goes to the record's lines of its source (by itemized cents); with no such line it stays in the untagged split; reconciliation and rounding land in the untagged part. The remaining differences from the funding-source pages (own funds, unmatched tags, over-itemizing, rounding) are listed. Totals unchanged. Mirrored in API Contract › EPIC-21 contract 25 rule 6. |
| 2026-10-25 | §5 (source filter) | #2237 server QA read "does not change the attribution" as the filtered total staying at the project Paid. | Clarified: the filtered breakdown total follows the surviving lines plus Not yet split; headline and facts are never filtered (contract 25 rules 2–4). |
| 2026-11-25 | Status, §1 (`subsidySummary`), §7 | #2262 (P6.3). The status listed only the server (#2228) as implemented and UI adoption as future stories; §1 named the old grants page as the last `subsidySummary` consumer "until 4.10"; §7 said Financing, the Invoices footer and the Money headline "do not exist yet" and were `PENDING_SURFACES`, and called the Money overview's Left to spend row interim "until 4.5". | Status final with the implementing stories (#2228, #2232, #2230, #2237–#2239, #2242, #2244, #2246, #2251). §1: no client page reads `subsidySummary` since #2242 (the field stays in the response). §7: `PENDING_SURFACES = []` (`e2e/fixtures/figureSurfaces.ts`), registered surfaces listed by group; the interim row was replaced by the headline in #2237. |
| 2026-12-06 | §3 (category filter, rejected grants) | #2395. The engine treated a grant with only "No category" (`includes_no_category_items` on, no categories) as covering **every** line of its items. The page did not define that case, and said rejected grants are not listed, while Financing and the Cost tab list them. | Bug fix: such a grant covers only lines without a category, so its amount drops, and Left to spend drops with it when the grant is approved or received. The three filter cases are written out. Rejected grants: the engine ignores them, the UI lists them. No stored data changes. |
