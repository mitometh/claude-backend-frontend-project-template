# frontend-scaffold

> Scaffold domain structure for a new bounded context.

## Usage
```
/frontend-scaffold [context]
```

## Input
- BA's approved specs (shared via message)
- Designer's UX specs (shared via message)
- Read `frontend/architecture.md` for project structure and patterns
- Read `frontend/coding-convention.md` for naming and conventions
- Existing domain modules for reference patterns

## Output Files

Creates the domain directory following the structure defined in `frontend/architecture.md`.

Scaffold includes:

### Components
- Component stubs matching UX spec layout hierarchy
- Each component: props interface, basic JSX structure, accessibility attributes
- Barrel export index

### Hooks
- API hooks using TanStack Query (list, detail, mutations)
- Query key factory for the context
- Action hooks matching UX interactions
- Barrel export index

### Services
- Real API service with fetch calls matching specs
- Mock API service for testing/dev
- Service interface contract
- Barrel export index

### Adapters
- API response → domain model transformations
- Domain model → API request transformations

### Machines (if complex flows)
- XState state machines for multi-step flows
- Only if identified in UX spec

### Types
- Domain-specific TypeScript types
- Interfaces matching API response shapes

### Pages
- Page component stubs (one per major view in UX spec)
- Follow page location from architecture

### Router
- Add routes to router configuration
- Protected routes if auth required

## Post-Scaffold
- Register in router
- Report scaffold location to Coordinator via SendMessage
