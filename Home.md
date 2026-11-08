# 話題別の索引

各行は「ページ — 1行の要約 — 語句」。1つのページが複数の話題に出ることがある。

## 子の起動とモデル

- [[Issue #72: PR後のFIXの分担と評価|Issue-72-Post-PR-Fixes]] — 判断済みFIXの一括委譲、Rootの取り込み確認、計画回答40試行と費用未測定の限界 — `orchestrate`、Writer、PR HEAD、未追跡テスト、損益分岐
- [[Issue #71: 子の最終応答を result.md に取り出す|Issue-71-Result-File]] — 子のセッション記録から最終応答を取り出して Root が1回で読む仕組みと、その評価 — `run-agent.sh`、`session-result.py`、`result.md`、`result_path`、`herdr agent read`、`orchestrate`
- [[Issue #43: 役割別モデルの試験|Issue-43-Model-Trial]] — 子の役割別モデル・effort の採用構成と試験結果 — `run-agent.sh`、light/standard/deep、`claude-haiku-5-5`、`claude-sonnet-5-5`、`claude-opus-5-5`、`gpt-6-luna`、`gpt-6.1-sol`
- [[Issue #32: 委譲手段の選択と Agent hook|Issue-32-Delegation-Method]] — 内蔵 subagent と `orchestrate` の使い分けと、Agent tool の hook の実機観測 — `orchestrate`、`Agent`、PreToolUse、`.claude/settings.json`、Codex
- [[Issue #3: Herdr単独Worker実機E2E|Issue-3-Herdr-Single-Worker-E2E]] — Herdr で Worker 1つを起動・監視・回収した実機記録 — Herdr、`run-agent.sh`、`herdr-context.sh`、fail closed
- [[Issue #5: 2 Worker並行実行・自律判断の受入検証|Issue-5-Two-Worker-Autonomous-Acceptance]] — 2 Worker の並行実行と、並行・逐次・直接処理の判断の受入記録 — `orchestrate`、Worker、run 状態、受入・片付け
- [[Issue #4: Worker別branch/worktree分離|Issue-4-Worktree-Isolation]] — Worker ごとの branch・worktree の割当と照合 — worktree、`feature/issue<N>`、`test-worktree.sh`
- [[Issue #46: 1つのIssueで2つのWriterを並べる branch の命名|Issue-46-Two-Writers-Per-Issue]] — 同じ Issue の2つの Writer の branch 名の判定と、割り当ての重複の判定 — `check-worker-worktree.sh`、`run-pair.sh`、`feature/issue<N>-<worker>`、`duplicate assignment`

## Root の終了と履歴

- [[Issue #15: Root終了ゲートの設計判断と検証範囲|Issue-15-Root-Exit-Gate]] — Root の終了時に必要作業と子 run を照合する仕組みの設計と実機確認 — `work.json`、`root-exit-dispatch.py`、SessionStart、Stop hook、`finish-agent.sh`
- [[Issue #63: work.json version 2 の成果物の記録（plan）|Issue-63-Work-Plan-v2]] — 終了ゲートの work.json に成果物の一覧と並列／逐次の判断を加えた形式、移行時の挙動、Skill の評価の設計で足りなかった点 — `work.json`、version 2、`plan`、`root-exit-check.py`、`orchestrate`、`asked`、skill-creator、評価の設計
- [[Issue #68: 作業が増えて plan が変わらないときの終了ゲートの検出|Issue-68-Replan-Detection]] — 途中で作業が増えて plan が同じとき、Stop で一度 block する検出と実機確認 — `root-exit-dispatch.py`、`plan-snapshot.json`、`replan`、Stop hook、`work.json`
- [[Issue #17: 履歴監査Skillの設計判断と実履歴での結果|Issue-17-History-Audit]] — agent 履歴を当時の規則 revision と照合する監査の設計と結果 — `history-audit`、規則 revision、ctx

## レビュー

- [[Issue #10: review-depth-router 採点一致の記録|Issue-10-Review-Depth-Agreement]] — レビュー深度の採点が評価者間でどれだけ一致したかの記録 — `review-depth-router`、NORMAL/FOCUSED/FULL、rubric の版
- [[Issue #11: review-findings 受入記録|Issue-11-Review-Findings-Acceptance]] — Reviewer の指摘を FIX/SKIP/STOP で判定する Skill のクロス CLI 受入 — `review-findings`、Codex、Claude Code、Copilot CLI
- [[Issue #64: Issue の案を示す前の確かめ方と、その評価|Issue-64-Issue-Draft-Verification]] — 設計を含む Issue の案を確かめる手順と、新旧の規則を subagent で比べた評価 — `github-issue-creation`、AGENTS.md、skill-creator、with-skill/baseline、Reviewer
- [[Issue #67: 規則を変える Skill・AGENTS.md の変更の評価|Issue-67-Behavior-Evaluation]] — 振る舞いの評価を必要作業にする条件と、新旧の規則を subagent で比べた結果（#63 の評価の作り直しを含む） — `orchestrate` Routing 6、AGENTS.md、再現の課題、再現の課題の作り方、原文、対照の課題、Explore、Reviewer
- [[Issue #76: 評価のケースを判断の時点の原文で作る|Issue-76-Case-Source-Material]] — 評価のケースに判断の時点の材料を原文で渡し、評価者の見積もりを入れない規則と、新旧の比較（再評価で変更前 0/3・変更後 3/3）、変更前の版の選び方と採否の扱いの学び（#80） — `orchestrate` Routing 6、評価の設計、再現の課題、原文、見積もり、Explore

## Wiki と検索

- [[Issue #47: Wiki ノウハウの ctx 検索試験|Issue-47-Wiki-ctx-Search-Trial]] — Wiki のページを ctx に取り込んで検索した試験の結果 — ctx 2.4.1、`ctx import`、`--data-root`、`wiki-knowledge`
- [[Issue #55: Wiki の clone の許可ルールと反映の観測|Issue-55-Wiki-Clone-Permissions]] — Wiki の clone の Read/Edit の許可と、許可ルールの変更がどのセッションで効いたかの観測 — `.claude/settings.json`、`permissions.allow`、deny、worktree、信頼のダイアログ
- [[Issue #17: 履歴監査Skillの設計判断と実履歴での結果|Issue-17-History-Audit]] — 監査の途中で分かった ctx の復旧の記録を含む — ctx

## テストと CI

- [[Issue #40: テスト群の肥大化を抑える規則と、CI の所要時間|Issue-40-Test-Accretion]] — テスト追加の規則、見直しの閾値、CI の工程ごとの時間、変異テストで分かった検出の穴 — `tests/README.md`、`tests/ci-step-times.py`、`step-times`、`$GITHUB_STEP_SUMMARY`、fixture の複製、変異テスト
- [[Issue #62: 拒否処理の未検出変異への検出テスト|Issue-62-Reject-Path-Mutants]] — policy-guard と publication-check の未検出変異5件を検出した assert、同値の1件、NUL を含む commit の作り方、判断の伝え方の規則の評価（効果は示せていない） — `policy-guard.py`、`publication-check.py`、変異テスト、`hash-object --literally`、`pre-push`、AGENTS.md、Routing 6、評価

## 設計原則

- [[設計原則と旧版の教訓|Design‐Principles]] — 作り直しの理由、残す価値、再導入しないもの、記録の置き場 — v0、旧テンプレート、Orchestrate、Herdr
