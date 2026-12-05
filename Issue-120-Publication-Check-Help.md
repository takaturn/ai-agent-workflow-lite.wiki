# Issue #120: publication-check.py --help でエラーではなく使い方を出す

## 結論・現在の値（2026-12-06）

- `publication-check.py` は、`--` より前の引数が `-h` か `--help` を含むなら、使い方を出して終了コード 0 で終える（PR #121、2026-12-06 に merge、merge commit `5b704fb`）。検査と公開はしない。`--` のあとの `-h`／`--help` は、公開するコマンドの引数のままである。
- 使い方の最後に、`python3 .agents/scripts/publication-check.py prepare ... -- <コマンド>` の例を置いた。
- 修正の前は、このリポジトリの Claude Code のセッション記録で、`--help` の実行が18のセッションで計18回エラーになっていた。`--` を忘れた誤用は0回だった（2026-12-06、起票者がリポジトリの外の記録を数えた）。

## 条件

- `--help -- <コマンド>` のように `--` を付ければ、修正の前でも使い方は出ていた。止まっていたのは `--` のない呼び出しだけである。
- `--he` のような省略形は対象外とした。`--` がなければ、今までどおりエラーになる。

## 根拠

- 使い方の経路は、方針の確認・検査記録・コマンドの実行より前に終わる。
- 新しいテスト `test_help_before_separator` は 38件の中で成功した。`publication-check.py` だけを `ed3e8d2` に戻すと、10件の subTest が失敗した。
- review-depth-router の判定は FULL / PROVISIONAL（`MANDATED_REVIEW` が yes、`SECURITY_GATE` が unknown）。独立した Reviewer（claude standard）は、`SECURITY_GATE` は弱まっていないとした。手順は終了コードだけに頼らず、読み戻しで確かめている。
- Reviewer は、Issue の下書きと実装に1回ずつ起動した。下書きの指摘は10件（FIX 8、SKIP 2）、実装の指摘は6件（FIX 5、SKIP 1）だった。

## 限界

- 実装の指摘を直したあとの再レビューはしていない。直したのは、テスト・使い方の文・同じ意味の終了の経路である。
- Reviewer に review-depth-router の採点を頼まなかったので、Issue #10 の採点の一致の記録では集計から外した。

## 経緯

- 最初の修正案の使い方の例は `publication-check.py prepare ...` で始まっていた。そのまま写すと hook の `is_gate`（`python*` で始まる形）に合わず止まる、と Reviewer が指摘し、直した。
- Issue #109 の PR に混ぜる案もあったが、`publication-check.py` は `MANDATED_REVIEW` の対象なので、別の Issue と PR にした（ユーザーの判断）。
- argparse の `nargs=argparse.REMAINDER` でコマンドを受ける書き方は採らなかった。`--` を必須にする今の作りを変えず、最小の変更にした（ユーザーの判断）。
