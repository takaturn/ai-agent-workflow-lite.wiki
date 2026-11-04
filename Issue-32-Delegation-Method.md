# Issue #32 委譲手段の選択と Agent hook

Issue #32 で、内蔵subagentと `orchestrate` のどちらを使うかの条件を `orchestrate` のSKILLに書き、Claude Code の `Agent` tool に PreToolUse hook を置いた。ここには実機で観測したことと、Codex の調査結果を記録する。

## 実機で観測したこと（Claude Code 2.1.316、2026-11-05）

- hook の入力の項目は `cwd`、`effort`、`hook_event_name`、`permission_mode`、`prompt_id`、`scratchpad_dir`、`session_id`、`tool_input`、`tool_name`、`tool_use_id`、`transcript_path`。tool名は `Agent`。Root の `permission_mode` は `auto` だった。
- `$CLAUDE_PROJECT_DIR` は hook の中で使える（Bash tool の環境には出てこない）。
- `.claude/settings.json` の変更は、実行中の session にも反映された。
- Root: `Explore` は確認なしで起動し、hook の `additionalContext` が届いた。`general-purpose` では確認画面が出て、hook の理由の文がそのまま表示された。
- `orchestrate` の Writer（`--permission-mode dontAsk`、許可リストに `Agent` なし）:
  - hook を入れる前の想定と違い、許可リストに `Agent` がなくても `Explore` は起動した。再帰的な委譲の禁止は、文書の上でしか守られていなかった。
  - hook の `ask` は拒否にならず、確認画面になって Writer が止まった。
  - `permission_mode` が `dontAsk` のときに `deny` を返すようにした後は、`Explore` も `general-purpose` も理由付きで拒否され、止まらなかった。
- Reader/Reviewer は `--safe-mode` と `--tools Read Glob Grep` で起動するため、hook の影響を受けない。

## Codex（codex-cli 0.166.0）

- `codex features list` で `multi_agent`（stable, true）と `hooks`（stable, true）を観測した。内蔵の委譲手段はある。
- PreToolUse hook が委譲のツールを捕捉できるかは **未確認**。今回は調べていない。
- そのため Codex では hook による確認は **未対応** とし、SKILL の条件を読む運用に留める。

## 残っていること

- 代表的な作業（調査、並行の実装、Reviewer）で、Root が手段の選択を確認せずに選び、理由を一言報告するかの確認。調査と Reviewer は #32 の作業中に行ったが、並行の実装は未確認。
- hook の時間切れを Claude Code がどう扱うかは未確認（内側の時間上限は設定の10秒より短くしてある）。
