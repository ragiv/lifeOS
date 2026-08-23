# LifeOS — Infrastructure & Deployment Strategy

This directory documents deployment topologies, Docker container configurations, environment promotion workflows, and cloud infrastructure architecture.

## Deployment Target Topology (Future Cloud Milestone)
- **Frontend**: Containerized Next.js or Vercel / Cloud Run.
- **Backend**: Containerized FastAPI deployed via Docker on managed container platforms (Cloud Run / ECS / K8s).
- **PostgreSQL**: Managed relational database service (Cloud SQL / RDS / Supabase).
- **MongoDB**: Managed document database service (MongoDB Atlas).
- **CI/CD**: GitHub Actions workflows for automated build, test, and release delivery.
