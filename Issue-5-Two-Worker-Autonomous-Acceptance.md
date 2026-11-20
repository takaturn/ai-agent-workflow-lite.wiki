# Issue #5: 2 Worker並行実行・自律判断の受入検証

## 結論・現在の値（2026-10-12）

- 同じ Root の実機運用で、4つの判断ケースを実行・検証した。独立した成果物は2 Worker、依存・共有の書き込みは逐次、軽微な1件は Root が直接扱った。AGENTS.md から orchestrate Skill を読み、ユーザーに並行の指示や Skill の指定を求めずに判断した。
- 2 Worker は別の branch・worktree・Pane で同時に working になり、成果を Root が確かめた。
- run の状態は phase（initialized / pane_created / agent_ready / prompt_wait / result_collected）と runner status（running / returned / failed）に分け、回収後も `root_acceptance=pending`・`cleanup=retained` とする。`finish-agent.sh` が Root の受入の申告を記録し、当該の子だけを close し、親の layout を読み戻してから closed を記録する（PR #9、`04a625a`）。

| ケース | 判断 | 結果 |
| --- | --- | --- |
| 独立した A/B（別ファイルの関数） | 別 worktree で2 Worker | 同時 working を確認。assert と変更ファイルの照合が PASS。初回は「新規作成」の指示不足で両方が blocked を返し、タスクを1回訂正して既存の Pane で再開した |
| B が A の成果に依存 | 逐次 | B の header が A の schema と一致。追加 Worker 0 |
| 別成果物だが共有ファイル | 逐次で patch、間に読み戻し | 両変更が保持された。同時書き込みなし |
| 誤字1か所 | Root が直接 | 委譲の手間が利益を上回るため |

## 条件

- モデルは狭い実装に codex light（`gpt-6-luna` low）、静的レビューに standard（`gpt-6-sol` medium）。
- ローカルの Git fixture の 51/52 は割り当ての識別用で、GitHub の Issue #51/#52 ではない。無害・非機密のローカルタスクに限った。
- 前提は単一の Root、信頼できる当該の summary、処理中に Pane の再割り当てがないこと。

## 根拠

- 順序の識別: `tests/test-pair-order.py` が、起動の先後 × 完了の先後 × 失敗（なし/A/B/両方）の16ケースを模擬 runner で制御し、結果・stderr・終了コードの対応が PASS。帰属のラベルを入れ替えると FAIL した。
- 出力の障害: 整形の出力だけが失敗するケース、最終の status 表示の失敗でも両 PID を待つケースを、修正前 FAIL→修正後 PASS で確かめた。
- 中断: 両方が working のとき A だけに Esc を送ると、A はターンを中断し、B は working のまま完了した。
- 片付けの回復: close 後の記録の失敗は、明示の再実行で親あり／子なしを確かめれば close を再送せずに closed へ収束する。close 後も子が見える場合は再送せずに止まる。
- 実機で、Reviewer 稼働中の prompt_wait / running / pending / retained と、回収後の returned / pending / retained を読み戻し、helper で accepted / closed へ遷移した。
- 独立の静的レビューの P2（task hash の二重読み取り、close 後の記録失敗の回復、曖昧な close の再送）は、それぞれ失敗の fixture で修正前 FAIL→修正後 PASS を確かめた。

## 限界

- 同じ Root の受入演習で、新規 session への盲検の投入や反復の安定性の証明ではない。16順序の実 AI での再現ではない。
- Esc はターンの中断で、Esc 後も A に背景 terminal の表示が残った。全プロセスの停止は確かめていない。実行中の追加指示も確かめていない。
- 原子的なファイル置換は、電源断時の永続性や複数 Root の global lock を保証しない。
- 費用・時間の比較は #6 の範囲で、未判定。
- 狭い Pane では表示が細かく折り返されるため、Root のプログラムによる検証を併用した。

## 経緯

- 初回は起動時の blocked / timeout と Trust の UI を観測し、承認を自動で回答せずに止まった。解消の方法そのものは Root が観測していない。
- 公開時点の「未 commit」「残件」の記述は、PR #9 の作成後の状態に合わせて取り除いた（2026-11-21 の棚卸し）。
