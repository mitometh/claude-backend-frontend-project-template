# Backend Coding Convention

## Language & Framework

- Python 3.12+
- FastAPI + Pydantic v2
- SQLAlchemy 2.0 (async)
- Alembic for migrations
- Ruff for lint + format
- Mypy for type checking
- structlog for logging

## Naming

| Element | Convention | Example |
|---|---|---|
| Files | `snake_case.py` | `create_order.py` |
| Classes | `PascalCase` | `OrderService` |
| Functions/methods | `snake_case` | `get_by_id()` |
| Variables | `snake_case` | `order_status` |
| Constants | `UPPER_SNAKE` | `MAX_RETRIES` |
| Enums | `PascalCase` class, `UPPER_SNAKE` values | `OrderStatus.PROCESSING` |
| DB tables | `snake_case`, plural | `order_items` |
| DB columns | `snake_case` | `created_at` |
| API paths | `kebab-case` | `/api/v1/order-items` |
| JSON fields | `camelCase` | `displayName` |
| Env vars | `APP_` prefix, `UPPER_SNAKE` | `APP_DB_URL` |
| Error codes | `{CONTEXT}_{ERROR_NAME}` | `ORDER_NOT_FOUND` |

## File Organization

### Router (`api/router.py`)
- FastAPI router with versioned prefix: `/api/v1/{context}`
- Every endpoint has `response_model=` (required for OpenAPI)
- No business logic — delegate to Mediator
- Pydantic schemas for request/response only

```python
@router.post("", status_code=201, response_model=OrderResponse)
async def create_order(
    body: CreateOrderRequest,
    current_user: User = Depends(get_current_user),
    mediator: Mediator = Depends(get_mediator),
) -> OrderResponse:
    result = await mediator.send(
        CreateOrderCommand(customer_id=current_user.id, items=body.items)
    )
    if result.is_err():
        raise error_to_http(result.error)
    return OrderResponse.from_domain(result.value)
```

### Command/Query Handlers (`application/commands/`, `application/queries/`)
- One file per command/query
- Handler receives command/query dataclass, returns `Result[T, E]`
- Orchestrates domain operations via repositories and UoW

### Domain Entities (`domain/entities/`)
- Pure Python classes — no framework imports
- Emit domain events via `self._events.append()`
- Enforce invariants in methods, not in constructors

### Value Objects (`domain/value_objects/`)
- Immutable (frozen dataclass or `__slots__`)
- Factory method returning `Result` for user-input construction. Direct `__init__` for internal/DB reconstruction.
- Equality by value, not by reference

### Repository Implementations (`infrastructure/repositories.py`)
- Implement domain repository interfaces
- Use SQLAlchemy async session
- Map between domain entities and ORM models via mappers

---

## Dependency Injection

### Container Factory

The DI container (`app/container.py`) registers all dependencies. Use a class-based container that builds the dependency graph at startup.

```python
# app/container.py
from dataclasses import dataclass
from sqlalchemy.ext.asyncio import AsyncSession, async_sessionmaker

@dataclass
class Container:
    """Application dependency container. Built once at startup."""
    session_factory: async_sessionmaker[AsyncSession]
    event_bus: EventBus

    # Repositories — created per-request via factories
    def order_repo(self, session: AsyncSession) -> OrderRepository:
        return SqlOrderRepository(session)

    def order_uow(self, session: AsyncSession) -> OrderUnitOfWork:
        return SqlOrderUnitOfWork(session, self.event_bus)

    # Handlers — wired with dependencies
    def create_order_handler(self, session: AsyncSession) -> CreateOrderHandler:
        return CreateOrderHandler(
            repo=self.order_repo(session),
            uow=self.order_uow(session),
        )

# Middleware registration at startup
mediator = container.mediator(session)
mediator.use(LoggingMiddleware())
mediator.use(AuthorizationMiddleware())
```

### Per-Request Scope with Depends()

Wire the container into FastAPI via dependency functions in `shared_kernel/api/dependencies.py`.

```python
# shared_kernel/api/dependencies.py
from fastapi import Depends, Request

def get_container(request: Request) -> Container:
    return request.app.state.container

async def get_session(
    container: Container = Depends(get_container),
) -> AsyncGenerator[AsyncSession, None]:
    async with container.session_factory() as session:
        yield session

def get_mediator(
    session: AsyncSession = Depends(get_session),
    container: Container = Depends(get_container),
) -> Mediator:
    return Mediator(container, session)
```

### Test Overrides via dependency_overrides

Override DI at the app level for integration tests. For unit tests, inject fakes directly into handlers.

```python
# Integration test — override at app level
@pytest.fixture
def app_with_overrides(test_session_factory, fake_event_bus):
    app = create_app(test_settings)
    test_container = Container(
        session_factory=test_session_factory,
        event_bus=fake_event_bus,
    )
    app.dependency_overrides[get_container] = lambda: test_container
    return app

# Unit test — inject fakes directly into handler
handler = CreateOrderHandler(
    repo=FakeOrderRepository(),
    uow=FakeUnitOfWork(),
)
result = await handler.handle(command)
```

### Scope Rules

| Scope | When | Examples |
|---|---|---|
| **Singleton** | Stateless, thread-safe, expensive to create | `Container`, `EventBus`, `session_factory` |
| **Per-request** | Holds request state, DB session | `AsyncSession`, repositories, UoW, handlers |
| **Transient** | Stateless, cheap, no shared state needed | Value objects, mappers, specification objects |

### Anti-Patterns

```python
# WRONG — service locator (hides dependencies)
class CreateOrderHandler:
    def __init__(self, container: Container):
        self._repo = container.order_repo()  # hidden dependency

# WRONG — global container access
from app.container import container  # Do not do this
repo = container.order_repo(session)

# CORRECT — explicit constructor injection
class CreateOrderHandler:
    def __init__(self, repo: OrderRepository, uow: UnitOfWork):
        self._repo = repo
        self._uow = uow
```

---

## Async/Await Conventions

### Rules

1. **All route handlers are `async def`** — no exceptions.
2. **All repository methods are `async def`** — they use async sessions.
3. **Domain layer is sync** — pure logic, no I/O, no `async`.
4. **Never use `run_in_executor`** unless wrapping a blocking C library.

### Async Session Lifecycle

Sessions are scoped to a single request via `Depends(get_session)`. Never store sessions in instance variables that outlive a request.

