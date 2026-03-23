# architect-approach

> Draft implementation approach. Used by TechLead + Architect in Plan phase.

## Usage
```
/architect-approach [context]
```

## Input
Read before drafting:
- BA's approved specs (shared via message)
- Designer's UX specs (if UI workflow)
- Existing code patterns in related contexts

## Output

Draft an implementation approach document covering:

### 1. Patterns
- Which design patterns to use (repository, service, factory, etc.)
- How this context relates to existing contexts

### 2. Structure
- Backend module layout (any deviations from standard DDD template?)
- Frontend domain layout (any new shared components needed?)
- New files to create, existing files to modify

### 3. Coding Style
- Specific conventions for this context
- Naming patterns for domain-specific terms

### 4. Database Strategy
- New tables, columns, indexes
- Migration approach
- Query patterns (joins, pagination, filtering)

### 5. Cross-Cutting Concerns
- Authentication/authorization requirements
- Error handling strategy
- Validation approach
- Logging/observability

### 6. Non-Functional
- Performance considerations
- Security considerations
- Scalability notes

### 7. Risk Areas
- Complex logic that needs careful implementation
- Potential breaking changes
- Dependencies on external services

TechLead shares the approach with Backend, Frontend, and Coordinator via SendMessage.
