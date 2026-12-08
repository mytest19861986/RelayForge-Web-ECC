# Technical & Security Assessment — `RelayForge-Web`

> **Sources:** Independent reviews by `architect` and `security-reviewer` subagents on fetched read-only reference files. All findings distinguish **Verified Facts** from **Documented/Unverified Claims**.

---

## 1. Architectural Strengths Worth Preserving
1. **Database-Enforced Multi-Tenancy:** PostgreSQL `FORCE RLS` with non-`BYPASSRLS` roles and `SET LOCAL app.tenant_id` inside explicit transactions prevents ORM-layer tenant leakage.
2. **Pragmatic Domain & Risk Decisions:** Blocking cloud `MTProto`, honest messenger maturity tiers (`GA` / `OUTBOUND_LIMITED` / `EXPERIMENTAL`), and `DISPATCHING_IN_FLIGHT` -> `UNCERTAIN` state machine with human reconciliation before replay.
3. **Envelope Encryption Concept:** Per-tenant `DEK` wrapped by `Master KEK` with `AAD` binding (`adapters/vault.py` — concept verified in docs; implementation unverified).
4. **Hardened Media Sandbox Design:** `media-worker` with `network_mode: "none"`, `read_only: true`, `cap_drop: [ALL]`, `pids_limit: 64`, and cgroup limits (for Phase 2 when media processing is introduced).

---

## 2. Verified Technical Debt & Architectural Flaws
1. **Spec-vs-Code Frontend Contradiction:** Architecture docs (`05`, `17`) specify a React + TypeScript RTL SPA served by Caddy, but actual code is a 52.3 KB untyped vanilla `studio.js` (plus 3 helper scripts) served by Django WSGI with **zero frontend or browser E2E tests**.
2. **Milestone-Driven Backend Erosion:** `src/relayforge/web/` has 27 Python files named by milestone (`routes_m2.py`, `routes_m3.py`, `ai_m4.py`, `media_m5.py`, `ops_m6.py`, `logical_m7.py`, `ui_lists_m8.py`) with no `adapters/postgres/` layer, contradicting `05_MASTER_ARCHITECTURE.md`.
3. **Hot-Path Performance Bottlenecks (`middleware.py:143-187`):**
   - Executes `app.fn_auth_resolve_session(%s)` **3 times** per authenticated request.
   - Writes/deletes `app.rate_limit_counters` even on `GET` polling (`events/poll` every 2–5s), causing DB write amplification.
   - Acquires `lock_tenant(...)` on every request and converts any streaming `/api/v1/*` response into HTTP `500`.
4. **Broken S3 Presigned Upload Networking (`docker-compose.prod.yml:14-25,81-93`):** `edge-proxy` is on `[edge_net, egress_net]` while `s3-store` (`SeaweedFS`) is only on `[data_net]` (`internal: true`), making browser direct-to-S3 presigned uploads unreachable via `edge-proxy`.
5. **Disproportionate Operational Complexity:** 9 persistent containers + 1 migration job, 6 Postgres roles, PgBouncer SCRAM userlists, SeaweedFS, and custom `2770` UID/GID media permissions—all on a single host (still a SPOF) for a ~50-tenant pilot.

---

## 3. Verified Security Findings

| Severity | Finding | Verified Location |
|---|---|---|
| **HIGH** | **Shared `.env.prod` exposes `RF_MASTER_KEK_B64`, `DJANGO_SECRET_KEY`, `RF_OPERATOR_BEARER_TOKEN`, and DB credentials** to internet-facing `edge-proxy` (Caddy) and untrusted-parser `export-ingestor`. | `deploy/docker-compose.prod.yml:6,16,23,27,31,35,62` |
| **HIGH** | **Global Login-Throttle DoS behind Caddy:** `_login_buckets` keys on `REMOTE_ADDR` (Caddy's internal bridge IP for all users), so 20 failed logins/min locks out **all tenants globally**. | `src/relayforge/web/middleware.py:41-50,128` |
| **HIGH** | **Middleware Bypass for Operator & Webhooks:** `/api/v1/operator/*` and `/api/v1/webhooks/inbound/*` completely skip `TenantRLSMiddleware` (auth, origin, CSRF, and rate limiting rely on unverified downstream views). | `src/relayforge/web/middleware.py:130-136` |
| **HIGH** | **Permissive `allowed_origin()`:** Returns `True` when `Origin is None`, including on `POST /api/v1/auth/login` (which lacks CSRF check -> Login CSRF risk). | `src/relayforge/web/middleware.py:53-57` |
| **HIGH** | **Over-Privileged Mount & Unhardened Infra Containers:** `web-api` mounts `/srv/relayforge/media:/media` RW (exposing `worker.sock` to internet-facing web); `edge-proxy`, `pgbouncer`, `postgres`, `s3-store` lack `cap_drop`, `no-new-privileges`, and resource limits; `postgres` has no WAL/PITR wiring despite `OC-03`. | `deploy/docker-compose.prod.yml:14-87` |
| **MEDIUM** | **Unthrottled Invalid Cookie Probing:** Random session cookies hit Postgres `fn_auth_resolve_session` before rate limiting. | `src/relayforge/web/middleware.py:138-148` |
| **MEDIUM** | **CSP & Dev Fallback Gaps:** CSP omits `object-src 'none'`, `base-uri 'none'`, `form-action 'self'`; `settings.py` falls back to passwordless localhost DSN instead of failing closed. | `middleware.py:77`, `settings.py:9,51` |
| **MEDIUM** | **CI & Supply-Chain Blind Spots:** `ci-m0.yml` has no CVE scan (`pip-audit`), container scan (`trivy`), SAST (`bandit`/`semgrep`), or secret scan (`gitleaks`); no lockfile/hash pinning; unpinned Docker images and mutable GitHub Action tags. | `.github/workflows/ci-m0.yml`, `pyproject.toml`, `docker-compose.prod.yml` |
