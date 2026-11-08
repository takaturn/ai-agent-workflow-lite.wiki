# トラブルと原因

## 結論・記録時点の知見

### 起動・回収

| 症状・疑問 | 確認した原因・条件 | 解決・確認結果と限界 | 出典 |
|---|---|---|---|
| Workerは完了したのにrunnerが失敗 | doneを完了として受け付けていなかった | idle/doneを受理する修正後に実機回収成功。working/blocked等とは区別 | [[Issue-3-Herdr-Single-Worker-E2E]] |
| prompt通信失敗後、再投入してよいか | 通信切断後も元Workerは完了した | 元接続から回収。通信失敗だけでは未実行と判定できなかった | [[Issue-3-Herdr-Single-Worker-E2E]] |
| clean検査なのに不正な割当が通る | git statusの失敗を空出力としてclean扱い | exit確認を追加、破損indexの実Git fixtureで修正前FAIL→修正後PASS | [[Issue-4-Worktree-Isolation]] |
| Bashのjob-control警告 | 端末なしの対話Bashで同種警告を再現 | 非対話/制御PTYでは出ず。最初に警告を出したプロセス自体は未同定 | [[Issue-3-Herdr-Single-Worker-E2E]] |
| Writerが別worktreeを直し、テストはRoot側で実行 | runnerをRootのcwdから起動 | #72で起動元cwdへの依存を確認し、記述に反映 | [[Issue-72-Post-PR-Fixes]] |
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
| ctx更新後、索引が使えない | 実行ファイルの記録と配置先のgroup書込み権限によりowner-safe検査で拒否 | 人の端末で権限復旧・setup後に再索引。収録は部分的 | [[Issue-17-History-Audit]] |

### 計測・評価

| 症状・疑問 | 確認した原因・条件 | 解決・確認結果と限界 | 出典 |
|---|---|---|---|
| Claudeのtoken_usageが回収時null | cost-stateがCLI終了時に書かれる | Pane終了後のfinish-agent再集計で記録。Herdr自体からは取得しない | [[Issue-43-Model-Trial]] |
| 同じSkillでも評価結果が逆になる | 評価者の規模見積もりや後の実測が答えとして混入 | #72の実ケースで欠陥を発見、#76で比較時点を修正。少数計画回答の観測 | [[Issue-72-Post-PR-Fixes]]、[[Issue-76-Case-Source-Material]] |
| 採点モードは一致するのに判断が異なる | 必須ゲートでFULLに揃っても次元・ゲートに差 | #10は版ごとにモード・ゲート・次元を別集計 | [[Issue-10-Review-Depth-Agreement]] |
| dirty treeの変更を同一revisionと誤認 | 内容hashだけでは削除やmode-only変更を区別できない | PR #13の修正とGit fixture5ケースで確認 | [[Issue-11-Review-Findings-Acceptance]] |

## 条件・根拠

各行は出典の当時の版に対する観測。表は今回の再実行や現在の環境の診断ではない。設計・詳しい検証条件は[[設計判断|Design-Decisions]]と[[検証で分かったこと|Validation-Findings]]から参照できる。

## 限界

原因未確定の観測は推測のまま残した。CLI更新後も同じ挙動になることや、対処を現在の環境へ適用できることは今回検証していない。

## 出典・経緯

記録を整理した日: 2026-11-08。以下は出典に記された時点の結果で、今回の再測定ではない。参照したWikiの版は `d5acd453b8a0d1ad856e529b22295f7d3e26313b`。

- [[Issue-3-Herdr-Single-Worker-E2E]]
- [[Issue-4-Worktree-Isolation]]
- [[Issue-10-Review-Depth-Agreement]]
- [[Issue-11-Review-Findings-Acceptance]]
- [[Issue-17-History-Audit]]
- [[Issue-32-Delegation-Method]]
- [[Issue-43-Model-Trial]]
- [[Issue-47-Wiki-ctx-Search-Trial]]
- [[Issue-55-Wiki-Clone-Permissions]]
- [[Issue-71-Result-File]]
- [[Issue-72-Post-PR-Fixes]]
- [[Issue-76-Case-Source-Material]]
