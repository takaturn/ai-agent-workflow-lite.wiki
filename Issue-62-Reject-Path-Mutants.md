# Issue #62: 拒否処理の未検出変異への検出テスト

## 結論・現在の値（2026-11-08 確認）

- #40 で未検出だった変異6件のうち、穴の5件（push 先の URL の件数・不一致、無関係な履歴、`A..B..C` の範囲、dispatch 直前の policy 再確認、commit メタデータの NUL）は、既存のテストへの assert の追加で検出できるようになった（PR #69、commit `915530a`）。新規ケースは0件。
- event `cwd` の `is_absolute()` の変異は、同じ行の `resolve()` との比較で必ず拒否される同値の変異と判定し、テストを足していない。
- NUL を含む commit は、Git 2.47.3 では `git hash-object -t commit --literally -w` で作れる。`git commit-tree` と、`--literally` なしの `hash-object` は拒否する（fsck の `nulInCommit`）。
- 追加後の CI のテスト工程の合計は54秒、最長は policy-guard の10秒で、見直しのきっかけ（70秒・15秒）を下回った。

## 条件

- 変異は作業ツリーの複製に1つずつ当て、該当するテストファイルだけを実行した。

## 根拠

- 変異と FAIL した assert の対応表は PR #69 の本文にある（対象 SHA `915530a`）。
- URL の不一致は、同じ base OID を持つ別の bare repository を用意し、`policy-guard.py pre-push` へ `--remote-location` を直接渡して確かめた。実際の `git push` では Git が push URL を渡すため、名前と URL を食い違わせられない。

## 限界

- policy の再確認の変異は、偽の scanner が scan 中に `AGENTS.md` を書き換える形で確かめた。実際の競合プロセスによる変更は試していない。

## 経緯

- 2026-11-08: ページを作った。
