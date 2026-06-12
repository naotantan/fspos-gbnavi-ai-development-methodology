# START Log Template

Use this before any non-trivial AI work that may edit files, run tests, change tracker state, create evidence, or occupy a review phase.

```text
YYYY-MM-DD START <AI/process> <task-label> WP#<n|none> F-ID <id|none> Status/Gate <status|none>/<gate|none> - <intent>; expected writes/checks: <list>; branch/worktree: <branch or none>; request/evidence: <link>.
```

Example:

```text
2026-06-12 START Codex public-methodology-docs WP#none F-ID none Status/Gate none/none - publish AI development methodology; expected writes/checks: docs repo, secret scan, third-party review evidence; branch/worktree: docs-publication; request/evidence: user request.
```

