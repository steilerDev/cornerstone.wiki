# ADR-011: E2E Test Architecture

## Status

Accepted

## Context

Cornerstone needs end-to-end (E2E) browser tests that validate complete user workflows against a fully running application. ADR-005 selected Playwright as the E2E framework but deferred the detailed architecture decisions. With the introduction of a dedicated `e2e-test-engineer` agent, we need to formalize:

1. **Test environment setup**: How does the E2E suite spin up the Cornerstone application and its dependencies (OIDC provider, reverse proxy)?
2. **Multi-viewport testing**: The application must be responsive across desktop, tablet, and mobile. How do we systematically validate responsive layouts?
3. **Test data management**: How is test data seeded and isolated between test runs?
4. **Project structure**: Where do E2E test files, page objects, and fixtures live?
5. **CI integration**: How do E2E tests run in the GitHub Actions pipeline, and how are failure artifacts collected?

### Requirements Driving This Decision

- **Responsive design**: The requirements document specifies "desktop and tablet support, mobile-friendly" (Section 3.2). E2E tests must verify layouts at representative viewports.
- **OIDC authentication**: OIDC is the primary auth mechanism. E2E tests must exercise the OIDC flow against a real provider, not just mocked API calls.
- **Reverse proxy deployment**: Production deployments sit behind a reverse proxy (nginx, Traefik, Caddy). The `trustProxy` configuration (PR #70) must be tested end-to-end.
- **Single container architecture**: Cornerstone runs as a single Docker container with SQLite. The test environment must replicate this production topology.

### Alternatives Considered

**A. Static Docker Compose for test environment**

Define a `docker-compose.test.yml` that starts the app, OIDC provider, and proxy. Tests connect to the running stack.

- Pros: Simple to set up; familiar tooling; easy to run manually.
- Cons: Cannot vary configuration per test suite (e.g., OIDC vs. local auth); lifecycle management is external to the test runner; teardown is error-prone (orphaned containers).

**B. Testcontainers for programmatic container management (chosen)**

Use the [testcontainers](https://node.testcontainers.org/) library to start/stop containers from within the test setup code.

- Pros: Full control over container lifecycle; can start different service combinations per test suite; automatic cleanup via Ryuk sidecar; aligns with the test-as-code philosophy.
- Cons: Adds a dependency; requires Docker on the CI runner; slightly more complex setup code than Compose.

**C. No containers — run Fastify in-process + mock OIDC**

Start the Fastify server in the same Node.js process as Playwright. Mock the OIDC provider with `nock` or a fake.

- Pros: Fastest startup; no Docker dependency for E2E tests.
- Cons: Does not test the production Docker image; does not validate Dockerfile, static asset serving, or production Node.js configuration. Mocking OIDC skips real token exchange and cookie handling. Does not test reverse proxy behavior at all.

## Decision

We adopt testcontainers (option B) for E2E test environment management, with Playwright projects for multi-viewport coverage. The E2E test suite lives in a top-level `e2e/` directory, separate from the unit/integration tests that are co-located with source code.

### 1. Test Environment: Testcontainers

All containers are managed programmatically via the `testcontainers` Node.js library. Containers start before the first test and stop after the last test in a suite run.

**Managed services:**

| Service             | Image                                                                      | Purpose                                                                                                         |
| ------------------- | -------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------- |
| **Cornerstone app** | `cornerstone:e2e` (built from the project Dockerfile)                      | The fully built production container — server + client + SQLite                                                 |
| **OIDC provider**   | A lightweight mock OIDC server (e.g., `ghcr.io/navikt/mock-oauth2-server`) | Issues real OIDC tokens for auth flow testing without depending on an external IdP                              |
| **Upstream proxy**  | `nginx:alpine` (or equivalent)                                             | Sits in front of the app to test `trustProxy`, `X-Forwarded-*` header propagation, and TLS termination behavior |

**Network topology:**

```
Playwright browser
       |
       | HTTP
       v
  [upstream-proxy]  (nginx)
       |
       | HTTP (proxied)
       v
  [cornerstone-app]  (Fastify + SQLite + React SPA)
       |
       | HTTP (OIDC discovery, token exchange)
       v
  [oidc-provider]  (mock OIDC server)
```

All three containers share a Docker network created by testcontainers. Playwright connects to the upstream proxy's published port, which forwards to the Cornerstone app.

**Container lifecycle:**

- **Global setup** (`globalSetup` in Playwright config): Builds the Docker image (`docker build -t cornerstone:e2e .`), starts all three containers, waits for health checks to pass, and writes the base URL and OIDC configuration to a shared state file.
- **Global teardown** (`globalTeardown` in Playwright config): Stops and removes all containers.
- **Dedicated app container** (#2422; precedent `e2e/tests/admin/backup-upload-roundtrip.spec.ts`). A
  feature that needs app configuration the shared stack cannot carry (for example MCP and the OAuth
  server, which need `EXTERNAL_URL`, while the shared container sets none so the OIDC callback and
  request-derived URLs stay as they are) gets one extra `cornerstone:e2e` container. The spec file
  starts it in `beforeAll` and stops it in `afterAll` (never in `globalSetup`, so other shards do not pay
  for it), runs in the `desktop` project only, in `serial` mode, and sets only the variables it needs
  through `startCornerstoneContainer`'s optional `environment`. The shared container stays as it is, so
  its specs keep covering the feature's switched-off state. Viewport, a11y and layout coverage of the
  same pages runs on the shared container with `page.route` mocks whose bodies are typed with the
  `@cornerstone/shared` response types, so a contract change fails the typecheck instead of drifting.
- **Per-test isolation**: Each test gets a fresh database state via the seeding strategy described below.

### 2. Playwright Project Configuration (Multi-Viewport)

Playwright's `projects` array in `e2e/playwright.config.ts` defines one setup project and three viewport projects:

| Project Name | Runs                       | Viewport                          | Engine   | Source                                                                                         |
| ------------ | -------------------------- | --------------------------------- | -------- | ---------------------------------------------------------------------------------------------- |
| `auth-setup` | `auth.setup.ts` only       | n/a                               | Chromium | Logs in once and writes `test-results/.auth/admin.json`; the three projects below depend on it |
| `desktop`    | every test                 | 1920 x 1080 (explicit override)   | Chromium | `devices['Desktop Chrome']` with `viewport` overridden                                         |
| `tablet`     | `@responsive`-tagged tests | `devices['iPad (gen 7)']` default | WebKit   | Device descriptor (touch, mobile user agent)                                                   |
| `mobile`     | `@responsive`-tagged tests | `devices['iPhone 13']` default    | WebKit   | Device descriptor (touch, mobile user agent)                                                   |

Only the desktop project runs the whole suite. The tablet and mobile projects filter with `grep: /@responsive/`, so a test is exercised on all three viewports only when its title carries the `@responsive` tag. All three viewport projects reuse the admin `storageState` written by `auth-setup`. The tablet and mobile projects get doubled test, expect and action timeouts (see Decision 5) because WebKit is slower than Chromium.

**Browser selection**: Chromium for desktop, WebKit (through the iPad and iPhone device descriptors) for tablet and mobile. Firefox is not tested; it can be added as a separate project if browser-specific bugs emerge, but is not required by the project's requirements (which specify "Modern browsers — Chrome, Firefox, Safari, Edge" as a compatibility target, not a testing mandate).

### 3. Test File Organization

```
cornerstone/
  e2e/
    package.json              # Workspace package for E2E deps (playwright, testcontainers)
    tsconfig.json             # TypeScript config (extends base, targets e2e/ only)
    playwright.config.ts      # Playwright configuration (projects, timeouts, reporters)
    containers/
      setup.ts                # Testcontainers global setup (start all services)
      teardown.ts             # Testcontainers global teardown (stop all services)
      cornerstoneContainer.ts # Cornerstone app container definition
      oidcContainer.ts        # Mock OIDC provider container definition
      proxyContainer.ts       # Upstream proxy container definition
    fixtures/
      auth.ts                 # Authentication fixture (login helper, session setup)
      seed.ts                 # Database seeding utilities
      testData.ts             # Shared test data constants
    pages/
      loginPage.ts            # Page Object Model for login page
      setupPage.ts            # Page Object Model for setup page
      ...                     # One POM per page, added as features are implemented
    tests/
      auth/                   # Auth flow tests (login, logout, OIDC, setup)
      ...                     # Organized by feature/epic, added as stories are completed
```

The `e2e/` directory is an npm workspace (`@cornerstone/e2e`) with its own `package.json` and `tsconfig.json`. It depends on `@cornerstone/shared` for type definitions but has no dependency on `@cornerstone/server` or `@cornerstone/client` — it tests the built Docker image as a black box.

**File naming conventions:**

- Test files: `*.spec.ts` (Playwright convention, distinct from Jest's `.test.ts`)
- Page Object Models: `PascalCasePage.ts` (e.g., `LoginPage.ts`, `SetupPage.ts`)
- Fixtures and helpers: `camelCase.ts`
- Container modules: `camelCase.ts`

### 4. Test Data Seeding Strategy

**Recommended approach: API-based seeding via Playwright fixtures.**

Each test (or test group) seeds its data by calling the Cornerstone API through the running application, using Playwright's `request` context (HTTP client). This approach:

- **Validates the API**: Seeding through the API exercises the same code paths as real user interactions, catching bugs in the creation flow.
- **Is maintainable**: Seed functions use the same API contract documented on the wiki, so they stay in sync with the application.
- **Supports isolation**: Each test creates its own data with unique identifiers, avoiding conflicts between parallel tests.

**SQL fixtures are used only for initial admin setup**, where API-based seeding is not possible (the setup endpoint only works once). A SQL seed file pre-populates the admin user and a basic dataset in the SQLite database mounted into the container.

**Test data lifecycle:**

1. **Before suite**: Containers start with a clean SQLite database. A SQL seed file creates the initial admin user.
2. **Before each test**: A Playwright fixture authenticates as the admin user (via API login) and seeds any test-specific data (via API calls).
3. **After each test**: No explicit cleanup is required if tests use unique identifiers. If a test modifies shared state, the fixture must restore it.
4. **After suite**: Containers are stopped and destroyed, including the ephemeral database.

**Shared install-wide state needs a Playwright lock; restore and serial mode are not enough.** Step 3's `finally` restore does not stop two concurrent tests from interleaving snapshot, mutate and restore. `test.describe.configure({ mode: 'serial' })` only orders the tests of one project's job: under `fullyParallel: true` the desktop, tablet and mobile projects still run the same serial block at the same time. A test that mutates install-wide state, or asserts a value that another test mutates, must name a lock in its `test.describe` details (`{ lock: '<name>' }`, Playwright 1.63+). Tests that share a lock name never run concurrently across files, workers or projects. Keep `serial` where the block's internal ordering matters, and keep the `finally` restore.

- Prefer isolation to a lock. A test that can use a dedicated user or entity (as `i18n.spec.ts` and `change-password.spec.ts` do) needs no lock.
- Locks are scheduler state of one Playwright run, so they do not span CI shards. Each shard starts its own container stack and database in `globalSetup`, so no cross-shard guard is needed.
- Lock names in use: `household-settings` (the `/api/settings` singleton, `navigation/settings-manage.spec.ts`) and `admin-account` (`TEST_ADMIN.displayName`, `profile/update-display-name.spec.ts`, `admin/edit-user.spec.ts`, `admin/user-list.spec.ts`). Reuse an existing name for the same state rather than coining a second one.

**Why not pure SQL fixtures?** SQL fixtures bypass the application layer. They do not validate that the API can create the data correctly, they couple tests to the database schema (requiring updates when migrations change), and they cannot exercise business logic (e.g., computed fields, validations). SQL is only used where the API cannot fulfill the need (initial setup).

### 5. CI Integration

E2E tests run as a **separate job** in the GitHub Actions CI pipeline (`ci.yml`), after the existing `quality-gates` and `docker` jobs succeed. This ensures:

- The Docker image is buildable before attempting E2E tests.
- Unit/integration tests pass before the slower E2E suite runs.
- E2E failures do not block fast feedback from linting, type-checking, and unit tests.

**Job configuration:**

```yaml
e2e:
  name: E2E Tests
  runs-on: ubuntu-latest
  needs: [quality-gates, docker]

  steps:
    - name: Checkout
      uses: actions/checkout@v6

    - name: Setup Node.js
      uses: actions/setup-node@v6
      with:
        node-version-file: .nvmrc
        cache: npm

    - name: Install dependencies
      run: npm ci

    - name: Install Playwright browsers
      run: npx playwright install --with-deps chromium webkit # webkit for tablet/mobile
      working-directory: e2e

    - name: Build Docker image for E2E
      run: docker build -t cornerstone:e2e .

    - name: Run E2E tests
      run: npx playwright test
      working-directory: e2e

    - name: Upload test results
      if: always()
      uses: actions/upload-artifact@v4
      with:
        name: e2e-results
        path: |
          e2e/test-results/
          e2e/playwright-report/
        retention-days: 14
```

The block above is the original single-job sketch. The live `.github/workflows/ci.yml` on `beta` differs in shape, not in intent: an `e2e-warmup` job caches browsers (Chromium and WebKit) and the image, `e2e-smoke` runs the smoke subset and feeds the `Quality Gates` check, and the full suite runs as `e2e` across 16 shards (`SHARD_INDEX`/`SHARD_TOTAL`, blob reports merged by `e2e-merge-reports`) feeding the separate `E2E Gates` check. Neither E2E job depends on `quality-gates`; they need `detect-changes`, `docker` and `e2e-warmup`. Treat `ci.yml` as authoritative for job wiring.

**Artifact collection:**

| Artifact             | Purpose                                                      |
| -------------------- | ------------------------------------------------------------ |
| `test-results/`      | Screenshots on failure, traces for debugging                 |
| `playwright-report/` | HTML report with test results, timeline, and failure details |

**Parallel execution**: Playwright's built-in `fullyParallel: true` setting runs test files across multiple workers. Locally the number of workers defaults to half the available CPU cores; on CI it is fixed at 2 per shard (`workers: process.env.CI ? 2 : undefined`). Every test runs once on desktop, and each `@responsive`-tagged test runs twice more (tablet and mobile), so parallelism and sharding are important for keeping CI times reasonable.

**Timeout configuration:**

| Setting                        | Desktop              | Tablet / Mobile | Rationale                                                               |
| ------------------------------ | -------------------- | --------------- | ----------------------------------------------------------------------- |
| `timeout` (per test)           | 15 seconds (global)  | 30 seconds      | Most passing tests finish in 2-5s; WebKit projects get 2x               |
| `expect.timeout`               | 7 seconds            | 10 seconds      | React SPA transitions need more than the 5s default                     |
| `use.actionTimeout`            | 5 seconds (global)   | 10 seconds      | Fail `click()`/`fill()` fast instead of falling through to test timeout |
| `use.navigationTimeout`        | 10 seconds           | 10 seconds      | Fail `page.goto()` before the test timeout                              |
| `auth-setup` project `timeout` | 120 seconds          | n/a             | Login setup on a cold container can take time, especially on CI         |
| `globalTimeout`                | 30 minutes (CI only) | same            | Caps a stuck run                                                        |

### 6. Playwright Configuration Summary

Key settings for `playwright.config.ts`:

```typescript
{
  testDir: './tests',
  fullyParallel: true,
  forbidOnly: !!process.env.CI,          // Fail if .only() is left in CI
  retries: process.env.CI ? 1 : 0,       // 1 retry in CI for flake resilience, 0 locally
  workers: process.env.CI ? 2 : undefined,// Limit CI workers; auto-detect locally
  reporter: process.env.SHARD_INDEX      // Sharded CI: blob reports merged across shards
    ? [['blob', { outputDir: 'blob-report' }], ['list']]
    : [['html', { outputFolder: 'playwright-report' }], ['dot']],
  use: {
    baseURL: process.env.APP_BASE_URL || 'http://localhost:3000',
    trace: 'retain-on-failure',           // Capture trace only on failures
    screenshot: 'only-on-failure',        // Capture screenshot only on failures
    video: 'retain-on-failure',
    actionTimeout: 5000,
    navigationTimeout: 10000,
  },
  globalSetup: './containers/setup.ts',
  globalTeardown: './containers/teardown.ts',
  projects: [ /* auth-setup + desktop, tablet, mobile as defined in Decision 2 */ ],
  timeout: 15_000,
  maxFailures: process.env.E2E_FAIL_FAST ? 1 : undefined, // fail-fast on main-targeted PRs
  globalTimeout: process.env.CI ? 30 * 60 * 1000 : undefined,
}
```

### 7. Ownership Boundary

| Concern                                              | Owner                                                      |
| ---------------------------------------------------- | ---------------------------------------------------------- |
| E2E test architecture (this ADR)                     | `product-architect`                                        |
| Playwright config, test code, page objects, fixtures | `e2e-test-engineer`                                        |
| Unit tests, integration tests, coverage              | `qa-integration-tester`                                    |
| UAT scenario definitions                             | `uat-validator`                                            |
| `data-testid` attributes in components               | `frontend-developer` (on request from `e2e-test-engineer`) |

The `e2e-test-engineer` consults this ADR for structural decisions and escalates to the `product-architect` only when deviating from the established design.

## Consequences

### Easier

- **Realistic testing**: Tests run against the actual production Docker image, catching issues that in-process testing would miss (static asset serving, migration runner, container configuration, healthcheck).
- **OIDC coverage**: A real mock OIDC provider exercises the full authorization code flow — discovery, redirect, token exchange, cookie setting — without mocking internals.
- **Responsive confidence**: Running every test on desktop and every `@responsive`-tagged test on tablet and mobile catches layout regressions across form factors, and on two browser engines (Chromium and WebKit), without manual testing.
- **Deterministic environments**: Testcontainers ensures a clean environment per suite run. No "works on my machine" issues from stale containers or port conflicts.
- **CI artifact debugging**: Traces and screenshots on failure provide actionable debugging information without needing to reproduce locally.

### More Difficult

- **Slower CI**: E2E tests with container startup add 2-5 minutes to the pipeline. The separate job avoids blocking fast feedback from unit tests.
- **Docker dependency**: Running E2E tests locally requires Docker. This is already a project prerequisite for builds.
- **3x multiplication for responsive tests**: A test tagged `@responsive` runs three times (desktop, tablet, mobile); an untagged test runs once, on desktop only. Execution time scales with the number of tagged tests, so the tag is reserved for tests whose behaviour depends on layout. This is mitigated by Playwright's parallel execution and CI sharding. The flip side is that an untagged test gives no tablet/mobile or WebKit coverage.
- **Container build time**: The E2E job must build the Docker image before running tests. On CI, Docker layer caching reduces rebuild time for incremental changes.
- **Test data coupling**: API-based seeding depends on the API contract. Changes to the API may require updating seed functions. This is intentional — seed functions serve as additional validation of the API's correctness.

## Deviation Log

| Date       | Section                                                                                                                                     | Deviation                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                    | Resolution                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             |
| ---------- | ------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 2026-10-01 | Decision 4 (Test Data Seeding Strategy)                                                                                                     | Issue #2116 / PR #2139. Step 3 said a test that modifies shared state only has to restore it, and specs mutating singletons relied on `serial` mode as their concurrency guard. Neither prevents a race: restore is not atomic with respect to another test's snapshot, and `serial` orders tests within one project only, so the three viewport projects raced on `/api/settings` and on the shared admin's display name.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                   | ADR was incomplete; the PR is correct. Added the lock rule after the test-data lifecycle, with the isolation-first preference, the per-shard scope, and the lock-name registry. Source of truth: Playwright 1.63 `TestDetails.lock` (the dispatcher skips a job whose locks another worker holds) and the specs listed in the registry. This Deviation Log table did not previously exist on this page and was created by this entry.                                                                                                                                                  |
| 2026-10-01 | Decision 2 (projects table, browser selection), Decision 5 (parallel execution, timeouts), Decision 6 (configuration summary), Consequences | Issue #2140. The ADR described five viewport projects (`desktop-lg` 1920x1080, `desktop-md` 1440x900, `tablet` 768x1024, `mobile-iphone`, `mobile-android` on `devices['Pixel 5']`), said every test runs against all of them and on Chromium only, and derived "5x test multiplication" from that. `e2e/playwright.config.ts` defines `auth-setup` plus three viewport projects: `desktop` (Desktop Chrome, 1920x1080, every test), `tablet` (`devices['iPad (gen 7)']`, WebKit) and `mobile` (`devices['iPhone 13']`, WebKit), the latter two filtered to `@responsive`-tagged tests. Adjacent drift in the same sections: the timeout table (30s test / 5s expect) no longer matched the config (15s desktop and 30s tablet/mobile; 7s/10s expect; per-project action timeouts), and the configuration summary showed an `html` + `list` reporter where the config uses `blob` under sharding and `html` + `dot` otherwise, and omitted `video`, `actionTimeout`, `navigationTimeout`, `maxFailures` and `globalTimeout`. | ADR was stale; the config is the source of truth (it matches CLAUDE.md's "desktop, tablet, and mobile" viewports). Projects table rebuilt from the config with a "Runs" column for the `@responsive` filter, browser selection corrected to Chromium + WebKit, parallel-execution and Consequences text restated as 1x for untagged and 3x for tagged tests, timeout table and summary block re-derived from `e2e/playwright.config.ts` on `beta`. In Decision 5 the sample job installed Chromium only (now Chromium + WebKit) and a note now records that the live `ci.yml` runs E2E as warmup + smoke + 16 shards gated by `Quality Gates` / `E2E Gates`, not as one job after `quality-gates`. The original decision (testcontainers + Playwright projects for multi-viewport coverage) is unchanged; only its parameters drifted. |
| 2026-12-20 | Decision 1 (Container lifecycle) | #2422 needs MCP active for a real consent round trip; the shared container keeps it inactive. The ADR described one container stack per shard only. | Added the dedicated-app-container rule (spec-scoped lifecycle, desktop only, serial, typed mocks for other viewports). Decision, not drift; the backup upload round trip already followed it. |
