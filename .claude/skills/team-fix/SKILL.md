# team-fix

> Bug fix workflow. Lean but still reviewed.

## Usage
```
/team-fix [bug description]
```

## Agents Spawned
BA, TechLead, Architect, QA, Coordinator, + Backend/Frontend + Backend Reviewer/Frontend Reviewer (based on bug location)

## Workflow

### Phase 1: Reproduce
```
Coordinator spawns:
  - BA → documents the bug (expected vs actual, affected spec, steps to reproduce)
  - QA → writes a failing test that reproduces the bug
```

### Phase 2: Fix
```
Coordinator spawns:
  - Backend or Frontend → fixes the bug to make the test pass
  - Must run /devops-verify before reporting done
```

### Phase 3: Review (lightweight)
```
  - Backend Reviewer or Frontend Reviewer → reviews the fix (based on bug location)
  - TechLead → quick architectural check (consults Architect if needed)
  - Both must APPROVE the fix
  - If either flags an issue → implementer fixes → re-review
```

### Phase 4: Verify
```
  - QA → confirms bug test passes + runs regression tests
  - QA → /devops-verify all
  - DONE
```

## Gate Checklist

- [ ] Bug documented by BA
- [ ] Failing test reproduces bug (QA)
- [ ] Fix implemented + devops verified
- [ ] Backend/Frontend Reviewer approved fix
- [ ] TechLead approved fix (architectural alignment)
- [ ] Bug test passes + no regressions (QA)
- [ ] `/devops-verify all` passed
