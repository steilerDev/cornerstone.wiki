# ADR-034: Client-Side Report PDF Generation: pdfmake + pdf-lib

## Status

Accepted

## Context

The Bank Report Wizard (mini-epic "Bank Report Wizard", stories #1878/#1879) produces the single most externally-visible artifact Cornerstone generates: a PDF claim package handed to a bank or subsidy authority. It is composed of three parts:

1. A **cover letter** — addressee, claim period, total amount, signature block.
2. An **overview table** — one row per invoice/budget line (vendor, invoice number, date, invoice amount, allocated amount, budget source, appendix marker), plus footnotes for documents that could not be attached.
3. An **appendix** — the original invoice PDFs, fetched from Paperless-ngx and appended page-for-page behind the generated pages.

Part 3 is the constraint that shapes everything else: the deliverable is not a rendered document, it is a **generated document merged with foreign PDFs that already exist in Paperless**. Any solution must both *author* pages and *splice in* pages from arbitrary third-party PDFs.

The wizard is also interactive. Step 4 offers options (attach documents on/off, include zero-allocation lines, grouping) and shows a live preview in an iframe. The product requirement is **"whatever is previewed is what ships"** — the bytes in the preview must be byte-identical to the bytes that are downloaded or uploaded back to Paperless. This rules out any design where preview and export are separate render passes.

Deployment context matters as much as the feature: Cornerstone is a **single Docker container** serving **fewer than 5 users**, with SQLite on a volume and no worker process, no job queue, and no headless-browser runtime (ADR-003, ADR-007). Paperless-ngx is already the system of record for documents (ADR-015), so the app is not itself a document archive — a generated report either goes straight to the user's disk or is uploaded back into Paperless.

### Alternatives Considered

| Option                                              | Where it runs | Can merge foreign PDFs   | Container cost                                        | Native binaries          | Preview fidelity                              |
| --------------------------------------------------- | ------------- | ------------------------ | ----------------------------------------------------- | ------------------------ | --------------------------------------------- |
| **pdfmake + pdf-lib in the browser** (chosen)       | Client        | Yes (pdf-lib `copyPages`) | None                                                  | No (pure JS)             | Exact — preview *is* the artifact              |
| Puppeteer / headless Chromium HTML→PDF              | Server        | No (needs a second tool)  | Very high (~300MB+ Chromium, sandbox/`--no-sandbox`)   | Yes (Chromium binary)    | Approximate (re-render per request)            |
| PDFKit (or pdfmake) on the server                   | Server        | No (needs pdf-lib anyway) | Moderate (CPU/RSS spikes on the only process)         | No                       | Approximate (needs a preview endpoint + cache) |
| Server-side pdfmake **+ pdf-lib**                   | Server        | Yes                       | Moderate; adds a stateful preview/temp-file lifecycle | No                       | Only via a cached-artifact endpoint            |
| jsPDF in the browser                                | Client        | Partial/awkward           | None                                                  | No                       | Exact                                          |

### Evaluation

**Client-side generation (chosen).**

- **It is what makes "preview equals download" true by construction.** The wizard already holds the full report payload (`GET /api/source-reports`) and can fetch each linked document through the existing proxy (`GET /api/paperless/documents/:id/preview`). Generating in the browser produces one `Blob` that is simultaneously the iframe `src` (via `URL.createObjectURL`) and the bytes handed to the download anchor and to the Paperless upload. There is no second render pass to diverge, and no server-side artifact cache, temp directory, or TTL to reason about.
- **Zero added server surface.** No new server dependency, no new runtime in the image, no PDF code path to keep patched, and no CPU/RSS spike on the single process that also serves the API and the SPA. A 40-invoice report merging 40 multi-megabyte PDFs is a meaningful memory transient; on the client it is the user's own tab, and it cannot degrade the API for anyone else.
- **The client is already where the work is.** Every option toggle changes the document; server-side generation would mean a network round trip per toggle plus an artifact lifecycle, for a document only ever consumed by the person who requested it.
- **Fits the scale.** Fewer than 5 users, one container. Server-side PDF rendering is machinery for multi-tenant/scheduled reporting; neither exists here.
- **Paperless is the archive.** The report does not need to be persisted server-side to be durable — the upload sink puts it back into Paperless, which is already the document system of record (ADR-015). This removes the strongest argument for server-side generation (server-owned, retrievable artifacts).

**Puppeteer / headless Chromium (rejected).** Adds a platform-specific Chromium binary — a direct violation of the dependency policy's no-native-binaries rule for build/render tooling (CLAUDE.md, ADR-004), and a known hazard in the ARM64-emulated dev environment. It would multiply the image size several-fold, add a sandbox/`--no-sandbox` security decision to the container, and become a recurring CVE-patching surface. It still cannot append foreign PDF pages, so pdf-lib (or similar) would be needed anyway. Rejected outright.

**PDFKit / pdfmake on the server (rejected).** Pure JS and dependency-policy-clean, but it buys nothing the client does not already provide while costing: (a) a new preview endpoint with an artifact cache or temp-file lifecycle, (b) a per-toggle round trip that ships every generated PDF over the wire twice (preview, then export), (c) render CPU and peak RSS on the single process, and (d) the loss of the byte-identity guarantee unless the preview artifact is itself retained and re-served. Since a server-side design would *still* need pdf-lib for the appendix, the only difference from the chosen design is where the bytes are built — and the server is the worse place at this scale.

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
| `loader.ts`         | Lazy `import()` of both packages, promise-cached; owns vfs/font wiring     |
| `shared.ts`         | Page header/footer builders, table layout constants, PDF-local formatters  |
| `coverLetterPdf.ts` | Pure function: report -> cover-letter `Content[]`                          |
| `overviewPdf.ts`    | Pure function: report -> overview-table `Content[]`                        |
| `merge.ts`          | Orchestration: fetch documents, build, pdfmake render, pdf-lib merge       |
| `sinks.ts`          | Output: browser download / preview blob URL / upload to Paperless          |
| `types.ts`          | `ReportPdfOptions`, `GeneratedReport`, `SkippedDocument`                   |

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
- **B2 — German overview table overflowed A4 and clipped its last column.** `widths: ['auto', …]` imposes no total constraint. Measured on the real layout: `en` `_minWidth` 504.4pt (2% headroom against 515.28pt), **`de` 553.7pt — overflows by 38pt**, leaving ~4pt for the final column. The driver was header labels (`Zugeordneter Betrag` vs `Allocated Amount`), not data. **Generalizable rule:** layout bugs in generated documents are locale-dependent and German is consistently the worst case; assert real-layout widths for every locale. Note that long *multi-word* values do not widen an `auto` column (pdfmake's `_minWidth` is the widest single word, so it wraps) — headers are the risk.
- **B3 — amounts and dates ignored locale and `CURRENCY`.** Two causes: (a) `t(bodyKey, { total: report.totalAmount })` — the i18n config sets only `escapeValue: false` with no `format` function, so i18next interpolated a bare `1234.56` as the headline figure of a bank-facing letter; (b) the pure builders called the module-default `formatCurrency`/`formatDate` exports, so a `de` instance with `CURRENCY=CHF` rendered `€1,234.56` / `Jan 10, 2026` in the PDF while the screen beside it showed `CHF 1.234,56` / `10.01.2026`. **Generalizable rule:** pure export/report builders cannot use `useFormatters()`, so resolved formatters must be threaded in as parameters, and interpolated money/date placeholders must be pre-formatted before reaching `t()`.
- **B4 — marker namespace collision.** `*N` was used for two independent counters in one document (appendix numbers and skipped-document footnotes), and the footnotes were orphaned — no row referenced them and the owning invoice id was discarded. **Generalizable rule:** a document has one marker/footnote numbering source, and every footnote is referenced from the row that owns it.
- **B5 — stale export after failed regeneration.** The catch path nulled `previewUrl` but kept `previewBlob`, and the export buttons were gated only on `isRegenerating`. So "uncheck Attach documents → generation fails → download" yielded a PDF that still had the documents attached — breaking the exact invariant the feature exists to guarantee. **Generalizable rule:** the preview-equals-export invariant must hold on the error path too.
- **M4 — the root cause.** No test rendered the real builders through the real library; `loader.test.ts` rendered only `{ text: 'hello' }`. That single gap is why B2 and B3 survived three review rounds. One integration test piping `buildCoverLetterContent` + `buildOverviewContent` into a real `pdfMake.createPdf(...).getBlob()` for both locales closes the whole class.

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
- **Merge memory is client-side and unbounded by design.** Every appendix document is fetched fully into memory and parsed by pdf-lib. The practical ceiling is the browser tab, with the server's 50MB multipart cap (`server/src/app.ts`) bounding only the *upload* of the finished report — a merged report larger than that cannot be pushed back into Paperless even though it generated fine. Large-claim reports (dozens of multi-megabyte invoices) are the risk case; document fetching is currently serial, which is slow but keeps peak memory lower than a parallel fetch would.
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
