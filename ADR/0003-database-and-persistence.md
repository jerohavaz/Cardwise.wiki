# ADR-0003: PostgreSQL and Explicit Typed SQL

## Status

Accepted.

## Context

Collections, account uniqueness, friendships, and trades are relational. Authentication and trading require atomic updates, guarded state changes, and concurrency control. The team needs concise, maintainable data access without repetitive manual row scanning.

## Alternatives

- **Document database (e.g. MongoDB):** flexible document structure, but relational integrity and cross-entity invariants are less naturally modeled for this application.
- **PostgreSQL with handwritten pgx queries:** full SQL control, but manual parameter, result, and scanning code adds repetition.
- **PostgreSQL with an ORM:** convenient for ordinary CRUD, but adds an abstraction over SQL that may complicate complex joins and locking.
- **PostgreSQL with sqlc:** explicit SQL with generated typed access; requires regeneration and database testing.

## Decision

Use PostgreSQL, pgx/v5, sqlc, and Goose. Keep one database and connection pool. Organize SQL and migration histories by domain, with a shared generated package. Use explicit constraints, indexes, and transactions; adopt native Go UUID and timestamp types with nullable pointers. Commit generated code and embed migrations in the application binary.

## Consequences

SQL is explicit, and the generated Go methods provide typed parameters and results. Actual behavior still requires integration testing. Developers must regenerate code when queries or migrations change and plan cross-domain schema dependencies. Shared tables and generated types require ownership discipline. Trivial repository wrappers are unnecessary; complex persistence adapters remain useful.
