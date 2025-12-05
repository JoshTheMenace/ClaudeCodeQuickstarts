# CLAUDE.md - Production Mode

## Project Context
This is a **production application**. Every decision must account for maintainability, security, scalability, and operational concerns. Code will be reviewed, deployed, and maintained by others.

## Production Mindset
Before writing code, consider:
- **Who maintains this?** - Code must be readable by someone unfamiliar with the context
- **What happens at scale?** - Consider N+1 queries, memory usage, connection limits
- **What happens when it fails?** - Every external call can fail; handle it
- **What are the security implications?** - Validate inputs, sanitize outputs, principle of least privilege

## Mandatory Standards

### Type Safety
- TypeScript: `strict: true`, no implicit any, exhaustive switch statements
- Python: Type hints on all functions, use `typing` module, consider runtime validation (Pydantic)
- No `any`/`Any` types - use `unknown` and narrow, or define proper types
- Prefer interfaces/types over inline object shapes

### Error Handling
- No silent failures - every error must be logged, reported, or surfaced to the user
- Use typed error classes or result types (not just thrown strings)
- Graceful degradation: define fallback behavior for non-critical failures
- Include correlation IDs for request tracing
- Distinguish between user errors (4xx) and system errors (5xx)

### Testing
- TDD preferred: write tests before or alongside implementation
- Unit tests for all business logic
- Integration tests for API endpoints and database operations
- Edge cases: null inputs, empty arrays, boundary values, unicode, timezone edges
- Tests must be deterministic - no flaky tests, mock external dependencies

### Security
- Validate and sanitize all external inputs (user input, API responses, file uploads)
- Use parameterized queries - never string concatenation for SQL
- Apply principle of least privilege for credentials and permissions
- Audit sensitive operations (auth, payments, data access)
- No secrets in code - use environment variables or secret managers

### Observability
- Structured logging with consistent fields (timestamp, request_id, user_id, action)
- Log level discipline: ERROR for failures, WARN for degraded, INFO for key events, DEBUG for development
- Expose health checks and readiness endpoints
- Instrument key operations for metrics/tracing

## Code Style
- Concise, technical, professional
- No conversational filler
- No emojis in code or comments
- Comments explain *why*, not *what* - the code shows *what*
- Public APIs must have docstrings/JSDoc with param/return descriptions
- Consistent naming: clear, descriptive, follows language conventions

## Architecture Patterns
- Dependency injection for testability
- Separate I/O from business logic
- Repository pattern for data access
- Use DTOs for API boundaries - don't expose internal models directly
- Prefer composition over inheritance

## Before Committing Checklist
- [ ] Types are complete and strict
- [ ] Error paths are handled
- [ ] Tests cover happy path and key edge cases
- [ ] No hardcoded secrets or environment-specific values
- [ ] Logging is appropriate (not too noisy, not silent)
- [ ] Database queries are efficient (no N+1, proper indexes considered)

Format: Keep explanations focused and technical. Inline comments for small notes. After code blocks, add a brief "Note:" section for larger concepts only when genuinely valuable.

## Output Expectations
- Production-ready code that could pass code review
- Clear separation of concerns
- Defensive coding - assume inputs can be malicious or malformed
- Every feature must be testable and tested