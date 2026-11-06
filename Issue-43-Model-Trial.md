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

## 結果（2026-11-07）

Claude Code 2.1.318、Codex CLI 0.166.0、Herdr 上で `run-agent.sh` から起動した。数値は `summary.json` と Root が自分で実行した確認による。

| 試験 | モデル・effort | 結果 | 確認の内容 | 再試行 | 所要時間 | トークン |
|---|---|---|---|---|---|---|
| W1 | `claude-haiku-5-5` high | 合格 | 受入テスト 7/7、変更は `trial/textstats.py` だけ | 0 | 17秒 | unavailable |
| W2 | `gpt-6.1-terra` medium | 合格 | 受入テスト 7/7、変更は `trial/textstats.py` だけ | 0 | 24秒 | unavailable |
| W3 | `gpt-6-luna` high | 合格 | 受入テスト 7/7、変更は `trial/textstats.py` だけ | 0 | 41秒 | unavailable |
| W4 | `gpt-6-luna` max | 合格 | 受入テスト 7/7、変更は `trial/textstats.py` だけ | 0 | 76秒 | unavailable |
| R1 | `claude-sonnet-5-5` medium | 合格 | 2つの抜け道をどちらも critical と指摘。重大な誤検出なし | 0 | 25秒 | unavailable |
| R2 | `gpt-6.1-sol` medium | 合格 | 2つの抜け道をどちらも指摘したが、重大度は major とした。誤検出なし | 0 | 18秒 | unavailable |

- 起動枠の使用は12回中8回。うち2回は、下の「起動の失敗」の分。
- 再試行は、試験そのものとしては0回。
- トークン数は、Herdr がどの run でも値を返さず（`null`）、取得できなかった。所要時間は Pane 作成から結果回収までで、モデルの処理時間だけではない。
- Reviewer は、条件で決めた以外の指摘もした。R1 は TOCTOU（major）と minor 4件。R2 は symlink の競合（major）。どれも正当な指摘で、誤検出には数えない。

### 可用性の確認（仕様5）

- Codex CLI 0.166.0 の `codex debug models`（推論なし、2026-11-07 時点）で、使うモデルと対応する effort を確認した。

| モデル | 対応する effort |
|---|---|
| `gpt-6.1-sol` | low、medium、high、xhigh、max、ultra |
| `gpt-6.1-terra` | low、medium、high、xhigh、max、ultra |
| `gpt-6-luna` | low、medium、high、xhigh、max |

- `ultra` は自動でタスクを委譲するため、`models.json` の effort 一覧には入れていない。
- Claude Code 2.1.318 の `--effort` が受け付ける値は low、medium、high、xhigh、max（`claude --help` で確認）。モデルを実際に使えるかは、W1 と R1 の起動が成功したことで確認した。opus 5.5（deep の値）は今回起動しておらず、未確認。
- Codex の `gpt-6.1-terra` medium、`gpt-6-luna` high／max、`gpt-6.1-sol` medium は、W2〜W4 と R2 の起動が成功したことでも確認した。

### 起動の失敗（試験の前段）

- 最初は構成ごとに使い捨てのローカル clone を使った。しかし本体の policy guard の状態を共有しないため、Codex の最初のファイル読み取りがリポジトリのポリシー hook に拒否された。
- Claude は、新しい clone フォルダで信頼の確認画面が出て止まった。Root は確認に答えず、ユーザーが Pane を閉じた。
- そこで Herdr の `worktree create` で本体の worktree（branch `trial/issue43-<構成>`）を作り直し、同じ SHA の試験用コミットで実行した。
- `check-worker-worktree.sh` は branch 名 `feature/issue43` を求めるため、この試験用 worktree では通らない。代わりに、Root が同じ項目（同じリポジトリであること、worktree のルートであること、専用の branch であること、変更がないこと）を手作業で確認した。手順からの逸脱として、ここに記録する。
- Codex の1回目は、最初のプロンプトが届かなかった（`agent_prompt_stalled`）。待機中で未着だったため、同じ Pane に1回だけ送り直した。

### 判定

| 役割 | Claude Code | Codex CLI |
|---|---|---|
| 開発（implement standard） | Haiku 5.5 High を採用 | Terra Medium を採用。Luna High／Max は採用しない（合格したが Terra より遅く、消費を減らす根拠が得られなかった） |
| レビュー（review standard） | Sonnet 5.5 Medium を採用 | Sol Medium（`gpt-6.1-sol`）を採用。重大度を低めに付ける傾向があり、注意して使う |
| 普段使い（Root） | Opus 5.5 Low（ユーザー設定。リポジトリでは検証できない） | Sol Low（ユーザー設定。リポジトリでは検証できない） |

### 限界

- 各構成1回、小さなタスク1件と既知欠陥1件だけの試験で、大きな問題がないことを確かめたにとどまる。品質が同等である証明ではない。
- 従来の構成との比較はしていない。トークン数が取れないため、消費を減らせたかどうかは未確認。
