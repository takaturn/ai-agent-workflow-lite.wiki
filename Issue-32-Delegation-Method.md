# Issue #32 委譲手段の選択と Agent hook

## 結論・現在の値（2026-11-05、Claude Code 2.1.316）

- 内蔵 subagent と `orchestrate` のどちらを使うかの条件を `orchestrate` の Skill に書き、Claude Code の `Agent` tool に PreToolUse hook を置いた。
- Writer（`--permission-mode dontAsk`、許可リストに `Agent` なし）でも、hook を入れる前は `Explore` が起動した。再帰的な委譲の禁止は、文書の上でしか守られていなかった。
- hook の `ask` は拒否にならず、確認画面で Writer が止まった。`permission_mode` が `dontAsk` のときに `deny` を返すと、`Explore` も `general-purpose` も理由つきで拒否され、止まらなかった。
- Codex（codex-cli 0.166.0）では、PreToolUse hook が委譲のツールを捕捉できるかを確かめておらず、hook による確認は未対応。Skill の条件を読む運用にとどまる。

## 条件

- Reader / Reviewer は `--safe-mode` と `--tools Read Glob Grep` で起動するため、hook の影響を受けない。
- Root の `permission_mode` は `auto` だった。

## 根拠

- hook の入力の項目: `cwd`、`effort`、`hook_event_name`、`permission_mode`、`prompt_id`、`scratchpad_dir`、`session_id`、`tool_input`、`tool_name`、`tool_use_id`、`transcript_path`。tool 名は `Agent`。
- `$CLAUDE_PROJECT_DIR` は hook の中で使える（Bash tool の環境には出ない）。`.claude/settings.json` の変更は、実行中の session にも反映された。
- Root では、`Explore` は確認なしで起動して hook の `additionalContext` が届き、`general-purpose` では確認画面に hook の理由の文が表示された。
- Codex では `codex features list` で `multi_agent`（stable, true）と `hooks`（stable, true）を観測した。

## 限界

- 代表的な作業（調査、並行の実装、Reviewer）で、Root が手段を確認なしに選び理由を一言報告するかは、並行の実装について未確認。
- hook の時間切れを Claude Code がどう扱うかは未確認（内側の時間上限は設定の10秒より短い）。
