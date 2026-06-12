# AI Roles

This method treats AI agents as accountable process roles. A single product name does not automatically define the role; the role is defined by ownership, phase, and evidence.

## Role Matrix

| Role | Typical tool | Main responsibility | Cannot do |
|---|---|---|---|
| Owner AI | Claude Code or Codex | Build source or documents, run self-tests, fix findings, prepare evidence. | Give final approval for its own work. |
| Owner-side pre-reviewer | Separate AI process, often a fresh high-capability model context | Review owner output before formal review. | Replace formal third-party review. |
| Review AI | Usually Codex for Claude-origin work | Formal delivery-unit review. | Approve work it materially implemented unless a separate reviewer verifies that delta. |
| Senior System Consultant | Review persona/role | Architecture, data, API, auth, tests, runtime, release safety. | Ignore business workflow and field risk. |
| Senior Cabaret Consultant | Review persona/role | Store operations, customer/cast flow, privacy, money-adjacent and legal/audit risk. | Treat technical passing checks as business acceptance. |
| Closer | Assigned AI or user process | Wiki Close, evidence sync, index sync, archive checks. | Move to human approval without evidence alignment. |
| User | Human owner | Business decisions, final approval, release authorization. | Delegate final accountability to AI. |

## Claude Code

Claude Code is commonly used as the Owner AI for implementation-heavy work because it is effective at source edits, local refactoring, and multi-file changes. In this method it must:

- Read current operational rules before work.
- Record a START line before non-trivial work.
- Work from the active source root and current work package.
- Produce real self-test evidence.
- Arrange owner-side third-party pre-review before formal review.
- Fix or resolve all findings, including Low.
- Hand off to Codex or another Review AI only after evidence is ready.

If Claude Code performs a review role for business-domain work, the evidence must confirm that a high-capability review model was used, and the review must include Senior System Consultant and Senior Cabaret Consultant sections.

## Codex

Codex is commonly used as the formal Review AI for Claude-origin work and can also be an Owner AI when explicitly assigned. In formal review it checks the full delivery unit:

- Source or document delta.
- Runtime evidence.
- Self Test evidence.
- Owner-side pre-review evidence.
- Work tracker status/gate/evidence path.
- Vault/index/log synchronization.
- Handoff archive state.
- Handling of High/Medium/Low findings.
- Process gaps, stale evidence, and script weakness.

When Codex approves a Claude-origin request and more work remains, it creates the next Claude Code handoff in the same closeout unit. If no next action exists, the reason is recorded.

## Reviewer Direct Fix Rule

A reviewer may fix only narrow administrative drift in the same review evidence, such as a link correction or index reference. That is a `reviewer-admin correction`.

If the reviewer changes source, tests, schema, migration, API behavior, infrastructure, business logic, acceptance meaning, workflow-script logic, or tracker status/gate logic, it becomes a `reviewer-applied fix`. The reviewer is now an implementer for that delta, and another independent reviewer or user-designated process must verify it before completion.

## Human Role

The human owner is not a rubber stamp. Human approval is required for:

- Release.
- Business or functional-spec decisions.
- Risk acceptance.
- External publication.
- Unblocking when AI cannot safely infer intent.

