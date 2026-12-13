# F03.13 Migration helpers for a named schema

Part of [E03 Platform code](README.md) in the [work plan](../README.md). An enabler Feature: the platform's tables can be created in a named schema, and the session table without the audit table.

Raised as `ai-app-platform` issue [#76](https://github.com/supermanchris4/ai-app-platform/issues/76).

## Benefits

- An application that keeps its tables in a named schema, or its audit trail elsewhere, uses the platform's migration helpers instead of copying a platform table into its own migration.

## Acceptance criteria

1. `create_platform_tables`, `grant_runtime` and `revoke_runtime` take a schema.
2. `auth_sessions` can be created without `audit_records`.
3. The API package's README says the session factory given to `configure` may carry SQLAlchemy's `schema_translate_map`.

## Dependencies

None.

## Stories

### S03.13.1 Platform tables in a named schema

As an application developer, I want the platform's tables created where my schema is, and only those I use, so that I keep no copy of a platform table in step ([#76](https://github.com/supermanchris4/ai-app-platform/issues/76)).

**Acceptance criteria:** the Feature's acceptance criteria, with tests creating the tables in a named schema and the session table alone.
