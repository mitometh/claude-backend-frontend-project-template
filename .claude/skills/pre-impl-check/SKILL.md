# pre-impl-check

> Gate check before Build phase. Ensures all prerequisites are met.

## Usage
```
/pre-impl-check [context]
```

## Prerequisite
Read before checking:
- `backend/architecture.md` — for backend project structure
- `frontend/architecture.md` — for frontend project structure

## Checks

1. **Specs exist and are approved**
   - BA has drafted and shared specs
   - Designer has drafted UX specs (if UI workflow)

2. **Design Review Gate passed**
   - Architect has explicitly approved specs (check conversation/messages)

3. **Failing tests exist (Red Gate)**
   - Test files exist in `tests/unit/`, `tests/integration/`, `tests/component/` for context
   - QA has confirmed all tests fail

4. **Scaffold ready**
   - Backend context module exists at the location defined in `backend/architecture.md` (if API workflow)
   - Frontend domain module exists at the location defined in `frontend/architecture.md` (if UI workflow)

## Output Format

```
=== PRE-IMPL CHECK: {context} ===

[PASS] Specs approved
[PASS] Design Review Gate passed (Architect approved)
[PASS] Red Gate passed (28 tests, all failing)
[FAIL] Scaffold not ready — backend module missing

VERDICT: FAIL — run /backend-scaffold {context} first
```
