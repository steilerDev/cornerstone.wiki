# ADR-004: Bundler & Build Tooling

## Status

Accepted (Revised -- originally Vite 6, changed to Webpack 5.x)

## Context

Cornerstone needs a build toolchain for:

1. **Client**: Bundle React + TypeScript + CSS into optimized static assets
2. **Server**: Compile TypeScript to JavaScript (Node.js-compatible ESM)
3. **Development**: Fast iteration with hot module replacement (HMR)

### Constraint: No Native Binary Dependencies for Frontend Tooling

The development environment includes ARM64 emulation (Docker sandbox on Apple Silicon) where native binary addons like esbuild, SWC, and Lightning CSS crash with SIGILL. Frontend build tooling must be pure JavaScript to work reliably in all environments. Native addons for the server (e.g., better-sqlite3) are acceptable since the Docker builder stage can install build tools.

### Alternatives Considered

**Vite 6** (original decision)

- Uses esbuild for dependency pre-bundling and TypeScript compilation
- Native ESM-based development server with instant HMR
- Production builds via Rollup
- **Rejected**: esbuild ships platform-specific native binaries that crash on ARM64 emulation. Tailwind CSS v4 (originally chosen for styling) also depends on native binaries via its oxide engine. These hard dependencies on native code made Vite unusable in all target environments.

**esbuild (standalone)**

- Extremely fast builds (Go-based compiler)
- **Rejected**: Same native binary issue as Vite. Also lacks native HMR and requires a custom dev server.

**Webpack 5**

- The most mature bundler with the largest plugin ecosystem
- Pure JavaScript -- no native binary dependencies
- Well-proven HMR via webpack-dev-server
- Extensive configuration options (more verbose than Vite, but fully controllable)
- Works reliably in all environments including ARM64 emulation

## Decision

Use **Webpack 5** for client-side bundling and development.

The server uses **tsc** (TypeScript compiler) directly for compilation, since it produces standard ESM that Node.js runs natively. No bundler is needed for the server -- it runs compiled `.js` files directly.

For server development, Node.js `--watch` mode provides auto-restart on file changes.

### Build Pipeline

| Stage        | Tool            | Input             | Output                         |
| ------------ | --------------- | ----------------- | ------------------------------ |
| Shared types | `tsc`           | `shared/src/*.ts` | `shared/dist/*.js` + `.d.ts`   |
| Client       | `webpack build` | `client/src/**`   | `client/dist/` (static assets) |
| Server       | `tsc`           | `server/src/*.ts` | `server/dist/*.js`             |

### Development

| Component | Tool                           | Command                 |
| --------- | ------------------------------ | ----------------------- |
| Client    | webpack-dev-server (port 5173) | `npm run dev -w client` |
| Server    | node --watch (port 3000)       | `npm run dev -w server` |
| Both      | concurrently                   | `npm run dev`           |

The Webpack dev server proxies `/api/*` requests to the Fastify server at `localhost:3000`, allowing the client and server to be developed independently.

### Configuration

Client bundling is configured in `client/webpack.config.cjs`:

- `ts-loader` for TypeScript compilation
- `css-loader` with CSS Modules enabled (see ADR-006)
- `html-webpack-plugin` for HTML template processing
- Dev server proxy for `/api/*` to the Fastify backend

## Consequences

### Positive

- Pure JavaScript toolchain -- works reliably in all environments (including ARM64 emulation)
- Mature ecosystem with extensive documentation and community support
- HMR via webpack-dev-server for fast development iteration
- Full control over build configuration
- Proxy configuration eliminates CORS issues during development
- No native binary dependencies in the frontend build chain

### Negative

- More verbose configuration compared to Vite (mitigated by stable, well-understood config patterns)
- Slower builds than esbuild-based tools (acceptable for a project of this scale)
- Two processes during development (webpack-dev-server + node --watch), managed by `concurrently`
