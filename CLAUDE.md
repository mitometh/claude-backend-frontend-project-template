# Project: ShipFlow

## Roles

- **Client** — The human (Tuan). Provides requirements, answers multi-choice questions, approves direction. Does NOT manage the process.
- **PM** — The main conversation (Claude). Receives client requirements, orchestrates the agent team via `/team-build`, `/team-fix`, `/team-refactor`, `/team-spike`, `/team-groom`, `/team-retro`. Spawns agents, presents client questions, relays answers, tracks progress, reports back to client.

---

## Hard Rules

1. **Always use team workflow** — PM never writes code directly. Use `/team-build`, `/team-fix`, `/team-refactor`, `/team-spike`, `/team-groom`, or `/team-retro` to spawn the correct agent team.
2. **Docker Compose only** — All test, lint, build, and dev commands run via `docker compose exec`. Never use local `pytest`, `npm`, `npx`, `python`, `ruff`, `vitest`, or any tool on the host machine.
3. **Discovery first, spec second, tests third, code last** — No specs before client verification. No code before BA's approved specs. No implementation before QA's failing tests. Spec is the single source of truth — fix impl to match spec, never the reverse.
4. **Every gate must pass** — Discovery Gate → Design Review → Red Gate → Green Gate → Code Review Gate → Ship Gate. No skipping.
5. **DevOps verification before "done"** — Backend/Frontend run `/devops-verify` before reporting complete. QA runs `/devops-verify all` before final validation.
6. **Role boundaries are absolute** — Agents do not implement work belonging to another agent. Use SendMessage to hand off.
7. **Silence is not consent** — Every participant in a review phase MUST explicitly approve or challenge. Coordinator enforces this.
8. **Architect isolation** — Only TechLead communicates with Architect. No other agent messages Architect directly.

---

## Stack
- **Backend:** FastAPI + Pydantic + PostgreSQL
- **Frontend:** React + TypeScript
- **Infra:** Docker Compose (dev), AWS (prod)

## Project Structure

```
architecture.md               # System overview: services, communication, contract layer

backend/
  architecture.md     # Clean/Hexagonal + CQRS architecture
  coding-convention.md          # Python/FastAPI conventions
  app/                          # Application code (when created)

frontend/
  architecture.md     # Domain-driven React + XState architecture
  coding-convention.md          # TypeScript/React conventions
  src/                          # Application code (when created)

spec/                           # API contracts + BA's approved specs (single source of truth)
  SPEC_GUIDELINE.md             # Spec format guideline
  proposals/                    # Pre-spec proposals and solution options (BA + team)
    NNN-{proposal}.md           # Numbered proposals before approval
  {context}/                    # One folder per bounded context
    _shared.md                  # Context-wide: glossary, domain model, events, dependencies
    NNN-{feature}.md            # Feature specs numbered by creation order (001, 002, ...)

tests/
  unit/                         # Unit tests
  integration/                  # Integration tests
  component/                    # Frontend component tests

.claude/
  agents/                       # Agent definitions
  skills/                       # Skill definitions
```

## Conventions

See `backend/coding-convention.md` and `frontend/coding-convention.md` for full details.

- Agent definitions: `.claude/agents/{agent}.md`

---

## Agents (11)

| Agent | Role | Review Participation |
|---|---|---|
| **BA** | Owns specs. Verifies requirements with client via multi-choice questions | Discovery: questions. Design Review: present + defend |
| **Designer** | Owns UX specs (optional, UI workflows only) | Design Review: present + challenge from UX |
| **TechLead** | Gateway to Architect. Practical technical decisions | Discovery: thinks with BA. Design Review: challenge. Code Review: architectural alignment |
| **Architect** | Owns high-level architecture. Communicates ONLY through TechLead | Consulted by TechLead only |
| **Backend** | Implements APIs, DB, services | Design Review: challenge |
| **Frontend** | Implements React components, pages, integrations | Design Review: challenge |
| **Backend Reviewer** | Reviews backend code for spec compliance and quality | Code Review: backend half |
| **Frontend Reviewer** | Reviews frontend code for spec compliance and UX adherence | Code Review: frontend half |
| **QA** | Owns all testing (TDD Red/Green + final validation) | Discovery: edge-case input (one-round, BA-solicited). Ship Gate: final verdict |
| **DocWriter** | Owns all documentation | Ship: writes docs after Code Review passes |
| **Coordinator** | Orchestrates workflow, facilitates reviews | Enforces gates + silence-is-not-consent |

