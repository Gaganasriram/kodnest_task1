# KodNestCareers

Full-stack career platform with modular, event-driven architecture.

## Tech Stack

- **Frontend:** Next.js (TypeScript)
- **Backend:** FastAPI (Python)
- **Database:** PostgreSQL
- **Cache:** Redis
- **Queue:** RabbitMQ
- **Workers:** Celery
- **Containerization:** Docker
- **CI/CD:** GitHub Actions

## Project Structure

- `frontend/` — Next.js application
- `backend/` — FastAPI application (domain modules: jobs, resume, readiness, notification, profile)
- `workers/` — Celery workers (ingestion, scoring, notifications, pdf_generation, scheduler)
- `infra/` — Docker, Kubernetes, Nginx, monitoring
- `scripts/` — Utility scripts
- `docs/` — Documentation
- `tests/` — Integration and E2E tests

## Getting Started

Copy `.env.example` to `.env` and configure environment variables.
