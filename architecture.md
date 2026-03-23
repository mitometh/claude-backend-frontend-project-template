# System Architecture

## Overview

ShipFlow is a multi-service application for intent-to-ship orchestration. Services have clear boundaries: Frontend handles the UI, Backend owns all business logic and data, Worker executes pipelines on checked-out source code. The `spec/` folder is the single source of truth for API contracts.

**Key constraint:** Worker is API-only. It has no direct access to PostgreSQL or Redis. All state flows through Backend's API.

```
┌─────────────┐       REST        ┌──────────────┐
│   Frontend   │ ──────────────→  │   Backend    │
│  React+Vite  │ ← JSON/camelCase │ FastAPI+Pydantic│
│  port 5173   │                  │  port 8000    │
└─────────────┘                   └──────┬───────┘
                                         │
                              ┌──────────┼──────────┐
                              │          │          │
                         ┌────┴────┐ ┌───┴───┐ ┌───┴────────┐
                         │PostgreSQL│ │ Redis │ │   Worker   │
                         │  :5432   │ │ :6379 │ │ FastAPI    │
                         └─────────┘ └───────┘ │  port 8001 │
                                               └───┬────────┘
                                                   │
                                              ┌────┴────┐
                                              │  Repos  │
                                              │ (files) │
                                              └─────────┘
```

Worker connects to Backend only — never to Postgres or Redis directly.

## Services

| Service | Stack | Port | Purpose |
|---|---|---|---|
| **Frontend** | React 18+, TypeScript, Vite, TailwindCSS v4, XState v5, TanStack Query v5, shadcn/ui | 5173 | UI — domain-driven React app |
| **Backend** | Python 3.12+, FastAPI, Pydantic v2, SQLAlchemy 2.0 (async), Alembic | 8000 | API — Clean/Hexagonal + CQRS. Owns all data and business logic |
| **Worker** | Python 3.12+, FastAPI | 8001 | Pipeline executor — stateless, API-only, runs steps on checked-out source code |
| **PostgreSQL** | PostgreSQL 16 | 5432 | Primary database — accessed by Backend only |
| **Redis** | Redis 7 | 6379 | Cache, pub/sub, task queue (future) — accessed by Backend only |

## How Services Communicate

### Frontend → Backend

- **Protocol:** REST over HTTP
- **Base URL:** `http://localhost:8000/api/v1/`
- **Request format:** JSON, `camelCase` field names
- **Response format:** JSON, `camelCase` field names (Pydantic `alias_generator`)
- **Auth:** Bearer token in `Authorization` header (access token in memory, refresh token in httpOnly cookie)
- **Errors:** RFC 7807-style `{ code, message, details }` envelope
- **Correlation:** `X-Correlation-ID` header on all responses

### Backend ↔ Worker (Async Dispatch + Callback)

Backend and Worker communicate via async dispatch with result callbacks. No synchronous request-response for pipeline execution.

**Dispatch (Backend → Worker):**

```
POST http://worker:8001/executions
Body: { execution context bundle }
Response: 202 Accepted (fire-and-forget)
```

Backend sends a single "execution context" bundle containing everything Worker needs — pipeline definition, step configs, credentials, repo info. Worker never fetches additional state from Backend during execution.

**Result Callbacks (Worker → Backend):**

```
POST http://backend:8000/api/v1/pipelines/{id}/results
Body: { execution_id, step_id, attempt_number, status, output }
```

Worker reports results per step and a final result. Results are idempotent — keyed by `execution_id + step_id + attempt_number`, so retries are safe.

**Heartbeat (Worker → Backend):**

```
PATCH http://backend:8000/api/v1/pipelines/{id}/heartbeat
Interval: every 30 seconds during execution
```

Backend uses heartbeats to detect stalled pipelines.

**Auth:** Service-to-service shared secret (skipped in dev via `SKIP_AUTH=true`).

**Future migration:** Two-way REST will migrate to Redis pub/sub. Because Worker uses a `ResultReporterPort` (hexagonal adapter), this is an adapter swap with no business logic changes.

### Backend → PostgreSQL

- **Driver:** `asyncpg` via SQLAlchemy 2.0 async
- **Migrations:** Alembic
- **Access:** Backend only — no other service connects to Postgres

### Backend → Redis

- **Driver:** `redis-py` (async)
- **Use cases:** Caching, pub/sub, future task queue
- **Access:** Backend only — Worker does not connect to Redis

## Worker Pipeline Executor

Worker is a stateless pipeline executor. It receives an execution context from Backend, runs pipeline steps sequentially on checked-out source code, and reports results back via callbacks.

### Execution Model

```
Backend                          Worker
   │                                │
   │  POST /executions (context)    │
   │ ─────────────────────────────→ │
   │  202 Accepted                  │
   │ ←───────────────────────────── │
   │                                │
   │                           ┌────┴────┐
   │                           │ Step 1  │
   │  POST /results (step 1)   │ execute │
   │ ←──────────────────────── └────┬────┘
   │                           ┌────┴────┐
   │  PATCH /heartbeat         │ Step 2  │
   │ ←──────────────────────── │ execute │
   │  POST /results (step 2)   │         │
   │ ←──────────────────────── └────┬────┘
   │                                │
   │  POST /results (final)         │
   │ ←──────────────────────────── │
```

### Constraints and Patterns

| Aspect | Decision |
|---|---|
| **State** | Stateless. Worker never caches state between executions |
| **Concurrency** | Single pipeline at a time (known constraint). Future: queue + replicas |
| **Timeout** | Hard timeout per step and per pipeline |
| **Heartbeat** | Every 30s. Backend marks execution as stalled if heartbeat stops |
| **Idempotency** | Results keyed by `execution_id + step_id + attempt_number` |
| **Isolation** | All steps run on checked-out source code in `/repos`. Checkout isolation required when concurrent execution is added |
| **Architecture** | Hexagonal — `ResultReporterPort` abstracts result delivery. REST adapter now, Redis adapter later |

