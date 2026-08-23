# ADR-004: Document Database Selection (MongoDB)

## Status
**Accepted**

## Context
Future roadmap phases of LifeOS involve managing unstructured personal files, uploaded receipt/invoice metadata, unpredictable third-party OCR extracted structures, flexible custom tags, and conversational AI logs. Forcing these polymorphic and rapidly evolving payloads into fixed relational SQL tables causes high schema migration friction and sparse tables.

## Decision
We will use **MongoDB (7+)** for document metadata, extracted OCR payloads, asynchronous processing results, and AI conversation histories.

- **Dynamic Schemas**: Native BSON/JSON storage that naturally aligns with arbitrary OCR outputs and AI document summaries.
- **Nested & Polymorphic Structures**: Supports deeply nested line items, variable vendor attributes, and multi-turn chat threads without multi-table joins.
- **Async Python Integration**: First-class async support via the official `Motor` driver.

## Alternatives Considered
- **Pure PostgreSQL (using JSONB exclusively)**: Feasible for simple cases, but complex document querying, schema evolution of heavy binary/metadata payloads, and dedicated document lifecycle management benefit from MongoDB's native document-store optimizations.
- **Elasticsearch**: Powerful full-text search, but higher operational complexity and resource footprint compared to MongoDB for document CRUD.

## Consequences
### Positive
- High agility when iterating on AI extraction models and document features.
- Zero downtime schema migrations for evolving document attributes.
- Clean separation between transactional accounting data and flexible document storage.

### Negative / Trade-offs
- Lack of multi-database cross-engine transactional rollbacks between PostgreSQL and MongoDB.
- Requires managing and backing up a second database technology.
