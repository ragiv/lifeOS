# LifeOS — High-Level Architecture & Layer Responsibilities

## 1. Multi-Tier System Topology

LifeOS is architected as a modular, decoupled full-stack system comprising a modern Next.js client, a high-performance Python FastAPI service layer, and a polyglot persistence tier utilizing PostgreSQL and MongoDB.

```
+-------------------------------------------------------------------------------+
|                                  LifeOS Topology                              |
+-------------------------------------------------------------------------------+
|                                                                               |
|   +-----------------------------------------------------------------------+   |
|   |                            End User Device                            |   |
|   |                      (Desktop & Mobile Browsers)                      |   |
|   +-----------------------------------+-----------------------------------+   |
|                                       |                                       |
|                                       | HTTPS (Port 443)                      |
|                                       v                                       |
|   +-----------------------------------------------------------------------+   |
|   |                  Frontend Layer (Next.js / React)                     |   |
|   |  - Server-Side Rendering (SSR) & Static Client Assets                 |   |
|   |  - TypeScript strict typing                                           |   |
|   |  - Tailwind CSS UI components                                         |   |
|   |  - State management & client-side form validation (Zod)                |   |
|   +-----------------------------------+-----------------------------------+   |
|                                       |                                       |
|                                       | HTTPS / REST (JSON Payloads)          |
|                                       | Authorization: Bearer <JWT>           |
|                                       v                                       |
|   +-----------------------------------------------------------------------+   |
|   |                    Backend API Layer (FastAPI)                        |   |
|   |  - API Gateway / Routers (`/api/v1/auth`, `/bills`, `/expenses`)      |   |
|   |  - Authentication & JWT Token Validation Middleware                   |   |
|   |  - Pydantic Schema Validation & Serialization                         |   |
|   |  - Business Logic Services & Workflows                                |   |
|   |  - Dependency Injection & Transaction Management                      |   |
|   +--------------------+------------------------------+--------------------+   |
|                        |                              |                       |
|                        | Async SQLAlchemy / AsyncPG   | Motor / Async PyMongo |
|                        v                              v                       |
|   +-----------------------------------+  +--------------------------------+   |
|   |       PostgreSQL Database         |  |        MongoDB Database        |   |
|   |  - Relational System of Record    |  |  - Document Metadata & Vault   |   |
|   |  - ACID Transactions              |  |  - Extracted Text & OCR Data   |   |
|   |  - Users, Profiles, Bills,        |  |  - Dynamic / Flexible Schemas  |   |
|   |    Expenses, Reminders, Audit     |  |  - AI Interaction History      |   |
|   +-----------------------------------+  +--------------------------------+   |
|                                                                               |
+-------------------------------------------------------------------------------+
```

---

## 2. Layer Responsibilities

### 2.1 Presentation Layer (Frontend)
- **Framework**: Next.js 14+ (App Router), React, TypeScript, Tailwind CSS.
- **Responsibilities**:
  - Render accessible, responsive UI pages (Dashboard, Bills, Expenses, Reminders).
  - Handle client-side routing, user feedback, and optimistic UI updates.
  - Enforce client-side input validation and error feedback.
  - Store auth tokens securely (HTTP-only cookies or memory state).

### 2.2 Application / API Layer (Backend)
- **Framework**: Python 3.11+, FastAPI, Pydantic, SQLAlchemy 2.0 (async), Motor/PyMongo.
- **Responsibilities**:
  - Expose versioned RESTful endpoints (`/api/v1/...`).
  - Enforce authentication, rate limiting, and RBAC authorization.
  - Execute business logic (e.g. recurring bill generation, expense category totals).
  - Provide OpenAPI/Swagger self-documenting API specifications.
  - Coordinate persistence between PostgreSQL and MongoDB.

### 2.3 Persistence Layer (Data)
- **PostgreSQL**:
  - Primary relational engine for structured, transactional entities requiring strict foreign key constraints and ACID guarantees (Users, Bills, Expenses, Reminders).
- **MongoDB**:
  - Document-oriented engine for unstructured and semi-structured payloads (uploaded document metadata, OCR extracted JSON, AI conversation logs).
