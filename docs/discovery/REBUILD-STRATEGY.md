# Rebuild Strategy & Engineering Options — `RelayForge-Web-ECC`

> **Context:** `RelayForge-Web-ECC` currently contains zero application code (`docs/PROJECT-STATUS.md`) and operates under `.agents/rules/project-engineering.md` (*product delivery over unnecessary infrastructure; simplicity over premature complexity; hard quality & browser verification gates*).

---

## 1. Options Evaluated
- **Option A — Continue & Improve Existing Codebase:** Import `RelayForge-Web` as-is (Django 5.2 + 51-table PG16 + PgBouncer + SeaweedFS + media-worker + 52 KB vanilla `studio.js`), fix verified middleware/Compose bugs, close `OC-02..08`, and replace the frontend.
- **Option B — Reuse Selected Components with Redesigned Architecture (Recommended):** Build a lean, domain-driven MVP in `RelayForge-Web-ECC` (~12–18 tables, typed React/TS RTL UI, 4–5 core workflows, no premature `media-worker`/`SeaweedFS`/experimental messengers), while selectively auditing and reusing high-value domain designs, security primitives, and pure-Python algorithms/test vectors from `RelayForge-Web`.
- **Option C — Rebuild Independently from Validated Requirements (Zero Reuse):** Design and implement everything from scratch without porting any `RelayForge-Web` logic, schemas, or contracts.

---

## 2. Comparative Matrix

| Criterion | Option A: Continue Existing | Option B: Selective Reuse + Redesign | Option C: Independent Rebuild |
|---|---|---|---|
| **Development Effort** | **High (Hidden):** Auditing 222 files, untangling 27 `web/*_m*.py` modules, replacing 52 KB vanilla JS, and closing `OC-02..08` rivals a rewrite. | **Medium-Low (Optimal):** Cuts ~60% premature scope while reusing hard-won domain logic (`UTF-16`, `Fact Guard`, `UNCERTAIN` state machine) after audit. | **High:** Re-discovers and re-implements Telegram `UTF-16` offsets, Persian normalization, and messenger edge cases from zero. |
| **Time to Market** | **Slow / Unpredictable:** Appears "built", but fixing middleware DoS/bottlenecks, broken S3 networking, and untyped UI stalls pilot launch. | **Fastest to Reliable MVP:** Delivers Telegram/Bale/Eitaa + AI Rewrite Studio + Safe Publishing cleanly without `media-worker`/`SeaweedFS` drag. | **Medium-Slow:** Clean velocity, but slower than Option B due to re-solving non-obvious messaging & RTL edge cases. |
| **Maintainability** | **Poor:** Milestone-coupled `*_m2..m8.py` layout, 51-table schema, untyped vanilla JS monolith, custom AST/PgBouncer workarounds. | **High:** Clean domain modules, explicit repository layer, typed React/TS RTL SPA, compact schema. | **High:** Cleanest Day-1 structure with zero legacy assumptions. |
| **Security** | **High Intent / Flawed Execution:** Strong RLS/vault concepts undermined by shared `.env.prod`, Caddy login DoS, `/operator` middleware bypass, and huge attack surface. | **Strong & Auditable:** Preserves proven security rules (no `MTProto`, `FORCE RLS`, `UNCERTAIN` guard, secret isolation) on a small, fully audited surface. | **Strong (Higher Edge-Case Risk):** Small surface, but higher risk of missing documented threat vectors unless reference lessons are studied. |
| **Scalability** | **Over-engineered & Unproven:** Built for 100k queue rows & 50 mixed-load tenants, yet `OC-07/08` remained unverified on target host; single-node SPOF. | **Right-Sized:** Handles 50–500 pilot tenants smoothly via Postgres `SKIP LOCKED` / standard queue + stateless API; scales cleanly in Phase 2. | **Right-Sized:** Clean horizontal scaling path matched to measured load. |
| **Technical Debt** | **Very High:** Inherited spec-vs-code drift (React spec vs vanilla code) and premature 10-container complexity. | **Very Low:** Strips premature complexity upfront while keeping clean boundaries. | **Zero Inherited Debt:** Only self-authored debt. |
| **Testing Requirements** | **Heavy / Costly:** 19 existing backend test files (unverified), 0 frontend/E2E tests; high cost to verify 12 views + 4 worker types + PITR. | **High Confidence & Fast:** Small MVP scope enables fast unit/integration tests + real Playwright RTL browser E2E gates. | **High Confidence (Slower Setup):** Must author all domain-edge test fixtures from scratch. |
| **Operational Cost** | **High:** 9 persistent containers (`web-api`, 4 workers, `pgbouncer`, `postgres`, `seaweedfs`, `caddy`) + `pgBackRest`/`age` from Day 1. | **Low:** Single modest VPS/PaaS (App + Worker + Postgres + Caddy) with standard encrypted backups. | **Low:** Same lean Day-1 footprint as Option B. |

---

## 3. Recommendation: **Option B (Selective Reuse + Redesigned Lean MVP)**

1. **Reject Option A:** Inheriting `RelayForge-Web` as-is carries verified high-severity security bugs (`.env.prod` secret sprawl, Caddy login DoS, middleware bypasses), broken S3 networking, 27 milestone-tangled web modules, and a 52 KB untyped vanilla JS UI.
2. **Adopt Option B with a Mandatory Audit Gate:**
   - **Preserve architectural principles:** No cloud `MTProto`, PostgreSQL `FORCE RLS` (simplified to 2 roles), `UNCERTAIN` delivery reconciliation, honest messenger maturity tiers, and RTL/Bidi discipline.
   - **Selectively audit before porting:** Before Phase 06 implementation, inspect and audit pure-domain logic from `core/rich_text.py`, `core/fact_guard.py`, `core/rules.py`, and `adapters/messengers.py` (Telegram/Bale/Eitaa) as reference/test vectors. Port only clean, verified logic; rewrite anything tangled.
   - **Redesign cleanly:** Lean ~12–18 table schema, domain-structured backend (stack to be finalized in Phase 05 after user decisions), typed React + TypeScript RTL SPA with Playwright E2E coverage, isolated `/operator` route, and per-service secret scoping (never shared `.env.prod`).