```python
# CORRECT — session per request
async def get_session(container: Container = Depends(get_container)):
    async with container.session_factory() as session:
        yield session

# WRONG — session shared across requests
class MyService:
    def __init__(self, session: AsyncSession):
        self.session = session  # Dangerous if singleton
```

### TaskGroup for Concurrent Operations

Use `asyncio.TaskGroup` when multiple independent async operations can run in parallel. All tasks in a group share structured cancellation — if one fails, the others are cancelled.

```python
async def enrich_order(self, order: Order) -> EnrichedOrder:
    async with asyncio.TaskGroup() as tg:
        customer_task = tg.create_task(self._customer_gateway.get(order.customer_id))
        products_task = tg.create_task(self._product_gateway.get_many(order.product_ids))

    return EnrichedOrder(
        order=order,
        customer=customer_task.result(),
        products=products_task.result(),
    )
```

When NOT to use: do not use TaskGroup for operations that must be sequential (e.g., save then commit) or operations within the same DB session (SQLAlchemy sessions are not concurrent-safe).

### Timeout Handling

Always set timeouts on external calls to prevent hanging requests.

```python
import asyncio

async def call_external_service(self, payload: dict) -> Result[Response, AppError]:
    try:
        result = await asyncio.wait_for(
            self._http_client.post("/api/endpoint", json=payload),
            timeout=5.0,
        )
        return Ok(result)
    except asyncio.TimeoutError:
        return Err(AppError(code="INFRA_TIMEOUT", message="External service timed out"))
```

### Async Generators

Use async generators for streaming results or yielding items from paginated external sources.

```python
async def stream_large_export(self, spec: object) -> AsyncGenerator[Order, None]:
    cursor = None
    while True:
        batch = await self._repo.find_by_spec(spec, limit=100, cursor=cursor)
        if not batch:
            break
        for order in batch:
            yield order
        cursor = encode_cursor(batch[-1].created_at, batch[-1].id)
```

### Async Context Managers for UoW

```python
class SqlAlchemyUnitOfWork:
    def __init__(self, session: AsyncSession, event_bus: EventBus):
        self._session = session
        self._event_bus = event_bus

    async def __aenter__(self) -> "SqlAlchemyUnitOfWork":
        return self

    async def __aexit__(self, exc_type, exc_val, exc_tb) -> None:
        if exc_type:
            await self._session.rollback()
        # Rollback is automatic via __aexit__ — no manual rollback API exposed.

    async def commit(self) -> None:
        await self._session.commit()
        await self._event_bus.publish(self._collect_events())
```

### When Sync Is Acceptable

- Domain entity methods (pure logic, no I/O)
- Value object construction and validation
- Pydantic model validators
- Utility functions (hashing, encoding, formatting)
- Synchronous mappers between domain and ORM models

---

## Logging Conventions

### Setup — structlog with JSON Output

```python
# app/logging.py
import structlog

def configure_logging() -> None:
    structlog.configure(
        processors=[
            structlog.contextvars.merge_contextvars,
            structlog.processors.add_log_level,
            structlog.processors.TimeStamper(fmt="iso"),
            structlog.processors.StackInfoRenderer(),
            structlog.processors.format_exc_info,
            structlog.processors.JSONRenderer(),
        ],
        wrapper_class=structlog.make_filtering_bound_logger(logging.INFO),
        context_class=dict,
        logger_factory=structlog.PrintLoggerFactory(),
    )
```

### Logger Per Module

Create one logger per module using `structlog.get_logger()`. Bind context-specific fields at creation time.

```python
# In each module
logger = structlog.get_logger(__name__)

# In handler — bind contextual fields for the operation
async def handle(self, command: CreateOrderCommand) -> Result:
    log = logger.bind(command="CreateOrder", customer_id=command.customer_id)
    log.info("command_received")
    ...
    log.info("command_completed", order_id=order.id)
```

### Performance Logging

Log slow operations with duration and a threshold warning.

```python
import time

SLOW_QUERY_THRESHOLD_MS = 200

async def find_by_spec(self, spec: object) -> list[Order]:
    start = time.monotonic()
    result = await self._session.execute(stmt)
    duration_ms = (time.monotonic() - start) * 1000

    if duration_ms > SLOW_QUERY_THRESHOLD_MS:
        logger.warning("slow_query", duration_ms=round(duration_ms, 2), spec=type(spec).__name__)
    else:
        logger.debug("query_executed", duration_ms=round(duration_ms, 2))

    return [OrderMapper.to_domain(row) for row in result.scalars()]
```

### Log Levels

| Level | When |
|---|---|
| `DEBUG` | Internal state for troubleshooting. Never in production. |
| `INFO` | Business-meaningful events: order created, payment processed, user registered. |
| `WARNING` | Recoverable problems: retry attempted, rate limit approaching, slow query, deprecated API call. |
| `ERROR` | Failures that need attention: DB connection lost, external service down, unhandled domain error. |

### Correlation ID Injection

Inject a correlation ID into every request via middleware. All log entries within that request share the ID.

```python
# shared_kernel/api/middleware.py
import uuid
import structlog

class CorrelationIdMiddleware:
    async def __call__(self, request: Request, call_next):
        correlation_id = request.headers.get("X-Correlation-ID", str(uuid.uuid4()))
        structlog.contextvars.clear_contextvars()
        structlog.contextvars.bind_contextvars(correlation_id=correlation_id)
        response = await call_next(request)
        response.headers["X-Correlation-ID"] = correlation_id
        return response
```

### Sensitive Data Masking

Never log: passwords, tokens, secrets, full email addresses, API keys.

```python
# Use a masking processor
def mask_sensitive(_, __, event_dict: dict) -> dict:
    for key in ("password", "token", "secret", "api_key", "authorization"):
        if key in event_dict:
            event_dict[key] = "***MASKED***"
    return event_dict
```

### What to Log at Each Layer

| Layer | Log |
|---|---|
| **Router** | Request received (method, path, user_id). Response status. |
| **Application** | Command/query dispatched. Result (success/failure code). Duration. |
| **Infrastructure** | External calls (service, duration). DB query slow warnings (>200ms). |
| **Domain** | Nothing. Domain is pure — no logging. |

---

## Configuration Management

### Pydantic Settings

