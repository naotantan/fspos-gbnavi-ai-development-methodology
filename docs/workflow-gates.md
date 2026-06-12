# Workflow Gates

The workflow is built around explicit gates and phase ownership. A work item does not advance because an AI says it is done; it advances because the required evidence exists and the tracker state matches reality.

## Status and Gate Model

| Phase | Typical status | Typical gate | Owner | Required evidence |
|---|---|---|---|---|
| Intake | New / Backlog | none or G0 Scope | User or triage owner | Request exists. |
| Scope | Scoped | G0 Scope | Owner AI | F-ID, owner, review owner, target wiki, evidence path. |
| Design | In specification / Design | G1 Design | Owner AI | Design direction and acceptance criteria. |
| Build readiness | Design Ready | G2 Build | Owner AI | Parameter sheet, ER/data impact, service diagram, dependency diagram, state transition coverage or N/A reasons. |
| Build | Build / In progress | G2 Build | Owner AI | Source/document delta. |
| Self Test | Self Test | G2 Build | Owner AI | Commands, results, runtime checks where applicable. |
| Formal review | Third-party Review | G2 Build or review gate | Review AI | H/M/L review evidence and resolution. |
| Wiki Close | Wiki Close | G5 Wiki Close | Closer | Evidence, indexes, handoffs, tracker state aligned. |
| Approval | User Approval | G5 | User | Approval readiness and human decision. |
| Release | Released | G6 | User/release owner | Release evidence and approval record. |

## Build Readiness Minimum

Feature implementation cannot start from a thin scope note alone. Before Build, the target wiki or design documents must include:

- Parameter sheet.
- DB-ER diagram or explicit no-data-impact reason.
- Microservice interaction diagram or explicit N/A reason.
- Dependency diagram.
- State transition table or diagram when lifecycle status changes.
- Acceptance criteria and test approach.

## Work Locking

Open work phases are locked:

- Build, In progress, and Self Test belong to Owner AI.
- Third-party Review belongs to Review AI.
- Wiki Close belongs to the closer.
- User Approval belongs to the user.

Chat can express intent to reassign, but the operational assignment is not complete until the handoff, index, and tracker fields are aligned or a `pending-owner-sync` blocker is recorded.

## Stop Conditions

The workflow stops or records a blocker when:

- Required evidence is missing.
- Tracker status and evidence disagree.
- Secrets or private data may be exposed.
- Runtime is not aligned.
- A locked phase is owned by someone else.
- A required review or test confirmation cannot be separated.
- User/business decision is required.
- A completion claim would leave stale indexes, handoffs, or documents.

Blocked does not mean silent abandonment. The blocker is recorded, a compact choice-list is provided when the user must decide, and other actionable work can continue if it is independent.

