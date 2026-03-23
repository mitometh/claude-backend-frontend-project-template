# validate

> Unified validation. Replaces validate-contract, validate-conventions, validate-boundaries, validate-naming, review-checklist.

## Usage
```
/validate [context]
```

## Prerequisite
Read before validating:
- `backend/architecture.md` — for backend project structure and architecture rules
- `backend/coding-convention.md` — for backend naming and patterns
- `frontend/architecture.md` — for frontend project structure and architecture rules
- `frontend/coding-convention.md` — for frontend naming and patterns

## What It Checks

Run all 5 categories and produce a single report.

### 1. Spec Compliance
- Backend endpoints match approved specs (paths, methods, status codes, response shapes)
- Pydantic models match spec definitions (field names, types, required/optional)
- DB models match spec entity definitions
- Frontend TypeScript interfaces match spec types
- Frontend API calls use correct endpoints and payloads
- Error codes match spec error schema

### 2. Convention Compliance
- Backend follows the layer structure defined in `backend/architecture.md`
- Backend anti-patterns: no business logic in routers, no direct DB access in application/domain
- Every FastAPI endpoint has `response_model=` on decorator (required for OpenAPI)
- Frontend follows the domain structure defined in `frontend/architecture.md`
- Frontend anti-patterns: no direct API calls in components, no business logic in components

### 3. Boundary Compliance
- No cross-context imports (each context is isolated per architecture rules)
- Cross-aggregate references by ID only
- Shared kernel/shared code is the only allowed cross-context import
- Frontend domains don't import from other domains
- API endpoints scoped to their context

### 4. Naming Compliance
- Follow naming conventions defined in `backend/coding-convention.md` and `frontend/coding-convention.md`
- Python: snake_case functions/variables, PascalCase classes
- TypeScript: camelCase functions/variables, PascalCase components/types
- Database: snake_case tables/columns, plural table names
- API: kebab-case paths, camelCase JSON fields
- Files: follow file naming from coding conventions

### 5. Quick Checklist
- All required module files exist per architecture structure
- Tests exist and cover the context
- No TODO/FIXME left in implementation
- No hardcoded values that should be config
- No console.log/print statements left

## Output Format

```
=== VALIDATE: {context} ===

[PASS] Spec Compliance (6/6 checks)
[FAIL] Convention Compliance (7/8 checks)
  - FAIL: Business logic found in router — move to application layer
[PASS] Boundary Compliance (5/5 checks)
[PASS] Naming Compliance (5/5 checks)
[WARN] Quick Checklist (4/5 checks)
  - WARN: TODO found in service handler

VERDICT: FAIL (1 error, 1 warning)
```
