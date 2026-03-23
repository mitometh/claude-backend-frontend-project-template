# Frontend Coding Convention

## Language & Framework

- TypeScript (strict mode)
- React 18+
- Vite for bundling
- TailwindCSS v4 for styling
- XState v5 for state machines
- React Hook Form + Zod for forms
- TanStack Query v5 for server state
- shadcn/ui for design system components
- ESLint + Prettier for lint/format

## Naming

| Element | Convention | Example |
|---|---|---|
| Component files | `PascalCase.tsx` | `OrderCard.tsx` |
| Hook files | `camelCase.ts` | `useOrder.ts` |
| Service files | `kebab-case.ts` | `real-order-api.ts` |
| Utility files | `camelCase.ts` | `formatDate.ts` |
| Machine files | `kebab-case.ts` | `auth-machine.ts` |
| Components | `PascalCase` | `OrderCard` |
| Hooks | `camelCase` with `use` prefix | `useCreateOrder()` |
| Functions | `camelCase` | `formatStatus()` |
| Variables | `camelCase` | `orderStatus` |
| Constants | `UPPER_SNAKE` | `MAX_RETRIES` |
| Types/Interfaces | `PascalCase` | `OrderResponse` |
| Enums | `PascalCase` | `OrderStatus.Pending` |
| CSS classes | TailwindCSS utilities | `className="flex gap-4"` |
| Event names | `domain:action` | `"order:created"` |
| Query keys | `[domain, scope, ...params]` | `["orders", "list", { status }]` |

## Component Structure

### Standard component template
```tsx
interface Props {
  title: string
  onSubmit: (data: FormData) => void
}

export function OrderForm({ title, onSubmit }: Props) {
  // hooks first
  const { data, isLoading } = useOrder()

  // handlers
  const handleSubmit = (formData: FormData) => {
    onSubmit(formData)
  }

  // early returns for loading/error/empty states
  if (isLoading) return <Skeleton />
  if (!data) return <EmptyState />

  // render
  return (
    <form onSubmit={handleSubmit}>
      {/* ... */}
    </form>
  )
}
```

### Rules
- One component per file (exception: small helper components)
- Named exports only — no default exports
- Props interface defined above the component
- Hooks at the top, handlers next, early returns, then render
- Handle all states: loading, error, empty, loaded

---

## Route Guards & Authentication

### ProtectedRoute component
```tsx
export function ProtectedRoute({ children }: { children: React.ReactNode }) {
  const { isAuthenticated, isLoading } = useAuth()
  const location = useLocation()

  if (isLoading) return <PageSkeleton />

  if (!isAuthenticated) {
    return <Navigate to="/sign-in" state={{ returnTo: location.pathname + location.search }} replace />
  }

  return <>{children}</>
}
```

### Role-based route guards

Restrict routes based on user roles. Compose with `ProtectedRoute` for layered access control.

```tsx
import { Role } from '@/shared/types/auth'

export function RoleGuard({ roles, children }: { roles: Role[]; children: React.ReactNode }) {
  const { user } = useAuth()

  if (!user || !roles.some(role => user.roles.includes(role))) {
    return <Navigate to="/forbidden" replace />
  }

  return <>{children}</>
}

// Usage
<Route path="/admin/orders" element={
  <ProtectedRoute>
    <RoleGuard roles={['admin', 'manager']}>
      <AdminOrderPage />
    </RoleGuard>
  </ProtectedRoute>
} />
```

### Permission-based rendering

Hide or disable UI elements based on granular permissions. Never rely on UI hiding alone for security — the API must enforce permissions.

```tsx
export function usePermission(permission: string): boolean {
  const { user } = useAuth()
  return user?.permissions.includes(permission) ?? false
}

// Hide element entirely
function OrderActions({ order }: { order: Order }) {
  const canDelete = usePermission('order:delete')

  return (
    <div>
      <Button onClick={handleEdit}>Edit</Button>
      {canDelete && <Button variant="destructive" onClick={handleDelete}>Delete</Button>}
    </div>
  )
}

// Disable element (visible but non-interactive)
<Button disabled={!canApprove} title={!canApprove ? 'You lack permission to approve' : undefined}>
  Approve
</Button>
```

### Auth state sync across tabs

When the user logs out in one tab, all other tabs should reflect the change.

```tsx
// shared/hooks/useAuthSync.ts
export function useAuthSync() {
  useEffect(() => {
    const handler = (event: StorageEvent) => {
      if (event.key === 'auth:logout') {
        // Another tab triggered logout
        eventBus.emit('auth:signed-out', undefined)
      }
    }
    window.addEventListener('storage', handler)
    return () => window.removeEventListener('storage', handler)
  }, [])
}

// On logout, signal other tabs
function logout() {
  localStorage.setItem('auth:logout', Date.now().toString())
  localStorage.removeItem('auth:logout')
  // proceed with local logout
}
```

### useAuth() hook shape
```tsx
interface AuthState {
  user: User | null
  isAuthenticated: boolean
  isLoading: boolean
  login: (email: string) => Promise<void>
  logout: () => Promise<void>
  refreshToken: () => Promise<void>
}

export function useAuth(): AuthState {
  return useContext(AuthContext)
}
```

### Token strategy
- Store access token in memory (not localStorage)
- Store refresh token in httpOnly cookie (set by backend)
- Refresh token on 401 response, retry original request once
- On refresh failure, redirect to login

### Global 401/403 handling
```tsx
// shared/lib/api-client.ts
export async function apiFetch<T>(url: string, options?: RequestInit): Promise<T> {
  const response = await fetch(url, {
    ...options,
    headers: {
      'Content-Type': 'application/json',
      ...getAuthHeaders(),
      ...options?.headers,
    },
  })

  // Capture correlation ID for error reporting
  const correlationId = response.headers.get('X-Correlation-ID')

  if (response.status === 401) {
    const refreshed = await tryRefreshToken()
    if (refreshed) return apiFetch<T>(url, options) // retry once
    redirectToLogin()
    throw new AuthError('Session expired')
  }

  if (response.status === 403) {
    throw new ForbiddenError('Insufficient permissions')
  }

  if (!response.ok) {
    const body = await response.json().catch(() => ({}))
    const error = transformApiError(response, body)
    if (correlationId) error.correlationId = correlationId
    throw error
  }

  return response.json()
}
```

### Error transformer

Canonical function to unwrap FastAPI's `detail` envelope and handle Pydantic 422 validation errors:

```tsx
function transformApiError(response: Response, body: unknown): AppError {
  if (!navigator.onLine || response.status === 0) return new NetworkError()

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

All `AppError` subclasses carry an optional `correlationId?: string` field, set by `apiFetch` when the response includes an `X-Correlation-ID` header. Include this ID in error reports for backend trace correlation.

### Rules
- All service layer calls use `apiFetch`, never raw `fetch`
- Route definitions wrap protected routes in `<ProtectedRoute>`
- Redirect back to original page after login via `location.state.from`

---

## Error Handling

### Error boundary template
```tsx
interface ErrorBoundaryProps {
  fallback?: React.ReactNode
  onReset?: () => void
  children: React.ReactNode
}

export class ErrorBoundary extends React.Component<ErrorBoundaryProps, { error: Error | null }> {
  state = { error: null }

  static getDerivedStateFromError(error: Error) {
    return { error }
  }

  componentDidCatch(error: Error, info: React.ErrorInfo) {
    console.error('ErrorBoundary caught:', error, info)
  }

