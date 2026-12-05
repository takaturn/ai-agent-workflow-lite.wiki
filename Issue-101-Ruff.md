# Issue #101: ruff の規則を明示し、最新の版を CI で検査する

## 結論・現在の値（2026-12-05）

- `ruff.toml` を置き、`select` に ruff 0.17.6 の既定の規則を規則コードで並べた。`EXE001` と `C408` は外した（PR #110、2026-12-05 に merge、merge commit `2528411`）。
- 対応する最も古い Python は 3.9 にした。macOS の system Python（Xcode Command Line Tools）に合わせた。
- 指摘はリポジトリ全体で0件になった。もとは216件で、main から入った新しいコードの17件も含めて直した。
- `pre-push-gitleaks.py` は `per-file-ignores` で除外し、変えていない。導入済みの hook の写しは一致したままである。
- GitHub の ubuntu-latest の runner には `uv` がなかった。`pipx install uv` で uv 0.13.13 が入った。取得の工程は4秒、検査の工程は1秒だった（2026-12-05、run 1回）。
- `eval-run.py` の予約の終わらせ損ねを直した。launch-gate が予約を終えられないときは、試行の記録を残す。次のコマンドがやり直し、終わるまで `trial` は起動しない。

## 条件

- ruff の版は固定しない（ユーザーの判断）。選んだ規則の判定が新しい版で変わると、コードと関係なく CI が落ちうる。
- `.claude/settings.json` で許可したのは、`uvx ruff@latest check` と `uvx ruff@latest check .` だけである。引数を付けた形は確認が出る。

## 根拠

- `ruff check --isolated --show-settings` の `linter.rules.enabled` から規則コードを取り、`EXE001` と `C408` を除いた（ruff 0.17.6）。既定に入っている E 系は4つだけだった。
- Python 3.9.25 で、全ファイルの `py_compile` と6つのテストが成功した。CI では 3.9 を動かしていない。
- `launch-gate finish` は、同じ予約を2回終えようとすると失敗を返す（`launch-gate.py` の finish の分岐、`9de5fa4`）。そのため eval-run.py は、finish が失敗したら予約の一覧を見て、終わっていれば完了として扱う。

## 限界

- 予約を終える途中で殺される場合と、`reserve` の時間切れや異常終了は、時機に依存するため、テストで再現していない。
- `RUF100` の自動修正を `--select RUF100` だけで動かすと、ほかの規則の `noqa` も「使われていない」と判定されて消える。設定全体を有効にした `--fix` では、選んでいない `E402` の `noqa` だけが消えた。

## 経緯

- Reviewer に codex の `gpt-6.1-sol` を使おうとしたが、ChatGPT のアカウントでは使えないと返され、レビューは行われなかった（2026-12-05）。#43・#63・#82 では同じモデルで起動できていた。Claude Opus 5.5 に切り替え、ユーザーの承認を得て2回レビューした。
- 1回目のレビューで、テストの実行中にできた mise の symlink（`tests/mise/`、ホームのパスを含む）を commit していたことが分かった。push の前に commit をまとめ、履歴から除いた。原因は、`XDG_STATE_HOME` を worktree の中に向けたテストが `python3` を名前で呼び、mise の shim が状態を書いたことだった。テストを `sys.executable` に直した。これは開いている Issue #109 の仕様のうち2にあたる。`XDG_STATE_HOME` はリポジトリの中のままで、仕様1と3は残っている。
- 新しく入った lesson gate の hook は、コマンドの文字列に `eval-run.py` や `run-agent.sh` が含まれると、読み取りの `grep` や `sed` でも起動とみなして止めた。
- Issue #101 本文のチェックリストは、`github-pr-creation` の手順にある PR 作成前と確認ごとの更新を行わず、merge のあとにユーザーの指摘で更新した。最終報告では、更新しなかった理由を承認の範囲と書いたが、実際には手順を実行していなかった。
