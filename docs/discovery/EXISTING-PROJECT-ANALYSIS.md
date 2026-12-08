# Existing Project Analysis — `RelayForge-Web`

> **Reference Repository:** `https://github.com/mytest19861986/RelayForge-Web` (branch `main`, 222 entries, inspected read-only on 2026-12-08)
> **Verification Boundary:** Analysis is based on direct read-only inspection of the repository tree, `pyproject.toml`, `.github/workflows/ci-m0.yml`, `deploy/docker-compose.prod.yml`, `deploy/README.md`, `src/relayforge/web/{settings,middleware,urls,endpoints}.py`, `src/relayforge/web/static/relayforge_ui/index.html`, recent commit history, and key architecture docs (`01, 02, 05, 15, 17, 23, 24, 25, 26`). Files not directly read (e.g., `database_schema.sql`, `migrations/*.sql`, `core/*.py`, `adapters/*.py`, `workers/*.py`, `tests/**`) are explicitly marked as **Documented/Unverified**.

---

## 1. Product Purpose & Evolution (Verified)
- **Purpose:** RelayForge is a Persian-first (`lang="fa" dir="rtl"`), AI-assisted content ingestion, style analysis, multimodal recreation (text, image, infographic, slideshow clip, podcast), and reliable publishing studio for Persian and international messengers (`01_EXECUTIVE_SUMMARY.md`).
- **Strategic Pivot:** Originally conceived as a single-user Windows desktop app (`127.0.0.1:8765`, SQLite, Windows Service, DPAPI, cloud MTProto), it pivoted to a **Multi-Tenant Web SaaS (`Web SaaS v2.0`)** on `Ubuntu 24.04 LTS`, targeting an initial **invitation-only closed pilot (~50 tenants with operator-managed plans)**.

## 2. User Roles (Verified + Documented)
- **Platform Operator (`relayforge_operator` / `/operator`):** Provisions closed-pilot tenants, sets immutable `OPERATOR_PLAN` budget caps (enforced by DB trigger `RF007`), and manages cluster-level DR/PITR (`01_EXECUTIVE_SUMMARY.md`, `settings.py`, `index.html`).
- **Tenant Users (5-Level RBAC):** Documented as `OWNER`, `ADMIN`, `PUBLISHER`, `EDITOR`, `VIEWER` via `tenants`, `users`, `tenant_memberships`, enforced via `require_permission()` in `endpoints.py` delegating to `core.security.permitted()` (exact permission matrix in `core/security.py` is unverified).

## 3. Architecture & Technology Stack (Verified)
- **Backend:** Python `>=3.12`, `Django 5.2` + `Django Ninja 1.3+`, `psycopg 3.2+`, `pydantic 2.9+`, `argon2-cffi`, `cryptography`, `httpx`, `ijson`, `Pillow` (`pyproject.toml`).
  - **No Django ORM / No Celery / No Redis:** Zero `models.py`; Django acts as an HTTP/auth/transaction wrapper around raw SQL and `django-ninja`.
- **Database:** `PostgreSQL 16` behind `PgBouncer` (`pool_mode = transaction`, `edoburu/pgbouncer:v1.24.1-p0`).
  - Documented as **51 tables** in schema `app` (`database_schema.sql` 94 KB + `migrations/0002..0008_*.sql`), `FORCE ROW LEVEL SECURITY` on all tables, composite FKs scoped to `tenant_id`, and `0 BYPASSRLS` across 6 non-superuser DB roles (DDL unverified).
- **Object Storage:** `SeaweedFS` (`chrislusf/seaweedfs:3.97`, Apache-2.0) replacing MinIO (`AGPLv3`/`410 Gone`).
- **Frontend (Spec vs. Code Discrepancy):**
  - *Documented (`05_MASTER_ARCHITECTURE.md`, `17_UI_UX_ARCHITECTURE.md`):* React + TypeScript RTL SPA with `Vazirmatn` font served by `edge-proxy` (Caddy).
  - *Actual Code (`repo-tree.txt`, `urls.py`, `index.html`):* **No `package.json`, no React, no TypeScript, no frontend tests.** Instead, 6 vanilla files in `src/relayforge/web/static/relayforge_ui/` (`studio.js` 52.3 KB, `views.js` 14.2 KB, `operator.js` 9.7 KB, `components.js` 7.3 KB, `studio.css` 18.7 KB, `index.html`), served directly by Django (`web-api`).
- **Workers:** 4 background containers in `docker-compose.prod.yml`: `worker-engine` (`dispatcher`), `export-ingestor`, `media-jobs`, and `media-worker` (isolated `network_mode: "none"`, Unix socket `/media/run/worker.sock`, FFmpeg sandbox).

## 4. Integrations & Messenger Maturity (Verified in Docs)
- **Messengers:**
  - `GA`: **Telegram** (Bot API + Desktop JSON Export upload; cloud personal `MTProto` strictly `BLOCKED`) and **Bale**.
  - `OUTBOUND_LIMITED`: **Eitaa** (official one-way outbound).
  - `EXPERIMENTAL`: **Rubika** and **Soroush Plus** (clean-room `httpx` adapters, pending live `AT-22` verification).
- **AI & Media:** OpenAI, Gemini, Stock Media (`adapters/ai_gateway.py`, `adapters/ai_media.py`, `adapters/stock_media.py` — internals unverified).

## 5. Testing & Deployment Infrastructure (Verified)
- **Testing:** `pytest` with 11 integration test files (`tests/integration/test_m1..m8`) and 8 unit test files (`tests/unit/test_m1..m7`, `test_static_gates.py`). Dev tools: `ruff`, `import-linter`, custom AST & supply-chain gates (`scripts/gates/`). **Zero frontend/browser E2E tests.**
- **Deployment:** Single-host Ubuntu 24.04 LTS Docker Compose (`deploy/docker-compose.prod.yml`) with **9 persistent services + 1 migration job**: `edge-proxy` (Caddy 2.8), `web-api`, `worker-engine`, `export-ingestor`, `media-jobs`, `media-worker`, `pgbouncer`, `postgres`, `s3-store`, `migrate-job`.

## 6. Incomplete Features & Open Gates (Verified in `24_OPEN_DECISIONS.md` & `26_FINAL_ARCHITECTURE_REPORT.md`)
- `OC-02`: Real `SIGKILL` worker crash test.
- `OC-03`: Authenticated `pgBackRest`/`age` PITR + RTO + `Crypto-Shredding` verification (`PARTIAL`; no PITR/WAL wiring in `docker-compose.prod.yml`).
- `OC-04`: Adversarial JSON export bomb tests + SeaweedFS 24h lifecycle rule (`PARTIAL`).
- `OC-07` & `OC-08`: 50-tenant mixed load benchmark & native Ubuntu 24.04 AppArmor verification (`PENDING HOST`).
- `DEC-01..04`: Unresolved product/ops decisions (object store, PITR retention disclosure, pilot dollar caps, experimental messenger go/no-go).