```python
# app/config.py
from pydantic_settings import BaseSettings
from pydantic import Field, PostgresDsn, SecretStr

class Settings(BaseSettings):
    model_config = ConfigDict(env_prefix="APP_")

    # Database
    db_url: PostgresDsn = Field(..., description="PostgreSQL connection string")
    db_pool_size: int = Field(default=10)
    db_pool_overflow: int = Field(default=5)

    # Auth
    jwt_secret: SecretStr = Field(..., description="JWT signing secret")
    jwt_expiry_minutes: int = Field(default=60)
    token_refresh_window_minutes: int = Field(default=10)

    # App
    debug: bool = Field(default=False)
    log_level: str = Field(default="INFO")
    cors_origins: list[str] = Field(default=["http://localhost:3000"])
    environment: str = Field(default="development")  # development | staging | production
```

### Multi-Environment Configuration

Use the `APP_` prefix for all env vars. Environment-specific values are set in `.env` files or container orchestration, never in code.

```bash
# .env.development
APP_DB_URL=postgresql+asyncpg://user:pass@db:5432/app_dev
APP_DEBUG=true
APP_LOG_LEVEL=DEBUG

# .env.staging
APP_DB_URL=postgresql+asyncpg://user:pass@db:5432/app_staging
APP_DEBUG=false
APP_LOG_LEVEL=INFO

# .env.production
APP_DB_URL=postgresql+asyncpg://user:pass@db:5432/app_prod
APP_DEBUG=false
APP_LOG_LEVEL=WARNING
```

### Feature Flags

Simple boolean feature flags via environment variables. For complex feature management, use a dedicated service.

```python
class Settings(BaseSettings):
    model_config = ConfigDict(env_prefix="APP_")

    # Feature flags
    feature_bulk_orders: bool = Field(default=False)
    feature_export_csv: bool = Field(default=False)

# Usage in handler
if not self._settings.feature_bulk_orders:
    return Err(AppError(code="FEATURE_DISABLED", message="Bulk orders not enabled"))
```

### Startup Validation

The app must fail fast on invalid configuration. Validate settings before creating the container.

```python
# app/main.py
def create_app() -> FastAPI:
    try:
        settings = Settings()
    except ValidationError as e:
        print(f"FATAL: Invalid configuration:\n{e}")
        sys.exit(1)

    container = Container(settings)
    app = FastAPI(debug=settings.debug)
    app.state.container = container
    app.state.settings = settings
    return app
```

### Secret Handling

- Secrets come from environment variables only — never committed to code.
- In production, inject from AWS Secrets Manager or similar.
- Use `SecretStr` from Pydantic for secrets that should not appear in logs/repr:

```python
from pydantic import SecretStr

class Settings(BaseSettings):
    jwt_secret: SecretStr = Field(...)

# Access the actual value:
settings.jwt_secret.get_secret_value()
```

### Config Access Pattern — Injection, Not Global

```python
# CORRECT — inject settings
def create_app(settings: Settings) -> FastAPI:
    app = FastAPI(debug=settings.debug)
    app.state.settings = settings
    return app

# In dependencies:
def get_settings(request: Request) -> Settings:
    return request.app.state.settings

# WRONG — global import
from app.config import settings  # Do not do this
```

---

## Authentication / Authorization Patterns

### Current User Dependency

```python
# shared_kernel/api/auth.py
from fastapi import Depends, HTTPException, status
from fastapi.security import HTTPBearer, HTTPAuthorizationCredentials

bearer_scheme = HTTPBearer()

async def get_current_user(
    credentials: HTTPAuthorizationCredentials = Depends(bearer_scheme),
    session: AsyncSession = Depends(get_session),
    settings: Settings = Depends(get_settings),
) -> User:
    payload = decode_jwt(credentials.credentials, settings.jwt_secret)
    if payload is None:
        raise HTTPException(status_code=status.HTTP_401_UNAUTHORIZED)
    user = await UserRepository(session).get_by_id(payload["sub"])
    if user is None:
        raise HTTPException(status_code=status.HTTP_401_UNAUTHORIZED)
    return user
```

### Permission-Based Guards

Use dependency factories for permission checks. Compose guards for endpoints requiring multiple permissions.

```python
def require_permission(*permissions: str):
    """Guard that checks user has ALL listed permissions."""
    async def guard(user: User = Depends(get_current_user)) -> User:
        missing = [p for p in permissions if p not in user.permissions]
        if missing:
            raise HTTPException(
                status_code=status.HTTP_403_FORBIDDEN,
                detail=f"Missing permissions: {', '.join(missing)}",
            )
        return user
    return guard

# Usage in router
@router.delete("/{id}", status_code=204)
async def delete_order(
    id: UUID,
    user: User = Depends(require_permission("orders:delete")),
    mediator: Mediator = Depends(get_mediator),
) -> None:
    ...
```

### Scoped Auth — Resource Ownership

For checking ownership or context-specific permissions, handle in the command handler and return a domain error. The handler has access to both the authenticated user and the resource.

```python
# In handler
async def handle(self, command: UpdateOrderCommand) -> Result[Order, OrderError]:
    order = await self._repo.find_by_id(command.order_id)
    if order is None:
        return Err(OrderErrors.not_found(command.order_id))

    # Resource-level authorization
    if order.customer_id != command.user_id and not command.is_admin:
        return Err(OrderErrors.not_owner(command.user_id, command.order_id))

    return order.update(command.changes)
```

### Token Refresh

Clients should refresh tokens before expiry. The refresh window is configurable. Refresh tokens are single-use — issuing a new access token invalidates the previous refresh token.

```python
@router.post("/auth/refresh", response_model=TokenResponse)
async def refresh_token(
    body: RefreshTokenRequest,
    mediator: Mediator = Depends(get_mediator),
) -> TokenResponse:
    result = await mediator.send(
        RefreshTokenCommand(refresh_token=body.refresh_token)
    )
    if result.is_err():
        raise error_to_http(result.error)
    return TokenResponse(
        access_token=result.value.access_token,
        refresh_token=result.value.refresh_token,
        expires_in=result.value.expires_in,
    )
```

---

## Health Check Convention

### Required Endpoints

Every deployment must expose `GET /health` (liveness) and `GET /health/ready` (readiness). Both are unauthenticated.

```python
# app/main.py
@app.get("/health")
async def liveness() -> dict:
    return {"status": "alive"}

@app.get("/health/ready", response_model=HealthResponse)
async def readiness(
    session: AsyncSession = Depends(get_session),
) -> HealthResponse:
    checks = {}

    # Database
    try:
        await session.execute(text("SELECT 1"))
        checks["database"] = "ok"
    except Exception:
        checks["database"] = "unavailable"

    status = "healthy" if all(v == "ok" for v in checks.values()) else "degraded"
    if status == "degraded":
        raise HTTPException(status_code=503, detail={"status": status, "checks": checks})
    return HealthResponse(status=status, checks=checks)
```

