# AGENTS.md

This file is the root source of truth for all human and AI contributors.

If you are an agent, read this file first, then continue with:
1. `README.md`
2. `docs/PRD.md`
3. `docs/ARCHITECTURE.md`
4. `docs/ROADMAP.md`
5. Any task-specific files you will edit

## 1) Project Mission

Build the canonical public directory of agent-friendly services: discoverable by humans, queryable by agents, and backed by verifiable compatibility metadata.

## 2) Product Outcomes (Non-Negotiable)

1. Every listed service must expose structured metadata useful to AI agents.
2. The directory itself must be agent-native:
   - `GET /api/openapi.json`
   - `/llms.txt`
   - `/llms-full.txt`
   - `/agents.json`
   - MCP endpoint/tools
3. Trust data (health, verification, compatibility score) must be auditable and timestamped.
4. Public-repo hygiene is strict: no secrets, no private customer data, no copied proprietary content.

## 3) Repo Principles

1. Spec-first: schema/contracts before UI polish.
2. API-first: backend contract stability over quick hacks.
3. Agent-first: anything added should be machine-readable where possible.
4. Evidence-first: claims (health, support level, verification) must link to measurable checks.
5. Small, reviewable changes: avoid giant unscoped diffs.

## 4) Default Tech Direction

- Frontend: Next.js (App Router, SSR-first for indexable pages)
- Backend: FastAPI + Pydantic, OpenAPI 3.1 at `/api/openapi.json`
- Database: PostgreSQL (Supabase acceptable), UUID IDs
- Search: Meilisearch (Postgres FTS fallback)
- Jobs: queued health checks + flow validation workers
- Interop: MCP server + well-known agent files

Do not replace core stack choices without a documented ADR in `docs/adr/`.

## 5) Canonical Domain Model (Minimum)

Core entities (must exist in schema/contracts):
- `services`
- `categories` (hierarchical)
- `tags` + `service_tags`
- `reviews`
- `health_checks`
- `service_versions`
- `service_environments`

Required service metadata includes:
- identity (`name`, `slug`, `description`, URLs)
- compatibility (`agent_support_level`, signup/auth methods, sandbox/human-approval flags)
- protocol links (OpenAPI URL, MCP URL, agents.json URL, llms.txt URL where available)
- trust signals (verification status, last check, uptime window, response time)

## 6) Agent Workflow Contract

Before implementing:
1. Restate objective and assumptions in the task/PR.
2. Locate existing contracts and reuse them.
3. Prefer extending existing patterns over introducing new abstractions.

During implementation:
1. Keep diffs minimal and cohesive.
2. Add or update tests for behavior changes.
3. Update docs when interfaces or behavior change.
4. If adding fields, update validation + API schema + example payloads.

Before finishing:
1. Run lint + tests locally.
2. Verify OpenAPI generation still works.
3. Verify no secrets committed (`.env`, API keys, tokens, credentials).
4. Provide a concise changelog and explicit follow-ups.

## 7) Code Quality Standards

1. Type-safe interfaces only (no untyped payloads crossing boundaries).
2. Deterministic behavior in ranking/scoring logic.
3. Idempotent ingestion/check jobs where feasible.
4. Explicit error handling for all external network calls.
5. No silent fallback that hides data quality issues.

## 8) Testing Minimums

For backend/API changes:
- Unit tests for business logic
- Contract tests for request/response schemas
- Integration tests for critical endpoints

For frontend changes:
- Component tests for key states
- Basic end-to-end smoke flow for listing/search/detail pages

For ranking/scoring:
- Snapshot or fixture-based tests to lock expected ordering behavior

## 9) Security and Abuse Baseline

1. Validate and sanitize all user-submitted URLs and text.
2. Rate-limit submission and review endpoints.
3. Log moderation actions with actor + timestamp.
4. Treat external specs/docs as untrusted input.
5. Never execute remote content from service metadata.

## 10) SEO + Machine-Readability Baseline

1. SSR indexable listing/detail pages.
2. JSON-LD on service pages (`Service`, `Offer`, `AggregateRating` where applicable).
3. Stable slugs and canonical URLs.
4. Keep `llms.txt`, `llms-full.txt`, and `agents.json` current with public endpoints.

## 11) Contribution Rules for Public Repo

1. Use clear commit messages and focused PR scopes.
2. Document tradeoffs in PR description.
3. Prefer incremental delivery over speculative infrastructure.
4. Any breaking API/schema change requires:
   - migration plan
   - version note
   - explicit impact list

## 12) Decision Escalation

When blocked, ask in this order:
1. Is there an existing contract or ADR?
2. Is backward compatibility required?
3. What is the smallest reversible change?

If still unclear, stop and propose 2-3 options with tradeoffs before coding.

## 13) Definition of Done

A task is done only when:
1. Code compiles and tests pass.
2. Contracts/docs are updated.
3. Any new behavior is observable (logs/metrics/check output).
4. Reviewer can reproduce outcome from the PR description alone.

---

If another `AGENTS.md` exists in a subdirectory, that file overrides this one for its subtree.
