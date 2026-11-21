---
type: Troubleshooting
description: 起動・回収・許可・検索・評価・Git で起きた問題と、確かめた原因・結果の一覧。
tags: [run-agent.sh, dontAsk, ctx, RTK, squash]
generated:
  by: process:wiki-knowledge
  at: 2026-11-21T01:21:49+09:00
---

# トラブルと原因

## 結論・記録時点の知見

### 起動・回収

| 症状・疑問 | 確認した原因・条件 | 解決・確認結果と限界 | 出典 |
|---|---|---|---|
| Workerは完了したのにrunnerが失敗 | doneを完了として受け付けていなかった | idle/doneを受理する修正後に実機回収成功。working/blocked等とは区別 | [[Issue-3-Herdr-Single-Worker-E2E]] |
| prompt通信失敗後、再投入してよいか | 通信切断後も元Workerは完了した | 元接続から回収。通信失敗だけでは未実行と判定できなかった | [[Issue-3-Herdr-Single-Worker-E2E]] |
| clean検査なのに不正な割当が通る | git statusの失敗を空出力としてclean扱い | exit確認を追加、破損indexの実Git fixtureで修正前FAIL→修正後PASS | [[Issue-4-Worktree-Isolation]] |
| Bashのjob-control警告 | 端末なしの対話Bashで同種警告を再現 | 非対話/制御PTYでは出ず。最初に警告を出したプロセス自体は未同定 | [[Issue-3-Herdr-Single-Worker-E2E]] |
| Writerが別worktreeを直し、テストはRoot側で実行 | runnerをRootのcwdから起動すると子はRootのcwdで始まる | #77で`--worktree`を加え、runnerが割り当てを確かめて子のcwdにする。省いたときは警告だけ | [[Issue-72-Post-PR-Fixes]]、[[Issue-77-Assigned-Worktree-Check]] |
| result.mdが取り出せない | 候補なし/複数、完了本文なし、記録形式依存 | nullと画面へのfallbackを記録。固有識別子による対応ではない | [[Issue-71-Result-File]] |

### 権限・信頼

| 症状・疑問 | 確認した原因・条件 | 解決・確認結果と限界 | 出典 |
|---|---|---|---|
| WriterでAgentが起動する・確認待ちになる | 許可リストだけではExploreを拒否できず、hookのaskも確認画面になる | Claude 2.1.316のdontAskでdenyを返すと拒否を確認。Codexの捕捉は未確認 | [[Issue-32-Delegation-Method]] |
| Wiki cloneの許可追加後も確認が出る | 既存sessionのallow反映が原因という推測。2026-11-07、Claude Code 2.1.319、Linux、手動モードでの観測 | 新sessionの新規ファイルのRead/Write/Readは確認なし。既存sessionでdenyの即時反映を確認。既存ページ編集は未試験、元の確認対象は未特定 | [[Issue-55-Wiki-Clone-Permissions]] |
| worktreeで信頼ダイアログが出ない | 本体だけ信頼済みでもallowが使われた | 2026-11-07、Claude Code 2.1.319、Linux、手動モードで観測。信頼継承の仕組みは未確認 | [[Issue-55-Wiki-Clone-Permissions]] |

#55の観測では`.git`はディレクトリ形式だった。gitdirを指すファイル形式の`.git`には`.git/**`のdenyが効かないという制約が原本に記録されている。autoモードで確認が出ない場合は、許可ルールと分類器のどちらが理由か区別できず、上記の手動モードの観測からは判断できない。

### 検索・履歴

