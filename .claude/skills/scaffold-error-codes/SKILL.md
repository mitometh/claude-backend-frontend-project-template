# scaffold-error-codes

> Generate context-specific error codes and error handling.

## Usage
```
/scaffold-error-codes [context]
```

## Input
- BA's approved specs (error codes section)
- Read `backend/architecture.md` and `backend/coding-convention.md` for error handling patterns
- Read `frontend/architecture.md` and `frontend/coding-convention.md` for frontend error patterns
- Existing base error class in shared kernel
- Existing error implementations for reference patterns

## Output

### Backend: Context error definitions
- Follow the error handling pattern defined in `backend/coding-convention.md`
- AppError subclass per error code from spec
- Each with: error_code, http_status, default message
- Message template support for dynamic values
- Place in the domain layer's error module per `backend/architecture.md` structure

### Frontend: Error handler mappings
- Error code → user-friendly message mapping
- Error code → UI behavior mapping (toast, inline, redirect)
- Follow error handling strategy from `frontend/architecture.md`

### Error code format
- Code: `{CONTEXT}_{ERROR_NAME}` (e.g., `BILLING_INVOICE_NOT_FOUND`)
- HTTP status
- Message template
- Trigger condition
