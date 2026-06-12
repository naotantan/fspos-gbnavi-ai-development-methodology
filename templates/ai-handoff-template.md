# AI引き継ぎテンプレート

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

`AUTONOMY: full` は、受け取ったAIが自分のガードレール内で `NEXT` を最後まで実行するという意味です。明示された停止条件または業務判断が必要な場合だけ止まります。