  reset = () => {
    this.setState({ error: null })
    this.props.onReset?.()
  }

  render() {
    if (this.state.error) {
      return this.props.fallback ?? <ErrorFallback error={this.state.error} onReset={this.reset} />
    }
    return this.props.children
  }
}
```

### Nested error boundary strategy

Scope error boundaries at multiple levels to isolate failures. A crash in a widget should not take down the page.

| Scope | When | Fallback |
|---|---|---|
| **Page-level** | Wrap each page in router — prevents full app crash | Full-page error with "Go Home" and "Try Again" |
| **Feature-level** | Wrap independent features within a page (e.g., activity feed widget) | Section placeholder with "Retry" |
| **Widget-level** | Wrap non-critical widgets (e.g., recommendations sidebar) | Silent failure or minimal "Unavailable" text |
| **Never app-level only** | A single top-level boundary loses all page context | — |

```tsx
// Page-level
<ErrorBoundary fallback={<PageErrorFallback />}>
  <OrderDetailPage />
</ErrorBoundary>

// Feature-level within a page
function OrderDetailPage() {
  return (
    <>
      <OrderHeader />
      <ErrorBoundary fallback={<SectionError title="Activity unavailable" />}>
        <ActivityFeed />
      </ErrorBoundary>
    </>
  )
}
```

### Error boundaries vs query errors

By default, TanStack Query handles errors via the hook's `error` property — these do NOT trigger error boundaries. Error boundaries catch render-time crashes (uncaught exceptions during rendering). To route query errors to an error boundary, use `throwOnError: true` on query options. Default approach: handle query errors inline via hooks, reserve error boundaries for unexpected render crashes.

### Error reporting integration

```tsx
componentDidCatch(error: Error, info: React.ErrorInfo) {
  // Development: log to console
  if (import.meta.env.DEV) {
    console.error('ErrorBoundary caught:', error, info)
  }
  // Production: report to observability service
  errorReporter.captureException(error, { componentStack: info.componentStack })
}
```

### Dev vs prod error display

```tsx
function ErrorFallback({ error, onReset }: { error: Error; onReset: () => void }) {
  return (
    <div role="alert">
      <p>Something went wrong</p>
      {import.meta.env.DEV && (
        <pre className="mt-2 text-xs text-muted-foreground">{error.message}\n{error.stack}</pre>
      )}
      <Button onClick={onReset}>Try again</Button>
    </div>
  )
}
```

### Recovery patterns
```tsx
// Reset — re-mount children
<ErrorBoundary onReset={() => queryClient.invalidateQueries()}>
  <OrderList />
</ErrorBoundary>

// Retry — user-triggered
function ErrorFallback({ error, onReset }: { error: Error; onReset: () => void }) {
  return (
    <div role="alert">
      <p>Something went wrong: {error.message}</p>
      <Button onClick={onReset}>Try again</Button>
    </div>
  )
}
```

### Error display decision matrix
| Error Type | Display | Example |
|---|---|---|
| Form validation | Inline under field | "Email is required" |
| API mutation failure | Toast notification | "Failed to create order" |
| API query failure | Inline error state in component | Error fallback with retry |
| 401/403 | Redirect to login / forbidden page | — |
| 404 | Full error page | NotFoundPage |
| Network failure | Toast + retry option | "Connection lost. Retry?" |
| Unhandled exception | Error boundary fallback | "Something went wrong" |

### useToast() hook
```tsx
interface Toast {
  id: string
  title: string
  description?: string
  variant: 'default' | 'success' | 'error' | 'warning'
  duration?: number
  action?: { label: string; onClick: () => void }
}

// Usage
const { toast } = useToast()

toast({ title: 'Order created', variant: 'success' })
toast({ title: 'Failed to save', description: error.message, variant: 'error' })
```

### Toast auto-dismiss timing rules

| Variant | Duration | Rationale |
|---|---|---|
| `success` | 3 seconds | User needs brief confirmation |
| `error` | 8 seconds or manual dismiss | User needs time to read and act |
| `warning` | 5 seconds | Important but not blocking |
| `default` / `info` | 4 seconds | General notification |

### Action toasts (with undo)

```tsx
// Undo pattern for destructive actions
toast({
  title: 'Order deleted',
  action: { label: 'Undo', onClick: () => restoreOrder(orderId) },
  duration: 6000,
  variant: 'default',
})
```

### Toast queue management

- Maximum 3 toasts visible at once — new toasts push oldest off screen.
- Toasts stack from the bottom-right.
- Hovering over a toast pauses its auto-dismiss timer.

### Global error handler
```tsx
// In QueryClient setup
const queryClient = new QueryClient({
  defaultOptions: {
    mutations: {
      onError: (error) => {
        if (error instanceof ApiError) {
          toast({ title: error.userMessage, variant: 'error' })
        }
      },
    },
  },
})
```

---

## Modal/Dialog Patterns

### Modal state management
```tsx
// Use simple state for single modal
const [isOpen, setIsOpen] = useState(false)

// Use discriminated union for multiple modals on one page
type ModalState =
  | { type: 'closed' }
  | { type: 'create' }
  | { type: 'edit'; orderId: string }
  | { type: 'delete'; orderId: string }

const [modal, setModal] = useState<ModalState>({ type: 'closed' })
```

### Compound component pattern
```tsx
export function ConfirmDialog({
  open,
  onOpenChange,
  title,
  description,
  onConfirm,
  destructive = false,
}: ConfirmDialogProps) {
  return (
    <Dialog open={open} onOpenChange={onOpenChange}>
      <DialogContent>
        <DialogHeader>
          <DialogTitle>{title}</DialogTitle>
          <DialogDescription>{description}</DialogDescription>
        </DialogHeader>
        <DialogFooter>
          <Button variant="outline" onClick={() => onOpenChange(false)}>Cancel</Button>
          <Button variant={destructive ? 'destructive' : 'default'} onClick={onConfirm}>
            Confirm
          </Button>
        </DialogFooter>
      </DialogContent>
    </Dialog>
  )
}
```

### Form-in-modal pattern
```tsx
export function CreateOrderDialog({ open, onOpenChange }: DialogProps) {
  const form = useForm<CreateOrderInput>({ resolver: zodResolver(createOrderSchema) })
  const { mutate, isPending } = useCreateOrder()

  const handleSubmit = form.handleSubmit((data) => {
    mutate(data, {
      onSuccess: () => {
        onOpenChange(false)
        form.reset()
      },
    })
  })

  return (
    <Dialog open={open} onOpenChange={(v) => { if (!v) form.reset(); onOpenChange(v) }}>
      <DialogContent>
        <form onSubmit={handleSubmit}>
          {/* form fields */}
          <Button type="submit" disabled={isPending}>Create</Button>
        </form>
      </DialogContent>
    </Dialog>
  )
}
```

### Nested modal handling

When a modal needs to open another modal (e.g., a confirmation within a form dialog), stack them. The inner modal should not close the outer modal.

```tsx
function EditOrderDialog({ open, onOpenChange }: DialogProps) {
  const [confirmOpen, setConfirmOpen] = useState(false)
  const form = useForm<UpdateOrderInput>()

  const handleClose = () => {
    if (form.formState.isDirty) {
      setConfirmOpen(true) // show confirmation instead of closing
    } else {
      onOpenChange(false)
    }
  }

  return (
    <>
      <Dialog open={open} onOpenChange={handleClose}>
        <DialogContent>{/* form fields */}</DialogContent>
      </Dialog>
      <ConfirmDialog
        open={confirmOpen}
        onOpenChange={setConfirmOpen}
        title="Unsaved changes"
        description="You have unsaved changes. Discard them?"
        onConfirm={() => { setConfirmOpen(false); onOpenChange(false); form.reset() }}
      />
    </>
  )
}
```

### URL-driven modals

For modals that should be shareable or survive refresh, drive them from URL search params.

```tsx
function OrderListPage() {
  const [searchParams, setSearchParams] = useSearchParams()
  const editId = searchParams.get('edit')

  return (
    <>
      <OrderTable onEdit={(id) => setSearchParams({ edit: id })} />
      {editId && (
        <EditOrderDialog
          orderId={editId}
          open={!!editId}
          onOpenChange={(open) => {
            if (!open) setSearchParams({})
          }}
        />
      )}
    </>
  )
}
```

### Rules
- Reset form state when modal closes
- Disable submit button while mutation is pending
- Focus trapping is handled by shadcn/ui Dialog (Radix) — do not reimplement
- Close on Escape is built-in — do not override unless there is unsaved data

---

## Form Patterns

### React Hook Form + Zod schema definition

Define the validation schema first, derive the TypeScript type from it. The schema is the single source of truth for field validation.

```tsx
import { z } from 'zod'

