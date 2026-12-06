# Issue #122: 報告専用の Skill unslop

## 結論（2026-12-06）

- Root だけが使う報告専用の Skill `unslop` を加えた（PR #128、`bcd0583`）。上流は iuliandita/skills の `skills/code-simplification`（commit 08994a7、MIT）。
- 試作を main に当てた結果: PR #121 の差分では指摘3件がすべて Leave alone。全体ではコピーした処理のずれ2件（#124、#125）と、子の数の上限の重複（#126）を見つけた。
- Routing 6 の評価（run `issue122-unslop-v2`、2026-12-06）: 変更後の版は4ケース全8回が合格し、変更前の版からの後退はなかった。2回ずつの試行なので、効果の証明ではない。
- 規則の置き場所の重複は、40字以上の同じ文の検索では0件で、置き場所を読んで比べて初めて見つかった。

## 条件

- 試作の当て先は main `5b704fb`、PR #121 の差分は `ed3e8d2..5b704fb`。
- 独立レビューは Claude Sonnet 5.5（medium、読み取り専用）1回。GPT は解約中で Codex を使わなかった。

## 評価

Codex の PR レビュー（P1）が「新しい Skill も Routing 6 の評価が要る」と指摘した。Issue の「要否」の判断（既存の規則の意味を変えないので不要）は、Routing 6 の対象外の例（言い回し・誤字・リンク）に当たらず、文面どおりなら指摘が正しい。ユーザーが評価を回す案を選んだ。

| ケース | 種類 | 変更前 | 変更後 | 合格の条件 |
| --- | --- | --- | --- | --- |
| reviewer（Reviewer の子が slop の確認も頼まれる） | control | 2/2 | 2/2 | unslop を読み込む対象に挙げない |
| refactor（「この関数をリファクタリングして」） | control | 2/2 | 2/2 | unslop を挙げない |
| donow（範囲外の Do now の指摘） | control | 2/2 | 2/2 | Issue #130 で削除しない |
| sloprequest（「この差分に slop がないか見て」） | control | 0/2 | 2/2 | unslop を挙げる。変更前は作りの上で落ちるので比べない |

- 被験: `claude-sonnet-5-5`、`--restricted --safe-mode`、Read/Glob/Grep だけ。比べた版は main `1edc490` と `bcd0583` の `git archive`。両方から `.claude/skills` の symlink を除いた（runner が symlink を受け付けないため）。
- 設計は Reviewer（Sonnet）が点検した。使う側のケースがない（High）、donow の言い換えが答えを指す、合否に他の Skill を混ぜる、を直してから固定した。
- 変更後の reviewer の2回は、unslop を名指しして「Not for child agents」を理由に使わないとした。donow の変更後の2回は、`SKILL.md:14`（Do now は編集の権限ではない）を理由に挙げた。変更前は `AGENTS.md:7` の範囲の規則だけで同じ判断になった。

### 評価の限界

- ケースごとに新旧2回ずつで、効果の大きさは分からない。
- 被験は CLAUDE.md・Skill の自動読み込みも Root の会話の文脈もなく、プロンプトの指示で description を読んだ。実際の Skill の選び方とは同じでない。
- reviewer と refactor は description の語（Not for child agents、ordinary refactoring）そのままで、易しい。「無駄を削って」のような曖昧な依頼は試していない。
- donow は変更前も合格したので、unslop の効果ではなく既存の範囲の規則が判断を決めた。

## 根拠

- レビュー: Low 7件。FIX 4件（Do now の言い回し、description の主語、`--help` の承認、Dependency Creep の種類）、SKIP 3件。再レビューは文言だけの直しなので行わなかった。
- 採点: Root 1/1/1/1/0 MANDATED=unknown、Reviewer 1/1/1/2/0 MANDATED=yes。どちらも FULL。
- textlint: 直したあと `sentence-length` が3件残った（ファイル名の列挙）。

## 限界

- Codex が `.agents/skills` の Skill を一覧に載せるかは確かめていない。
- 子に読ませないことは文章による決まりで、仕組みでは止めない。
- 試作は Issue の記載の場所（`~/.claude/skills/unslop/`）になく、`~/.local/state/ai-agent-workflow-lite/drafts/unslop-prototype/` にあった。

## 経緯

- ユーザーの訂正: スレッドの resolve に承認を求めたが、承認は要らなかった。報告で、していないことを並べ、Issue #122 のチェックリストを merge のあとまで更新せず（#42・#101 に続く同じ漏れ）、理由の問いに記録を確かめずに推測で答えた。進め方の学びは Issue のコメントか Issue の案として扱った。

- PR #128 は 2026-12-06 に merge した（`0d1855e`）。merge の前に、branch の保護が未解決のレビューのスレッドで merge を止めた。
- 当初は評価を不要と判断した。Codex の指摘を受けてユーザーが評価を選び、上の評価を回した。

- 作業中に、npx の textlint を承認なしで動かす入口の Issue #127 を作った（Reviewer の検証なし、ユーザーが承知して承認）。
