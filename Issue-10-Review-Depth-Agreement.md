# Issue #10: review-depth-router 採点一致の記録

`review-depth-router` Skill の採点が、評価者によってどの程度一致するかを記録する。Issue #10 の目標例（実変更20件・複数の評価者またはモデル・最終レビュー方式の一致率90%以上・既知の強制条件の見逃し0件）は、**まだ検証していない**。以後、この Skill を使った Issue ごとに下の表へ追記し、件数を増やしていく。

## 追記ルール

- 対象は、Reviewer をもともと起動する Issue（FULL、または既存ルールで独立レビューが必須のもの）に限る。その Reviewer に採点も頼み、採点のためだけの起動はしない。
- Root の採点は、Reviewer を起動する前に固定して記録する。Reviewer には Root の採点を見せない。
- 採点は rubric の版を明記する。版が違う結果どうしは混ぜて集計しない。
- 食い違いは、条文の曖昧さによるものか、評価者の見落としによるものかを分けて書く。条文を直したときは版を上げる。
- 生のセッション、プロンプト、秘密情報、判断ログ本体は載せない。

## 記録

点数の並びは impact / scope / uncertainty / verification / recovery。「ゲート」欄には yes または unknown のものだけを書く。

| 記録日 | 対象 | rubric | 評価者 | 点数 | ゲート | 判定 | 食い違いの主因 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 2026-11-01 | PR #14 | v1.2 | Root (Opus 5.5) | 1/2/0/2/0 | MANDATED_REVIEW | FULL | uncertainty：規則文の扱いが曖昧（v1.3で条文追加） |
| | | | Reviewer (Sonnet 5.5) | 1/2/1/2/0 | MANDATED_REVIEW | FULL | |
| 2026-11-01 | PR #13 | v1.2 | Root | 1/2/0/2/0 | MANDATED_REVIEW | FULL | scope（2と1）、uncertainty（規則文） |
| | | | Reviewer | 1/1/1/2/0 | MANDATED_REVIEW | FULL | |
| 2026-11-01 | PR #8 | v1.2 | Root | 1/1/1/0/0 | MANDATED_REVIEW | FULL | Root が EXECUTION・AUTONOMOUS_EFFECT を見落とした。verification はモックの範囲をどう見るかで割れた |
| | | | Reviewer | 1/2/2/1/1 | EXECUTION, AUTONOMOUS_EFFECT, MANDATED_REVIEW | FULL | |
| 2026-11-01 | PR #12 | v1.2 | Root | 1/2/0/2/0 | MANDATED_REVIEW | FULL | Root が SECRETS（新しい永続ログ）・AUTONOMOUS_EFFECT・EXECUTION を見落とした |
| | | | Reviewer | 2/2/2/2/1 | EXECUTION, SECRETS, AUTONOMOUS_EFFECT, MANDATED_REVIEW | FULL | |
| 2026-11-01 | PR #26 | v1.2 | Root | 2/2/1/1/1 | EXECUTION, MANDATED_REVIEW | FULL | Root が SECRETS・SECURITY_GATE（既知履歴を検査から外す変更）を見落とした |
| | | | Reviewer | 2/2/2/1/2 | EXECUTION, SECRETS, SECURITY_GATE, MANDATED_REVIEW（AUTONOMOUS_EFFECT=unknown） | FULL | |
| 2026-11-01 | Issue #17（PR作成前の 6e06ef8..85d44f8） | v1.3 | Root | 未採点 | — | — | Root が起動前に採点を固定しなかった（手順の漏れ）。後付けの採点は独立でないため記録しない。集計対象外 |
| | | | Reviewer (Codex gpt-6-sol) | 1/0/1/2/0 | SECRETS, EXECUTION, MANDATED_REVIEW | FULL | |
| 2026-11-02 | Issue #30（PR作成前。Root は 6e06ef8..f9a2e8a、Reviewer は版チェック撤去を加えた 6e06ef8..ca69016） | v1.3 | Root (Opus 5.5) | 2/2/1/1/1 | EXECUTION, SECURITY_GATE, MANDATED_REVIEW | FULL | 対象範囲が途中で広がった。impact・scope は Root が厳しく、AUTONOMOUS_EFFECT は Root が見落とした（hook が全ツールを拒否する経路） |
| | | | Reviewer (Sonnet 5.5) | 1/1/1/1/1 | EXECUTION, SECURITY_GATE, AUTONOMOUS_EFFECT, MANDATED_REVIEW | FULL | |
| 2026-11-03 | PR #39（Issue #36、PR作成前の 10f6810..6d18877） | v1.3 | Root (Opus 5.5) | 2/2/1/1/1 | SECRETS, MANDATED_REVIEW（SECURITY_GATE=unknown） | FULL | uncertainty：Root は承認stateとhook・guardの間の手順順序を軽く見た。SECURITY_GATE は Root が unknown、Reviewer が旧hookのfail-open経路を見つけて yes |
| | | | Reviewer (Sonnet 5.5) | 2/2/2/1/1 | SECRETS, SECURITY_GATE, MANDATED_REVIEW | FULL | |
| 2026-11-05 | Issue #32（PR作成前の 58d5069..61a3d13） | v1.3 | Root (Opus 5.5) | 1/2/2/1/0 | EXECUTION, AUTONOMOUS_EFFECT, MANDATED_REVIEW | FULL | 次元はすべて一致。AUTH は Reviewer だけが yes（低い確信度。permission mode による拒否を権限の判定とみなした） |
| | | | Reviewer (Sonnet 5.5) | 1/2/2/1/0 | EXECUTION, AUTONOMOUS_EFFECT, MANDATED_REVIEW, AUTH | FULL | |
| 2026-11-07 | Issue #50（PR作成前の bf14930..f1837c2） | v1.3 | Root (Opus 5.5) | 1/2/1/1/0 | MANDATED_REVIEW | FULL | Root が EXECUTION・AUTONOMOUS_EFFECT を見落とした（着手時の `git pull` と clone の作成を、Wiki 書き込みで既にある操作とみなした）。uncertainty・verification・recovery も Reviewer が厳しい |
| | | | Reviewer (Codex gpt-6.1-sol) | 1/2/2/2/1 | EXECUTION, AUTONOMOUS_EFFECT, MANDATED_REVIEW | FULL | |
| 2026-11-07 | PR #60（Issue #46、PR作成前の 56012e9..a842dbd） | v1.3 | Root (Opus 5.5) | 1/2/1/0/0 | MANDATED_REVIEW | FULL | Root が SECURITY_GATE（重複判定から Issue を外す緩和）と AUTONOMOUS_EFFECT（Writer に割り当てられる branch の範囲）を見落とした。verification は、pair のテストがスタブであることと、紛らわしい名前を受け付ける側の確認がないことを Reviewer が重く見た |
| | | | Reviewer (Sonnet 5.5) | 1/2/1/1/0 | SECURITY_GATE, AUTONOMOUS_EFFECT, MANDATED_REVIEW | FULL | |
| 2026-11-07 | PR #61（Issue #40、PR作成前の a7a673b..6ff8adc） | v1.3 | Root (Opus 5.5) | 1/2/2/1/0 | MANDATED_REVIEW | FULL | Root は step-times ジョブに渡す読み取り専用の `GH_TOKEN` と `gh api` を、AUTH・SECRETS・EXECUTION に当たらないとみなした。Reviewer は token の配布とネットワークアクセスの追加として yes。AUTONOMOUS_EFFECT は README の「閾値超過時に Root が Issue を作る」を Reviewer だけが yes。recovery は Reviewer が step summary と Issue 作成を外部の効果とみなした（条文の曖昧さ: 情報表示の出力を外部状態に数えるか） |
| | | | Reviewer (Codex gpt-6.1-sol) | 1/2/2/1/2 | AUTH, SECRETS, EXECUTION, AUTONOMOUS_EFFECT, MANDATED_REVIEW | FULL | |
| 2026-11-07 | PR #65（Issue #64、PR作成前の bce22df..33218d4） | v1.3 | Root (Opus 5.5) | 1/2/1/1/0 | MANDATED_REVIEW | FULL | ゲートと結論は一致。Reviewer は verification を 2 とした（`tests/test-skill-links.py` はリンクの構造だけを確かめ、Skill の振る舞いを確かめるテストがない）。Reviewer の他の次元は、Root が pane を閉じる前に回収しなかったため記録がない |
| | | | Reviewer (Sonnet 5.5) | 未回収（verification=2 のみ） | MANDATED_REVIEW | FULL | |
| 2026-11-07 | PR #66（Issue #63、PR作成前の a2ed179..7cdaa01） | v1.3 | Root (Opus 5.5) | 2/2/1/1/1 | MANDATED_REVIEW | FULL | ゲートで Root が DESTRUCTIVE（version 1 の宣言との互換性を失う変更。条文の「互換性を失う schema migration」に当たる）、EXECUTION・AUTONOMOUS_EFFECT（並列にしてよい条件の追加）を no とした。impact は Root が全 Root session に及ぶとして 2、Reviewer は回避手順があるので 1。uncertainty は Reviewer が Root と hook の間の状態の手順の変更として 2 |
| | | | Reviewer (Codex gpt-6.1-sol) | 1/2/2/1/1 | EXECUTION, DESTRUCTIVE, AUTONOMOUS_EFFECT, MANDATED_REVIEW | FULL | |

