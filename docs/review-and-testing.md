# Review and Testing

The method separates implementation, testing, pre-review, formal review, and final approval. This separation is the core defense against AI overclaiming.

## Required Review Sequence

```mermaid
flowchart TB
  Build["Owner AI builds"] --> Self["Owner AI self-test"]
  Self --> Pre["Owner-side third-party pre-review"]
  Pre --> Fix["Fix all H/M/L or resolve visibly"]
  Fix --> Recheck["Re-run affected checks"]
  Recheck --> Formal["Formal third-party review"]
  Formal -->|Rejected| Fix
  Formal -->|Approved| Close["Wiki Close / approval readiness"]
```

## What Self Test Must Contain

Self Test records what the owner actually ran:

- Test command.
- Result count or pass/fail summary.
- Runtime target when relevant.
- Commit or document version.
- Missing checks and why they are missing.
- Any blockers.

Self Test is not final approval.

## Owner-Side Pre-Review

Before formal review, the owner arranges a separate review process. It must:

- Name the reviewer/process.
- Record High, Medium, and Low findings.
- Fix or formally resolve every finding.
- Re-run affected checks.
- Update evidence.

This catches obvious issues before the formal Review AI receives the request.

## Formal Review Scope

Formal review is delivery-unit review. It covers:

- Source or document delta.
- Design and acceptance criteria.
- Test evidence.
- Runtime/container evidence when applicable.
- Work tracker status and gate.
- Evidence path and target wiki.
- Index and work log synchronization.
- Handoff archive/inbox state.
- H/M/L finding treatment.
- Process or rule gaps.

Approving source code while evidence and tracker state are wrong is not approval.

## Test Policy

| Work type | Minimum checks |
|---|---|
| Documentation-only | Link/index sync, review evidence, acceptance/status consistency. |
| Source-only without runtime impact | Typecheck/build/test commands relevant to changed packages. |
| API/BFF/container/infrastructure | Typecheck/build/tests plus real container/runtime/API checks. |
| DB schema/migration | Migration verification, DB-ER authority update, ER sync check. |
| Auth/policy/privacy/money-adjacent | Tests plus Senior System Consultant and Senior Cabaret Consultant review. |

Static inspection alone is insufficient for runtime work.

## Finding Closure

A finding is closed only when one of these is true:

- Fixed and re-tested.
- Reclassified/resolved with reviewer rationale.
- Converted into a visible follow-up work package or blocker that does not invalidate the current gate.

Unlinked "fix later" prose is not closure.

## Reviewer Direct Fixes

Mechanical, non-behavioral review corrections can stay in the same review evidence as `reviewer-admin correction`.

Behavioral or source-affecting fixes make the reviewer an implementer. A separate third-party review/test confirmer is then required before completion.