### Response Format

```json
{
  "status": "healthy",
  "checks": {
    "database": "ok"
  }
}
```

`status` values: `"healthy"` (all checks pass) or `"degraded"` (one or more checks fail). Return HTTP 200 for healthy, 503 for degraded.

---

## Error Handling

### Result[T, E] Usage

Domain and application layers return `Result[T, E]` — never raise exceptions for expected failures.

```python
# shared_kernel/domain/result.py
from __future__ import annotations
from dataclasses import dataclass
from typing import Generic, TypeVar, Union

T = TypeVar("T")
E = TypeVar("E")

@dataclass(frozen=True)
class Ok(Generic[T]):
    value: T
    def is_ok(self) -> bool: return True
    def is_err(self) -> bool: return False

@dataclass(frozen=True)
class Err(Generic[E]):
    error: E
    def is_ok(self) -> bool: return False
    def is_err(self) -> bool: return True

Result = Union[Ok[T], Err[E]]
```

### Result Chaining — Multi-Step Example

Chain multiple Result-returning operations without nested if-checks.

```python
async def handle(self, command: PlaceOrderCommand) -> Result[Order, AppError]:
    async with self._uow:
        # Step 1: Create the order
        order_result = Order.create(command.customer_id, command.items)
        if order_result.is_err():
            return order_result

        # Step 2: Validate inventory
        stock_result = await self._inventory_gateway.reserve(order_result.value.items)
        if stock_result.is_err():
            return stock_result.map_err(lambda e: OrderErrors.insufficient_stock(e.product_id))

        # Step 3: Process payment
        payment_result = await self._payment_gateway.charge(
            customer_id=command.customer_id,
            amount=order_result.value.total,
        )
        if payment_result.is_err():
            await self._inventory_gateway.release(order_result.value.items)  # compensate
            return payment_result.map_err(lambda e: OrderErrors.payment_failed(str(e)))

        # Step 4: Save and commit
        await self._uow.orders.save(order_result.value)
        await self._uow.commit()
        return order_result
```

### Error Aggregation for Batch Operations

When processing multiple items, collect all errors rather than failing on the first one.

```python
async def handle(self, command: BulkCreateProductsCommand) -> Result[BulkResult, AppError]:
    successes: list[Product] = []
    errors: list[dict] = []

    for item in command.products:
        result = Product.create(name=item.name, sku=item.sku, price=item.price)
        if result.is_err():
            errors.append({"sku": item.sku, "error": result.error.code})
        else:
            successes.append(result.value)

    if errors and not successes:
        return Err(AppError(
            code="BULK_ALL_FAILED",
            message=f"All {len(errors)} items failed",
            details={"errors": errors},
        ))

    async with self._uow:
        for product in successes:
            await self._uow.products.save(product)
        await self._uow.commit()

    return Ok(BulkResult(created=len(successes), failed=len(errors), errors=errors))
```

### Infrastructure Error Wrapping

Catch infrastructure exceptions at the boundary and wrap them into Result values.

```python
# infrastructure/gateways.py
class HttpPaymentGateway:
    async def charge(self, customer_id: str, amount: Decimal) -> Result[PaymentConfirmation, AppError]:
        try:
            response = await asyncio.wait_for(
                self._client.post("/charge", json={"customer": customer_id, "amount": str(amount)}),
                timeout=5.0,
            )
            if response.status_code != 200:
                return Err(AppError(code="PAYMENT_REJECTED", message=response.json()["error"]))
            return Ok(PaymentConfirmation(**response.json()))
        except asyncio.TimeoutError:
            return Err(AppError(code="PAYMENT_TIMEOUT", message="Payment service timed out"))
        except httpx.ConnectError:
            return Err(AppError(code="PAYMENT_UNAVAILABLE", message="Payment service unreachable"))
```

### Error Type Hierarchy

```python
# shared_kernel/errors/base.py
from dataclasses import dataclass

@dataclass(frozen=True)
class AppError:
    code: str
    message: str
    details: dict | None = None

    def to_dict(self) -> dict:
        return {
            "code": self.code,
            "message": self.message,
            "details": self.details or {},
        }

# Context-specific errors
# {context}/domain/errors.py
class OrderErrors:
    @staticmethod
    def not_found(order_id: UUID) -> AppError:
        return AppError(
            code="ORDER_NOT_FOUND",
            message=f"Order {order_id} not found",
        )

    @staticmethod
    def duplicate_reference(reference: str) -> AppError:
        return AppError(
            code="ORDER_DUPLICATE_REFERENCE",
            message=f"Order with reference '{reference}' already exists",
        )

    @staticmethod
    def not_owner(user_id: UUID, order_id: UUID) -> AppError:
        return AppError(
            code="ORDER_NOT_OWNER",
            message="You do not own this order",
        )
```

### Domain Error to HTTP Mapping

The router layer is the only place that converts `Result` errors to HTTP exceptions. The mapper lives in the API layer — domain errors never know about HTTP.

```python
# api/error_mapper.py — lives in API layer, NOT domain
from fastapi import HTTPException

ERROR_STATUS_MAP: dict[str, int] = {
    "NOT_FOUND": 404,
    "DUPLICATE": 409,
    "CONFLICT": 409,
    "NOT_OWNER": 403,
    "FORBIDDEN": 403,
    "INSUFFICIENT": 400,
    "INVALID": 400,
}

def error_to_http(error: AppError) -> HTTPException:
    """Map domain error to HTTP exception. Domain errors never know about HTTP."""
    status = 400
    for keyword, code in ERROR_STATUS_MAP.items():
        if keyword in error.code:
            status = code
            break
    return HTTPException(status_code=status, detail=error.to_dict())

# In router
result = await mediator.send(command)
if result.is_err():
    raise error_to_http(result.error)
return ResponseSchema.from_domain(result.value)
```

### Validation Error Format

FastAPI/Pydantic validation errors (422) follow the standard format:

```json
{
  "detail": [
    {
      "loc": ["body", "title"],
      "msg": "Field required",
      "type": "missing"
    }
  ]
}
```

### Error Response Examples

