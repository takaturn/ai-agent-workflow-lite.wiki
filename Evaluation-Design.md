# レビュー・評価・監査の設計判断

## 結論・記録時点の判断

- 静的レビュー、Shell の検証、モデルへの状況判断の試験、実 CLI での観測は、それぞれ確かめられる対象が違う。
- 規則を変える Skill・AGENTS.md の変更では、振る舞いの評価を必要作業にすると決めた（#67、`orchestrate` の Routing 6）。評価の設計の規則の文は Routing 6 と `behavior-evaluation-design` Skill（PR #90）にある。
- 評価で観測したこと:
  - 変更前の版で合格するケースだけでは、Skill の文の効果を測れなかった（#63・#67）。
  - 評価者が後で分かった規模や実測をケースに書き足すと、被験は Skill の例文と照らすだけになり、結果が逆になった（#72）。比較の土台の版に後の実測がすでに入っていて、差が出なかった（#76）。
  - 土台の版の選び方の文の主語が狭いと、後の実測を含む版を土台に選ぶ被験がいた（#80）。
  - 実際の失敗の記録を読まずに作った第1・2版の場面は、失敗の型が実際と違った。記録から作った第3版でも、短い文脈では再現しなかった（#88）。
- #17 では、履歴で観測した HEAD がある区間だけ規則の revision を固定し、commit 時刻や取り込み順だけからの推定は unknown とした。

## 条件

- 被験は主に Explore（opus）の新規の起動で、長い会話の途中の判断は再現していない。
- #10 は、rubric の版・対象の差分・採点の順が揃わない採点を集計から外している。

## 根拠

- 各 Issue の評価の表は [[振る舞い評価で分かったこと|Behavior-Evaluation-Findings]] にまとめた。
- #88: 評価の被験が `find` で探すと、RTK が `.agents/` の中を省き、Skill が「ない」と申告された。

## 限界

- 短い計画回答の合格は、実行や長い会話での遵守を証明しない。
- #77 と #88 は、変更前でも失敗が再現せず判定できなかった。#77 はユーザーが採用を、#88 は見送りを選んだ。

関連: [[レビューの採点と指摘対応の検証|Review-Validation]]、[[Wiki検索と履歴監査の検証|Search-and-Audit-Findings]]。

## 出典

[[Issue-10-Review-Depth-Agreement]]、[[Issue-17-History-Audit]]、[[Issue-63-Work-Plan-v2]]、[[Issue-64-Issue-Draft-Verification]]、[[Issue-67-Behavior-Evaluation]]、[[Issue-76-Case-Source-Material]]、[[Issue-80-Comparison-Base-and-Adoption]]、[[Issue-82-Lesson-Destination]]、[[Issue-88-Later-Work-Check]]
