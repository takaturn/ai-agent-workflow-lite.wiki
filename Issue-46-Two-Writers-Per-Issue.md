# Issue #46: 1つのIssueで2つのWriterを並べる branch の命名

## 結論・現在の値（2026-11-07 確認）

- `check-worker-worktree.sh` が受け付ける branch は、引数から組み立てた `feature/issue<N>`（従来の形）と `feature/issue<N>-<worker>`（新しい形）の2つで、完全一致で判定する。ディレクトリは `issue-<N>-<worker>` のまま。
- `run-pair.sh` は、Worker ID・branch・worktree の実体パスのどれか1つでも同じなら `duplicate assignment` で拒否する。Issue は同じでも通る。
- 従来の形の branch 名には Worker ID が含まれないため、検査はその branch を以前どの Worker が使っていたかを確かめられない。
- branch 名を決めて作っているのはユーザーである（2026-11-07 にユーザーが確認）。

## 条件

- Writer は最大2つ、1つの worktree に1つという規則は変わっていない。
- `feature/` 以外の branch（#43 の `trial/` など）は受け付けない。

## 根拠

- 実装とテストは commit `35e513f42df527fbe10c749ca1f23af776e5a777`（PR #60）。`tests/test-worktree.sh` と `tests/test-pair.sh` が通り、CI も通った。
- branch 名から Issue と Worker ID を読み取る方式は、Worker ID に数字と `-` を使えるため `feature/issue4-3-x` と `feature/issue43-x` を区別できない。このため却下した。

## 限界

- 同じ Issue で、実際の AI Writer を2つ並べて動かす試験はしていない。`test-pair.sh` は検査スクリプトをスタブに差し替えている。
- 同じ Issue の2つの Writer が同じファイルを編集すると、統合のときに衝突しうる。

## 経緯

- Reviewer の指摘を受けて、README と orchestrate に「従来の形は最初の Writer だけが使う」「既存の branch を別の Worker ID に再利用しない」という Root 向けの規則を書いた。ユーザーから「branch 名は毎回ユーザーが作成している」と訂正があり、その規則を削った。代わりに、上の検査の限界を事実として書くことにした。
