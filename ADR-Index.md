# ADR Index

Architectural Decision Records for the Cornerstone project. Each ADR documents a significant technical decision with context, alternatives considered, and consequences.

| ADR                                                         | Title                                                                      | Status   |
| ----------------------------------------------------------- | -------------------------------------------------------------------------- | -------- |
| [ADR-001](ADR-001-Server-Framework)                         | Server Framework: Fastify                                                  | Accepted |
| [ADR-002](ADR-002-Frontend-Framework)                       | Frontend Framework: React                                                  | Accepted |
| [ADR-003](ADR-003-Database-and-ORM)                         | Database & ORM: SQLite + Drizzle ORM                                       | Accepted |
| [ADR-004](ADR-004-Bundler-and-Build-Tooling)                | Bundler & Build Tooling: Webpack 5.x                                       | Accepted |
| [ADR-005](ADR-005-Testing-Framework)                        | Testing Framework: Jest + Playwright                                       | Accepted |
| [ADR-006](ADR-006-Styling-Approach)                         | Styling Approach: CSS Modules                                              | Accepted |
| [ADR-007](ADR-007-Project-Structure)                        | Project Structure: npm Workspaces Monorepo                                 | Accepted |
| [ADR-008](ADR-008-CI-CD-Pipeline)                           | CI/CD Pipeline: GitHub Actions + Semantic Release                          | Accepted |
| [ADR-009](ADR-009-API-Error-Handling-Strategy)              | API Error Handling Strategy: Typed Error Classes + Fastify Plugin          | Accepted |
| [ADR-010](ADR-010-Authentication-Architecture)              | Authentication Architecture: Sessions + OIDC + scrypt                      | Accepted |
| [ADR-011](ADR-011-E2E-Test-Architecture)                    | E2E Test Architecture: Playwright + Testcontainers                         | Accepted |
| [ADR-012](ADR-012-Pagination-Filtering-Sorting-Conventions) | Pagination, Filtering, and Sorting Conventions: Offset-based               | Accepted |
| [ADR-013](ADR-013-Gantt-Chart-Rendering-Strategy)           | Gantt Chart Rendering Strategy: Custom SVG                                 | Accepted |
| [ADR-014](ADR-014-Scheduling-Engine-Architecture)           | Scheduling Engine Architecture: Server-side CPM                            | Accepted |
| [ADR-015](ADR-015-Paperless-ngx-Integration-Architecture)   | Paperless-ngx Integration Architecture: Server Proxy + Polymorphic Links   | Accepted |
| [ADR-016](ADR-016-Household-Items-Architecture)             | Household Items Architecture: Separate Entity with Parallel Structure      | Accepted |
| [ADR-017](ADR-017-Chart-Library)                            | Chart Library: Recharts                                                    | Accepted |
| [ADR-018](ADR-018-Invoice-Budget-Line-Junction-Table)       | Invoice-Budget-Line Junction Table: Many-to-Many with Itemized Amounts     | Accepted |
| [ADR-019](ADR-019-Discretionary-Funding)                    | Discretionary Funding Budget Source: System-Managed Sentinel Row           | Accepted |
| [ADR-020](ADR-020-Construction-Diary-Architecture)          | Construction Diary Architecture: JSON Metadata + Fire-and-Forget Events    | Accepted |
| [ADR-021](ADR-021-Internationalization-Architecture)        | Internationalization Architecture: react-i18next + Static Bundles          | Accepted |
| [ADR-022](ADR-022-Diary-Drafts)                             | Diary Drafts via Status Column on `diary_entries`                          | Accepted (§7 superseded by #2220) |
| [ADR-028](ADR-028-Areas-Trades-Structured-Dimensions)       | Areas & Trades: Structured Dimensions Replacing Tags                       | Accepted |
| [ADR-029](ADR-029-Quotation-Invoices-In-ActualCost)         | Quotation Invoices Are Included in `actualCost`                            | Accepted |
| [ADR-030](ADR-030-Orphan-Budget-Lines-And-Origin-Column)    | Orphan Budget Lines via Nullable Parent FK + `origin` Discriminator        | Accepted |
| [ADR-031](ADR-031-Outbound-LLM-Provider-Integration)        | Outbound LLM Provider Integration via OpenAI-Compatible Gateway            | Accepted |
| [ADR-032](ADR-032-Paperless-First-Invoice-Creation)         | Paperless-First Invoice Creation: Stateless Extraction + Create-on-Confirm | Accepted |
| [ADR-033](ADR-033-Floating-Element-Positioning-Library)     | Floating Element Positioning Library: Floating UI                          | Accepted |
| [ADR-034](ADR-034-Client-Side-Report-PDF-Generation)        | Client-Side Report PDF Generation: pdfmake + pdf-lib                       | Accepted |
| [ADR-035](ADR-035-OIDC-Account-Linking)                     | OIDC Account Linking by Verified Email, No Self-Registration               | Accepted |
| [ADR-036](ADR-036-Scoped-Projections-And-Predicate-Scope)   | Scoped Projections and Predicate Scope: Ship Wider-Scope Predicates        | Accepted |
| [ADR-037](ADR-037-Backup-Archive-Format-And-In-Place-Restore) | Backup Archive Format v2 and In-Place Restore with Crash Recovery          | Accepted |
| [ADR-038](ADR-038-Information-Architecture-v2)              | Information Architecture v2: Sidebar Navigation, Shared Route Map, Kept URLs | Accepted (implemented: EPIC-21 #2190, stories #2201–#2252) |
| [ADR-039](ADR-039-One-Money-Service)                        | One Money Service: Single "Left to Spend" with Strict Verdict              | Accepted (implemented: EPIC-21; server #2228, surfaces #2230, #2232, #2237–#2239, #2242, #2244) |
| [ADR-040](ADR-040-System-Events)                            | System Events: Metadata Parameters, Write-Time De-duplication, Backfill    | Accepted (implemented: EPIC-21; W1, W3, W4 in #2209, W2 milestones in #2199, §2–§6 and §8 in #2223; History page in #2224; object History tabs #2239–#2250) |
| [ADR-041](ADR-041-Personal-API-Tokens)                      | Personal API Tokens: Bearer Credential, SHA-256 Lookup, Deny-by-Default Policy | Accepted (implemented: #2394) |
| [ADR-042](ADR-042-Backup-Download-And-Upload)               | Backup Download and Upload: Streamed Check, Untrusted Archives, Retention  | Accepted (implemented: #2405) |
| [ADR-043](ADR-043-MCP-Server-And-OAuth-Authorization-Server) | MCP Server and OAuth Authorization Server: Stateless /mcp, Own OAuth 2.1 AS, Route-Derived Tools | Proposed |
