# ADR-034: Client-Side Report PDF Generation: pdfmake + pdf-lib

## Status

Accepted

## Context

The Bank Report Wizard (mini-epic "Bank Report Wizard", stories #1878/#1879) produces the single most externally-visible artifact Cornerstone generates: a PDF claim package handed to a bank or subsidy authority. It is composed of three parts:

1. A **cover letter** — addressee, claim period, total amount, signature block.
2. An **overview table** — one row per invoice/budget line (vendor, invoice number, date, invoice amount, allocated amount, budget source, appendix marker), followed by a **legend block**: numbered notes for documents that could not be attached, plus document-level legend entries explaining the inline row annotations (see the legend addendum below).
3. An **appendix** — the original invoice PDFs, fetched from Paperless-ngx and appended page-for-page behind the generated pages.

Part 3 is the constraint that shapes everything else: the deliverable is not a rendered document, it is a **generated document merged with foreign PDFs that already exist in Paperless**. Any solution must both _author_ pages and _splice in_ pages from arbitrary third-party PDFs.

The wizard is also interactive. Step 4 offers options (attach documents on/off, include zero-allocation lines, grouping) and shows a live preview in an iframe. The product requirement is **"whatever is previewed is what ships"** — the bytes in the preview must be byte-identical to the bytes that are downloaded or uploaded back to Paperless. This rules out any design where preview and export are separate render passes.

Deployment context matters as much as the feature: Cornerstone is a **single Docker container** serving **fewer than 5 users**, with SQLite on a volume and no worker process, no job queue, and no headless-browser runtime (ADR-003, ADR-007). Paperless-ngx is already the system of record for documents (ADR-015), so the app is not itself a document archive — a generated report either goes straight to the user's disk or is uploaded back into Paperless.

### Alternatives Considered

| Option                                        | Where it runs | Can merge foreign PDFs    | Container cost                                        | Native binaries       | Preview fidelity                               |
| --------------------------------------------- | ------------- | ------------------------- | ----------------------------------------------------- | --------------------- | ---------------------------------------------- |
| **pdfmake + pdf-lib in the browser** (chosen) | Client        | Yes (pdf-lib `copyPages`) | None                                                  | No (pure JS)          | Exact — preview _is_ the artifact              |
| Puppeteer / headless Chromium HTML→PDF        | Server        | No (needs a second tool)  | Very high (~300MB+ Chromium, sandbox/`--no-sandbox`)  | Yes (Chromium binary) | Approximate (re-render per request)            |
| PDFKit (or pdfmake) on the server             | Server        | No (needs pdf-lib anyway) | Moderate (CPU/RSS spikes on the only process)         | No                    | Approximate (needs a preview endpoint + cache) |
| Server-side pdfmake **+ pdf-lib**             | Server        | Yes                       | Moderate; adds a stateful preview/temp-file lifecycle | No                    | Only via a cached-artifact endpoint            |
| jsPDF in the browser                          | Client        | Partial/awkward           | None                                                  | No                    | Exact                                          |

### Evaluation

**Client-side generation (chosen).**

- **It is what makes "preview equals download" true by construction.** The wizard already holds the full report payload (`GET /api/source-reports`) and can fetch each linked document through the existing proxy (`GET /api/paperless/documents/:id/preview`). Generating in the browser produces one `Blob` that is simultaneously the iframe `src` (via `URL.createObjectURL`) and the bytes handed to the download anchor and to the Paperless upload. There is no second render pass to diverge, and no server-side artifact cache, temp directory, or TTL to reason about.
- **Zero added server surface.** No new server dependency, no new runtime in the image, no PDF code path to keep patched, and no CPU/RSS spike on the single process that also serves the API and the SPA. A 40-invoice report merging 40 multi-megabyte PDFs is a meaningful memory transient; on the client it is the user's own tab, and it cannot degrade the API for anyone else.
- **The client is already where the work is.** Every option toggle changes the document; server-side generation would mean a network round trip per toggle plus an artifact lifecycle, for a document only ever consumed by the person who requested it.
- **Fits the scale.** Fewer than 5 users, one container. Server-side PDF rendering is machinery for multi-tenant/scheduled reporting; neither exists here.
- **Paperless is the archive.** The report does not need to be persisted server-side to be durable — the upload sink puts it back into Paperless, which is already the document system of record (ADR-015). This removes the strongest argument for server-side generation (server-owned, retrievable artifacts).

**Puppeteer / headless Chromium (rejected).** Adds a platform-specific Chromium binary — a direct violation of the dependency policy's no-native-binaries rule for build/render tooling (CLAUDE.md, ADR-004), and a known hazard in the ARM64-emulated dev environment. It would multiply the image size several-fold, add a sandbox/`--no-sandbox` security decision to the container, and become a recurring CVE-patching surface. It still cannot append foreign PDF pages, so pdf-lib (or similar) would be needed anyway. Rejected outright.

**PDFKit / pdfmake on the server (rejected).** Pure JS and dependency-policy-clean, but it buys nothing the client does not already provide while costing: (a) a new preview endpoint with an artifact cache or temp-file lifecycle, (b) a per-toggle round trip that ships every generated PDF over the wire twice (preview, then export), (c) render CPU and peak RSS on the single process, and (d) the loss of the byte-identity guarantee unless the preview artifact is itself retained and re-served. Since a server-side design would _still_ need pdf-lib for the appendix, the only difference from the chosen design is where the bytes are built — and the server is the worse place at this scale.

**jsPDF (rejected).** Viable for simple output, but its declarative table/layout story is weaker than pdfmake's document-definition model (which the cover letter and 7-column overview lean on heavily), and it does not solve foreign-page merging either.

### Why two libraries, not one

This is the non-obvious part of the decision. **pdfmake generates; pdf-lib merges.** pdfmake takes a declarative document definition (styles, tables, column widths, headers/footers) and renders it to a fresh PDF, but it has no ability to embed pages from an existing PDF. pdf-lib can load arbitrary PDFs and `copyPages` them into a target document, but authoring a styled multi-page table with it means hand-positioning text. The split is therefore along a real capability seam, not redundancy:

```
pdfmake:  report data + i18n + formatters  ->  cover letter + overview pages (Blob)
pdf-lib:  that Blob + N fetched Paperless PDFs  ->  final merged Blob
```

## Decision

Generate report PDFs **entirely in the browser**, using **`pdfmake@0.3.11`** for document authoring and **`pdf-lib@1.17.1`** for merging fetched Paperless invoice PDFs into the appendix. Both are exact-pinned (no caret) per the dependency policy, together with `@types/pdfmake@0.3.3`. The combined subtree (27 transitive packages: `fontkit`, `pdfkit`, `restructure`, `pako`, `brotli`, `linebreak`, `@noble/*`, `unicode-*`) is pure JavaScript with no install scripts and no platform-specific binaries, and hoists to the root `node_modules/` with zero workspace nesting.

No server-side PDF dependency is added, and no new API endpoint is introduced — the pipeline consumes only pre-existing endpoints (`GET /api/source-reports`, `POST /api/source-reports/mark-claimed`, `POST /api/paperless/documents`, `GET /api/paperless/documents/:id/preview`).

### Module structure (`client/src/lib/reportPdf/`)

| Module              | Role                                                                      |
| ------------------- | ------------------------------------------------------------------------- |
| `loader.ts`         | Lazy `import()` of both packages, promise-cached; owns vfs/font wiring    |
| `shared.ts`         | Page header/footer builders, table layout constants, PDF-local formatters |
| `coverLetterPdf.ts` | Pure function: report -> cover-letter `Content[]`                         |
| `overviewPdf.ts`    | Pure function: report -> overview-table `Content[]`                       |
| `merge.ts`          | Orchestration: fetch documents, build, pdfmake render, pdf-lib merge      |
| `sinks.ts`          | Output: browser download / preview blob URL / upload to Paperless         |
| `types.ts`          | `ReportPdfOptions`, `GeneratedReport`, `SkippedDocument`                  |

The content builders are **pure functions**. They therefore cannot call React hooks, which has a direct consequence: anything locale- or configuration-dependent must be **threaded in as a parameter**, not read from a module default. Builders take `t: TFunction` and a resolved `{ formatCurrency, formatDate }` pair supplied by the page from `useFormatters()`. Reaching for the bare `formatCurrency`/`formatDate` module exports inside a builder silently falls back to `en-US` + `EUR`, ignoring both the user's locale and the `CURRENCY` env config — see the Lessons section.

### Lazy-loading contract (load-bearing, verify on every change)

The ~2MB cost (dominated by the base64 Roboto virtual file system) stays out of the initial bundle **only** because every static reference to either package is `import type`, which TypeScript erases. The sole value-level references in the entire client graph are the `import()` calls inside `loader.ts`. Webpack's `splitChunks: { chunks: 'all' }` (ADR-004) then keeps them in async chunks, and `ReportWizardPage` is additionally `lazy()`-loaded in `App.tsx`.

**One plain `import { X } from 'pdfmake/...'` anywhere in the client graph silently pulls all ~2MB into the initial bundle.** The guard is:

```bash
grep -rn "from 'pdfmake\|from 'pdf-lib" client/src --include=*.ts --include=*.tsx | grep -v "import type"
```

This must return nothing. Any future consumer of these libraries must go through `loader.ts`.

### pdfmake 0.3.x constraints (empirically verified; pinned by `loader.test.ts`)

These are library-version-specific facts that cost review rounds to discover. They are recorded here because they are institutional knowledge, not test trivia:

- `pdfmake/build/pdfmake` is a **UMD/CJS bundle**. Under NodeNext ESM the real exports live on the dynamic-import namespace's `.default`, not on the namespace. The namespace object is **non-extensible**, so assigning `.vfs` onto it throws `TypeError: Cannot add property vfs`.
- `pdfmake/build/vfs_fonts` **default-exports the font map directly**. The `.pdfMake.vfs` wrapper shape is pre-0.3.x and does not apply.
- `pdfMake.fonts` defaults to `{ Roboto: … }` **only**. Any other font family named in `defaultStyle` throws `Font 'X' in style 'normal' is not defined`. By contrast, an unknown **style** name is silently ignored (probed — no throw), so stray `style:` references are dead code rather than crashes.
- `widths: 'auto'` applies **no total-width constraint** — an over-wide table simply runs off the page rather than wrapping or erroring. Use `'*'` for the flexible column. A4 portrait with 40pt margins gives a content width of exactly **515.28pt**.
- `getBlob()` is promise-based per `@types/pdfmake@0.3.3` and works under jsdom. `getBuffer()` with a callback did not fire in plain Node CJS — probe inside Jest/jsdom, not a bare Node script.
- Rendering **mutates** the `content` objects in place (pdfmake annotates `_minWidth`, `_maxWidth`, `positions`, `__height`). This is the mechanism by which real layout geometry can be asserted in tests.

### Testing requirement: real renders, not mocks

**Any change to the report pipeline must be covered by at least one test that renders the real content builders through the real pdfmake, for every supported locale.** `loader.test.ts` deliberately does not mock either package and is the template to copy.

This is not a stylistic preference — it is the direct lesson of the PR #1887 review (see below). That PR shipped through three review rounds with 355+ green client tests while carrying five code defects (B1-B5, four of them empirically confirmable by probing the real libraries), **all invisible to the suite because the pipeline was mocked at every layer** (`loader`, `shared`, `coverLetterPdf`, `overviewPdf`, `paperlessApi` in `merge.test.ts`; `generateReportPdf` wholesale in `ReportWizardPage.test.tsx`). Nothing ever laid out the real document tree with the real library.

Minimum bar for a generated-document pipeline:

1. **Real-layout width bound, per locale.** Assert `table._minWidth <= 515.28` for both `en` and `de`.
2. **Unique-value mocks for anything whose return feeds `setState`.** A mock returning a constant can terminate a loop that never terminates in production.
3. **Idle-stability assertion.** Settle, then assert the generation call count has not grown.
4. **Export sinks disabled on preview error.** For any preview+export pair, assert the export path is unavailable when the preview is in an error state.

### Lessons from PR #1887 (why the requirements above are mandatory)

Each of these was found by probing the real libraries, and each maps to one of the rules above:

- **B1 — unbounded regeneration loop.** `regeneratePdf`'s `useCallback` deps included `previewUrl`, and the callback itself set `previewUrl` from `URL.createObjectURL` — which returns a **unique** string per call. The debounce effect depended on the callback, closing a self-retriggering cycle: 6 full report generations in 2.5s idle, growing without bound, each one re-fetching every linked Paperless document over HTTP. The suite was green solely because the test mocked `createPreviewUrl` with a **constant** return: React bails out of re-render on `Object.is`-equal state, so the cycle terminated at 2 calls in the test and never in the browser. **Generalizable rule:** when a mocked function's return value flows into `setState` and that state sits in a `useCallback` dep array that an effect depends on, the mock must return unique values and the test must assert idle stability.
- **B2 — German overview table overflowed A4 and clipped its last column.** `widths: ['auto', …]` imposes no total constraint. Measured on the real layout: `en` `_minWidth` 504.4pt (2% headroom against 515.28pt), **`de` 553.7pt — overflows by 38pt**, leaving ~4pt for the final column. The driver was header labels (`Zugeordneter Betrag` vs `Allocated Amount`), not data. **Generalizable rule:** layout bugs in generated documents are locale-dependent and German is consistently the worst case; assert real-layout widths for every locale. Note that long _multi-word_ values do not widen an `auto` column (pdfmake's `_minWidth` is the widest single word, so it wraps) — headers are the risk.
- **B3 — amounts and dates ignored locale and `CURRENCY`.** Two causes: (a) `t(bodyKey, { total: report.totalAmount })` — the i18n config sets only `escapeValue: false` with no `format` function, so i18next interpolated a bare `1234.56` as the headline figure of a bank-facing letter; (b) the pure builders called the module-default `formatCurrency`/`formatDate` exports, so a `de` instance with `CURRENCY=CHF` rendered `€1,234.56` / `Jan 10, 2026` in the PDF while the screen beside it showed `CHF 1.234,56` / `10.01.2026`. **Generalizable rule:** pure export/report builders cannot use `useFormatters()`, so resolved formatters must be threaded in as parameters, and interpolated money/date placeholders must be pre-formatted before reaching `t()`.
- **B4 — marker namespace collision.** `*N` was used for two independent counters in one document (appendix numbers and skipped-document footnotes), and the footnotes were orphaned — no row referenced them and the owning invoice id was discarded. **Generalizable rule:** a document has one marker/footnote numbering source, and no note may be orphaned — every note must be resolvable from what the reader actually sees in the table. There are exactly two legitimate note shapes and they must not share a numbering scheme: (a) a **numbered, row-owned note** (`*N`), which the owning row must reference by that number — this is what B4 broke; and (b) a **document-level legend entry** keyed by a repeated inline label that any number of rows may carry, where the reader resolves the label rather than a number. Shape (b) is what the split / deposit-reduced annotations became after #1965 — see the legend addendum below. Note that "one entry per owning row" is a property of shape (a) only; do not generalize it to the legend.
- **B5 — stale export after failed regeneration.** The catch path nulled `previewUrl` but kept `previewBlob`, and the export buttons were gated only on `isRegenerating`. So "uncheck Attach documents → generation fails → download" yielded a PDF that still had the documents attached — breaking the exact invariant the feature exists to guarantee. **Generalizable rule:** the preview-equals-export invariant must hold on the error path too.
- **M4 — the root cause.** No test rendered the real builders through the real library; `loader.test.ts` rendered only `{ text: 'hello' }`. That single gap is why B2 and B3 survived three review rounds. One integration test piping `buildCoverLetterContent` + `buildOverviewContent` into a real `pdfMake.createPdf(...).getBlob()` for both locales closes the whole class.

## Addendum: report language is decoupled from the UI locale (story #1899)

The report's language is chosen per-run in the wizard's Settings step and is **independent of the app's ambient locale**. Exactly two locale-bound artifacts are built in `ReportWizardPage.tsx` and threaded into the pipeline; nothing inside `reportPdf/` is locale-aware on its own:

- `reportT = i18n.getFixedT(reportLanguage, 'budget')` — synchronous because `client/src/i18n/index.ts` statically imports both the `en` and `de` bundles into one `resources` object. **Never call `i18n.changeLanguage()` to switch report language** — that mutates the app UI.
- `reportFormatters = createFormatters(localeTag, currency)` (`client/src/lib/formatters.ts`). `useFormatters()` is a thin wrapper over the same factory, so screen and report formatting cannot diverge in implementation, only in bound locale.

Two properties of `reportPdf/` make this work and **must be preserved**: no module under it uses ambient `i18n`, raw `Intl.`, or `toLocale*`; and every translation key it passes to `t` is bare (`sourceReports.*` in the `budget` namespace), never namespace-prefixed. A single `t('common:…')` call or raw `Intl` use inside `reportPdf/` silently leaks the UI locale into the exported PDF.

**Discriminator for new strings — the export test:** does this exact string appear in the exported PDF? If yes it follows the **report** language wherever it captions that data (including responsive/mobile variants of the same caption — otherwise the language flips at a breakpoint). Screen-reader affordance sentences (`ariaLabel`, `resetAriaLabel`) are wholly **UI** language. Never splice a report-language noun into a UI-language sentence.

## Addendum: content layers — baseline → AI → user overrides (stories #1900, #1901)

An editable content model sits between the API response and the pdfmake builders. The layer order is load-bearing:

```
SourceReportResponse
  --buildReportContent(report, includedIds, useCase, reportT, reportFormatters, opts)-->  ReportContent   (layer 1: baseline)
  --applyAiContent(content, aiContent | null)-->                                          ReportContent   (layer 2: AI, optional)
  --applyOverrides(content, overrides)-->                                                 ReportContent   (layer 3: user edits)
  --generateReportPdf(...)-->                                                             Blob
```

- **`buildReportContent` owns all text derivation**, including `includedTotal` and per-status subtotals. `merge.ts` / `overviewPdf.ts` / `coverLetterPdf.ts` are pure layout with zero derivation.
- **`applyAiContent` folds AI output into the baseline, not into the overrides map.** This is deliberate: overrides carry "the user edited this" semantics (the edited-dot indicator, per-field reset, and the discard-confirm guard). AI text placed in `overrides` would mark every generated field as user-edited, offer a reset that reverts to non-AI text, and be silently wiped by the step 1–4 change guard. Empty strings from the generator fall back to the baseline value rather than blanking a field.
- **`applyOverrides` is pure**, ignores unknown keys, and recomputes `coverLetter.signature` from `sender` (the one derived-field invariant). Override keys: `coverLetter.{sender,recipient,reference,subject,body}` and `row.<invoiceId>.{usageText,attachmentsNote}`.
- **Translated labels live in the model.** `ReportContentLabels` is built once with `reportT` in `buildReportContent` and consumed by both the on-screen editor and `overviewPdf`, so a second consumer cannot drift. When adding a consumer, check which `t` it receives.
- **Two independent references by design:** `coverLetter.reference` (editable) vs `sourceInfo.referenceText` (the overview block's read-only Reference line). Both baseline off `report.source.reference`; editing the letter does not change the table.

**AI generation is server-side and stateless** (`POST /api/source-reports/generate-content`, story #1901). The server re-fetches the report from the database rather than trusting client-supplied invoice data; the client sends only selection (`includedInvoiceIds`, `excludedLineIds`), report `type`, `sourceId`, and `language`. Nothing is persisted — the response exists only to seed layer 2. It reuses the single LLM gateway (`server/src/services/budgetExtraction/`) rather than introducing a second provider path; the system prompt treats all invoice-derived text as untrusted data and forbids acting on instructions embedded in it.

**Monetary-unit invariant across the AI seam.** Report amounts (`allocatedAmount`, `totalAmount`, `allocatedPortion`) are **major currency units rounded to 2 dp**, never minor units/cents. Any value handed to the prompt builder must already be in that convention and must be rendered without a further scale factor. The included total shown in the letter and the total shown in the overview table are the same number, so the server's total must mirror `applyLineExclusions` + `buildReportContent`: round per invoice (`Math.round((allocatedAmount − excludedPortion) * 100) / 100`), then sum, then round the sum once more to shed float-accumulation dust. The per-invoice amounts handed to the generator must be the same exclusion-adjusted figures that the total is built from — sending raw `allocatedAmount` alongside an exclusion-adjusted total gives the model a set of parts that does not add up to the stated whole. **Generalizable rule:** when a monetary value crosses a module boundary, its unit belongs in the type's JSDoc, and a test must assert the rendered string, not just the numeric field.

## Addendum: the legend is document-level and deduplicated (issue #1965)

The overview table carries two structurally different kinds of note, and conflating them is the mistake B4 above records. They are now separated:

| Kind                                     | Marker in the cell                                                                                                 | Cardinality                                          | Built by                            | Rendered by                                                     |
| ---------------------------------------- | ------------------------------------------------------------------------------------------------------------------ | ---------------------------------------------------- | ----------------------------------- | --------------------------------------------------------------- |
| **Skipped-document note**                | `*N`, numbered, referenced by the owner row                                                                        | **one per skipped document** (row-owned)             | `overviewPdf.ts` at generation time | `overviewPdf.ts` (generation-time data, not in `ReportContent`) |
| **Legend entry** (`content.footnotes[]`) | a repeated inline word label in the Allocated Amount cell — `partial`, `less deposit` — **not** a symbol or number | **at most one per flag type for the whole document** | `buildReportContent.ts`             | `overviewPdf.ts` legend block; `ReportContentEditor` on screen  |

**`content.footnotes[]` entries are document-level legend entries, not per-row footnotes.** Each entry is one deduplicated sentence per flag type across all rows in the report. `buildReportContent.ts` accumulates `splitInvoiceIds` / `depositReducedInvoiceIds` as `Set<string>` while building rows, then pushes **at most one** entry per flag — gated on `set.size > 0`, never per row:

```
if (splitInvoiceIds.size > 0)          footnotes.push({ id: 'split',          marker: splitInlineLabel,          text: splitFootnote })
if (depositReducedInvoiceIds.size > 0) footnotes.push({ id: 'depositReduced', marker: depositReducedInlineLabel, text: depositReducedFootnote })
```

So `content.footnotes.length` is bounded by the number of flag types (currently **2**: `split`, `depositReduced`), regardless of whether one row or forty carry the flag. Consequences that follow from this and must be preserved:

- **`marker` is a label, not an identifier.** It is the same human-readable word (`partial` / `less deposit`, report-language) that the row cell prints inline, and it is what the reader matches on. `id` (`'split'` / `'depositReduced'`) is the stable machine key; nothing keys off the marker string.
- **The row↔legend link is by repetition, not by reference.** Rows carry the boolean flags `isSplit` / `isDepositReduced`; `overviewPdf.ts` appends the corresponding inline label to the Allocated Amount cell. No row stores a footnote id, index, or number, and none should — that would reintroduce a second numbering namespace alongside `*N` (B4).
- **The two note kinds share the legend block but not a numbering scheme.** `overviewPdf.ts` emits the `*N` skip notes first, then the `reportContent.footnotes[]` entries. The `*N` counter must never be extended to cover legend entries.
- **A flag type is added in exactly one place.** New annotation ⇒ a new `Set` + a new `size > 0` push in `buildReportContent.ts`, a new boolean on `ReportContentRow`, and a new inline label in `overviewPdf.ts`. Emitting one legend entry per flagged row instead is the regression to guard against; assert `footnotes.length` (not `>= 1`) on a fixture where several rows share a flag.
- **Legend text is report-language** and comes from `reportT` in `buildReportContent`, like every other string in `ReportContent` — it prints in the exported PDF, so the export test in the report-language addendum applies.

## Consequences

**Easier:**

- The **preview-equals-download invariant is structural**, not enforced by convention: one `Blob` feeds the iframe, the download anchor, and the Paperless upload.
- **No server-side PDF surface at all** — no Chromium, no render library, no artifact cache, no temp-file lifecycle, no TTL/cleanup job, and no PDF CVE-patching burden on the container image.
- **No server CPU or memory cost.** A large merge is a transient in the user's own tab and cannot degrade the API for the other users of the single-process container.
- Option toggles regenerate locally — no round trip per toggle, and no report bytes crossing the wire twice.
- Dependency policy stays clean: pure JS throughout, exact-pinned, no install scripts, no ARM64-emulation hazard.
- A reusable client-side document pipeline now exists (`reportPdf/`) with clear seams, available to future export features.

**More difficult:**

- **~2MB of lazily-loaded JavaScript**, dominated by the base64 Roboto vfs. It is kept out of the initial bundle by a **fragile, easily-broken invariant** (`import type` only outside `loader.ts`) that must be re-verified with the grep guard on every change. A single careless static import regresses initial load for every page in the app.
- **Merge memory is client-side and unbounded by design.** Every appendix document is fetched fully into memory and parsed by pdf-lib. The practical ceiling is the browser tab, with the server's 50MB multipart cap (`server/src/app.ts`) bounding only the _upload_ of the finished report — a merged report larger than that cannot be pushed back into Paperless even though it generated fine. Large-claim reports (dozens of multi-megabyte invoices) are the risk case; document fetching is currently serial, which is slow but keeps peak memory lower than a parallel fetch would.
- **Typography is Roboto-only.** Any other family requires shipping and registering additional font files, adding further weight to the async chunk. Font choice is therefore effectively frozen for generated documents, independent of the app's on-screen type (Style Guide, ux-designer's domain).
- **Generation quality depends on the client.** Old or memory-constrained browsers, and mobile tabs in particular, may struggle with a large merge. There is no server-side fallback path.
- **Two libraries to keep current** rather than one, and their combined 27-package subtree must be re-verified as pure-JS on every upgrade (Dependabot handles the bumps).
- **Testing costs more.** Mocked unit tests are actively misleading for this pipeline; real-render tests for both locales are mandatory, and they are slower than the mocked equivalents. This is a deliberate trade: the four defects in PR #1887 that a real render would have caught were each cheaper to prevent than to find.
- **Locale/config plumbing is manual.** Because the builders are pure, every locale- or config-dependent value must be explicitly threaded in; forgetting to do so fails silently with `en-US` + `EUR` defaults rather than raising.

## Related

- [ADR-004](ADR-004-Bundler-and-Build-Tooling) — Webpack `splitChunks` is what makes the async chunk possible; the no-native-binaries dependency policy originates here.
- [ADR-015](ADR-015-Paperless-ngx-Integration-Architecture) — the document proxy the appendix fetches through, and the archive the finished report is uploaded back into.
- [ADR-021](ADR-021-Internationalization-Architecture) — the i18n configuration whose lack of a `format` function caused finding B3.
- [ADR-013](ADR-013-Gantt-Chart-Rendering-Strategy), [ADR-017](ADR-017-Chart-Library), [ADR-033](ADR-033-Floating-Element-Positioning-Library) — precedent for documenting client rendering/library choices.

## Deviation Log

| Date       | Deviation                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                          | Resolution                                                                                                                                                                                                                                                                                                                                                                                                                                              |
| ---------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 2026-08-03 | Finding B4's generalized rule read "every footnote is referenced from the row that owns it". That was true when the split / deposit-reduced markers were inline symbols (`†`, `‡`) printed in the cell and paired with a note per owning row. Since issue #1965 the markers are repeated inline word labels (`partial`, `less deposit`) and `content.footnotes[]` holds **document-level, deduplicated** legend entries — at most one sentence per flag type for the whole report, gated on `Set.size > 0` in `buildReportContent.ts`. The wiki still described per-row footnotes. | Wiki was outdated; code is correct. B4's rule reworded to distinguish numbered row-owned notes (`*N`) from document-level legend entries, and to state explicitly that "one note per owning row" applies only to the former. Added the "legend is document-level and deduplicated" addendum recording the cardinality bound, the label-not-identifier property, and the row↔legend-by-repetition link. Intro bullet 2 updated to name the legend block. |
