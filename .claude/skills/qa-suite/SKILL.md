# qa-suite

> Generate test suite skeleton from approved specs. Used by QA in Plan phase.

## Usage
```
/qa-suite [context]
```

## Input
Read before generating:
- BA's approved specs (shared via message)
- Designer's UX specs (shared via message, if UI workflow)
- Existing test files for patterns

## Output Files

### Unit Tests: `tests/unit/test_{context}_*.py`
For each service method:
- Happy path test
- Validation error test
- Not found test (where applicable)
- Business rule violation test (per spec invariant)
- Edge case tests

### Integration Tests: `tests/integration/test_{context}_*.py`
For each API endpoint:
- Successful request/response (match exact spec shape)
- Authentication required (401)
- Authorization denied (403, if applicable)
- Validation error (422)
- Not found (404, where applicable)
- Each error code from spec triggered

### Component Tests: `tests/component/{context}/test_*.tsx` (if UI)
For each component in UX spec:
- Renders in each state (empty, loading, loaded, error)
- User interactions trigger correct behavior
- Accessibility: proper labels, keyboard nav, aria attributes
- Responsive behavior (if testable)

## Test Conventions
- Each test must have a clear, descriptive name
- Tests must be independent (no shared mutable state)
- Use fixtures/factories for test data
- All tests MUST fail when first written (Red phase)
- Backend tests: `docker compose exec backend pytest tests/ -k "{context}"`
- Frontend tests: `docker compose exec frontend npx vitest --run`

## Post-Generation
- Run all tests to confirm Red phase (all fail)
- Report test locations and counts to Coordinator and implementers