```json
// 404
{ "detail": { "code": "ORDER_NOT_FOUND", "message": "Order abc-123 not found", "details": {} } }

// 409
{ "detail": { "code": "ORDER_DUPLICATE_REFERENCE", "message": "Order with reference 'ref-001' already exists", "details": {} } }

// 403
{ "detail": { "code": "ORDER_NOT_OWNER", "message": "You do not own this order", "details": {} } }
```

---

## Pydantic v2 Patterns

### ConfigDict for camelCase Alias

All API schemas use `camelCase` in JSON, `snake_case` in Python:

```python
from pydantic import BaseModel, ConfigDict

class ApiSchema(BaseModel):
    """Base for all API request/response schemas."""
    model_config = ConfigDict(
        populate_by_name=True,
        alias_generator=to_camel,
        from_attributes=True,
    )

def to_camel(s: str) -> str:
    parts = s.split("_")
    return parts[0] + "".join(w.capitalize() for w in parts[1:])

# Usage
class OrderResponse(ApiSchema):
    order_id: UUID
    display_name: str
    created_at: datetime

# Serializes to: {"orderId": "...", "displayName": "...", "createdAt": "..."}
```

### Validators

```python
from pydantic import field_validator, model_validator

class CreateOrderRequest(ApiSchema):
    customer_id: UUID
    items: list[OrderItemRequest]

    @field_validator("items")
    @classmethod
    def items_not_empty(cls, v: list) -> list:
        if not v:
            raise ValueError("Order must have at least one item")
        return v

    @model_validator(mode="after")
    def validate_unique_products(self) -> "CreateOrderRequest":
        product_ids = [item.product_id for item in self.items]
        if len(product_ids) != len(set(product_ids)):
            raise ValueError("Duplicate products in order")
        return self
```

### Discriminated Unions

```python
from typing import Annotated, Literal, Union
from pydantic import Field

class EmailNotification(ApiSchema):
    type: Literal["email"] = "email"
    recipient: str

class SlackNotification(ApiSchema):
    type: Literal["slack"] = "slack"
    channel: str

Notification = Annotated[
    Union[EmailNotification, SlackNotification],
    Field(discriminator="type"),
]
```

### Forbidden v1 Patterns

Do NOT use any of these deprecated patterns:

```python
# WRONG — Pydantic v1
class Model(BaseModel):
    class Config:          # Use model_config = ConfigDict(...) instead
        ...

    @validator("field")    # Use @field_validator instead
    ...

    @root_validator        # Use @model_validator instead
    ...

    .dict()                # Use .model_dump() instead
    .json()                # Use .model_dump_json() instead
    .parse_obj()           # Use .model_validate() instead
```

---

## SQLAlchemy 2.0 Patterns

### select() API — Not .query()

Always use the `select()` statement API. Never use the legacy `session.query()`.

```python
from sqlalchemy import select
from sqlalchemy.ext.asyncio import AsyncSession

# CORRECT — 2.0 style
stmt = select(OrderModel).where(OrderModel.id == order_id)
result = await session.execute(stmt)
row = result.scalar_one_or_none()

# WRONG — legacy 1.x style
row = session.query(OrderModel).filter_by(id=order_id).first()
```

### Eager Loading

```python
from sqlalchemy.orm import selectinload, joinedload

# selectinload — for collections (emits a second SELECT ... IN (...))
stmt = (
    select(OrderModel)
    .where(OrderModel.id == order_id)
    .options(selectinload(OrderModel.items))
)

# joinedload — for single references (emits a JOIN)
stmt = (
    select(OrderItemModel)
    .where(OrderItemModel.id == item_id)
    .options(joinedload(OrderItemModel.product))
)
```

### Async Session Management

```python
from sqlalchemy.ext.asyncio import create_async_engine, async_sessionmaker

engine = create_async_engine(
    settings.db_url,
    pool_size=settings.db_pool_size,
    max_overflow=settings.db_pool_overflow,
    echo=settings.debug,
)

SessionFactory = async_sessionmaker(engine, expire_on_commit=False)
```

`expire_on_commit=False` is required for async — prevents lazy loads after commit which fail in async context.

### Relationship Patterns

```python
from sqlalchemy.orm import Mapped, mapped_column, relationship
from sqlalchemy import ForeignKey

class OrderModel(Base):
    __tablename__ = "orders"

    id: Mapped[UUID] = mapped_column(primary_key=True)
    customer_id: Mapped[UUID] = mapped_column(ForeignKey("customers.id"), index=True)
    created_at: Mapped[datetime] = mapped_column(server_default=func.now())

    # One-to-many
    items: Mapped[list["OrderItemModel"]] = relationship(
        back_populates="order", lazy="raise"
    )

class OrderItemModel(Base):
    __tablename__ = "order_items"

    id: Mapped[UUID] = mapped_column(primary_key=True)
    order_id: Mapped[UUID] = mapped_column(ForeignKey("orders.id"), index=True)
    product_id: Mapped[UUID] = mapped_column(ForeignKey("products.id"), index=True)
    quantity: Mapped[int] = mapped_column()

    # Many-to-one
    order: Mapped["OrderModel"] = relationship(
        back_populates="items", lazy="raise"
    )
```

Use `lazy="raise"` to prevent accidental lazy loads in async — forces explicit eager loading.

---

## Testing Conventions

### Test Naming

`test_{what}_{scenario}_{expected}`

```
test_create_order_valid_input_returns_created
test_create_order_empty_items_returns_validation_error
test_get_order_not_found_returns_404
```

### Test Organization

```
tests/
├── conftest.py                    # Shared fixtures: app, client, db session
├── unit/
│   └── {context}/
│       ├── conftest.py            # Context-specific fakes/factories
│       ├── test_commands.py       # Command handler tests
│       └── test_domain.py         # Entity/value object tests
├── integration/
│   └── {context}/
│       ├── conftest.py            # DB fixtures, test data
│       └── test_api.py            # Full endpoint tests
```

### Fixture Hierarchy — Session vs Function Scope

