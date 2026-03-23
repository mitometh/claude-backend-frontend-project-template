# team-refactor

> Refactor workflow. No behavior change — prove it with tests, then review.

## Usage
```
/team-refactor [refactor description]
```

## Agents Spawned
BA, TechLead, Architect, QA, Coordinator, + Backend/Frontend + Backend Reviewer/Frontend Reviewer (based on refactor target)

## Workflow

### Phase 1: Define
```
Coordinator spawns:
  - BA → defines refactor boundary (what changes, what must stay the same)
  - TechLead + Architect → draft refactor approach, identify risk areas
```

### Phase 2: Lock
```
  - QA → writes/captures behavior tests that cover current behavior
  - BEHAVIOR GATE: All behavior tests pass against current code
```

### Phase 3: Refactor
```
Coordinator spawns:
  - Backend or Frontend → performs the refactor
  - Must run /devops-verify before reporting done
```

### Phase 4: Review
```
  - Backend Reviewer or Frontend Reviewer → reviews refactored code (based on target)
  - TechLead → reviews architectural alignment (consults Architect if needed)
  - Both must APPROVE
  - /validate must pass
```

### Phase 5: Verify
```
  - QA → confirms all behavior tests still pass (zero regressions)
  - QA → /devops-verify all
  - DONE
```

## Gate Checklist

- [ ] Refactor boundary defined (BA)
- [ ] Refactor approach drafted (Architect)
- [ ] Behavior tests pass against current code (Behavior Gate)
- [ ] Refactor implemented + devops verified
- [ ] Backend/Frontend Reviewer approved refactored code
- [ ] TechLead approved (architectural alignment)
- [ ] `/validate` passed
- [ ] All behavior tests still pass (QA)
- [ ] `/devops-verify all` passed
