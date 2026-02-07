# Schema

The database schema evolves incrementally as each epic is implemented. This page will be updated with entity descriptions, relationships, and rationale as tables are added.

## Current Status

No schema entities have been defined yet. The schema will begin with EPIC-01 (Authentication & User Management) and EPIC-02 (Application Shell & Infrastructure).

## Conventions

- All table and column names use **snake_case**
- Primary keys are auto-incrementing integers named `id`
- Foreign keys follow the pattern `<referenced_table_singular>_id` (e.g., `user_id`, `budget_category_id`)
- All entities include `created_at` and `updated_at` timestamps (ISO 8601, stored as TEXT in SQLite)
- Soft deletes are not used; rows are deleted directly
- Boolean values are stored as INTEGER (0/1) per SQLite convention
