# Spec Guideline

A spec is the **single source of truth**. Fix code to match spec, never the reverse.

---

## Folder Structure

```
spec/
  SPEC_GUIDELINE.md              # this file
  proposals/                     # pre-spec proposals and solution options
    NNN-{proposal}.md            # numbered proposals before they become specs
  {context}/
    _shared.md                   # context-wide: glossary, domain model, events, dependencies
    001-{feature}.md             # feature specs numbered by creation order
    002-{feature}.md
  {context}/
    _shared.md
    001-{feature}.md
```

- **`proposals/`** — where BA and team put solution proposals before they become approved specs. Once approved, the chosen solution moves to the context folder as a numbered spec
- **`_shared.md`** — one per context, defines what's common across all features
- **`NNN-{feature}.md`** — numbered by creation order (001, 002, ...), references `_shared.md`
- Numbers are permanent — never renumber. If 002 is deleted, skip to 004 next

---

## Shared File Format (`_shared.md`)

```markdown
# {Context Name}

> Status: draft | review | locked
> Date: YYYY-MM-DD

## Glossary

| Term | Meaning |
|---|---|
| {term} | {definition within this context} |

## Domain Model

### {Entity}
| Field | Type | Constraints |
|---|---|---|
| id | {TypedId} | required, unique |
| ... | ... | ... |

## Events

| Event | When | Payload |
|---|---|---|
| {PastTenseVerb} | {trigger} | {key fields} |

## Dependencies

| Context | What we use | How |
|---|---|---|
| {other context} | {entity ID or event} | gateway port |

## Common Errors

| Code | Status | Message | When |
|---|---|---|---|
| {CTX}_{REASON} | 400/404/409/422 | {human message} | {shared across features} |
```

---

## Feature Spec Format (`NNN-{feature}.md`)

```markdown
# {Feature Name}

> Context: {bounded context name}
> Shared: ./_shared.md
> Status: draft | review | locked
> Date: YYYY-MM-DD

## Rules

- RULE-1: {business rule as a testable statement}
- RULE-2: ...

Rules use RFC 2119: MUST, SHOULD, MAY.

## Commands

### {CommandName}
- **Input:** {fields with types}
- **Output:** success → {type}, error → {error codes}
- **Rules enforced:** RULE-1, RULE-2
- **Events emitted:** {event names from _shared.md}

## Queries

### {QueryName}
- **Input:** {fields with types}
- **Output:** {return shape}
- **Pagination:** cursor | none

## API

| Method | Path | Auth | Request | Response | Errors |
|---|---|---|---|---|---|
| POST | /api/v1/{context}/{resource} | required | {body shape} | {response shape} | {error codes} |
| GET | /api/v1/{context}/{resource}/:id | required | — | {response shape} | NOT_FOUND |

Paths: kebab-case. JSON: camelCase. Errors: RFC 7807.

## Errors

| Code | Status | Message | When |
|---|---|---|---|
| {CTX}_{REASON} | 400/404/409/422 | {human message} | {trigger condition} |

## Scenarios

```gherkin
Scenario: {RULE-N} — {description}
  Given {precondition}
  When {action}
  Then {expected result}

Scenario: {error code} — {description}
  Given {precondition}
  When {action}
  Then error {CODE} is returned
```

## Frontend

### Types
```typescript
interface {Entity} {
  id: string;
  // camelCase fields matching API response
}
```

### State Machine (if needed)
| State | Event | Next State |
|---|---|---|
| idle | SUBMIT | loading |
| loading | SUCCESS | done |
| loading | ERROR | error |

## Out of Scope

- {what this spec does NOT cover}
```

---

## Changing a Locked Spec

Once a spec is `locked` (passed Design Review), changes follow this process:

| Change Type | Example | Process |
|---|---|---|
| **Add** field, endpoint, error | New optional field on entity | Update spec + add scenarios, Code Review only |
| **Modify** a rule or constraint | "MUST have 1 item" → "MUST have 1-50 items" | Update spec + affected scenarios, Design Review for the change |
| **Remove** field, endpoint, rule | Drop an endpoint | Full re-discovery — can break consumers |

**Key rule:** When a rule changes, its scenarios MUST change too. If old scenarios still pass unchanged, the spec change wasn't applied.

Every locked spec tracks changes at the bottom:

```markdown
## Changelog

| Date | What changed | Type | Reviewed by |
|---|---|---|---|
| 2026-03-25 | Added max item limit (RULE-3) | Add | TechLead, QA |
| 2026-03-28 | Changed RULE-1 min items from 1 to 2 | Modify | TechLead, BA, QA |
```

`draft` and `review` specs can be edited freely — no changelog needed.

---

## Rules for Writing Specs

1. **Every rule is testable.** If you can't write a Gherkin scenario for it, rewrite it.
2. **Every error has a scenario.** No error code without a scenario that triggers it.
3. **Every command references its rules.** No command without listing which rules it enforces.
4. **IDs only across contexts.** Never reference another context's entities directly.
5. **No implementation details.** No file paths, class names, framework names, or SQL in specs.
6. **Use RFC 2119.** MUST = mandatory. SHOULD = recommended. MAY = optional. No "should probably" or "might need."

## Verification Checklist

**For `_shared.md`:**
- [ ] Every glossary term is used in at least one feature spec
- [ ] Every entity has typed ID and constraints
- [ ] Every event has a trigger condition and payload
- [ ] Cross-context dependencies use IDs only
- [ ] No implementation details leaked

**For `{feature}.md`:**
- [ ] Every rule has at least one scenario
- [ ] Every error code has a scenario
- [ ] Every command lists rules it enforces
- [ ] Frontend types match API response shapes
- [ ] Feature references `_shared.md` (not duplicating domain model)
- [ ] File is numbered sequentially (NNN prefix)
- [ ] No implementation details leaked
