# ADR-003: Relational Database Selection (PostgreSQL)

## Status
**Accepted**

## Context
LifeOS requires a battle-tested relational database to serve as the core transactional system of record for structured entities, including user identity, bills, financial expenses, reminders, categories, and audit logs. The system demands ACID guarantees, strict referential integrity, strong relational joins, and robust indexing.

## Decision
We will use **PostgreSQL (15+)** as the primary relational database.

- **ACID Compliance**: Full transactional safety for financial tracking (bills and expenses).
- **Referential Integrity**: Robust foreign key constraints ensuring data consistency across users, categories, and entries.
- **Rich Feature Set**: Native JSONB support (for transitional semi-structured fields), window functions, CTEs for complex monthly aggregations, and powerful indexing (B-tree, GIN).
- **Tooling & Async Support**: Mature Python async ecosystem via `SQLAlchemy 2.0` and `asyncpg`.

## Alternatives Considered
- **MySQL / MariaDB**: Widely used, but PostgreSQL offers superior handling of complex queries, JSON operations, and advanced indexing capabilities.
- **SQLite**: Great for local embedded development, but unsuitable for production multi-user concurrent web applications.

## Consequences
### Positive
- Rock-solid transactional integrity and financial data safety.
- Rich ecosystem of migration tools (Alembic) and analytical SQL capabilities.
- High performance with async drivers (`asyncpg`).

### Negative / Trade-offs
- Schema changes require structured database migrations (via Alembic).
- Requires managed database provisioning and ongoing connection pool tuning in production.
