# Route Map

**EPIC-21 (UX restructure, [#2190](https://github.com/steilerDev/cornerstone/issues/2190)) — implemented in #2201; every target page is served since #2252.** This page lists every
URL the app serves and where it lands after the restructure. It implements the route policy of
[ADR-038](ADR-038-Information-Architecture-v2) §3: **today's URLs are kept**, every old URL lands in
**one hop**, and URLs written outside the app (vCards, calendar feeds) are **permanent**.

Source: the runtime route map `shared/src/routes/routeMap.ts` (exported from `@cornerstone/shared`), which
the client router, the generated redirects, the server's vCard/iCal/OIDC writers and the E2E page objects
all use. The notes on this page come from the curated record `plan/restructure/routemap.json` (one entry
per row below). `npm run plan:check` fails on every pull request when the two files disagree on any
routing field, when `client/src/App.tsx` serves a route the map lacks, or when a `done`/`interim` entry is
not served as the map says. A route change edits `routeMap.ts`, `routemap.json` and this page in the same
pull request.

The tables below show each entry's **final** target. [Rollout stage](#rollout-stage) lists the entries
that are not served by the router (10 page-served query maps, served by their pages). No entry is
planned.

## How to read the tables

| Column        | Meaning                                                                                                                    |
| ------------- | -------------------------------------------------------------------------------------------------------------------------- |
| Current URL   | A path (or path + query, or a condition) that can be requested today                                                       |
| After         | What it serves after the restructure: the same path (a page), or the single-hop redirect target                            |
| Change        | `kept` · `new` · `moved` · `merged` · `retired` · `redirect` (unchanged legacy redirect) · `retargeted` · `repair` (fixes a URL the app emits today that 404s) · `query-map` · `conditional` · `redirect-becomes-page` |
| Section       | The sidebar section that owns the page (its entry is highlighted, its breadcrumb is built from it)                        |
| Guard         | `public` (no session) · `member` (any signed-in user) · `admin` (route-guarded; members get "No access")                   |
| Gate          | `none` · `paperless` · `paperless+ai` — the integration that must be configured                                            |
| Permanent     | **yes** = written outside the app; never removed, exempt from any future URL normalisation                                |
| Query carried | Query parameters the page reads or the redirect carries over                                                               |

Redirects are client-side, use `replace`, carry the query string, and never chain (ADR-038 §3.3, §3.5).

## Summary

| Measure                                  | Count |
| ---------------------------------------- | ----- |
| Entries                                  | 91    |
| Pages after the change                   | 44 (31 kept or moved incl. `/` and `*`, 13 new) |
| Path redirects                           | 31    |
| Query maps                               | 11 (1 live, 10 page-served) |
| Conditional redirects                    | 5 (5 live) |
| Permanent URLs                           | 5 (`/project/work-items/:id`, `/project/household-items/:id`, `/project/milestones/:id`, `/budget/vendors/:id`, `/companies/:id`) |

## Rollout stage

Every entry of the route map carries a `stage` next to its final target. The EPIC-21 stories built all
target pages; the stage mechanism stays as the convention for every future route change: an entry whose
target page is still missing is `planned` (or `interim`), and the story that builds it flips the stage to
`done` and deletes `interim` in the same pull request.

Counted with `for s in done interim planned; do grep -c "stage: '$s'" shared/src/routes/routeMap.ts; done`
(2026-12-20, #2422):

| Stage     | Count | Meaning                                                                                                  |
| --------- | ----- | -------------------------------------------------------------------------------------------------------- |
| `done`    | 81    | Served exactly as the tables below say                                                                   |
| `interim` | 10    | Served, not by the router: all 10 are page-served query maps (`interim: 'page'`), which is their final form |
| `planned` | 0     | None                                                                                                     |

**Page-served query maps are final, not pending work.** A query map whose base path is a **page** is
served by that page itself (`stage: 'interim'`, `interim: 'page'`): the router cannot apply it, because
`RouteRedirect` handles only redirect bases, and a `done` query map on a page base fails `plan:check`
(rule 4). The page reads the old query once and replaces the URL with the final form. See
[Page-served query maps](#page-served-query-maps). Code can link only to served route ids (`routeUrl()`
rejects planned ones at compile time and run time).

**The auto-itemize conditional redirect (#2262).** The Split with AI route sits inside a `RouteGate`
layout route (`client/src/App.tsx`, `liveConditionalRules('invoiceAutoItemize')`). When Paperless or AI
is not configured, the gate replace-redirects to the invoice's `?tab=cost`; the incoming query and hash
are carried (`resolveRedirect`, `carries: ['*']`). While the Paperless status and config lookups load,
the gate renders nothing. If a lookup fails, it fails open and renders the page.

### Interim targets

No path entry is interim any more: all 10 `interim` entries are page-served query maps
(`interim: 'page'`, see [Page-served query maps](#page-served-query-maps)).

`/project/household-items/:id/edit` and `/household-items/:id/edit` are `done` since P5.5
([#2249](https://github.com/steilerDev/cornerstone/issues/2249)): both redirect in one hop to
`/project/household-items/:id?edit=overview` (`LIVE_REDIRECT_ROUTES`). The Purchase page reads `edit` once,
removes it in one replace navigation that keeps `location.state`, and opens the Details card in edit mode.
`HouseholdItemEditPage` is deleted.

`/`, `/project/overview` and `/project` are `done` since P3.3 ([#2230](https://github.com/steilerDev/cornerstone/issues/2230)):
`/` renders Home (`routePattern('home')`), and `/project/overview` (route id `dashboard`) and `/project`
redirect to `/` in one hop (`LIVE_REDIRECT_ROUTES`, query and hash carried). The dashboard page is deleted.

The six Companies entries (`/companies`, `/companies/:id`, `/settings/vendors`, `/settings/vendors/:id`,
`/budget/vendors`, `/budget/vendors/:id`) are `done` since P1.7 ([#2213](https://github.com/steilerDev/cornerstone/issues/2213)):
the two Companies pages are served at their final URLs and the four old URLs redirect to them in one hop
(`LIVE_REDIRECT_ROUTES`). The Company page is on the detail template since P4.12 ([#2244](https://github.com/steilerDev/cornerstone/issues/2244)).

`/budget/categories` is `done` since P1.9 ([#2215](https://github.com/steilerDev/cornerstone/issues/2215)): it
redirects in one hop to `/settings/manage#cost-categories` (`interim` removed).

`/settings/integrations` (`settingsIntegrations`) is `done` since P1.10
([#2217](https://github.com/steilerDev/cornerstone/issues/2217)): the page is served inside the admin
`RoleGuard` next to Backups, and NavConfig's existing Settings view shows it once served.

`/areas` (`areas`) and the `/tags` redirect are `done` since P1.11
([#2218](https://github.com/steilerDev/cornerstone/issues/2218)): the Areas index is served at its final URL
and `/tags` redirects to it in one hop (`interim` removed). `/settings/manage?tab=areas` stays
`interim: 'page'` (rule 4: Project setup is a page), and Project setup now always answers it with a
`replace` navigation to `routeUrl('areas')`. The Area page (`area`, `/areas/:id`) is `done` since P5.7
([#2251](https://github.com/steilerDev/cornerstone/issues/2251)).

`/history` (`history`) is `done` since P2.5 ([#2224](https://github.com/steilerDev/cornerstone/issues/2224)):
the History page is served at its final URL, and NavConfig's existing History entry (secondary group)
shows it once served. The two `/diary?filterMode=…` query maps are page-served (`interim: 'page'`, see
[Page-served query maps](#page-served-query-maps)).

`/settings` is `done` since P0.12 ([#2205](https://github.com/steilerDev/cornerstone/issues/2205)): it lands on Project setup
(`/settings/manage`), the page the sidebar's Settings opens.

The sidebar's interim layer for Financing is gone: P4.10 ([#2242](https://github.com/steilerDev/cornerstone/issues/2242)) serves `financing` and removes the **Funding sources**, **Grants** and **Bank report** views (`/budget/sources`, `/budget/subsidies`, `/budget/reports`, each `interimUntil: 'financing'`) from NavConfig ([Architecture › Sidebar](Architecture#sidebar-from-navconfig-epic-21-adr-038-1)).

### Newly served in #2201 (history)

This table records the state #2201 shipped; every later change is in the Deviation Log.


| URL | Served as | Note |
| --- | --- | --- |
| `/companies` | interim redirect → `/settings/vendors` | Lets code and vCards use the final Companies URLs now |
| `/companies/:id` | interim redirect → `/settings/vendors/:id` | Written into every vCard from #2201 (permanent) |
| `/schedule/milestones` | redirect → `/project/milestones` | Repair (`done`) |
| `/schedule/milestones/:id` | redirect → `/project/milestones/:id` | Repair (`done`): the URL Home milestone links emitted, a 404 before (D-01) |

Also changed: `/` now lands on `/project/overview` in one hop (it took two: `/` → `/project` →
`/project/overview`); redirects now carry the query string and the hash; and the Paperless-off
conditional on `/budget/invoices/new/paperless` is live (client `RouteGate`). The member guard on
`/settings/users` and `/settings/backups` (#2200) is checked against the map's `guard`. The other three
conditional redirects stayed planned at #2201; all are served now (AI off #2241, Documents #2252,
auto-itemize #2262).

## Section ownership of the existing prefixes

| Prefix                               | Section  | Note                                                                       |
| ------------------------------------ | -------- | -------------------------------------------------------------------------- |
| `/`                                  | Home     | renders Home (since #2230)                                                 |
| `/project/work-items`, `/project/milestones`, `/schedule/*` | Tasks | Tasks list; Schedule, Calendar and Milestones are views under Tasks |
| `/project/household-items`           | Purchases |                                                                           |
| `/diary`                             | Site diary | people's entries only; system events move to `/history`                 |
| `/photos`                            | Photos   |                                                                            |
| `/budget/*`                          | Money    | overview, Invoices (offers inside), Financing, bank report                 |
| `/companies`                         | Companies | new prefix; was `/settings/vendors`                                       |
| `/areas`, `/history`, `/documents`   | secondary group | new prefixes                                                        |
| `/settings/*`                        | Settings | Project setup, Account, Users, Backups, Integrations                       |
| `/setup`, `/login`, `/connect`       | —        | outside the shell (`/connect` is inside `AuthGuard`)                       |

### Pages kept or moved

31 entries.

| Current URL | After | Change | Section | Guard | Gate | Permanent | Query carried | Note |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `/setup` | `/setup` | kept | Auth | public | none | — | — | Unchanged (works today). After setup, Home shows the first-run checklist. |
| `/login` | `/login` | kept | Auth | public | none | — | `next`, `error` | Unchanged look; keeps ?next= for local and SSO sign-in (the SSO button passes it as ?redirect=, which server/src/routes/oidc.ts already validates; fixes D-13). ?error=<code> from the OIDC callback stays. |
| `/project/work-items` | `/project/work-items` | kept | Tasks | member | none | — | `q`, `status`, `group`, `sortBy`, `sortOrder`, `areaId`, `assignedUserId`, `assignedVendorId`, `milestoneId`, `startDate`, `endDate`, `budgetLines` | Tasks › Tasks list (h1 'Tasks'). Sidebar 'Tasks' always opens this page. Default grouping by time window. #2245: built on the ObjectList template; page/pageSize retired (ignored and dropped from the URL); group absent = time (Late / This week / Next 2 weeks / Later / Done, server-grouped), also area/company/status; filter params keep their serialisations (startDate/endDate from:…,to:…, budgetLines min:…,max:…). |
| `/project/work-items/new` | `/project/work-items/new` | kept | Tasks | member | none | — | `areaId` | Opens the New task dialog (ObjectForm) over the Tasks list; Cancel returns to the origin. URL and create E2E entry points stay. #2212: opens the ObjectForm dialog over the page you came from (history-state background), or over the Tasks list on a deep link; ?areaId= pre-fills the area. |
| `/project/work-items/:id` | `/project/work-items/:id` | kept | Tasks | member | none | **yes** | `tab`, `depError`, `costLineFailed`, `edit` | Task page. ?tab=overview\|timing\|cost\|diary\|history (replace). ?depError= opens the Timing tab. Stored in iCal events (calendarIcal.ts), so permanent. #2254: ?costLineFailed=1 (task) / ?depError=<titles> (purchase) are read once by the page after a New task / New purchase dialog save whose follow-up request failed; the page shows the banner and removes the param with a replace. |
| `/project/household-items` | `/project/household-items` | kept | Purchases | member | none | — | `q`, `status`, `group`, `sortBy`, `sortOrder`, `category`, `areaId`, `vendorId`, `targetDelivery`, `actualDelivery`, `plannedCost`, `actualCost`, `grants`, `afterGrants`, `budgetLines` | Purchases list (h1 'Purchases'). #2246: built on the ObjectList template; page/pageSize retired (ignored and dropped from the URL); group absent = status (Planned / Ordered / Delivery scheduled / Delivered, server-grouped, Delivered collapsed), also area/company; comma-separated category/areaId use their first id; filter params keep their serialisations (targetDelivery/actualDelivery from:…,to:…, plannedCost/actualCost/grants/afterGrants/budgetLines min:…,max:…). |
| `/project/household-items/new` | `/project/household-items/new` | kept | Purchases | member | none | — | `areaId`, `companyId` | Opens the New purchase dialog over the Purchases list. #2212: opens the ObjectForm dialog over the page you came from, or over the Purchases list on a deep link; ?areaId= and ?companyId= pre-fill the area and the vendor. |
| `/project/household-items/:id` | `/project/household-items/:id` | kept | Purchases | member | none | **yes** | `tab`, `depError`, `edit` | Purchase page; ?tab=overview\|timing\|cost\|diary\|history. Stored in iCal events (delivery dates), so permanent. #2254: ?costLineFailed=1 (task) / ?depError=<titles> (purchase) are read once by the page after a New task / New purchase dialog save whose follow-up request failed; the page shows the banner and removes the param with a replace. |
| `/project/milestones` | `/project/milestones` | kept | Tasks | member | none | — | `q`, `status`, `sortBy`, `sortOrder`, `targetDate`, `waitsFor` | Tasks › Milestones (h1 'Milestones'); target-date filter. #2246: built on the ObjectList template; page/pageSize retired (ignored and dropped from the URL); no Group by; status chips upcoming/reached; filter params targetDate from:…,to:… and waitsFor min:…,max:…. |
| `/project/milestones/new` | `/project/milestones/new` | kept | Tasks | member | none | — | `date` | Opens the New milestone dialog over the Milestones list. #2212: opens the ObjectForm dialog over the page you came from, or over the Milestones list on a deep link; ?date= pre-fills the target date. |
| `/project/milestones/:id` | `/project/milestones/:id` | kept | Tasks | member | none | **yes** | `tab` | Milestone page; ?tab=work\|history. Stored in iCal events, so permanent. |
| `/budget/overview` | `/budget/overview` | kept | Money | member | none | — | `paymentStatus`, `deselectedSources`, `by`, `estimate`, `grants` | Money (h1 'Money'): headline, facts, funding rows, breakdown (#2237). ?paymentStatus=, ?deselectedSources= kept; ?by=area\|type\|category\|source, ?estimate=low\|high, ?grants=1. |
| `/budget/invoices` | `/budget/invoices` | kept | Money | member | none | — | `q`, `status`, `group`, `sortBy`, `sortOrder`, `vendorId`, `date`, `dueDate`, `amount`, `notYetSplit`, `withoutDocument`, `refundsDue`, `due`, `create`, `kind`, `companyId`, `documentId`, `openOnly` | Money › Invoices (h1 'Invoices'): **offers and invoices in one list** (§2.0 #3) on the ObjectList template (#2238): status chips To pay · Offers · Paid · Submitted · All with counts; ?status= keeps the stored values (pending, quotation, paid, claimed) plus the template's all, absent = To pay. Paging retired (page/pageSize no longer carried): load-all up to 100, then batches. Filters panel: ?vendorId= (Company), ?date= / ?dueDate= (Invoice date, Due date ranges), ?amount= (range), Show only ?notYetSplit=1 · ?withoutDocument=1 · ?refundsDue=1 · ?due=1 (written only when on). ?group= Group by, ?sortBy= due_date\|date\|amount\|vendor_name\|invoice_number with ?sortOrder=. ?create=1 opens the New invoice dialog (kind=offer presets Offer; ?companyId= pre-fills the company; ?documentId= picks that Paperless document and pre-fills date, company and title); the page then removes these keys (replace). ?openOnly=true is served by the page: one replace to ?status=pending (the To pay chip); Home's Still to pay tile and Money's Still to pay fact link to routeUrl('invoices'), whose default chip is To pay. |
| `/budget/invoices/new/paperless` | `/budget/invoices/new/paperless` | kept | Money | member | paperless+ai | — | `documentId` | 'New from document' page (Paperless + AI). The document id moves from history state into ?documentId= so a reload works (fixes D-12). Conditional redirects below when an integration is off. |
| `/budget/invoices/:id` | `/budget/invoices/:id` | kept | Money | member | none | — | `tab`, `payment` | One page for offers and invoices; converting an offer keeps id and URL. Breadcrumb Money › Invoices for both kinds. ?tab=cost\|payments\|history. ?payment=<id> scrolls to and highlights a progress payment (#2223). ?payment=<id> without ?tab opens Payments (#2239). |
| `/budget/invoices/:id/auto-itemize/:documentId` | `/budget/invoices/:id/auto-itemize/:documentId` | kept | Money | member | paperless+ai | — | — | 'Split with AI' page (Paperless + AI only); URL kept, h1 renamed. Conditional redirect below when an integration is off. |
| `/budget/reports` | `/budget/reports` | kept | Money | member | none | — | `sourceId`, `type` | Bank report, child of Financing (breadcrumb Money › Financing). ?sourceId= kept; new ?type= preset. #2243: every in-app entry sends type (claim, or budget-overview from Money); with a known sourceId the wizard opens on step 3, with an unknown one on step 2 with an error, with type alone on step 3 when exactly one open loan or credit line exists. |
| `/schedule/gantt` | `/schedule/gantt` | kept | Tasks | member | none | — | `filter`, `zoom`, `group`, `show`, `areaId` | Tasks › Schedule (h1 'Schedule'); a view under Tasks in the sidebar (no sidebar entry of its own, no tab row). #2247: zoom/show/group/areaId in the URL and remembered per user (schedule.view); legacy filter converted to show. |
| `/schedule/calendar` | `/schedule/calendar` | kept | Tasks | member | none | — | `calendarMode`, `show`, `filter` | Tasks › Calendar (h1 'Calendar'). ?calendarMode= kept. #2247: Show menu (Tasks, Milestones, Purchases) in ?show=, shared with the Schedule; legacy filter converted to show. |
| `/diary` | `/diary` | kept | Site diary | member | none | — | `q`, `types`, `dateFrom`, `dateTo`, `areaId`, `companyId`, `status` | Site diary list (h1 'Site diary'): people's saved entries grouped by week (Monday to Sunday), photo-first rows; 'Unfinished' row for drafts (?status=draft lists drafts only); Filters (type, area from photo tags, company, dates) in a sheet / anchored panel (#2225). ?filterMode is mapped below; manual is the only mode. |
| `/diary/new` | `/diary/new` | kept | Site diary | member | none | — | `areaId`, `companyId`, `date`, `start` | Capture screen: no type-picker page; type selector inside; always a new entry (offers 'Add to that entry instead' when the same date and title exist); no draft until the first photo or character. Entry points: phone ＋, 'Log today', New menu, the task page's 'Log for this task' (?areaId=&companyId=; companyId pre-selects the company on a daily log only and is dropped when unknown, #2248). ?start=photo\|note\|delivery (from the New sheet's Log now tiles) sets the type / opens the camera and is removed on arrival (replace). |
| `/diary/:id` | `/diary/:id` | kept | Site diary | member | none | — | — | Diary entry page (photos first). An automatic entry opened by an old link renders the event layout with breadcrumb History and a link to its object. |
| `/diary/:id/edit` | `/diary/:id/edit` | kept | Site diary | member | none | — | — | The same capture screen in edit mode. |
| `/photos` | `/photos` | kept | Photos | member | none | — | `areaId` | Photos (spots). Photos without an area form a neutral 'No area' group, shown last (§2.0 #24): no Unsorted banner, no Tidy-up row; 'Select photos' in that group sets area and/or orientation in place (bulk, Undo); Edit tags in the viewer; area row headers open the Area page (#2251). `?areaId=` shows the area and its sub-areas only, as a removable area chip (#2251). |
| `/photos/spot/:areaKey/:orientationKey` | `/photos/spot/:areaKey/:orientationKey` | kept | Photos | member | none | — | `photo` | Spot viewer (visible title; 'n of N', newest = 1; Annotate; full screen without the shell bars below 768px). `?photo=` kept. `none/none` is the 'No area' group (every photo without an area, D-31, #2226), not a spot; `none/<orientation>` lists the no-area photos of that orientation. |
| `/settings/profile` | `/settings/profile` | kept | Settings | member | none | — | — | Settings › Account (h1 'Account'); a view under Settings while inside Settings, and the avatar menu's Account. |
| `/settings/manage` | `/settings/manage` | kept | Settings | member | none | — | `tab` | Settings › Project setup (one page with sections, opens on House). `?tab=` values are mapped below. |
| `/settings/users` | `/settings/users` | kept | Settings | admin | none | — | — | Settings › Users (admin; members get the "No access" page in place, D-23, #2200). |
| `/settings/backups` | `/settings/backups` | kept | Settings | admin | none | — | — | Settings › Backups (admin; members get the "No access" page in place, D-23, #2200). |
| `*` | `*` | kept | System | member | none | — | — | 404 'Page not found' with 'Go to Home'; no sidebar item highlighted. |
| `/` | `/` | redirect-becomes-page | Home | member | none | — | — | Was an index redirect to /project -> /project/overview; now renders Home directly (no hop). Served (#2230). |

### New pages

13 entries.

| Current URL | After | Change | Section | Guard | Gate | Permanent | Query carried | Note |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `/budget/financing` | `/budget/financing` | new | Money | member | none | — | `create`, `kind` | NEW Money › Financing (h1 'Financing'): funding sources and grants; Add funding source, Add grant (§2.0 #11); Prepare bank report. Live since #2242. |
| `/budget/financing/sources/:id` | `/budget/financing/sources/:id` | new | Money | member | none | — | `tab` | NEW Funding source page (summary, Overview, Cost with Move, History incl. bank report events; Documents panel when Paperless is on). Live since #2242. |
| `/budget/financing/grants/:id` | `/budget/financing/grants/:id` | new | Money | member | none | — | `tab` | NEW Grant page: rate, eligible-costs cap, expected grant, eligible tasks and purchases (linking from the grant side), History. Live since #2242. |
| `/budget/invoices/:id/convert` | `/budget/invoices/:id/convert` | new | Money | member | none | — | — | NEW Convert offer to final invoice page (replaces the 108-field modal; dense cost-line table grouped by task). Served since #2240. |
| `/companies` | `/companies` | new | Companies | member | none | — | `q`, `sortBy`, `sortOrder`, `create`, `trades` | Companies list (moved from /settings/vendors), always grouped by trade (A–Z, No trade last). Built on the ObjectList template (#2246); page/pageSize are dropped from the URL, and since #2393 so are tradeId and group (no trade chips, no Group by). ?trades=1 opens the Trades sheet (Back closes it). ?create=1 is replaced by the New company dialog (/companies/new). #2213. |
| `/companies/new` | `/companies/new` | new | Companies | member | none | — | — | Opens the New company dialog (ObjectForm) over the page you came from, or over the Companies list on a deep link. #2213. |
| `/companies/:id` | `/companies/:id` | new | Companies | member | none | **yes** | `tab` | Company page (#2244): Overview, Work, Payments, Site diary, History; ?tab= carried. Permanent (vCard URL). |
| `/areas` | `/areas` | new | Areas | member | none | — | — | NEW Areas index (tree with counts; the one home for managing areas); sidebar secondary group. |
| `/areas/:id` | `/areas/:id` | new | Areas | member | none | — | — | NEW Area page (sections Now & next here, Latest from the site, Companies here, Rooms, Cost; each links into its filtered home list). Served by #2251; the interim consumers (command-search area results, diary entry page area chips, AreaLink, the Task and Purchase strip Where facts) link here. |
| `/history` | `/history` | new | History | member | none | — | `q`, `type`, `object`, `dateFrom`, `dateTo`, `include` | History page (#2224): all system events newest first, grouped by day, bank-report submissions as one row; filters type, object, date, search; 'Include site diary entries'; sidebar secondary group. |
| `/documents` | `/documents` | new | Documents | member | paperless | — | `q`, `type`, `linked`, `sortBy`, `sortOrder`, `doc` | Documents page (#2252): the Paperless library on the ObjectList template (search, Type and Linked filters, sort; no primary); linked=yes is Already linked, linked=no is Not yet linked, absent is All; since #2393 tags and unlinked are dropped from the URL; ?doc=<id> opens the details side panel (metadata, content preview, Open in Paperless, 'Linked to' with Unlink/Undo and 'Link to…' for tasks and purchases). Only when Paperless is configured, else the conditional redirect below. Reached from the sidebar secondary group, the More sheet, the Documents panel's 'Browse all' and command-search document results. |
| `/settings/integrations` | `/settings/integrations` | new | Settings | admin | none | — | — | NEW Settings › Integrations (admin, read-only status of Paperless, AI, SSO, DAV, backups, currency/VAT, events, photo storage, proxy). The only place environment-variable names appear. |
| `/connect` | `/connect` | new | Auth | member | none | — | `request`, `error` | Consent page of the OAuth server (ADR-043 §5, §7; #2422). Behind AuthGuard, outside the app shell, no NavConfig entry. /oauth/authorize sends the browser here with ?request=<id>, or ?error=invalid_client\|invalid_redirect_uri (shown without any redirect). |

### Path redirects

31 entries.

| Current URL | After | Change | Section | Guard | Gate | Permanent | Query carried | Note |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `/project/overview` | `/` | moved | Home | member | none | — | all query parameters | Home moves to the root; one hop. Served (#2230): redirects to /. |
| `/project/household-items/:id/edit` | `/project/household-items/:id?edit=overview` | retired | Purchases | member | none | — | all query parameters | Separate edit page retired; opens the page with the Overview section in edit mode (one hop). Served (#2249): a live redirect; the Purchase page reads ?edit once, removes it in one replace navigation that keeps location.state, and opens the Details card in edit mode. |
| `/budget/sources` | `/budget/financing#sources` | merged | Money | member | none | — | all query parameters | Merged into Financing; query string carried. Live since #2242. |
| `/budget/subsidies` | `/budget/financing#grants` | merged | Money | member | none | — | all query parameters | Merged into Financing (grants section); query string carried. Live since #2242. |
| `/settings/vendors` | `/companies` | moved | Companies | member | none | — | all query parameters | Companies leave Settings (working data, 93% referenced); query string carried. |
| `/settings/vendors/:id` | `/companies/:id` | moved | Companies | member | none | — | all query parameters | Company page. |
| `/project` | `/` | retargeted | Home | member | none | — | all query parameters | Retargeted: one hop to Home. Served (#2230). |
| `/budget` | `/budget/overview` | redirect | Money | member | none | — | all query parameters | Unchanged target (the Money overview). |
| `/budget/categories` | `/settings/manage#cost-categories` | retargeted | Settings | member | none | — | all query parameters | Retargeted from ?tab=budget-categories to the section anchor. |
| `/schedule` | `/schedule/gantt` | retargeted | Tasks | member | none | — | all query parameters | Query now preserved: /schedule?view=calendar -> /schedule/calendar (fixes D-11's dropped query). |
| `/settings` | `/settings/manage` | retargeted | Settings | member | none | — | all query parameters | Retargeted: the sidebar's Settings opens Project setup; Account is one click away under Settings and in the avatar menu. |
| `/work-items` | `/project/work-items` | redirect | Tasks | member | none | — | all query parameters | Legacy; unchanged target. |
| `/work-items/new` | `/project/work-items/new` | redirect | Tasks | member | none | — | all query parameters | Legacy; unchanged target. |
| `/work-items/:id` | `/project/work-items/:id` | redirect | Tasks | member | none | — | all query parameters | Legacy; unchanged target. |
| `/household-items` | `/project/household-items` | redirect | Purchases | member | none | — | all query parameters | Legacy; unchanged target. |
| `/household-items/new` | `/project/household-items/new` | redirect | Purchases | member | none | — | all query parameters | Legacy; unchanged target. |
| `/household-items/:id` | `/project/household-items/:id` | redirect | Purchases | member | none | — | all query parameters | Legacy; unchanged target. |
| `/household-items/:id/edit` | `/project/household-items/:id?edit=overview` | retargeted | Purchases | member | none | — | all query parameters | Legacy; retargeted to the final page in one hop. Served (#2249): a live redirect to ?edit=overview. |
| `/invoices` | `/budget/invoices` | redirect | Money | member | none | — | all query parameters | Legacy; unchanged target. |
| `/invoices/:id` | `/budget/invoices/:id` | redirect | Money | member | none | — | all query parameters | Legacy; unchanged target. |
| `/timeline` | `/schedule/gantt` | redirect | Tasks | member | none | — | all query parameters | Legacy; unchanged target (Tasks › Schedule). |
| `/manage` | `/settings/manage` | redirect | Settings | member | none | — | all query parameters | Legacy; unchanged target (Project setup; it used to open on Areas, now on House). |
| `/tags` | `/areas` | retargeted | Areas | member | none | — | all query parameters | Legacy; retargeted to the Areas index, the closest match to the old tag list and to the Areas tab it opened (C-13). |
| `/profile` | `/settings/profile` | redirect | Settings | member | none | — | all query parameters | Legacy; unchanged target (Account). |
| `/admin/users` | `/settings/users` | redirect | Settings | admin | none | — | all query parameters | Legacy; unchanged target. |
| `/budget/vendors` | `/companies` | retargeted | Companies | member | none | — | all query parameters | Legacy; retargeted in one hop (was a chain via /settings/vendors). |
| `/budget/vendors/:id` | `/companies/:id` | retargeted | Companies | member | none | **yes** | all query parameters | Legacy; retargeted in one hop. PERMANENT: server/src/services/vendorVcard.ts:84 and :143 write this URL into every vCard served over CardDAV, so it lives in the household's address books. Story 0.10 switches the server to route helpers; this redirect stays forever. |
| `/schedule/milestones` | `/project/milestones` | repair | Tasks | member | none | — | all query parameters | New: makes the URL family emitted by the old Home cards valid. |
| `/schedule/milestones/:id` | `/project/milestones/:id` | repair | Tasks | member | none | — | all query parameters | New: the URL every Home milestone link emits today, a 404 (D-01). |
| `/budget/financing/sources` | `/budget/financing#sources` | repair | Money | member | none | — | all query parameters | New index route so the parent of a funding source page never 404s (C-13). Live since #2242. |
| `/budget/financing/grants` | `/budget/financing#grants` | repair | Money | member | none | — | all query parameters | New index route so the parent of a grant page never 404s (C-13). Live since #2242. |

### Query maps

11 entries: 1 live (`done`, #2202), 10 page-served (`interim`, `interim: 'page'`, #2215, #2224, #2238, #2248).

**Query maps consume the keys they match.** The matched pair is removed from the carried query: the
target of `/schedule?view=calendar` is `/schedule/calendar`, not `/schedule/calendar?view=calendar`.
Every other incoming pair and the hash are still carried, and target-defined keys still win (ADR-038
§3.3). A query map takes precedence over the path redirect of the same path; a request whose query
does not match falls through to that path redirect (`/schedule?view=gantt` → `/schedule/gantt?view=gantt`).

**A live query map must sit on a live redirect route.** Query maps apply only through `RouteRedirect`
(`client/src/navigation/`), which serves the routes in `LIVE_REDIRECT_ROUTES`; a page route never reads
them. `build-routes` rule 4 (`npm run plan:check`) therefore rejects a `done` query map whose base path is
served as a page. `liveQueryMaps()` (`shared/src/routes/redirects.ts`) is the only definition of a live
query map, used by both the router and `resolveLocation`.

| Current URL | After | Change | Section | Guard | Gate | Permanent | Query carried | Note |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `/schedule?view=calendar` | `/schedule/calendar` | query-map | Tasks | member | none | — | all other query parameters | D-11 (#2202): the legacy calendar query lands on the Calendar view in one hop; the matched view key is consumed, every other query pair and the hash are carried. |
| `/diary?filterMode=automatic` | `/history` | query-map | History | member | none | — | `q`, `dateFrom`, `dateTo`, `types->type` | Query map: system events live on the History page; q, dateFrom, dateTo carried; types mapped to the History type filter. Served by the Site diary page (interim: page, #2224): a replace navigation; `types` keeps its first History type. |
| `/diary?filterMode=all` | `/history?include=diary` | query-map | History | member | none | — | `q`, `dateFrom`, `dateTo`, `types->type` | Query map: the old 'All' mode = History with diary entries included; same parameters carried. Served by the Site diary page (interim: page, #2224): a replace navigation; `types` keeps its first History type. |
| `/budget/invoices?openOnly=true` | `/budget/invoices?status=pending` | query-map | Money | member | none | — | all query parameters | Query map: the old open-items view = the To pay status (the default), which also lists offers with a progress payment to pay. Served by the Invoices page (interim: page, #2238): a replace navigation. |
| `/settings/manage?tab=areas` | `/areas` | query-map | Areas | member | none | — | all query parameters | Query map: areas leave Settings for the Areas index. |
| `/settings/manage?tab=household` | `/settings/manage#house` | query-map | Settings | member | none | — | all query parameters | Query map to the section anchor (House = name, address, entry language). |
| `/settings/manage?tab=trades` | `/settings/manage#trades` | query-map | Settings | member | none | — | all query parameters | Query map to the section anchor. |
| `/settings/manage?tab=orientations` | `/settings/manage#orientations` | query-map | Settings | member | none | — | all query parameters | Query map to the section anchor. |
| `/settings/manage?tab=hi-categories` | `/settings/manage#purchase-categories` | query-map | Settings | member | none | — | all query parameters | Query map to the section anchor. |
| `/settings/manage?tab=budget-categories` | `/settings/manage#cost-categories` | query-map | Settings | member | none | — | all query parameters | Query map to the section anchor. |
| `/project/work-items/:id?depError=` | `/project/work-items/:id?tab=timing&depError=` | query-map | Tasks | member | none | — | all query parameters | Query map: the dependency error opens on the Timing tab. Interim form 'page' (#2248): the task page reads ?depError= (and the #reschedule / legacy #constraints hash) once and rewrites the URL in one replace navigation to ?tab=timing, keeping location.state; page-base query maps cannot be live redirects. |

### Conditional redirects

5 entries, all live (`done`). The auto-itemize redirect is live since #2262 (see [Rollout stage](#rollout-stage)).

| Current URL | After | Change | Section | Guard | Gate | Permanent | Query carried | Note |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `/budget/invoices/new/paperless (Paperless off)` | `/budget/invoices?create=1` | conditional | Money | member | paperless | — | all query parameters | When Paperless is not configured: the New invoice dialog opens instead; nobody sees configuration text. |
| `/budget/invoices/new/paperless (AI off)` | `/budget/invoices?create=1` | conditional | Money | member | paperless | — | all query parameters | Live since #2241: the New invoice dialog opens with the document (?documentId carried) picked and its date, company and title pre-filled. |
| `/budget/invoices/:id/auto-itemize/:documentId (Paperless or AI off)` | `/budget/invoices/:id?tab=cost` | conditional | Money | member | paperless+ai | — | all query parameters | When Paperless or AI is not configured: the record's Cost tab opens (grid entry is available there). Live since #2262 (client `RouteGate`). |
| `/documents (Paperless off)` | `/` | conditional | Documents | member | paperless | — | all query parameters | When Paperless is not configured: Home; the Documents nav item is not rendered. |
| `/settings/users, /settings/backups, /settings/integrations (member)` | `* (No access)` | conditional | Settings | admin | none | — | all query parameters | Role guard: members get the "No access" page in place (URL kept, no redirect) with "Back to Home" (D-23; built in #2200 for users/backups). |


### Page-served query maps

Since P1.9 ([#2215](https://github.com/steilerDev/cornerstone/issues/2215)) the six
`/settings/manage?tab=…` entries are `stage: 'interim'` with `interim: 'page'` (`to` and `match` unchanged):
Project setup reads `?tab=`, replaces the URL in history (no new entry) with the section anchor and drops
`tab`; an unknown value only drops `tab`. They stay `interim` while `/settings/manage` is a page, since a
`done` query map needs a redirect base (`plan:check` rule 4).

| Current URL | Final target | Served today by Project setup |
| --- | --- | --- |
| `/settings/manage?tab=household` | `/settings/manage#house` | `#house` |
| `/settings/manage?tab=budget-categories` | `/settings/manage#cost-categories` | `#cost-categories` |
| `/settings/manage?tab=hi-categories` | `/settings/manage#purchase-categories` | `#purchase-categories` |
| `/settings/manage?tab=orientations` | `/settings/manage#orientations` | `#orientations` |
| `/settings/manage?tab=trades` | `/settings/manage#trades` | `#trades` (the pointer row to Companies › Trades) |
| `/settings/manage?tab=areas` | `/areas` | a `replace` navigation to `routeUrl('areas')` (since P1.11, [#2218](https://github.com/steilerDev/cornerstone/issues/2218); before it `#areas`, the interim Areas card) |

Since P2.5 ([#2224](https://github.com/steilerDev/cornerstone/issues/2224)) the two `/diary?filterMode=…`
entries are page-served the same way (`stage: 'interim'`, `interim: 'page'`; `to`, `carries` and `match`
unchanged), because `/diary` is the Site diary page. The Site diary answers them at render time, before
its list mounts (no diary request is made), with a `replace` navigation to History. It carries `q`,
`dateFrom` and `dateTo`, maps `types` to `type` (the first value of `types` that is a
`HISTORY_EVENT_TYPES` member; none → no `type`) and drops every other key. `filterMode=manual`, or any
other value, is ignored: the Site diary opens and the URL is not rewritten.

| Current URL | Final target | Served today by the Site diary |
| --- | --- | --- |
| `/diary?filterMode=automatic` | `/history` | a `replace` navigation to `routeUrl('history', undefined, { q, type, dateFrom, dateTo })` |
| `/diary?filterMode=all` | `/history?include=diary` | the same, plus `include=diary` |

Since P5.4 ([#2248](https://github.com/steilerDev/cornerstone/issues/2248)) the task page's
`/project/work-items/:id?depError=` entry is page-served the same way (`stage: 'interim'`,
`interim: 'page'`; `to`, `carries` and `match` unchanged), because `/project/work-items/:id` is a page.
The task page reads `?depError=` (and the `#reschedule` / legacy `#constraints` hash) **once** into page
state, then rewrites the URL with one `replace` navigation that sets `tab=timing`, drops `depError` and
the hash, and keeps `location.state` (origin). The dependency error shows on the Timing tab.

| Current URL | Final target | Served today by the task page |
| --- | --- | --- |
| `/project/work-items/:id?depError=` | `/project/work-items/:id?tab=timing&depError=` | the Timing tab with the error shown; the URL becomes `?tab=timing` (other params kept) |

Since P4.6 ([#2238](https://github.com/steilerDev/cornerstone/issues/2238)) the Invoices page serves
`/budget/invoices?openOnly=true` the same way (`stage: 'interim'`, `interim: 'page'`; the entry was
already page-served from P3.3, #2230, when `invoices` began to carry `openOnly`). Before the list
mounts, the page rewrites the URL with one `replace` navigation (`legacyInvoicesSearch`,
`client/src/pages/InvoicesPage/invoicesListUrl.ts`): it removes `openOnly`, `page` and `pageSize`, sets
`status=pending` when the value was `true` and `status` is absent, and keeps every other key.

| Current URL | Final target | Served today by the Invoices page |
| --- | --- | --- |
| `/budget/invoices?openOnly=true` | `/budget/invoices?status=pending` | a `replace` navigation to the To pay chip (`status=pending`; an explicit `status` wins) |

## Deviation Log

| Date       | Section | Deviation | Resolution |
| ---------- | ------- | --------- | ---------- |
| 2026-10-08 | New pages, Query maps | The plan's `routemap.json` (91 entries) predates owner decision §2.0 #3 and listed a separate Offers page `/budget/offers` plus the query map `/budget/invoices?status=quotation` → `/budget/offers`. | Applied §2.0 #3: offers live inside the Invoices list (Offers chip = `?status=quotation`, a stored value that needs no map). Both entries dropped. |
| 2026-10-08 | Pages kept, Path redirects | `routemap.json` predates §2.0 #24 and listed the repair `/photos/spot/none/none` → `/photos?view=unsorted` and a `?view=unsorted` state of `/photos` (the Unsorted mode). | Applied §2.0 #24: no Unsorted mode. `/photos/spot/none/none` stays a page (it is matched by the spot-viewer route) and `view` is no longer carried by `/photos`. |
| 2026-10-08 | New pages | `routemap.json` marked `/companies/:id` as not permanent, although plan story 0.10 switches `vendorVcard.ts` to route helpers, after which every vCard carries `/companies/:id`. | Marked permanent (ADR-038 §3.4). `/budget/vendors/:id` stays permanent for vCards written before the switch. |
| 2026-10-08 | Several notes | Notes in `routemap.json` describe tab rows on Tasks, Money and Settings, superseded by §2.0 #1, #2 and #14 (the sidebar is the navigation, views show under their section). | Notes of the affected rows rewritten to the views model. |
| 2026-10-09 | Pages kept or moved | The `*` (404) row listed guard `public`, but in `client/src/App.tsx` the catch-all route sits inside the `AuthGuard` layout route: a signed-out visitor to an unknown URL is sent to `/login` first and sees the 404 only after signing in. | Guard corrected to `member` here and in `plan/restructure/routemap.json` (#2191). |
| 2026-10-10 | Header, Rollout stage | The page said the route map in `shared/src/routes/` would become the source of truth and this page would be regenerated from it, and listed only final targets. | #2201: `routeMap.ts` is the runtime source, `routemap.json` stays the curated notes record (`plan:check` enforces agreement), and this page is maintained from the notes. Added the Rollout stage section (16 interim entries with the story that removes each, the 4 newly served URLs). |
| 2026-10-10 | Query maps, Summary, Rollout stage | #2201 left `/schedule?view=calendar` on the path redirect (`/schedule/gantt?view=calendar`, the Schedule view) and its note promised the Calendar mapping; no query map was live and the page did not say whether a map carries the key it matched. | #2202: added the first live query map `/schedule?view=calendar` → `/schedule/calendar` (`stage: done`), and the rule "query maps consume their matched keys". Counts updated (89 entries, 49 done, 11 query maps). |
| 2026-10-10 | Rollout stage | `/settings` was `interim` (one hop to `/settings/profile`, Account) while the sidebar still had no Settings link to Project setup. | #2205 (P0.12): `stage: done`, `interim` removed; `/settings` lands on `/settings/manage` in one hop. Counts updated (50 done, 15 interim). Interim Money views in NavConfig recorded under Interim targets. |
| 2026-10-11 | Pages kept, New pages | The three `/…/new` dialog routes carried no query and said the dialog opens over the list only; `/budget/invoices` did not carry the New menu's `kind`/`companyId`, and `/companies` did not carry `create`. | #2212 (P1.6): `carries` set to exactly the keys each target reads (task `areaId`; purchase `areaId`, `companyId`; milestone `date`; invoices `+ kind, companyId`; companies `+ create`), in `routeMap.ts` and `routemap.json` alike. Dialogs open over the page you came from (Architecture › Dialog routes). |
| 2026-10-11 | Summary, Rollout stage, New pages | #2213 (P1.7) served the Companies pages. The six Companies entries were `interim`; the list carried `group` for a "group by Trade" that the story dropped (the Trade chips filter instead), lacked `trades` for the Trades sheet, and there was no create URL for the company ObjectForm. | Six entries `done` (`interim` removed), new dialog route `companyNew` (`/companies/new`, parent `companies`); `/companies` carries `create` and `trades`, not `group`. Counts updated (90 entries, 57 done, 9 interim). |
| 2026-10-15 | Rollout stage, Interim targets, Query maps | #2215 (P1.9, decision E3). The page listed the six `/settings/manage?tab=…` query maps as planned and `/budget/categories` as interim. Project setup now serves the six URLs itself, and a `done` query map on a page base fails `plan:check` rule 4. | Six entries `interim` with `interim: 'page'`, `/budget/categories` `done` (`interim` removed) in `shared/src/routes/routeMap.ts` (`routemap.json` has no stage). New subsection Page-served query maps. Counts 58 done, 14 interim, 18 planned (query maps 4 planned). |
| 2026-10-18 | Rollout stage | #2217 (P1.10). `settingsIntegrations` was `planned`. | Stage `done` in `shared/src/routes/routeMap.ts` (no `routemap.json` change: it has no stage). Counts 59 done, 14 interim, 17 planned (8 new pages). |
| 2026-10-19 | Rollout stage, Interim targets, Page-served query maps | #2218 (P1.11). `areas` was `planned` and `/tags` `interim` (one hop to `/settings/manage`); `?tab=areas` was served by the interim Areas card. | `areas` and `/tags` `done` (`/tags` `interim` removed) in `shared/src/routes/routeMap.ts` (`routemap.json` has no stage); `?tab=areas` stays `interim: 'page'` and always navigates to `routeUrl('areas')`. Counts 61 done, 13 interim, 16 planned (7 new pages). |
| 2026-10-19 | New pages (`/diary/new`) | #2222 (P2.3). `diaryEntryNew` gains the carried query key `start` (Log now tiles). | `routeMap.ts` and `routemap.json` carry `start`; row updated. |
| 2026-10-19 | Pages kept (`/budget/invoices/:id`) | #2223: progress-payment events link to the payment record. | `invoice` carries `tab`, `payment` (`routeMap.ts` and `routemap.json` change in the #2223 PR). |
| 2026-10-19 | Summary, Rollout stage, Interim targets, Query maps, Page-served query maps | #2224 (P2.5). `history` was `planned` and both `/diary?filterMode=…` maps `planned`; the Query maps section said they needed `/diary` to become a redirect, or the router to apply query maps on pages. The Summary's query-map count ("1 live, 10 planned") had not followed #2215's six page-served maps. | `history` `done`; the two maps `interim: 'page'`, served by the Site diary with a `replace` navigation (`types` keeps its first History type, other keys dropped, `filterMode=manual` ignored); the redirect-base sentence removed. Counts 62 done, 15 interim, 13 planned; query maps 1 live, 8 page-served, 2 planned. |
| 2026-10-19 | Pages kept (`/diary`) | #2225 (story 2.6). The Site diary list gains Filters (area, company) and the Unfinished row's "Show all" view; the row carried only `q`, `types`, `dateFrom`, `dateTo`. | `diary` carries `areaId`, `companyId` and `status` (`routeMap.ts` and `routemap.json` change in the #2225 PR); note updated to the `routemap.json` text. |
| 2026-10-19 | New pages (`/areas/:id`) | #2225 review: the diary entry page's area chips are a second interim consumer of the planned `area` route (besides command-search area results), and the row did not list them. | Note lists both interim consumers to switch when `/areas/:id` is served. |
| 2026-10-19 | Pages kept (`/photos`, `/photos/spot/:areaKey/:orientationKey`); New pages (`/areas/:id`) | #2226 (story 2.7, D-31). The spot-viewer row called `none/none` the 'No area · No orientation' spot, an ordinary spot series; D-31 and the story's AC make it the 'No area' group (every photo without an area, any orientation). The `/photos` row did not say where bulk tagging lives or where area row headers link, and the `/areas/:id` row did not list `AreaLink` as an interim consumer. | Notes match `routemap.json` (#2226): `none/none` is the 'No area' group, `none/<orientation>` stays valid; bulk Set tags lives in the 'No area' group; `AreaLink` added to the interim consumers. No path, stage or carries change. |
| 2026-10-22 | Rollout stage, Interim targets, Section ownership, Pages kept (`/budget/invoices`) | #2230 (P3.3 Home). `/` was `interim` (redirect to `/project/overview`), `/project/overview` an interim page (the dashboard) and `/project` an interim redirect to it; `/budget/invoices` did not carry `openOnly`, which Home's Still to pay tile needs. | `home`, `dashboard` and `project` are `done` (`interim` removed) in `shared/src/routes/routeMap.ts`: `/` renders Home, `/project/overview` and `/project` redirect to `/` in one hop. The three interim-target rows are removed and a served note added. `invoices.carries` gains `openOnly` in `routeMap.ts` and `routemap.json`; the row notes it is interim until P4.6's query map. Counts 65 done, 12 interim, 13 planned. |
| 2026-10-27 | Rollout stage, New pages | #2240 (P4.8). `invoiceConvert` was `planned`; the counts also lagged the code by one interim/planned entry. | Stage `done` in `shared/src/routes/routeMap.ts` (`routemap.json` has no stage); counts 66/13/11. |
| 2026-10-27 | Rollout stage, Conditional redirects (AI off) | #2241 (P4.9). The `/budget/invoices/new/paperless (AI off)` redirect was `planned` and its `to` ended in `&documentId=`, which `resolveRedirect` would turn into an empty `documentId`, wiping the incoming id. | Stage `done` and `to` `/budget/invoices?create=1` in `shared/src/routes/routeMap.ts` (`carries: ['*']` keeps `?documentId=`); `routemap.json` has only `to` and the note changed. Counts 67 done, 13 interim, 10 planned. The planned breakdown summed to 11; recounted from `routeMap.ts`: 5 new pages, 2 repair redirects, 1 query map (`/project/work-items/:id?depError=`), 2 conditional redirects. Also recounted against `routeMap.ts`: Query maps (Summary and section) 1 live, 9 page-served, 1 planned (was 8 and 2: `?openOnly=true` became page-served in #2230); New pages section 12 entries (was 11). Other counts (90 entries, 43 pages, 31 path redirects, 5 conditional redirects, 31 kept or moved) agree. |
| 2026-10-27 | Pages kept or moved (`/budget/invoices`, Query carried), Conditional redirects (AI off) | #2241 architect review. `documentId` is a pre-fill key the Invoices page reads for the New invoice dialog (AC5), but the `invoices` entry did not carry it, and the AI-off note said "title, correspondent and date", disagreeing with `routemap.json`. | `invoices.carries` gains `documentId` in `shared/src/routes/routeMap.ts` and `plan/restructure/routemap.json` (as `companyId` did in #2212); Query carried column and the AI-off note updated (date, company and title). |
| 2026-10-27 | Rollout stage, Interim targets, Sidebar interim layer | #2242 (P4.10). `financing`, `fundingSource` and `grant` were `planned`, `budgetSources` and `budgetSubsidies` `interim` (`interim: 'page'`), and the two repair redirects `/budget/financing/sources` and `/budget/financing/grants` `planned`. | Stage `done` for all seven in `shared/src/routes/routeMap.ts` (`routemap.json` has no stage); `interim` removed from the two redirects; their targets stay `#sources` and `#grants` (`resolveRedirect` lets a target hash win over the incoming one). Counts recounted with `grep -c "stage: '<s>'"`: 74 done, 11 interim, 5 planned (2 new pages `area` and `documents`, 1 query map, 2 conditional redirects). The two rows leave the Interim targets table and the three interim Money NavConfig views are removed with the story. Attention rows N11 and S1 now link to `grant` and `financing` (`ATTENTION_LINK_ROUTES`). Mirrored on the API Contract's Deviation Log. |
| 2026-10-27 | New pages (`/budget/financing`, Query carried) | #2242 architect review (F1). The `financing` entry had `carries: []`, but the page reads `create` and `kind` (the New menu opens the New funding source / New grant dialog with `?create=1&kind=source` or `kind=grant`); per #2212 `carries` lists exactly the keys a page reads. | `carries: ['create', 'kind']` in `shared/src/routes/routeMap.ts` and `plan/restructure/routemap.json`; Query carried column updated. |
| 2026-10-28 | Rollout stage, Pages kept or moved (`/diary/new`), Query maps, Page-served query maps, Summary | #2248 (P5.4). `/project/work-items/:id?depError=` was `planned`, which cannot become a live redirect on a page base (rule 4); `/diary/new` did not carry `companyId`. | The query map is `interim: 'page'` (the task page reads it once and replaces the URL with `?tab=timing`, keeping origin state); `diaryEntryNew` carries `companyId` (the task page's "Log for this task" pre-selects the company on a daily log). Stage counts 74 / 12 / 4. `routeMap.ts` and `routemap.json` updated together. |
| 2026-10-28 | Rollout stage, Interim targets, Redirects (`/project/household-items/:id/edit`, `/household-items/:id/edit`) | #2249 (P5.5). Both purchase edit URLs were `interim`: the first still rendered `HouseholdItemEditPage`, the legacy one redirected to it. | Stage `done` and `interim` removed for both in `shared/src/routes/routeMap.ts` (`routemap.json` notes say "Served (#2249)"); both are live one-hop redirects to `?edit=overview`, and the edit page is deleted. The Interim targets table is empty and replaced by a sentence. Stage counts recounted with `grep -c "stage: '<s>'"`: 76 done, 10 interim (all page-served query maps), 4 planned. |
| 2026-11-13 | Rollout stage, Areas paragraph, Pages kept (`/photos`), New pages (`/areas/:id`) | #2251 (P5.7). `area` was `planned`; `/photos` carried `area` and its note said area row headers link to the Areas index; the `/areas/:id` row listed interim consumers to switch. | `area` `done` and `photos` `carries: ['areaId']` in `shared/src/routes/routeMap.ts`; `routemap.json` notes match. Counts recounted with `grep -c "stage: '<s>'"`: 77 done, 10 interim, 3 planned (1 new page `documents`, 2 conditional redirects). Mirrored on the Architecture and API Contract Deviation Logs. |
| 2026-11-25 | Header, Summary, Rollout stage, Newly served in #2201, Companies paragraph, Query maps, Conditional redirects, Page-served query maps, every table's Note and Query carried columns | #2262 (P6.3). Counts were last recorded at #2251 (77 / 10 / 3); #2252 served `documents` and its Paperless-off conditional without updating this page. The intro said most target pages did not exist yet; the Query maps count still listed one planned map after #2248; the openOnly map had no page-served description; the Company page paragraph and row still pointed to a later redesign that shipped in #2244; 39 Note cells lagged their `routemap.json` notes and 11 Query carried cells lagged `routeMap.ts` `carries` (for example list pages still listing the retired `page` / `pageSize`). | Recounted with `for s in done interim planned; do grep -c "stage: '$s'" shared/src/routes/routeMap.ts; done`: 79 done, 10 interim (all page-served, final form), 1 planned (the auto-itemize conditional, not built in EPIC-21: no story claimed it). Rollout stage rewritten as a standing convention; Note cells copied from `routemap.json`, Query carried cells from `routeMap.ts`; openOnly subsection added. No `routeMap.ts` / `routemap.json` change. |
| 2026-11-27 | Header, Summary, Rollout stage, Newly served in #2201, Conditional redirects | #2262 (P6.3), owner decision in-session: build the auto-itemize conditional redirect instead of leaving it planned (supersedes the 2026-11-25 row's "not built in EPIC-21"). The page described it as the one planned entry, and the Split with AI page showed the API error with an integration off. | Stage `done` in `shared/src/routes/routeMap.ts` (`routemap.json` has no stage); the route is wrapped in `RouteGate` in `client/src/App.tsx`. Recounted with `for s in done interim planned; do grep -c "stage: '$s'" shared/src/routes/routeMap.ts; done`: 80 done, 10 interim (page-served), 0 planned. Conditional redirects 5 live. |
| 2026-12-06 | New pages (`/companies`, `/documents`) | #2393, owner decision. `/companies` carried `tradeId` and `group` for the trade chips and Group by; `/documents` carried `tags` and `unlinked`. | The controls are removed. `/companies` carries `q`, `sortBy`, `sortOrder`, `create`, `trades`; `/documents` carries `q`, `type`, `linked`, `sortBy`, `sortOrder`, `doc`. The pages drop the four former params with one `replace`, with no alias. |
| 2026-12-20 | Summary, Rollout stage, Section ownership, New pages | #2422 (EPIC-22, 22.2) adds the OAuth consent page; the server built `/connect` from a constant (ADR-043 §2 seam). | New route id `oauthConsent` (`/connect`, section Auth, guard member, `stage: done`, carries `request`, `error`) in `shared/src/routes/routeMap.ts` and `routemap.json`; the server builds the URL with `routeUrl`. Recounted with `for s in done interim planned; do grep -c "stage: '$s'" shared/src/routes/routeMap.ts; done`: 81 done, 10 interim, 0 planned; 91 entries, 44 pages (13 new). |
