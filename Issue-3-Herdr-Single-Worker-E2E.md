# Issue #3: Herdr単独Worker実機E2E

## 結論・現在の値（2026-10-11）

- 単独 Worker の起動→状態の監視→短い結果の回収→Root による差分と focused tests の確認を実機で達成した（PR #8）。CI のモックの成功だけを実機の成功とは扱っていない。
- runner が Herdr の `done` を誤って拒否していた。`idle` と `done` はどちらも入力可能な完了状態なので両方を受け付け、`working`・`blocked`・`unknown` は引き続き拒否する。
- prompt の送信後に通信経路を切っても、Worker は継続して正常に完了した。通信の失敗は「タスク未実行」を意味しない。

## 条件

- Herdr 0.9.3、Codex CLI 0.162.1、ChatGPT 認証、`gpt-6-luna` low。通常の workspace-write の sandbox。
- 時間は CLI の overhead を含む壁時計の時間で、モデルの推論だけの時間ではない。

## 根拠

| 条件 | 観測 |
| --- | --- |
| Herdr の外（HERDR_ENV=0）、Pane ID の欠落 | preflight で exit 2。追加 Pane なし |
| 存在しない Pane ID、閉じた旧 Pane ID | pane_not_found、exit 2 |
| socket 不在 | server_not_running、exit 2 |
| prompt 送信後の通信経路の切断 | EmptyResponse→exit 2、summary は failed。Root は生存、自動の再投入なし |

- 切断は、検証専用の Unix socket の転送経路を作り、Worker の working を確かめてからその経路だけを切った。稼働中の Herdr 本体は止めていない。Root は元の接続から結果を回収した。
- 実測: 修正前は起動 3.723秒・runner 全体 10.975秒（Worker は完了、runner が done を拒否して exit 2）、修正後は 3.719秒・11.347秒（returned、exit 0）。
- `done` の回帰テストは、修正前の runner で fail することを確かめてから修正した。
- 初回の複合コマンドの exit 1: 画面で省略されていた末尾の `rg` が、誤ったエスケープで不一致になって exit 1 を返していた。同じ内容で一致する式に直すと exit 0 で、RTK の障害とする根拠はなかった。
- Bash の job-control の警告: 端末のない対話 Bash（`bash --noprofile --norc -ic ':'` を非 TTY で起動）で同じ警告が出た。非対話の `-c` や、制御 PTY つきの対話 Bash では出なかった。

## 限界

- 狭いスモークと追加検証の記録で、広い反復の安定性、Herdr 本体の停止、timeout・権限待ちの強制再現は確かめていない。
- Worker の tokens は Herdr の応答になく、総 tokens・料金は unavailable。
- 初回に警告を出したプロセスそのものは特定していない。過去の各コマンドの exit は記録がなく、個別には測れていない。
- Codex の2つの warning（未認識のユーザー設定、`-c` による embedded mode の切り替えの通知）は残っている。

## 経緯

- 完了済みの Pane を残し、ユーザーから片付けの指摘を受けた。成果の受入後に、自分の作った子 Pane を確かめて閉じ、親の layout を読み戻す手順を加えた。
- 「次回は〜する」という手順の記述は、事実の記録ではないため取り除いた（2026-11-21 の棚卸し）。
