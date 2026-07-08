# Research Notes — Principles Behind the Design

The design choices below are deliberate, drawn from established patterns for building **safe,
grounded, action-taking enterprise assistants.** They describe *how we intend to build*, not a
finished system.

## Guiding principles

1. **Grounded answers, with citations.** Responses should come from the company's own documents via
   retrieval (RAG), and cite the source. If the answer isn't in the company's knowledge, the
   assistant should say so rather than invent one, and distinguish **company policy** from **general
   guidance**.
2. **It should act, not just answer.** Beyond Q&A, the assistant is designed to perform real HR
   actions (e.g., apply/cancel leave, submit an expense) — the difference between an agent and a
   chatbot.
3. **Human-in-the-loop on every write.** Any action that changes data should require an explicit
   user confirmation before it runs. The assistant proposes; the person decides.
4. **Access enforced before the model sees data.** Role- and department-based access should be
   checked *in code, before* retrieval reaches the model — so the assistant can only ever use data
   the asking user is entitled to.
5. **Act as the user.** The assistant operates within the invoking user's own permissions — an
   employee cannot obtain a manager-only view, and vice versa.
6. **Provider-agnostic HRMS.** The HR system sits behind an interface so the design can target an
   open-source HRMS (Frappe HR) for the proof of concept and swap to other systems later without a
   rewrite.
7. **Model-agnostic.** The design treats language models as interchangeable; no single model or
   provider is a hard dependency.

## Engineering patterns the design uses
- **Retrieval-Augmented Generation (RAG)** for grounded, cited answers over the company's documents.
- **Tool/function-calling with a reason-act loop** so the assistant can call defined skills to read
  data and perform actions.
- **Multi-agent orchestration (fan-out + merge)** so a single question that spans HR, IT and Finance
  is split, routed to the right colleague, and returned as one combined answer.
- **Permission-aware retrieval** so knowledge is filtered by the asker's role/department at query time.
- **Guardrails as a safety layer** to screen inputs (e.g., prompt-injection / extraction attempts)
  before they reach the model.
- **A per-colleague safety check** (a lightweight "agent passport") intended to gate a colleague
  before it is allowed to take actions.

## What we deliberately keep simple
- **Non-technical by design.** Setup and configuration are intended to be self-serve and
  plain-language, so a non-technical HR or operations person can connect a system, configure a
  colleague, and test it — no coding.
- **One chat for employees.** The employee experience is a single conversation; the routing and
  governance happen behind the scenes.
