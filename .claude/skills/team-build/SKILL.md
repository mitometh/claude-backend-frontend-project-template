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

TIMEBOX RULE (per-issue):
  - After 2 CHALLENGE/DEFEND rounds without resolution on the SAME issue:
    → Coordinator flags the dispute to TechLead
    → TechLead escalates to Architect
    → Architect issues binding decision
    → TechLead relays decision — participants must ADJUST or APPROVE
  - The 2-round count resets per issue (a review may have multiple disputes)
  - Scope: architectural/technical disputes go to Architect
           product/scope disputes go to PM/client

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

CONTRACT CHECKPOINT (full and ui scope only):
  When Backend reports first endpoints available:
  - Coordinator prompts Backend: "Confirm API endpoints available and returning spec shapes"
  - Coordinator prompts Frontend: "Confirm API consumption works against real backend"
  - If contract mismatch detected → flag to responsible party immediately
  - This is a sync point, NOT a gate — it does not block, it catches mismatches early
  - Backend and Frontend continue building after checkpoint

Both must run /devops-verify before reporting done.

TECH DEBT LOGGING:
  During Build, any agent may log tech debt items to spec/proposals/DEBT-NNN-{description}.md
  Format: description, severity (LOW/MEDIUM/HIGH), owner suggestion, discovered during Build
  Tech debt items CANNOT block gates — they are logged for future resolution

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

### Phase 5.5: Tech Debt Collection
```
  Coordinator collects any TECH-DEBT items logged during Build and Code Review.
  Tech debt items are observations, not blockers — they cannot delay shipping.
  TechLead classifies severity (LOW/MEDIUM/HIGH) for items without classification.
  Items saved to spec/proposals/DEBT-NNN-{description}.md for future /team-groom or /team-retro.
```

### Phase 6: Ship
```
  - QA → final e2e validation + /devops-verify all
  - DocWriter → writes documentation

ROLLBACK CHECKLIST (Coordinator verifies with TechLead before QA issues final verdict):
  - [ ] Migration reversible? (alembic downgrade tested, or no migration)
  - [ ] Feature flag available? (required for schema-change scope, recommended for all)
  - [ ] Can revert without data loss? (TechLead confirms revert path)
  - [ ] Frontend handles old API shape during rollback window? (if applicable)
  For schema-change scope: ALL items are mandatory.
  For other scopes: all items required (answer may be "N/A — no migration" etc.)

If QA finds issues → back to implementers → re-verify.

DEFINITION OF DONE — Final audit before SHIP GATE (Coordinator checks).
Each item must record a named confirmer (e.g., "Green Gate — QA confirmed YYYY-MM-DD"), not just a checkbox:
  - [ ] Discovery Gate passed — requirements verified by client
  - [ ] Specs complete and locked (BA + Designer if UI)
  - [ ] Design Review Gate passed — every participant explicitly approved
  - [ ] Implementation approach drafted (TechLead + Architect)
  - [ ] All tests written and initially failing (Red Gate)
  - [ ] All tests passing (Green Gate)
  - [ ] /devops-verify passed (Backend + Frontend)
  - [ ] Code Review Gate passed — Backend Reviewer + Frontend Reviewer + TechLead all approved
  - [ ] Rollback checklist completed
  - [ ] QA final validation passed
  - [ ] /devops-verify all passed
  - [ ] Documentation written (DocWriter)
  - [ ] No unresolved TECH-DEBT items at HIGH severity without TechLead acknowledgment
  - [ ] No TODO/FIXME in shipped code

SHIP GATE: DoD complete + QA PASS → feature complete.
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
- [ ] **Design Review**: every participant explicitly approved (timebox enforced)
- [ ] TechLead + Architect approach drafted
- [ ] QA tests written and all failing (Red Gate)
- [ ] Backend done + devops verified (if API)
- [ ] Frontend done + devops verified (if UI)
- [ ] Contract checkpoint passed (if full/ui scope)
- [ ] All tests passing (Green Gate)
- [ ] Tech debt items logged (if any)
- [ ] **Code Review**: Backend Reviewer + Frontend Reviewer + TechLead all PASS
- [ ] Rollback checklist completed
- [ ] QA final validation PASS
- [ ] `/devops-verify all` passed
- [ ] DocWriter docs complete
- [ ] **Definition of Done**: all items verified by Coordinator
