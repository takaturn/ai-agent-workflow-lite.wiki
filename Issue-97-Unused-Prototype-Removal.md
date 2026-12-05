# Issue #97: 使われていない publisher のプロトタイプと完了済みの移行手順の削除

## 結論・現在の値

- publisher のプロトタイプ（スクリプト3本・文書1本・テスト2本）と `policy-update-workflow.md` を削除した。README の「隔離publisherの実装」と「既存cloneの移行（Issue #85）」の節も除いた（PR #108、2026-12-05）。
- CI の `guards` ジョブから bubblewrap の導入・publisher の2工程・実 Gitleaks の取得を除いた。残る7工程は PR #108 の CI ですべて成功した（2026-12-05）。
- `tests/test-history-audit-fixtures.py` を CI の `herdr` ジョブに加え、PR #108 の CI で成功した（2026-12-05）。

## 条件

- Issue 本文の受入条件は `guards` に残る工程を6つと数えていた。実際は Issue #95 で加わった `test-eval-run` を含む7工程が残る。

## 根拠

- 削除後の追跡対象で、削除したファイルへの参照は `git grep` で 0 件だった（commit `130914a`）。
- PATH から gitleaks を除いても、`test-gitleaks-hook`・`test-publication-check`・`test-protected-changes`・`test-history-audit-fixtures` は終了コード 0 だった（2026-12-05、手元）。
- `review-depth-router` の判定は FOCUSED（FINAL、ゲートの該当なし）で、Reviewer は起動しなかった。

## 限界

- `tests/test-eval-run.py` は `XDG_STATE_HOME` をリポジトリの `tests/` に向けて子プロセスを動かす（257行目、commit `130914a`）。手元で mise が有効だと、mise がその下に `tests/mise/tracked-configs/` を作り、利用者の mise 設定の写しが置かれる。今回は一度 commit に入り、push 前に取り除いた。この不具合は Issue #97 では直していない。

## 経緯

- Issue #97 で起票し、PR #108 で対応した。