```python
# tests/conftest.py — session-scoped (shared across all tests in session)
@pytest.fixture(scope="session")
async def engine() -> AsyncGenerator[AsyncEngine, None]:
    engine = create_async_engine(test_settings.db_url)
    async with engine.begin() as conn:
        await conn.run_sync(Base.metadata.create_all)
    yield engine
    async with engine.begin() as conn:
        await conn.run_sync(Base.metadata.drop_all)
    await engine.dispose()

# tests/conftest.py — function-scoped (fresh per test)
@pytest.fixture
async def db_session(engine: AsyncEngine) -> AsyncGenerator[AsyncSession, None]:
    async with engine.connect() as conn:
        trans = await conn.begin()
        session = AsyncSession(bind=conn, expire_on_commit=False)
        yield session
        await trans.rollback()
        await session.close()

@pytest.fixture
async def app(db_session: AsyncSession) -> FastAPI:
    application = create_app(test_settings)
    application.dependency_overrides[get_session] = lambda: db_session
    return application

@pytest.fixture
async def client(app: FastAPI) -> AsyncGenerator[AsyncClient, None]:
    async with AsyncClient(
        transport=ASGITransport(app=app),
        base_url="http://test",
    ) as c:
        yield c
```

### Factory Pattern

Use factories to create test entities with sensible defaults. Override only what matters for the test.

```python
# tests/unit/{context}/conftest.py
class OrderFactory:
    @staticmethod
    def create(
        id: UUID | None = None,
        customer_id: UUID | None = None,
        status: OrderStatus = OrderStatus.PENDING,
        items: list[OrderItem] | None = None,
    ) -> Order:
        return Order(
            id=id or uuid4(),
            customer_id=customer_id or uuid4(),
            status=status,
            items=items or [OrderItemFactory.create()],
        )

class OrderItemFactory:
    @staticmethod
    def create(
        product_id: UUID | None = None,
        quantity: int = 1,
        unit_price: Decimal = Decimal("10.00"),
    ) -> OrderItem:
        return OrderItem(
            product_id=product_id or uuid4(),
            quantity=quantity,
            unit_price=unit_price,
        )
```

### Mocking Gateway Ports

Mock gateway ports (ACL interfaces) in unit tests to isolate the handler from external contexts.

```python
class FakeInventoryGateway:
    """In-memory fake for unit testing."""
    def __init__(self, available: bool = True):
        self._available = available
        self.reserve_calls: list = []

    async def check_availability(self, product_id: str) -> bool:
        return self._available

    async def reserve(self, items: list) -> Result[None, AppError]:
        self.reserve_calls.append(items)
        if not self._available:
            return Err(AppError(code="STOCK_UNAVAILABLE", message="Out of stock"))
        return Ok(None)

# Usage in test
handler = CreateOrderCommandHandler(
    uow=FakeUnitOfWork(),
    inventory_gateway=FakeInventoryGateway(available=False),
)
result = await handler.handle(command)
assert result.is_err()
assert result.error.code == "ORDER_INSUFFICIENT_STOCK"
```

### Test DB Lifecycle

Each integration test runs in a transaction that is rolled back after the test. No cleanup needed.

```python
# tests/conftest.py
@pytest.fixture
async def db_session(engine: AsyncEngine) -> AsyncGenerator[AsyncSession, None]:
    async with engine.connect() as conn:
        trans = await conn.begin()
        session = AsyncSession(bind=conn, expire_on_commit=False)
        yield session
        await trans.rollback()
        await session.close()
```

### Snapshot Testing for API Responses

Use snapshot testing to lock down API response structure. Regenerate snapshots when the schema intentionally changes.

```python
@pytest.mark.asyncio
async def test_get_order_response_structure(client: AsyncClient, snapshot) -> None:
    # Seed a known order
    response = await client.get(f"/api/v1/orders/{known_order_id}")
    assert response.status_code == 200

    # Snapshot the response shape (ignoring dynamic fields)
    body = response.json()
    body.pop("createdAt")  # dynamic
    body.pop("orderId")    # dynamic
    assert body == snapshot
```

### pytest-asyncio Patterns

```python
import pytest

# All async tests use this marker
@pytest.mark.asyncio
async def test_create_order_valid_input_returns_created(
    client: AsyncClient,
) -> None:
    response = await client.post(
        "/api/v1/orders",
        json={"customerId": "cust-1", "items": [{"productId": "prod-1", "quantity": 2}]},
    )
    assert response.status_code == 201
    assert "orderId" in response.json()
```

Configure in `pyproject.toml`:

```toml
[tool.pytest.ini_options]
asyncio_mode = "auto"
```

### Repository Mocking with AsyncMock

```python
from unittest.mock import AsyncMock

@pytest.fixture
def mock_repo() -> AsyncMock:
    repo = AsyncMock(spec=OrderRepository)
    repo.find_by_id.return_value = OrderFactory.create()
    repo.find_by_reference.return_value = None  # No duplicate
    return repo

@pytest.mark.asyncio
async def test_create_order_duplicate_reference_returns_conflict(
    mock_repo: AsyncMock,
) -> None:
    mock_repo.find_by_reference.return_value = OrderFactory.create(reference="ref-1")
    handler = CreateOrderHandler(repo=mock_repo, uow=FakeUnitOfWork())

    result = await handler.handle(CreateOrderCommand(reference="ref-1", items=[...]))

    assert result.is_err()
    assert result.error.code == "ORDER_DUPLICATE_REFERENCE"
```

### Parametrize for Multiple Scenarios

```python
@pytest.mark.parametrize(
    "quantity,expected_error",
    [
        (0, "ORDER_INVALID_QUANTITY"),
        (-1, "ORDER_INVALID_QUANTITY"),
        (10001, "ORDER_EXCEEDS_LIMIT"),
    ],
)
@pytest.mark.asyncio
async def test_create_order_invalid_quantity(
    quantity: int, expected_error: str, client: AsyncClient
) -> None:
    response = await client.post(
        "/api/v1/orders",
        json={"customerId": "cust-1", "items": [{"productId": "prod-1", "quantity": quantity}]},
    )
    assert response.json()["code"] == expected_error
```

---

## API Conventions

### RESTful Endpoints

```
GET    /api/v1/{context}          # List (paginated)
POST   /api/v1/{context}          # Create
GET    /api/v1/{context}/{id}     # Get by ID
PUT    /api/v1/{context}/{id}     # Full update
PATCH  /api/v1/{context}/{id}     # Partial update
DELETE /api/v1/{context}/{id}     # Delete
```

### Status Codes

| Code | When |
|---|---|
| `200` | Successful GET, PUT, PATCH |
| `201` | Successful POST (resource created) |
| `204` | Successful DELETE (no body) |
| `400` | Bad request (malformed input) |
| `401` | Unauthorized (no/invalid token) |
| `403` | Forbidden (valid token, insufficient permissions) |
| `404` | Resource not found |
| `409` | Conflict (duplicate, state violation) |
| `422` | Validation error (Pydantic) |

