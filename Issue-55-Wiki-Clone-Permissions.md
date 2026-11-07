# Issue #55: Wiki の clone の許可ルールと反映の観測

## 結論・現在の値

- `.claude/settings.json` の `permissions` に、Wiki の clone（`~/ghq/github.com/takaturn/ai-agent-workflow-lite.wiki/**`）の `Read` と `Edit` の allow と、その `.git/**` の `Edit` の deny を置いている（2026-11-07 確認、本体 commit `cf2a0c3`）。
- 変更後に新しく起動したセッションでは、手動のモードで clone の中の Read・Write・Read が確認なしで実行された（2026-11-07、Claude Code 2.1.319）。
- deny は、追加した時点で実行中だったセッションにもすぐ効いた。`.git/` の下への Write は「File is in a directory that is denied by your permission settings.」で拒否された（2026-11-07、Claude Code 2.1.319）。
- allow は、追加した時点で実行中だったセッションでは効いていなかったとみられる。そのセッションでは、手動のモードで clone の Read に確認が出た（2026-11-07、Claude Code 2.1.319。推測を含む。下の「限界」を参照）。
- worktree（`.herdr/worktrees/<branch>/`）で新しいセッションを起動したとき、信頼のダイアログは出ず、プロジェクトの allow ルールがそのまま使われた。`~/.claude.json` で信頼済みになっていたのは本体の checkout だけだった（2026-11-07、Claude Code 2.1.319）。

## 条件

- Claude Code 2.1.319、Linux。セッションは手動のモード（auto ではない）。auto モードでは、確認が出ないことがルールによるものか分類器によるものかを区別できない。
- 公式ドキュメント（https://code.claude.com/docs/en/permissions 、2026-11-07 取得）の記述:
  - `~/path` はホームディレクトリ起点のパス。
  - Write・NotebookEdit は `Edit(path)` のルールで判定される。
  - ルールは deny → ask → allow の順に評価され、allow で deny の例外は作れない。
  - 作業ディレクトリの外も allow ルールで確認なしになり、`additionalDirectories` は要らない。
  - プロジェクトの `permissions.allow` は、親フォルダだけを信頼している場合、信頼のダイアログを承認するまで使われない。

## 根拠

- allow と deny の追加: [PR #57](https://github.com/takaturn/ai-agent-workflow-lite/pull/57)（merge commit `cf2a0c3`）。
- 新しいセッションでの確認は、ユーザーが手動のモードで行い、画面で確かめた。
- deny の確認は、追加した時点で実行中だったセッションで Root が行った。

## 限界

- 実行中のセッションで出た確認が、何に対するものだったかは確かめていない。同じ形の確認は、新しいセッションでは Root 終了ゲートの `work.json`（clone の外）への Write で出た。このため、「実行中のセッションには allow の追加が反映されない」は推測にとどまる。
- worktree で信頼のダイアログが出なかった理由（本体の checkout の信頼が引き継がれるのか、ほかの理由か）は確かめていない。
- Edit は、新しいファイルの作成でだけ確かめた。既存ページの書き換えは試していない。
- `.git` が gitdir を指すファイルの形の clone では、`.git/**` の deny は効かない（再レビューの指摘。この clone の `.git` はディレクトリ）。

## 経緯

- #50 の作業で、Wiki の clone の読み書きのたびに確認が出た。#55 で許可ルールを加えた。
- 初回のレビューで、Edit の許可に clone の `.git/**` が含まれる点が指摘され、deny を加えた。
