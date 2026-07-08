# Proposed Orchestrator Design

> How one employee chat is intended to become a governed, multi-colleague experience. **Proposed design.**

## The pipeline (proposed)

```mermaid
flowchart LR
  M["Employee message"] --> S["1. Screen (guardrail)"]
  S --> C["2. Classify & plan (LLM)"]
  C --> A["3. Access check — as the user (RBAC)"]
  A --> F["4. Fan-out — 1–3 sub-tasks to the right colleague(s)"]
  F --> R["5. Retrieve (RAG, role-filtered) + run skills"]
  R --> MG["6. Merge into one answer"]
  MG --> AU["7. Persist + audit"]
```

**Intended behaviour per stage:**
1. **Screen** — a guardrail checks the message for prompt-injection / extraction before anything else; unsafe input is refused without calling the model.
2. **Classify & plan** — a model call determines the domain(s) and, for a compound request, decomposes it into 1–3 per-domain sub-tasks.
3. **Access check** — each sub-task is evaluated against the invoking user's permissions (the assistant acts *as the user*), so it can only read/do what that person may.
4. **Fan-out** — each sub-task is dispatched to the matching colleague (HR / IT / Finance).
5. **Retrieve + act** — the colleague answers from role-filtered knowledge (RAG) and/or calls its skills (reads immediately; writes go through confirmation).
6. **Merge** — sub-answers are combined into one coherent reply, with per-area sections when needed.
7. **Persist + audit** — the interaction and any action are recorded.

## Design intent
- **Single-domain requests** take the full tool/confirmation path directly.
- **Cross-domain requests** (e.g., an onboarding question touching IT + HR + Finance) are the reason for fan-out + merge — the employee asks once and gets one combined answer.
- **Routing never bypasses access** — it only decides *who answers*; the access check still gates *what* they can see or do.
- **Model routing (proposed):** use a smaller model for classification/simple answers and a stronger model for multi-step synthesis, keeping the design model-agnostic.

## Deliberate boundaries (by design)
- The orchestrator coordinates; it does **not** perform raw writes — a workflow does, only after user confirmation.
- Colleagues share one architecture, so adding a colleague is configuration, not a rebuild.
