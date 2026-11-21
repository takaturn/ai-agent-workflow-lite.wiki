# Issue #95: 評価の試行を eval-run.py から起動する

## 結論・現在の値（2026-11-21）

- 振る舞い評価の試行は `.agents/scripts/eval-run.py` から起動する形にした（PR #100、draft、head `7a156dd`）。再現ケースでは、変更前の版が再現するまで、ほかの版を起動しない。
- 被験は常に `claude -p --restricted --safe-mode` で起動する。Issue の案にあった `context`（`arm-repo` と `files-only`）の選択は、ユーザーの判断でなくした。
- Claude Code 2.1.330 では、`--restricted` を付けた `-p` で、次のものが読み込まれなかった（2026-11-21、Haiku で2回）。
  - 版の CLAUDE.md、`~/.claude/CLAUDE.md`、上の階層の CLAUDE.md
  - hook と auto memory
- 独立レビューと Routing 6 の評価は、まだ行っていない（承認待ち）。

## 条件

- 確かめたときのオプションは `--restricted --strict-mcp-config --permission-mode dontAsk --no-session-persistence --output-format stream-json --verbose --tools Read Glob Grep` で、`files-only` のほうには `--safe-mode` も付けた。
- 版は `git archive` で書き出し、名前のない一時ディレクトリに置いた。

## 根拠

- 印の文字列を、版の CLAUDE.md と上の階層の CLAUDE.md に入れた。被験は2回とも、その文字列は「ない」と答えた。
- 最初のターンの入力は、`--safe-mode` のない回が約6.5k token、ある回もほぼ同じだった（差は約90 token）。
- 作業ディレクトリの外の `Read` は2回とも拒否された。hook で作るはずの印のファイルは、できなかった。
- 結果の詳細は Issue #95 のコメントにある。
- `tests/test-eval-run.py` で、#77 の評価を並べ直して確かめた。変更前の版が再現しないと、被験の起動は4回で止まった（#77 の実際は10回）。
- 要の判定を壊した版36個のうち、32個をテストが検出した。残りの4個は、ほかの検査が同じ入力を止める、同じ動きの版だった。

## 限界

- 読み込みの有無の根拠は、被験の自己申告と token の量である。CLI の内部の記録は見ていない。
- 確かめたのは Claude Code 2.1.330 での2回だけである。
- 状態ファイルの `unit` の文言は、互換のため変えなかった。

## 経緯

- #77 の評価で、Root が変更前の版を先に確かめず、Explore で4つの版を混ぜて回した。これを受けて Issue を作った。
- Issue の試作は scratchpad にあったが、着手時には残っていなかった。実装は Issue の仕様から作り直した。
