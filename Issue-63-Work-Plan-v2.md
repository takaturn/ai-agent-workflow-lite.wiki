# Issue #63: work.json version 2 の成果物の記録（plan）

## 結論・現在の値

- Root 終了ゲートの `work.json` は version 2 になった（2026-11-07、[PR #66](https://github.com/takaturn/ai-agent-workflow-lite/pull/66)）。`work` が空でない宣言は version 2 で、`plan`（`deliverables`・`decision`・`reason`）が要る。`work` が空の宣言は、`out_of_scope` があれば version 1 も受け付ける。
- `plan` の検査: 成果物は1〜50件、`id` の重複なし、`source`・`reason` は空でない文字列。`serial` なら全件の `worker` が `null`、`parallel` ならちょうど2種類の `worker` があり、それぞれが `child_launch` の作業の `id` と一致する。
- `work` が空でない宣言は、`stop` があっても `plan` が検査される。`stop` は、有効な宣言の未完了の作業より優先して停止するだけである。
- 成果物を Issue 本文の項目ごとに数えることと、並列にしてよい条件は、orchestrate の Skill の Routing 1 に書いた。例として、#40 の成果物4項目の plan を載せた。
- CI のテスト工程の合計は 68 秒だった（2026-11-07、`d6058a9`。見直しのきっかけは 70 秒）。

## 条件

- 対象は、終了ゲートが有効な Root（Herdr 内・このリポジトリ・ユーザー設定の hook）。
- ユーザー設定の hook は main の checkout のスクリプトを呼ぶ。このため、feature の branch の変更は、merge して main を更新するまで稼働中の session に効かない。

## 根拠

- コード: `.agents/scripts/root-exit-check.py` の `declaration()`・`plan()`、`root-exit-dispatch.py` の `guide()`（`d6058a9`）。
- テスト: `tests/test-root-exit-check.py` 16件・`tests/test-root-exit-dispatch.py` 11件が成功。件数は変わらず、既存の case を拡張した。
- 変異テスト: `declaration()`・`plan()` の検査を1つずつ外した11の変異が、すべて検出された。
- 移行の確認: worktree の dispatcher に Stop イベントを手で渡した。`asked` が false の session では、version 1 で `work` がある宣言が「work.json is invalid」の block になり、version 2 に直すと完了で終わった。`asked` が true の session では `root_exit_check_error` で止まった。
- 独立レビュー: FULL（`MANDATED_REVIEW`）。Codex `gpt-6.1-sol` medium が2件を指摘し、どちらも修正した。採点は [[Issue #10: review-depth-router 採点一致の記録|Issue-10-Review-Depth-Agreement]] にある。

## 限界

- 終了ゲートは GitHub を読まないので、`source` が Issue 本文と合っているか、成果物の取りこぼしがないか、`reason` が妥当かは確かめない。着手前に書いたかも確かめない。
- `work` を空にして `out_of_scope` を書けば、`plan` なしで終われる。
- 実際に導入された Stop hook での移行の確認は、merge の後になる。上の移行の確認は手動の入力によるものである。
- 工程ごとの時間は CI のログに出ないので、15 秒を超えた工程がないかは確かめていない。

## 経緯

- Issue 本文の「限界」にあった「`stop` を宣言すると plan なしで終われる」を、実装に合わせて「`work` が空でない宣言は `stop` があっても plan を検査する」に直した（Reviewer の指摘）。
- version 1 の拒否テストの入力に `plan` キーが残っていて、別の条件で失敗していた。正しい version 1 の入力のケースと、dispatch の移行の2経路のテストを足した（Reviewer の指摘）。
- Root は着手時に Home と2ページの結論を読んだが、Reviewer のモデルを選ぶ前に Home を読み直していなかった。ユーザーに問われてから、モデル試験・委譲手段・採点記録のページを読んだ。結果として計画は変わらなかった。
