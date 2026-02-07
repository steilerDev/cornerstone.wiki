# ADR-005: Testing Framework

## Status

Accepted

## Context

Cornerstone needs testing at multiple levels:

1. **Unit tests**: Individual functions, utilities, React components
2. **Integration tests**: API endpoint testing (HTTP-level), database operations
3. **End-to-end tests**: Full browser-based user flows (managed by QA agent)

### Alternatives Considered

**Jest**
- The most widely used JavaScript test runner
- Native ESM support is still experimental and often problematic
- Requires additional configuration for TypeScript (ts-jest or SWC)
- Separate configuration needed for React component testing
- Slower execution due to CommonJS transformation

**Vitest**
- Built on top of Vite's transform pipeline -- native TypeScript and ESM support
- Jest-compatible API (describe, it, expect) -- minimal learning curve
- Shares Vite's configuration (same resolve, plugins, transforms)
- Built-in code coverage via v8
- Watch mode with smart re-running (only affected tests)
- Excellent performance due to esbuild-based transformation

**Playwright (E2E)**
- Cross-browser testing (Chromium, Firefox, WebKit)
- Excellent TypeScript support and auto-wait mechanisms
- Built-in test runner with parallel execution
- Component testing support (can also test React components in isolation)
- Best-in-class debugging with trace viewer
- Alternative: Cypress -- heavier, Chromium-only in open-source tier

## Decision

- **Unit and integration tests**: **Vitest** (single configuration at root level via `vitest.config.ts`)
- **E2E tests**: **Playwright** (to be configured by the QA agent when EPIC-02 reaches testing)
- **HTTP testing**: **Supertest** (or Fastify's built-in `inject()` method) for API endpoint integration tests

### Test File Convention

- Test files are co-located with source files: `foo.ts` has its test at `foo.test.ts`
- Test files use the `.test.ts` (or `.test.tsx` for React components) extension
- No separate `__tests__/` directories

### Configuration

A single `vitest.config.ts` at the project root configures test discovery across all workspaces:

```typescript
include: [
  'server/src/**/*.test.ts',
  'client/src/**/*.test.{ts,tsx}',
  'shared/src/**/*.test.ts'
]
```

## Consequences

### Positive
- Vitest shares Vite's configuration, reducing config duplication
- Native ESM and TypeScript support -- no transform configuration needed
- Jest-compatible API makes it easy for developers familiar with Jest
- Co-located test files make it easy to find and maintain tests
- Playwright provides reliable cross-browser E2E testing
- Fastify's `inject()` method enables testing routes without starting an HTTP server

### Negative
- Vitest is newer than Jest; some advanced Jest features may be missing
- Two test runners (Vitest + Playwright) add some tooling complexity
- Playwright E2E tests are slower than unit tests and require browser installation