### Pagination — Cursor-Based

```python
# Response schema
class PaginatedResponse(ApiSchema, Generic[T]):
    items: list[T]
    next_cursor: str | None = None
    has_more: bool = False

# Query params
class PaginationParams(BaseModel):
    limit: int = Field(default=20, ge=1, le=100)
    cursor: str | None = None
```

Cursor encoding: Base64-encode the last item's sort key(s). Decode in the query handler.

```python
import base64, json

def encode_cursor(created_at: datetime, id: UUID) -> str:
    payload = {"created_at": created_at.isoformat(), "id": str(id)}
    return base64.urlsafe_b64encode(json.dumps(payload).encode()).decode()

def decode_cursor(cursor: str) -> dict:
    return json.loads(base64.urlsafe_b64decode(cursor.encode()).decode())
```

### Sorting and Filtering Parameters

Use query parameters for sorting and filtering. Define allowed fields explicitly to prevent SQL injection.

```python
class ListOrdersParams(BaseModel):
    sort_by: Literal["created_at", "total", "status"] = "created_at"
    sort_order: Literal["asc", "desc"] = "desc"
    status: OrderStatus | None = None
    customer_id: UUID | None = None
    min_total: Decimal | None = None

SORT_COLUMNS = {
    "created_at": OrderModel.created_at,
    "total": OrderModel.total,
    "status": OrderModel.status,
}

# In repository
def _apply_sorting(self, stmt, sort_by: str, sort_order: str):
    column = SORT_COLUMNS[sort_by]
    return stmt.order_by(column.desc() if sort_order == "desc" else column.asc())
```

### Bulk Operations

Bulk endpoints accept a list and return per-item results. Use a dedicated path to distinguish from single-resource operations.

```python
@router.post("/bulk", status_code=200, response_model=BulkOrderResponse)
async def bulk_create_orders(
    body: BulkCreateOrdersRequest,
    mediator: Mediator = Depends(get_mediator),
) -> BulkOrderResponse:
    """Create multiple orders in a single request. Max 100 items."""
    result = await mediator.send(BulkCreateOrdersCommand(orders=body.orders))
    if result.is_err():
        raise error_to_http(result.error)
    return BulkOrderResponse.from_domain(result.value)

class BulkCreateOrdersRequest(ApiSchema):
    orders: list[CreateOrderRequest] = Field(..., max_length=100)

class BulkOrderResponse(ApiSchema):
    created: int
    failed: int
    errors: list[BulkItemError] = []
```

### File Upload Convention

Use `UploadFile` for file uploads. Validate file size and type before processing.

```python
@router.post("/{order_id}/attachments", status_code=201, response_model=AttachmentResponse)
async def upload_attachment(
    order_id: UUID,
    file: UploadFile,
    current_user: User = Depends(get_current_user),
    mediator: Mediator = Depends(get_mediator),
) -> AttachmentResponse:
    """Upload a file attachment to an order."""
    if file.size and file.size > 10 * 1024 * 1024:  # 10MB limit
        raise HTTPException(status_code=413, detail="File too large (max 10MB)")

    allowed_types = {"application/pdf", "image/png", "image/jpeg"}
    if file.content_type not in allowed_types:
        raise HTTPException(status_code=415, detail=f"Unsupported file type: {file.content_type}")

    content = await file.read()
    result = await mediator.send(
        UploadAttachmentCommand(order_id=order_id, filename=file.filename, content=content)
    )
    if result.is_err():
        raise error_to_http(result.error)
    return AttachmentResponse.from_domain(result.value)
```

### API Versioning Strategy

- Version in URL path: `/api/v1/`, `/api/v2/`
- Within a version, maintain backward compatibility
- Deprecate endpoints with a `Deprecation` header before removal
- No breaking changes within a version — add new fields as optional

### OpenAPI Documentation Requirements

- Every endpoint has `response_model=` on the decorator
- Every endpoint has a docstring (becomes the operation summary)
- Use `tags=["Context"]` on routers for grouping
- Include `responses=` for error status codes:

```python
@router.post(
    "",
    status_code=201,
    response_model=OrderResponse,
    responses={
        409: {"description": "Order with this reference already exists"},
    },
)
async def create_order(...):
    """Create a new order."""
    ...
```

---

## Database & Migrations

### Schema Rules

- Alembic for all schema changes — never modify DB manually
- Migration naming: `{NNN}_{description}.py` (e.g., `001_initial_tables.py`)
- Always add indexes for foreign keys and frequently queried columns
- Use UUID for primary keys
- Timestamps: `created_at`, `updated_at` on every table

### Reversible Migrations

Every migration must have both `upgrade()` and `downgrade()`. If a migration is truly irreversible, `downgrade()` should raise:

```python
def upgrade() -> None:
    op.add_column("orders", sa.Column("priority", sa.Integer(), nullable=True))

def downgrade() -> None:
    op.drop_column("orders", "priority")
```

### Zero-Downtime Migration Strategies — Expand Then Contract

For schema changes that affect running code, use the expand-then-contract pattern across multiple deployments.

```
Deploy 1 (Expand): Add new column as nullable, code reads old column
Deploy 2 (Migrate): Backfill new column, code reads both columns
Deploy 3 (Contract): Make new column NOT NULL, drop old column, code reads new column only
```

```python
# Migration 1 — Expand: add new column (nullable)
def upgrade() -> None:
    op.add_column("orders", sa.Column("reference_code", sa.String(50), nullable=True))

# Migration 2 — Backfill (separate data migration)
def upgrade() -> None:
    op.execute("UPDATE orders SET reference_code = 'REF-' || id WHERE reference_code IS NULL")

# Migration 3 — Contract: make NOT NULL, add unique constraint
def upgrade() -> None:
    op.alter_column("orders", "reference_code", nullable=False)
    op.create_unique_constraint("uq_orders_reference_code", "orders", ["reference_code"])
```

### Large Table Patterns

For tables with millions of rows, use batched operations to avoid long locks.

```python
# Batched backfill — process in chunks to avoid locking the whole table
def upgrade() -> None:
    conn = op.get_bind()
    while True:
        result = conn.execute(
            text("""
                UPDATE orders SET reference_code = 'REF-' || id
                WHERE reference_code IS NULL
                LIMIT 1000
            """)
        )
        if result.rowcount == 0:
            break
```

