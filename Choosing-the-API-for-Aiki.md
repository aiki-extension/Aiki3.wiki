## 1. Motivation
 
As the project grows, certain features require server-side logic, data persistence and authentication that cannot or should not live within the browser extension itself. The goal of this research is to select a lightweight backend API framework.
 
The key constraint is that the backend must be deployable by the team with minimal operational overhead.
 
Two candidates were prototyped and evaluated:
 
- **FastAPI**: a Python-based async web framework
- **Fastify**: a Node.js web framework built for performance
---
 
## 2. Framework Overview
 
### 2.1 FastAPI
 
FastAPI is a modern Python web framework designed for building APIs quickly, with automatic OpenAPI documentation generation and type validation via Pydantic. It uses Python's async/await syntax and runs on Uvicorn (ASGI Server).
 
Using FastAPI would result in the following stack:
 
| Technology | Role |
|---|---|
| FastAPI | HTTP API framework |
| SQLModel | ORM — database queries and model definitions |
| Alembic | Database migrations |
| PostgreSQL | Relational database |
| psycopg2 | PostgreSQL driver |
| python-jose | JWT creation and verification |
| bcrypt | Password hashing |
 
**Strengths:**
- Automatic interactive API documentation with Swagger UI and ReDoc
- Strong typing via Pydantic models, which catches errors at request validation time
- Large community and mature ecosystem, offering documentation and easy help
**Weaknesses:**
- Requires Python runtime, which adds environment mismatch with the JavaScript codebase
- Two separate toolchains (npm for extension, pip + virtualenv for backend)
- Alembic migration workflow is separate from model definitions, adding cognitive overhead
- Slower cold start compared to Node.js for lightweight use cases
---
 
### 2.2 Fastify
 
Fastify is a high-performance Node.js web framework with a focus on low overhead and a plugin-based architecture. It is written in JavaScript but has TypeScript support. It is one of the fastest Node.js HTTP frameworks available, benchmarked to handle significantly more requests per second than FastAPI.
 
Using Fastify would result in the following stack:
 
| Technology | Role |
|---|---|
| Fastify | HTTP API framework |
| Prisma 7 | ORM — database queries and migrations (unified) |
| PostgreSQL | Relational database |
| pg (via Prisma adapter) | PostgreSQL driver |
| @fastify/jwt | JWT authentication plugin |
| bcrypt | Password hashing |
| @fastify/swagger + swagger-ui | Auto-generated API documentation |
 
**Strengths:**
- Same language ecosystem (TypeScript/JavaScript) as the extension
- Prisma unifies schema definition, migrations, and the client in a single tool
- Plugin architecture keeps code modular and testable
- Great raw throughput — one of the fastest Node.js HTTP frameworks
- Native TypeScript support with strong type inference
- Prisma Studio provides a visual database browser (`npx prisma studio`)
**Weaknesses:**
- Smaller community than FastAPI, though growing
- The schema-first Prisma approach requires regenerating the client after model changes
---
 
## 3. Comparison
 
| Criteria | FastAPI | Fastify | Winner |
|---|---|---|---|
| Language alignment with extension | Python (separate runtime) | TypeScript (same ecosystem) | Fastify |
| Toolchain complexity | pip + venv (two chains) | npm (single chain) | Fastify |
| ORM & Migrations | SQLModel + Alembic (split tools) | Prisma (schema, migrate and client) | Fastify |
| Performance (req/sec) | ~3,800 req/sec | ~16,000 req/sec | Fastify |
| Type Safety | Pydantic (runtime validation) | TypeScript + Prisma (compile + runtime) | Tie |
| API Docs | Built-in Swagger + ReDoc | @fastify/swagger plugin | Tie |
| Auth support | python-jose + bcrypt | @fastify/jwt + bcrypt | Tie |
| Community & Ecosystem | Very large (Python) | Large, growing (Node) | FastAPI |
| Deployment simplicity | Requires Python runtime | Node.js (already on dev machines) | Fastify |
 
---
 
## 4. Architecture
 
The following describes the communication flow between the Aiki browser extension and the Fastify backend. Both the extension and backend share a RESTful HTTP interface.
 
### 4.1 Component Overview
 
| Component | Technology | Responsibility |
|---|---|---|
| Aiki Extension (Chrome/Firefox) | JavaScript / Svelte | User-facing UI. Sends HTTP requests to backend |
| Fastify API Server | Node.js / TypeScript | Routes, auth middleware, business logic |
| Prisma ORM | TypeScript | Type-safe DB access layer |
| PostgreSQL | SQL | Persistent data store |
| JWT Module (@fastify/jwt) | TypeScript | Issues and verifies access tokens |
 
---
 
## 5. Decision
 
**Selected framework: Fastify (Node.js / TypeScript)**
 
After evaluating both frameworks against the project requirements, Fastify is the choice for the extension backend. The decision is driven by the following primary factors:
 
- **Unified language ecosystem**: The Aiki extension is a JavaScript/Svelte extension. Using TypeScript for the backend means developers share one language and one toolchain. There is no context-switching between Python and JavaScript, no separate virtual environments, and no separate dependency management systems.
- **Prisma as a single source of truth**: Prisma handles schema definition, migration generation, migration application, and client generation in one tool. The FastAPI prototype required SQLModel for models and Alembic as a separate migration tool, with occasional drift between the two. Prisma eliminates this.
- **Performance**: Fastify is benchmarked as one of the fastest Node.js HTTP frameworks, with low per-request overhead. For a browser extension backend with potentially many lightweight calls, this efficiency matters.
- **Plugin architecture**: Fastify's hooks and plugin system (`preHandler` for auth, `@fastify/swagger` for docs, `@fastify/jwt` for tokens) keep each concern isolated. This makes the codebase more maintainable as the project grows.
- **Deployment simplicity**: Node.js is already installed on every developer machine. Adding a Python runtime solely for the backend would increase onboarding friction unnecessarily.