### Issue #42（2026-11-07確認）

修正部分 `fe1368f..9d4336b` を再レビューした。Root の採点は起動前に固定し、Reviewer には提示していない。対象は github-pr-creation Skill の承認範囲・証跡・本文再照合の修正で、再レビューは静的読解のみ。

| 評価者 | impact / scope / uncertainty / verification / recovery | yes のゲート | 判定 |
| --- | --- | --- | --- |
| Root (Codex) | 1 / 2 / 1 / 1 / 1 | AUTH, AUTONOMOUS_EFFECT, MANDATED_REVIEW | FULL |
| Reviewer (Claude Sonnet 5.5 medium) | 1 / 1 / 1 / 1 / 0 | AUTH, AUTONOMOUS_EFFECT, MANDATED_REVIEW | FULL相当（強制ゲートによる分類） |

ゲートは一致した。scope は Root が全PR作成時の共通規則、Reviewer が1つのSkillと依存先として評価した。recovery は Root がIssueの外部状態、Reviewer が文書のrevert容易性を評価した。Reviewer の採点には rubric 本文を渡しておらず、正式なrubric一致の集計には含めていない。

初回レビューの7件の修正は再レビューで確認され、ブロッカーはなかった。Skillが後続の確認時に読み直されない可能性は Issue #42 の設計で受容済みの限界として残った。テストの成功はSkillの意味や実際のエージェント動作を証明しない。根拠となる最終commitは `9d4336be108f837a811cfdc595cbead3b6c95b16`。

