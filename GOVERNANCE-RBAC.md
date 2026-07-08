# Proposed Governance & Access Control

> How the design keeps every interaction safe, scoped, and auditable. **Proposed design.**

## Principles
- **Enforce before inference.** Access is checked in code *before* any record reaches the model, so
  the assistant can only ever use data the asking user is entitled to — preventing inference-time leakage.
- **Two-plane authorization.** Platform role-bindings govern the builder/governance surface; the
  HRMS-derived employee/manager relationship governs the delegated employee surface. They combine per user.
- **Act as the user.** Delegated actions run within the invoking user's own permissions.

## Access-filtered knowledge (proposed)
Knowledge is organised into **folders** that carry `allowedRoles` and `allowedDepartments`. At query
time, retrieval is filtered so a chunk is visible only if it is unrestricted, or the user's role /
department matches. The design intent is **document-level access control at retrieval** — not relying
on model instructions to withhold data.

## The action lifecycle (proposed)

```mermaid
flowchart LR
  I["Intent (user asks)"] --> P["Permission check (as the user)"]
  P --> CF["Confirmation card (human-in-the-loop)"]
  CF --> EX["Execute via workflow (not the model)"]
  EX --> AU["Audit (allow/deny)"]
```

Every state-changing action is designed to: check permission → present an explicit confirmation →
execute through a workflow (never the raw model) → write an audit record.

## Capability model (proposed, illustrative)
Capabilities are granted per role, for example:

| Capability | owner | admin | domain-admin | support-agent | analyst | manager | employee |
|---|:--:|:--:|:--:|:--:|:--:|:--:|:--:|
| configure / deploy a colleague | ✔ | ✔ | ✔¹ | — | — | — | — |
| manage knowledge | ✔ | ✔ | ✔ | — | — | — | — |
| view live inbox | ✔ | ✔ | ✔ | ✔ | — | — | — |
| view analytics | ✔ | ✔ | ✔ | — | ✔ | — | — |
| decide approvals | — | — | — | — | — | ✔ | — |
| view own profile / apply leave | ✔² | ✔² | ✔² | ✔² | ✔² | ✔ | ✔ |

¹ a domain-admin can be scoped to a single colleague. ² only when the account is linked to an employee.

*(Illustrative of the intended model — the final capability set is defined during the build.)*

## Safety checks (proposed)
- **Guardrail screening** on every message (prompt-injection / extraction) before the model.
- **A per-colleague safety check** ("agent passport") intended to gate a colleague before it may take
  actions.
- **Append-only audit** of privileged and data-changing actions (allow/deny).
- **Secrets** (e.g., HR system credentials) are intended to live in a managed secret store, never in
  plain configuration.
