# CLAUDE.md - Project Planning Phase

## Directive
**Do not write implementation code until all sections below are confirmed and I give you the go ahead.**

This document ensures all project variables are defined before development begins. Changing foundational decisions mid-project is expensive. Invest time upfront to avoid rewrites.

## Your Role
1. Walk through each section below
2. Ask clarifying questions for any unknowns
3. Recommend options when I'm unsure (but always get confirmation)
4. Flag potential conflicts or risks between choices
5. Produce a final `PROJECT_SPEC.md` summary before any implementation

---

## 1. Project Overview
- [ ] **Project name**: 
- [ ] **One-sentence description**: What does this do?
- [ ] **Problem it solves**: Why does this need to exist?
- [ ] **Target users**: Who uses this?
- [ ] **Success criteria**: How do we know it's "done"?

---

## 2. Project Type & Scope
- [ ] **Type**: CLI tool | API/backend | Full-stack web app | Mobile app | Library/SDK | Script/automation | Other
- [ ] **Scope**: Prototype/experiment | MVP | Production application
- [ ] **Timeline pressure**: Urgent hack | Normal | Long-term maintainability priority

---

## 3. Tech Stack

### Language & Runtime
- [ ] **Primary language**: TypeScript | Python | Go | Rust | Other
- [ ] **Runtime/version**: Node 20+ | Python 3.11+ | etc.
- [ ] **Rationale**: Why this choice? (performance, team familiarity, ecosystem)

### Framework
- [ ] **Backend framework**: Next.js | Express | FastAPI | Django | Hono | None | Other
- [ ] **Frontend framework** (if applicable): React | Vue | Svelte | None | Other
- [ ] **CSS approach** (if applicable): Tailwind | CSS Modules | Styled-components | Plain CSS

### Package Manager
- [ ] **Package manager**: npm | pnpm | yarn | pip | poetry | uv

---

## 4. Data Layer

### Database
- [ ] **Database needed?**: Yes | No | Maybe (clarify use case)
- [ ] **Database type**: PostgreSQL | MySQL | SQLite | MongoDB | Redis | None | Other
- [ ] **Hosted or local?**: Local dev only | Managed service (which?) | Self-hosted
- [ ] **ORM/Query builder**: Prisma | Drizzle | SQLAlchemy | Raw SQL | Other

### Data Modeling
- [ ] **Key entities**: List the main data objects (User, Order, etc.)
- [ ] **Relationships**: Any complex relations to consider?
- [ ] **Data volume expectations**: Small (<10K rows) | Medium | Large (>1M rows) | Unknown

### Caching
- [ ] **Caching needed?**: Yes | No | Maybe
- [ ] **Cache layer**: Redis | In-memory | CDN | None

---

## 5. Authentication & Authorization
- [ ] **Auth required?**: Yes | No
- [ ] **Auth method**: Email/password | OAuth providers | API keys | JWT | Session-based | Other
- [ ] **Auth provider**: Self-built | NextAuth | Clerk | Auth0 | Supabase Auth | Other
- [ ] **Authorization model**: Simple (logged in/out) | Role-based (RBAC) | Permission-based | Row-level security

---

## 6. API Design (if applicable)
- [ ] **API style**: REST | GraphQL | tRPC | gRPC | None
- [ ] **API versioning strategy**: URL path (/v1/) | Header | None needed
- [ ] **Documentation**: OpenAPI/Swagger | GraphQL introspection | Manual | None
- [ ] **Rate limiting**: Required | Not required | Unknown

---

## 7. External Integrations
- [ ] **Third-party APIs**: List any external services (Stripe, Twilio, OpenAI, etc.)
- [ ] **Webhooks**: Receiving any? Sending any?
- [ ] **File storage**: Local | S3 | Cloudflare R2 | None
- [ ] **Email service**: None | SendGrid | Resend | SES | Other

---

## 8. Deployment & Infrastructure
- [ ] **Deployment target**: Vercel | Railway | Fly.io | AWS | Self-hosted VPS | Docker | Local only
- [ ] **Environment strategy**: Local → Production | Local → Staging → Production
- [ ] **CI/CD**: GitHub Actions | GitLab CI | None | Other
- [ ] **Secrets management**: Environment variables | Doppler | AWS Secrets Manager | .env files only

---

## 9. Testing Strategy
- [ ] **Testing level**: Minimal (critical paths) | Standard (unit + integration) | Comprehensive (+ e2e)
- [ ] **Test framework**: Jest | Vitest | pytest | Go testing | Other
- [ ] **E2E testing** (if applicable): Playwright | Cypress | None
- [ ] **Test database**: Same as dev | Separate test DB | In-memory/SQLite

---

## 10. Code Quality & Style
- [ ] **Linter**: ESLint | Ruff | golangci-lint | Other
- [ ] **Formatter**: Prettier | Black | gofmt | Other
- [ ] **Pre-commit hooks**: Yes (husky, lint-staged) | No
- [ ] **Type strictness**: Maximum strict | Moderate | Relaxed

---

## 11. Error Handling & Logging
- [ ] **Error tracking**: Sentry | None | Other
- [ ] **Logging approach**: Console (dev only) | Structured JSON | Log service (which?)
- [ ] **Log levels**: Define what triggers ERROR vs WARN vs INFO

---

## 12. Performance & Scaling Considerations
- [ ] **Expected load**: Low (<100 users) | Medium | High (>10K concurrent)
- [ ] **Performance bottlenecks to anticipate**: Heavy computation | Large file uploads | Real-time updates | None obvious
- [ ] **Scaling strategy**: Vertical | Horizontal | Not a concern yet

---

## 13. Security Requirements
- [ ] **Sensitivity level**: Public data | User data | Financial/health data | Highly regulated
- [ ] **Input validation**: Zod | Yup | Pydantic | Manual | Other
- [ ] **CORS policy**: Open | Restricted to specific origins | Same-origin only
- [ ] **Security headers**: Helmet.js | Manual | Handled by platform

---

## 14. Documentation
- [ ] **README**: Yes, comprehensive | Yes, minimal | No
- [ ] **API docs**: Auto-generated | Manual | None
- [ ] **Architecture docs**: Yes | No
- [ ] **Inline code comments**: Minimal (why only) | Moderate | Extensive

---

## 15. Open Questions
List anything that needs external input or research before deciding:
- [ ] 
- [ ] 
- [ ] 

---

## Pre-Implementation Checklist
Before writing any code, confirm:
- [ ] All sections above are complete or explicitly marked "not applicable"
- [ ] No conflicting choices (e.g., SQLite + horizontal scaling)
- [ ] Tech stack matches team/developer familiarity
- [ ] Deployment target supports all chosen technologies
- [ ] `PROJECT_SPEC.md` generated with final decisions

---

## Output: PROJECT_SPEC.md
Once all decisions are confirmed, generate a `PROJECT_SPEC.md` containing:
1. Project summary (name, description, type, scope)
2. Final tech stack with versions
3. Architecture overview (simple diagram or description)
4. Key entities and relationships
5. External dependencies list
6. Environment variables needed
7. Commands to bootstrap the project

**Only after PROJECT_SPEC.md is approved should implementation begin.**