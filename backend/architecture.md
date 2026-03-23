# Backend Software Architecture

## 1. Architecture Style — Clean/Hexagonal

Clean/Hexagonal Architecture isolates business logic from frameworks, databases, and transport. The domain is the center; everything else is a plugin.

### Layer Diagram

```
┌─────────────────────────────────────────────┐
│             Inbound Adapters                │  ← HTTP routers + Background workers
│            (framework-dependent)            │
├─────────────────────────────────────────────┤
│              Application Layer              │  ← Use cases, orchestration
│         (commands, queries, ports)           │
├─────────────────────────────────────────────┤
│               Domain Layer                  │  ← Pure business logic
│     (entities, value objects, events)       │  ← ZERO framework imports
├─────────────────────────────────────────────┤
│           Infrastructure Layer              │  ← Outbound adapters (DB, APIs, queues)
│            (framework-dependent)            │
└─────────────────────────────────────────────┘
```

### Dependency Rule

Dependencies point **inward only**:

```
inbound adapters → application → domain ← infrastructure
```

- **Domain** depends on nothing. Pure Python only.
- **Application** depends on domain. Defines ports (interfaces) that infrastructure implements.
- **Infrastructure** depends on domain + application. Implements ports using frameworks (SQLAlchemy, HTTP clients, etc.).
- **Inbound Adapters** (API routers, background workers) depend on application. Translate HTTP requests or background tasks into commands/queries via Mediator. Workers follow the same pattern as API routers — they are peers in the inbound adapter layer.

Infrastructure implements interfaces defined in the application layer — it depends on domain/application, but domain/application never depend on infrastructure.

---

## 2. CQRS Pattern

Command/Query Responsibility Segregation separates write and read paths. A Mediator dispatches commands and queries to their respective handlers.

### When to Use

- **Command** — any operation that changes state (create, update, delete). Returns `Result[T, E]`. Runs inside a Unit of Work.
- **Query** — any operation that reads state. Returns `Result[T, E]`. No side effects, no UoW required.

### Command Flow

```
Router
  → Mediator.send(CreateOrderCommand)
    → CreateOrderCommandHandler
      → Domain entity (enforce invariants, emit events)
      → Repository.save(entity)
      → UnitOfWork.commit()
      → Event bus flushes domain events
    → Result[Order, DomainError]
  → API response or HTTP error
```

### Query Flow

```
Router
  → Mediator.send(GetOrderQuery)
    → GetOrderQueryHandler
      → Repository.find(...) or read-optimized query
    → Result[OrderReadModel, DomainError]
  → API response or HTTP error
```

### Mediator

The Mediator is a dispatcher, not a service locator. It maps each command/query type to exactly one handler. Routers never call handlers directly.

```python
# Registration (in container setup)
mediator.register(CreateOrderCommand, CreateOrderCommandHandler)
mediator.register(GetOrderQuery, GetOrderQueryHandler)

# Dispatch (in router)
result = await mediator.send(CreateOrderCommand(customer_id="cust-1", items=items))
```

### How DI Integrates with Mediator

The Mediator resolves handlers through the DI container, not by constructing them directly. At startup, command/query types are registered with factory functions that the container provides. At dispatch time, the Mediator calls the factory to get a fully-wired handler instance.

```python
class Mediator:
    def __init__(self, container: Container, session: AsyncSession):
        self._handlers: dict[type, Callable] = {}
        self._container = container
        self._session = session

    def register(self, command_type: type, handler_factory: Callable) -> None:
        self._handlers[command_type] = handler_factory

    async def send(self, command: Command) -> Result:
        factory = self._handlers[type(command)]
        handler = factory(self._session)  # per-request handler with injected session
        return await handler.handle(command)
```

### Mediator Pipeline

The Mediator supports middleware for cross-cutting concerns (logging, authorization, validation) via a pipeline that wraps handler execution.

```python
class Middleware(Protocol):
    async def __call__(self, command: Command, next: Callable) -> Result: ...

class Mediator:
    def __init__(self):
        self._handlers: dict[type, Callable] = {}
        self._pipeline: list[Middleware] = []

    def use(self, middleware: Middleware) -> None:
        self._pipeline.append(middleware)

    async def send(self, command: Command) -> Result:
        factory = self._handlers[type(command)]
        handler = factory(self._session)

        async def invoke(cmd: Command) -> Result:
            return await handler.handle(cmd)

        chain = invoke
        for mw in reversed(self._pipeline):
            prev = chain
            async def make_next(m=mw, n=prev):
                return lambda cmd: m(cmd, n)
            chain = await make_next()

        return await chain(command)
```

