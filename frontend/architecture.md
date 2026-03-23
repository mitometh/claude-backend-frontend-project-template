# Frontend Software Architecture

## 1. Architecture Style

Domain-driven React application with TypeScript. The frontend is organized around domain contexts rather than technical layers, ensuring that related code (components, hooks, services, state machines) lives together and changes together.

**Rationale:** Domain-driven structure scales with product complexity. Each domain context is a self-contained module with clear boundaries. Teams can work on different contexts without stepping on each other.

### Layer Diagram

```
┌─────────────────────────────────────────────┐
│                  router/                     │  Route definitions, guards
├─────────────────────────────────────────────┤
│                  pages/                      │  Route-level page components
├──────────┬──────────┬──────────┬────────────┤
│ domain/  │ domain/  │ domain/  │  ...       │  Bounded contexts
│ context1 │ context2 │ context3 │            │  (isolated modules)
├──────────┴──────────┴──────────┴────────────┤
│                  shared/                     │  Cross-domain code:
│           components, hooks, lib, types      │  design system, utilities
└─────────────────────────────────────────────┘
```

### Dependency Rule

```
domains/{A}  ✗→  domains/{B}     # Never import between domains
domains/{A}  ✓→  shared/          # Domains depend on shared
pages/       ✓→  domains/{any}    # Pages compose domains
pages/       ✓→  shared/          # Pages use shared code
router/      ✓→  pages/           # Router references pages
shared/      ✗→  domains/{any}    # Shared never depends on domains
```

### Boundary Enforcement

Import boundaries are enforced at build time via `eslint-plugin-boundaries`:

```js
// eslint.config.js
{
  rules: {
    'boundaries/element-types': [2, {
      default: 'disallow',
      rules: [
        { from: 'domains', allow: ['shared'] },
        { from: 'pages', allow: ['domains', 'shared'] },
        { from: 'router', allow: ['pages'] },
        { from: 'shared', disallow: ['domains'] },
      ],
    }],
    'boundaries/no-unknown-files': [2],
  },
}
```

Cross-domain imports fail CI. No exceptions.

---

## 2. State Management Strategy

Three tools, each for a distinct category of state. No overlap.

### Decision Matrix

| State Type | Tool | Example |
|---|---|---|
| **Complex stateful flows** | XState v5 | Auth flow, multi-step wizard, checkout process |
| **Server state** | TanStack Query | API data, cache, background sync |
| **Local UI state** | useState / useReducer | Toggle, form input, modal open/close |
| **Form wizard (multi-step)** | XState + React Hook Form | Step navigation in XState, field state in RHF |
| **Real-time dashboard** | TanStack Query (polling/WebSocket) | Live metrics with `refetchInterval` |
| **Drag-and-drop reorder** | useState + optimistic mutation | Local reorder state, persist via mutation |
| **Filters/search** | URL search params + TanStack Query | `useSearchParams` drives query key |
| **Persistent client state** | React Context + localStorage | Theme, sidebar collapsed, user preferences |

### When to Combine Tools

```tsx
// XState + TanStack Query: machine controls flow, query fetches data
// Example: checkout wizard where each step may need server validation
const [state, send] = useMachine(checkoutMachine)
const { data: shippingOptions } = useQuery({
  queryKey: orderKeys.shippingOptions(state.context.address),
  queryFn: () => orderApi.getShippingOptions(state.context.address),
  enabled: state.matches('selectShipping'),
})
```

### State Ownership Rules

- **Server state belongs to TanStack Query.** Never duplicate API data into XState context or React state.
- **Flow state belongs to XState.** Current step, transition guards, accumulated context across steps.
- **Ephemeral UI state belongs to React.** Tooltip visibility, hover state, input focus.
- **URL state belongs to the router.** Active tab, pagination page, filters that should survive refresh.
- **Persistent client state belongs to React Context backed by localStorage.** Theme, sidebar state, user preferences — state that survives page refresh but is not server-managed.

### Anti-Patterns

- Putting server data (list of orders, user profile) into XState context — use TanStack Query instead.
- Using XState context for values that change on every keystroke — use React state, feed final value to machine on transition.
- Duplicating TanStack Query cache into React state via `useEffect` + `setState` — read from the query hook directly.

