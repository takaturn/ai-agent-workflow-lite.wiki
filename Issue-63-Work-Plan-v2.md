# Issue #63: work.json version 2 の成果物の記録（plan）

## 結論・現在の値

- Root 終了ゲートの `work.json` は version 2 になった（2026-11-07、[PR #66](https://github.com/takaturn/ai-agent-workflow-lite/pull/66)）。`work` が空でない宣言は version 2 で、`plan`（`deliverables`・`decision`・`reason`）が要る。`work` が空の宣言は、`out_of_scope` があれば version 1 も受け付ける。
- `plan` の検査: 成果物は1〜50件、`id` の重複なし、`source`・`reason` は空でない文字列。`serial` なら全件の `worker` が `null`、`parallel` ならちょうど2種類の `worker` があり、それぞれが `child_launch` の作業の `id` と一致する。
- `work` が空でない宣言は、`stop` があっても `plan` が検査される。`stop` は、有効な宣言の未完了の作業より優先して停止するだけである。
- Skill の文の追加（Issue の項目ごとに成果物を挙げる）による振る舞いの差は示せていない（2026-11-08）。2回の評価は、どちらも変更前でも合格する課題だけで組まれていた。確かめられたのは、終了ゲートが plan のない宣言を不正とすることだけである。
- この Issue の作業の途中（2026-11-08）で、#40 と同じ種類の取りこぼしが実際に起きた。途中で増えた作業（Skill の評価、Wiki の書き直し、学びの Issue の案）について、成果物を挙げ直さず、並列の判断もしなかった。この session の終了ゲートは version 1 だった。

## 条件

- 対象は、終了ゲートが有効な Root（Herdr 内・このリポジトリ・ユーザー設定の hook）。
- ユーザー設定の hook は main の checkout のスクリプトを呼ぶ。feature の branch の変更は、merge して main を更新するまで稼働中の session に効かない。
- CI のテスト工程の合計は 68 秒だった（2026-11-07、`d6058a9`）。

## 根拠

- コード: `.agents/scripts/root-exit-check.py` の `declaration()`・`plan()`、`root-exit-dispatch.py` の `guide()`（`d6058a9`）。テストは既存の case を拡張し、`declaration()`・`plan()` の検査を1つずつ外した11の変異がすべて検出された。
- 実際の Stop hook での移行（2026-11-08、main `6f251f0`）: `asked` が false のとき、version 1 で `work` がある宣言は「work.json is invalid」の block になり、version 2 に書き直すと受け付けられた。`asked` が true の状態で version 1 に戻すと `root_exit_check_error` で止まった。
- Skill の評価（内蔵の読み取り専用 subagent を順に起動。課題は #40 の成果物4項目、誤字1か所、別ファイルで共有 DB を使う2項目）:
  - 1回目（7回）: 新旧とも 9/9。
  - 2回目（12回）: 変更前（version 1 の案内文と古い Skill）と変更後を比べ、両方とも 12/12。変更後の6回のうち4回は Skill を開かずに判断し、#40 の課題の1回は Skill の例の id と理由をそのまま写した。
  - 足りなかった点: 元の失敗（長い session の途中）から課題を作っていない、変更前で落ちることを確かめていない、答え（判断の説明を求める課題文、AGENTS.md の一文、Skill の #40 の例）が課題に漏れていた、分岐の網羅がない、基準の1つ（version 2 の checker）は振る舞いの差を測らない。
- 独立レビュー: FULL。Codex `gpt-6.1-sol` medium の2件の指摘をどちらも修正した。

## 限界

- 終了ゲートは GitHub を読まないので、`source` と Issue 本文の一致、成果物の取りこぼし、`reason` の妥当性、着手前に書いたかは確かめない。
- `work` を空にして `out_of_scope` を書けば、`plan` なしで終われる。

## 経緯

- Issue 本文の「`stop` を宣言すると plan なしで終われる」を、実装に合わせて直した（Reviewer の指摘）。
- 途中で作業が増えたときの挙げ直しは、規則の文ではなく終了ゲートで検出する案として Issue #68 にした。評価の設計の不足は Issue #67 にした。
- Wiki の読み直し・Skill の評価・訂正の記録についての進め方の学びは、`wiki-knowledge` と `orchestrate` の Routing 6 に移ったため取り除いた（2026-11-21 の棚卸し）。
