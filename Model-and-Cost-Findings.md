# モデル選択と委譲費用の実測

## 結論・記録時点の結果

#43（2026-11-07）はstandardの開発・レビューを試し、開発にHaiku highとLuna high、レビューにSonnet mediumとSol mediumを採用した。小さな1タスクと少数試行での採用判断であり、品質同等性や従来構成よりの費用改善を証明していない。

| 開発構成 | 試行 | 所要時間 | 費用の記録 |
|---|---:|---|---|
| Terra medium | 2 | 20秒・18秒 | API換算 $0.0247・$0.0080 |
| Luna high | 2 | 31秒・36秒 | API換算 $0.0043・$0.0047 |
| Luna max | 2 | 84秒・48秒 | API換算 $0.0071・$0.0045 |
| Haiku high | 1 | 17秒 | CLI算出 $0.0119 |

Sonnet mediumのレビューは25秒・CLI算出$0.0522、Sol mediumは18秒・費用unavailable。両者とも仕込んだ欠陥を検出したが、Solは重大度を低めに付けた。

## 条件

#43で測定したモデルIDは、Terra=`gpt-6.1-terra`、Luna=`gpt-6-luna`、Haiku=`claude-haiku-5-5`、Sonnet=`claude-sonnet-5-5`、Sol=`gpt-6.1-sol`。表とレビュー結果の系列名はこの版を指す。#11のクロスCLI試験で用いたSonnet 4.6とは別の試験である。

開発の受入はword_frequenciesの7テストと許可1ファイルへの変更。レビューはパス境界の既知欠陥を持つ同一diff。時間はPane作成から回収まで。Codexの費用は当時のAPI単価による参考換算で、請求額ではない。ClaudeとCodexはキャッシュの数え方が違う。

## 小規模FIXでの委譲費用

#72（2026-11-08）はPR #66の指摘2件・追加20行をHaiku Writerへ任せた1ケース1回を測った。Rootは13呼出し・入力1.38M、Writerは入力約0.58M・出力9k・約$0.025。Root自身で直した履歴では3呼出し・入力0.39Mだった。Root入力は約3.5倍となった。

13回にはcwd誤りの調査・集計2〜3回を含む。これを根拠にWriter一往復の目安を約10呼出しとした経緯があるが、一般的な損益分岐を実測したものではない。

## 根拠

#43のrunnerは`5ae9bf7`。トークンはCodexのtotal_token_usage、Claudeのcost-stateから集計した。Claudeは終了後の再集計で値を確認。#72は`b18c4f9`で実測とcwdの教訓を反映した。

## 限界

light/deepは#43で未試験。model可用性・価格・設定の現在値は今回未確認。#72の比較は同時の無作為実験ではなく過去履歴との比較で、委譲が得になる大規模ケースは未実測。

## 出典

[[Issue-43-Model-Trial]]、[[Issue-72-Post-PR-Fixes]]
