# Feature Inventory & Product Discovery — `RelayForge-Web-ECC`

> **Purpose:** Map existing `RelayForge-Web` capabilities against commercial value for a closed pilot (~50 tenants) and classify each feature into **Retain (MVP)**, **Redesign (MVP)**, or **Cut / Defer (Post-MVP)**.

---

## 1. Core Commercial Value Proposition
1. **Persian Cross-Messenger Bridge:** Reliable publishing across Telegram, Bale, and Eitaa with `UTF-16` rich-text fidelity and honest per-platform degradation previews.
2. **Deterministic + AI Editorial Spectrum (`Copy / Rules / AI / Hybrid`):** Deterministic forwarding works without AI, while AI modes provide controlled freedom (`Strict` / `Balanced` / `Creative` / `Fully Free`) + `Persian Fact Guard`.
3. **Safe Publishing & Cost Governance:** `UNCERTAIN` timeout/crash pause requiring human reconciliation before replay (preventing duplicate broadcasts), Emergency Stop, Dry Run, and strict spend ceilings.

---

## 2. Feature Classification

### A. RETAIN (Core MVP Value)
| Feature | Reference Evidence | Rationale |
|---|---|---|
| **Telegram & Bale (`GA`) + Eitaa (`OUTBOUND_LIMITED`)** | `01_EXECUTIVE_SUMMARY.md`, `adapters/messengers.py` | Core cross-messenger value with honest maturity tiering. |
| **Cloud `MTProto` Ban** | `01_EXECUTIVE_SUMMARY.md` (`BLOCKED`) | Eliminates IP cascade-ban and personal account takeover liability. |
| **`Copy` / `Rules` Routing + Scheduling + Dry Run + Emergency Stop** | `17_UI_UX_ARCHITECTURE.md`, `core/rules.py`, `core/scheduling.py` | Immediate deterministic value independent of AI; safe pre-flight simulation. |
| **Canonical Rich Text (`UTF-16`) & Degradation Preview** | `02_REQUIREMENTS_ANALYSIS.md`, `core/rich_text.py` | Solves hard Telegram `UTF-16` offset & cross-platform formatting edge cases. |
| **AI Text Rewrite Studio (Freedom Modes + Basic Fact Guard + Masked BYOK)** | `17_UI_UX_ARCHITECTURE.md`, `core/fact_guard.py`, `adapters/ai_gateway.py` | Core AI differentiation with hallucination/number-drift guard and key masking. |
| **Drafts + Safe Delivery (`UNCERTAIN` Reconciliation)** | `01_EXECUTIVE_SUMMARY.md`, `17_UI_UX_ARCHITECTURE.md` | Prevents silent double-posting in public channels on network timeout/crash. |
| **Multi-Tenant Auth, Default Workspace Entry & Operator Provisioning** | `02_REQUIREMENTS_ANALYSIS.md`, `17_UI_UX_ARCHITECTURE.md` | Required SaaS foundation (`HttpOnly` sessions, tenant isolation). |

### B. REDESIGN (Valuable, But Flawed or Overbuilt)
| Area | Verified Flaw in `RelayForge-Web` | Target Redesign for `RelayForge-Web-ECC` |
|---|---|---|
| **Frontend UI & Operator Separation** | Docs specify React + TS (`17_UI_UX_ARCHITECTURE.md`), but actual code is 52 KB untyped vanilla `studio.js` with 0 tests; `/operator` links exposed on tenant login/topbar (`index.html`); 12 separate views. | Typed **React + TypeScript RTL SPA** with bundled `Vazirmatn` + `<bdi dir="ltr">`, consolidated into **4–5 MVP views**, served by `edge-proxy`, with `/operator` strictly decoupled. |
| **Backend Module Layout** | 27 milestone-named files in `web/` (`*_m2..m8.py`), no `adapters/postgres/`. | Clean domain-bounded modules (`auth`, `tenants`, `channels`, `routes`, `studio`, `delivery`, `operator`) + explicit repository layer. |
| **Database & Isolation Machinery** | 51 tables, 6 DB roles, PgBouncer transaction-mode workarounds, custom AST gates. | Trim to **~12–18 MVP tables**; enforce PostgreSQL `FORCE RLS` cleanly with 2 roles (app + migrator) and standard pooling. |
| **Telegram Archive Import (`S3 + SeaweedFS + ijson`)** | Requires full `SeaweedFS` cluster + 24h lifecycle + `ijson` bomb guards before validating demand. | Start with Bot API live ingestion; defer `SeaweedFS` cluster (or support bounded single-file JSON upload if validated). |
| **AI Budget Ledger & Style Mixing** | Dual-tier micro-dollar SQL ledger + weighted multi-style package mixing. | Simple per-tenant daily/monthly token or cost cap + saved tone/prompt presets. |
| **Delivery Queue** | Custom water-filling fair queue for 100k rows. | Standard Postgres `SKIP LOCKED` or proven job queue with per-tenant rate limit + idempotency + `UNCERTAIN` state. |

### C. CUT / DEFER (Unnecessary or Premature for MVP)
| Feature | Reference Evidence | Rationale to Defer |
|---|---|---|
| **Rubika & Soroush Plus (`EXPERIMENTAL`)** | `01_EXECUTIVE_SUMMARY.md`, `DEC-04` | Undocumented APIs, unverified `AT-22`, high maintenance churn. |
| **Isolated `media-worker` & Generative Media/Podcast Suite** | `Dockerfile.media-worker`, `media_worker.py`, `persian_text_render.py` | Bundles 5 heavy sub-products (stock, image gen, infographics, FFmpeg clips, podcasts) + Unix-socket sandbox. Pass through native media in MVP; defer studio to Phase 2. |
| **Channel Intelligence Analytics** | `core/intelligence.py`, `17_UI_UX_ARCHITECTURE.md` | Depends on historical scraping; replace with user-provided sample posts in MVP. |
| **Feedback Learning Memory & Local GPU LLM** | `learning_m4.py`, `ADR-009`, `AIP-13` | Premature complexity and prompt-drift risk before core workflows stabilize. |
| **Crypto-Shredding, Custom AEAD PITR & Self-Service Tenant Backups** | `vault.py`, `tenant_backup.py`, `pitr_aead_archive.py`, `OC-03` | Overbuilt for 50-tenant pilot; use standard app-level secret encryption + automated encrypted DB backups with tested restore. |
| **5-Level RBAC & Full-Text Archive Search (`GIN tsvector`)** | `02_REQUIREMENTS_ANALYSIS.md`, `26_FINAL_ARCHITECTURE_REPORT.md` | Start with 3 tenant roles (`Admin`, `Editor`, `Viewer`) + Platform Operator. |
