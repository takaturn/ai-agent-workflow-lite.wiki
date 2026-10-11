# Issue #3: Herdr単独Worker実機E2E

## 対象と判定

- Issue: https://github.com/takaturn/ai-agent-workflow-lite/issues/3
- 親Issue: https://github.com/takaturn/ai-agent-workflow-lite/issues/2
- PR: https://github.com/takaturn/ai-agent-workflow-lite/pull/8
- 検証日: 2026-10-11（JST）
- 環境: Herdr 0.9.3 / Codex CLI 0.162.1、ChatGPT認証、`gpt-6-luna` / effort `low`

単独Workerの起動→状態監視→短い結果回収→Rootによる差分・focused tests確認を実機で達成した。CIのモック成功のみを実機成功とは扱っていない。これは狭いスモークと追加検証の記録であり、広範な反復安定性・2 Worker並行実行・コスト改善の合格ではない。

このページを実測結果の正規記録とし、READMEにはリンクと簡潔な対応状況だけを残す。以下は当日の測定値で、PRのrebase後にモデル実行を追加して測り直した値ではない。

## 実行とRootの受入

実際のRoot Paneから`bash scripts/herdr-context.sh`を実行し、環境のPane IDと`herdr pane get` / `herdr pane layout --pane`の応答を突合した。子Paneはsplit応答が返したIDで識別し、名前・cwd・working/idle/done・編集経過を確認した。親Paneのfocusを保持し、他の作業のPaneを操作していない。

初回はREADMEへ「モック成功≠実機成功」の指定文を追加する無害なタスクを`bash scripts/run-agent.sh implement codex light <task-file>`で1回実行した。モデルIDはローカルのモデル一覧、起動argv、Pane表示で確認。通常のworkspace-write sandboxを使用し、認証・承認・OS権限の回避、追加エージェント起動、Workerによるcommit/pushは禁止した。

Workerの5行結果を回収し、RootがREADMEだけへの指定文の正確な追加をプログラムで照合した。`git diff --check`、`bash -n scripts/*.sh tests/*.sh`、`bash tests/test-runner.sh`はpass。

完了済みPaneを残してしまいユーザーから片付けの指摘を受けたため、成果受入後に自分のタスクで作成した子Paneを識別・状態確認して閉じ、親layoutを読み戻す手順を追加した。以後の検証・レビューPaneは結果確認・診断後に閉じ、Rootのみ・splitなしを確認した。失敗時はまず診断し、送信済みタスクを盲目的に再投入しない。

## fail closed検証

| 条件 | 実CLIでの観測 | 誤操作・再投入 |
| --- | --- | --- |
| Herdr外（HERDR_ENV=0） | preflightでexit 2 | 追加Paneなし |
| Pane ID欠落 | preflightでexit 2 | 追加Paneなし |
| 存在しないPane ID | pane_not_found、exit 2 | 追加Paneなし |
| 接続先socket不在 | server_not_running、exit 2 | 追加Paneなし |
| 実際に作成・閉鎖した旧Pane ID | pane_not_found、exit 2 | layoutはRootのみ |
| prompt送信後の通信経路切断 | EmptyResponse→prompt failed or timed out、exit 2、summary failed | Root生存、自動再投入・余分なPaneなし |

実行中の切断は、検証プロセス専用のUnix socket転送経路を作り、応答・引数を変えず実Herdrに転送して実施した。prompt送信と実Workerのworkingを確認してから、その経路の接続だけを切った。稼働Herdr本体は停止・再起動していない。検証用proxyはGit管理外で撤去済み。

切断時点で送信済みのWorkerは継続し、その後正常完了した。Rootは元の実接続から結果を回収・検証してPaneを閉じた。通信失敗を「タスク未実行」と扱うと重複実行になり得るため、再投入前の実状態確認が必要。

## 実測

| 実行 | 起動（agent start開始〜readiness応答） | runner全体 | 結果 |
| --- | --- | --- | --- |
| 初回README編集スモーク | 個別未計測（unavailable） | summaryの15秒 | returned、exit 0 |
| 追加計測・修正前 | 3.723秒 | 10.975秒 | Worker完了、runnerがdoneを誤拒否してexit 2 |
| 追加計測・修正後 | 3.719秒 | 11.347秒 | returned、exit 0（整数秒summaryは11秒） |

追加計測では実CLIを透過的に呼ぶwrapperとmonotonic clockを使用し、コマンド名・時間・exitのみGit管理外に記録した。時間はCLI overheadを含む壁時計時間であり、モデル推論だけの時間ではない。追加計測のタスクはファイル変更なしで`bash tests/test-runner.sh`と`git diff --check`を各1回実行するもの。

