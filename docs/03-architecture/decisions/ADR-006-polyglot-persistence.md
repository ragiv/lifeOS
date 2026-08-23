# ADR-006: Polyglot Persistence Strategy (PostgreSQL + MongoDB)

## Status
**Accepted**

## Context
LifeOS manages two fundamentally different data profiles:
1. **Relational / Transactional Data**: Users, identity, bills, monthly expenses, reminders, and category hierarchies. These require strong schemas, strict data types, ACID guarantees, foreign key constraints, and relational aggregations.
2. **Semi-Structured / Dynamic Data**: Uploaded document metadata, OCR-extracted variable JSON trees, AI conversation logs, and asynchronous worker outputs. These require high flexibility, polymorphic schemas, and rapid adaptation as AI models evolve.

Using a single database engine forces suboptimal compromises on either data integrity or agility.

## Decision
We adopt a **Polyglot Persistence** architecture combining:
- **PostgreSQL**: System of record for core relational entities (Users, Profiles, Bills, Expenses, Reminders).
- **MongoDB**: Storage engine for semi-structured document metadata, AI payloads, and unstructured artifacts.

The FastAPI backend coordinates interactions across both stores, using `user_id` as the primary cross-system reference.

## Alternatives Considered
- **Single Relational Database (PostgreSQL Only)**: Using PostgreSQL JSONB for all dynamic document data. While feasible, it complicates deep document searches, document-level lifecycles, and rapid AI payload iteration.
- **Single Document Database (MongoDB Only)**: Storing all data in MongoDB. Risky for financial and billing records where ACID consistency, strict foreign key constraints, and referential integrity are essential.

## Consequences
### Positive
- Right tool for the right job: Maximum data integrity for financial records, maximum flexibility for documents and AI.
- Prevents database schema churn when adding new AI or document features.
- Clear architectural separation between accounting records and unstructured blobs.

### Negative / Trade-offs
- No cross-database distributed transactions. Consistency between relational records and MongoDB documents is managed at the application service layer.
- Operational requirement to manage, monitor, and back up two database engines.