### XState v5 — Complex Flows

Use state machines when a feature has multiple states with explicit transitions and impossible-state prevention matters.

```tsx
const checkoutMachine = createMachine({
  id: 'checkout',
  initial: 'cart',
  states: {
    cart: { on: { PROCEED: 'shipping' } },
    shipping: {
      on: {
        BACK: 'cart',
        CONFIRM_ADDRESS: 'payment',
      },
    },
    payment: {
      invoke: {
        src: 'processPayment',
        onDone: 'confirmation',
        onError: 'error',
      },
    },
    confirmation: { type: 'final' },
    error: { on: { RETRY: 'payment' } },
  },
})
```

**When NOT to use XState:** Simple boolean toggles, single-field forms, visibility flags. Use `useState` instead.

### Testing State Machines

XState v5 machines are pure functions — test them without rendering components:

```tsx
import { createActor } from 'xstate'

test('checkout flow: cart → shipping → payment', () => {
  const actor = createActor(checkoutMachine).start()

  expect(actor.getSnapshot().value).toBe('cart')

  actor.send({ type: 'PROCEED' })
  expect(actor.getSnapshot().value).toBe('shipping')

  actor.send({ type: 'CONFIRM_ADDRESS' })
  expect(actor.getSnapshot().value).toBe('payment')
})

test('cannot skip shipping step', () => {
  const actor = createActor(checkoutMachine).start()

  actor.send({ type: 'CONFIRM_ADDRESS' }) // invalid from 'cart'
  expect(actor.getSnapshot().value).toBe('cart') // stays in cart
})
```

### TanStack Query — Server State

All server data flows through TanStack Query. Components never call `fetch` directly.

- **Stale-while-revalidate** — show cached data immediately, refresh in background.
- **Automatic refetch** — on window focus, reconnect, interval.
- **Cache invalidation** — mutation success triggers targeted invalidation via query key factory.

### React State — Local UI

For ephemeral state that doesn't survive navigation and isn't shared across components:
- `useState` for simple values (toggle, input).
- `useReducer` for related state transitions within a single component.

---

## 3. Adapter Pattern (Anti-Corruption Layer)

Adapters sit between the API boundary and domain code. They transform external data shapes into internal domain models.

```
API Response  →  Adapter  →  Domain Model  →  Component
Component     →  Adapter  →  API Request   →  API
```

### Why Adapters Matter

- **API isolation** — when the API changes field names or structure, only the adapter changes. Components and hooks remain untouched.
- **Domain purity** — domain models use frontend-friendly names, types, and structures regardless of API conventions.
- **Error normalization** — API error responses are transformed into typed domain errors.

### Structure

Each domain context has its own adapter:

```tsx
// domains/{context}/adapters/{context}-adapter.ts

export const orderAdapter = {
  // API response → domain model
  fromResponse(raw: ApiOrderResponse): Order {
    return {
      id: raw.id,
      customerName: raw.customer_name,    // snake_case → camelCase
      status: mapStatus(raw.status),      // string → enum
      createdAt: new Date(raw.created_at),
    }
  },

  fromListResponse(raw: ApiOrderListResponse): Order[] {
    return raw.items.map(orderAdapter.fromResponse)
  },

  // Domain model → API request
  toCreateRequest(data: CreateOrderData): ApiCreateOrderRequest {
    return {
      customer_name: data.customerName,
      line_items: data.lineItems.map(item => ({
        product_id: item.productId,
        quantity: item.quantity,
      })),
    }
  },
}
```

### Error Transformation

Error transformation is handled by the shared `transformApiError` in `shared/lib/api-client.ts` (see Section 9). Adapters do not re-implement error transformation.

---

## 4. Service Layer Pattern

Services encapsulate all API communication for a domain context. Two implementations share the same interface.

### Service Interface Contract

```tsx
// Service type — defines the contract
interface OrderService {
  list(params?: ListParams): Promise<Order[]>
  getById(id: string): Promise<Order>
  create(data: CreateOrderData): Promise<Order>
  update(id: string, data: UpdateOrderData): Promise<Order>
  delete(id: string): Promise<void>
}
```