const createOrderSchema = z.object({
  customerName: z.string().min(1, 'Customer name is required'),
  email: z.string().email('Invalid email address'),
  lineItems: z.array(z.object({
    productId: z.string().uuid(),
    quantity: z.number().int().min(1, 'Quantity must be at least 1'),
  })).min(1, 'At least one item is required'),
  notes: z.string().max(500).optional(),
})

type CreateOrderInput = z.infer<typeof createOrderSchema>
```

### useForm setup pattern

```tsx
import { useForm } from 'react-hook-form'
import { zodResolver } from '@hookform/resolvers/zod'

export function CreateOrderForm({ onSuccess }: { onSuccess: () => void }) {
  const form = useForm<CreateOrderInput>({
    resolver: zodResolver(createOrderSchema),
    defaultValues: {
      customerName: '',
      email: '',
      lineItems: [{ productId: '', quantity: 1 }],
      notes: '',
    },
  })

  const { mutate, isPending } = useCreateOrder()

  const onSubmit = form.handleSubmit((data) => {
    mutate(data, { onSuccess })
  })

  return (
    <form onSubmit={onSubmit}>
      <FormField
        control={form.control}
        name="customerName"
        render={({ field, fieldState }) => (
          <FormItem>
            <FormLabel>Customer Name</FormLabel>
            <FormControl>
              <Input {...field} />
            </FormControl>
            {fieldState.error && (
              <FormMessage>{fieldState.error.message}</FormMessage>
            )}
          </FormItem>
        )}
      />
      <Button type="submit" disabled={isPending}>Create Order</Button>
    </form>
  )
}
```

### Field error display

Always link error messages to their input via `aria-describedby`. Show errors on blur or submit — not on every keystroke.

```tsx
<Input
  {...field}
  aria-invalid={!!fieldState.error}
  aria-describedby={fieldState.error ? `${field.name}-error` : undefined}
/>
{fieldState.error && (
  <p id={`${field.name}-error`} className="text-sm text-destructive" role="alert">
    {fieldState.error.message}
  </p>
)}
```

### Server-side error mapping to form fields

When the API returns field-level validation errors (422), map them back to the form so they appear inline.

```tsx
const onSubmit = form.handleSubmit((data) => {
  mutate(data, {
    onError: (error) => {
      if (error instanceof ValidationError) {
        // Map server field errors to form fields
        Object.entries(error.fieldErrors).forEach(([field, messages]) => {
          form.setError(field as keyof CreateOrderInput, {
            type: 'server',
            message: messages[0],
          })
        })
      }
    },
  })
})
```

---

## Loading States

### Skeleton vs spinner decision
| Scenario | Use |
|---|---|
| Page/section first load | Skeleton (matches layout shape) |
| Button action in progress | Spinner inside button + disabled state |
| Background refetch | No indicator (data stays visible) |
| Inline data refresh | Subtle spinner near refreshed element |
| Full page transition | Skeleton or loading page |

### Partial loading pattern
```tsx
export function OrderPage() {
  const { data: order, isLoading } = useOrder(id)
  const { data: activity, isLoading: activityLoading } = useOrderActivity(id)

  if (isLoading) return <OrderPageSkeleton />

  // Activity loads independently — show skeleton only for that section
  return (
    <div>
      <OrderHeader order={order} />
      {activityLoading ? <ActivitySkeleton /> : <ActivityFeed items={activity} />}
    </div>
  )
}
```

### Suspense integration
```tsx
// For lazy-loaded routes
const OrderPage = React.lazy(() => import('./pages/OrderPage'))

// In router
<Suspense fallback={<PageSkeleton />}>
  <OrderPage />
</Suspense>
```

### Loading state in TanStack Query
```tsx
// Use isLoading for first load, isFetching for refetch
const { data, isLoading, isFetching, isError, error } = useOrders()

// isLoading = no cached data + fetching (show skeleton)
// isFetching = refetching in background (data already visible, optional indicator)
```

---

## Optimistic Updates

### TanStack Query optimistic update pattern
```tsx
export function useUpdateOrder() {
  const queryClient = useQueryClient()

  return useMutation({
    mutationFn: orderApi.update,
    onMutate: async (updated) => {
      // Cancel in-flight queries
      await queryClient.cancelQueries({ queryKey: orderKeys.detail(updated.id) })

      // Snapshot previous value
      const previous = queryClient.getQueryData(orderKeys.detail(updated.id))

      // Optimistic update
      queryClient.setQueryData(orderKeys.detail(updated.id), (old: Order) => ({
        ...old,
        ...updated,
      }))

      return { previous }
    },
    onError: (_err, updated, context) => {
      // Rollback on failure
      if (context?.previous) {
        queryClient.setQueryData(orderKeys.detail(updated.id), context.previous)
      }
    },
    onSettled: (_data, _err, updated) => {
      // Always refetch to ensure server state
      queryClient.invalidateQueries({ queryKey: orderKeys.detail(updated.id) })
    },
  })
}
```

### When to use optimistic vs pessimistic
| Scenario | Strategy |
|---|---|
| Toggle, status change, reorder | Optimistic — instant feedback |
| Create new entity | Pessimistic — wait for server ID |
| Delete | Optimistic with undo option |
| Payment, destructive action | Pessimistic — must confirm server success |

---

## Pagination & Infinite Scroll

### useInfiniteQuery pattern
```tsx
export function useInfiniteOrders(params?: ListParams) {
  return useInfiniteQuery({
    queryKey: orderKeys.list(params),
    queryFn: ({ pageParam }) => orderApi.list({ ...params, cursor: pageParam }),
    initialPageParam: undefined as string | undefined,
    getNextPageParam: (lastPage) => lastPage.nextCursor ?? undefined,
  })
}
```

### Scroll detection pattern
```tsx
export function useIntersectionObserver(
  ref: React.RefObject<Element>,
  callback: () => void,
  options?: IntersectionObserverInit,
) {
  useEffect(() => {
    const element = ref.current
    if (!element) return

    const observer = new IntersectionObserver(([entry]) => {
      if (entry.isIntersecting) callback()
    }, options)

    observer.observe(element)
    return () => observer.disconnect()
  }, [ref, callback, options])
}

