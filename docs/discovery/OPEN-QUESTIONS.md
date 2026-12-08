# Open Product & Engineering Questions — Phase 04

> These decisions require explicit **User / Product Owner approval** before proceeding to **Phase 05 (PRD & Architecture)**.

---

## 1. MVP Product Wedge (Critical)
- **Question:** Do you approve narrowing the MVP strictly to **Smart Channel Relay (`Copy / Rules / AI / Hybrid`) + Persian AI Rewrite Studio (`Fact Guard` + Freedom Modes) + Safe Publishing (`UNCERTAIN` Reconciliation) for Telegram, Bale, and Eitaa**, while deferring the generative media/podcast/infographic/slideshow suite (`media-worker`), Channel Intelligence analytics, Feedback Learning, and experimental messengers (`Rubika`, `Soroush Plus`) to Phase 2?

## 2. Commercial Model, Pricing & Pilot Quotas (`DEC-03`)
- **Question:** For the ~50-tenant closed pilot, which billing/quota model applies:
  - **(A) BYOK-only** (tenants bring their own LLM API keys + flat SaaS subscription)?
  - **(B) Operator-provisioned AI credits** (bundled/markup plan with strict daily/monthly caps)?
  - **(C) Hybrid** (both supported)?
- What exact default daily/monthly spend or token limits should apply per pilot tenant?

## 3. Messenger Scope & Telegram Source Ingestion (`DEC-04`, `DST-05`)
- **Question:**
  1. Confirm MVP launch messengers: **Telegram (`GA`)**, **Bale (`GA`)**, **Eitaa (`OUTBOUND_LIMITED`)**.
  2. Since cloud personal `MTProto` sessions remain strictly `BLOCKED`, is **Bot API live ingestion** (where the user's bot is added to source channels) + manual paste/forward sufficient for MVP, deferring Telegram Desktop JSON archive upload (`SeaweedFS` + `ijson`) to Phase 2?
  3. Are real test bot tokens and staging channels available for live verification of Telegram, Bale, and Eitaa?

## 4. Target Technology Stack (Not Prematurely Chosen)
- **Question:** The reference repo used Python (`Django 5.2 + Django Ninja` without ORM) on the backend and vanilla JS on the frontend (despite documenting React + TypeScript). For `RelayForge-Web-ECC`, do you have a preferred backend/frontend stack (e.g., **FastAPI/Python + React/TypeScript** vs **Next.js/TypeScript full-stack** vs **Django Ninja + React/TypeScript**), or should Phase 05 propose the optimal stack based on your approved MVP scope?

## 5. Hosting, Network Egress & AI Providers
- **Question:**
  1. Will production run on a **single `Ubuntu 24.04` VPS** inside or outside Iran?
  2. How should outbound network egress handle **Telegram Bot API & international LLM APIs** alongside **domestic messengers (Bale/Eitaa)**?
  3. Which specific LLM providers/models (e.g., OpenAI, Gemini, OpenRouter, local OpenAI-compatible) must be supported at MVP launch?

## 6. Backup, Recovery & Privacy Bar (`DEC-02`, `OC-03`)
- **Question:** For the ~50-tenant closed pilot, is **standard automated encrypted PostgreSQL backups (`RPO <= 1h`, `RTO <= 4h`, tested restore) + app-level secret encryption** acceptable for MVP, deferring continuous AEAD WAL PITR (`pgBackRest`/`age` `RPO <= 5m`), `Crypto-Shredding`, and self-service tenant logical backup/restore UI to Phase 2?
