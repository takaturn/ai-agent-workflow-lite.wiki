# テスト・CI・拒否処理の検証

## 結論・記録時点の結果

#40（2026-11-07）はCIをguards・herdr・step-timesへ分割し、最長ジョブ38秒、準備を除くテスト工程合計87→58秒を記録した。分割前の1ジョブは約97秒だった。#62の追加assert後は合計54秒、最長工程10秒、#85でpolicy guardを削除した後は合計57秒だった。測定runが違うため、同一状態の数値として比べられない。

#74（2026-12-06）: 変更前の直近10 run（main `0d1855e` まで）では、全ジョブの合計が65〜78秒で、10回中6回が70秒を超えた。ジョブごとのテスト工程の合計はguards 26〜40秒、herdr 32〜41秒だった。main の40 runで見ると、Mocked Herdrは#71（PR #73）で10→15秒、Publication gateは#106（PR #107）で3→12秒、eval-runは#95（PR #100）で新設約10秒に増えた。PR #129で5か所を縮め、1 runでguards 22秒、herdr 35秒、eval 8秒（合計65秒）になった。見直しのきっかけは「1ジョブのテスト工程合計50秒・1工程20秒」に変えた。

## 条件

GitHub ubuntu-latest上の測定。見直しの目安はどれも仮の値で、超過してもCIは失敗しない。PR #129の時間は1 runだけの測定で、runごとに数秒ぶれる。guardsとherdrは並列に走るため、ジョブをまたいだ合計はCIの待ち時間を表さない。

## 根拠

- #40: PR #61、head `4ca35e0`、merge `bce22df`。unittest65件と実行subTest20件が前後で一致。変異17件のうち16件は検出集合が一致し、残る再試行回数の変異は新テストだけが検出した。
- #40で旧新とも未検出だった6変異は、1件が同値、5件が穴と判断された。
- #62: PR #69、`915530a`。URL件数・不一致、無関係履歴、範囲構文、dispatch直前のpolicy再確認、commitメタデータNULに関する5変異を既存ケースへのassert追加で検出した。新規ケースは0。policy guard側のassertは#85でテストごと削除され、publication-check側は残る。
- #74（PR #129、`4fd096f`）: ローカルの時間は、delegation hook 7.4→5.1秒（偽hookを並行させ、各偽hookが動いた記録をassert）、`test-runner.sh` 12.0→9.6秒（承認を1回作って複製）、`test-publication-check.py` 16.3→9.8秒（hookケース95件の並列化と、`LintGateTest` が `PublicationTest` の14件を継承で再実行するのをやめた）。3と4は規則5の対象で、ユーザーが明示承認した。ケース一覧は38→24件、subTest 105→100件で、減ったのは継承の再実行分だけ。`lintgate.py` の変異4件をnpx・ghのないPATHで比べ、「ghがPATHにあると本文のないコマンドのpublishを拒否する」変異だけが継承の再実行でしか検出されていなかったので、`LintGateTest` にassertを足した。fixtureを壊した版（偽hookのディレクトリ共有、承認状態の共有、hook結果の順序入れ替え）はどれもFAILした。
- cwdの絶対パス判定の変異は、同じ行のresolve比較で拒否される同値変異と判断された。
- Git 2.47.3ではNUL入りcommitを`hash-object -t commit --literally -w`で作れた。commit-treeや通常のhash-objectは拒否した。

## 限界

変異の検出は実装の正しさ全体を証明しない。#71で増えた約5秒のうち約3.5秒の原因と、eval-run・finish-agentのケースごとの内訳は未調査（#74）。policy再確認は偽scannerが途中でファイルを書き換えるfixtureで検証し、実競合プロセスでは未試験。偽scannerと複製元の環境を共有する変異は#40のテストで未検出だった。

## 出典

[[Issue-40-Test-Accretion]]、[[Issue-62-Reject-Path-Mutants]]、[[Issue-85-Policy-Guard-Removal]]、Issue #74 / PR #129