### Real Implementation

```tsx
// domains/{context}/services/real-{context}-api.ts
export const orderApi: OrderService = {
  list: async (params) => {
    const response = await fetch(`/api/v1/orders?${toQuery(params)}`)
    if (!response.ok) throw await transformApiError(response)
    return orderAdapter.fromListResponse(await response.json())
  },
  // ...
}
```

### Mock Implementation

```tsx
// domains/{context}/services/mock-{context}-api.ts
export const mockOrderApi: OrderService = {
  list: async () => delay(200).then(() => mockOrders),
  getById: async (id) => delay(100).then(() => mockOrders.find(o => o.id === id)!),
  // ...
}
```

### Mock Error Simulation

Mocks support error simulation for testing error states during development:

```tsx
export function createMockApi(overrides?: Partial<OrderService>): OrderService {
  const defaults: OrderService = {
    list: async () => delay(200).then(() => mockOrders),
    getById: async (id) => delay(100).then(() => {
      const order = mockOrders.find(o => o.id === id)
      if (!order) throw new ApiError(404, 'ORDER_NOT_FOUND', 'Order not found')
      return order
    }),
    create: async (data) => delay(300).then(() => ({ id: 'new-1', ...data } as Order)),
    update: async (id, data) => delay(200).then(() => ({ id, ...data } as Order)),
    delete: async () => delay(200),
  }
  return { ...defaults, ...overrides }
}

// Test usage — override specific methods to simulate errors
const errorApi = createMockApi({
  list: async () => { throw new NetworkError() },
})
```

### Service Swap

```tsx
// domains/{context}/services/index.ts
import { orderApi } from './real-{context}-api'
import { mockOrderApi } from './mock-{context}-api'

export const api = import.meta.env.VITE_USE_MOCKS === 'true'
  ? mockOrderApi
  : orderApi
```

### Test-Time Service Injection

For component tests, services can be injected via React Context without rebuilding:

```tsx
// shared/lib/service-context.tsx
const ServiceContext = createContext<ServiceMap | null>(null)

export function ServiceProvider({ services, children }: { services: Partial<ServiceMap>; children: ReactNode }) {
  const defaults = useDefaultServices()
  return (
    <ServiceContext value={{ ...defaults, ...services }}>
      {children}
    </ServiceContext>
  )
}

// In tests
render(
  <ServiceProvider services={{ orderApi: createMockApi({ list: async () => [] }) }}>
    <OrderList />
  </ServiceProvider>
)
```

This follows Dependency Inversion: components depend on the service interface, not the implementation.

---

## 5. Compound Component Pattern

For complex multi-part UI where several related components share state without prop drilling.

### When to Use

- Multi-step wizards
- Complex cards with header/body/footer
- Data tables with sortable columns, filters, pagination
- Any UI where parent controls state that children consume

### Pattern

```tsx
// Parent owns state, provides via context
const OrderContext = createContext<OrderContextValue | null>(null)

function useOrderContext() {
  const ctx = useContext(OrderContext)
  if (!ctx) throw new Error('Must be used within Order compound component')
  return ctx
}

// Root component
export function OrderCard({ children }: { children: ReactNode }) {
  const [state, setState] = useState<OrderCardState>(initialState)
  return (
    <OrderContext value={{ state, setState }}>
      <div className="order-card">{children}</div>
    </OrderContext>
  )
}

// Sub-components
OrderCard.Header = function OrderCardHeader() {
  const { state } = useOrderContext()
  return <header>{state.title}</header>
}

OrderCard.Body = function OrderCardBody({ children }: { children: ReactNode }) {
  return <main>{children}</main>
}

// Usage — composable
<OrderCard>
  <OrderCard.Header />
  <OrderCard.Body>
    <CustomContent />
  </OrderCard.Body>
</OrderCard>
```

---

## 6. Query Key Factory Pattern

Centralized query key management for TanStack Query. Prevents key collisions, makes invalidation predictable.

### Key Hierarchy

