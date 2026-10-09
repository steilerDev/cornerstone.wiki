# ADR-038: Information Architecture v2 ("One Home per Thing")

## Status

Accepted (2026-10-08), **planned — EPIC-21 (UX restructure, [#2190](https://github.com/steilerDev/cornerstone/issues/2190))**. Nothing in this ADR is implemented yet.
It is the target the EPIC-21 stories build towards; each story that implements a part of it updates this
page's "Implementation status" table at the bottom in the same pull request.

Owner decisions of 2026-10-07 are the source of truth (restructuring plan §2.0, rows 1–26). Where the
plan's older sections differ, §2.0 wins, and so does this ADR.

Related: [ADR-039](ADR-039-One-Money-Service) (money figures), [ADR-040](ADR-040-System-Events)
(History), [Route Map](Route-Map) (every URL, old and new), [API Contract › EPIC-21](API-Contract#epic-21-ux-restructure-planned-contracts).

## Context

Cornerstone grew one epic at a time. Each epic added its own pages, its own tab arrays and its own
navigation entry points, so by 2026-10:

- the same object has several homes: companies live under Settings (`/settings/vendors`) although they
  are daily working data; funding sources and grants have separate pages; system events are mixed into
  the site diary;
- the navigation is defined in about ten places (sidebar, ten copied tab arrays, `ScheduleSubNav`, the
  Home quick actions), so a page can highlight nothing or two things;
- 17 of 42 page states carry a container heading ("Project", "Manage") instead of the thing shown,
  almost every browser tab reads "Cornerstone", and there are no breadcrumbs;
- the server writes app URLs as string literals into vCards (`server/src/services/vendorVcard.ts`) and
  calendar events (`server/src/services/calendarIcal.ts`); those URLs live on in the household's address
  books and calendars and cannot be changed later;
- rarely used capabilities are scattered; nothing guarantees they stay reachable when pages are rebuilt.

The owner decided the target navigation on 2026-10-07 and asked to **keep today's URLs** (Q13).

## Decision

### 1. Navigation model

**The sidebar is the navigation.** There are no tab rows on Tasks, Money or Settings (§2.0 #1, #14).

Desktop sidebar (≥ 1024 px), in this order (§2.0 #12):

| Position       | Entry                                | Opens (route id → path)                       | Views shown under it while inside       |
| -------------- | ------------------------------------ | --------------------------------------------- | --------------------------------------- |
| header         | house icon + household name          | `home` → `/`                                  | —                                       |
| 1              | Home                                 | `home` → `/`                                  | —                                       |
| 2              | Tasks                                | `tasks` → `/project/work-items` (the list)    | Schedule · Calendar · Milestones        |
| 3              | Purchases                            | `purchases` → `/project/household-items`      | —                                       |
| 4              | Site diary                           | `diary` → `/diary`                            | —                                       |
| 5              | Photos                               | `photos` → `/photos`                          | —                                       |
| 6              | Money                                | `money` → `/budget/overview` (the overview)   | Invoices · Financing                    |
| 7              | Companies                            | `companies` → `/companies`                    | —                                       |
| secondary      | Areas · History · Documents¹         | `/areas` · `/history` · `/documents`          | —                                       |
| footer         | Settings                             | `settings` → `/settings/manage` (Project setup) | Account · Users² · Backups² · Integrations² |

¹ Documents only when Paperless-ngx is configured. ² Admin only (route-guarded, not just hidden).

Rules:

1. **Section entry = main view.** "Tasks" always opens the task list, "Money" the money overview,
   "Settings" Project setup. The other views of a section appear indented under the section entry
   **only while the current page belongs to that section**, the current one highlighted.
2. **No Schedule entry of its own.** The schedule is a view under Tasks (2 clicks from anywhere, or the
   `g s` shortcut). Search finds it by its name and by aliases ("Gantt", "Timeline", "Zeitplan",
   "Calendar", "Milestones"); Home's "This week" links to it. Technical words are aliases only, never
   labels (§2.0 #13).
3. **Exactly one highlighted entry** at every width: the view entry when a view is open, otherwise the
   section entry (a view's parent may carry a "contains active" style, never the active style).
   Pages reached only by links (an invoice, a funding source page, the bank report) highlight the entry of
   the section that owns them in the route map (§3).
4. **Phones and tablets (< 1024 px):** a bottom bar Home · Site diary · ＋ · Photos · More; the More sheet
   lists Tasks · Purchases · Money · Companies, then Areas · History · Documents, then Settings, then the
   personal user block. Sections with views switch views from a **title menu** ("Tasks ▾", "Money ▾",
   "Settings ▾") under the top bar, never a sideways-scrolling tab row. The ＋ opens capture
   (Photo · Note · Delivery, §2.0 #21).
5. **Page title names what is highlighted** (§2.0 #2): the h1 of a section or view page is the label of
   the highlighted entry (Tasks, Schedule, Calendar, Milestones; Money, Invoices, Financing; Project setup,
   Account, …). Detail pages use the object's own name. No page is titled by a container ("Project",
   "Manage").
6. **Browser title** = `‹page or object› · ‹section› · ‹household name›`; Home prefixes the attention
   count. Built from the route map, never hand-written per page.
7. **Breadcrumb = parents only**, built from the route map's parent chain, never from the URL string
   (an invoice: "Money › Invoices"; the bank report: "Money › Financing"; an area: "Areas › ‹parent area›").
8. **History hygiene:** view, tab and filter changes use `replace`; opening another object uses `push`;
   no page pushes on mount. Filters live in the URL.

### 2. One route source: the shared route map + NavConfig

Two artefacts, strictly layered:

| Artefact      | Lives in                              | Holds                                                                                                                       | Used by                                              |
| ------------- | ------------------------------------- | --------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------- |
| **Route map** | `shared/src/routes/` (new)            | route ids, path patterns, params, parent route (breadcrumb tree), owning section, guard (`public`/`member`/`admin`), gate (`paperless`, `paperless+ai`), `permanent` flag, redirect table (path, query and conditional), typed `routeUrl(id, params, query?)` helper | client router, redirects, titles, breadcrumbs, E2E page objects, **server** (vCard, iCal) |
| **NavConfig** | `client/src/navigation/` (new)        | sidebar groups and order, views per section, phone bar slots, More sheet order, i18n label keys, icons, shortcuts           | sidebar, phone shell, title menu, command search's destinations |

- NavConfig references **route ids only**, never path strings. The route map knows nothing about labels or
  icons.
- Production code (client **and server**) builds app URLs only through `routeUrl()`. A test fails on any
  string-literal app path outside `shared/src/routes/` (JSX `to="/…"`, `navigate('/…')`, template
  literals in `vendorVcard.ts` / `calendarIcal.ts`). This removes the class of defect where a link emits a
  URL that no route serves (D-01, D-24).
- The ten copied tab arrays and `ScheduleSubNav` are deleted, not wrapped.
- E2E page objects import their URLs from the route map.
- `routemap.json` from the plan becomes the seed of the route map; the [Route Map](Route-Map) wiki page
  documents it and is regenerated from the code when routes change.

### 3. Route policy (Q13: keep today's URLs)

1. **Existing URLs stay.** The route map assigns each existing path to its new section; for example
   `/project/work-items/:id` highlights Tasks and shows the breadcrumb "Tasks". URL normalisation
   (`/tasks`, `/money/…`) is out of scope (optional plan story 6.4, only if the owner reverses Q13).
2. **A URL changes only when** its page is retired or merged, or its parent is actively wrong
   (companies under Settings). New pages get paths **inside the existing prefixes** (`/budget/financing`,
   `/budget/financing/sources/:id`), except the new top-level objects (`/companies`, `/areas`,
   `/history`, `/documents`).
3. **Every old URL lands in one hop.** Redirects use `replace`, carry the query string (and map renamed
   query values, see [Route Map › Query maps](Route-Map#query-maps)), and never chain. A walk test visits
   every old path and its query variants (including `/login?next=` and `?error=`) and asserts a single hop.
4. **Permanent URLs.** URLs written outside the app are permanent: they are never removed, retargeted
   only within one hop, and exempt from any future normalisation.

   | URL pattern                     | Written by                         | Status after EPIC-21                                  |
   | ------------------------------- | ---------------------------------- | ----------------------------------------------------- |
   | `/project/work-items/:id`       | `calendarIcal.ts` (calendar feed)  | page, kept                                            |
   | `/project/milestones/:id`       | `calendarIcal.ts`                  | page, kept                                            |
   | `/project/household-items/:id`  | `calendarIcal.ts`                  | page, kept                                            |
   | `/budget/vendors/:id`           | `vendorVcard.ts` (CardDAV vCards)  | redirect → `/companies/:id`, kept forever             |
   | `/companies/:id`                | `vendorVcard.ts` after story 0.10  | page; permanent from the day the server emits it      |

   `/companies/:id` becomes permanent the moment the server's vCard writer switches to `routeUrl()`
   (plan story 0.10). The plan's `routemap.json` did not mark it; the wiki route map does (see its
   Deviation Log).
5. **Redirects are client-side.** The server keeps serving `index.html` for every non-API path (SPA
   fallback, ADR-001/ADR-007); the client router performs the redirect. "Permanent" means "never removed
   from the route map", not HTTP 301.
6. **Conditional routes** (an integration switched off, a member on an admin URL) redirect or show the
   "No access" page; their conditions come from `GET /api/config`, `GET /api/paperless/status` and the
   session's role, never from environment variables read in the client.

### 4. Reachability rule (Q10)

> A capability may be **moved, merged or tucked away, but never removed.** A demoted or zero-use
> capability stays reachable in **at most 2 clicks from its object's page.** Every EPIC-21 story names
> the capability ids it touches and updates the capability map (`plan/restructure/capmap.json`) and, if
> a route changes, the route map, in the same pull request.

The capability map moves into the repository (plan story 0.0) without notes that quote real data; a CI
check runs its builder and fails when any `clicks` value exceeds 2 or a capability has no placement.
The architecture reviewer checks the rule in every EPIC-21 PR review.

### 5. Click-counting rule

Used by the capability map, the reachability rule and the journey targets of the plan's success metrics:

- Start from the **object's page in its default state** (for a journey: from the stated start page),
  already loaded, signed in.
- **Counts:** each click or tap that opens a page, tab, menu, dialog, sheet or collapsed section, or
  triggers a control (Save, Mark paid, a chip that applies a value).
- **Does not count:** typing; choosing a value inside an already open field, picker or date chip row;
  scrolling; dismissing a toast; the keyboard shortcut alternative of a counted click.
- A path that needs a hover to reveal its control is not reachable by this rule (touch has no hover).

## Consequences

### What becomes easier

- One place changes navigation; the sidebar, phone shell, titles, breadcrumbs and redirects cannot
  disagree, because they are generated from the same two artefacts.
- Server-emitted URLs are typed and tested; a renamed route cannot silently break vCards or calendars.
- Keeping URLs means the about 220 `/project` and 200 `/budget` E2E references keep working; only about
  34 production route references change (plan §10).
- Every page highlights exactly one entry, so "where am I" is answerable at every width.

### What becomes harder

- URLs and section structure no longer mirror each other (`/schedule/gantt` belongs to Tasks,
  `/budget/*` to Money). The route map is the only reliable answer to "which section owns this URL";
  reading the URL is not.
- The route map is a new shared-package dependency for the server (vCard/iCal) and for the E2E
  workspace; build order `shared → client → server` already covers it.
- Two-level navigation on phones depends on the title menu; it needs its own accessibility treatment
  (menu button semantics, `aria-current` on the active view).

### Alternatives considered

- **Normalise URLs now** (`/tasks`, `/money/...`): rejected by the owner (Q13); touches about 200
  production and 360 E2E references for no user-visible gain.
- **Tab rows inside sections** (plan §4.4 as first written): superseded by the owner in the fourth review round
  (§2.0 #1/#14): the sidebar alone is the navigation, so a page never shows two navigation levels at once.
- **Schedule as its own sidebar entry:** rejected by the owner (§2.0 #1).
- **NavConfig as the only artefact (labels and paths together):** the server would then depend on
  client-only concerns (i18n keys, icons); splitting route map (shared) from NavConfig (client) keeps the
  server dependency minimal.

## Implementation status

| Part                                         | Plan story | Status  |
| -------------------------------------------- | ---------- | ------- |
| Route map in `shared/`, `routeUrl()`, redirects, walk test, server route helpers | 0.10 | Planned |
| h1, browser title, breadcrumb, back link, history hygiene | 0.11a–c | Planned |
| Sidebar and views from NavConfig, tab arrays removed | 0.12 | Planned |
| Phone/tablet shell, title menu                | 1.2a       | Planned |
| Capability map + CI builder                   | 0.0        | Done (#2191) |

## Deviation Log

| Date | Section | Deviation | Resolution |
| ---- | ------- | --------- | ---------- |
