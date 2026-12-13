# 知りたいことから探す

## 設計判断を知りたい

- [[設計原則と旧テンプレートから得た教訓|Design‐Principles]] — v0 開始時に残した価値・再導入しないもの・記録の置き場 — v0、Herdr、light/standard/deep
- [[委譲・作業分離の設計判断|Delegation-Design]] — 並列と逐次、worktree、同じ Issue の2 Writer、PR 後の FIX、割り当ての確認 — orchestrate、Writer、`--worktree`
- [[完了判定と計画の設計判断|Completion-Design]] — 終了ゲート、成果物の宣言、途中の作業追加の検出 — work.json、plan、replan
- [[レビュー・評価・監査の設計判断|Evaluation-Design]] — 振る舞い評価の設計で観測したこと、比較の土台、履歴の証拠 — Routing 6、behavior-evaluation-design、history-audit

## 検証で分かったことを知りたい

- [[Herdr実行と結果回収の検証|Herdr-Validation]] — 単独・並列・中断・回収・片付け・割り当ての確認 — runner、result.md、finish-agent
- [[完了判定と計画の検証|Completion-Design#根拠]] — Stop の実機確認、version の移行、replan の検出 — work.json、終了ゲート
- [[モデル選択と委譲費用の実測|Model-and-Cost-Findings]] — standard の試験、料金換算の条件、小規模 FIX の実費用 — Luna、Haiku、Sonnet、Sol
- [[レビューの採点と指摘対応の検証|Review-Validation]] — rubric 別の一致とクロス CLI の限定試験 — review-depth-router、FIX/SKIP/STOP
- [[振る舞い評価で分かったこと|Behavior-Evaluation-Findings]] — Issue 別の比較結果、再現しなかったケース、誘導の影響 — baseline、Explore、RTK
- [[テスト・CI・拒否処理の検証|Tests-and-CI-Findings]] — CI の所要時間とジョブ単位の見直しの目安、変異の検出、同値の変異 — publication-check、step-times
- [[Wiki検索と履歴監査の検証|Search-and-Audit-Findings]] — 検索の試験、履歴の索引、監査が unknown になった理由 — ctx
- [[ユーザーの不満と喜びの見直しの記録|User-Feedback-Review]] — 7日ごとの回の数値、候補ごとの発生と分類、次の回に確かめること — user-feedback-review、feedback-observe.py
- [Issue-105-Textlint-Lockfile](Issue-105-Textlint-Lockfile): textlint の依存をロックファイルで固定し npm ci で入れる判断、保護対象と事前承認の範囲 — lintgate、install-failed
- [Issue-122-Unslop](Issue-122-Unslop): 報告専用の Skill unslop の取り込み、試作で見つけた重複とずれ — slop、code-simplification
- [Issue-111-Feedback-Review](Issue-111-Feedback-Review): 不満と喜びの見直しの仕組みの設計判断と、Codex の指摘で見送った限界

## 症状から原因を探したい

- [[トラブルと原因|Troubleshooting]] — 起動・回収・許可・検索・評価・Git で起きた問題と確認結果 — done、cwd、dontAsk、ctx、RTK、squash

## 判断の出典や作業の経緯を追いたい

- [[Issue別の履歴|Issue-History]] — Issue 別の記録の一覧 — Issue 番号
