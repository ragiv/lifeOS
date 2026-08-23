# LifeOS — Backend API Service

## Overview
The LifeOS backend is a high-performance RESTful API built with **Python 3.11+** and **FastAPI**, featuring asynchronous I/O and strict schema validation via **Pydantic**.

## Status
- **Phase**: MVP Scaffolding
- **Status**: [Planned / Ready for Implementation]

## Architecture & Standards
- Read the architecture documentation in [`../docs/03-architecture/architecture.md`](../docs/03-architecture/architecture.md)
- Follow the backend standards in [`../docs/09-engineering/coding-standards.md`](../docs/09-engineering/coding-standards.md)
- ADR References:
  - [`../docs/03-architecture/decisions/ADR-002-backend-framework.md`](../docs/03-architecture/decisions/ADR-002-backend-framework.md)
  - [`../docs/03-architecture/decisions/ADR-005-rest-api.md`](../docs/03-architecture/decisions/ADR-005-rest-api.md)

## Planned Directory Structure
```text
backend/
├── app/
│   ├── api/
│   │   ├── v1/
│   │   │   ├── auth.py          # Registration, login, token refresh
│   │   │   ├── bills.py         # Bill CRUD and mark-paid
│   │   │   ├── expenses.py      # Expense tracking and monthly summaries
│   │   │   ├── reminders.py     # Task reminders
│   │   │   ├── dashboard.py     # Aggregated executive summary
│   │   │   └── health.py        # System health & ready probes
│   │   └── router.py            # API V1 router aggregation
│   ├── core/
│   │   ├── config.py            # Pydantic BaseSettings environment config
│   │   ├── security.py          # Password hashing, JWT signing/decoding
│   │   └── database.py          # PostgreSQL (SQLAlchemy) and MongoDB (Motor) setup
│   ├── models/                  # SQLAlchemy ORM and MongoDB document models
│   ├── schemas/                 # Pydantic request/response schemas
│   ├── services/                # Business logic and domain services
│   └── main.py                  # FastAPI application entrypoint
├── tests/                       # Pytest unit and integration test suite
├── requirements.txt
└── requirements-dev.txt
```