// Usage in component
const loadMoreRef = useRef<HTMLDivElement>(null)
const { fetchNextPage, hasNextPage, isFetchingNextPage } = useInfiniteOrders()

useIntersectionObserver(loadMoreRef, () => {
  if (hasNextPage && !isFetchingNextPage) fetchNextPage()
})

return (
  <>
    {/* list items */}
    <div ref={loadMoreRef} />
    {isFetchingNextPage && <Spinner />}
  </>
)
```

---

## Event Bus Convention

### Typed event bus implementation
```tsx
// shared/lib/event-bus.ts
type EventMap = {
  'order:created': { id: string; title: string }
  'order:deleted': { id: string }
  'customer:switched': { customerId: string }
  'auth:expired': undefined
}

type EventHandler<T> = (payload: T) => void

class TypedEventBus {
  private handlers = new Map<string, Set<(payload: any) => void>>()

  on<K extends keyof EventMap>(event: K, handler: EventHandler<EventMap[K]>): () => void {
    if (!this.handlers.has(event)) this.handlers.set(event, new Set())
    this.handlers.get(event)!.add(handler)
    return () => this.handlers.get(event)?.delete(handler)
  }

  emit<K extends keyof EventMap>(event: K, payload: EventMap[K]): void {
    const handlers = this.handlers.get(event)
    if (import.meta.env.DEV && (!handlers || handlers.size === 0)) {
      console.warn(`[EventBus] Event "${event}" emitted with no subscribers`)
    }
    handlers?.forEach((handler) => handler(payload))
  }
}

export const eventBus = new TypedEventBus()
```

### Hook for subscription with cleanup
```tsx
export function useEventBus<K extends keyof EventMap>(event: K, handler: EventHandler<EventMap[K]>) {
  const stableHandler = useRef(handler)
  stableHandler.current = handler

  useEffect(() => {
    return eventBus.on(event, (payload) => stableHandler.current(payload))
  }, [event])
}
```

### Event naming convention
- Format: `domain:action` (lowercase, colon-separated)
- Actions use past tense: `created`, `updated`, `deleted`, `expired`
- Never use events for parent-child communication — use props

### Payload size guidelines

- Keep payloads small — include only IDs and essential metadata, not full objects.
- If a subscriber needs the full entity, it should fetch it via its own query hook using the ID from the event.
- Maximum recommended payload: under 1KB. If you need more, rethink the design.

### Debugging in dev

```tsx
// Enable in development to log all event bus traffic
if (import.meta.env.DEV) {
  const originalEmit = eventBus.emit.bind(eventBus)
  eventBus.emit = (event, payload) => {
    console.debug(`[EventBus] ${event}`, payload)
    originalEmit(event, payload)
  }
}
```

### Event ordering guarantees

Events are delivered synchronously in registration order. Do not rely on ordering across different event types. If you need guaranteed sequencing, combine the events into a single event with a richer payload, or use XState to model the sequence.

### When to use event bus vs shared state
| Scenario | Use |
|---|---|
| Cross-domain side effects (e.g., order created -> dashboard refreshes) | Event bus |
| Shared UI state (e.g., sidebar open) | Shared context/state |
| Parent-child communication | Props and callbacks |
| Same-domain state | Local state or machine |

---

## Query Key Factory

### Full pattern
```tsx
// domains/{context}/hooks/keys.ts
export const orderKeys = {
  all: ['orders'] as const,
  lists: () => [...orderKeys.all, 'list'] as const,
  list: (params?: ListParams) => [...orderKeys.lists(), params] as const,
  details: () => [...orderKeys.all, 'detail'] as const,
  detail: (id: string) => [...orderKeys.details(), id] as const,
  activity: (id: string) => [...orderKeys.detail(id), 'activity'] as const,
}
```

### Key hierarchy
```
['orders']                              <- invalidate everything
['orders', 'list']                      <- invalidate all lists
['orders', 'list', { status: 'active' }] <- specific list
['orders', 'detail']                    <- invalidate all details
['orders', 'detail', '123']             <- specific detail
['orders', 'detail', '123', 'activity'] <- nested resource
```

### Invalidation strategy
```tsx
// After create: invalidate all lists (new item appears)
queryClient.invalidateQueries({ queryKey: orderKeys.lists() })

// After update: invalidate specific detail + all lists
queryClient.invalidateQueries({ queryKey: orderKeys.detail(id) })
queryClient.invalidateQueries({ queryKey: orderKeys.lists() })

// After delete: remove from cache + invalidate lists
queryClient.removeQueries({ queryKey: orderKeys.detail(id) })
queryClient.invalidateQueries({ queryKey: orderKeys.lists() })

// Nuclear option: invalidate everything for the domain
queryClient.invalidateQueries({ queryKey: orderKeys.all })
```

---

## React 18+ Patterns

### useTransition for non-blocking updates
```tsx
export function OrderSearch() {
  const [query, setQuery] = useState('')
  const [deferredQuery, setDeferredQuery] = useState('')
  const [isPending, startTransition] = useTransition()

  const handleChange = (value: string) => {
    setQuery(value)                              // urgent: update input immediately
    startTransition(() => setDeferredQuery(value)) // non-urgent: filter list later
  }

  return (
    <>
      <Input value={query} onChange={(e) => handleChange(e.target.value)} />
      {isPending && <Spinner className="size-4" />}
      <OrderList filter={deferredQuery} />
    </>
  )
}
```

### Suspense for lazy loading
```tsx
// Code-split routes
const OrderPage = React.lazy(() => import('@/pages/OrderPage'))
const ProductPage = React.lazy(() => import('@/pages/ProductPage'))

// Wrap in Suspense at route level
<Route path="/orders/:id" element={
  <Suspense fallback={<PageSkeleton />}>
    <OrderPage />
  </Suspense>
} />
```

### When to use each
| Pattern | When |
|---|---|
| `useTransition` | Filtering, search, tab switching — keep UI responsive |
| `Suspense` + `React.lazy` | Route-level code splitting |
| `useDeferredValue` | Deferring expensive child renders from parent state |

### Server component awareness

This project uses client-side React (Vite SPA), not a server-component framework. If migrating to a framework with server components (Next.js, Remix):
- Components are client components by default in this codebase — no `'use client'` directive needed now.
- Hooks (`useState`, `useEffect`, `useContext`) only work in client components.
- When the time comes, identify leaf components that only render props (no hooks, no interactivity) as server component candidates.

---

## TypeScript Strict Patterns

### Branded types for domain IDs

Prevent passing an Order ID where a Customer ID is expected. Branded types add compile-time safety with zero runtime cost.

```tsx
type Brand<T, B extends string> = T & { readonly __brand: B }

type OrderId = Brand<string, 'OrderId'>
type CustomerId = Brand<string, 'CustomerId'>
type ProductId = Brand<string, 'ProductId'>

// Constructor functions
const OrderId = (id: string) => id as OrderId
const CustomerId = (id: string) => id as CustomerId

// Usage — compiler catches misuse
function getOrder(id: OrderId): Promise<Order> { /* ... */ }

getOrder(OrderId('abc-123'))     // OK
getOrder(CustomerId('abc-123'))  // Compile error
```

### Utility type patterns

```tsx
// Pick only what a component needs from a large type
type OrderSummary = Pick<Order, 'id' | 'customerName' | 'status' | 'total'>