```tsx
// domains/{context}/hooks/keys.ts
export const orderKeys = {
  all:    ['orders'] as const,
  lists:  () => [...orderKeys.all, 'list'] as const,
  list:   (params?: ListParams) => [...orderKeys.lists(), params] as const,
  details:  () => [...orderKeys.all, 'detail'] as const,
  detail:   (id: string) => [...orderKeys.details(), id] as const,
}
```

### Invalidation Strategy

```tsx
// Invalidate all order lists (after create/delete)
queryClient.invalidateQueries({ queryKey: orderKeys.lists() })

// Invalidate a specific detail (after update)
queryClient.invalidateQueries({ queryKey: orderKeys.detail(id) })

// Invalidate everything for this domain (nuclear option)
queryClient.invalidateQueries({ queryKey: orderKeys.all })
```

---

## 7. Typed Event Bus Pattern

Cross-domain communication without violating the import rule. Domains publish and subscribe to strongly-typed events.

### Structure

```tsx
// shared/lib/event-bus.ts
type EventMap = {
  'auth:signed-in': { userId: string }
  'auth:signed-out': undefined
  'notification:show': { message: string; type: 'success' | 'error' | 'info' }
  // Add domain events here as contexts are defined
}

type EventKey = keyof EventMap

class TypedEventBus {
  private listeners = new Map<string, Set<(payload: any) => void>>()

  on<K extends EventKey>(event: K, handler: (payload: EventMap[K]) => void) {
    if (!this.listeners.has(event)) this.listeners.set(event, new Set())
    this.listeners.get(event)!.add(handler)
    return () => this.listeners.get(event)?.delete(handler)  // unsubscribe
  }

  emit<K extends EventKey>(event: K, payload: EventMap[K]) {
    const handlers = this.listeners.get(event)
    if (import.meta.env.DEV && (!handlers || handlers.size === 0)) {
      console.warn(`[EventBus] Event "${event}" emitted with no subscribers`)
    }
    handlers?.forEach(fn => fn(payload))
  }
}

export const eventBus = new TypedEventBus()
```

### Registration and Lifecycle

Events are registered in the `EventMap` type. Adding a new event requires updating the type — this ensures all publishers and subscribers are type-checked at compile time. The singleton `eventBus` instance lives for the app lifetime.

### useEventBus Hook with Cleanup

```tsx
// shared/hooks/useEventBus.ts
export function useEventBus<K extends EventKey>(
  event: K,
  handler: (payload: EventMap[K]) => void,
) {
  const stableHandler = useRef(handler)
  stableHandler.current = handler

  useEffect(() => {
    return eventBus.on(event, (payload) => stableHandler.current(payload))
  }, [event])
}

// Usage in a component
function DashboardWidget() {
  const queryClient = useQueryClient()

  useEventBus('order:created', () => {
    queryClient.invalidateQueries({ queryKey: dashboardKeys.summary() })
  })

  return <DashboardContent />
}
```

### Testing Event Emissions

```tsx
test('emits order:created when order is saved', async () => {
  const handler = vi.fn()
  const unsub = eventBus.on('order:created', handler)

  // Trigger the action that should emit
  await saveOrder(mockOrder)

  expect(handler).toHaveBeenCalledWith({ id: mockOrder.id, title: mockOrder.title })
  unsub()
})
```

### When to Use

- **Use event bus** when Domain A needs to react to something Domain B did, but they must not import each other.
- **Use shared state** (via shared hooks or context) when multiple domains need to read the same value (e.g., current user).

---

## 8. Hook Patterns

Three categories of hooks, each with a distinct responsibility.

### API Hooks — Server Data

Wrap TanStack Query. One hook per query or mutation.

```tsx
// domains/{context}/hooks/useOrders.ts
export function useOrders(params?: ListParams) {
  return useQuery({
    queryKey: orderKeys.list(params),
    queryFn: () => api.list(params),
  })
}

// domains/{context}/hooks/useCreateOrder.ts
export function useCreateOrder() {
  const queryClient = useQueryClient()
  return useMutation({
    mutationFn: api.create,
    onSuccess: () => queryClient.invalidateQueries({ queryKey: orderKeys.lists() }),
  })
}
```

