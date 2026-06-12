# Full Methodology

This document explains the full AI-assisted development method used for FSPOS / GBNavi work. It is based on the external quality management explainer and the current operating rules, rewritten for public disclosure.

## 1. Why This Method Exists

AI coding agents are fast and useful, but they are not a substitute for delivery control. The main risks are:

- A builder accepts its own flawed work.
- A test result is claimed without being run.
- A review only checks source code and misses evidence, state, or handoff drift.
- A low-severity finding is left as vague future work.
- A work item moves forward while design, source, evidence, and tracker status disagree.

The method answers those risks with four constraints:

1. Separate builder, reviewer, and final approver roles.
2. Require durable evidence for every gate.
3. Use scripts for repeatable checks instead of handwritten memory.
4. Treat mismatched state as unfinished work.

## 2. Main Systems

| System | Purpose |
|---|---|
| Git host | Source-control truth for application code. |
| OpenProject | Work package backlog and phase lock source of truth. |
| Obsidian vault | Operational notes, design drafts, indexes, logs, handoffs, and review evidence. |
| Local scripts | Deterministic guardrails for start logs, snapshots, gate checks, evidence, handoffs, and sync checks. |
| Container runtime | Real app/runtime verification for containerized, DB, API, and infrastructure-facing work. |
| AI agents | Implementation, pre-review, formal review, and handoff execution. |

Public adopters can replace these systems with equivalents. The important property is not the brand of each tool, but the separation of responsibilities.

## 3. Nine Delivery Gates

| Gate | Meaning | Required proof |
|---|---|---|
| Backlog | Work exists and has a reason. | Work package, issue, or explicit request. |
| Scoped | Target, owner, review owner, and evidence path are known. | Status snapshot and target document/link. |
| Design | Design direction and acceptance criteria are drafted. | Design or Build-readiness artifact. |
| Design Ready | Build can start. | Parameter sheet, ER/data impact, service interaction, dependency, and state-transition coverage, or explicit not-applicable reasons. |
| Build | Owner AI implements or updates the artifact. | Commit or document delta. |
| Self Test | Owner AI proves the work locally. | Commands, results, runtime checks where applicable. |
| Third-party Review | A non-builder reviews the delivery unit. | H/M/L findings, fixes, re-checks, final verdict. |
| Wiki Close | Evidence, tracker state, indexes, and handoffs are synchronized. | Sync checks, archive state, approval-readiness evidence. |
| User Approval / Released | Human approval and release. | Human approval record and release evidence. |

## 4. Review Layers

The method uses three review layers.

| Layer | Actor | What it catches |
|---|---|---|
| Builder self-check | Owner AI | Basic correctness, obvious failures, command execution. |
| Owner-side third-party pre-review | Separate process or role before formal handoff | Defects that should not be handed to the formal reviewer. |
| Formal third-party review | Review AI that did not build the work | Delivery-unit correctness: source, evidence, tracker state, handoff quality, and process compliance. |

For business-domain work, the formal review must include two named perspectives:

- Senior System Consultant: architecture, API contracts, data integrity, authorization, tests, runtime, release safety.
- Senior Cabaret Consultant: real store operation, floor/customer/cast flow, privacy, role separation, money-adjacent risk, audit/legal concerns, business UX.

## 5. Findings Policy

Findings are recorded as High, Medium, or Low.

| Severity | Meaning | Required handling |
|---|---|---|
| High | Blocks correctness, safety, release, privacy, or gate validity. | Fix and re-review. |
| Medium | Material quality or process risk. | Fix or formally resolve before next gate. |
| Low | Small defect, process drift, stale evidence, or maintainability issue. | Still must be fixed, reclassified with rationale, or converted into a visible follow-up/blocker. |

Low findings are not a default carry bucket. They are work until resolved.

## 6. Evidence Model

Every important claim must have evidence. Evidence can be:

- Source commit or immutable review tag.
- Test command and result.
- Container health result.
- Real API request/response check.
- DB migration and ER sync check.
- Review evidence file.
- Work package status snapshot.
- Handoff note.
- Index/log sync result.
- Human approval record.

Evidence is not optional prose. If a check did not run, it must be recorded as missing, blocked, or not applicable with a reason.

## 7. Script-First Guardrails

Repeatable checks are scripts so both humans and AI agents run the same guardrails. Scripts cover:

- START log declarations.
- Work package snapshots.
- Collision checks.
- Review gate checks.
- Vault/index sync checks.
- Evidence templates.
- Handoff generation and archive.
- Approval readiness.
- Container self-test command generation and execution.
- DB-ER sync checks.
- OpenProject dry-run payload checks.
- OSS adoption checks.
- Quality metrics and state-sync audits.
- Handoff watchers.

See [tool-catalog.md](tool-catalog.md) for the full list.

## 8. Status Locking

Tracker status controls ownership.

| Status group | Owner |
|---|---|
| Build / In progress / Self Test | Owner AI |
| Third-party Review | Review AI |
| Wiki Close | Closer |
| User Approval | User |

An AI does not touch a locked work package unless it owns that phase or the user explicitly reassigns it. After any status or gate change, the agent re-queries the work package and records the new status, gate, evidence path, owner, review owner, risk, and acceptance criteria.

## 9. Freeze Protocol

Before formal source review:

1. Freeze the review target with a tag or immutable commit reference.
2. Run self-tests against that exact target.
3. Generate pre-review evidence that names the same commit.
4. Create the formal review request with the same commit.
5. Do not add new commits to that review branch until the review returns.

This prevents stale evidence and moving-target reviews.

## 10. Container and Runtime Rule

For containerized app, DB, migration, API, BFF, or infrastructure-facing work, static inspection is insufficient. Completion needs real runtime evidence:

- Dependency install or lockfile consistency.
- Docker image build for the relevant profile.
- Containers start and become healthy.
- Healthcheck commands work inside the image.
- API success and failure paths are checked through real HTTP.
- DB migrations are applied to a real dev DB when relevant.
- Secret scan is clean.
- Tested commit matches the evidence.

If the configured remote runtime is unavailable, the result is blocked. The method does not silently fall back to an easier local runtime.

## 11. Documentation Synchronization

The method treats documentation as part of delivery. Before completion:

- Design reflection is updated when design-affecting work occurs.
- The work tracker evidence path is current.
- Operational indexes are current.
- Work logs have START and outcome lines.
- Active handoff inboxes are clean or explicitly blocked.
- Confirmed documents are registered or synchronized where required.

A source change with stale design or evidence is incomplete.

## 12. Handoffs

AI handoffs are machine-readable operational files, not prose essays. They preserve:

- Task.
- Current state.
- Inputs.
- Blockers.
- Checks.
- Next actions.
- Autonomy scope.
- Evidence links.

The receiver executes the next actions end-to-end within its role unless a stop condition or business decision blocks it.

## 13. Public Safety Boundary

The public method publishes process, roles, and templates. It does not publish secrets, personal data, customer data, payroll amounts, paid API credentials, or private infrastructure endpoints. Internal paths and raw logs are rewritten into reusable public patterns.

## 14. Continuous Improvement

The workflow itself is reviewed. Repeated failures, stale evidence, weak scripts, and request defects become process findings. The owner fixes the rule or script, or creates an explicit follow-up. The method improves by turning repeated manual mistakes into automated checks.

