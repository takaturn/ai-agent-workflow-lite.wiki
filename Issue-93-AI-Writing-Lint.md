# Issue #93: 日本語の文章を textlint で検査する Root 用の Skill

## 結論・現在の値（2026-11-21）

- PR #96（2026-11-21 merge、`bc3bb41`）で、`ai-writing-lint` の Skill と `.agents/config/textlintrc.json` を足した。
- 同じ PR で、`AGENTS.md` に1行を足した。
- 使う版は次の3つで、実行は npx にした。依存はリポジトリに足していない。
  - textlint 15.8.0
  - `@textlint-ja/textlint-rule-preset-ai-writing` 1.7.0
  - `textlint-rule-preset-ja-technical-writing` 12.0.2
- 設定は ai-writing 1.7.0 の README の「推奨する組み合わせ」と同じ内容にした（v1.7.0 の tag の README で確かめた）。
- 実装の PR で、終わり方を3通り起こした。

| 終わり方 | 起こし方 | 結果 |
| --- | --- | --- |
| 指摘が出た | 太字とコロンの箇条書き、絵文字、誇張表現を含む文書 | exit 0、JSON に5件 |
| 指摘が出なかった | 平叙文だけの文書 | exit 0、JSON に0件 |
| textlint が異常終了した | 壊れた設定の写し | exit 1、JSON は書かれない |

## 条件

- `-f json -o <ファイル>` を付けて実行した。scratchpad の中に `mktemp -d` で作ったディレクトリから実行した。
- 取得は `npm_config_ignore_scripts=true` を付けて行った。npx の取得とローカルでの実行は、作業の始めにユーザーの承認を得た。

## 根拠

- JSON の `ruleId` の形は次のとおりだった。
  - ai-writing: `@textlint-ja/ai-writing/<ルール名>`
  - ja-technical-writing: `ja-technical-writing/<ルール名>`
- 観測したルール名は次の7つ。
  - ai-writing: `no-ai-list-formatting`、`no-ai-emphasis-patterns`、`no-ai-hype-expressions`、`ai-tech-writing-guideline`
  - ja-technical-writing: `no-mix-dearu-desumasu`、`ja-no-redundant-expression`、`sentence-length`
- `ai-tech-writing-guideline` は、設定で `severity: "info"` にしても severity 2 で出た。「まず最初に」と「することができます」を含む1文で、この項目が3件出た（文書全体の要約1件を含む）。
- この PR の日本語を検査した結果は次のとおり。
  - SKILL.md: `sentence-length` 1件を直した。境界の事例の表の引用への `no-ai-hype-expressions` 1件を対象外にした。
  - commit message: 0件。
  - PR 本文: `ja-no-redundant-expression` 1件と `sentence-length` 1件を直した。引用への `no-ai-hype-expressions` 2件を対象外にした。
- 独立レビュー（Herdr の Reviewer、claude-sonnet-5-5 medium、1回）の指摘は6件で、3件を直した。
  - 直した1件め: scratchpad そのものを作業ディレクトリにすると、後片付けで scratchpad ごと消える。この誤りは Issue の仕様の文から来た。
  - 直した2件め: `AGENTS.md` の行で、npx の実行に承認が要ることを書いていなかった。
  - 直した3件め: Routing 6 の対象外の理由を「領域が変わらない」とする必要があった（「規則の意味が変わらない」では当たらない）。
  - 対象外にした3件: 子へ読ませない規定が文だけであること、「すべて直す」と「助言」が並ぶこと、`AGENTS.md` の行の範囲の書き方。
  - 再レビューはしなかった。直した箇所は Reviewer の案どおりの2文だった。

## 限界

- 終わり方の「検査が動かなかった」（取得の失敗）は起こしていない。
- 指摘が0件でも、文章の質を確かめたことにはならない。推移的な依存は固定されない。
- この Skill を Root が実際の作業で読み、検査するかは、merge 後の運用で確かめていない。

## 経緯

- PR の Codex の自動レビューの指摘4件（P2）を `6828320` で直した。commit message の検査の順、追跡していないファイルのコメント、作業ディレクトリの作り方、パスの引用符の4件。
- 作業中に main が進み（PR #92）、push の前に rebase した。rebase の後も既存のテストはすべて通った。
- Routing 6 の評価は行わなかった。Skill が新しい権限を足さず、`orchestrate` の Routing 6 の領域の意味を変えないため。