// Omit server-managed fields for create payloads
type CreateOrderData = Omit<Order, 'id' | 'createdAt' | 'updatedAt'>

// Record for lookup maps
type StatusLabels = Record<OrderStatus, string>
const statusLabels: StatusLabels = {
  pending: 'Pending',
  confirmed: 'Confirmed',
  shipped: 'Shipped',
  delivered: 'Delivered',
}

// Partial for update payloads (only changed fields)
type UpdateOrderData = Partial<Pick<Order, 'customerName' | 'notes' | 'status'>>
```

### Generic component typing

```tsx
// Generic list component that works with any item type
interface DataListProps<T> {
  items: T[]
  renderItem: (item: T) => React.ReactNode
  keyExtractor: (item: T) => string
  emptyMessage?: string
}

export function DataList<T>({ items, renderItem, keyExtractor, emptyMessage }: DataListProps<T>) {
  if (items.length === 0) return <EmptyState message={emptyMessage} />
  return (
    <ul>
      {items.map((item) => (
        <li key={keyExtractor(item)}>{renderItem(item)}</li>
      ))}
    </ul>
  )
}

// Usage — T is inferred
<DataList
  items={orders}
  renderItem={(order) => <OrderCard order={order} />}
  keyExtractor={(order) => order.id}
/>
```

### Error handling in catch blocks
```tsx
// Always type catch as unknown
try {
  await orderApi.create(data)
} catch (error: unknown) {
  if (error instanceof ApiError) {
    toast({ title: error.userMessage, variant: 'error' })
  } else if (error instanceof Error) {
    toast({ title: error.message, variant: 'error' })
  } else {
    toast({ title: 'An unexpected error occurred', variant: 'error' })
  }
}
```

### Exhaustive switch with discriminated unions
```tsx
type OrderStatus = 'pending' | 'confirmed' | 'shipped' | 'delivered'

function getStatusColor(status: OrderStatus): string {
  switch (status) {
    case 'pending': return 'text-muted-foreground'
    case 'confirmed': return 'text-blue-500'
    case 'shipped': return 'text-amber-500'
    case 'delivered': return 'text-green-500'
    default: {
      const _exhaustive: never = status
      return _exhaustive
    }
  }
}
```

### Const assertions
```tsx
// Use as const for literal types
const ORDER_STATUSES = ['pending', 'confirmed', 'shipped', 'delivered'] as const
type OrderStatus = (typeof ORDER_STATUSES)[number]

// Query keys benefit from const assertions (see Query Key Factory)
```

### Template literal types for events
```tsx
type Domain = 'order' | 'customer' | 'auth'
type Action = 'created' | 'updated' | 'deleted'
type EventName = `${Domain}:${Action}`
// Result: 'order:created' | 'order:updated' | ... (all combinations)
```

---

## XState v5 Patterns

### Machine definition with typed context
```tsx
import { setup, assign } from 'xstate'

const authMachine = setup({
  types: {
    context: {} as {
      email: string
      error: string | null
      attempts: number
    },
    events: {} as
      | { type: 'LOGIN'; email: string }
      | { type: 'VERIFY'; token: string }
      | { type: 'RETRY' },
  },
  actors: {
    performLogin: fromPromise(async ({ input }: { input: { email: string } }) => {
      return authApi.login(input.email)
    }),
  },
}).createMachine({
  id: 'auth',
  initial: 'idle',
  context: { email: '', error: null, attempts: 0 },
  states: {
    idle: {
      on: {
        LOGIN: {
          target: 'authenticating',
          actions: assign({ email: ({ event }) => event.email }),
        },
      },
    },
    authenticating: {
      invoke: {
        src: 'performLogin',
        input: ({ context }) => ({ email: context.email }),
        onDone: 'waiting',
        onError: {
          target: 'error',
          actions: assign({ error: ({ event }) => event.error.message }),
        },
      },
    },
    waiting: { on: { VERIFY: 'verifying' } },
    verifying: {
      invoke: {
        src: 'verifyToken',
        onDone: 'authenticated',
        onError: 'error',
      },
    },
    authenticated: { type: 'final' },
    error: {
      on: {
        RETRY: {
          target: 'idle',
          actions: assign({ error: null, attempts: ({ context }) => context.attempts + 1 }),
        },
      },
    },
  },
})
```

### Guards and actions typing

```tsx
const orderMachine = setup({
  types: {
    context: {} as { items: OrderItem[]; total: number },
    events: {} as
      | { type: 'ADD_ITEM'; item: OrderItem }
      | { type: 'SUBMIT' },
  },
  guards: {
    hasItems: ({ context }) => context.items.length > 0,
    underLimit: ({ context }) => context.total < 10_000,
  },
  actions: {
    addItem: assign({
      items: ({ context, event }) => {
        if (event.type !== 'ADD_ITEM') return context.items
        return [...context.items, event.item]
      },
    }),
    recalcTotal: assign({
      total: ({ context }) => context.items.reduce((sum, i) => sum + i.price * i.quantity, 0),
    }),
  },
}).createMachine({
  // ...
  states: {
    editing: {
      on: {
        ADD_ITEM: { actions: ['addItem', 'recalcTotal'] },
        SUBMIT: { target: 'submitting', guard: 'hasItems' },
      },
    },
  },
})
```

### Spawned actor patterns

```tsx
// Parent machine spawns child actors for concurrent sub-processes
const workflowMachine = setup({
  actors: {
    stepMachine: stepMachine,
  },
}).createMachine({
  // ...
  states: {
    running: {
      invoke: {
        src: 'stepMachine',
        id: 'currentStep',
        input: ({ context }) => ({ stepId: context.currentStepId }),
        onDone: 'nextStep',
      },
    },
  },
})
```

### DevTools integration

```tsx
// Enable XState inspector in development
import { createBrowserInspector } from '@statelyai/inspect'

const inspector = import.meta.env.DEV ? createBrowserInspector() : undefined

// Pass to actor creation
const actor = createActor(orderMachine, { inspect: inspector?.inspect })
```

### Testing machines
```tsx
import { createActor } from 'xstate'

test('auth machine transitions from idle to authenticating on LOGIN', () => {
  const actor = createActor(authMachine).start()

  actor.send({ type: 'LOGIN', email: 'test@example.com' })

  expect(actor.getSnapshot().value).toBe('authenticating')
  expect(actor.getSnapshot().context.email).toBe('test@example.com')

  actor.stop()
})
```

### When NOT to use machines
- Simple boolean toggles (modal open/close) — use `useState`
- Server state — use TanStack Query
- Form state — use React Hook Form
- Theme/locale — use React Context
- Only use machines for flows with 3+ states and complex transitions

---

## TanStack Query v5 Patterns

### QueryClient configuration
```tsx
const queryClient = new QueryClient({
  defaultOptions: {
    queries: {
      staleTime: 30_000,          // 30s — data considered fresh
      gcTime: 5 * 60_000,         // 5m — garbage collect unused cache
      retry: 1,                    // 1 retry on failure
      refetchOnWindowFocus: false, // disable aggressive refetch
    },
    mutations: {
      onError: (error) => {
        if (error instanceof ApiError) {
          toast({ title: error.userMessage, variant: 'error' })
        }
      },
    },
  },
})
```

### Stale time vs GC time
| Setting | Purpose | Default |
|---|---|---|
| `staleTime` | How long data is "fresh" — no refetch while fresh | 30s |
| `gcTime` | How long unused cache stays in memory | 5 minutes |

Override per-query when needed:
```tsx
// Dashboard — refetch often
useQuery({ queryKey: dashboardKeys.summary(), queryFn: ..., staleTime: 10_000 })

