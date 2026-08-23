# LifeOS — Non-Functional Requirements

This document outlines the non-functional requirements (NFRs) and quality attribute standards governing LifeOS.

---

## 1. Security Requirements (NFR-SEC)

- **NFR-SEC-01: Authentication & Session Management**
  - All protected endpoints must require JWT-based authentication passed via secure `Authorization: Bearer <token>` or HTTP-only cookies.
  - Access tokens shall have a limited lifetime (default: 60 minutes) backed by refresh token rotation.
- **NFR-SEC-02: Password Hashing**
  - Passwords must be hashed using strong, industry-standard algorithms (`bcrypt` or `argon2id`) with appropriate work factor/salt before storage. Plaintext passwords must never be logged or persisted.
- **NFR-SEC-03: Strict Authorization & Data Isolation**
  - The system must enforce multi-tenant/user-level data isolation. Every query to PostgreSQL and MongoDB must filter by authenticated `user_id`. Cross-user data leakage is a critical vulnerability.
- **NFR-SEC-04: Input Validation & Sanitization**
  - All inbound API payloads must be strictly validated using Pydantic models on the backend and Zod/TypeScript types on the frontend.
  - All SQL queries must use parameterized queries/ORM (SQLAlchemy/SQLModel) to prevent SQL Injection.
- **NFR-SEC-05: Transport & Secret Security**
  - All network traffic in staging/production must be encrypted via TLS/HTTPS.
  - Secrets and credentials must be injected exclusively through environment variables; no secrets in version control.

---

## 2. Performance & Scalability Targets (NFR-PERF)

> [!NOTE]
> Performance figures represent operational engineering targets under standard operating conditions.

- **NFR-PERF-01: API Latency Target**
  - 95th percentile (P95) response time for standard CRUD endpoints (Bills, Expenses, Reminders) shall be **under 500 ms** under typical user loads.
- **NFR-PERF-02: Dashboard Initial Load Target**
  - Dashboard initial page load and rendering shall complete in **under 2.0 seconds** over standard broadband connections.
- **NFR-PERF-03: Database Indexing & Query Efficiency**
  - Critical query paths (e.g., `user_id` + `due_date`, `user_id` + `status`) must be covered by database indexes in PostgreSQL.
  - Prevent N+1 query patterns using eager joins and batching where applicable.

---

## 3. Maintainability & Code Quality (NFR-MAINT)

- **NFR-MAINT-01: Clean Architecture & Separation of Concerns**
  - Strict separation between Presentation (Next.js/React), API/Routing (FastAPI routers), Business Logic (Services), and Persistence (Data Repositories).
- **NFR-MAINT-02: Automated Testing Baseline**
  - Core business logic, validation schemas, and critical user paths must have automated unit tests.
- **NFR-MAINT-03: Consistent Code Standards**
  - TypeScript strict mode enforced on frontend.
  - Python strict type hints (`mypy` / `ruff`) enforced on backend.
- **NFR-MAINT-04: Continuous Integration**
  - Automated CI pipelines must run linting, type checks, and test suites on all Pull Requests.

---

## 4. Observability & Reliability (NFR-OBS)

- **NFR-OBS-01: Structured Logging**
  - Application logs must be output in structured JSON format with consistent fields (`timestamp`, `level`, `request_id`, `user_id`, `path`, `status_code`, `duration_ms`).
- **NFR-OBS-02: Correlation & Request IDs**
  - Every inbound HTTP request must be assigned a unique `X-Request-ID` header, propagated through logging contexts.
- **NFR-OBS-03: Health Checks**
  - The backend must provide `/health` and `/ready` endpoints reporting overall status and database connectivity (PostgreSQL and MongoDB ping).
- **NFR-OBS-04: Graceful Error Handling**
  - The API must return standard RFC 7807 problem details or structured error envelopes (`{ "error": { "code": "...", "message": "...", "details": [...] } }`) without leaking raw database stack traces to clients.
