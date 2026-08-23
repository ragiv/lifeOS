# LifeOS — Coding Standards & Best Practices

## 1. General Principles
- **Readability Over Cleverness**: Code should be self-documenting, explicit, and easy to maintain.
- **Fail Fast & Explicit Error Handling**: Validate inputs at system boundaries and raise specific domain exceptions.
- **No Hardcoded Secrets or Magic Numbers**: All configuration values and thresholds must be declared as constants or environment variables.

---

## 2. Backend Standards (Python / FastAPI)
- **Python Version**: 3.11+
- **Style Guide**: PEP 8 compliance enforced via **Ruff**.
- **Type Annotations**: Strict static typing required on all function signatures, arguments, and return types checked via `mypy`.
- **Validation**: Use **Pydantic v2** models for request schemas, response models, and environment settings.
- **Async Execution**: Use asynchronous I/O (`async def`) for database queries, external API calls, and file operations.
- **Architecture Layers**:
  - `routers/`: HTTP endpoint handling and response status mapping only.
  - `services/`: Core business logic, computations, and orchestration.
  - `repositories/`: Direct database queries using SQLAlchemy / Motor.
  - `models/`: Database entity definitions.
  - `schemas/`: Pydantic input/output validation contracts.

```python
# Example Backend Service Pattern
from uuid import UUID
from datetime import date
from pydantic import BaseModel, Field

class BillCreateRequest(BaseModel):
    title: str = Field(..., min_length=1, max_length=100)
    amount: float = Field(..., gt=0.0)
    due_date: date
    category_id: UUID

async def create_bill(payload: BillCreateRequest, user_id: UUID) -> BillResponse:
    # Business logic execution
    pass
```

---

## 3. Frontend Standards (Next.js / TypeScript / React)
- **TypeScript**: Strict mode enabled (`"strict": true` in `tsconfig.json`). No usage of `any`.
- **Styling**: Tailwind CSS utility classes organized logically; avoid inline arbitrary styles where design tokens exist.
- **Components**: Functional components with explicit Props interfaces. Keep components focused, modular, and small (< 200 lines).
- **Forms & Validation**: Use React Hook Form with Zod schema validation matching backend Pydantic models.
- **Accessibility (a11y)**: Use semantic HTML elements (`<main>`, `<nav>`, `<article>`, `<button>`), descriptive ARIA labels where appropriate, and ensure keyboard navigability.

---

## 4. Logging & Error Standards
- Logs must be emitted in structured JSON format with `timestamp`, `level`, `request_id`, `message`, and contextual entity IDs.
- Never log user passwords, access tokens, or sensitive personal identification numbers.
- API errors must return standard structured envelopes:
```json
{
  "error": {
    "code": "RESOURCE_NOT_FOUND",
    "message": "Bill with ID 4f5e6a... not found",
    "details": []
  }
}
```