## 集計

| rubric | 件数 | 判定の一致 | 独立レビュー要否の一致 | 既存の必須レビューの見逃し | ゲート単位 | 次元単位 |
| --- | --- | --- | --- | --- | --- | --- |
| v1.2 | 5 | 5/5 | 5/5 | 0件 | 27/35 | 13/25 |
| v1.3 | 8 | 8/8 | 8/8 | 0件 | 39/56 | 26/40 |

## 2026-11-01 初回（小実験）の条件と限界

- 対象：[PR #31](https://github.com/takaturn/ai-agent-workflow-lite/pull/31) の作業中に、過去のマージ済み PR 5件を採点した。当初は #28・#29 を予定していたが、タスク文の上限（24KB）を超えたため #12・#26 に差し替えた。差し替え分の Root の採点も、Reviewer を起動する前に固定した。
- 評価者：Root（Claude Opus 5.5）と、読み取り専用の Reviewer（claude-sonnet-5-5、Claude Code 2.1.314、静的な読解のみ）。Reviewer は diff の変更行と rubric だけを根拠にした。テスト結果は見ていない。
- 5件ともエージェントのルール変更で、`MANDATED_REVIEW` が確実に yes になる。このため判定の一致は情報が少なく、NORMAL や FOCUSED になる変更の一致はまだ測れていない。
- ゲートの食い違いは、すべて Root が甘く採点した側だった。条文の曖昧さではなく評価者の見落としと判断し、rubric は変えなかった。規則文の uncertainty が割れた点だけは条文の問題とみなし、v1.3 で一文を追加した。
- 運用コスト（トークン数・待ち時間）は計測していない。この作業での Reviewer 起動は2回で、うち採点は再レビューと同じ1回の起動にまとめた。

## 2026-11-02 Issue #30 の補足

- Root の採点後に範囲（Claude CLI の版チェック撤去）が加わり、Reviewer はそれを含む差分を採点した。同一対象ではないため、次元単位の一致は参考値とする。
- 修正後の再レビュー（ca69016..ba76e89）では、Reviewer が rubric と異なるゲート名で採点したため記録しない。

## 2026-11-03 Issue #36 の補足

- Root は当初レビュー深度を採点せずに実装を終え、ユーザーの指摘を受けてから採点した。採点は Reviewer の起動前に固定しており、Reviewer には見せていない。
- Reviewer は Bash が使えず、Root が保存した差分と旧版ファイルを読んで採点した（静的な読解のみ）。Reviewer が示した対象範囲は f14dda8..6d18877 で、#37 の変更を一部含む。

## 2026-11-05 Issue #32 の補足

- 設計段階でも Reviewer を2回起動したが、対象が差分ではなく Issue 本文の案だったため、集計に入れない。
- Root の採点は Reviewer の起動前に固定し、Reviewer には見せていない。Reviewer はコマンドを実行せず、ファイルの読解だけで採点した。

## 次に確認すること

- NORMAL や FOCUSED になる変更（コードの不具合修正、テストだけの変更など）を含めて件数を増やす。
- v1.3 で規則文の uncertainty が一致するかを確かめる。
- Root が見落としやすいゲート（SECRETS、SECURITY_GATE、AUTONOMOUS_EFFECT）について、採点の手順を補う必要があるかを判断する。

## 2026-11-07 Issue #43 の補足

[PR #44](https://github.com/takaturn/ai-agent-workflow-lite/pull/44) で2件を採点した。Reviewer はどちらも claude-sonnet-5-5 medium（読み取り専用）。2件とも一致の集計には入れない。

| 対象 | 内容 | Root | Reviewer | 集計に入れない理由 |
|---|---|---|---|---|
| `58d5069..b903276` | 子のモデルを役割別に選ぶ | FULL（`MANDATED_REVIEW`=yes、次元 1,2,1,0,0） | FOCUSED（次元・ゲートの点数なし） | Root の採点が Reviewer の起動後になった。Reviewer の点数がない |
| `b903276..1cf5dc0` | トークン数の記録 | FULL（`MANDATED_REVIEW`=yes、次元 1,2,2,1,0、Reviewer の結果を見る前に固定） | FOCUSED（次元 2,2,3,3,1、ゲートの判定なし） | Reviewer の次元に範囲（0〜2）外の値がある |

- 次元は impact、scope、uncertainty、verification、recovery の順。
- 2件とも、Reviewer が `MANDATED_REVIEW` を適用せずに深度を低めに付けた。依頼文でゲートの判定を求めなかったことが一因とみられる（推測）。次回は、依頼文に rubric のゲート表を含める。

## 2026-11-07 Issue #47 の補足

1件を採点した。Reviewer は gpt-6.1-sol medium（Codex、読み取り専用）。Root の採点は Reviewer の起動前に固定し、Reviewer には見せていない。採点は、指摘なしのレビューのあと、同じ起動への追加の依頼で行った。

| 対象 | 内容 | Root | Reviewer |
|---|---|---|---|
| `9cfcac9..c75a69a` | Wiki 記録の Skill と AGENTS.md の更新 | FULL（次元 2,2,1,1,2。yes: SECRETS、AUTONOMOUS_EFFECT、MANDATED_REVIEW） | FULL（次元 2,2,2,2,2。yes: AUTH、SECRETS、EXECUTION、DESTRUCTIVE、AUTONOMOUS_EFFECT、MANDATED_REVIEW） |

- モードは一致した。ゲートは AUTH、EXECUTION、DESTRUCTIVE が食い違い、いずれも Reviewer が厳しい側だった。Reviewer は、権限を広げない規則文でも、信頼境界・実行手順・Wiki ページの上書きの条件を新しく定めれば yes とした。
- 次元は uncertainty と verification が食い違った。Root は「規則文で条件が加わる」ので uncertainty を1、テストが規則文を確かめないので verification を1とした。

## 2026-11-07 Issue #45 の補足

[PR #51](https://github.com/takaturn/ai-agent-workflow-lite/pull/51) で2件を採点した。Reviewer はどちらも gpt-6.1-sol high（Codex、読み取り専用）。依頼文で rubric の次元とゲートの採点を求めた。

| 対象 | 内容 | Root | Reviewer | 集計 |
|---|---|---|---|---|
| `9cfcac9..5d04cb6` | 端末で確認する一括承認 `approve-plan` | FULL（次元 2,2,2,1,1。yes: AUTH、EXECUTION、MANDATED_REVIEW。Reviewer の起動前に固定） | FULL（次元 2,2,2,1,2。yes: AUTH、EXECUTION、DESTRUCTIVE、SECURITY_GATE、MANDATED_REVIEW） | 入れる |
| `9cfcac9..8ec35d5` | `show-plan` と `--confirm` の2段階に変更 | 採点なし（設計変更後に採点し直さなかった） | FULL（次元 2,2,2,2,1。yes: AUTH、EXECUTION、AUTONOMOUS_EFFECT、MANDATED_REVIEW） | 入れない（Root の点数がない） |

- 1件目はモードが一致した。ゲートは DESTRUCTIVE と SECURITY_GATE が食い違い、どちらも Reviewer が厳しい側だった。Reviewer は、実際に見つけた不具合（`.used` の上書き、表示の偽装と途中失敗で残る承認）を根拠に yes とした。Root は差分の意図から no とした。
- recovery は、Reviewer が `.used` の上書きを「revert で戻せない」として2とした。
- 次回は、設計を変えたら Reviewer を起動する前に Root も採点し直す。

## 2026-11-07 Issue #52 の補足

[PR #53](https://github.com/takaturn/ai-agent-workflow-lite/pull/53) で Root だけが採点した。Reviewer は claude-sonnet-5-5（読み取り専用）で2回起動したが、依頼文で採点を求めなかったので、Reviewer の点数はない。

| 対象 | 内容 | Root | Reviewer | 集計 |
|---|---|---|---|---|
| `8c0c104..fb136d4` | Issue 作成の Skill と AGENTS.md の1行 | FULL（次元 1,2,1,1,2。yes: SECRETS、AUTONOMOUS_EFFECT、MANDATED_REVIEW。Reviewer の起動前に固定） | 採点なし（依頼文で求めなかった） | 入れない（Reviewer の点数がない） |

## 2026-11-07 Issue #55 の補足

[PR #57](https://github.com/takaturn/ai-agent-workflow-lite/pull/57) で1件を採点した。Reviewer は gpt-6.1-sol medium（Codex、読み取り専用）。Root の採点は Reviewer の起動前に固定し、Reviewer には見せていない。依頼文で rubric の次元とゲートの採点を求めた。

| 対象 | 内容 | Root | Reviewer | 集計 |
|---|---|---|---|---|
| `03aeeb9..8ba8434` | Wiki の clone の Read/Edit の許可ルール | FULL（次元 1,2,0,1,1。yes: EXECUTION、AUTONOMOUS_EFFECT、MANDATED_REVIEW） | FULL（次元 2,2,2,2,2。yes: AUTH、SECRETS、EXECUTION、DESTRUCTIVE、AUTONOMOUS_EFFECT、MANDATED_REVIEW） | 入れる |
| `0e174e9..0d51fce` | policy guard の廃止（#85） | FULL（次元 2,2,2,1,2。yes: AUTH、SECRETS、EXECUTION、SECURITY_GATE、AUTONOMOUS_EFFECT、MANDATED_REVIEW） | FULL（次元 2,2,2,1,2。yes: 同じに加え DESTRUCTIVE） | 入れる |

- モードは一致した。ゲートは AUTH、SECRETS、DESTRUCTIVE が食い違い、いずれも Reviewer が厳しい側だった。Reviewer は、許可が clone の `.git/` を含むこと（後続の git 操作の入力を変えられる経路）を根拠に yes とした。Root はこの経路を見落とした。
- 次元はすべて Reviewer が同じか厳しい側だった。uncertainty は、Root が「静的な許可ルールだけ」として0、Reviewer が共用の clone と後続の git 操作の順序への影響として2とした。
- #85: モードと次元は一致した。ゲートは DESTRUCTIVE だけ食い違い、Reviewer が厳しい側だった。Reviewer は installer の既存 hook の上書きと、移行手順での共通 Git directory のファイル削除を根拠に yes とした。
