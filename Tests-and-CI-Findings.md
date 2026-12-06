# テスト・CI・拒否処理の検証

## 結論・記録時点の結果

#40（2026-11-07）はCIをguards・herdr・step-timesへ分割し、最長ジョブ38秒、準備を除くテスト工程合計87→58秒を記録した。分割前の1ジョブは約97秒だった。#62の追加assert後は合計54秒、最長工程10秒、#85でpolicy guardを削除した後は合計57秒だった。測定runが違うため、同一状態の数値として比べられない。

#74（2026-12-06、直近10 run、main `0d1855e` まで）: 全ジョブの合計は65〜78秒で、10回中6回が70秒を超えた。ジョブごとのテスト工程の合計はguards 26〜40秒、herdr 32〜41秒、ジョブの実時間は30〜46秒だった。長い工程はMocked Herdr integration（`test-runner.sh`、平均13.8秒、11〜17秒）とPublication gate（平均13.4秒、10〜16秒）、Evaluation trial runner（平均9.6秒）。見直しのきっかけを「1ジョブのテスト工程合計50秒・1工程20秒」に変えた（PR #129、ユーザーが案Aを選んだ）。

## 条件

GitHub ubuntu-latest上の測定。見直しの目安はどれも仮の値で、超過してもCIは失敗しない。guardsとherdrは並列に走るため、ジョブをまたいだ合計はCIの待ち時間を表さない。

## 根拠

- #40: PR #61、head `4ca35e0`、merge `bce22df`。unittest65件と実行subTest20件が前後で一致。変異17件のうち16件は検出集合が一致し、残る再試行回数の変異は新テストだけが検出した。
- #40で旧新とも未検出だった6変異は、1件が同値、5件が穴と判断された。
- #62: PR #69、`915530a`。URL件数・不一致、無関係履歴、範囲構文、dispatch直前のpolicy再確認、commitメタデータNULに関する5変異を既存ケースへのassert追加で検出した。新規ケースは0。policy guard側のassertは#85でテストごと削除され、publication-check側は残る。
- #74: `test-runner.sh` はローカルで12秒、sleepなどの待ちはなくCPUで時間を使う。`test-publication-check.py` では `LintGateTest` が `PublicationTest` を継承し、14件を偽npx・ghの下でもう一度実行する（#106の `8b3edbe` から、ローカルで約3.3秒）。外すとassertが減り、`tests/README.md` の規則5に当たるため、候補から外した。#71で増えた分はIssueの記録で約3秒、その後#77・#95・#106でも増えた。
- cwdの絶対パス判定の変異は、同じ行のresolve比較で拒否される同値変異と判断された。
- Git 2.47.3ではNUL入りcommitを`hash-object -t commit --literally -w`で作れた。commit-treeや通常のhash-objectは拒否した。

## 限界

変異の検出は実装の正しさ全体を証明しない。policy再確認は偽scannerが途中でファイルを書き換えるfixtureで検証し、実競合プロセスでは未試験。偽scannerと複製元の環境を共有する変異は#40のテストで未検出だった。

## 出典

[[Issue-40-Test-Accretion]]、[[Issue-62-Reject-Path-Mutants]]、[[Issue-85-Policy-Guard-Removal]]、Issue #74 / PR #129
