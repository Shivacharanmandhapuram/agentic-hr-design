# Proposed Privacy & Compliance by Design

> How the design proposes to treat personal and sensitive HR data. These are **design principles**
> that shape the build — not compliance certifications or legal guarantees. Everything here is
> **proposed**.

HR data is among the most sensitive data an organisation holds. The design treats privacy as an
architectural property, enforced in code, rather than a policy layered on afterwards.

## Principles

- **Data minimisation at retrieval.** The assistant only ever works with the records the asking user
  is entitled to. Access is checked *before* any data reaches the model, so retrieval cannot surface
  data outside the user's scope — a chunk is visible only if it is unrestricted or the user's
  role/department matches.

- **Purpose-bound access.** Delegated actions run within the invoking user's own permissions ("act as
  the user"). An employee cannot obtain a manager-only view, and vice versa.

- **Explicit consent on writes.** Every state-changing action is proposed to require an explicit
  human confirmation before it executes — the person decides, the assistant does not act silently.

- **Auditability.** Privileged and data-changing actions are proposed to be recorded in an
  append-only audit log (allow and deny), so access to sensitive data is reviewable after the fact.

- **Secrets segregation.** Credentials for connected systems are proposed to live in a managed secret
  store, never in plain configuration or in prompts.

- **No training on customer data.** The design treats the language model as a stateless,
  interchangeable component; customer HR data is proposed to be used for retrieval and action at
  request time only, not to train or fine-tune models.

## Regulatory awareness (design-level)

The design is intended to make regulatory alignment achievable, without asserting compliance here:

- **Access & confidentiality** map to the least-privilege and audit expectations common to data-
  protection regimes (e.g. GDPR-style access limitation and accountability).
- **Right-to-explanation posture** is supported by grounded, cited answers and by the audit trail
  that records what was accessed and what action was taken.
- **Jurisdiction & labor-law specifics** (retention windows, localisation, statutory payroll/leave
  rules) are recognised as configuration and legal-review items for the production phase, not
  properties the design fixes on its own.

> This document describes intended design behaviour. Formal compliance for any specific jurisdiction
> is established during implementation and legal review, not by this repository.