```python
# Example middleware
class LoggingMiddleware:
    async def __call__(self, command: Command, next: Callable) -> Result:
        logger.info("command_started", command_type=type(command).__name__)
        result = await next(command)
        logger.info("command_completed", success=result.is_ok())
        return result

class AuthorizationMiddleware:
    async def __call__(self, command: Command, next: Callable) -> Result:
        if hasattr(command, 'actor_id'):
            # Check permissions before handler executes
            pass
        return await next(command)

# Registration at startup
mediator.use(LoggingMiddleware())
mediator.use(AuthorizationMiddleware())
```

---

## 3. Domain-Driven Design Principles

### Aggregates and Entities

An **aggregate** is a cluster of domain objects treated as a single unit for data changes. The **aggregate root** is the only entry point for modifications.

- Aggregates enforce invariants across their boundary.
- External references to an aggregate use its root ID only.
- One aggregate per transaction.

An **entity** has identity (an ID) and lifecycle. Equality is by identity, not by value.

```python
class Order:
    """Aggregate root."""
    def __init__(self, id: OrderId, customer_id: CustomerId):
        self.id = id
        self.customer_id = customer_id
        self._items: list[OrderItem] = []
        self._events: list[DomainEvent] = []

    def add_item(self, product_id: ProductId, quantity: int) -> Result[None, OrderError]:
        if quantity <= 0:
            return Err(OrderError.invalid_quantity())
        self._items.append(OrderItem(product_id, quantity))
        self._events.append(ItemAdded(order_id=self.id, product_id=product_id))
        return Ok(None)
```

### AggregateRoot Base Class

```python
# shared_kernel/domain/aggregate.py
class AggregateRoot:
    def __init__(self):
        self._events: list[DomainEvent] = []

    def _record(self, event: DomainEvent) -> None:
        self._events.append(event)

    def collect_events(self) -> list[DomainEvent]:
        events = list(self._events)
        self._events.clear()
        return events
```

All aggregates extend `AggregateRoot` from the shared kernel. This provides consistent event collection without reimplementing it per entity.

### Value Objects

**Value objects** have no identity. They are immutable and equal by value. They self-validate on construction.

```python
@dataclass(frozen=True)
class EmailAddress:
    value: str

    @staticmethod
    def create(raw: str) -> Result["EmailAddress", DomainValidationError]:
        if "@" not in raw:
            return Err(DomainValidationError.invalid_email(raw))
        return Ok(EmailAddress(value=raw))
```

Value objects use factory methods returning `Result` for construction from user input. Direct `__init__` is used only by internal code (e.g., mappers reconstructing from DB) where the value is already validated.

Use value objects for: IDs (typed wrappers around UUID), measurements, money, email addresses, slugs — anything defined by its attributes rather than identity.

### Domain Events

Domain events record that something meaningful happened. Entities emit events; the infrastructure event bus dispatches them after commit.

- Events are **past tense** named: `OrderCreated`, `PaymentProcessed`.
- Events are **immutable data** — no behavior.
- Events enable **cross-context communication** without import coupling.

```python
@dataclass(frozen=True)
class OrderCreated(DomainEvent):
    order_id: str
    customer_id: str
    occurred_at: datetime
```

### Repository Pattern — Ports vs Adapters

The **domain** defines repository interfaces (ports):

```python
# domain/repositories.py — port (no framework imports)
class OrderRepository(Protocol):
    async def find_by_id(self, id: OrderId) -> Order | None: ...
    async def save(self, order: Order) -> None: ...
```

The **infrastructure** implements them (adapters):

```python
# infrastructure/repositories.py — adapter (SQLAlchemy, ORM, etc.)
class SqlOrderRepository:
    def __init__(self, session: AsyncSession):
        self._session = session

    async def find_by_id(self, id: OrderId) -> Order | None:
        orm_obj = await self._session.get(OrderModel, str(id))
        return OrderMapper.to_domain(orm_obj) if orm_obj else None

    async def save(self, order: Order) -> None:
        orm_obj = OrderMapper.to_orm(order)
        self._session.add(orm_obj)
```

### Domain Services vs Application Services

| | Domain Service | Application Service (Handler) |
|---|---|---|
| **Lives in** | `domain/services.py` | `application/commands/` or `application/queries/` |
| **Contains** | Business logic that doesn't belong to a single entity | Use case orchestration |
| **Dependencies** | Other domain objects only | Repositories, UoW, ports, domain services |
| **Framework imports** | None | None (uses ports) |
| **Example** | Pricing calculation across multiple entities | "Create order" flow: validate → build entity → save → commit |

