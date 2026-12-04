# Full Stack Bootstrap AI

## Overview
Full Stack Bootstrap AI is a production‑grade starter kit that combines AI‑assisted development with a modular architecture for rapid creation of scalable micro‑SaaS applications. It enforces spec‑driven development, zero‑hallucination rules, and integrates FastAPI, PostgreSQL, Redis, RabbitMQ on the backend with React, TailwindCSS, React Three Fiber, and Vite on the frontend.

## Tech Stack
- **Backend:** FastAPI, Python 3.11, PostgreSQL, Redis, RabbitMQ, Docker, NGINX
- **Frontend:** React 18, Vite, TailwindCSS, React Three Fiber
- **Infrastructure:** Docker Compose, JWT authentication, REST APIs, CI/CD‑ready configuration

## Architecture & Features
- **Layered Backend:** Controllers → Services → DTOs, adhering to strict separation of concerns.
- **Domain‑Driven Design:** Modular services and reusable business logic.
- **AI‑Guided Development:** Rules, skills, and MCP directories provide real‑time guidance and prevent hallucination.
- **Scalable Infrastructure:** Containerized services, async task processing via RabbitMQ workers, caching with Redis.
- **Developer Experience:** Tailwind utility classes, component‑centric React architecture, Vite hot‑module reload.

## Quick Setup
```bash
# Clone repository
git clone https://github.com/joaosens/fullstack-bootstrap-ai.git
cd fullstack-bootstrap-ai

# Build and start containers
docker compose up --build -d

# Backend (FastAPI) available at http://localhost:8000
# Frontend (Vite) available at http://localhost:5173
```
Add .env variables for JWT secret, database URL, etc., then run migrations with `alembic upgrade head`.