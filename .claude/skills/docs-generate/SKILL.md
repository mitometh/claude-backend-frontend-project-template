# docs-generate

> Generate documentation for a bounded context. Utility skill, not tied to an agent.

## Usage
```
/docs-generate [context]
```

## Input
Read before generating:
- Read `backend/architecture.md` and `frontend/architecture.md` for project structure
- Implemented code in the context's backend and frontend directories (locate via architecture docs)
- BA's approved specs (from conversation context)
- Design decisions made during the workflow (from conversation context)

## Output

### 1. Context Documentation
- Overview: what this context does, why it exists
- Domain model: entities, relationships, invariants
- API reference: endpoints with request/response examples
- Error codes: all errors with trigger conditions
- Dependencies: what this context uses from others
- Design decisions: key choices made and why (from workflow conversation)

### 2. Design Decision Record (if significant decisions were made)
- What was decided, why, alternatives considered, trade-offs
