# LifeOS

> **Personal Life Administration Platform** — A unified, intelligent workspace for organizing everyday personal responsibilities, finances, reminders, and vital records.

---

## 1. Vision

LifeOS provides a single, cohesive operating system for daily living. Designed specifically for non-technical users, it simplifies life administration by consolidating fragmented personal information—from upcoming utility bills and daily expenses to task reminders, warranties, subscriptions, and vital documents—into an accessible, proactive dashboard.

For detailed background, see [`docs/01-product/vision.md`](docs/01-product/vision.md).

---

## 2. Problem Statement

Personal information today is scattered across disconnected inboxes, messaging threads, cloud drives, paper folders, banking portals, notes apps, and calendars. This fragmentation causes cognitive overload, missed payment deadlines, unorganized documents, and zombie subscriptions. 

LifeOS resolves this by providing structured, domain-specific modules tailored for everyday household and personal administration.

For full analysis, see [`docs/01-product/problem-statement.md`](docs/01-product/problem-statement.md).

---

## 3. MVP Scope

The Initial Minimum Viable Product (MVP) focuses strictly on the core transactional life admin experience:

| Feature Area | Scope Description | Status |
| :--- | :--- | :--- |
| **Identity & Profile** | User registration, login/logout, session management, user profile settings. | `Planned` |
| **Executive Dashboard** | High-level summary of upcoming bills, monthly expenses, and pending reminders. | `Planned` |
| **Bills Management** | Bill CRUD, due date tracking, recurrence schedules, mark-as-paid status. | `Planned` |
| **Expenses Tracking** | Daily expense logging, category filtering, and monthly spending totals. | `Planned` |
| **Reminders** | Time-based tasks with priority levels (Low/Medium/High) and status tracking. | `Planned` |

### Explicitly Out of Scope for MVP
- Direct banking/Plaid integrations
- Stock trading / investment tracking
- In-app payment processing
- Medical diagnosis
- Social feeds / public sharing
- Full double-entry accounting
- Autonomous AI agent execution

For complete boundaries, see [`docs/01-product/mvp-scope.md`](docs/01-product/mvp-scope.md).

---

## 4. Architecture

LifeOS implements a decoupled, multi-tier architecture utilizing **Polyglot Persistence**:

```
User Browser (Desktop / Mobile)
               |
               v
  Frontend: Next.js / React / TypeScript / Tailwind CSS
               |
               | HTTPS / REST (/api/v1/...)
               v
  Backend: Python / FastAPI (Pydantic validation)
               |
        +------+-----------------------+
        |                              |
        v                              v
  PostgreSQL (15+)               MongoDB (7+)
  Structured relational data:    Document storage:
  Users, Profiles, Bills,        Document metadata, OCR payloads,
  Expenses, Reminders, Audits    Dynamic schemas, AI chat history
```

For full architectural blueprints, see:
- [`docs/03-architecture/system-context.md`](docs/03-architecture/system-context.md)
- [`docs/03-architecture/architecture.md`](docs/03-architecture/architecture.md)
- [`docs/03-architecture/data-architecture.md`](docs/03-architecture/data-architecture.md)
- [`docs/03-architecture/security-architecture.md`](docs/03-architecture/security-architecture.md)

---

## 5. Technology Stack

- **Frontend**: Next.js 14+ (App Router), React 18+, TypeScript, Tailwind CSS
- **Backend API**: Python 3.11+, FastAPI, Pydantic v2, SQLAlchemy 2.0 (async), Motor (MongoDB async)
- **Persistence**: PostgreSQL (ACID relational system of record), MongoDB (semi-structured documents)
- **CI / Quality**: GitHub Actions, Ruff, Mypy, ESLint, Prettier, Pytest, Playwright
- **Containerization**: Docker, Docker Compose

---

## 6. Repository Structure