### Data vs Schema Migrations

Keep data migrations separate from schema migrations. Never mix DDL and DML in the same migration file.

```python
# Schema migration: 003_add_status_column.py
def upgrade() -> None:
    op.add_column("orders", sa.Column("status", sa.String(20), nullable=True))

# Data migration: 004_backfill_status.py
def upgrade() -> None:
    op.execute("UPDATE orders SET status = 'PENDING' WHERE status IS NULL")

# Schema migration: 005_make_status_not_null.py
def upgrade() -> None:
    op.alter_column("orders", "status", nullable=False)
```

### Migration Testing

Test migrations in CI by running the full upgrade/downgrade cycle:

```bash
docker compose exec backend alembic upgrade head      # Apply all
docker compose exec backend alembic downgrade base     # Revert all
docker compose exec backend alembic upgrade head       # Re-apply all
```

---

## Docker Development

### Volume Mount for Hot Reload

The `docker-compose.yml` mounts the source code and uses `--reload`:

```yaml
backend:
  command: uvicorn app.main:app --host 0.0.0.0 --port 8000 --reload
  volumes:
    - ./backend:/app
    # Exclude virtual env and cache from mount
    - /app/.venv
    - /app/__pycache__
  environment:
    - APP_DEBUG=true
```

Changes to Python files automatically restart the server. The volume exclusions prevent host-side artifacts from conflicting with container dependencies.

### Debugpy Attachment

Attach a debugger by exposing the debug port and conditionally starting `debugpy`:

```yaml
backend:
  ports:
    - "8000:8000"
    - "5678:5678"  # debugpy — only expose in development
```

```python
# Add to main.py for debug mode only
if settings.debug:
    import debugpy
    debugpy.listen(("0.0.0.0", 5678))
    # Do NOT call debugpy.wait_for_client() — it blocks startup
```

VS Code launch configuration:

```json
{
    "name": "Attach to Backend",
    "type": "debugpy",
    "request": "attach",
    "connect": {"host": "localhost", "port": 5678},
    "pathMappings": [{"localRoot": "${workspaceFolder}/backend", "remoteRoot": "/app"}]
}
```

### Compose Healthcheck

```yaml
backend:
  healthcheck:
    test: ["CMD", "curl", "-f", "http://localhost:8000/health"]
    interval: 10s
    timeout: 5s
    retries: 3
    start_period: 10s

db:
  healthcheck:
    test: ["CMD-SHELL", "pg_isready -U postgres"]
    interval: 5s
    timeout: 3s
    retries: 5

backend:
  depends_on:
    db:
      condition: service_healthy
```

The `depends_on` with `service_healthy` ensures the backend waits for the database to be ready before starting.

---

## Import Rules

- Domain MUST NOT import from `api/`, `application/`, or `infrastructure/`
- Application MUST NOT import from `api/` or `infrastructure/` (only ports)
- Context MUST NOT import from another context — use shared kernel or gateway ports
- Shared kernel is the only allowed cross-context import

```
Allowed:
  inbound adapters → application → domain
  inbound adapters → shared_kernel
  infrastructure → domain (implements ports)

Forbidden:
  domain → infrastructure
  domain → inbound adapters
  application → infrastructure (except via ports)
  context_a → context_b
```

Workers follow the same dependency rules as HTTP routers.

---

## Code Review Checklist

Backend reviewers check every item. All must pass.

### Architecture & Boundaries
- [ ] No domain imports from `api/`, `application/`, or `infrastructure/`
- [ ] No cross-context imports (only shared kernel)
- [ ] Business logic in domain/application, not in routers
- [ ] DB access in infrastructure only
- [ ] Router delegates to Mediator, never calls services directly

### Error Handling
- [ ] Domain operations return `Result[T, E]`, not exceptions
- [ ] Error codes follow `{CONTEXT}_{ERROR_NAME}` format
- [ ] Router converts `Result.error` to HTTP via `error_to_http()` mapper
- [ ] No bare `except:` — always catch specific exceptions
- [ ] Infrastructure errors wrapped into Result at boundary

### Data & Types
- [ ] All endpoints have `response_model=`
- [ ] Pydantic v2 patterns (no v1 `class Config`, no `.dict()`, no `@validator`)
- [ ] SQLAlchemy 2.0 `select()` API (no `.query()`)
- [ ] `lazy="raise"` on all relationships
- [ ] `expire_on_commit=False` on async sessions

### Performance
- [ ] No N+1 queries — eager loading used where needed (`selectinload`, `joinedload`)
- [ ] Indexes on foreign keys and frequently filtered columns
- [ ] Bulk operations use batched inserts/updates, not loops
- [ ] Pagination on all list endpoints (no unbounded queries)
- [ ] Slow query logging enabled (>200ms threshold)

### Security
- [ ] Auth dependency on all non-public endpoints
- [ ] Resource-level authorization checked in handler
- [ ] No secrets in code or logs
- [ ] Input validated via Pydantic schemas
- [ ] File upload size and type validated
- [ ] SQL injection prevented (parameterized queries only)

### Observability
- [ ] Structured logging with `structlog` at appropriate levels
- [ ] Correlation ID propagated through all layers
- [ ] Command/query handlers log entry and exit with duration
- [ ] External service calls logged with duration
- [ ] Sensitive data masked in logs (passwords, tokens, API keys)

### Testing
- [ ] Unit tests for every command/query handler
- [ ] Integration tests for every endpoint
- [ ] Test names follow `test_{what}_{scenario}_{expected}`
- [ ] Tests use factories, not raw constructors
- [ ] No `time.sleep()` in tests
- [ ] Gateway ports mocked in unit tests

### Conventions
- [ ] Naming follows the convention table
- [ ] All route handlers are `async def`
- [ ] Migrations are reversible
- [ ] `APP_` prefix on all env vars

---

## Docker Commands

```bash
docker compose exec backend pytest tests/                          # All tests
docker compose exec backend pytest tests/ -k "test_name"           # Specific test
docker compose exec backend python -m ruff check backend/          # Lint
docker compose exec backend python -m ruff format backend/         # Format
docker compose exec backend python -m mypy backend/                # Type check
docker compose exec backend alembic upgrade head                   # Run migrations
docker compose exec backend alembic downgrade -1                   # Revert last migration
docker compose exec backend alembic history                        # Migration history
```