## API Contract Layer — `spec/`

The `spec/` folder is the **single source of truth** for all API contracts between services. There is no separate `contracts/` directory.

### How contracts flow:

```
spec/{context}/NNN-{feature}.md    ← BA writes: endpoints, request/response shapes, error codes
       │
       ├──→ Backend reads spec → implements Pydantic schemas + FastAPI endpoints
       │                         → auto-generates OpenAPI at /docs and /openapi.json
       │
       ├──→ Frontend reads spec → implements TypeScript interfaces + API service layer
       │                         → adapters transform API shapes to domain models
       │
       └──→ QA reads spec → writes tests that validate both sides match the spec
```

### Contract rules:

1. **Spec is truth** — if implementation differs from spec, fix the implementation
2. **BA owns specs** — only BA writes/modifies specs
3. **API section in every feature spec** — defines method, path, auth, request, response, errors
4. **Frontend types section** — defines TypeScript interfaces matching API response shapes
5. **Error codes** — defined in spec, implemented identically on both sides
6. **No runtime shared code** — backend and frontend do NOT share code at build time. The spec is the contract, not a shared library.

### OpenAPI as secondary artifact:

FastAPI auto-generates OpenAPI spec at `/docs` and `/openapi.json`. This is a **secondary artifact** derived from Pydantic schemas. The primary contract is always the spec file. If OpenAPI and spec diverge, the spec wins.

Frontend MAY use OpenAPI codegen for TypeScript types as a convenience, but the spec remains authoritative.

## Request Lifecycle

A typical user action flows through the system as follows:

```
User clicks button
       │
       ▼
┌─────────────┐
│   Frontend   │  1. XState machine transitions state
│              │  2. TanStack Query fires API request
│              │  3. Adapter serializes to camelCase JSON
└──────┬──────┘
       │  Authorization: Bearer <access_token>
       ▼
┌─────────────┐
│   Backend    │  4. FastAPI router receives request
│              │  5. Auth middleware validates JWT access token
│              │  6. Mediator dispatches command/query
│              │  7. Use case executes business logic
│              │  8. Repository reads/writes PostgreSQL
│              │  9. Domain events emitted (if any)
└──────┬──────┘
       │  JSON response (camelCase)
       ▼
┌─────────────┐
│   Frontend   │  10. Adapter deserializes response
│              │  11. TanStack Query updates cache
│              │  12. XState machine transitions on success/failure
│              │  13. React re-renders
└─────────────┘
```

**For pipeline execution (async):**

```
User triggers pipeline run
       │
       ▼
Backend creates execution record in DB
       │
       ▼
Backend POSTs execution context to Worker (202 Accepted)
       │
       ▼
Backend returns execution ID to Frontend immediately
       │
       ▼
Frontend polls for status (or WebSocket in future)
       │
Worker executes steps, reports results via callbacks
       │
Backend updates execution record per step result
```

## Security Overview

### Authentication Flow

```
┌──────────┐                    ┌──────────┐
│ Frontend │                    │ Backend  │
└────┬─────┘                    └────┬─────┘
     │  POST /api/v1/auth/login      │
     │ ─────────────────────────────→│
     │                               │  Validates credentials
     │  200 { access_token }         │
     │  Set-Cookie: refresh_token    │
     │   (httpOnly, secure, sameSite)│
     │ ←─────────────────────────────│
     │                               │
     │  Subsequent requests:         │
     │  Authorization: Bearer <AT>   │
     │ ─────────────────────────────→│
     │                               │
     │  POST /api/v1/auth/refresh    │
     │  Cookie: refresh_token        │
     │ ─────────────────────────────→│
     │  200 { access_token }         │
     │ ←─────────────────────────────│
```

| Token | Storage | Lifetime | Purpose |
|---|---|---|---|
| **Access token** | JavaScript memory (not localStorage) | Short-lived | API request authorization |
| **Refresh token** | httpOnly secure cookie | Long-lived | Obtain new access tokens |

### Service-to-Service Auth (Backend ↔ Worker)

- Shared secret passed via environment variable
- Worker includes secret in request headers when calling Backend
- Backend includes secret when dispatching to Worker
- Dev mode: `SKIP_AUTH=true` bypasses service auth

### CORS

- Backend configures allowed origins (Frontend URL only)
- Credentials allowed for cookie-based refresh tokens
- Strict `SameSite` policy on refresh token cookie

## Detailed Architecture

Each service has its own architecture document:

| Document | Scope |
|---|---|
| `backend/architecture.md` | Clean/Hexagonal + CQRS, domain layer, ports/adapters, event system |
| `backend/coding-convention.md` | Python/FastAPI conventions, naming, patterns |
| `frontend/architecture.md` | Domain-driven React, state management, adapter pattern, error handling |
| `frontend/coding-convention.md` | TypeScript/React conventions, naming, patterns |
| `spec/SPEC_GUIDELINE.md` | How to write specs — format, rules, verification checklist |

## Infrastructure

### Development

All services run via Docker Compose. See `docker-compose.yml` for service definitions.

**Hard rule:** All commands run via `docker compose exec` — never on the host machine.

```
docker compose up -d          # Start all services
docker compose ps             # Check status
docker compose logs -f        # Follow all logs
docker compose down           # Stop all services
```

### Production (target)

AWS deployment — architecture TBD as the project matures.