### Feature Hooks — Business Logic

Compose API hooks with domain logic. Encapsulate behavior that components should not own.

```tsx
// domains/{context}/hooks/useOrderWorkflow.ts
export function useOrderWorkflow(id: string) {
  const { data: order, isLoading, error } = useOrder(id)
  const updateMutation = useUpdateOrder()

  const canTransition = (target: OrderStatus) =>
    order ? allowedTransitions[order.status]?.includes(target) : false

  const transition = (target: OrderStatus) => {
    if (!canTransition(target)) return
    updateMutation.mutate({ id, status: target })
  }

  return { order, isLoading, error, canTransition, transition, isUpdating: updateMutation.isPending }
}
```

### UI Hooks — Shared Utilities

Reusable UI behavior. Lives in `shared/hooks/`.

```tsx
// shared/hooks/useDebounce.ts
// shared/hooks/useMediaQuery.ts
// shared/hooks/useLocalStorage.ts
```

### Hook Composition Rules

- Components call hooks. Hooks call other hooks or services. Services call adapters.
- Never call a service directly from a component — always go through a hook.
- API hooks are thin wrappers. Feature hooks contain logic. UI hooks are generic utilities.
- Feature hooks that wrap queries must expose `isLoading` and `error` alongside domain-specific return values, ensuring consumers can handle all states.

---

## 9. Error Handling Strategy

### Error Type Definitions

All errors in the application extend from a base type. Each category carries the information needed for display and recovery.

```tsx
// shared/types/errors.ts
class AppError extends Error {
  correlationId?: string
  constructor(message: string, public readonly code: string) {
    super(message)
  }
}

class ApiError extends AppError {
  constructor(
    public readonly status: number,
    code: string,
    public readonly userMessage: string,
    public readonly field?: string,
  ) {
    super(userMessage, code)
  }
}

class NetworkError extends AppError {
  constructor() {
    super('Unable to reach the server. Check your connection.', 'NETWORK_ERROR')
  }
}

class AuthError extends AppError {
  constructor(message = 'Session expired') {
    super(message, 'AUTH_ERROR')
  }
}

class ValidationError extends AppError {
  constructor(
    public readonly fieldErrors: Record<string, string[]>,
  ) {
    super('Validation failed', 'VALIDATION_ERROR')
  }
}
```

### Error Transformation Pipeline

Errors flow through a pipeline: raw API response, to adapter-level transformation, to domain error, to UI display.

```
fetch response (status, body)
  → apiFetch throws raw error
    → adapter transforms to domain error (ApiError, ValidationError)
      → hook/component decides display (toast, inline, boundary)
```

```tsx
// shared/lib/api-client.ts — single canonical error transformer
function transformApiError(response: Response, body: unknown): AppError {
  if (!navigator.onLine || response.status === 0) return new NetworkError()
  if (response.status === 401) return new AuthError()

  // Unwrap FastAPI's detail envelope
  const detail = (body as any)?.detail
  const errorBody = typeof detail === 'object' && !Array.isArray(detail) ? detail : body

  // Pydantic 422 validation errors (array format)
  if (response.status === 422 && Array.isArray(detail)) {
    const fieldErrors: Record<string, string[]> = {}
    for (const err of detail) {
      const field = err.loc?.slice(1).join('.') ?? 'unknown'
      fieldErrors[field] = [...(fieldErrors[field] ?? []), err.msg]
    }
    return new ValidationError(fieldErrors)
  }

  // Domain errors (object format)
  return new ApiError(
    response.status,
    (errorBody as any)?.code ?? 'UNKNOWN',
    (errorBody as any)?.message ?? 'Something went wrong.',
    (errorBody as any)?.field,
  )
}
```

### Retry Strategy per Error Category

| Error Type | Retry? | Strategy |
|---|---|---|
| **NetworkError** | Yes | TanStack Query retries 3x with exponential backoff |
| **ApiError (5xx)** | Yes | Retry 1x, then show error with manual retry button |
| **ApiError (4xx)** | No | Display immediately — user action needed |
| **AuthError (401)** | Once | Attempt token refresh, retry original request once |
| **ValidationError (422)** | No | Map to form fields, display inline |