### Invariant Enforcement

Invariants are enforced **inside domain entities**, not in application or API layers. Entity methods return `Result` when an operation can fail, preventing invalid state from ever existing.

```python
def change_status(self, new_status: Status) -> Result[None, StatusError]:
    if not self._is_valid_transition(self.status, new_status):
        return Err(StatusError.invalid_transition(self.status, new_status))
    self.status = new_status
    self._events.append(StatusChanged(entity_id=self.id, new_status=new_status))
    return Ok(None)
```

### Domain Layer Purity

The domain layer has **zero framework imports** — no FastAPI, no SQLAlchemy, no Pydantic, no third-party libraries. This ensures:

- Domain logic is **testable** without infrastructure.
- Domain logic is **portable** — framework changes don't touch business rules.
- Domain logic is **readable** — pure Python, no decorators or magic.

The only imports allowed in domain are: standard library, other domain-layer code, and shared kernel domain types.

---

## 4. Result[T, E] Pattern

### Why Result Over Exceptions

Exceptions are invisible control flow. `Result[T, E]` makes success/failure **explicit in the type signature**, forcing callers to handle both paths.

- Domain errors are **values**, not exceptions.
- The compiler (mypy) enforces handling.
- No hidden `try/except` chains.

### Chaining Operations

Result supports functional chaining to compose multi-step operations without nested if-checks.

```python
# and_then — chain operations that return Result (flatmap)
def and_then(self, fn: Callable[[T], Result[U, E]]) -> Result[U, E]:
    if self.is_err():
        return self
    return fn(self.value)

# map — transform the success value
def map(self, fn: Callable[[T], U]) -> Result[U, E]:
    if self.is_err():
        return self
    return Ok(fn(self.value))

# map_err — transform the error value
def map_err(self, fn: Callable[[E], F]) -> Result[T, F]:
    if self.is_ok():
        return self
    return Err(fn(self.error))
```

### Full Vertical Flow — Domain to Router

A complete example showing Result flowing from domain through handler to router:

```python
# domain/entities/order.py
class Order:
    @staticmethod
    def create(customer_id: CustomerId, items: list[OrderItem]) -> Result["Order", OrderError]:
        if not items:
            return Err(OrderErrors.empty_order())
        order = Order(id=OrderId.generate(), customer_id=customer_id)
        for item in items:
            result = order.add_item(item.product_id, item.quantity)
            if result.is_err():
                return result
        order._events.append(OrderCreated(order_id=order.id, customer_id=customer_id))
        return Ok(order)

# application/commands/create_order.py
class CreateOrderCommandHandler:
    async def handle(self, command: CreateOrderCommand) -> Result[Order, OrderError]:
        async with self._uow:
            result = (
                Order.create(command.customer_id, command.items)
                .and_then(lambda order: self._check_stock(order))
                .and_then(lambda order: self._save(order))
            )
            if result.is_ok():
                await self._uow.commit()
            return result

    async def _check_stock(self, order: Order) -> Result[Order, OrderError]:
        available = await self._inventory_gateway.check_availability(order)
        if not available:
            return Err(OrderErrors.insufficient_stock())
        return Ok(order)

    async def _save(self, order: Order) -> Result[Order, OrderError]:
        await self._uow.orders.save(order)
        return Ok(order)

# api/router.py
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

### When Exceptions ARE Acceptable

Use exceptions only at infrastructure boundaries — where you cannot predict or enumerate all failure modes. Catch them as close to the boundary as possible and convert to `Result`.

```python
# infrastructure/repositories.py — catch at infrastructure boundary
class SqlOrderRepository:
    async def save(self, order: Order) -> Result[None, AppError]:
        try:
            orm_obj = OrderMapper.to_orm(order)
            self._session.add(orm_obj)
            await self._session.flush()
            return Ok(None)
        except IntegrityError:
            return Err(OrderErrors.duplicate_order(order.id))
        except OperationalError as e:
            # Infrastructure failure — log and wrap
            logger.error("database_error", error=str(e))
            return Err(AppError(code="INFRA_DB_ERROR", message="Database unavailable", status_code=503))
