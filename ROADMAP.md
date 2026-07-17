# Proposed Delivery Roadmap

> How we propose to grow the platform in phases. This is a **product-evolution** view — the order in
> which capability is proposed to come online — not a fixed schedule. Everything here is **proposed**.

The design is deliberately built so that a colleague is *configuration on a shared architecture*, not
a rebuild. That lets the platform start small and grow without re-architecting.

## Phase 1 — Core chat + HR colleague
The foundation: one employee chat, the orchestrator (screen → classify → access-check → answer →
audit), and the **HR colleague** with grounded policy Q&A (RAG + citations) and the first governed
actions (apply / cancel leave) behind confirmation and audit. Governance (RBAC, confirmation,
append-only audit) is present from day one — it is the spine, not a later addition.

**Proves:** grounded answers, access-before-inference, and the confirm → execute → audit action
lifecycle on a real HRMS.

## Phase 2 — IT & Finance colleagues + fan-out
Add the **IT** and **Finance** colleagues on the same architecture, and turn on **multi-colleague
fan-out + merge** so a single cross-domain question (e.g. onboarding) is split, routed, and returned
as one answer. Each sub-task is access-checked independently, so fan-out never widens what a user can
see or do.

**Proves:** the platform scales by configuration, and orchestration coordinates without bypassing
access.

## Phase 3 — Governance & operations surface
A governance/operations surface for administrators: audit-log review, the per-colleague safety check
("agent passport") status, knowledge-source management (Google-Drive-style per-file permissions), and
live human handover for unresolved cases.

**Proves:** the system is not just usable but *operable and auditable* by a non-technical
administrator.

## Design intent behind the phasing
- **Governance is not a phase.** It is enforced from Phase 1; later phases add surfaces for managing
  it, not the enforcement itself.
- **Each phase is independently demonstrable** — value lands early rather than only at the end.
- **Adding a colleague is configuration**, so Phase 2 does not re-open Phase 1's architecture.
