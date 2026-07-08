# Proposed Key Flows

> Sequence diagrams for the main journeys, as **proposed** during design (rendered with Mermaid).

## 1. Connect an HR system & sync (proposed)

```mermaid
sequenceDiagram
  actor Admin
  participant UI as Connections UI
  participant API as Platform API
  participant KV as Secret store
  participant HRMS as HR system (Frappe HR)
  participant DB as Datastore
  Admin->>UI: Enter HR system address + keys
  UI->>API: Save connection
  API->>KV: Store credentials securely
  Admin->>API: Sync
  API->>HRMS: Fetch employees + reporting lines
  HRMS-->>API: Employee records
  API->>DB: Upsert employees, link managers, provision HR colleague
  API-->>Admin: Directory synced; colleague ready
```

## 2. Apply for leave — confirm before write (proposed)

```mermaid
sequenceDiagram
  actor Emp as Employee
  participant Chat as Assistant
  participant G as Guardrail
  participant LLM as Model
  participant PP as Safety check
  participant Conf as Confirmation
  participant HRMS as HR system
  Emp->>Chat: "Apply for 2 days leave"
  Chat->>G: Screen input
  G-->>Chat: OK
  Chat->>LLM: Chat + tools
  LLM-->>Chat: Proposes apply-leave (with details)
  Chat->>PP: Colleague cleared to act?
  PP-->>Chat: Yes
  Chat-->>Emp: Confirmation card (nothing done yet)
  Emp->>Conf: Confirm
  Conf->>HRMS: Create leave request → route to manager
  Conf-->>Emp: Filed and sent for approval
```

## 3. Guardrail screen (proposed)

```mermaid
sequenceDiagram
  actor User
  participant Chat as Assistant
  participant G as Guardrail
  participant Audit
  participant LLM as Model
  User->>Chat: Message
  Chat->>G: Screen input
  alt Injection / extraction detected
    G-->>Chat: Blocked
    Chat->>Audit: Record denial
    Chat-->>User: Safe refusal (no model call)
  else Benign
    G-->>Chat: Allowed
    Chat->>LLM: Proceed
    LLM-->>User: Answer
  end
```

## 4. Manager approval (proposed)

```mermaid
sequenceDiagram
  actor Mgr as Manager
  participant API as Approvals
  participant HRMS as HR system
  actor Emp as Employee
  Mgr->>API: View pending requests (own reports only)
  Mgr->>API: Approve
  API->>API: Guard — not self, is the assigned approver
  API->>HRMS: Mark approved
  API-->>Emp: Notify decision
```

> All flows above describe the **intended** design; they are the blueprint for the build, not a record
> of a running system.
