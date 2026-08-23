# ADR-002: Backend Framework Selection (Python / FastAPI)

## Status
**Accepted**

## Context
The LifeOS backend must support high-concurrency asynchronous API operations, strict data validation, seamless integration with relational (PostgreSQL) and document (MongoDB) databases, and first-class compatibility with future Python-based AI/LLM libraries (LangChain, LlamaIndex, OpenAI/Gemini SDKs, PyMuPDF, OCR tooling).

## Decision
We will use **Python (3.11+)** with the **FastAPI** web framework.

- **FastAPI**: Asynchronous web framework built on Starlette and Pydantic, delivering near-Go/NodeJS performance benchmarks.
- **Automatic OpenAPI / Swagger**: Native schema generation for client SDKs and interactive testing.
- **Pydantic**: Robust runtime data validation, serialization, and settings management.
- **Python AI Ecosystem**: Direct access to state-of-the-art AI, OCR, machine learning, and document processing libraries without multi-language IPC overhead.

## Alternatives Considered
- **Node.js / Express or NestJS**: Excellent for general web APIs, but requires bridging or microservices when introducing advanced Python AI/data pipelines later in the roadmap.
- **Django / Django REST Framework**: Comprehensive 'batteries-included' framework, but heavier, more opinionated toward single-database ORM, and slower for pure async API microservices.
- **Go / Gin or Fiber**: Extremely fast execution and small memory footprint, but lacks the rich AI/ML ecosystem needed for LifeOS roadmap phases 3 and 4.

## Consequences
### Positive
- Unified language for both web API services and future AI/RAG capabilities.
- Declarative type hints and automated request validation via Pydantic.
- High developer velocity and interactive API documentation out of the box.

### Negative / Trade-offs
- Python CPU-bound tasks require asynchronous task queues (e.g., Celery / ARQ) or background worker threads to avoid blocking the event loop.