### User-Facing Error Message Guidelines

- Never show raw API error codes or stack traces to users.
- Use plain language: "Could not save your order. Please try again." not "POST /api/v1/orders returned 500".
- Provide an action when possible: "Try again", "Go back", "Contact support".
- Log the full technical error to the observability service for debugging.

### Error Boundaries

Scoped at the page level. Each page has its own error boundary so a crash in one section does not take down the entire app.

```tsx
// pages/OrderPage.tsx
<ErrorBoundary fallback={<PageErrorFallback />}>
  <OrderContent />
</ErrorBoundary>
```

**Recovery:** Error boundaries offer a "Try Again" button that resets the boundary and re-renders the child tree.

**Error boundaries vs query errors:** By default, TanStack Query handles errors via the hook's `error` property — these do NOT trigger error boundaries. Error boundaries catch render-time crashes (uncaught exceptions during React rendering). To route query errors to an error boundary, use `throwOnError: true` on the query options. The default approach: handle query errors inline via hooks, reserve error boundaries for unexpected render crashes.

### Error Categories

| Category | Handling | UI |
|---|---|---|
| **API error (4xx)** | Adapter transforms to domain error | Inline error or toast |
| **Validation error** | Form library (Zod) | Inline field errors |
| **Network error** | TanStack Query retry (3x) | Toast + retry button |
| **Auth error (401)** | Global interceptor | Redirect to sign-in |
| **Forbidden (403)** | Global interceptor | "Access denied" page |
| **Server error (5xx)** | TanStack Query retry | Toast + generic message |
| **Render error** | Error boundary | Page-level fallback |

### Global Interceptors

A shared fetch wrapper handles 401/403 globally before any domain adapter processes the response:

```tsx
// shared/lib/api-client.ts
async function apiFetch(url: string, options?: RequestInit): Promise<Response> {
  const response = await fetch(url, {
    ...options,
    headers: { ...defaultHeaders(), ...options?.headers },
  })

  // Capture correlation ID for error reporting
  const correlationId = response.headers.get('X-Correlation-ID')

  if (response.status === 401) {
    eventBus.emit('auth:signed-out', undefined)
    throw new AuthError('Session expired')
  }

  if (response.status === 403) {
    throw new ForbiddenError('Access denied')
  }

  if (!response.ok) {
    const body = await response.json().catch(() => null)
    const error = transformApiError(response, body)
    if (correlationId) (error as any).correlationId = correlationId
    throw error
  }

  return response
}
```

### Toast vs Inline vs Page

- **Toast** — transient, non-blocking errors (network retry succeeded, mutation failed).
- **Inline** — form validation, field-level errors.
- **Error page** — 403, 404, unrecoverable states.

---

## 10. Cross-Cutting Concerns

### Authentication & Route Guards

Auth state lives in a shared context backed by an XState machine for complex auth flows (token refresh, session timeout, multi-tab sync).

#### ProtectedRoute with Role/Permission Checking

```tsx
// router/guards.tsx
function ProtectedRoute({ children }: { children: ReactNode }) {
  const { isAuthenticated, isLoading } = useAuth()
  const location = useLocation()

  if (isLoading) return <FullPageSpinner />
  if (!isAuthenticated) {
    return <Navigate to="/sign-in" state={{ returnTo: location.pathname + location.search }} replace />
  }
  return children
}

// shared/types/auth.ts
type Role = 'admin' | 'manager' | 'viewer'

// router/guards.tsx
function RoleGuard({ roles, children }: { roles: Role[]; children: ReactNode }) {
  const { user } = useAuth()
  if (!user || !roles.some(role => user.roles.includes(role))) {
    return <Navigate to="/forbidden" replace />
  }
  return children
}

// Usage in router
<Route path="/admin" element={
  <ProtectedRoute>
    <RoleGuard roles={['admin']}>
      <AdminPage />
    </RoleGuard>
  </ProtectedRoute>
} />
```

#### Redirect Preservation

After login, redirect the user back to the page they originally requested:

