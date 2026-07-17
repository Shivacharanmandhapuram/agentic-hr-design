# Proposed Resilience & Error Handling

> How the design proposes to behave when things go wrong — bad input, a failing dependency, or a
> partially completed action. These are **proposed** design intentions, not an implemented spec.

An action-taking assistant must fail safely: a failure should never leave HR data in an inconsistent
state, and it should never silently do the wrong thing.

## Failure principles

- **Fail closed on access.** If the access check cannot be completed with certainty, the request is
  denied and recorded — never allowed by default.
- **Deny is a first-class outcome.** Denials (unauthorised access, blocked input) are expected paths,
  returned as clear, safe responses and written to the audit log — not treated as crashes.
- **Guardrail before model.** Prompt-injection / extraction attempts are screened before any model
  call; unsafe input is refused without invoking the model.

## Action integrity

- **Confirm before execute.** No write occurs until the user explicitly confirms the proposed action,
  so an ambiguous or misread intent cannot mutate data.
- **Idempotent writes.** Action execution is proposed to be idempotent where possible (e.g. keyed on
  a confirmation/request id), so a retry after a timeout does not double-apply a leave request or
  expense.
- **Workflow-owned mutation.** Writes are performed by a workflow, not the raw model, giving a single
  place to validate, execute, and record the outcome.
- **Clear partial-failure reporting.** If a downstream system accepts part of a request and fails the
  rest, the design intent is to report exactly what did and did not happen, rather than assume
  success.

## Dependency failures

- **Graceful degradation.** If the HRMS or a knowledge source is unavailable, the assistant is
  proposed to say so plainly and offer escalation to a human, rather than fabricate an answer.
- **Bounded retries.** Transient failures (timeouts, rate limits) are proposed to use bounded retry
  with backoff; persistent failures surface an honest error and an escalation path.
- **Escalation as a safety valve.** When the assistant cannot resolve or safely proceed, it routes to
  a human via a structured case rather than guessing.

## Observability (design-level)

Every request and action is proposed to be traceable through the pipeline (screen → classify →
access-check → route → act → audit), so failures can be diagnosed against a recorded decision path.

> This document states intended behaviour. Concrete retry limits, timeouts, and error contracts are
> defined during implementation.
