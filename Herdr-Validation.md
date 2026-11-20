# Herdr実行と結果回収の検証

## 結論・記録時点の結果

| 対象 | 観測できたこと | 確認日・条件 |
|---|---|---|
| 単独Worker | 起動→監視→回収→Rootの差分・focused checks確認 | 2026-10-11、Herdr 0.9.3、Codex 0.162.1、Luna low |
| 2 Worker | 別worktree・別Paneで同時workingと成果を確認 | 2026-10-12、#5の限定演習 |
| 中断 | AへのEsc後もBがworkingを継続し完了 | #5。Aの背景プロセス全停止は未確認 |
| 状態と片付け | returnedとRoot受入、cleanupを区別。受入後に対象Pane閉鎖とlayoutを確認 | #5、`04a625a`の記録 |
| 最終応答ファイル | Claude Reviewer実runで8067バイトのresult.mdを回収。過去のClaude/Codex記録各1件からも抽出 | 2026-11-08、#71、`1e56634` |
| 割り当てたworktreeでの起動 | `--worktree`でrunnerが起動前に割り当てを確かめ、子のcwd・summary・予約に使う。違うworktree・汚れ・別repository・reviewでの指定は拒否 | 2026-11-20、#77、`47c872a`（shellのテスト） |

## 条件

#71の抽出は、120秒の窓・最初のcwd・タスク先頭行が一致する候補が1件で、CLI記録に完了と本文がある場合。最大32 KiB、モード0600。抽出不能ならresult_pathはnullになる。

## 根拠

#3は接続失敗・Pane不在・送信後切断を実CLIで確認した。切断後もWorkerが完了した例があり、通信失敗は未実行を意味しなかった。修正後の追加計測は起動3.719秒、runner全体11.347秒。

#5の順序16ケース・出力失敗・close後記録失敗の回復等は模擬runner/Herdrによる検証。全16順序の実AI再現ではない。#71は先頭行・cwd・sidechain除外の変異を検出した。

## 限界

単独・並列とも広範な反復安定性、一般的な時間・費用の改善は未判定。Escはターン中断で、全プロセス終了とは異なる。#71には子とCLI記録を結ぶ固有識別子がなく、同じ窓で同じタスクを再実行すると抽出できない場合がある。CLI記録形式の変更にも依存する。

関連: [[トラブルと原因|Troubleshooting]]、[[モデル選択と委譲費用の実測|Model-and-Cost-Findings]]。

## 出典

[[Issue-3-Herdr-Single-Worker-E2E]]、[[Issue-5-Two-Worker-Autonomous-Acceptance]]、[[Issue-71-Result-File]]、[[Issue-77-Assigned-Worktree-Check]]
