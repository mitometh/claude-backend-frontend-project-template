# ba-contract

> Generate complete spec package for a bounded context.

## Usage
```
/ba-contract [context]
```

## Input
Read before generating:
- Client requirements (passed by PM)
- Existing code in the relevant bounded context (entities, schemas, routes)
- Shared kernel types and error definitions

## Output

### 1. Domain Definition
- Domain name, description, bounded context definition
- Entities with fields, types, constraints
- Aggregates and aggregate roots
- Domain invariants (business rules that must always hold)
- Domain events (if applicable)

### 2. API Spec
- Endpoints: path, method, description
- Request schemas: body, query params, path params
- Response schemas: success shape, status codes
- Error codes: code, message, HTTP status, when triggered
- Authentication requirements per endpoint

### 3. Scope
- In scope: what this context owns
- Out of scope: what belongs to other contexts
- Dependencies: what this context needs from others

### 4. TypeScript Interfaces
- TypeScript interfaces matching API response shapes
- Enum types matching domain enums
- Request/response types for each endpoint

### 5. Pydantic Model Definitions
- Match field names, types, validation rules

### 6. DB Schema Definitions
- Table definitions
- Column types, constraints, indexes, foreign keys

### 7. Error Schema
- Error codes with: code string, HTTP status, message template, trigger condition
- Use `/scaffold-error-codes [context]` for generation

## Post-Generation
- Share specs with Architect for review via SendMessage
