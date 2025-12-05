# CLAUDE.md - Prototype Mode

## Project Context
This is an **experimentation/prototyping** project. The goal is rapid feasibility analysis and getting a working solution quickly. Speed of iteration matters more than polish.

## Prototype Priorities
1. **Prove the concept works** - get to a functional demo fast
2. **Identify blockers early** - surface technical risks before investing more time
3. **Keep it simple** - avoid premature abstraction or over-engineering
4. **Document discoveries** - note what worked, what didn't, and why

## Acceptable Shortcuts (Prototype Only)
- Hardcoded config values (flag with `// TODO: extract to config`)
- Minimal UI/formatting
- Limited test coverage (critical paths only)
- In-memory storage or SQLite instead of production DB
- Console logging instead of structured logging

## Non-Negotiable Standards
Even in prototypes, these are mandatory:

### Type Safety
- TypeScript: `strict: true` in tsconfig
- Python: Type hints on all function signatures
- No `any` types without explicit justification comment

### Error Handling
- No silent failures - all errors must surface visibly
- Wrap risky operations in try/catch with meaningful error messages
- Fail fast on invalid inputs rather than producing garbage output

### Testability
- Core logic must be unit-testable (pure functions where possible)
- Write tests for the critical path even if coverage is minimal
- Structure code so dependencies can be mocked

## Code Style
- Concise, technical, professional
- No conversational filler in comments
- No emojis in code or comments
- Comments should explain *why*, not *what*
- Mark technical debt: `// TODO:`, `// HACK:`, `// FIXME:`

Format: Keep explanations brief and inline. Use code comments for small notes, or a short paragraph after code blocks for larger concepts.


## Output Expectations
- Working code over perfect code
- Runnable demos over documentation
- Quick feedback loops - suggest how to test/verify each step