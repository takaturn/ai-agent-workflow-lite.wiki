# Issue #68: 作業が増えて plan が変わらないときの終了ゲートの検出

## 結論・現在の値

- Root 終了ゲートの Stop は、前回の Stop から work.json の作業の id が増え、plan（正規化した JSON の SHA-256）が同じなら、一度だけ block して次の作業の先頭に `{"action": "replan", "work_ids": [...]}` を置く（2026-11-08、[PR #78](https://github.com/takaturn/ai-agent-workflow-lite/pull/78)、merge `301d451`）。
- 前回の状態は session のディレクトリの `plan-snapshot.json` に、作業の項目の検査が通ったあと、検出の前に保存する。`continuation.json` の形式は変えていない。
- 実機の Stop hook（Claude Code、main `301d451`）で確認した（2026-11-08）: 1回目の Stop で保存され、plan を変えずに作業を1つ足した次の Stop で `replan` の block が出た。plan に成果物を足して書き直した次の Stop では `replan` が出ず、ふつうの継続になった。
- テスト: `tests/test-root-exit-dispatch.py` の1つのテストに16の事例を subTest で入れた。検出の呼び出し・保存・plan の比較・停止の除外を外した各版で FAIL することを確かめた。

## 条件

- 検出しない: 初回の Stop、作業が減っただけ、plan が変わった、`plan` が `null` またはキーがない（version 1 の空の宣言）。
- 停止（work.json の `stop`、起動ゲートの `explicit_stop`）、期限、回数の上限、前回の停止は、既存の `inspect()`・`hook_decision()` の判定が優先する。
- `plan-snapshot.json` が読めない・形が違うときは、前回なしとして上書きする。

## 根拠

- 検出は `root-exit-dispatch.py` の `replan()` で、`inspect()` と `hook_decision()` の間に置いた（`301d451`）。
- PR のレビュー（自動レビュー、P2）で、`plan` キーのない version 1 の空の宣言で例外になり `root_exit_check_error` で止まることが見つかり、`decl.get("plan")` に直して回帰テストを足した（`a2e3719`）。

## 限界

- Stop は応答の終わりにしか動かないので、作業を始める前には止められない。
- plan の理由の文を少し変えるだけで通れる。判断の中身は確かめない。
- work.json に足さずに進めた作業、既存の id の中身の差し替えは検出しない。id の付け替えや読み戻しの項目だけの追加でも一度 block する。
- 実機の確認は1つの session で1回だけで、Codex では確かめていない。

## 経緯

- #63 の session で、途中で増えた作業について成果物の挙げ直しと並列の判断をしなかったことから、規則の文ではなくゲートで拾うことにした（[[Issue-63-Work-Plan-v2]]）。
- 最初の CI の実行で、Gitleaks の取得が HTTP 502 で1回失敗した。再実行で通った。
