# 委譲・作業分離の設計判断

## 結論・記録時点の判断

独立した成果物は並列、依存や共有する書込みがある仕事は逐次、小さい仕事はRootが直接扱う設計として検証された（2026-10-12）。違うファイルでも共有DB・生成物・認証等があれば独立とは限らない。

## 条件

worktreeによる分離は編集の分離であり、別worktreeへのアクセスを隔離するsandboxではない。#4当時の「1 Issue = 1 branch」は、#46の同一Issueに複数Writerを割り当てる設計で拡張された。

## 根拠

- #4: Git標準のworktreeと読取り用Shellを選び、専用の永続台帳や自動mergeを増やさなかった。
- #46（2026-11-07、`35e513f`）: `feature/issue<N>` と `feature/issue<N>-<worker>` を引数から組み立てて完全一致で照合。Worker ID・branch・実体パスの重複を拒否し、Issueの一致だけでは拒否しない。branch名の解析は数字・ハイフンで曖昧になるため見送った。
- #32（2026-11-05）: 文脈依存の短い読取りと、実装・独立レビュー等で委譲手段を使い分ける設計を記録。Claudeの許可リストだけでは内蔵Agentの再帰起動を止められず、hookの挙動を確認した。
- #72（2026-11-08）: 判断済みFIXの反映・テストと事実表はWriter、判断・取り込み・公開・Wikiの構成はRootという分担を記録。小さい修正では委譲が割高になる実測が得られた。

## 限界

従来形のbranch名にはWorker IDがなく、過去の利用者は検査で判定できない。同一Issueの実Writerを2つ並べた試験は#46では未実施。#5の並列E2Eは別Issueを使う限定演習である。

関連: [[Herdr実行と結果回収の検証|Herdr-Validation]]、[[モデル選択と委譲費用の実測|Model-and-Cost-Findings]]、[[トラブルと原因|Troubleshooting]]。

## 出典・経緯

記録を整理した日: 2026-11-08。以下は出典に記された時点の結果で、今回の再測定ではない。参照したWikiの版は `d5acd453b8a0d1ad856e529b22295f7d3e26313b`。

- [[Issue-4-Worktree-Isolation]]
- [[Issue-5-Two-Worker-Autonomous-Acceptance]]
- [[Issue-46-Two-Writers-Per-Issue]]
- [[Issue-32-Delegation-Method]]
- [[Issue-72-Post-PR-Fixes]]