| 症状・疑問 | 確認した原因・条件 | 解決・確認結果と限界 | 出典 |
|---|---|---|---|
| 検索を含む複合コマンドがexit 1 | 正規表現の不一致で同じ表示を再現 | RTK障害の根拠はなし。過去の各段階のexitは未記録 | [[Issue-3-Herdr-Single-Worker-E2E]] |
| Wikiだけの索引にCLI履歴が混ざる | data-rootを分けてもdaemonが履歴を自動検出 | 空HOME/XDGでCustomのみを確認。正式保証は未確認 | [[Issue-47-Wiki-ctx-Search-Trial]] |
| 被験がSkillを「ない」と申告する | RTKが`find`等の出力で`.agents/`の中を省く（`[+1 hidden]`） | ファイルをReadで直接開くよう文面に足すと全試行が開いた | [[Issue-88-Later-Work-Check]] |
| ctx更新後、索引が使えない | 実行ファイルの記録と配置先のgroup書込み権限によりowner-safe検査で拒否 | 人の端末で権限復旧・setup後に再索引。収録は部分的 | [[Issue-17-History-Audit]] |

### 計測・評価

| 症状・疑問 | 確認した原因・条件 | 解決・確認結果と限界 | 出典 |
|---|---|---|---|
| Claudeのtoken_usageが回収時null | cost-stateがCLI終了時に書かれる | Pane終了後のfinish-agent再集計で記録。Herdr自体からは取得しない | [[Issue-43-Model-Trial]] |
| 同じSkillでも評価結果が逆になる | 評価者の規模見積もりや後の実測が答えとして混入 | #72の実ケースで欠陥を発見、#76で比較時点を修正。少数計画回答の観測 | [[Issue-72-Post-PR-Fixes]]、[[Issue-76-Case-Source-Material]] |
| 採点モードは一致するのに判断が異なる | 必須ゲートでFULLに揃っても次元・ゲートに差 | #10は版ごとにモード・ゲート・次元を別集計 | [[Issue-10-Review-Depth-Agreement]] |
| dirty treeの変更を同一revisionと誤認 | 内容hashだけでは削除やmode-only変更を区別できない | PR #13の修正とGit fixture5ケースで確認 | [[Issue-11-Review-Findings-Acceptance]] |

### Git・公開

| 症状・疑問 | 確認した原因・条件 | 解決・確認結果と限界 | 出典 |
|---|---|---|---|
| squashの差分が別PRの変更を消す | `git reset --soft origin/main`の時点でorigin/mainが別PRのmergeで進んでいた | push前に気づいて作り直した | [[Issue-80-Comparison-Base-and-Adoption]] |
| `rev-list <base> -- <path>`が過去の版を落とす | 既定の履歴の簡略化がmergeで捨てられた側を省く | `--full-history`が要った | [[Issue-85-Policy-Guard-Removal]] |
| hookの`--upgrade`で未mergeの版を入れられる | 手元の`refs/remotes/<remote>/HEAD`を信じていた | `ls-remote --symref`でremoteのHEADと照合するよう直した | [[Issue-85-Policy-Guard-Removal]] |
| `gh issue view`の読み戻しが一致しない | 本文の末尾の改行が落ちる | 末尾の空白を除いて比べた | [[Issue-67-Behavior-Evaluation]] |

## 条件・根拠

各行は出典の当時の版に対する観測。表は今回の再実行や現在の環境の診断ではない。設計・詳しい検証条件は[[Home]]の各ページにある。

## 限界

原因未確定の観測は推測のまま残した。CLI更新後も同じ挙動になることや、対処を現在の環境へ適用できることは今回検証していない。

## 出典

[[Issue-3-Herdr-Single-Worker-E2E]]、[[Issue-4-Worktree-Isolation]]、[[Issue-10-Review-Depth-Agreement]]、[[Issue-11-Review-Findings-Acceptance]]、[[Issue-17-History-Audit]]、[[Issue-32-Delegation-Method]]、[[Issue-43-Model-Trial]]、[[Issue-47-Wiki-ctx-Search-Trial]]、[[Issue-55-Wiki-Clone-Permissions]]、[[Issue-71-Result-File]]、[[Issue-72-Post-PR-Fixes]]、[[Issue-76-Case-Source-Material]]、[[Issue-77-Assigned-Worktree-Check]]、[[Issue-80-Comparison-Base-and-Adoption]]、[[Issue-85-Policy-Guard-Removal]]、[[Issue-88-Later-Work-Check]]
