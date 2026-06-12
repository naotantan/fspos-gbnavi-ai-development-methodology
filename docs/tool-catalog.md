# Tool Catalog

This catalog lists the local automation used by the method. Names are shown as script names so teams can map them to their own tooling.

## Tool Categories

| Category | Purpose |
|---|---|
| Start and discovery | Make the current state explicit before work starts. |
| Quality checks | Find evidence drift, gate failure, design/source mismatch, and runtime gaps. |
| Review and evidence | Standardize review evidence, freeze targets, and enforce handoff readiness. |
| Development-flow helpers | Automate common flows, currently restricted where safety review requires it. |
| Handoff and operations | Route work between AI agents, archive completed requests, and monitor inboxes. |

## Current Script List

| Script | Purpose | Mode | Why it exists |
|---|---|---|---|
| `fspos-start-work.sh` | Append a compressed START line. | Write | Prevent invisible work and phase collisions. |
| `fspos-session-start.sh` | Read session context and optional WP snapshot. | Read | Avoid starting from stale memory. |
| `fspos-wp-snapshot.sh` | Capture one work package plus related index/log snippets. | Read | Ground long work in current tracker state. |
| `fspos-wp-context.sh` | Gather handoff/resume context for one WP. | Read | Reduce token load while preserving lookup paths. |
| `fspos-op-progress.sh` | Summarize work package pipeline state. | Read | Find stalled or active work. |
| `fspos-next-task-recommend.sh` | Recommend next task from active state. | Read | Keep agents moving without guessing priorities. |
| `fspos-claim-check.sh` | Detect possible same-WP or same-phase collisions. | Read | Avoid two agents editing/reviewing the same phase. |
| `fspos-vault-sync-check.sh` | Check vault links, indexes, evidence, and inbox state. | Read | Make stale operational records a visible failure. |
| `fspos-review-gate-check.sh` | Validate review request readiness. | Read | Block review requests without current self-test, pre-review, and H/M/L handling. |
| `fspos-er-sync-check.sh` | Compare DB schema/migration state with ER authority. | Read | Prevent database truth from drifting from design authority. |
| `fspos-oss-adoption-check.sh` | Check OSS adoption/defer decisions. | Read | Force explicit choices for auth, validation, storage, observability, integrations, and similar domains. |
| `fspos-approval-readiness.sh` | Decide whether User Approval is ready. | Read | Stop release when evidence is scattered or incomplete. |
| `fspos-container-selftest.sh` | Print or run container runtime checks. | Read or run | Prevent typecheck-only completion for runtime work. |
| `fspos-op-sync-dryrun.sh` | Dry-run work tracker field updates. | Dry-run or write with explicit apply | Avoid malformed custom-field writes. |
| `fspos-evidence-template.sh` | Generate evidence templates. | Write | Standardize frontmatter and review sections. |
| `fspos-pre-handoff.sh` | Check readiness before handoff. | Read | Keep draft self-tests from becoming formal evidence. |
| `fspos-review-freeze.sh` | Freeze review target and prepare request materials. | Write | Prevent moving-target reviews. |
| `fspos-handoff-generate.sh` | Generate compressed AI handoff files. | Write | Keep handoffs short, exact, and machine-readable. |
| `fspos-handoff-archive.sh` | Archive completed handoffs. | Dry-run or write with explicit apply | Keep active inboxes actionable. |
| `fspos-vault-log-rotate.sh` | Rotate large startup/log files into archive snapshots. | Dry-run by default | Keep startup context compact without losing history. |
| `fspos-quality-metrics.sh` | Summarize workflow quality metrics. | Read | Detect repeated rejection causes and drift patterns. |
| `fspos-state-sync-audit.sh` | Audit tracker, target, evidence, and request synchronization. | Read | Catch stale state across systems. |
| `fspos-watch-to-claude-code.sh` | Watch Claude Code-bound handoff inbox. | Watch/read | Notify humans without starting AI automatically. |
| `fspos-watch-to-codex.sh` | Watch Codex-bound handoff inbox. | Watch/read | Notify humans without starting AI automatically. |
| `start-handoff-watchers.sh` | Start both handoff watchers. | Run | Operational convenience for semi-automatic routing. |
| `stop-handoff-watchers.sh` | Stop watcher processes. | Run | Cleanly end watcher sessions. |

## Restricted Development-Flow Scripts

These scripts can help with common flows, but the method treats them conservatively. They are not allowed to bypass evidence, pre-review, or formal review requirements.

| Script | Purpose | Restriction |
|---|---|---|
| `fspos-dev-flow.sh` | Standard development-flow entry. | Dry-run/read-only until independently re-approved. |
| `fspos-selftest-generate.sh` | Draft self-test evidence. | Draft only; every claimed command must actually run. |
| `fspos-codex-request-create.sh` | Draft formal Codex request. | Must not create requests from Self Test alone. |
| `fspos-codex-fix-cycle.sh` | Support fix/re-review cycle. | Must preserve owner pre-review and H/M/L resolution. |
| `fspos-eval-commit.sh` | Record evaluation results. | Does not replace test or review evidence. |
| `fspos-er-sync-update.sh` | Help update ER authority. | Must be followed by ER sync check and manual review. |
| `fspos-op-chain-transition.sh` | Chain tracker transitions. | Requires fresh status/schema/lockVersion and post-query. |

## Non-Script Tools

| Tool | Purpose | Why it is used |
|---|---|---|
| `rg` | Fast file and text search. | Reduces context cost and speeds evidence discovery. |
| `git` | Source versioning, branches, tags, freeze points. | Makes review targets reproducible. |
| `gh` | GitHub authentication and publication. | Publishes public documentation and verifies remote state. |
| Typecheck/build tools | Static correctness and build integrity. | Catch code-level breakage before runtime checks. |
| Test runners | Unit/integration tests. | Prove expected behavior with repeatable commands. |
| Docker/compose | Runtime verification. | Prove containerized services actually start and respond. |
| OpenProject API | Work package state management. | Avoid manual UI drift and preserve machine-readable status. |
| Obsidian Markdown | Operational knowledge base. | Human-readable but linkable evidence and handoff storage. |
| Keycloak/OpenFGA | Auth/policy architecture baseline. | Avoid ad hoc production RBAC expansion. |
| Zod | API validation baseline. | Keep changed API validation explicit and testable. |

