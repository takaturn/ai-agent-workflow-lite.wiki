# Issue #47: Wiki ノウハウの ctx 検索試験

## 結論・現在の値

- 判定結果: 合格（2026-11-07、ctx 2.4.1）。
- 3つの語句すべてで、期待したページが1位に出た。このページを書き直して取り込み直すと、古い内容は検索に出なくなった。
- 採否: 本格的に使うかは別の Issue で検討する（Issue #47 の仕様14）。
- 注意点: 試験用の `--data-root` を指定しても、`ctx import` が起動する daemon は手元のセッション履歴（Claude Code、Codex など）を自動で検出して取り込んだ。Wiki だけを取り込めたのは、空の `HOME` で実行したときだった。

## 条件

- ctx 2.4.1。公開の取り込み形式 `ctx-history-jsonl-v2` を使った（`ctx docs show custom-history-import-format`）。
- 取り込み先は、既存の索引とは別の試験用データ領域（`ctx --data-root <試験用ディレクトリ>`）。remote・server・cloud への同期は使っていない。
- 変換: Wiki の手元の clone（commit `5e00a9a`）の各ページを1つの session、各見出しの節を1つの event（本文を `payload.text`）にした JSONL。12ページ、101 event。変換スクリプトはリポジトリに置いていない。
- 検索は `ctx search --refresh off --format json`（既定の lexical 検索）。
- 語句と期待したページ（条件は試験の前にこのページに固定した。Wiki commit `5e00a9a`）:

| 語句 | 期待したページ | 結果 |
|---|---|---|
| `Luna High` | Issue-43-Model-Trial | 1位 |
| `dontAsk` | Issue-32-Delegation-Method | 1位 |
| `採点一致` | Issue-10-Review-Depth-Agreement | 1位 |

- 書き直しの確認: このページを結果の内容に書き直し、同じデータ領域へ同じパスで取り込み直した。新しい内容の語句 `判定結果` では、このページが2位に出て本文に一致した。書き直す前にだけあった状態の語句では、このページは12位に部分一致で出るだけで、本文に一致する結果はなかった。同じパスの取り込み直しで古い内容は置き換わり、データ領域の作り直しは要らなかった。

## 根拠

- Issue #47 の仕様11〜14。
- 1回目の試験では、`--data-root` だけを指定した。`ctx import` の完了直後は Wiki の12 session だけだったが、そのあと daemon が自動で起動し、手元の各 CLI のセッション履歴を同じデータ領域に取り込んだ（`ctx sources` に Claude Code、Codex など9つの source が出た）。この daemon を止め、データ領域を削除した。
- `CTX_DAEMON_ENABLED=false` 相当の設定では、`ctx import` が daemon を必要とするため失敗した。
- `HOME` と XDG の各ディレクトリを空のディレクトリに向けて実行すると、自動検出の対象がなくなり、`ctx status` の取り込み元は Custom だけになった。

## 限界

- 対象は Wiki の12ページ、語句は3つだけ。規模や意味検索（semantic）の性能は測っていない。
- lexical 検索は部分一致で広く当たる。どの語句でも、期待したページ以外に複数のページが下位に出た。
- 空の `HOME` による隔離は、試験の場での工夫であり、ctx が保証する方法かは確かめていない。
- ctx の取り込み形式は、互換性のない変更がありうる契約とされている（"This is a breaking contract"）。

## 経緯

- 2026-11-07: 試験の前に条件を固定した（Wiki commit `5e00a9a`）。
- 2026-11-07: 試験を行い、結果に書き直した。
