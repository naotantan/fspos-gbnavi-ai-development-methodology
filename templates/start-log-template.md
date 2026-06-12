# STARTログテンプレート

ファイル編集、テスト実行、進捗状態変更、証跡作成、レビュー工程の占有を伴うAI作業の前に使います。

```text
YYYY-MM-DD START <AI/process> <task-label> WP#<n|none> F-ID <id|none> Status/Gate <status|none>/<gate|none> - <intent>; expected writes/checks: <list>; branch/worktree: <branch or none>; request/evidence: <link>.
```

例:

```text
2026-06-12 START Codex public-methodology-docs WP#none F-ID none Status/Gate none/none - publish AI development methodology; expected writes/checks: docs repo, secret scan, third-party review evidence; branch/worktree: docs-publication; request/evidence: user request.
```