```tsx
// In sign-in page after successful auth
const location = useLocation()
const returnTo = (location.state as { returnTo?: string })?.returnTo ?? '/dashboard'
navigate(returnTo, { replace: true })
```

#### Auth State Machine Integration

```tsx
// shared/machines/auth-machine.ts
const authMachine = createMachine({
  id: 'auth',
  initial: 'checking',
  states: {
    checking: {
      invoke: {
        src: 'checkSession',
        onDone: 'authenticated',
        onError: 'unauthenticated',
      },
    },
    unauthenticated: {
      on: { LOGIN: 'authenticating' },
    },
    authenticating: {
      invoke: {
        src: 'performLogin',
        onDone: 'authenticated',
        onError: 'error',
      },
    },
    authenticated: {
      on: {
        LOGOUT: 'unauthenticated',
        TOKEN_EXPIRED: 'refreshing',
      },
    },
    refreshing: {
      invoke: {
        src: 'refreshToken',
        onDone: 'authenticated',
        onError: 'unauthenticated',
      },
    },
    error: {
      on: {
        RETRY: 'authenticating',
        BACK: 'unauthenticated',
      },
    },
  },
})
```

#### Token Lifecycle

- **Access token** — stored in memory (JavaScript variable), never in localStorage. Short-lived (15 minutes typical).
- **Refresh token** — stored in an httpOnly cookie set by the backend. Used to obtain a new access token.
- **On 401** — attempt a silent refresh. If refresh succeeds, retry the original request. If refresh fails, redirect to sign-in.
- **On tab focus** — check token expiry; if close to expiry, proactively refresh.

### Code Splitting & Lazy Loading

#### Route-Level Splitting Strategy

Every page is lazy-loaded. The router file is the only place that imports page components.

```tsx
// router/index.tsx
const OrderListPage = lazy(() => import('../pages/OrderListPage'))
const OrderDetailPage = lazy(() => import('../pages/OrderDetailPage'))
const CustomerPage = lazy(() => import('../pages/CustomerPage'))

<Route path="/orders" element={
  <Suspense fallback={<PageSkeleton />}>
    <OrderListPage />
  </Suspense>
} />
```

#### Domain Module Splitting Criteria

Split a domain module into its own chunk when:
- It is only used by one or two routes (not imported everywhere).
- It includes heavy dependencies (chart libraries, rich text editors).
- It is behind a feature flag or permission gate (many users never load it).

Do not split shared components or small utility domains — the overhead of an extra network request outweighs the savings.

#### Preloading on Hover/Intent

Preload a route's chunk when the user hovers over a link, so the module is ready by the time they click.

```tsx
function PreloadLink({ to, children, preload }: PreloadLinkProps) {
  const handleMouseEnter = () => {
    preload() // calls the dynamic import: () => import('../pages/OrderDetailPage')
  }
  return (
    <Link to={to} onMouseEnter={handleMouseEnter}>
      {children}
    </Link>
  )
}
```

#### Bundle Analysis

Run `npx vite-bundle-visualizer` (in Docker) periodically to check for:
- Unexpectedly large chunks (over 100KB gzipped).
- Duplicate dependencies across chunks.
- Shared library code that should be in a common chunk.

### Loading State Tiers

Three tiers of loading UI:

| Tier | When | Component |
|---|---|---|
| **Skeleton** | Initial page/section load | Placeholder matching content shape |
| **Spinner** | In-progress action (button, inline) | Small spinner near trigger |
| **Page transition** | Route change with lazy loading | Top progress bar or full-page spinner |

#### Skeleton Design Principles

- Match the layout shape of the real content (same height, width, spacing).
- Use muted, pulsing placeholder blocks — never a blank white area.
- Skeleton components live alongside the real component: `OrderCardSkeleton` next to `OrderCard`.

#### Progressive Loading

Load critical content first, defer secondary content:

```tsx
function OrderDetailPage() {
  const { data: order, isLoading } = useOrder(id)
  const { data: activity, isLoading: activityLoading } = useOrderActivity(id)

  if (isLoading) return <OrderDetailSkeleton />

  return (
    <>
      <OrderHeader order={order} />
      <OrderLineItems items={order.lineItems} />
      {activityLoading ? <ActivitySkeleton /> : <ActivityFeed items={activity} />}
    </>
  )
}
```