// User profile — rarely changes
useQuery({ queryKey: userKeys.profile(), queryFn: ..., staleTime: 5 * 60_000 })
```

### Prefetching on hover

Preload data when the user hovers over a link so it is ready when they navigate.

```tsx
function OrderListItem({ order }: { order: OrderSummary }) {
  const queryClient = useQueryClient()

  const handleMouseEnter = () => {
    queryClient.prefetchQuery({
      queryKey: orderKeys.detail(order.id),
      queryFn: () => orderApi.getById(order.id),
      staleTime: 30_000,
    })
  }

  return (
    <Link to={`/orders/${order.id}`} onMouseEnter={handleMouseEnter}>
      {order.customerName}
    </Link>
  )
}
```

### Placeholder data pattern

Show previously loaded data as a placeholder while fetching a new item.

```tsx
function useOrder(id: string) {
  const queryClient = useQueryClient()

  return useQuery({
    queryKey: orderKeys.detail(id),
    queryFn: () => orderApi.getById(id),
    placeholderData: () => {
      // Try to find this order in a cached list query
      const lists = queryClient.getQueriesData<Order[]>({ queryKey: orderKeys.lists() })
      for (const [, data] of lists) {
        const found = data?.find(order => order.id === id)
        if (found) return found
      }
      return undefined
    },
  })
}
```

### Query cancellation

Cancel in-flight queries when the user navigates away or changes filters.

```tsx
function useOrders(params: ListParams) {
  return useQuery({
    queryKey: orderKeys.list(params),
    queryFn: ({ signal }) => orderApi.list(params, signal), // pass AbortSignal
  })
}

// In the service layer
const orderApi = {
  list: async (params: ListParams, signal?: AbortSignal) => {
    return apiFetch<OrderListResponse>(`/api/v1/orders?${toQuery(params)}`, { signal })
      .then(orderAdapter.fromListResponse)
  },
}
```

### Dependent queries
```tsx
export function useOrderActivity(orderId: string) {
  const { data: order } = useOrder(orderId)

  return useQuery({
    queryKey: orderKeys.activity(orderId),
    queryFn: () => orderApi.getActivity(orderId),
    enabled: !!order, // only fetch when parent data is available
  })
}
```

### Background refetch
```tsx
// Polling for real-time data
useQuery({
  queryKey: orderKeys.detail(id),
  queryFn: () => orderApi.getById(id),
  refetchInterval: order?.status === 'processing' ? 5_000 : false,
})
```

---

## Environment Configuration

### Vite env variables
```tsx
// Access via import.meta.env
const apiUrl = import.meta.env.VITE_API_URL
const appEnv = import.meta.env.VITE_APP_ENV
```

### VITE_* naming convention
- All client-exposed env vars MUST be prefixed with `VITE_`
- Non-prefixed vars are NOT available in client code (by design)

```env
# .env
VITE_API_URL=http://localhost:8000
VITE_APP_ENV=development
VITE_ENABLE_MOCKS=true
```

### Runtime config injection for Docker

In Docker, environment variables are baked in at build time with Vite. For runtime configuration (different values per deployment without rebuilding), inject config via a script tag.

```html
<!-- index.html -->
<script src="/config.js"></script>
```

```js
// public/config.js (overwritten by Docker entrypoint)
window.__APP_CONFIG__ = {
  apiUrl: 'http://localhost:8000',
  appEnv: 'development',
}
```

```tsx
// shared/config/env.ts
interface AppConfig {
  apiUrl: string
  appEnv: 'development' | 'staging' | 'production'
  enableMocks: boolean
}

const runtimeConfig = (window as any).__APP_CONFIG__ ?? {}

export const config: AppConfig = {
  apiUrl: runtimeConfig.apiUrl ?? import.meta.env.VITE_API_URL ?? 'http://localhost:8000',
  appEnv: runtimeConfig.appEnv ?? (import.meta.env.VITE_APP_ENV as AppConfig['appEnv']) ?? 'development',
  enableMocks: import.meta.env.VITE_ENABLE_MOCKS === 'true',
}
```

### Feature flag access pattern

```tsx
// shared/config/features.ts
export const features = {
  newCheckout: config.appEnv !== 'production' || window.__APP_CONFIG__?.features?.newCheckout,
  darkMode: true, // always enabled
} as const

// Usage in components
function OrderPage() {
  if (features.newCheckout) {
    return <NewCheckoutFlow />
  }
  return <LegacyCheckout />
}
```

### Module aliases
```tsx
// vite.config.ts
resolve: {
  alias: {
    '@': path.resolve(__dirname, './src'),
  },
}

// Usage
import { Button } from '@/shared/components/ui/Button'
import { useAuth } from '@/shared/hooks/useAuth'
import { orderKeys } from '@/domains/order/hooks/keys'
```

---

## Design System (shadcn/ui)

### Component customization
- shadcn components live in `shared/components/ui/`
- They are copy-pasted source code — modify directly
- Use Tailwind classes for visual changes
- Use CVA for variant patterns

### CVA (class-variance-authority) for variants
```tsx
import { cva, type VariantProps } from 'class-variance-authority'

const badgeVariants = cva(
  'inline-flex items-center rounded-md border px-2.5 py-0.5 text-xs font-semibold',
  {
    variants: {
      variant: {
        default: 'border-transparent bg-primary text-primary-foreground',
        secondary: 'border-transparent bg-secondary text-secondary-foreground',
        destructive: 'border-transparent bg-destructive text-destructive-foreground',
        outline: 'text-foreground',
      },
    },
    defaultVariants: { variant: 'default' },
  },
)

interface BadgeProps extends React.HTMLAttributes<HTMLDivElement>, VariantProps<typeof badgeVariants> {}

export function Badge({ className, variant, ...props }: BadgeProps) {
  return <div className={cn(badgeVariants({ variant }), className)} {...props} />
}
```

### Dark mode toggle

Use a context provider and CSS class strategy. The `dark` class on the `<html>` element activates dark mode variables.

```tsx
// shared/hooks/useTheme.ts
type Theme = 'light' | 'dark' | 'system'

export function useTheme() {
  const [theme, setTheme] = useState<Theme>(
    () => (localStorage.getItem('theme') as Theme) ?? 'system',
  )

  useEffect(() => {
    const root = document.documentElement
    const systemDark = window.matchMedia('(prefers-color-scheme: dark)').matches
    const isDark = theme === 'dark' || (theme === 'system' && systemDark)

    root.classList.toggle('dark', isDark)
    localStorage.setItem('theme', theme)
  }, [theme])

  return { theme, setTheme }
}
```

### Custom color palette

Define brand colors as CSS custom properties. All components reference these variables, so changing the palette updates the entire UI.

```css
/* globals.css */
:root {
  --background: 0 0% 100%;
  --foreground: 222.2 84% 4.9%;
  --primary: 186 100% 42%;           /* brand cyan-teal */
  --primary-foreground: 0 0% 100%;
  --secondary: 210 40% 96%;
  --accent: 186 80% 90%;
  --destructive: 0 84% 60%;
  --muted: 210 40% 96%;
  --muted-foreground: 215 16% 47%;
}

