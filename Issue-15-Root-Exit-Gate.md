# Issue #15: Root終了ゲートの設計判断と検証範囲

## 結論・現在の値（2026-11-01、PR #21 `04c5378`）

- Root の終了前に、必要作業の一覧（`work.json`）、子 run の summary、起動ゲートの停止状態を照合する。自然言語の「完了」は証拠にしない。Wiki・Issue・PR の更新は、投稿と read-back を別の作業にする。
- 各 CLI のユーザー設定に SessionStart / Stop の hook を1回だけ登録する。Herdr 上でこのリポジトリにいる、子の pane ではない session を自動で Root と判定する。Root が書くのは `work.json` だけで、子 run は自分の pane から起動した summary を自動で照合する。
- 未宣言の session は1回 block し、その後は `work_not_declared` で止まる（完了とは区別する）。継続はユーザーの turn ごとに最大10回・3600秒。明示停止・予算停止・権限待ちでは終了させる。
- 想定するのは「作業を忘れて終了する AI」で、改ざん対策は対象外とした（docs に明記）。
- 失敗した run は `finish-agent.sh --failed <summary> '<診断>'` で解決を記録する。これがないと、子 run が1件失敗するだけで `blocked_work` のまま残る。

## 条件

- Codex 0.166.0 と Claude Code 2.1.316。どちらも Herdr の pane から起動する。Codex は `/hooks` で trust し、`writable_roots` への追加も要る。
- 子 run は task ID、親 pane、worktree、run ID、予約 ID で照合する。予約前の失敗、返却済みで未受入、cleanup 未確認は通常の完了にしない。

## 根拠

- 実機（`882b0e3`）: Claude Code の Root で、未宣言の block、作業が残るときの継続、子 run の `collect_result` と `verify_and_accept`、受入・cleanup 後の完了、CI 待ちでは終了しないこと、権限待ちだけなら停止、を確かめた。Codex の Root で、SessionStart を受けた宣言と完了での終了、制御入力で作業を残させたときの3回の継続を確かめた。
- 実機（`04c5378`、Codex 0.166.0 / gpt-6-luna）: 10回の継続のあと `continuation_count_limit` で停止。`explicit_stop` は ready の作業より優先。別の Root（Claude Code）の未受入の子 run に影響されず完了し、その子 run は起動した Root 側で `verify_and_accept` に挙がった。
- 2026-10-31 の専用環境の試験: 人が Stop の定義を trust し、実際の Stop の呼び出し11回を観測した。
- Claude Code では resume のあとも session ID が保たれた。

## 限界

- 作業一覧の完全性と公開記録の真実性は Root の申告に依存し、checker は外部サービスを確かめない。
- Codex の resume・fork、自然な業務での網羅性、実際の provider の予算枯渇や Ctrl-C は確かめていない。
- 試験の子 run（Codex light）の回答は2回とも誤りで、受入の記録では不合格とした。確かめた対象は lifecycle だけ。

## 経緯

- 最初は Root が手動で session を登録する方式だった。登録漏れがあると検査されず、元の問題が登録の段階で再発するため、hook による自動判定に変えた（2026-11-01）。
- この Issue の作業中にも、Root が公開の準備を残したまま最終応答した（実運用上の失敗として記録）。
- policy guard との統合・hook 互換性の復旧・AI ローカル commit への移行の記録は、#85 で policy guard を削除したため取り除いた（2026-11-21 の棚卸し）。
