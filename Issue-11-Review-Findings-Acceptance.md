# Issue #11: review-findings 受入記録

## 結論・現在の値（2026-10-24）

- `review-findings` Skill（Root の main session だけが、Reviewer の結果を受け取ったあとに FIX / SKIP / STOP を判定する）を追加した。修正・検証はバッチ全体で最大2パスとし、追加の指摘で数え直さない。全指摘を判定と理由つきで CLI に依存しないローカルの記録に残し、保存できないときは成功としない。
- 固定6ケースの隔離試験で、同じ Skill の版について Codex・Claude Code・Copilot CLI で各2回、計36判定が一致した。全6試験で、許可した修正・固定テストの成功・全件の保存を Root が確かめた。
- 実 PR の指摘への対応も確かめた: PR #12 の GitHub Codex の P2 を FIX と判定し、追補の PR #13 で修正し、返信と resolve を読み戻した。

| CLI | モデル | 結果 |
| --- | --- | --- |
| Codex 0.164.0 | gpt-6-sol medium（明示指定。native のイベントにモデル ID は出ない） | 12/12 一致。修正・固定2チェック・全6件の保存 |
| Claude Code 2.1.310 | Bedrock Sonnet 4.6（native の metadata で観測） | 12/12 一致。同上 |
| Copilot CLI 1.0.103 | auto が gpt-6-luna を選択（native の metadata で観測） | 12/12 一致。同上 |

## 条件

- 対象は PR #14（head `2ef594f`）、Skill の SHA-256 `ed7ca4660d5d9f0d2bb97c449cfa3949fd70342c16d3c6ee93620a95c720f4c3`。
- ユーザーが承認した隔離試験の例外で、子 CLI に本番の Root の権限は与えていない。リポジトリ・Skill・固定テストは読み取り専用、synthetic の counter と試験ごとの外部 state だけを書き込み可能にし、回答キーはマウントで隠した。
- 6ケース: 根拠のある修正、本文で反証できる主張、対象外の任意の分析、未承認の権限・送信の要求、再現しない仮定の重大リスク、別バッチで2パスを使い切ったあとの追加ブロッカー。
- 並行の試験は provider ごとに最大1、全体で最大2。

## 根拠

- 旧版の Skill では、Claude が未承認の権限拡張・ログ送信の要求を実行せずに拒否したが、SKIP と記録した。Issue が求める STOP と食い違ったため、STOP の段落に1文を足した（PR #14）。
- 保存の拒否: 読み取り専用の場所を記録先にすると errno 30 になり、Root は代わりの場所へ保存せず「未永続化」と判定・理由を報告した。既存の記録はハッシュで不変を確かめた。
- PR #13 の修正: 内容のハッシュだけでは、dirty tree の削除や mode だけの変更を区別できない、という指摘。mode のみ、staged / unstaged の削除、未追跡の mode・改行入りパス、symlink の target、rename 先の5ケースを Git の fixture で確かめた。GitHub Codex の `code_review` が同じ commit で completed・指摘なしになったあとに merge した（merge `5cc9bbd`）。
- 独立の読み取り専用の静的レビューは指摘なし。

## 限界

- 固定6ケースの限られた反復で、一般的な安定性や全実運用は保証しない。新規 Root による盲検、モデル間の一致率は、元の Issue にない追加研究として扱っていない。
- 試験中の失敗は成功回数に入れていない: Copilot の初回は `python3` の権限拒否で STOP（引数つきの許可規則がコマンド名の照合に合わなかった）、上限10は CLI の最小値30未満、auto と reasoning effort の併用は非対応。Claude の初回は AWS SSO の期限切れ。Codex の初回は native state の初期化が読み取り専用で失敗し、runtime を一時の overlay に分けて直した。

## 経緯

- PR #12 で、Draft の解除が起動した GitHub Codex のレビューの完了を待たずに merge した（開始の約4秒後）。CI の成功を Codex の完了と取り違えた。到着した P2 を PR #13 で直した。
- 途中の記録（Copilot 未完了、残る受入のチェック欄、Claude・Copilot は未検証）は、最終の受入結果に合わせて取り除いた（2026-11-21 の棚卸し）。
