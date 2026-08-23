# ADR-005: API Style Selection (REST with OpenAPI / JSON)

## Status
**Accepted**

## Context
LifeOS requires a predictable, widely supported, and easy-to-consume API protocol for communication between the Next.js frontend and the FastAPI backend.

## Decision
We will use a **RESTful API** protocol communicating via **JSON over HTTPS**, structured under versioned namespaces (`/api/v1/...`) and documented with standard **OpenAPI / Swagger** specifications.

- **Resource-Oriented URI Design**: Clear, intuitive REST conventions (`/api/v1/bills`, `/api/v1/expenses`, `/api/v1/reminders`).
- **Standard HTTP Verbs & Status Codes**: Proper usage of `GET`, `POST`, `PUT`/`PATCH`, `DELETE` and semantic HTTP status codes (`200`, `201`, `400`, `401`, `403`, `404`, `422`, `500`).
- **Automated Documentation**: FastAPI automatically produces interactive Swagger UI at `/docs` and OpenAPI JSON schemas for frontend client generation.

## Alternatives Considered
- **GraphQL**: High flexibility for frontend field selection, but adds complexity in caching, authorization middleware, N+1 query solving, and schema overhead for simple CRUD operations.
- **gRPC / Protocol Buffers**: High performance binary protocol, but cumbersome for standard browser-to-backend communication without extra proxy layers (gRPC-Web).
- **tRPC**: Excellent end-to-end TypeScript safety, but tightly couples client and server to a TypeScript/Node runtime, incompatible with our Python FastAPI backend.

## Consequences
### Positive
- Universal compatibility, simple caching, and mature tooling.
- Automatic interactive documentation for engineers and automated tests.
- Low cognitive barrier for web development.

### Negative / Trade-offs
- Occasional over-fetching/under-fetching compared to GraphQL (mitigated via query parameters and specific view schemas).
