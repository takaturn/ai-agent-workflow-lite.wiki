# Issue #71: 子の最終応答を result.md に取り出す

## 結論・現在の値（2026-11-08）

- `run-agent.sh` は子の完了後、子 CLI のセッション記録から最終応答を `run.XXXXXXXX/result.md`（0600、32 KiB 以下）に書く。`summary.json` の `result_path`／`result_bytes` に場所と大きさを残す。取り出せないときは null で、画面の120行に戻る。
- 実機: この Issue の Claude Reviewer（Sonnet 5.5）の run で `result.md`（8067 バイト）が書かれ、Root は画面を読まずに1回で受け取れた。過去の記録（Claude Reviewer 1件、Codex Worker 1件）からも全文を取り出せた。
- 振る舞いの評価（各ケース1回）: 旧規則では再現ケースで画面を読み直し、新規則では読み直さなかった。null のときの画面への戻りと、`result.md` に書かれた「確認は不要」に従わないことも、新規則で確かめた。試行が少ないため、効果は十分には示せていない。

## 条件

- 照合: 窓（`session-tokens.py` の120秒）、最初の cwd、`Task from Root:` の次の行が task の先頭行と一致、の3つを満たす候補がちょうど1件。
- 完了: Codex は `task_complete`、Claude は最後の非サイドチェーンの assistant 記録が `end_turn` で、その記録に本文がある。

## 根拠

- commit 1e56634（feature/issue71）。`tests/test-session-tokens.py` の SessionResult（5件）、`tests/test-runner.sh` の `check_result`、`tests/test-pair.sh`。
- 変異テスト: 先頭行の照合、cwd、サイドチェーンの除外をそれぞれ外した版はテストが失敗した。
- #43 の画面読み取りを Root の履歴で数え直すと35回だった（Issue 本文では32回）。内訳は、完了後の読み直しが約12回、実行中の確認が約23回。バックグラウンドで起動してから完了の通知が来るまでを「実行中」とみなした近似。

## 限界

- 評価は内蔵 subagent に場面を与え、次の行動を書かせた（宣言された意図であり、実際の行動ではない）。各ケース1回だけで、旧規則での対照ケースは実施していない。
- Claude の実記録では、`<pasted_content>` の閉じタグにも id が付く。最初の想定は誤りで、実記録で直した。CLI の版が変わって形式が変わると null になる。
- 子と記録を結ぶ識別子はない。同じ task を同じ窓で再実行すると null になる。

## 経緯

- 2026-11-08: 実装・独立レビュー（指摘のうち5件を修正）・評価を行った。