.dark {
  --background: 222.2 84% 4.9%;
  --foreground: 210 40% 98%;
  --primary: 186 100% 50%;
  --primary-foreground: 222.2 84% 4.9%;
  /* ... remaining dark overrides */
}
```

### Typography scale

Use Tailwind's type scale consistently. Do not introduce custom font sizes.

| Element | Class | Usage |
|---|---|---|
| Page title | `text-2xl font-bold tracking-tight` | Top of page |
| Section heading | `text-lg font-semibold` | Card/section headers |
| Body text | `text-sm` | Default content |
| Small/label | `text-xs text-muted-foreground` | Timestamps, metadata |
| Code | `font-mono text-sm` | Inline code, IDs |

### When to wrap vs extend shadcn components
| Scenario | Approach |
|---|---|
| Adding default props or domain logic | Wrap: create domain component that uses shadcn |
| Adding a new visual variant | Extend: add to CVA variants in the shadcn source |
| Combining multiple shadcn components | Wrap: create compound component |
| One-off style change | Use `className` prop at usage site |

---

## Hooks

### API hooks
```tsx
// useOrders.ts — list hook
export function useOrders(params?: ListParams) {
  return useQuery({
    queryKey: orderKeys.list(params),
    queryFn: () => orderApi.list(params),
  })
}

// useCreateOrder.ts — mutation hook
export function useCreateOrder() {
  const queryClient = useQueryClient()
  return useMutation({
    mutationFn: orderApi.create,
    onSuccess: () => queryClient.invalidateQueries({ queryKey: orderKeys.lists() }),
  })
}
```

### Rules
- One hook per file
- API hooks use TanStack Query
- Use query key factory for all keys
- Mutations invalidate relevant queries on success
- Feature hooks that wrap queries must expose `isLoading` and `error` alongside domain-specific return values

---

## Service Layer

```tsx
// real-order-api.ts
export const orderApi = {
  list: async (params?: ListParams): Promise<Order[]> => {
    return apiFetch<OrderListResponse>(`/api/v1/orders?${toQuery(params)}`)
      .then(orderAdapter.fromListResponse)
  },
  create: async (data: CreateOrderData): Promise<Order> => {
    return apiFetch<OrderResponse>('/api/v1/orders', {
      method: 'POST',
      body: JSON.stringify(orderAdapter.toCreateRequest(data)),
    }).then(orderAdapter.fromResponse)
  },
}
```

### Rules
- All API calls go through adapter for transformation
- All API calls use `apiFetch` (not raw `fetch`)
- JSON field names from API are `camelCase` — adapter maps to domain types
- Error responses are typed and handled consistently

### Test-time service injection

For component tests, inject services via React Context without rebuilding:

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

---

## Styling

- TailwindCSS v4 utilities only — no custom CSS unless absolutely necessary
- Design system tokens via CSS variables (colors, spacing, typography)
- Responsive: mobile-first approach
- Dark mode: use `dark:` variants
- Use `cn()` utility (clsx + tailwind-merge) for conditional classes

---

## Accessibility

- All interactive elements must be keyboard navigable
- `aria-label` on icon-only buttons
- `aria-live` for dynamic content updates
- Focus management on route changes and modals
- Minimum touch target: 44x44px
- Color contrast: WCAG 2.1 AA minimum
- Form inputs must have associated labels (visible or `sr-only`)
- Error messages linked to inputs via `aria-describedby`

---

## Testing

### Test file location
- Component tests: `tests/component/{context}/test_*.tsx`
- All tests run via: `docker compose exec frontend npx vitest --run`

### React Testing Library query priority
| Priority | Query | When |
|---|---|---|
| 1st | `getByRole` | Accessible elements (buttons, headings, inputs) |
| 2nd | `getByLabelText` | Form fields |
| 3rd | `getByText` | Non-interactive text content |
| 4th | `getByTestId` | Last resort — when no accessible query works |

### Query variants
| Variant | Behavior | Use case |
|---|---|---|
| `getBy*` | Throws if not found | Element must exist |
| `queryBy*` | Returns null if not found | Assert element does NOT exist |
| `findBy*` | Async, waits for element | Element appears after async action |

### user-event for interactions
```tsx
import userEvent from '@testing-library/user-event'

test('creates order on form submit', async () => {
  const user = userEvent.setup()
  render(<CreateOrderForm />)

  await user.type(screen.getByLabelText('Customer Name'), 'Acme Corp')
  await user.click(screen.getByRole('button', { name: 'Create' }))

  expect(await screen.findByText('Order created')).toBeInTheDocument()
})
```

### MSW for API mocking
```tsx
import { http, HttpResponse } from 'msw'
import { setupServer } from 'msw/node'

const server = setupServer(
  http.get('/api/v1/orders', () => {
    return HttpResponse.json({ items: [mockOrder], nextCursor: null })
  }),
  http.post('/api/v1/orders', async ({ request }) => {
    const body = await request.json()
    return HttpResponse.json({ id: '1', ...body }, { status: 201 })
  }),
)

beforeAll(() => server.listen())
afterEach(() => server.resetHandlers())
afterAll(() => server.close())
```

### Handler composition for complex scenarios

Compose MSW handlers into reusable sets for different test scenarios.

```tsx
// tests/mocks/handlers/order-handlers.ts
export function orderHandlers(overrides?: { orders?: Order[]; error?: boolean }) {
  const orders = overrides?.orders ?? [mockOrder]
  return [
    http.get('/api/v1/orders', () => {
      if (overrides?.error) return HttpResponse.json({ message: 'Server error' }, { status: 500 })
      return HttpResponse.json({ items: orders, nextCursor: null })
    }),
    http.get('/api/v1/orders/:id', ({ params }) => {
      const found = orders.find(o => o.id === params.id)
      if (!found) return HttpResponse.json({ message: 'Not found' }, { status: 404 })
      return HttpResponse.json(found)
    }),
  ]
}

// Usage in test
server.use(...orderHandlers({ orders: [buildOrder({ status: 'shipped' })] }))
```

### Network error simulation

```tsx
server.use(
  http.get('/api/v1/orders', () => {
    return HttpResponse.error() // simulates network failure
  }),
)
```

### Delay simulation

```tsx
import { delay } from 'msw'

server.use(
  http.get('/api/v1/orders', async () => {
    await delay(2000) // simulate slow network
    return HttpResponse.json({ items: [mockOrder], nextCursor: null })
  }),
)
```

### Custom render with providers
```tsx
// tests/utils/render.tsx
function AllProviders({ children }: { children: React.ReactNode }) {
  const queryClient = new QueryClient({
    defaultOptions: { queries: { retry: false } },
  })

  return (
    <QueryClientProvider client={queryClient}>
      <MemoryRouter>
        <ToastProvider>
          {children}
        </ToastProvider>
      </MemoryRouter>
    </QueryClientProvider>
  )
}

export function renderWithProviders(ui: React.ReactElement) {
  return render(ui, { wrapper: AllProviders })
}
```

### Test data factories
```tsx
// tests/factories/order.ts
export function buildOrder(overrides?: Partial<Order>): Order {
  return {
    id: crypto.randomUUID(),
    customerName: 'Test Customer',
    status: 'pending',
    createdAt: new Date().toISOString(),
    ...overrides,
  }
}

// Usage
const shippedOrder = buildOrder({ status: 'shipped' })
```

### Async testing patterns
```tsx
// Wait for element to appear
expect(await screen.findByText('Success')).toBeInTheDocument()