#### Optimistic UI as Loading Strategy

For actions where the outcome is predictable (toggle, status change), update the UI immediately and reconcile with the server response. See the Optimistic Updates pattern in Section 8 hooks.

#### Stale-While-Revalidate UX

When TanStack Query has stale cached data, show it immediately while fetching fresh data in the background. Do not show a loading spinner for background refetches — the user sees current data with no interruption. Use `isFetching` (not `isLoading`) to show a subtle refresh indicator if desired.

### Accessibility

- All interactive elements are keyboard navigable.
- `aria-label` on icon-only buttons.
- `aria-live` regions for dynamic content updates.
- Focus management on route changes and modals.
- Minimum touch target: 44x44px.
- Color contrast: WCAG 2.1 AA minimum.

### Observability

- **Error tracking** — unhandled errors and error boundary catches are reported to an external service.
- **Logging** — structured console logging in development; shipped to observability platform in production.
- **Performance** — Core Web Vitals monitored. Slow renders flagged.

---

## 11. Project Structure

```
frontend/
├── src/
│   ├── domains/{context}/            # One folder per bounded context
│   │   ├── components/               # Context-specific components
│   │   │   ├── {Component}.tsx
│   │   │   └── index.ts              # Barrel export
│   │   ├── hooks/                    # Context-specific hooks
│   │   │   ├── keys.ts              # Query key factory
│   │   │   ├── use{Feature}.ts
│   │   │   └── index.ts
│   │   ├── services/                 # API service layer
│   │   │   ├── real-{context}-api.ts # Real API implementation
│   │   │   ├── mock-{context}-api.ts # Mock implementation
│   │   │   └── index.ts             # Config-based swap
│   │   ├── adapters/                 # Anti-corruption layer
│   │   │   └── {context}-adapter.ts
│   │   ├── machines/                 # XState state machines
│   │   │   └── {feature}-machine.ts
│   │   ├── types.ts                  # Domain types
│   │   └── index.ts                  # Domain barrel export
│   ├── shared/                       # Cross-domain shared code
│   │   ├── components/
│   │   │   ├── ui/                   # Design system primitives
│   │   │   └── layouts/              # Layout components
│   │   ├── hooks/                    # Shared hooks (useAuth, useToast, etc.)
│   │   ├── lib/                      # Utilities (event bus, api client, helpers)
│   │   ├── types/                    # Shared TypeScript types
│   │   └── config/                   # App configuration
│   ├── pages/                        # Route-level page components
│   │   └── {Context}Page.tsx
│   ├── router/                       # Route definitions + guards
│   │   └── index.tsx
│   └── main.tsx                      # App entry point
├── public/
├── tsconfig.json
├── vite.config.ts
└── package.json
```

**Barrel exports:** Use `index.ts` barrel exports only at the domain root (`domains/{context}/index.ts`). Internal folders (hooks, services, adapters) use direct imports to avoid circular dependencies and maintain fast TypeScript resolution.

---

## 12. Architecture Rules

Import rules are defined in Section 1 (Dependency Rule) and enforced via ESLint (see Boundary Enforcement). The rules below cover domain-specific isolation.

### Domain Isolation Rules

1. **No cross-domain imports.** If Domain A needs data from Domain B, use the typed event bus or lift the shared concept to `shared/`.
2. **Each domain owns its types.** Domain types are defined in `domains/{context}/types.ts`, not in shared (unless genuinely cross-domain).
3. **Each domain owns its API boundary.** Adapters, services, and query keys are scoped to the domain.

### Component Composition Rules

1. **Components do not call services directly.** All data access goes through hooks.
2. **No business logic in components.** Logic lives in hooks, machines, or services. Components render and delegate.
3. **Design system components are the only allowed UI primitives.** Custom HTML elements are wrapped in `shared/components/ui/` first.
4. **Handle all states.** Every data-consuming component must handle: loading, error, empty, and loaded states.
5. **Compound components for complex multi-part UI.** Prefer composition + context over deep prop chains.