```text
lifeos/
├── README.md                          # Project overview and single source of truth
├── .gitignore                         # Comprehensive ignore rules
├── .env.example                       # Environment template
│
├── docs/                              # Project documentation
│   ├── 01-product/                    # Vision, problem, personas, MVP scope, roadmap
│   ├── 02-requirements/               # Functional & non-functional reqs, user stories, AC
│   ├── 03-architecture/               # System context, topology, data & security architecture
│   │   └── decisions/                 # Architecture Decision Records (ADRs)
│   ├── 04-design/                     # UI/UX design tokens and component guidelines
│   ├── 05-database/                   # Database schemas, migrations, and index definitions
│   ├── 06-security/                   # Security policies and threat modeling
│   ├── 07-testing/                    # Testing strategy and QA procedures
│   ├── 08-deployment/                 # Infrastructure and deployment documentation
│   └── 09-engineering/                # Workflow, git conventions, standards, DoD, AI policy
│
├── frontend/                          # Next.js frontend application [Scaffolded]
├── backend/                           # FastAPI backend application [Scaffolded]
├── database/                          # Database configurations & migrations
│   ├── postgres/                      # PostgreSQL DDL & Alembic migrations [Scaffolded]
│   └── mongodb/                       # MongoDB index & schema definitions [Scaffolded]
│
├── infrastructure/                    # Docker Compose & deployment manifests [Scaffolded]
├── scripts/                           # Maintenance & developer scripts [Scaffolded]
├── tests/                             # End-to-end and integration tests [Scaffolded]
│
└── .github/                           # GitHub governance and automation
    ├── workflows/
    │   └── ci.yml                     # Continuous Integration workflow
    ├── ISSUE_TEMPLATE/
    │   ├── feature.yml                # Feature request template
    │   ├── bug.yml                    # Bug report template
    │   └── architecture.yml           # Architecture proposal template
    └── PULL_REQUEST_TEMPLATE.md       # Pull request checklist & review template
```

---

## 7. Development Workflow

1. Select an assigned issue matching a documented User Story (`US-xxx`).
2. Create a feature branch from `main`:
   ```bash
   git checkout -b feature/US-006-create-bill
   ```
3. Follow conventional commit messages (`feat:`, `fix:`, `docs:`, `test:`, `refactor:`, `chore:`).
4. Verify code quality against the [Definition of Done](docs/09-engineering/definition-of-done.md).
5. Open a Pull Request referencing the issue ID and submit for code review.

For complete guidelines, see:
- [`docs/09-engineering/development-workflow.md`](docs/09-engineering/development-workflow.md)
- [`docs/09-engineering/git-workflow.md`](docs/09-engineering/git-workflow.md)
- [`docs/09-engineering/coding-standards.md`](docs/09-engineering/coding-standards.md)
- [`docs/09-engineering/ai-development-guidelines.md`](docs/09-engineering/ai-development-guidelines.md)

---

## 8. Testing

Quality assurance is enforced across the test pyramid:
- **Unit Tests**: Domain logic, Pydantic schemas, and UI components (`pytest`, `vitest`).
- **Integration Tests**: API router verification against test database instances.
- **End-to-End Tests**: Complete user journey browser simulations (`Playwright`).

See [`docs/07-testing/README.md`](docs/07-testing/README.md).

---

## 9. Deployment

Deployment uses containerized images managed via Docker:
- Frontend: Next.js container on edge/container services.
- Backend: FastAPI container on cloud container runners.
- Databases: Managed PostgreSQL and MongoDB cloud instances.

See [`docs/08-deployment/README.md`](docs/08-deployment/README.md).

---

## 10. Roadmap & Status

```
[Phase 1: MVP Core]                 Status: [In Development - Foundation Ready]
├── Enterprise Repo Scaffolding     Status: [Implemented]
├── Authentication & Profile        Status: [Planned]
├── Executive Dashboard             Status: [Planned]
├── Bills Management                Status: [Planned]
├── Expense Tracking                Status: [Planned]
└── Reminders System                Status: [Planned]

[Phase 2: Documents & Assets]       Status: [Planned]
├── Document Vault & Storage        Status: [Planned]
├── Warranty Tracking               Status: [Planned]
└── Active Subscriptions            Status: [Planned]

[Phase 3: Analytics & Insights]     Status: [Planned]
├── Spending Trends & Charts        Status: [Planned]
└── Cashflow Forecasting            Status: [Planned]

[Phase 4: AI Intelligence]          Status: [Planned]
├── Invoice/Receipt OCR Parsing     Status: [Planned]
└── Conversational Life Assistant   Status: [Planned]
```

See [`docs/01-product/roadmap.md`](docs/01-product/roadmap.md).

---

## 11. Security

LifeOS is designed with defense-in-depth:
- Multi-tenant data isolation strictly enforced by authenticated `user_id`.
- Passwords hashed with `bcrypt` / `argon2id`.
- Zero credentials or secrets committed to source control.

See [`docs/03-architecture/security-architecture.md`](docs/03-architecture/security-architecture.md).

---

## 12. License

Proprietary — All rights reserved. LifeOS Team.
