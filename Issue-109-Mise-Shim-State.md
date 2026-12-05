# Issue #109: テストの実行で mise 設定の写しがリポジトリに作られないようにする

## 結論・現在の値（2026-12-06）

- `tests/test-eval-run.py` の `test_design_and_input_refusals` で、状態の置き場がワークツリーの中なら拒否されることを確かめる部分を変えた（PR #119、2026-12-06 に merge、merge commit `ed3e8d2`）。
  - 一時ディレクトリの下の `wt` を `--worktree` に渡し、`XDG_STATE_HOME` を `wt/state` にした。リポジトリの中を `XDG_STATE_HOME` にする箇所はなくなった。
  - 終了コードに加え、標準エラーの `eval state must be outside the worktree` を確かめる。
  - `sys.executable` での起動は PR #110（Issue #101）で入っていた。
- mise の shim の `python3` で全件を実行しても、`tests/mise` はできなかった。

## 条件

- 拒否は `eval-run.py` の `Task.__init__` で、状態のディレクトリを作る前に起きる。そのため、git のリポジトリでない一時ディレクトリを `--worktree` に渡しても、拒否の検査まで進む（`1801a7b`）。
- 74 行目の `call()` も `python3` を名前で呼ぶが、`XDG_STATE_HOME` は一時ディレクトリなので、リポジトリの中には書かれない。変えていない。

## 根拠

- 状態の置き場の検査（`if inside(self.dir, self.worktree):`）を外した写しでは、このテストが失敗した。失敗したのは終了コードの assert で、文言の assert だけで見分けられるかは確かめていない。
- review-depth-router の判定は NORMAL / FINAL（5つの観点はすべて 0、7つのゲートはすべて no）。独立した Reviewer は起動せず、Root がレビューした。
- CI は PR #119 の head `a5c7d6a` ですべて成功した。

## 限界

- 文言の assert だけが、別の理由での拒否を見分けられるかは、変異で確かめていない。

## 経緯

- 設計は、ユーザーとの問答で5つの点（一時ディレクトリの置き場、文言の確認、コメント、対象範囲、確かめ方）を決めた。設計のレビューは、Reviewer ではなく scratchpad の試作で行うとユーザーが決めた。
- push の前のレビューは、ユーザーの指摘を受けて行った。それまでは、確かめたあとにすぐ commit と PR の承認を求めていた。
- 作業中に、`publication-check.py --help` がエラーになることを Issue #120 にした。
