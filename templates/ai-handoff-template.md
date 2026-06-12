# AI Handoff Template

```yaml
---
title: <short-title>
status: pending
created: YYYY-MM-DD
target_wp: <n|none>
f_id: <id|none>
owner_ai: <Owner AI>
review_ai: <Review AI>
target_file: <path-or-link>
evidence: <path-or-link>
---
TASK: <verb-object>; WP#<n|none>; F-ID `<id|none>`; Status/Gate `<status>/<gate>`; branch `<branch>@<hash>` if source exists.
STATE: Target Wiki `<path-or-link>`; Evidence `<path-or-link>`; tracker lv=<n>; latest decision/verdict; exact blockers if any.
INPUTS: Required docs/evidence/commits: `<link>` `<link>`; preserve exact links and IDs.
BLOCKERS: H:<n> M:<n> L:<n>; `<blocker>`; owner `<AI/user>`; unblock condition.
CHECKS: self-test `<cmd/result>`; pre-review `<evidence>`; formal review `<evidence>`; missing checks explicit.
NEXT: 1) `<action>`; 2) `<action>`; stop condition `<condition>`.
AUTONOMY: full
EVIDENCE: `<evidence>` `<request>` `<log>`; no pasted logs; link full details.
```

`AUTONOMY: full` means the receiver executes `NEXT` end-to-end within its own guardrails and stops only for explicit stop conditions or business decisions.