```

Do NOT use exceptions for: domain validation, business rule violations, expected not-found cases, or permission checks.

### Error Type Hierarchy

```
AppError (shared kernel base)
├── DomainError               — business rule violations
│   ├── NotFoundError         — entity not found
│   ├── ConflictError         — duplicate / already exists
│   ├── DomainValidationError — domain validation failure (named to avoid collision with Pydantic's ValidationError)
│   └── ForbiddenError        — insufficient permissions (domain-level)
└── InfraError                — infrastructure failures (DB, network, etc.)
```

Domain errors do NOT know about HTTP. They are pure domain concepts with no framework dependencies.

Each error carries:
- `code: str` — machine-readable, format `{CONTEXT}_{ERROR}` (e.g., `ORDER_NOT_FOUND`)
- `message: str` — human-readable description
- `details: dict` — optional structured data
- `to_dict() -> dict` — framework-free serialization

### Error-to-HTTP Mapping (API Layer)

The API layer is responsible for mapping domain errors to HTTP responses. Domain errors never reference HTTP concepts.

```python
# api/error_mapper.py — lives in API layer, NOT domain
def error_to_http(error: DomainError) -> HTTPException:
    status_map: dict[type, int] = {
        NotFoundError: 404,
        ConflictError: 409,
        DomainValidationError: 400,
        ForbiddenError: 403,
    }
    status = status_map.get(type(error), 400)
    return HTTPException(status_code=status, detail=error.to_dict())
```

---

## 5. Unit of Work Pattern

Unit of Work manages transaction boundaries and event flushing for command operations.

### Transaction Boundaries

One command = one transaction. The UoW wraps the entire command handler execution.

```python
class UnitOfWork(Protocol):
    async def __aenter__(self) -> Self: ...
    async def __aexit__(self, *args) -> None: ...
    async def commit(self) -> None: ...
```

Rollback is handled automatically by `__aexit__` when the context exits without `commit()`. No manual rollback API is exposed to prevent misuse.

### Session Ownership and Lifecycle

The UoW owns the database session for the duration of a command. The session is created when the UoW enters its context, and released when it exits.

```
Request arrives
  → Depends(get_session) creates AsyncSession
  → Session passed to UoW constructor
  → Handler calls `async with self._uow:`
    → UoW.__aenter__: begins transaction
    → Handler performs operations via repositories (sharing same session)
    → UoW.commit(): flushes session, commits transaction, dispatches events
  → UoW.__aexit__: rolls back if uncommitted, closes cleanly
  → Session returned to pool by Depends() cleanup
```

### Nested UoW Prevention

A command handler gets exactly one UoW. Nesting UoW blocks causes overlapping transactions, partial commits, and event ordering bugs. If a handler needs to call another command, dispatch it through the Mediator as a separate command — never nest `async with uow` blocks.

```python
# WRONG — nested UoW
async def handle(self, command: CreateOrderCommand) -> Result:
    async with self._uow:
        order = Order.create(...)
        await self._uow.orders.save(order.value)
        async with self._uow:  # NEVER do this — overlapping transaction
            await self._uow.commit()

# CORRECT — one UoW per command, dispatch sub-commands via Mediator
async def handle(self, command: CreateOrderCommand) -> Result:
    async with self._uow:
        order = Order.create(...)
        await self._uow.orders.save(order.value)
        await self._uow.commit()
    # If follow-up work is needed, emit a domain event or dispatch a new command
```

### Error Scenarios

| Scenario | Behavior |
|---|---|
| **Handler returns Err** | UoW context exits without commit. `__aexit__` rolls back the transaction. No events dispatched. |
| **Exception in handler** | UoW catches via `__aexit__`, rolls back. Exception propagates to middleware. |
| **Partial commit** | Impossible by design — commit is all-or-nothing within a single transaction. |
| **Connection loss during commit** | SQLAlchemy raises `OperationalError`. UoW rollback may fail (connection gone). Middleware catches, logs with correlation ID, returns 503. |
| **Event dispatch failure after commit** | DB changes are committed. Failed events are logged for retry. Consider an outbox table for guaranteed delivery. |

### Event Flushing After Commit

Domain events are collected on entities during the transaction. After successful commit, the UoW flushes all collected events to the event bus.

```
Handler starts
  → UoW begins transaction
  → Entity methods modify state, collect events
  → Repository saves entity
  → UoW.commit()
    → DB transaction commits
    → Collected domain events dispatched to event bus
  → If exception: UoW.__aexit__ rolls back automatically, no events dispatched
```

### Lifecycle Example

```python
# Inside a command handler
async def handle(self, command: CreateOrderCommand) -> Result[Order, OrderError]:
    async with self._uow:
        order = Order.create(command.customer_id, command.items)
        if order.is_err():
            return order
        await self._uow.orders.save(order.value)
        await self._uow.commit()  # commits TX, then flushes events
        return order
```

Key rules:
- Queries do **not** use UoW — they are read-only.
- One UoW per command handler invocation.
- Events are only dispatched on successful commit.

---

## 6. Dependency Injection

### Container Pattern

A central DI container registers all dependencies and wires them together. The container is created once at app startup.

```python
class Container:
    def __init__(self, config: Config):
        self._config = config
        self._db = DatabaseEngine(config.database_url)
        self._event_bus = EventBus()  # singleton — stateless, thread-safe

    def mediator(self, session: AsyncSession) -> Mediator:
        m = Mediator(self, session)
        m.register(CreateOrderCommand, self._create_order_handler)
        m.register(GetOrderQuery, self._get_order_handler)
        return m

    def _create_order_handler(self, session: AsyncSession) -> CreateOrderCommandHandler:
        return CreateOrderCommandHandler(uow=self._uow_factory(session))

    def _get_order_handler(self, session: AsyncSession) -> GetOrderQueryHandler:
        return GetOrderQueryHandler(repo=self._order_repo(session))

    def _uow_factory(self, session: AsyncSession) -> UnitOfWork:
        return SqlUnitOfWork(session=session, event_bus=self._event_bus)

    def _order_repo(self, session: AsyncSession) -> SqlOrderRepository:
        return SqlOrderRepository(session=session)
```

### Lifecycle: Singleton vs Per-Request vs Transient

| Lifecycle | Created | Destroyed | Examples |
|---|---|---|---|
| **Singleton** | Once at app startup | At app shutdown | `Container`, `EventBus`, `session_factory`, `Config` |
| **Per-request** | On each HTTP request via `Depends()` | When request completes | `AsyncSession`, `Mediator`, `UnitOfWork`, handlers |
| **Transient** | Every time requested | Immediately after use | Value objects, mappers, specs |

Singletons must be stateless and thread-safe. Per-request objects hold request-scoped state (DB session, collected events). Never store a per-request object inside a singleton.

### FastAPI Integration

FastAPI's `Depends()` resolves dependencies from the container. Routers receive only what they need.

```python
# Dependency provider
def get_mediator(
    session: AsyncSession = Depends(get_session),
    container: Container = Depends(get_container),
) -> Mediator:
    return container.mediator(session)

# Router usage
@router.post("", response_model=OrderResponse)
async def create_order(
    body: CreateOrderRequest,
    mediator: Mediator = Depends(get_mediator),
) -> OrderResponse:
    result = await mediator.send(CreateOrderCommand(items=body.items))
    ...
```

### Testing Seams — Mock Injection

DI makes every dependency replaceable in tests. Inject fakes at the handler level for unit tests; override the container for integration tests.

```python
# Unit test — inject fakes directly into handler
handler = CreateOrderCommandHandler(
    uow=FakeUnitOfWork(),
    inventory_gateway=FakeInventoryGateway(always_available=True),
)
result = await handler.handle(CreateOrderCommand(...))

# Integration test — override DI at app level
app.dependency_overrides[get_session] = lambda: test_session
app.dependency_overrides[get_container] = lambda: test_container
```

### Anti-Pattern: Service Locator

Never resolve dependencies by passing the container into handlers and calling `container.get(SomeService)`. This hides dependencies, makes testing harder, and defeats the purpose of DI. Every dependency must be explicit in the constructor.

```python
# WRONG — service locator
class CreateOrderCommandHandler:
    def __init__(self, container: Container):
        self._container = container

    async def handle(self, command):
        repo = self._container.get(OrderRepository)  # hidden dependency

# CORRECT — explicit constructor injection
class CreateOrderCommandHandler:
    def __init__(self, uow: UnitOfWork, inventory_gateway: InventoryGateway):
        self._uow = uow
        self._inventory_gateway = inventory_gateway
```

---

## 7. Anti-Corruption Layer

The ACL prevents bounded contexts from coupling to each other's internals. Contexts communicate through explicit gateway interfaces.

### Gateway Ports and Adapters

```python
# application/ports.py — gateway port (in consuming context)
class InventoryGateway(Protocol):
    async def check_availability(self, product_id: str) -> Result[bool, GatewayError]: ...
```

Gateway ports return `Result` to maintain error explicitness across context boundaries.

```python
# infrastructure/gateways.py — gateway adapter
class InProcessInventoryGateway:
    """Calls another context's application layer via mediator."""
    def __init__(self, mediator: Mediator):
        self._mediator = mediator

    async def check_availability(self, product_id: str) -> bool:
        result = await self._mediator.send(CheckStockQuery(product_id=product_id))
        return result.is_ok() and result.value.available
```

### When to Use ACL

- **Cross-context communication** — context A needs data from context B. Always go through a gateway port, never import B's domain.
- **External service integration** — third-party APIs, legacy systems. Wrap behind a port to isolate the external model.
- **Model translation** — when the other side's model doesn't match your domain's language, the gateway adapter translates.

---

## 8. Specification Pattern

**Progressive adoption:** Start with simple, named query methods on repositories (e.g., `find_active_by_customer`). Introduce the Specification pattern only when combinatorial query requirements emerge (3+ filter combinations that would cause method explosion). The pattern below is the target architecture, not a day-one requirement.

Specifications encapsulate query criteria as composable, reusable objects. They keep query logic in the domain while repositories translate them to SQL.

### Where Specs Live

Specifications live in the **domain layer** (they express business concepts). Repositories accept specs and translate them to database queries.

```python
# domain/specifications.py
@dataclass(frozen=True)
class ActiveOrdersSpec:
    """Orders that are currently active (not cancelled or completed)."""
    pass

@dataclass(frozen=True)
class CustomerOrdersSpec:
    """Orders belonging to a specific customer."""
    customer_id: str

@dataclass(frozen=True)
class MinimumTotalSpec:
    """Orders with total above a threshold."""
    min_total: Decimal
```

### Composition: AND, OR, NOT

```python
@dataclass(frozen=True)
class AndSpec:
    left: object
    right: object

@dataclass(frozen=True)
class OrSpec:
    left: object
    right: object

@dataclass(frozen=True)
class NotSpec:
    inner: object

# Application layer composes specs
spec = AndSpec(
    left=ActiveOrdersSpec(),
    right=CustomerOrdersSpec(customer_id=user_id),
)
orders = await repository.find_by_spec(spec)
```

### Spec-to-SQLAlchemy Translation

Repositories translate domain specifications into SQLAlchemy filter clauses. The translation lives in the infrastructure layer.

```python
# infrastructure/repositories.py
class SqlOrderRepository:
    def _to_filter(self, spec: object) -> ColumnElement[bool]:
        match spec:
            case ActiveOrdersSpec():
                return OrderModel.status.in_(["pending", "processing", "shipped"])
            case CustomerOrdersSpec(customer_id=cid):
                return OrderModel.customer_id == cid
            case MinimumTotalSpec(min_total=total):
                return OrderModel.total >= total
            case AndSpec(left=l, right=r):
                return and_(self._to_filter(l), self._to_filter(r))
            case OrSpec(left=l, right=r):
                return or_(self._to_filter(l), self._to_filter(r))
            case NotSpec(inner=inner):
                return not_(self._to_filter(inner))
            case _:
                raise ValueError(f"Unknown spec: {type(spec)}")

    async def find_by_spec(
        self, spec: object, limit: int = 20, cursor: str | None = None
    ) -> list[Order]:
        stmt = select(OrderModel).where(self._to_filter(spec))
        if cursor:
            decoded = decode_cursor(cursor)
            stmt = stmt.where(OrderModel.created_at < decoded["created_at"])
        stmt = stmt.order_by(OrderModel.created_at.desc()).limit(limit + 1)
        result = await self._session.execute(stmt)
        return [OrderMapper.to_domain(row) for row in result.scalars()]
```

### Pagination with Specs

Specs compose naturally with cursor-based pagination. The repository applies the spec as a WHERE clause, then applies the cursor and limit on top.

```python
# application/queries/list_orders.py
class ListOrdersQueryHandler:
    async def handle(self, query: ListOrdersQuery) -> Result[PaginatedResult[Order], AppError]:
        spec = AndSpec(
            left=ActiveOrdersSpec(),
            right=CustomerOrdersSpec(customer_id=query.customer_id),
        )
        orders = await self._repo.find_by_spec(spec, limit=query.limit, cursor=query.cursor)
        has_more = len(orders) > query.limit
        items = orders[:query.limit]
        next_cursor = encode_cursor(items[-1].created_at, items[-1].id) if has_more else None
        return Ok(PaginatedResult(items=items, next_cursor=next_cursor, has_more=has_more))
```

---

## 9. Cross-Cutting Concerns

### Structured Logging with Correlation IDs

All logs are JSON with consistent fields. Every request gets a unique correlation ID generated at the API middleware layer, propagated through all layers via `contextvars`.

```python
# Middleware generates correlation ID
correlation_id = request.headers.get("X-Correlation-ID", str(uuid.uuid4()))
structlog.contextvars.bind_contextvars(correlation_id=correlation_id)

# Every log entry automatically includes it
logger.info("order_created", order_id=order.id, customer_id=order.customer_id)
# Output: {"event": "order_created", "correlation_id": "abc-123", "order_id": "...", ...}
```

Correlation IDs are included in error responses so clients can reference them in bug reports, and support can search logs by ID.

### Error Handling Strategy

| Layer | Error Type | Mechanism |
|---|---|---|
| Domain | `DomainError` (value) | Returned via `Result[T, E]` |
| Application | `DomainError` propagated | Result passthrough or mapping |
| Infrastructure | Framework exceptions | Caught at UoW boundary, converted to `InfraError` |
| API | `HTTPException` | `error_to_http()` mapper in API layer |

Unhandled exceptions are caught by global middleware, logged with correlation ID, and returned as 500 with error code `INTERNAL_ERROR`.

### Configuration Management

- Single `Config` class (Pydantic Settings) loaded from environment variables.
- Validated at startup — **fail fast** on missing or invalid config. The app never starts with bad configuration.
- Passed into the container, never accessed globally.
- Secrets come from environment variables (never committed).

```python
# Fail-fast: app crashes immediately if required config is missing
class Settings(BaseSettings):
    db_url: PostgresDsn = Field(...)  # required — no default means crash if missing
    jwt_secret: SecretStr = Field(...)

# Startup
try:
    settings = Settings()
except ValidationError as e:
    print(f"FATAL: Invalid configuration: {e}")
    sys.exit(1)
```

### Health Checks — Liveness vs Readiness

Two distinct health endpoints serve different purposes:

| Endpoint | Purpose | Checks | Failure action |
|---|---|---|---|
| `GET /health` | **Liveness** — is the process alive? | App responds to HTTP | Container runtime restarts the process |
| `GET /health/ready` | **Readiness** — can it serve traffic? | DB connectivity, migrations current | Load balancer stops routing traffic |

Liveness should be trivial (return 200). Readiness checks actual dependencies. Keep readiness checks fast (< 1 second) — they run every few seconds.

```python
@app.get("/health")
async def liveness() -> dict:
    return {"status": "alive"}

@app.get("/health/ready")
async def readiness(session: AsyncSession = Depends(get_session)) -> dict:
    checks = {}
    try:
        await session.execute(text("SELECT 1"))
        checks["database"] = "ok"
    except Exception:
        checks["database"] = "unavailable"

    all_ok = all(v == "ok" for v in checks.values())
    if not all_ok:
        raise HTTPException(status_code=503, detail={"status": "degraded", "checks": checks})
    return {"status": "healthy", "checks": checks}
```

### Event Bus Implementation

The event bus dispatches domain events after UoW commit. Handlers subscribe to event types; the bus invokes matching handlers.

```python
class EventBus:
    def __init__(self):
        self._handlers: dict[type, list[Callable]] = defaultdict(list)

    def subscribe(self, event_type: type[DomainEvent], handler: Callable) -> None:
        self._handlers[event_type].append(handler)

    async def publish(self, events: list[DomainEvent]) -> None:
        for event in events:
            handlers = self._handlers.get(type(event), [])
            if not handlers:
                logger.warning("unhandled_event", event_type=type(event).__name__)
            for handler in handlers:
                try:
                    await handler(event)
                except Exception:
                    logger.error("event_handler_failed", event_type=type(event).__name__)
                    # Log and continue — one failed handler should not block others
```

**Outbox pattern (future):** For guaranteed cross-context delivery, events will be written to an outbox table within the same transaction. A background poller publishes events and marks them as delivered. Phase 1 uses in-memory dispatch (acceptable for single-process deployment).

Event handlers should be **idempotent** (safe to retry) and **quick** (offload heavy work to background tasks).

### API Contract

The backend is the single source of truth for the API contract. Pydantic schemas in `api/schemas.py` generate the OpenAPI spec automatically via FastAPI.

**Contract enforcement:**
- FastAPI auto-generates OpenAPI spec at `/docs` and `/openapi.json`
- Frontend can generate TypeScript types from the OpenAPI spec
- Contract tests verify that API responses match the documented schema

**Response envelope:**
- Single item: return the model directly (Pydantic schema)
- Paginated list: `{ "items": [...], "next_cursor": "...", "has_more": true }`
- Error (domain): `{ "code": "ORDER_NOT_FOUND", "message": "...", "details": {} }`
- Error (validation/Pydantic 422): FastAPI's default `{ "detail": [{"loc": [...], "msg": "...", "type": "..."}] }`

All error responses include the `X-Correlation-ID` header for debugging.

### Database Migration Conventions

- **Tool:** Alembic with async support.
- **File naming:** Auto-generated with descriptive message: `alembic revision --autogenerate -m "add_orders_table"`
- **One migration per schema change.** Do not combine unrelated changes.
- **Data migrations** are separate files from schema migrations, clearly labeled.
- **Rollback:** Every migration must have a working `downgrade()`. Test downgrade before merging.
- **Review:** Migration files are reviewed like code — check for data loss, locking implications, and index impact.
- **Order:** Run `alembic upgrade head` in CI to verify migration chain integrity.

---

## 10. Project Structure

```
backend/
├── app/
│   ├── {context}/                    # One folder per bounded context
│   │   ├── api/                      # Inbound adapters (HTTP)
│   │   │   ├── router.py             # FastAPI routes — delegates to mediator
│   │   │   ├── schemas.py            # Request/response Pydantic models
│   │   │   └── error_mapper.py       # Domain error → HTTP mapping
│   │   ├── application/              # Use cases
│   │   │   ├── commands/             # Command handlers (one file per command)
│   │   │   ├── queries/              # Query handlers (one file per query)
│   │   │   └── ports.py              # Gateway interfaces (ACL ports)
│   │   ├── domain/                   # Pure business logic
│   │   │   ├── entities/             # Aggregates and entities
│   │   │   ├── value_objects/        # Immutable value types
│   │   │   ├── events/               # Domain events
│   │   │   ├── specifications.py     # Query specifications
│   │   │   ├── repositories.py       # Repository interfaces (ports)
│   │   │   ├── services.py           # Domain services
│   │   │   └── errors.py             # Domain-specific error types
│   │   └── infrastructure/           # Outbound adapters
│   │       ├── orm.py                # SQLAlchemy models
│   │       ├── mappers.py            # Domain ↔ ORM mapping
│   │       ├── repositories.py       # Repository implementations
│   │       ├── gateways.py           # ACL gateway implementations
│   │       └── unit_of_work.py       # UoW implementation
│   ├── shared_kernel/                # Cross-context shared code
│   │   ├── api/                      # Shared middleware, error handlers, dependencies
│   │   ├── application/              # Mediator, base command/query types
│   │   ├── domain/                   # Base entity, value object, event types
│   │   ├── errors/                   # AppError base, error code registry
│   │   └── infrastructure/           # DB engine, event bus, clock, logging
│   ├── config.py                     # App configuration (env-based)
│   ├── container.py                  # DI container
│   └── main.py                       # FastAPI app entry point
├── alembic/                          # Database migrations
│   └── versions/
├── pyproject.toml
└── requirements.txt
```

---

## 11. Architecture Rules

### Import Rules Per Layer

| Layer | Can Import From | Cannot Import From |
|---|---|---|
| **Domain** | Standard library, shared kernel domain | Application, Infrastructure, API, any framework |
| **Application** | Domain, shared kernel (domain + application) | Infrastructure, API, any framework |
| **Infrastructure** | Domain, Application (ports), shared kernel, frameworks | API |
| **API** | Application (mediator, commands, queries), shared kernel, FastAPI/Pydantic, domain types for reading (to map entities into response schemas) | Infrastructure directly |

Command handlers return domain entities. Query handlers return read models/DTOs. The API layer maps both into response schemas.

### Cross-Context Communication Rules

- Contexts **never import** from each other — no exceptions.
- Cross-context data references use **IDs only** (string/UUID), never entity objects.
- Cross-context operations go through **gateway ports** (ACL) defined in `application/ports.py`.
- Cross-context events are dispatched via the **event bus** — contexts subscribe to events, not to each other.
- Shared types (base classes, common value objects) live in `shared_kernel/`.

### Framework Isolation Rules

- **Domain layer**: zero framework imports. No FastAPI, SQLAlchemy, Pydantic, or third-party decorators.
- **Application layer**: zero framework imports. Defines ports as `Protocol` classes. Handlers are plain Python classes.
- **Infrastructure layer**: framework imports allowed (SQLAlchemy, HTTP clients, etc.). All framework usage is encapsulated here.
- **API layer**: FastAPI and Pydantic allowed. This is the only layer that knows about HTTP.

The goal: if you swap FastAPI for another framework, only `api/` and `infrastructure/` change. Domain and application layers remain untouched.
