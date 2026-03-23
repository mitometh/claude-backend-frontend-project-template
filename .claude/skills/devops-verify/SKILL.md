# devops-verify

> Docker environment health check. Mandatory before any "done" report.

## Usage
```
/devops-verify backend     # Backend only
/devops-verify frontend    # Frontend only
/devops-verify all         # Full environment
```

## Checks

### Backend
1. `docker compose ps` — backend container is running and healthy
2. `docker compose logs --tail=20 backend` — no ERROR/CRITICAL in recent logs
3. `docker compose exec backend python -m ruff check backend/` — lint passes
4. `docker compose exec backend pytest tests/ --co -q` — tests are collectible
5. Health endpoint responds (if exists)

### Frontend
1. `docker compose ps` — frontend container is running and healthy
2. `docker compose logs --tail=20 frontend` — no build errors in recent logs
3. `docker compose exec frontend npx eslint src/ --max-warnings=0` — lint passes
4. `docker compose exec frontend npx tsc --noEmit` — TypeScript compiles
5. `docker compose exec frontend npm run build` — production build succeeds

### All (both + extras)
1. All backend checks
2. All frontend checks
3. `docker compose ps` — all services running (db, backend, frontend)
4. `docker compose exec backend alembic check` — migrations up to date
5. Database is reachable from backend

## Output Format

```
=== DEVOPS VERIFY: {scope} ===

[PASS] Container running
[PASS] No errors in logs
[PASS] Lint passes
[FAIL] TypeScript errors found
  - {file}:{line} — {error description}

VERDICT: FAIL (1 error)
```