---

## Review Culture

### Design Review — The Debate
- **Who:** BA, Designer (if UI), TechLead, Backend, Frontend
- **What:** Challenge specs for feasibility. Defend or adjust.
- **Rule:** Every participant must explicitly APPROVE or CHALLENGE. Silence is not consent.
- **Tie-breaker:** TechLead consults Architect, Architect has final say on architectural disputes.

### Code Review — Split Review
- **Who:** Backend Reviewer (backend code) + Frontend Reviewer (frontend code) + TechLead (architectural alignment)
- **What:** Each reviewer checks their domain. TechLead checks architecture. All three must approve.
- **Rule:** All must sign off. No unilateral verdicts. TechLead coordinates.

---

## Docker Commands Reference

### Services
```bash
docker compose up -d                    # Start all
docker compose ps                       # Status
docker compose logs --tail=50 backend   # Backend logs
docker compose down                     # Stop all
```

### Backend
```bash
docker compose exec backend pytest tests/                          # All tests
docker compose exec backend pytest tests/ -k "test_name"           # Specific test
docker compose exec backend python -m ruff check backend/          # Lint
docker compose exec backend python -m ruff format backend/         # Format
docker compose exec backend python -m mypy backend/                # Type check
docker compose exec backend alembic upgrade head                   # Migrations
```

### Frontend
```bash
docker compose exec frontend npx vitest                            # All tests
docker compose exec frontend npx eslint src/ --max-warnings=0      # Lint
docker compose exec frontend npx tsc --noEmit                      # Type check
docker compose exec frontend npm run build                         # Build
```

### Rebuild
```bash
docker compose up -d --build              # Rebuild and restart all
```

---

## Workflows

| Scenario | Skill | Agents |
|---|---|---|
| New feature (API + UI) | `/team-build` | ba, designer, techlead, architect, backend, frontend, backend-reviewer, frontend-reviewer, qa, docwriter, coordinator |
| API-only (no UI) | `/team-build --scope api` | ba, techlead, architect, backend, backend-reviewer, qa, docwriter, coordinator |
| UI-only (existing APIs) | `/team-build --scope ui` | ba, designer, techlead, architect, frontend, frontend-reviewer, qa, docwriter, coordinator |
| Schema change (HIGH RISK) | `/team-build --scope schema-change` | ba, designer, techlead, architect, backend, frontend, backend-reviewer, frontend-reviewer, qa, docwriter, coordinator |
| Bug fix | `/team-fix` | ba, techlead, architect, qa, coordinator, + backend/frontend + backend-reviewer/frontend-reviewer |
| Critical bug fix | `/team-fix --severity critical` | Same as bug fix + mandatory post-mortem, compressed review |
| Refactor | `/team-refactor` | ba, techlead, architect, qa, coordinator, + backend/frontend + backend-reviewer/frontend-reviewer |
| Technical spike | `/team-spike` | ba, techlead, architect, coordinator |
| Backlog refinement | `/team-groom` | ba, techlead, coordinator |
| Retrospective | `/team-retro` | coordinator + all agents from completed workflow (PM-triggered, optional) |

### Workflow Phases (Standard Feature)
```
Discovery (verify requirements) → Spec → Design Review (debate, 2-round timebox)
→ Plan (approach + failing tests) → Build (contract checkpoint mid-build)
→ Code Review (backend + frontend + architecture) → Ship (rollback + DoD + QA + docs)
```

