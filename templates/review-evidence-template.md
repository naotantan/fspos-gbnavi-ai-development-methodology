# レビュー証跡テンプレート

```yaml
---
title: <レビュータイトル>
status: pending
created: YYYY-MM-DD
wp: <n|none>
f_id: <id|none>
target: <commit/doc/path>
reviewer: <AI/process>
result: pending
high: 0
medium: 0
low: 0
---
```

## 範囲

- 対象:
- コミットまたは文書バージョン:
- 作業項目の状態・ゲート:
- 確認した証跡:
- 対象外:

## 確認した項目

| 確認 | 証跡 | 結果 |
|---|---|---|
| 自己テスト | `<path>` | PASS / FAIL / MISSING |
| 作る側の事前レビュー | `<path>` | PASS / FAIL / MISSING |
| 型チェック・ビルド・テスト | `<command/result>` | PASS / FAIL / MISSING |
| 実行環境・コンテナ | `<command/result or N/A>` | PASS / FAIL / MISSING / N/A |
| 進捗管理・保管庫・索引同期 | `<command/result>` | PASS / FAIL / MISSING |

## システム専門レビューの指摘

| ID | 重要度 | 指摘 | 必要な修正 | 解決内容 |
|---|---|---|---|---|
| SYS-001 | 高 / 中 / 低 |  |  |  |

## 業務専門レビューの指摘

| ID | 重要度 | 指摘 | 必要な修正 | 解決内容 |
|---|---|---|---|---|
| CAB-001 | 高 / 中 / 低 |  |  |  |

## 判定

- 結果: APPROVED / REJECTED / APPROVED-BLOCKED
- 残るリスク:
- 次アクション:
