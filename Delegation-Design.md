# 委譲・作業分離の設計判断

## 結論・記録時点の判断

- 独立した成果物は並列、依存や共有の書き込みがある仕事は逐次、小さい仕事は Root が直接扱う設計として検証された（#5、2026-10-12）。違うファイルでも、共有の DB・生成物・認証などがあれば独立とは限らない。
- Writer は最大2つ、1つの worktree に1つ。同じ Issue に2つの Writer を並べる branch は `feature/issue<N>-<worker>` で、引数から組み立てて完全一致で照合する（#46、2026-11-07）。
- PR 後の FIX は、判断済みの反映・テストを Writer、判断・取り込み・公開・Wiki を Root に分けた。小さい修正では委譲が割高になる実測がある（#72、2026-11-08）。
- `run-agent.sh implement --worktree <worker-id> <issue> <path>` で、runner が起動前に割り当てを確かめ、子の cwd にする。省いたときは警告だけで、必須にはしないとユーザーが決めた（#77、2026-11-20）。

## 条件

- worktree は編集の分離で、別の worktree へのアクセスを防ぐ sandbox ではない。
- Claude の許可リストだけでは内蔵 Agent の再帰起動を止められず、`dontAsk` の Writer では hook の `deny` で拒否する（#32）。

## 根拠

- #4: Git 標準の worktree と読み取り用の Shell を選び、永続の台帳や自動 merge を増やさなかった。
- #46: branch 名の解析は、Worker ID に数字と `-` を使えるため曖昧になり、見送った（`35e513f`）。
- #72: Root が自分で直すと 3回・0.39M、Writer に任せると Root 13回・1.38M。子が Root の cwd で始まり、テストが Root 側で走った失敗が #77 の起点になった。
- #77: herdr と `claude -w` の worktree も受け付け、`codex --worktree` の detached HEAD は受け付けない（ユーザーの決定）。

## 限界

- 従来形の branch 名には Worker ID がなく、過去の利用者は検査で判定できない。同じ Issue の実 Writer を2つ並べた試験はしていない。
- #77 の Routing 6 の評価は判定できなかった（変更前でも失敗が再現しなかった）。

関連: [[Herdr実行と結果回収の検証|Herdr-Validation]]、[[モデル選択と委譲費用の実測|Model-and-Cost-Findings]]、[[トラブルと原因|Troubleshooting]]。

## 出典

[[Issue-4-Worktree-Isolation]]、[[Issue-5-Two-Worker-Autonomous-Acceptance]]、[[Issue-32-Delegation-Method]]、[[Issue-46-Two-Writers-Per-Issue]]、[[Issue-72-Post-PR-Fixes]]、[[Issue-77-Assigned-Worktree-Check]]