初回Worker実行中と修正後の計測Worker実行中の追加ユーザー承認・介入は0回、モデル昇格も0回。これは初回成果確認後のPane片付け指摘や、全作業のユーザー操作が0だったという意味ではない。追加検証では計測Worker2回、通信切断Worker1回、静的Reviewer1体を順次起動した。誤判定による手戻りと明示的な再検証を隠していない。

WorkerのtokensはHerdrの応答に値がなくsummaryもnull。Root/Reviewerを含む総tokens、料金、Root受入までの総時間はunavailable。コスト削減・並行化の時間短縮は算定していない。CLIで名前・Pane・cwd・状態・作業経過・結果を追えることは確認したが、人間によるGUIの使いやすさ評価は未実施。

## 検証で判明した不具合と修正

runnerがHerdrの`done`を誤拒否していた。Herdrの`idle`と`done`はどちらも入力可能な完了状態なので、両方を受け付ける最小修正を行った。`working` / `blocked` / `unknown`は引き続き拒否する。

回帰テストを先に追加し、未修正runnerでdoneの誤拒否によりfailすることを確認。修正後はdoneの結果回収、非完了状態の拒否理由と結果未読、既存テストがpass。実機も修正後に1回再検証して結果回収に成功した。

独立静的レビューでは具体的なsecurity/logic問題なし。Reviewerはread-only制約で一時領域を作れずテストを実行できなかった。制約は回避せず、動的テストはRootの通常環境で実施してpass。静的レビューと動的検証は別の証拠として扱う。

## 警告・未検証・次段階

Codexの2 warningsは未認識のユーザー設定と、`-c`によるembedded mode切替通知だった。ユーザー設定は変更していない。当初未調査だった初回exit 1とbackground shellのjob-control警告については、下記追加調査を参照。無警告の実行とは主張しない。

広範な反復安定性、Herdr本体停止、timeout・権限待ちの強制再現、2 Worker並行、Claude実機は未検証。単独スモークと指定範囲の追加検証は通過したが、AIチーム全体の完了ではない。#5では#4の分離結果と使用commitを揃え、残る警告の影響を確認してから並行実機検証へ進む。

原始ログ、実行状態、機密情報・認証情報はこのページへ掲載していない。PR mergeとIssue closeは別工程。

## 警告の追加調査（2026-10-11）

orchestrateでread-onlyのCodex standard Workerを1体起動して原因分析を委譲し、Rootが追加プローブで検証した。Workerは設定・認証情報を変更せず、Rootもsandboxや認証の制約を回避していない。成果確認後に調査Paneを閉じ、Rootのみのlayoutを確認した。

### 初回複合コマンドのexit 1

初回の当該Workerセッションから対象コマンドだけを確認すると、画面で省略されていた末尾にはREADMEを対象とする`rg`検索があった。RTK 0.51.0の`rtk git status`、`rtk git diff --stat`、`rtk git diff --name-only`は、現在のcleanなworktreeで個別・連結ともexit 0だった。

当時のREADMEをGit objectから取得してstdinで渡すと、元の検索式は誤エスケープとMarkdownの閉じバッククォートを考慮しない形のため不一致・stderrなし・exit 1。`rg -n -C 2 'tests/test-runner[.]sh.*Herdr を模擬した決定論的なテスト'`では同じ内容に一致しexit 0となった。検索の不一致だけで複合コマンドの失敗表示を再現でき、RTK自身の障害として扱う根拠は得られなかった。元の実行には各段階のexit記録がないため、過去の各コマンドのexitを個別に実測できたとは主張しない。

次回は各段階のexitを分けて取得し、`rg`のexit 1（不一致）と実行エラーを区別する。通常の状態照合にはraw Gitを使ってよい。今回、検索だけの不一致に対してプロジェクトコードやRTK設定は変更していない。

### Bashのjob-control警告

`bash --noprofile --norc -ic ':'`を非TTYで起動すると、端末プロセスグループ設定不可・job control無効の同種警告が再現し、exitは0だった。非対話`-c`では警告なし・exit 0。`pty.fork()`による制御PTY付きの同じ対話Bashでも警告なし・exit 0を確認した。初期化ファイルを読まずに再現できたので、原因条件は端末を持たない対話Bashであり、Git・モデルの失敗ではない。

初回に警告を出したプロセスそのものは未同定。非TTYの通常コマンドには非対話シェルを使い、対話操作は実Pane/PTYで行う。警告を黙らせるための設定変更はしていない。2 Worker並行時の影響は#5で確認する必要があり、この比較だけで並行実行の安全性を保証しない。
