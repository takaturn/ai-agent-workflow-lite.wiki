# Issue #10: review-depth-router 採点一致の記録

## 結論・現在の値（2026-11-21）

- 集計に入れた18件で、最終のモード（FULL）は全件一致した。ただし全件がエージェントの規則の変更で `MANDATED_REVIEW` が yes になる標本で、NORMAL / FOCUSED になる変更の一致はまだ測っていない。
- Issue #10 の目標例（実変更20件、複数の評価者、モード一致率90%以上、既知の強制条件の見逃し0件）は検証していない。
- ゲートの食い違いは、ほぼすべて Reviewer が厳しい側だった。Root が見落としたゲートは SECRETS・SECURITY_GATE・AUTONOMOUS_EFFECT・EXECUTION・DESTRUCTIVE に集中した。

| rubric | 件数 | モード一致 | 独立レビュー要否の一致 | 必須レビューの見逃し | ゲート単位 | 次元単位 |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| v1.2 | 5 | 5/5 | 5/5 | 0件 | 27/35 | 13/25 |
| v1.3（表の前半8件） | 8 | 8/8 | 8/8 | 0件 | 39/56 | 26/40 |
| v1.3（後半5件: #47・#45・#55・#85・#93） | 5 | 5/5 | 5/5 | 0件 | 未集計 | 未集計 |

## 条件

- 記録の条件として、次を決めた（2026-11-02、ユーザーと合意）: 対象は Reviewer をもともと起動する Issue に限り、採点のためだけの起動はしない。Root の採点は Reviewer の起動前に固定し、Reviewer に見せない。rubric の版を明記し、版の違う結果は混ぜない。食い違いは条文の曖昧さと評価者の見落としを分ける。
- 点数の並びは impact / scope / uncertainty / verification / recovery。ゲートの欄は yes または unknown のものだけ。
- 依頼文にゲートの表がないとき、Reviewer は `MANDATED_REVIEW` を適用せずに深度を低めに付けた（#43、推測）。依頼文で採点を求めないと、Reviewer の点数は得られなかった（#52）。

## 根拠

