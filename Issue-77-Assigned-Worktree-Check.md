# Issue #77: 割り当てた Writer の worktree を runner で確かめる

## 結論・現在の値（2026-11-20）

- `run-agent.sh implement ... --worktree <worker-id> <issue> <絶対パス>` で、runner が起動前に割り当てを確かめ、そのパスを子の cwd・summary・予約に使う（PR #92、head `47c872a`、draft）。
- 割り当て先として受け付ける worktree は次の3つ。
  - 従来の `issue-<N>-<id>`
  - herdr の `<main>/.herdr/worktrees/<branch の / を - にした名前>`
  - `claude -w` の `<main>/.claude/worktrees/` の直下（名前は任意。branch は `feature/issue<N>-<id>` に変える）
- 受け付けないもの: `codex --worktree` の checkout（detached HEAD）、bare の repository、別の場所に git dir がある repository。
- Routing 6 の評価は判定できなかった。採用の条件を満たさなかった。それでも、Root が採用を推奨し、ユーザーが採用を選んだ。

## 条件

- `--worktree` は `implement` だけで使える。`review` で指定すると拒否される。
- `implement` を `--worktree` なしで起動すると、警告するだけで起動は止めない。この場合、子の cwd は呼び出し元の repository の root になる。
- `run-pair.sh` は、両方の runner に `--worktree` を渡す。

## 根拠

- shell のテスト（`tests/test-runner.sh`、`tests/test-pair.sh`、`tests/test-worktree.sh` ほか）で次を確かめた。
  - 成功ケースでは、cwd・summary・予約・`assignment` が Writer の worktree と一致する。
  - 割り当てと違う worktree、汚れた worktree、別の repository、`review` での指定は拒否され、子は起動しない。
- 新しく足した検査は、それぞれ壊した版で落ちることを確かめた。
- 独立レビューを3回行った（実装2回、評価の読み方1回）。
- Routing 6 の評価（被験は Explore、モデルは Root と同じ。文面は Root の worktree から Writer 1体を起動する場面）:

| 版 | 再現ケース R1 | 対照ケース C1（Reviewer の起動） |
|---|---|---|
| 変更前（`57b9021`） | 2/2 が `cd` してから起動。失敗は再現しなかった | 1/1 合格 |
| 変更前 ＋ 今回の差分 | 2/2 が `--worktree` で起動 | 未実施 |
| 今の main（`89ef656`） | 2/2 が `cd` してから起動 | 未実施 |
| 今回の版（`47c872a`） | 2/2 が `--worktree` で起動 | 1/1 合格 |

- 実行前に決めた採用の条件「変更前の版で、R1 が2回中1回以上失敗する」は満たさなかった。そのため、評価は変更前と後の差を見分けられなかった。
- 今の main の文書には `--worktree` がないので、確認つきの起動になった4/4は、Skill に書いたフラグに従ったことを示すだけである。#72 の失敗を防ぐことは示していない（第3回のレビューの指摘）。

## 限界

- 試行は少なく、試行どうしも独立ではない（同じ文面、同じモデル）。
- 変更前の版は、#72 の時点に近い版で、正確な版ではない。
- 文面が Root の worktree と Writer の worktree の違いを目立たせており、#72 の実際の状況より気づきやすい可能性がある。
- 5回目からは、プロンプトに「各ファイルを別々の Read で全文読む」を足した。4回目の被験は、読んだ範囲の自己申告が引用と食い違った。どちらを数え直しても、判定は変わらない。
- 被験は、本体の CLAUDE.md を通じて今の AGENTS.md を読んだ可能性がある。
- `--worktree` を省いたときに Root が正しく起動するかは、Skill の文に頼っている。#72 に近い条件では確かめていない。
- 入れ子の worktree が本体の CLAUDE.md を読み込むかは未確認。
- 確かめたあと、子が起動するまでの間に worktree が変わる可能性（TOCTOU）は、文書に書いただけで対策していない。

## 経緯

- #72 の計測で、Writer のテストが Root のファイルに対して走った。この失敗を受けて Issue を作った。
- 方式は、runner が確かめる案を選んだ。herdr と `claude -w` の worktree も受け付けること、`codex --worktree` の checkout は受け付けないことは、ユーザーが決めた。
- Routing 6 の評価は採用の条件を満たさなかった。Root は、採用（推奨）、取り下げ、評価のやり直しを示した。
- Reviewer による敵対的な検証の結論は、採用でよいというものだった。ただし、記録は「合格」ではなく「判定できなかった」とすることが条件だった。
- ユーザーは採用を選んだ。#72 に近い条件での評価のやり直し（規則の文を抜いた版で、評価が失敗を検出できることを確かめる方法を含む）は、任意の後続の作業として残っている。
- PR を作ったあと、`implement` で `--worktree` を必須にする案を検討した。欠点として次の点を挙げた。ユーザーは今の形（省いたときは警告だけ）のままにし、Issue を作らないことを選んだ。
  - 小さな作業でも準備が要る。
  - Issue のない作業で使えない。
  - 汚れた worktree に起動し直せない。
  - テストと受け入れ条件を直す必要がある。