// Wait for element to disappear
await waitForElementToBeRemoved(() => screen.queryByText('Loading...'))

// Wait for assertion to pass
await waitFor(() => {
  expect(screen.getByRole('list')).toHaveTextContent('Acme Corp')
})
```

### Test scope rules
- Test user behavior, not implementation details
- Do NOT test internal state, hook return values, or component internals
- Each test should represent one user interaction or scenario
- Prefer fewer, meaningful tests over many trivial ones

### Machine testing (XState)

Test state machines as pure functions without rendering components:

```tsx
import { createActor } from 'xstate'

test('checkout: cart → shipping → payment', () => {
  const actor = createActor(checkoutMachine).start()
  expect(actor.getSnapshot().value).toBe('cart')

  actor.send({ type: 'PROCEED' })
  expect(actor.getSnapshot().value).toBe('shipping')

  actor.send({ type: 'CONFIRM_ADDRESS' })
  expect(actor.getSnapshot().value).toBe('payment')
  actor.stop()
})
```

---

## Performance

### React.memo
```tsx
// Use when: component re-renders often with same props, and render is expensive
export const OrderCard = React.memo(function OrderCard({ order }: { order: Order }) {
  return <Card>{/* expensive render */}</Card>
})

// Do NOT use when: props change frequently, component is cheap to render, or component
// uses children (children are new objects every render)
```

### useCallback / useMemo
```tsx
// useCallback — when passing callbacks to memoized children or as effect dependencies
const handleSelect = useCallback((id: string) => {
  setSelectedId(id)
}, [])

// useMemo — when computing derived data is expensive
const sortedOrders = useMemo(
  () => orders.slice().sort((a, b) => b.createdAt.localeCompare(a.createdAt)),
  [orders],
)
```

**Default rule: do NOT use `React.memo`, `useCallback`, or `useMemo` unless you have measured a performance problem.** Premature optimization adds complexity without benefit.

### Virtualized lists

For lists with 100+ items, use virtualization to render only visible items. This prevents DOM bloat and keeps scrolling smooth.

```tsx
import { useVirtualizer } from '@tanstack/react-virtual'

function OrderList({ orders }: { orders: Order[] }) {
  const parentRef = useRef<HTMLDivElement>(null)
  const virtualizer = useVirtualizer({
    count: orders.length,
    getScrollElement: () => parentRef.current,
    estimateSize: () => 64, // estimated row height in px
  })

  return (
    <div ref={parentRef} style={{ height: '600px', overflow: 'auto' }}>
      <div style={{ height: virtualizer.getTotalSize() }}>
        {virtualizer.getVirtualItems().map((virtualRow) => (
          <div
            key={virtualRow.key}
            style={{ height: virtualRow.size, transform: `translateY(${virtualRow.start}px)` }}
          >
            <OrderCard order={orders[virtualRow.index]} />
          </div>
        ))}
      </div>
    </div>
  )
}
```

**When to virtualize:** Lists with 100+ items, tables with 50+ rows, or any scrollable container where DOM node count causes jank.

### Debounced search

Avoid firing an API request on every keystroke. Debounce the search input.

```tsx
export function useDebouncedValue<T>(value: T, delayMs = 300): T {
  const [debounced, setDebounced] = useState(value)

  useEffect(() => {
    const timer = setTimeout(() => setDebounced(value), delayMs)
    return () => clearTimeout(timer)
  }, [value, delayMs])

  return debounced
}

// Usage
function OrderSearch() {
  const [query, setQuery] = useState('')
  const debouncedQuery = useDebouncedValue(query)
  const { data } = useOrders({ search: debouncedQuery })

  return <Input value={query} onChange={(e) => setQuery(e.target.value)} />
}
```

### Web Worker criteria

Move computation to a Web Worker when:
- Processing takes over 50ms and would block the main thread (sorting 10k+ items, CSV parsing).
- The operation does not need DOM access.
- The data can be serialized (no functions, no DOM nodes).

Do not use workers for simple transformations or small data sets — the serialization overhead is not worth it.

### Bundle size awareness
- Use `React.lazy` for route-level code splitting
- Import only what you need from libraries: `import { format } from 'date-fns'` not `import * as dateFns`
- Check bundle impact before adding new dependencies
- Heavy libraries (charts, editors) must be lazy-loaded

### Image optimization
- Use `<img loading="lazy">` for below-fold images
- Serve WebP/AVIF when possible
- Define explicit `width` and `height` to prevent layout shift
- Use responsive `srcset` for different viewports

---

## Import Rules

- Domain MUST NOT import from another domain
- Shared code is the only allowed cross-domain import
- Components MUST NOT import services directly — use hooks
- No circular imports — enforce with ESLint
- Import order (enforced by ESLint):
  1. React/external libraries
  2. `@/shared/*`
  3. `@/domains/*` (same domain only)
  4. Relative imports

Import boundaries are enforced at build time via `eslint-plugin-boundaries`. Cross-domain imports fail CI.

---

## Code Review Checklist

### Frontend-specific review criteria
- [ ] All states handled: loading, error, empty, loaded
- [ ] Error boundaries at page level
- [ ] No direct API calls from components (use hooks)
- [ ] No cross-domain imports (use shared or event bus)
- [ ] Accessibility: keyboard nav, aria labels, focus management
- [ ] TypeScript strict: no `any`, no `as` casts without justification
- [ ] Query keys use factory pattern
- [ ] Mutations invalidate relevant queries
- [ ] Forms validate with Zod schema
- [ ] No `console.log` left in code (use structured logging if needed)
- [ ] New dependencies justified and size-checked
- [ ] Tests cover user behavior, not implementation
- [ ] Loading states use skeleton (not blank screen)
- [ ] Error messages are user-friendly (not raw API errors)
- [ ] No inline styles — use Tailwind utilities
- [ ] Modal/dialog resets state on close
- [ ] Images have width/height and lazy loading
- [ ] RoleGuard uses typed `Role` union (not `string[]`)
- [ ] API errors unwrap FastAPI `detail` envelope via `transformApiError`
- [ ] Correlation IDs captured from error responses
- [ ] Feature hooks expose `isLoading` and `error`

### Performance review criteria
- [ ] No unnecessary re-renders (check React DevTools Profiler)
- [ ] Lists with `map()` have stable `key` props (no index keys for dynamic lists)
- [ ] Large lists (100+ items) use virtualization
- [ ] Heavy computations use `useMemo` or Web Workers
- [ ] No state updates during render (causes infinite loops)

### Security review criteria
- [ ] No `dangerouslySetInnerHTML` without sanitization (use DOMPurify)
- [ ] User input is escaped before display
- [ ] No sensitive data in localStorage (tokens in memory only)
- [ ] External URLs use `rel="noopener noreferrer"` on `target="_blank"` links
- [ ] API responses are validated through adapters, not trusted raw

### Bundle size review criteria
- [ ] New dependencies are tree-shakeable
- [ ] Heavy dependencies are lazy-loaded
- [ ] No duplicate library versions (check `npm ls` output)
- [ ] Route-level code splitting for new pages

---

## Docker Commands

```bash
docker compose exec frontend npx vitest --run                     # All tests
docker compose exec frontend npx eslint src/ --max-warnings=0     # Lint
docker compose exec frontend npx tsc --noEmit                     # Type check
docker compose exec frontend npm run build                        # Build
```
