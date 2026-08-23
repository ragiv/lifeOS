# LifeOS — Local Development Workflow

## 1. Prerequisites

To develop LifeOS locally, ensure your environment has:
- **Node.js**: v18.17+ or v20+ LTS
- **Python**: v3.11+
- **Docker & Docker Compose**: For local PostgreSQL and MongoDB container services
- **Git**: For version control

---

## 2. Standard Development Flow

```
+------------------------------------------------------------------------------------+
|                             Local Development Flow                                 |
+------------------------------------------------------------------------------------+
|                                                                                    |
|  1. Pick Issue        -> Select an assigned GitHub Issue (e.g. US-006: Create Bill)|
|  2. Create Branch     -> git checkout -b feature/US-006-create-bill                |
|  3. Start Databases   -> docker compose up -d (Postgres & Mongo)                   |
|  4. Run Backend       -> uvicorn app.main:app --reload (Port 8000)                 |
|  5. Run Frontend      -> npm run dev (Port 3000)                                   |
|  6. Develop & Test    -> Write code, unit tests, verify in browser                 |
|  7. Run Linters       -> Ruff / Mypy for Python, ESLint / Prettier for TS          |
|  8. Commit (CC)       -> git commit -m "feat(bills): add bill creation API"        |
|  9. Push & Open PR    -> Open PR against `main` using PR template                  |
|                                                                                    |
+------------------------------------------------------------------------------------+
```

---

## 3. Environment Configuration

1. Copy `.env.example` to `.env` in the root (or frontend/backend subdirectories).
2. Configure local ports and test database credentials.
3. Verify running services with health checks:
   - Backend health: `http://localhost:8000/health`
   - Frontend dev server: `http://localhost:3000`
