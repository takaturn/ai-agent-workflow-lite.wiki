# Issue #5: 2 Worker並行実行・自律判断の受入検証

実施日: 2026-10-12 JST。対象: [Issue #5](https://github.com/takaturn/ai-agent-workflow-lite/issues/5)、親 [Issue #2](https://github.com/takaturn/ai-agent-workflow-lite/issues/2)。前提 #3/#4はmerge済みのHEAD `db7a93a`を使用。

## 結論と境界

このRootの実機運用で4つの判断ケースを実行・検証した。独立成果物は2 Worker、依存・共有writeは逐次、軽微な1件はRoot直接処理。AGENTS.mdを起点にorchestrate Skillを読み、ユーザーに追加の並行指示やSkill指定を求めず判断した。モデルに並行化を強制する新しい常駐制御は追加していない。

これは同じRootの受入演習であり、未知の新規セッションに4つの依頼を盲検投入した評価や反復安定性の証明ではない。ローカルGit fixtureの51/52は割当識別用で、GitHubの実Issue #51/#52ではない。費用削減・一般的な時間短縮は未判定。

## 実装

### 最新更新：順序識別・run状態・受入／片付け（2026-10-12）

PR #9へ本体commit `04a625ab013c7f38b512976707729b9970c639c6` をpush済み。以下が現状で、後段の初回公開時点の未commit／未チェック記述は履歴として残す。今回の承認範囲はpush・Issue/PR本文更新・Wiki公開。最新headのCI確認とGitHub再レビューは別工程で、今回は未実施。merge・Issue closeなし。

- 順序識別: `tests/test-pair-order.py` が起動先行A/B × 完了先行A/B × 失敗none/A/B/bothの16ケースを制御。結果・stderr・終了コード・peer完了の対応がPASS。起動直後の片側失敗とBの事前検査失敗も確認。隔離fixtureで帰属ラベルを交換するとFAILすることを確認。これは模擬runnerの制御ロジック検証であり、実AIで全16順序を再現した証拠ではない。既存の別worktree・別Pane同時稼働E2Eと合わせて、Issue #5の指定された結果識別項目を確認済みへ更新する。
- 出力障害: 初回の整形出力だけ失敗して後続が成功するケース、最終status表示の失敗でも両PIDを待つケースを修正前FAIL→修正後PASSで確認。両PIPESTATUSを即時保存し、出力障害時も入力をdrainする。assignment表示は両起動の前。元runner失敗と出力失敗を区別する。
- PRのP2: agent名を起動前出力とsummaryへ保存。成功・起動失敗・prompt失敗の整合をテスト。HerdrがPane IDをagent targetに受け付けることはRootのget/readで確認し、「名前なしでは操作不能」という前提と診断改善を区別した。返信・resolveはcommit `128c63e` で完了済み。
- 開始情報: run_id、親Pane、agent名、cwd、summaryパスをPane作成前に公開し、子IDを起動前にcheckpoint。task_sha256は一度読み込んだ送信対象テキスト（Shell末尾改行正規化後）のhashで、後から変更されたファイルを再読しない。タスク本文・生ログは保存しない。
- 状態分離: phaseはinitialized / pane_created / agent_ready / prompt_wait / result_collected、runner statusはrunning / returned / failed。prompt_waitは呼出し中の記録で、送信成功の証拠ではない。各checkpointを一時ファイルから置換し、書込失敗は後続処理へ進まず停止する。結果回収後もroot_acceptance=pending、cleanup=retained。
- `finish-agent.sh`: Rootが成果とfocused checksを独立確認後、短い検証メモと当該summaryを渡す。親・子・agent名・cwd・idle/doneを照合し、受入とclose_attempted=trueを先に記録、当該子だけclose、親layout読戻し後にclosedを記録する。helperはRootの受入申告を記録するもので、成果の正しさを自動判定しない。失敗・別本人・未完了・別Root・受入書込失敗はcloseせず保持。
- 回復: close後の記録失敗でも、同じ受入Rootと元メモを維持し、明示再実行で親有／子無を確認できればclose再送なしでclosedへ収束。close試行後に子がまだ見える場合は再送せず手動確認で停止。既にclosedの場合はlayout一致時だけno-op。worktree削除・auto-retry・mergeなし。

#### レビューと実行証跡

Root実装と固定SHAのReader設計調査を並行実施。独立した敵対的静的レビューのP2（task hashの二重読取、close後記録失敗の回復、曖昧なcloseの再送）を反映し、それぞれ失敗fixtureで修正前FAIL→修正後PASS。最終静的再レビューはpassed:true、findings:[]。Reviewerは動的fixtureを実行していない。最終Reviewerの初回passed:falseは、追加の二系統レビューを誤って必須条件にしたためと説明され、リポジトリの単一Reviewer枠・再帰委譲禁止に合わせた判定を読み戻した。コード欠陥がないという文面だけで初回falseを成功扱いしていない。

Rootで `bash tests/test-runner.sh`、`python3 tests/test-finish-agent.py`、`bash tests/test-pair.sh`、`python3 tests/test-pair-order.py`、`bash tests/test-worktree.sh`、Bash構文、diffチェックがPASS。checkpoint各段階の書込失敗、本人・cwd・親・状態不一致、受入記録失敗、close失敗・応答消失・layout反映遅延・close後記録失敗と再実行を模擬Herdrで検証。

実機ではReviewer稼働中のprompt_wait/running/pending/retainedを読戻し、結果回収後のreturned/pending/retainedと分離を確認。Rootがレビュー報告を受け入れ、helperでaccepted/closedへ遷移。最終run `run.iDEXNopi` はclose_attempted:trueとaccepted_by:`w3G:p1`を確認し、再実行はno-op。親layoutはRootのみ。これはReviewer報告の受入スモークであり、任意のWriter成果の正しさや全障害を実機再現した証明ではない。

#### 残る境界

単一Root・信頼できる当該summary・処理中のPane再割当なしが前提。原子的ファイル置換は強制電源断時の永続性や複数Rootのglobal lockを保証しない。実AIでの全順序・障害再現、反復安定性、Claude、実行中追加指示、背景プロセス全停止、tokens/費用比較は未検証またはunavailable。Issue #6の比較評価は未完了のまま。Issue #5のチェック完了はmerge／closeやこれらの保証を意味しない。

- AGENTS.mdの自動トリガーとorchestrate Skillのルーティングを整合。
- 最大2 Writer、別branch/worktree/Pane、1 worktreeに1 Writer。
- Rootが全稼働割当を直列照合。run-pair.shは2割当を起動前に検査し既存run-agent.shを再利用。
- 出力はWorker/Issue付き、各runnerの終了コードを保持。peerを停止・削除しない。全割当の台帳・自動merge・retry基盤は作らない。
- 狭い実装はcodex light (`gpt-6-luna`, low)、静的レビューはstandard (`gpt-6-sol`, medium)。deep昇格なし。

## 受入テスト4ケース

| ケース | 判断・実行 | 実測結果 |
| --- | --- | --- |
| 独立したA/B | alpha.pyのnormalizeとbeta.pyのword_countsは別成果物、依存・共有writeなし。別worktreeで2 Workerを自律委譲 | 同時workingを確認。Rootのassertと変更ファイル照合PASS。初回は「新規作成」の指示不足で両Workerがblockedを返し、明示的なタスク訂正を1回行って既存Paneから再開。初回runner exit 0は成果成功ではない |
| Aの成果に依存するB | RootがAのJSON schemaを作成・読戻し後、BのCSVを生成。独立部分はないため逐次 | headerがschemaのfieldsと一致、A先行の時刻関係も確認PASS。追加Worker 0 |
| 別成果物だが共有write | shared.txtのtitle/statusを変更。共通ファイルを検出して逐次patch、間に読戻し | 最終的に両変更が保持されPASS。追加Worker 0、同時writeなし |
| 軽微な1件 | minor.txtの誤字1箇所。委譲のオーバーヘッドが利益を上回るためRoot直接 | 正確な期待文字列を確認PASS。追加Worker 0 |

Rootの対応は `w3G:p1`。独立ケースWorker Aは `w3G:p9`, `implement-1791772988-34946`, `feature/issue51`, worktree末尾 `issue-51-a`。Worker Bは `w3G:p8`, `implement-1791772988-34949`, `feature/issue52`, worktree末尾 `issue-52-b`。両者のworkingを同じ観察タイミングに読み戻した。他の3ケースは同じRoot Paneで専用fixture repoを逐次編集。結果JSONはGit管理外に保存し、Pythonで4ケースを集計・検証した。

Root検証: normalizeは空・負数・重複・昇順・入力非破壊、word_countsは空・重複・大文字。最終Git statusはAでalpha.pyのみ、Bでbeta.pyのみ。共有fixtureとWorkerのworktreeは別。無害・非機密のローカルタスクに限定。

## 先行した実機E2E・介入検証

初回は起動時blocked/timeoutとTrust UIを観測し、承認を自動回答せず停止。次の継続時には両Paneがidleだったので、identity/cwdを照合して実タスクを投入した。Trust待ちの解消方法自体はRootが実施・観測したものではない。

- 2体の同時working→done、worker-a/worker-bの正確なファイル内容をRootで確認。
- 両方がsleep-onlyタスクでworking中、AだけにEsc。Aはターン中断、Bはworkingのままsleep 30を完了。Esc後もAに背景terminalの表示あり。全子プロセスのkill成功とは扱わない。
- Bが完了後に追加指示し、内容再確認の応答を取得。実行中の追加指示は未検証。
- 受入成果をfixture repoのみでsnapshotし、clean状態へ戻してpair runnerを明示的に1回再検証。A `w3G:p6`、B `w3G:p5`は同じagent-list応答でworking。両runner exit 0、pair exit 0、Root exact-byte照合PASS。最初のpython shim検査はmise設定不足で失敗、その後cmpで検証成功。ユーザー設定・sandboxは変更していない。

Herdrで名前・Pane・cwd・working/done・短い結果を対応付けられ、停止対象をpeerと取り違えず監視できた。狭いPaneでは表示が細かく折り返されるため、Rootのプログラム検証を併用した。使いやすさの一般評価はしない。

## 独立レビューと修正

read-only codex standardを `w3G:p7`, `review-1791772960-31731` で起動。既存runner/checker、新規pair/test、AGENTS/Skill/README/CIの差分を静的確認。動的テストは実行せず `tests_executed:false`。

P2を1件検出: READMEの同時稼働確認済み記述と「並行・停止は未実施」が矛盾。未実施記述を修正し、ターン中断・完了後追加指示と、背景プロセス全停止・実行中追加指示の未検証範囲を区別。再レビューはpassed:true、security_concerns/logic_errors/suggestionsはいずれも空。

Rootでtest-pair.sh、test-runner.sh、test-worktree.sh、Bash構文、git diff --checkがPASS。test-pairは模擬runnerで、実AI E2Eの証拠と混同しない。出力識別の回帰は修正前FAIL→修正後PASSを確認済み。

## 片付け・残件

### PR作成後の更新

ユーザー承認後に本体をcommit/pushし、[PR #9](https://github.com/takaturn/ai-agent-workflow-lite/pull/9)を作成（head `1d3f2cfc4fc97e4f21cd5a0b0eaa737fbf1378d5`、base main）。当該headのpush/pull_requestのshell CIはともにSUCCESS。Issue #5は24項目を証跡に基づきチェックし、起動・完了・エラー順序の制御した全順序パターンは未検証のため1項目を未チェックに維持。親Issue #2のフェーズ2など該当項目も更新したが、#5全体と比較評価は未チェック。両Issue/PRはOPEN、merge/closeなし。以下の「未commit」記述は初回公開時点の履歴であり、現在の公開状況はこの更新が正規情報。

成果受入・レビュー後、作成した各Paneのidentity/cwd/doneを再確認して閉じ、layoutでRoot `w3G:p1`のみを確認。他workspaceのPaneは操作していない。fixture worktreeは証跡としてGit管理外に保持。

本体変更は未commit・未push・PRなし。Wikiの公開はこの記録だけを別リポジトリへcommit/pushする。Issue #5/#2はcloseしない。リモートCI・本体の公開/mergeは未実施。一般的な反復安定性、新規Root盲検、Claude、実行中追加指示、背景プロセス全停止、tokens/料金/逐次並行比較は未検証またはunavailable。比較評価はIssue #6の範囲。
