# backend-scaffold

> Scaffold DDD module structure for a new bounded context.

## Usage
```
/backend-scaffold [context]
```

## Input
- BA's approved specs (shared via message)
- Read `backend/architecture.md` for project structure and layer definitions
- Read `backend/coding-convention.md` for naming and patterns
- Existing context modules for reference patterns

## Output Files

Creates the bounded context directory following the structure defined in `backend/architecture.md`.

Scaffold includes:

### API Layer (inbound adapters)
- Router with prefix `/api/v1/{context}`
- Endpoint stubs matching specs (path, method, status code, response model)
- No business logic — delegates to application layer via Mediator
- Pydantic request/response schemas

### Application Layer (use cases)
- Command handlers for write operations
- Query handlers for read operations
- Ports (interfaces) for infrastructure dependencies

### Domain Layer (pure business logic)
- Entity stubs with domain event emission
- Value object stubs with self-validation
- Repository interfaces (ports)
- Domain error definitions
- Domain services (if needed)
- **Zero framework imports** — no FastAPI, SQLAlchemy, or Pydantic

### Infrastructure Layer (outbound adapters)
- ORM models matching spec entity definitions
- Domain ↔ ORM mappers
- Repository implementations
- Unit of Work implementation

## Post-Scaffold
- Register router in app entry point
- Register dependencies in DI container
- Report scaffold location to Coordinator via SendMessage
