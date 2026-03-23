# team-build

> Unified workflow for building features. Replaces team-feature, team-api, team-ui, team-schema-change.

## Usage
```
/team-build [description]
/team-build --scope api [description]
/team-build --scope ui [description]
/team-build --scope schema-change [description]
```

## Scope Modes

| Mode | Agents Spawned | When to Use |
|---|---|---|
| `full` (default) | BA, Designer, TechLead, Architect, Backend, Frontend, Backend Reviewer, Frontend Reviewer, QA, DocWriter, Coordinator | New feature with API + UI |
| `api` | BA, TechLead, Architect, Backend, Backend Reviewer, QA, DocWriter, Coordinator | API-only, no UI changes |
| `ui` | BA, Designer, TechLead, Architect, Frontend, Frontend Reviewer, QA, DocWriter, Coordinator | UI-only, existing APIs |
| `schema-change` | BA, Designer, TechLead, Architect, Backend, Frontend, Backend Reviewer, Frontend Reviewer, QA, DocWriter, Coordinator | Changing existing specs (HIGH RISK) |

## Workflow

### Phase 0: Discovery
```
Coordinator spawns:
  - BA + TechLead → analyze requirements together
  - BA prepares multi-choice questions for client
  - PM presents questions to client, relays answers to BA
  - Max 2 rounds of questions

DISCOVERY GATE: Requirements verified by client.
```

### Phase 1: Spec
```
Coordinator spawns:
  - BA → drafts specs
  - Designer → drafts UX specs (skip if --scope api)

BA and Designer work in parallel.
When both done → Coordinator moves to Design Review.
```

### Phase 2: Design Review (THE DEBATE)
```
Participants: BA, Designer (if UI), TechLead, Backend, Frontend
Coordinator facilitates.

Rules:
  - BA presents specs, Designer presents UX specs
  - TechLead challenges technical feasibility (consults Architect privately)
  - Backend challenges API implementability
  - Frontend challenges UX/API usability
  - Designer challenges from UX perspective
  - SILENCE IS NOT CONSENT — every participant must APPROVE or CHALLENGE
  - Challenge → DEFEND or ADJUST → iterate until resolved
  - TechLead consults Architect for final say on architectural disputes

DESIGN REVIEW GATE: Every participant has explicitly approved.
Specs and UX specs are now LOCKED.
```

### Phase 3: Plan
```
Coordinator spawns:
  - TechLead + Architect → draft implementation approach (/architect-approach)
  - QA → writes failing tests from locked specs (/qa-suite)

TechLead shares approach with implementers.
QA shares test locations with implementers.

RED GATE: QA confirms all tests written and all fail.
```

### Phase 4: Build
```
Coordinator spawns:
  - Backend → implements API (skip if --scope ui)
  - Frontend → implements UI (skip if --scope api)

Backend and Frontend work in parallel.
Both must run /devops-verify before reporting done.

GREEN GATE: All tests pass + devops verified.
```

### Phase 5: Code Review
```
  - Backend Reviewer → reviews backend code
  - Frontend Reviewer → reviews frontend code
  - TechLead → reviews architectural alignment (consults Architect if needed)
  - All three must APPROVE or flag issues → fix → re-review

CODE REVIEW GATE: Backend Reviewer + Frontend Reviewer + TechLead all PASS.
```

### Phase 6: Ship
```
  - QA → final e2e validation + /devops-verify all
  - DocWriter → writes documentation

If QA finds issues → back to implementers → re-verify.

SHIP GATE: QA PASS → feature complete.
```

## Schema-Change Mode (Extra Scrutiny)

When `--scope schema-change`:
1. BA documents **migration plan** (what changes, backward compatibility)
2. Design Review has extra scrutiny on breaking changes
3. QA writes tests for both old and new behavior
4. Backend implements migration path
5. Frontend updates to new specs
6. QA validates migration end-to-end

## Gate Checklist

- [ ] **Discovery**: requirements verified by client (multi-choice)
- [ ] BA specs complete
- [ ] Designer UX specs complete (if UI)
- [ ] **Design Review**: every participant explicitly approved
- [ ] TechLead + Architect approach drafted
- [ ] QA tests written and all failing (Red Gate)
- [ ] Backend done + devops verified (if API)
- [ ] Frontend done + devops verified (if UI)
- [ ] All tests passing (Green Gate)
- [ ] **Code Review**: Backend Reviewer + Frontend Reviewer + TechLead all PASS
- [ ] QA final validation PASS
- [ ] `/devops-verify all` passed
- [ ] DocWriter docs complete