| 日付 | 対象 | rubric | Root | Reviewer | 集計 | 食い違いの主因 |
| --- | --- | --- | --- | --- | --- | --- |
| 11-01 | PR #14 | v1.2 | 1/2/0/2/0 MANDATED | Sonnet 5.5: 1/2/1/2/0 MANDATED | 入れる | uncertainty: 規則文の扱いが曖昧（v1.3 で条文を追加） |
| 11-01 | PR #13 | v1.2 | 1/2/0/2/0 MANDATED | 1/1/1/2/0 MANDATED | 入れる | scope、uncertainty（規則文） |
| 11-01 | PR #8 | v1.2 | 1/1/1/0/0 MANDATED | 1/2/2/1/1 EXECUTION, AUTONOMOUS_EFFECT, MANDATED | 入れる | Root が EXECUTION・AUTONOMOUS_EFFECT を見落とした |
| 11-01 | PR #12 | v1.2 | 1/2/0/2/0 MANDATED | 2/2/2/2/1 EXECUTION, SECRETS, AUTONOMOUS_EFFECT, MANDATED | 入れる | Root が SECRETS（新しい永続ログ）ほかを見落とした |
| 11-01 | PR #26 | v1.2 | 2/2/1/1/1 EXECUTION, MANDATED | 2/2/2/1/2 EXECUTION, SECRETS, SECURITY_GATE, MANDATED（AUTONOMOUS_EFFECT=unknown） | 入れる | Root が SECRETS・SECURITY_GATE（既知の履歴を検査から外す）を見落とした |
| 11-01 | #17 | v1.3 | 未採点 | Codex gpt-6-sol: 1/0/1/2/0 SECRETS, EXECUTION, MANDATED | 外す | Root が起動前に採点を固定しなかった |
| 11-02 | #30 | v1.3 | 2/2/1/1/1 EXECUTION, SECURITY_GATE, MANDATED | Sonnet 5.5: 1/1/1/1/1 同じ + AUTONOMOUS_EFFECT | 入れる（次元は参考） | 採点後に範囲が広がった。Root が AUTONOMOUS_EFFECT（hook が全ツールを拒否する経路）を見落とした |
| 11-03 | PR #39（#36） | v1.3 | 2/2/1/1/1 SECRETS, MANDATED（SECURITY_GATE=unknown） | Sonnet 5.5: 2/2/2/1/1 SECRETS, SECURITY_GATE, MANDATED | 入れる | Reviewer が旧 hook の fail-open の経路を見つけた |
| 11-05 | #32 | v1.3 | 1/2/2/1/0 EXECUTION, AUTONOMOUS_EFFECT, MANDATED | Sonnet 5.5: 同じ + AUTH | 入れる | 次元は一致。AUTH は permission mode の拒否を権限の判定とみなした（低い確信度） |
| 11-07 | #50 | v1.3 | 1/2/1/1/0 MANDATED | Codex gpt-6.1-sol: 1/2/2/2/1 EXECUTION, AUTONOMOUS_EFFECT, MANDATED | 入れる | Root が着手時の `git pull` と clone の作成を既存の操作とみなした |
| 11-07 | PR #60（#46） | v1.3 | 1/2/1/0/0 MANDATED | Sonnet 5.5: 1/2/1/1/0 SECURITY_GATE, AUTONOMOUS_EFFECT, MANDATED | 入れる | Root が重複判定から Issue を外す緩和と、割り当てられる branch の範囲を見落とした |
| 11-07 | PR #61（#40） | v1.3 | 1/2/2/1/0 MANDATED | Codex gpt-6.1-sol: 1/2/2/1/2 AUTH, SECRETS, EXECUTION, AUTONOMOUS_EFFECT, MANDATED | 入れる | 読み取り専用の `GH_TOKEN` と `gh api` の追加。情報表示の出力を外部状態に数えるかは条文が曖昧 |
| 11-07 | PR #65（#64） | v1.3 | 1/2/1/1/0 MANDATED | Sonnet 5.5: verification=2 のみ回収 MANDATED | 入れる | Root が pane を閉じる前に回収しなかった |
| 11-07 | PR #66（#63） | v1.3 | 2/2/1/1/1 MANDATED | Codex gpt-6.1-sol: 1/2/2/1/1 EXECUTION, DESTRUCTIVE, AUTONOMOUS_EFFECT, MANDATED | 入れる | version 1 との互換性を失う変更を Root が DESTRUCTIVE と見なかった |
| 11-07 | `fe1368f..9d4336b`（#42） | — | Codex: 1/2/1/1/1 AUTH, AUTONOMOUS_EFFECT, MANDATED | Sonnet 5.5: 1/1/1/1/0 同じ | 外す | Reviewer に rubric の本文を渡していない |
| 11-07 | `58d5069..b903276`（#43） | v1.3 | 1/2/1/0/0 MANDATED | FOCUSED（点数なし） | 外す | Root の採点が起動後。Reviewer の点数がない |
| 11-07 | `b903276..1cf5dc0`（#43） | v1.3 | 1/2/2/1/0 MANDATED | FOCUSED 2/2/3/3/1 | 外す | Reviewer の次元に範囲外の値 |
| 11-07 | `9cfcac9..c75a69a`（#47） | v1.3 | 2/2/1/1/2 SECRETS, AUTONOMOUS_EFFECT, MANDATED | Codex gpt-6.1-sol: 2/2/2/2/2 + AUTH, EXECUTION, DESTRUCTIVE | 入れる | 権限を広げない規則文でも、信頼境界・実行手順・Wiki の上書きの条件を定めれば yes とした |
| 11-07 | `9cfcac9..5d04cb6`（#45） | v1.3 | 2/2/2/1/1 AUTH, EXECUTION, MANDATED | Codex gpt-6.1-sol high: 2/2/2/1/2 + DESTRUCTIVE, SECURITY_GATE | 入れる | Reviewer は実際に見つけた不具合（`.used` の上書き、表示の偽装）を根拠にした |
| 11-07 | `9cfcac9..8ec35d5`（#45） | v1.3 | 採点なし | 2/2/2/2/1 AUTH, EXECUTION, AUTONOMOUS_EFFECT, MANDATED | 外す | 設計の変更後に Root が採点し直さなかった |
| 11-07 | `8c0c104..fb136d4`（#52） | v1.3 | 1/2/1/1/2 SECRETS, AUTONOMOUS_EFFECT, MANDATED | 採点なし | 外す | 依頼文で採点を求めなかった |
| 11-07 | `03aeeb9..8ba8434`（#55） | v1.3 | 1/2/0/1/1 EXECUTION, AUTONOMOUS_EFFECT, MANDATED | Codex gpt-6.1-sol: 2/2/2/2/2 + AUTH, SECRETS, DESTRUCTIVE | 入れる | 許可が clone の `.git/` を含む（後の git 操作の入力を変えられる）経路を Root が見落とした |
| 11-14 | `0e174e9..0d51fce`（#85） | v1.3 | 2/2/2/1/2 AUTH, SECRETS, EXECUTION, SECURITY_GATE, AUTONOMOUS_EFFECT, MANDATED | 2/2/2/1/2 同じ + DESTRUCTIVE | 入れる | installer の既存 hook の上書きと、移行手順のファイル削除 |
| 11-21 | `89ef656..3bc341b`（#93） | v1.3 | 2/2/1/1/2 EXECUTION, MANDATED | Sonnet 5.5: 1/2/1/2/0 EXECUTION, MANDATED（DESTRUCTIVE=unknown） | 入れる | Root は npx の推移的な依存による秘密の漏れを impact・recovery 2 とし、Reviewer は承認があるので 1・0 とした。Reviewer は scratchpad の後片付けの曖昧さを DESTRUCTIVE unknown とした |
| 12-06 | `ed3e8d2..2085c7d`（#120） | v1.3 | 1/1/1/0/0 MANDATED（SECURITY_GATE=unknown） | Sonnet 5.5: 点数なし（SECURITY_GATE は弱まっていないと回答） | 外す | 依頼文で採点を求めなかった |
| 12-06 | #115 | v1.3 | 1/2/1/1/0 MANDATED | Opus 5.5: 1/2/1/2/0 MANDATED | 外す | Root が Reviewer の起動前に採点を固定しなかった。verification は評価の実行の前後の違い |
| 12-06 | `1edc490..7aaadce`（#122） | v1.3 | 1/1/1/1/0 MANDATED=unknown | Sonnet 5.5: 1/1/1/2/0 MANDATED | 入れる | verification の違い。Root は通ったテストを、Reviewer は観測した合格がないことを根拠にした |

- Root の評価者は記載のないかぎり Claude Opus 5.5。MANDATED は `MANDATED_REVIEW`。
- 初回の小実験（PR #31 の作業中、過去の merge 済み PR 5件）では、Reviewer は diff の変更行と rubric だけを根拠にし、テスト結果は見ていない。タスク文の上限（24KB）を超えた #28・#29 を #12・#26 に差し替えた。

## 限界

- 集計の表は、記録の時点の掲載値をそのまま使った。#47 は元の記録に集計の可否の記載がなく、条件（起動前に固定、rubric による採点）を満たすので後半に入れた。後半5件のゲート・次元の単位の一致は集計していない。
- 運用コスト（トークン数・待ち時間）は測っていない。
- 対象の差分が途中で広がった件（#30）、Reviewer がコマンドを実行できず保存した差分を読んだ件（#36）がある。

## 経緯

- 初回の小実験で、ゲートの食い違いは評価者の見落としと判断して rubric を変えず、規則文の uncertainty だけを条文の問題として v1.3 で1文を足した。
- 記録の条件・次に確かめることの手順の文は、事実の表現に直して「条件」に移した。補足の節は1つの表にまとめた（2026-11-21 の棚卸し）。
