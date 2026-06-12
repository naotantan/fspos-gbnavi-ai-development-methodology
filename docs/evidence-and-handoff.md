# Evidence and Handoff Model

The method depends on durable records. Logs, evidence, handoffs, and indexes are treated as delivery artifacts, not side notes.

## Evidence Types

| Evidence | Why it exists |
|---|---|
| START log | Claims the work unit and records expected writes/checks. |
| Outcome log | Records done, blocked, handoff, review pass/fail, archive, or release. |
| Review evidence | Captures H/M/L findings, checks, fixes, and verdict. |
| Self-test evidence | Captures commands actually run by the owner. |
| Work package snapshot | Prevents stale tracker assumptions. |
| Freeze tag/commit | Makes review target immutable. |
| Handoff note | Routes work between AI agents with exact next actions. |
| Index entries | Keep operational lookup current. |
| Archive entry | Removes completed requests from active inboxes while preserving history. |

## START Line Format

```text
YYYY-MM-DD START <AI/process> <task> WP#<n|none> F-ID <id|none> Status/Gate <status|none>/<gate|none> - intent; expected writes/checks; branch/worktree; request/evidence link.
```

START lines are append-only. Do not rewrite another agent's START line. Add a correction or outcome line if needed.

## Handoff Format

AI handoffs use compressed label lines:

- `TASK:`
- `STATE:`
- `INPUTS:`
- `BLOCKERS:`
- `CHECKS:`
- `NEXT:`
- `AUTONOMY:`
- `EVIDENCE:`

The default autonomy is `full`: the receiver executes the listed next actions end-to-end within its own rules, stopping only at stop conditions or business decisions.

## Active Inboxes

The method uses active inboxes for AI routing:

- Codex-bound requests.
- Claude Code-bound requests.

Completed requests are archived. Active inboxes should contain only actionable pending work or explicitly blocked items.

## Watchers

Watchers detect new handoff files and generate local prompts/notifications. They do not start AI, call APIs, update work packages, or change source code by themselves. This keeps human control over execution while reducing missed requests.

## Archive Authorization

A completed handoff can be archived when one of these applies:

- Creator/requester confirmed.
- Reviewer marks it ready for user approval.
- Evidence-complete auto-archive conditions are met.

Auto-archive requires terminal/archive-eligible status, closure evidence, index/log updates, and backlinks.

