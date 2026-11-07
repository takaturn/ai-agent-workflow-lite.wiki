# Issue #63: work.json version 2 の成果物の記録（plan）

## 結論・現在の値

- Root 終了ゲートの `work.json` は version 2 になった（2026-11-07、[PR #66](https://github.com/takaturn/ai-agent-workflow-lite/pull/66)）。`work` が空でない宣言は version 2 で、`plan`（`deliverables`・`decision`・`reason`）が要る。`work` が空の宣言は、`out_of_scope` があれば version 1 も受け付ける。
- `plan` の検査: 成果物は1〜50件、`id` の重複なし、`source`・`reason` は空でない文字列。`serial` なら全件の `worker` が `null`、`parallel` ならちょうど2種類の `worker` があり、それぞれが `child_launch` の作業の `id` と一致する。
- `work` が空でない宣言は、`stop` があっても `plan` が検査される。`stop` は、有効な宣言の未完了の作業より優先して停止するだけである。
- 成果物を Issue 本文の項目ごとに数えることと、並列にしてよい条件は、orchestrate の Skill の Routing 1 に書いた。例として、#40 の成果物4項目の plan を載せた。
- CI のテスト工程の合計は 68 秒だった（2026-11-07、`d6058a9`。見直しのきっかけは 70 秒）。
- Skill の文の追加による振る舞いの差は、2026-11-08 までの評価では示せていない。2回の評価はどちらも、変更前でも合格する課題だけで組まれていた（下の「評価の設計で足りなかった点」）。変更の効果として確かめられたのは、終了ゲートが plan のない宣言を不正とすることだけである。
- この Issue の作業の途中（2026-11-08）で、#40 と同じ種類の取りこぼしが実際に起きた。着手時には成果物を2つ挙げて逐次と判断したが、途中で増えた作業（Skill の評価、Wiki の書き直し、学びの Issue の案）では、成果物を挙げ直さず、並列の判断もしなかった。評価の subagent を待つ間も、ほかの作業を進めなかった。ユーザーに指摘されて分かった。この session の終了ゲートは変更前（version 1）で、plan の欄がなかった。
- 評価の設計で足りなかった点（2026-11-08、ユーザーの指摘を受けて整理）:
  - 元の失敗（長いセッションの途中で、Issue を成果物1つと読んだ）の条件から課題を作っていなかった。課題はすべて作業の最初から始めるものだった。
  - 比較の前に、変更前の組み合わせで課題が落ちることを確かめていなかった。
  - 答えが課題に漏れていた: 1回目は課題文が判断の説明を求め、2回目は AGENTS.md の「成果物を挙げ、逐次なら理由を書く」の一文を課題文に入れていた。Skill の #40 の例は #40 の課題の答えそのものだった。
  - 規則の分岐を網羅していなかった: 正解が並列になる課題が #40 の例と同じもの以外になく、境目の組（ファイルは別で生成物を共有する等）もなかった。
  - 終了ゲートが block し、Root がその案内を受けて直す流れを評価していなかった。
  - 基準の1つ（version 2 の checker を通るか）は、変更前の形式では通らないもので、振る舞いの差を測っていなかった。
  - 実行は各組み合わせ1〜2回で、モデルは Root と同じ系統の1つだけだった。

## 条件

- 対象は、終了ゲートが有効な Root（Herdr 内・このリポジトリ・ユーザー設定の hook）。
- ユーザー設定の hook は main の checkout のスクリプトを呼ぶ。このため、feature の branch の変更は、merge して main を更新するまで稼働中の session に効かない。

## 根拠

- コード: `.agents/scripts/root-exit-check.py` の `declaration()`・`plan()`、`root-exit-dispatch.py` の `guide()`（`d6058a9`）。
- テスト: `tests/test-root-exit-check.py` 16件・`tests/test-root-exit-dispatch.py` 11件が成功。件数は変わらず、既存の case を拡張した。
- 変異テスト: `declaration()`・`plan()` の検査を1つずつ外した11の変異が、すべて検出された。
- 実際の Stop hook での移行の確認（2026-11-08、main を `6f251f0` に更新したあと、この Issue の作業の session で）: `asked` が false のとき、version 1 で `work` がある宣言は「work.json is invalid」の block になった。version 2 に書き直すと、残った作業の一覧の block に変わった（宣言が受け付けられた）。そのあと `asked` が true の状態で version 1 に戻すと、`root_exit_check_error` で継続が止まった。
- 移行の確認（merge 前）: worktree の dispatcher に Stop イベントを手で渡した。`asked` が false の session では、version 1 で `work` がある宣言が「work.json is invalid」の block になり、version 2 に直すと完了で終わった。`asked` が true の session では `root_exit_check_error` で止まった。
- 独立レビュー: FULL（`MANDATED_REVIEW`）。Codex `gpt-6.1-sol` medium が2件を指摘し、どちらも修正した。採点は [[Issue #10: review-depth-router 採点一致の記録|Issue-10-Review-Depth-Agreement]] にある。
- Skill の評価（skill-creator の手順、内蔵の読み取り専用 subagent を順に起動）:
  - 課題は #40 の成果物4項目、誤字1か所、別のファイルで共有の DB を使う2項目の3つ。
  - 1回目（7回の起動）: 新旧の Skill に、どちらも version 2 の案内文を渡した。新旧とも 9/9。差は #40 の課題の判断だけで、新しい Skill 側は例と同じ並列、古い Skill 側は逐次だった。
  - 2回目（12回の起動）: 変更前（version 1 の案内文と古い Skill）と変更後（version 2 の案内文と新しい Skill）を、各2回比べた。「Issue の項目ごとに挙げる」と「判断と理由を書く」は、どちらも 12/12 回で合格した。変更後の6回のうち4回は Skill を開かずに判断した。変更後の #40 の課題の1回は、Skill の例の id と理由をそのまま写した。

## 限界

- 終了ゲートは GitHub を読まないので、`source` が Issue 本文と合っているか、成果物の取りこぼしがないか、`reason` が妥当かは確かめない。着手前に書いたかも確かめない。
- `work` を空にして `out_of_scope` を書けば、`plan` なしで終われる。
- 工程ごとの時間は CI のログに出ないので、15 秒を超えた工程がないかは確かめていない。
- Skill の文の効果は、上の評価の設計の不足のため、まだ測れていない。

## 経緯

- Issue 本文の「限界」にあった「`stop` を宣言すると plan なしで終われる」を、実装に合わせて「`work` が空でない宣言は `stop` があっても plan を検査する」に直した（Reviewer の指摘）。
- version 1 の拒否テストの入力に `plan` キーが残っていて、別の条件で失敗していた。正しい version 1 の入力のケースと、dispatch の移行の2経路のテストを足した（Reviewer の指摘）。
- Root は着手時に Home と2ページの結論を読んだが、Reviewer のモデルを選ぶ前に Home を読み直していなかった。ユーザーに問われてから、モデル試験・委譲手段・採点記録のページを読んだ。結果として計画は変わらなかった。
- 保護対象の Skill を変えたのに、Root は skill-creator による評価をしないまま完了と報告した。ユーザーに問われてから評価した。
- Root は評価の結果を「差がない」とまとめたが、ユーザーから、テストを考える観点が足りないと指摘された。結論を「Skill の文の効果は示せていない」に直し、足りなかった点を結論の節に加えた。
- 作業の途中で増えた作業について並列の判断をしていなかったことを、ユーザーに指摘された。結論の節に、実際に起きた取りこぼしとして加えた。
- 新しい Issue #67（Skill の振る舞いを変える変更の評価）を、Reviewer の検証を通して作った。途中で作業が増えたときの挙げ直しは、規則の文ではなく終了ゲートで検出する案として、Reviewer の検証を通して Issue #68 にした。
- ユーザーの指摘（訂正）を、Root はメモリにだけ残し、wiki-knowledge の手順で Wiki に記録していなかった。ユーザーに指摘されてから、このページを書き直した。
