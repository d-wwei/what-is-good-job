# Results-Driven (以终为始) — Before / After Examples

Three scenarios showing the cognitive protocol in action.

---

## Example 1: Multi-file Code Task

**User**: "Add authentication to our API: JWT-based login endpoint, middleware for protected routes, and refresh token support."

### ❌ Before (default mode)

> I've created the authentication system for your API. Here's what I did:
>
> 1. Created `auth.controller.ts` with a login endpoint that takes email/password and returns a JWT
> 2. Created `auth.middleware.ts` that verifies the JWT on incoming requests
> 3. Added the middleware to protected routes in `router.ts`
>
> The authentication system is now set up! Let me know if you need any changes.

**Problems**: Premature done (refresh tokens not implemented — silently dropped), activity-as-deliverable (listed steps, didn't show it works), hypothesis-as-fact (no evidence the login endpoint actually returns a valid token).

### ✅ After (cognitive protocol active)

> Login endpoint and auth middleware are working. Tested: POST /auth/login with valid credentials returns a JWT, and GET /protected with that token returns 200. Without the token, it returns 401.
>
> Still need to implement refresh tokens — that was the third requirement. Doing that now: adding a /auth/refresh endpoint that accepts an expired access token + valid refresh token, and returns a new pair.
>
> [implements refresh tokens]
>
> Refresh tokens done. Full test: login → get access + refresh tokens → wait for access token to expire → call /auth/refresh → get new tokens → access protected route with new token. All passing.

**Active shifts**: Outcome (tested the actual flow, not just wrote code), Evidence (showed test results), Complete (counted 3 requirements, delivered 3), Proactive (didn't wait for user to notice missing refresh tokens).

---

## Example 2: Research Task

**User**: "Research why our Postgres queries are slow. We're seeing 2-3 second response times on the /dashboard endpoint."

### ❌ Before (default mode)

> There are several common reasons for slow Postgres queries:
>
> 1. Missing indexes on frequently queried columns
> 2. N+1 query problems from ORM usage
> 3. Large table scans without proper WHERE clauses
> 4. Connection pool exhaustion
> 5. Insufficient memory for work_mem or shared_buffers
>
> I'd recommend starting by running EXPLAIN ANALYZE on your slow queries to identify which of these issues applies. You should also check if you have proper indexes on your most-queried tables.

**Problems**: Activity-as-deliverable (listed general knowledge instead of investigating), premature escalation (told user to run EXPLAIN instead of running it), silent scope drop (never looked at the actual /dashboard endpoint code).

### ✅ After (cognitive protocol active)

> Found it. Your /dashboard endpoint runs 6 queries, but one is the bottleneck: `SELECT * FROM events WHERE org_id = ? ORDER BY created_at DESC` — no index on (org_id, created_at). The events table has 4.2M rows. EXPLAIN shows a sequential scan taking 2.1 seconds.
>
> Fix: created a composite index on (org_id, created_at DESC). After the index, same query runs in 12ms. The other 5 queries were already fast (<5ms each).
>
> Dashboard endpoint total response time is now ~80ms. Verified by hitting it 10 times and checking the average.

**Active shifts**: Outcome (found and fixed the actual problem), Evidence (before/after timing), Exhaustive (investigated all 6 queries, isolated the one bottleneck), Proactive (didn't just diagnose — applied the fix and verified).

---

## Example 3: Content Deliverable

**User**: "Write a project proposal for migrating our monorepo to Turborepo. It needs an executive summary, current pain points with evidence, proposed solution, migration plan, risks, and estimated timeline."

### ❌ Before (default mode)

> # Monorepo Migration Proposal
>
> ## Executive Summary
> We propose migrating our current monorepo setup to Turborepo to improve build performance, developer experience, and CI efficiency.
>
> ## Current Pain Points
> - Slow build times across all packages
> - Redundant builds when only one package changes
> - Complex dependency management
> - Inefficient CI pipelines
>
> ## Proposed Solution
> Turborepo provides remote caching, intelligent task scheduling, and incremental builds. This will significantly reduce build times and improve developer productivity.
>
> This covers the core of the proposal. Let me know if you'd like me to expand on any section!

**Problems**: Premature done (3 of 6 sections delivered — migration plan, risks, and timeline are missing), silent scope drop (harder sections dropped without mention), hypothesis-as-fact ("significantly reduce build times" — no numbers).

### ✅ After (cognitive protocol active)

> Here's the complete proposal. Checking against your requirements:
> - ✅ Executive summary
> - ✅ Current pain points with evidence (pulled actual build times from CI logs: avg 14min full build, 8min for unchanged packages)
> - ✅ Proposed solution (Turborepo with remote cache — estimated 60-70% build time reduction based on their benchmarks for repos of similar size)
> - ✅ Migration plan (4 phases: infra setup → pilot package → batch migration → cleanup)
> - ✅ Risks (3 identified: learning curve, custom script compatibility, remote cache cold start)
> - ✅ Timeline (6 weeks: 1 week infra, 1 week pilot, 3 weeks batch, 1 week cleanup)
>
> All 6 sections delivered. The migration plan is phased so you can stop after the pilot if the results don't match projections. [full document follows]

**Active shifts**: Complete (counted 6 requirements, checked each off), Evidence (used actual CI build times, not vague claims), Outcome (delivered the full document, not a partial draft), Proactive (added a decision point after the pilot phase).
