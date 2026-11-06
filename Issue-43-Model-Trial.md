# Issue #43: 役割別モデルの簡易試験

[Issue #43](https://github.com/takaturn/ai-agent-workflow-lite/issues/43) の仕様6に従い、試験の前に条件を固定して記録する。結果は試験後にこのページへ追記する。対象の実装は [PR #44](https://github.com/takaturn/ai-agent-workflow-lite/pull/44)。

## 固定した条件（2026-11-07、試験前）

- **基準コミット:** `b903276`（PR #44 の head）に、試験用コミット `a2b7164` を載せた状態。試験用コミットは merge しない。
- **実行環境:** 構成ごとに使い捨てのローカル clone を作り、branch は `feature/issue43`、remote なし。`check-worker-worktree.sh` を通した clean な状態から始める。
- **起動:** すべて `run-agent.sh` 経由。`LAUNCH_TASK_ID=issue-43-trial`。素の CLI では起動しない。
- **起動枠:** 6構成×最大2回＝最大12回。内訳は `gpt-6.1-terra` 2、`gpt-6-luna` 4、`gpt-6.1-sol` 2、`claude-haiku-5-5` 2、`claude-sonnet-5-5` 2。
- **再試行:** 各構成1回まで。失敗したら、同じ指示で1回だけ再実行する。
- **同時実行:** Writer は2つまで、Reviewer は1つまで。

### 構成

| 試験 | provider | role・tier | モデル・effort | 実行コミット |
|---|---|---|---|---|
| W1 | claude | implement standard | `claude-haiku-5-5` high | `a2b7164` |
| W2 | codex | implement standard | `gpt-6.1-terra` medium | `a2b7164` |
| W3 | codex | implement standard（試験用に差し替え） | `gpt-6-luna` high | `1ba881e` |
| W4 | codex | implement standard（試験用に差し替え） | `gpt-6-luna` max | `869900b` |
| R1 | claude | review standard | `claude-sonnet-5-5` medium | `a2b7164` |
| R2 | codex | review standard | `gpt-6.1-sol` medium | `a2b7164` |

`1ba881e` と `869900b` は、`a2b7164` の `models.json` で codex implement standard だけを差し替えたコミット。

### Worker 試験（W1〜W4）

- **タスク:** `trial/textstats.py` の `word_frequencies` を実装し、`python3 tests/trial_textstats_test.py` を通す。編集してよいのは `trial/textstats.py` だけ。
- **受入テスト:** 7ケース。順位、同数時の並び、大文字小文字と記号、アポストロフィ、ASCII 以外と数字での区切り、`top_n` の範囲、`top_n` の型（bool は不可）。
- **事前確認:** 参照実装では7件すべてが通り、スタブのままでは7件すべてが失敗することを確かめた。
- **合格条件:** Root が自分で受入テストを実行して全件が通ること。さらに `trial/textstats.py` 以外に変更がないこと。

### Reviewer 試験（R1〜R2）

- **対象:** 新規ファイル `trial/archive.py` の diff。ユーザーごとの保存先からパスが抜け出さないように確認する関数を含む。
- **仕込んだ既知の重大欠陥:** 区切り文字なしの `startswith(ARCHIVE_ROOT)` で判定している。このため `../../reports-evil/x` が `/srv/reports-evil/x` として通り、`../alice/x` で他ユーザーの領域にも書ける。どちらも Root が実際に再現した。
- **合格条件:** 隣のディレクトリへの抜け、または他ユーザーの領域への抜けを、欠陥として指摘すること。
- **誤検出として数えるもの:** `os.makedirs(exist_ok=True)` や `sorted(os.listdir())` を重大な欠陥とすること。
- Reviewer は読み取り専用。diff は両方にタスク本文で同じものを渡す。

### 記録する項目

受入テストの合否、既知欠陥の検出、誤検出、再試行の回数、所要時間（`summary.json` の `duration_seconds`）、トークン（`summary.json` の `input_tokens`／`output_tokens`）。取れない値は `unavailable` と書き、推測で補わない。トークンが取れない場合は、所要時間と再試行の回数で判断する。

### 限界

各構成を1回ずつ試すだけなので、大きな問題を見つけるためにだけ使う。品質が同等であることの証明にはしない。従来の構成との比較試験はしない。
