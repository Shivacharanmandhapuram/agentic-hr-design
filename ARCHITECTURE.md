# Proposed Architecture

> A design blueprint for how the platform is intended to be built. Everything here is **proposed**.

## System at a glance (proposed)

```mermaid
flowchart TB
  subgraph Entry
    EMP["Employee — one chat"]
    ADM["Admin — colleague builder"]
  end
  subgraph Orchestrator
    G["Guardrail screen"] --> C["Classify & plan"] --> AC["Access check (as the user)"] --> FO["Fan-out to colleague(s)"] --> MG["Merge answer"] --> AU["Audit"]
  end
  subgraph Colleagues
    HR["HR colleague"]
    IT["IT colleague"]
    FIN["Finance colleague"]
  end
  subgraph Data
    HRMS["HRMS (Frappe HR) — system of record"]
    VEC["Vector knowledge (RAG)"]
    LLM["Language model (interchangeable)"]
  end
  EMP --> G
  ADM --> Colleagues
  FO --> HR & IT & FIN
  HR & IT & FIN --> Data
  MG --> EMP
  Governance["Governance: RBAC · confirmation · audit · guardrails"] -.wraps.- Orchestrator
```

**Intended shape:** every employee request passes through the orchestrator (screen → classify →
access-check → route → merge → audit); each colleague is a configured unit that combines *skills*,
*knowledge (RAG)*, and a *confirmation step* for actions; the whole thing is wrapped by governance.

## Role model (proposed — two planes)

The design proposes **two independent role systems that combine per person**:

| Plane | Roles | How granted | Governs |
|---|---|---|---|
| **Platform** | owner · admin · domain-admin · support-agent · analyst | assigned by an admin/owner | the builder & governance surface |
| **HRMS-derived** | employee · manager | inferred from the HR system (a manager has direct reports) | the delegated employee surface (the assistant "acts as the user") |

A single person may hold both (e.g., an owner who is also a manager).

## Data model (proposed — core entities, high level)

```mermaid
classDiagram
  class Organization
  class User
  class Employee
  class HrmsConnection
  class Agent
  class KnowledgeSource
  class KnowledgeFolder
  class Confirmation
  class ApprovalRequest
  class AuditLog
  Organization --> User
  Organization --> Employee
  Organization --> Agent
  Organization --> HrmsConnection
  User --> Employee : linked by email
  Employee --> Employee : manager / reports
  Agent --> KnowledgeSource
  KnowledgeSource --> KnowledgeFolder
  KnowledgeFolder : allowedRoles / allowedDepartments
  Confirmation --> ApprovalRequest : on confirm
  Organization --> AuditLog
```

**Intended design notes:**
- Everything is scoped to an **Organization** (the tenant).
- A **User** (login) links to an **Employee** (HR record) by email; authorization derives from platform
  role-bindings **and** the manager/reports relationship.
- **Knowledge folders** carry `allowedRoles` / `allowedDepartments` to drive access-filtered retrieval.
- Action entities (**Confirmation → ApprovalRequest**) implement the confirm-then-execute path.
- Every sensitive action is intended to write an **AuditLog** entry (allow/deny).

## Stack (proposed)
A web app (Next.js), a relational store with vector search (Postgres + pgvector) for knowledge,
an interchangeable language model, and an open-source HRMS (Frappe HR) as the proof-of-concept
system of record — all behind a provider interface so systems can be swapped.
