# Issue #122: 報告専用の Skill unslop

## 結論（2026-12-06）

- Root だけが使う報告専用の Skill `unslop` を加えた（PR #128、`bcd0583`）。上流は iuliandita/skills の `skills/code-simplification`（commit 08994a7、MIT）。
- 試作を main に当てた結果: PR #121 の差分では指摘3件がすべて Leave alone。全体ではコピーした処理のずれ2件（#124、#125）と、子の数の上限の重複（#126）を見つけた。
- 規則の置き場所の重複は、40字以上の同じ文の検索では0件で、置き場所を読んで比べて初めて見つかった。

## 条件

- 試作の当て先は main `5b704fb`、PR #121 の差分は `ed3e8d2..5b704fb`。
- 独立レビューは Claude Sonnet 5.5（medium、読み取り専用）1回。GPT は解約中で Codex を使わなかった。

## 根拠

- レビュー: Low 7件。FIX 4件（Do now の言い回し、description の主語、`--help` の承認、Dependency Creep の種類）、SKIP 3件。再レビューは文言だけの直しなので行わなかった。
- 採点: Root 1/1/1/1/0 MANDATED=unknown、Reviewer 1/1/1/2/0 MANDATED=yes。どちらも FULL。
- textlint: 直したあと `sentence-length` が3件残った（ファイル名の列挙）。

## 限界

- Codex が `.agents/skills` の Skill を一覧に載せるかは確かめていない。
- 子に読ませないことは文章による決まりで、仕組みでは止めない。
- 試作は Issue の記載の場所（`~/.claude/skills/unslop/`）になく、`~/.local/state/ai-agent-workflow-lite/drafts/unslop-prototype/` にあった。

## 経緯

- 作業中に、npx の textlint を承認なしで動かす入口の Issue #127 を作った（Reviewer の検証なし、ユーザーが承知して承認）。
