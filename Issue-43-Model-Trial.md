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

### Luna High／Max を保留にした理由

- 受入テストには合格した。所要時間とトークン合計は Terra Medium より多かった（1.25倍・1.59倍）。
- ただし、トークンの取得方法を試験前に決めていなかった。また単価を確認していないため、費用では比べられていない。各構成1回だけの試験でもある。
- 判定に必要な根拠が足りないため、仕様8に従い「保留」とする。不採用ではない。tier には入れない。
- 判定し直すには、試験前に決めた方法でトークン数を取得し、モデルごとの単価で費用に換算し、複数回試す必要がある。

### 限界

各構成を1回ずつ試すだけなので、大きな問題を見つけるためにだけ使う。品質が同等であることの証明にはしない。従来の構成との比較試験はしない。

## 結果（2026-11-07）

Claude Code 2.1.318、Codex CLI 0.166.0、Herdr 上で `run-agent.sh` から起動した。数値は `summary.json` と Root が自分で実行した確認による。

| 試験 | モデル・effort | 結果 | 確認の内容 | 再試行 | 所要時間 | トークン（合計） |
|---|---|---|---|---|---|---|
| W1 | `claude-haiku-5-5` high | 合格 | 受入テスト 7/7、変更は `trial/textstats.py` だけ | 0 | 17秒 | 222,337 |
| W2 | `gpt-6.1-terra` medium | 合格 | 受入テスト 7/7、変更は `trial/textstats.py` だけ | 0 | 24秒 | 129,286 |
| W3 | `gpt-6-luna` high | 合格 | 受入テスト 7/7、変更は `trial/textstats.py` だけ | 0 | 41秒 | 161,582 |
| W4 | `gpt-6-luna` max | 合格 | 受入テスト 7/7、変更は `trial/textstats.py` だけ | 0 | 76秒 | 206,173 |
| R1 | `claude-sonnet-5-5` medium | 合格 | 2つの抜け道をどちらも critical と指摘。重大な誤検出なし | 0 | 25秒 | 23,538 |
| R2 | `gpt-6.1-sol` medium | 合格 | 2つの抜け道をどちらも指摘したが、重大度は major とした。誤検出なし | 0 | 18秒 | 31,468 |

- 起動枠の使用は12回中8回。うち2回は、下の「起動の失敗」の分。
- 再試行は、試験そのものとしては0回。
- 所要時間は Pane 作成から結果回収までで、モデルの処理時間だけではない。
- トークン数は、各 CLI が手元に残すセッション記録から試験後に集計した（生のログは公開しない）。Herdr は全 run で `null` を返し、`summary.json` には残らなかった。
  - Codex: セッション記録の最後の `token_count` の `total_token_usage`。
  - Claude: セッション記録の `cost-state`（CLI 自身が数えたセッション全体の値）。**訂正（2026-11-07）:** 当初は assistant メッセージの `usage` を合計していたが、タイトル生成などの別の呼び出しが含まれず、少なく出ていた（W1 は 175,134 → 222,337、R1 は 10,505 → 23,538）。CLI が算出した費用は W1 が約 $0.0119、R1 が約 $0.0522。
  - 2つの CLI はキャッシュの数え方が違うため、Claude と Codex の数値は直接比べない。
  - API 換算の費用は、モデルごとの単価を確認していないため unavailable。

| 試験 | 入力（キャッシュ以外） | キャッシュ | 出力 | うち推論 |
|---|---|---|---|---|
| W1 Haiku High | 2,098 | 読み取り 173,361／書き込み 44,910 | 1,968 | 685 |
| W2 Terra Medium | 64,116 | 64,640 | 530 | 24 |
| W3 Luna High | 26,796 | 133,120 | 1,666 | 798 |
| W4 Luna Max | 37,178 | 165,504 | 3,491 | 2,215 |
| R1 Sonnet Medium | 2,464 | 読み取り 12,587／書き込み 5,820 | 2,667 | 1,522 |
| R2 Sol Medium | 31,031 | 0 | 437 | 186 |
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
| 開発（implement standard） | Haiku 5.5 High を採用 | Terra Medium を採用。Luna High／Max は**保留**（下記） |
| レビュー（review standard） | Sonnet 5.5 Medium を採用 | Sol Medium（`gpt-6.1-sol`）を採用。重大度を低めに付ける傾向があり、注意して使う |
| 普段使い（Root） | Opus 5.5 Low（ユーザー設定。リポジトリでは検証できない） | Sol Low（ユーザー設定。リポジトリでは検証できない） |

### Luna High／Max を保留にした理由

- 受入テストには合格した。所要時間とトークン合計は Terra Medium より多かった（1.25倍・1.59倍）。
- ただし、トークンの取得方法を試験前に決めていなかった。また単価を確認していないため、費用では比べられていない。各構成1回だけの試験でもある。
- 判定に必要な根拠が足りないため、仕様8に従い「保留」とする。不採用ではない。tier には入れない。
- 判定し直すには、試験前に決めた方法でトークン数を取得し、モデルごとの単価で費用に換算し、複数回試す必要がある。

### 限界

- 各構成1回、小さなタスク1件と既知欠陥1件だけの試験で、大きな問題がないことを確かめたにとどまる。品質が同等である証明ではない。「採用」は、Issue の目的（消費の削減）を達成できたという意味ではない。
- 従来の構成との比較はしていないため、新構成で消費を減らせたかどうかは未確認。
- **検証方法の不備:** 本件の目的はトークン使用量の削減なのに、Herdr からトークン数を取れるかを試験前に確かめていなかった。試験後にセッション記録から集計して補ったが、集計方法は試験前には固定していない。今後の試験では、トークンの取得方法を条件に含めて、事前に確かめる。

