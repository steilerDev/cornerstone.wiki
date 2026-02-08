# Architecture

## Overview

Cornerstone is a full-stack TypeScript web application deployed as a single Docker container. It serves a React SPA from a Fastify HTTP server, backed by SQLite for persistence.

```
                    +-------------------+
                    |   Reverse Proxy   |
                    |  (HTTPS/TLS)      |
                    +---------+---------+
                              |
                              | HTTP
                              v
               +--------------+---------------+
               |       Docker Container       |
               |                              |
               |  +-----------------------+   |
               |  |    Fastify Server     |   |
               |  |  (Node.js + ESM)      |   |
               |  |                       |   |
               |  |  /api/*   REST API    |   |
               |  |  /*       Static SPA  |   |
               |  +----+----------+-------+   |
               |       |          |           |
               |       v          v           |
               |   +-------+  +----------+   |
               |   |SQLite |  | React    |   |
               |   | (vol) |  | SPA      |   |
               |   +-------+  | (static) |   |
               |              +----------+   |
               +------------------------------+
                       |
                       | HTTP (proxy)
                       v
               +-----------------+
               | Paperless-ngx   |
               | (external)      |
               +-----------------+
```

## Tech Stack

| Layer | Technology | Version |
|-------|-----------|---------|
| Server | Fastify | 5.x |
| Client | React | 19.x |
| Routing (client) | React Router | 7.x |
| Database | SQLite via better-sqlite3 | -- |
| ORM | Drizzle ORM | 0.38.x |
| Bundler (client) | Webpack | 5.x |
| Styling | CSS Modules | -- |
| Testing (unit/integration) | Jest (ts-jest) | 30.x |
| Testing (E2E) | Playwright | (TBD) |
| Language | TypeScript | ~5.9 |
| Runtime | Node.js | 24 LTS |
| Container | Docker (DHI Alpine) | -- |

See individual ADRs for detailed rationale: [ADR Index](ADR-Index)

## Package Structure

The project uses **npm workspaces** with three packages:

| Package | Name | Purpose |
|---------|------|---------|
| `shared/` | `@cornerstone/shared` | TypeScript types shared between server and client |
| `server/` | `@cornerstone/server` | Fastify REST API server |
| `client/` | `@cornerstone/client` | React SPA |

See [ADR-007: Project Structure](ADR-007-Project-Structure) for the full directory layout.

## Key Architectural Patterns

### API Design

- REST endpoints under `/api/` prefix
- Standard error response shape across all endpoints:
  ```json
  {
    "error": {
      "code": "RESOURCE_NOT_FOUND",
      "message": "Human-readable description",
      "details": {}
    }
  }
  ```
- Pagination, filtering, and sorting conventions (TBD per-epic)
- Request validation via Fastify's JSON schema (AJV)

### Authentication

- OIDC (OpenID Connect) as primary authentication
- Optional local admin authentication for initial setup
- Session-based with cookies
- Automatic user provisioning on first OIDC login
- Roles: Admin, Member

### Database

- SQLite stored at `/app/data/cornerstone.db` inside the container (configurable via `DATABASE_URL`)
- Volume-mounted for persistence across container restarts
- WAL (Write-Ahead Logging) mode enabled at startup for better concurrent read performance
- Schema managed via hand-written SQL migrations (see `server/src/db/migrations/`)
- Drizzle ORM provides typed query building on top of better-sqlite3
- snake_case column naming convention

#### Fastify Database Plugin

The database connection lifecycle is managed by a Fastify plugin (`server/src/plugins/db.ts`):

1. **Startup**: Opens a better-sqlite3 connection, enables WAL mode, runs pending migrations, creates a Drizzle ORM instance
2. **Request handling**: All routes access the database via `fastify.db` (Drizzle ORM instance with full schema type inference)
3. **Raw access**: The underlying better-sqlite3 connection is available via `fastify.db.$client` when needed for pragmas or raw SQL
4. **Shutdown**: The `onClose` hook closes the connection, flushing WAL to the main database file

The plugin is registered first in the Fastify app to guarantee the database is available before any route handler executes. If migrations fail, the plugin throws and the server does not start.

### Paperless-ngx Integration

- API proxy pattern: client requests go through Fastify, which proxies to Paperless-ngx
- No direct client-to-Paperless-ngx communication
- Document references stored as Paperless-ngx document IDs in the database
- Metadata and thumbnails fetched on demand via the proxy

### Static Asset Serving

- In production, Fastify serves the Webpack-built client from `client/dist/`
- SPA fallback: any non-`/api/` route serves `index.html`
- In development, Webpack dev server (port 5173) proxies `/api/*` to Fastify (port 3000)

## Configuration

All configuration is via environment variables:

| Variable | Default | Description |
|----------|---------|-------------|
| `PORT` | `3000` | Server port |
| `HOST` | `0.0.0.0` | Server bind address |
| `DATABASE_URL` | `/app/data/cornerstone.db` | SQLite database file path |
| `LOG_LEVEL` | `info` | Pino log level |
| `NODE_ENV` | `production` | Environment (production/development) |

Additional environment variables for OIDC, Paperless-ngx, and session configuration will be defined as those features are implemented.

## Deployment

- Single Docker container built from a multi-stage Dockerfile
- Production image uses DHI (Docker Hardened Images) Alpine with a non-root user
- SQLite data persisted via a Docker volume at `/app/data/`
- HTTPS handled by an upstream reverse proxy (nginx, Traefik, Caddy, etc.)
- Health check endpoint: `GET /api/health`

## Schema & API Contract

The database schema and API contract evolve incrementally as each epic is implemented. See:

- [Schema](Schema) -- current database schema documentation
- [API Contract](API-Contract) -- current REST API specification