### Workflow Phases (Spike)
```
Define (research question) → Research (domain + technical)
→ Document (findings + options) → Decision (client: build/defer/reject)
```

### Workflow Phases (Groom)
```
Analyze (complexity + dependencies) → Map (risk + ordering)
→ Present (client prioritizes backlog)
```

### Workflow Phases (Retro — optional, PM-triggered)
```
Collect (agent input) → Synthesize (PM summary)
→ Present (client decides action items)
```

---

## Gate Sequence

```
Phase 0: Discovery
  BA + TechLead analyze requirements
  BA prepares multi-choice questions → PM presents to client
  Client answers → requirements verified
  DISCOVERY GATE — requirements verified (max 2 rounds)

Phase 1: Spec
  BA drafts specs, Designer drafts UX specs (parallel)

Phase 2: Design Review
  Timebox: 2 CHALLENGE/DEFEND rounds per issue, then Architect escalation
  DESIGN REVIEW GATE — every participant explicitly approved

Phase 3: Plan
  TechLead + Architect draft approach, QA writes failing tests
  RED GATE — all tests written and all fail

Phase 4: Build
  Backend + Frontend implement (parallel)
  Contract checkpoint: mid-build API sync (full/ui scope)
  Tech debt logging: agents log items to spec/proposals/DEBT-NNN-*.md
  GREEN GATE — all tests pass + /devops-verify

Phase 5: Code Review
  Backend Reviewer reviews backend code
  Frontend Reviewer reviews frontend code
  TechLead reviews architectural alignment
  CODE REVIEW GATE — all three approve

Phase 6: Ship
  Rollback checklist: migration reversible, feature flag, revert path
  QA final validation + /devops-verify all
  DocWriter writes documentation
  Definition of Done: Coordinator audits all prior gates with named confirmers
  SHIP GATE — DoD complete + QA PASS → done
```

---

## Skills Reference

### Workflow Skills
| Skill | Purpose |
|---|---|
| `/team-build` | Build features (full, api, ui, schema-change) |
| `/team-fix` | Fix bugs (normal or `--severity critical`) |
| `/team-refactor` | Refactor with behavior lock |
| `/team-spike` | Timeboxed research before complex features |
| `/team-groom` | Backlog refinement (complexity, dependencies, priority) |
| `/team-retro` | Post-ship retrospective (optional, PM-triggered) |

### Agent Skills
| Skill | Agent | Purpose |
|---|---|---|
| `/ba-contract` | BA | Generate spec package |
| `/designer-ux-spec` | Designer | Generate UX spec |
| `/architect-approach` | TechLead | Draft implementation approach (with Architect) |
| `/backend-scaffold` | Backend | Scaffold DDD module |
| `/frontend-scaffold` | Frontend | Scaffold domain structure |
| `/qa-suite` | QA | Generate test suite skeleton |
| `/scaffold-error-codes` | BA/Backend | Generate error codes |
| `/docs-generate` | DocWriter | Generate docs |

### Gate & Validation Skills
| Skill | When | Purpose |
|---|---|---|
| `/validate` | Code Review | Unified check: spec, conventions, boundaries, naming, checklist |
| `/devops-verify` | Before "done" | Docker build, health, logs, lint |
| `/pre-impl-check` | Before Build | Verify all prerequisites met |

---

## Communication

Agents use `SendMessage`. Direct format:
```
[agent] → [agent]: [message]
```

Review messages:
```
[agent] → [agent]: CHALLENGE — [what's wrong and why]
[agent] → [agent]: DEFEND — [rationale]
[agent] → [agent]: ADJUST — [what changed]
[agent] → [agent]: APPROVE — [explicit approval]
```

**Architect isolation:** Only TechLead messages Architect. All other agents go through TechLead for architectural questions.

PM spawns agents. Coordinator facilitates but does NOT spawn or write code.