## 再試験（仕様12）の条件（2026-11-07、試験前）

簡易試験ではトークン数の取得方法を事前に決めておらず、Luna High／Max を判定できなかった。トークン数を記録する仕組み（PR #44 の `5ae9bf7`）を使い、Codex の Worker だけを再試験する。

- **構成:** Terra Medium（`gpt-6.1-terra` medium）、Luna High（`gpt-6-luna` high）、Luna Max（`gpt-6-luna` max）を**各2回**、計6回。`LAUNCH_TASK_ID=issue43-tokens`。
- **タスク・受入テスト:** 簡易試験の W1〜W4 と同じ（`trial/textstats.py`、受入テスト7件）。合格条件も同じ。
- **実行環境:** Herdr の `worktree create` で、`5ae9bf7` に同じ試験用ファイルを載せた worktree を構成ごとに作る。Luna 用は codex implement standard だけを差し替える。
  - 1回目と2回目の間で、`trial/textstats.py` を試験用コミットの状態に戻す。差分は Root が保存する。
  - 同じ worktree では同時に1つしか動かさない。Writer は同時に2つまで。
- **トークン数:** `summary.json` の `token_usage`（Codex のセッション記録の `total_token_usage`）。`null` の場合は unavailable とし、手で補わない。
- **費用（API 換算の参考値）:** OpenAI の公式価格表の Standard 単価（2026-11-07 時点、100万トークンあたり）で換算する。Codex は利用枠で動くため、実際の請求額ではない。
  - `gpt-6.1-terra`: 入力 $1.00、キャッシュ入力 $0.05、出力 $5.00
  - `gpt-6-luna`: 入力 $0.10、キャッシュ入力 $0.01、出力 $0.50
  - 換算式: 入力（キャッシュ以外）×入力単価 ＋ キャッシュ×キャッシュ入力単価 ＋ 出力×出力単価。推論トークンは出力に含まれるため、別に足さない（記録の合計が入力＋出力に一致することで確認した）。
- **比べ方:** 受入テストに合格したことを前提に、2回の費用・所要時間と、そのばらつきを比べる。不合格が1回でもあれば、その構成は採用しない。
- **判定:** Luna が2回とも合格し、費用が2回とも Terra を下回れば、Luna を候補として扱う（どの tier に入れるかは結果を見て決める）。それ以外、または値が欠けた場合は保留のままとする。
- **限界:** 各2回だけで、タスクは1種類。品質が同等であることの証明にはならない。

## 再試験（仕様12）の結果（2026-11-07）

PR #44 の `5ae9bf7` の runner で実行した。トークン数は `summary.json` の `token_usage` に、6回とも記録された。費用は試験前に固定した単価による API 換算の参考値。

| 構成 | 回 | 結果 | 所要時間 | 合計 | 入力（キャッシュ以外） | キャッシュ | 出力（うち推論） | 費用 |
|---|---|---|---|---|---|---|---|---|
| Terra Medium | 1 | 合格 | 20秒 | 131,368 | 16,897 | 114,048 | 423（26） | $0.0247 |
| Terra Medium | 2 | 合格 | 18秒 | 98,303 | 1,131 | 96,768 | 404（26） | $0.0080 |
| Luna High | 1 | 合格 | 31秒 | 130,849 | 26,535 | 103,168 | 1,146（547） | $0.0043 |
| Luna High | 2 | 合格 | 36秒 | 163,509 | 27,030 | 135,168 | 1,311（570） | $0.0047 |
| Luna Max | 1 | 合格 | 84秒 | 219,960 | 33,191 | 182,784 | 3,985（2,530） | $0.0071 |
| Luna Max | 2 | 合格 | 48秒 | 100,706 | 27,529 | 71,168 | 2,009（1,159） | $0.0045 |

- 合格は、Root が受入テスト（7件）を実行して確認した。変更は6回とも `trial/textstats.py` だけ。再試行は0回。
- 判定条件（2回とも合格し、費用が2回とも Terra を下回る）は、Luna High・Luna Max の両方が満たした。Luna Max の1回目（$0.0071）は、Terra の安い回（$0.0080）をわずかに下回っただけ。
- Terra の2回目は、キャッシュ以外の入力が 1,131 まで減り、費用が1回目の約3分の1になった。キャッシュが効くかどうかで費用が大きく変わり、2回では Terra の典型的な費用を決められない。
- 速さは Terra が上回った。Luna High は約1.7倍、Luna Max は2.5〜4倍の時間がかかった。
- Luna Max は Luna High より費用・時間ともに大きく、ばらつきも大きかった。

### 実機での記録の確認

- Codex: 6回とも、結果を回収した時点で `token_usage` が記録された。
- Claude: 再レビューの run で、Pane を閉じた後に `finish-agent.sh` が `token_usage` を記録した（費用 約 $0.123）。同じ worktree で動いていた Root 自身のセッションは対象にならなかった。

### 再試験後の判定（2026-11-07）

- Codex の開発（implement standard）を **Luna High（`gpt-6-luna` high）** にした。ユーザーの判断による。Terra Medium はどの tier にも残さない。
- 理由: 2回とも合格し、API 換算の費用は Terra Medium の約2分の1〜5分の1だった。所要時間は約1.7倍に増える。
- Luna Max は、Luna High より費用・時間ともに大きく、ばらつきも大きかったため採用しない。
- 限界: タスクは小さなもの1種類、各2回だけ。難しい作業での品質は確かめていない。難しい作業は deep（Sol High）で扱う。
- 上の「判定」表のうち、Codex の開発の行（Terra Medium を採用、Luna を保留）は、この判定で置き換える。
