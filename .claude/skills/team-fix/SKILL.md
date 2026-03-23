# team-fix

> Bug fix workflow. Lean but still reviewed.

## Usage
```
/team-fix [bug description]
/team-fix --severity critical [bug description]
```

## Severity Modes

| Mode | Gate Path | When to Use |
|---|---|---|
| `normal` (default) | Full 4-phase with domain reviewer + TechLead | Standard bugs |
| `critical` | Compressed ceremony, single reviewer, post-mortem required | Production down, data corruption, security vulnerability |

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
  - DONE (for normal severity)
```

### Phase 5: Post-Mortem (critical severity ONLY — REQUIRED)
```
After QA verify passes:
  - BA → documents root cause, spec gap (if any), and corrective action
  - TechLead → assesses systemic risk (could this happen elsewhere?)
  - QA → confirms test coverage gap that allowed the bug
  - Coordinator → compiles post-mortem summary for PM
  - PM → presents post-mortem to client

If BA identifies a spec gap → spec is updated to close the gap.
If TechLead identifies systemic risk → tech debt item logged (spec/proposals/DEBT-NNN-*.md).
```

## Critical Severity — Compressed Gate Path

When `--severity critical` is used, the workflow is compressed but NO gates are removed (Hard Rule 4):

1. **Reproduce:** BA documents bug (brief — focus on reproduction, not analysis). QA writes ONE failing reproduction test (not full suite expansion).
2. **Fix:** Implementer fixes + `/devops-verify`. Same as normal.
3. **Review (compressed):** TechLead reviews code quality AND architectural alignment (single reviewer covers both lenses). BA confirms fix does not contradict locked spec (async confirmation, not full review). Domain reviewer (Backend/Frontend Reviewer) is optional — TechLead can waive if the fix is isolated.
4. **Verify:** QA confirms reproduction test passes + targeted regression run. `/devops-verify all`.
5. **Post-Mortem (REQUIRED):** Root cause, spec gap, systemic risk, coverage gap. This step is mandatory for critical severity — it is the price of the compressed path.

## Gate Checklist (Normal)

- [ ] Bug documented by BA
- [ ] Failing test reproduces bug (QA)
- [ ] Fix implemented + devops verified
- [ ] Backend/Frontend Reviewer approved fix
- [ ] TechLead approved fix (architectural alignment)
- [ ] Bug test passes + no regressions (QA)
- [ ] `/devops-verify all` passed

## Gate Checklist (Critical)

- [ ] Bug documented by BA (brief)
- [ ] Failing reproduction test written (QA)
- [ ] Fix implemented + devops verified
- [ ] TechLead approved fix (code quality + architecture)
- [ ] BA confirmed fix does not contradict spec
- [ ] Reproduction test passes + targeted regression (QA)
- [ ] `/devops-verify all` passed
- [ ] Post-mortem completed (BA + TechLead + QA)
- [ ] Spec updated if gap identified
- [ ] Tech debt logged if systemic risk found
