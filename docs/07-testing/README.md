# LifeOS — Testing Strategy & Quality Assurance

This directory outlines the comprehensive testing strategy for the LifeOS platform.

## Test Pyramid
1. **Unit Tests**:
   - Backend: `pytest` testing services, domain logic, and Pydantic schemas.
   - Frontend: `vitest` / React Testing Library testing UI components and hooks.
2. **Integration Tests**:
   - Backend: Testing FastAPI endpoints against ephemeral test databases (PostgreSQL and MongoDB).
3. **End-to-End (E2E) Tests**:
   - Playwright testing full user journeys (Registration -> Login -> Dashboard -> Bill Creation).

## Test Standards & Conventions
- Test files located in `tests/` directory or alongside components as `*.test.ts`/`test_*.py`.
- All PRs must pass automated test suites before merge.
