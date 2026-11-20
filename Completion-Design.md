# 完了判定と計画の設計判断

## 結論・記録時点の判断

- 終了ゲートは、必要作業と子 run の状態を照合し、未回収・未受入・片付け未確認を通常の完了と区別する。自然言語の「完了」だけでは判定しない（#15）。
- version 2 で、成果物と並列／逐次の判断（`plan`）を持つようになった（#63）。作業の id が増えて `plan` が同じなら、Stop で一度だけ `replan` の block を出す（#68）。

## 条件

- `work.json` の作業一覧の完全性と判断の中身は Root の申告に依存する。
- 非空の version 2 の宣言には `plan` が要る。`serial` では worker が null、`parallel` では child_launch に対応する2種類の worker を持つ。
- #68 の検出は、初回・作業の減少・plan の変更では起きない。

## 根拠

- #15（2026-11-01）: 自動登録、未宣言の block、未完了の継続、受入・片付け後の完了を実機で確かめた。Codex 0.166.0 で10回の継続上限、明示停止の優先、別 Root との分離も確かめた。
- #63: `6f251f0` の実際の Stop hook で、version 1 の非空の宣言が拒否され、version 2 で受理された。
- #68: main `301d451`、Claude Code の1 session で、保存→作業の追加で replan→plan の更新で解除、を確かめた。

## 限界

- plan の意味、Issue 本文との一致、着手前に書いたかは自動で検査しない。作業 id に足さずに進めた仕事や、既存 id の中身の変更も検出しない。plan の理由だけを変えると #68 の検出から外れる。
- Stop 時の検出なので、着手前には止められない。#68 の Codex での実機確認、Codex の resume・fork は未確認。

関連: [[振る舞い評価で分かったこと|Behavior-Evaluation-Findings]]。

## 出典

[[Issue-15-Root-Exit-Gate]]、[[Issue-63-Work-Plan-v2]]、[[Issue-68-Replan-Detection]]
