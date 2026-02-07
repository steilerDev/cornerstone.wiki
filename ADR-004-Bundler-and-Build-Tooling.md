# ADR-004: Bundler & Build Tooling

## Status

Accepted

## Context

Cornerstone needs a build toolchain for:

1. **Client**: Bundle React + TypeScript + CSS into optimized static assets
2. **Server**: Compile TypeScript to JavaScript (Node.js-compatible ESM)
3. **Development**: Fast iteration with hot module replacement (HMR)

### Alternatives Considered

**Webpack 5**
- The most mature bundler with the largest plugin ecosystem
- Slow build times, especially for development (even with caching)
- Complex configuration for modern setups (ESM, TypeScript, React)
- HMR is functional but slower than alternatives
- Overkill for a project of this size

**esbuild (standalone)**
- Extremely fast builds (Go-based compiler)
- Limited plugin API; no native HMR support
- Would require a custom dev server setup for HMR
- Great for production bundling but poor development experience alone

**Vite 6**
- Uses esbuild for dependency pre-bundling and TypeScript compilation in development
- Native ESM-based development server with instant HMR
- Production builds via Rollup (highly optimized output with code splitting)
- First-class React support via `@vitejs/plugin-react`
- First-class Tailwind CSS v4 support via `@tailwindcss/vite`
- Proxy configuration for API calls during development
- Widely adopted in the React ecosystem
- Minimal configuration required

## Decision

Use **Vite 6** for client-side bundling and development.

The server uses **tsc** (TypeScript compiler) directly for compilation, since it produces standard ESM that Node.js runs natively. No bundler is needed for the server -- it runs compiled `.js` files directly.

For server development, **tsx** (TypeScript Execute) provides watch mode with auto-restart on file changes.

### Build Pipeline

| Stage | Tool | Input | Output |
|-------|------|-------|--------|
| Shared types | `tsc` | `shared/src/*.ts` | `shared/dist/*.js` + `.d.ts` |
| Client | `vite build` | `client/src/**` | `client/dist/` (static assets) |
| Server | `tsc` | `server/src/*.ts` | `server/dist/*.js` |

### Development

| Component | Tool | Command |
|-----------|------|---------|
| Client | Vite dev server (port 5173) | `npm run dev -w client` |
| Server | tsx watch mode (port 3000) | `npm run dev -w server` |
| Both | concurrently | `npm run dev` |

The Vite dev server proxies `/api/*` requests to the Fastify server at `localhost:3000`, allowing the client and server to be developed independently.

## Consequences

### Positive
- Near-instant HMR during client development
- Optimized production builds with automatic code splitting
- Minimal configuration (Vite's defaults are sensible for React + TypeScript)
- Consistent toolchain: Vite for client dev/build, tsc for server/shared
- Proxy configuration eliminates CORS issues during development

### Negative
- Vite's development mode uses native ESM, which can occasionally behave differently from the production Rollup build
- Two processes during development (Vite + tsx), managed by `concurrently`
- Server changes require a full restart (tsx watch handles this, but it is not as fast as HMR)
