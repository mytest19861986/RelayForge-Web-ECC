# Architectural & Engineering Decisions

## ADR-001: Adaptive Engineering Harness V1
- **Date**: 2026-12-08
- **Status**: Accepted
- **Context**: Need a lightweight, evidence-driven engineering workflow inside Google Antigravity with ECC 2.2.3 without building unnecessary orchestration infrastructure.
- **Decision**: Adopt a 3-mode adaptive routing model (FAST, ENGINEERING, ADVERSARIAL) with hard quality gates, bounded corrective iterations (2 / 4 / 8), and a compact always-on rule in `.agents/rules/project-engineering.md`.
- **Consequences**: Clear escalation path for high-risk changes while keeping routine tasks fast and low-overhead.

## Pending Decisions
- Product requirements and MVP scope.
- Tech stack, data model, authentication, and deployment targets.
