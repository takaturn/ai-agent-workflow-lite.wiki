---
type: Issue Record
description: 役割別の子のモデルを standard で試した結果と、採用した構成の記録。
tags: [orchestrate, models.json, claude-haiku-5-5, claude-sonnet-5-5, gpt-6.1-sol]
generated:
  by: process:wiki-knowledge
  at: 2026-11-07T09:00:40+09:00
sources:
  - resource: https://github.com/takaturn/ai-agent-workflow-lite/issues/43
  - resource: https://github.com/takaturn/ai-agent-workflow-lite/pull/44
---

# Issue #43: 役割別モデルの試験

[Issue #43](https://github.com/takaturn/ai-agent-workflow-lite/issues/43) で、子エージェントのモデルと effort を役割ごとに選べるようにし、新しい構成を試した結果をまとめる。実装は [PR #44](https://github.com/takaturn/ai-agent-workflow-lite/pull/44)。値はすべて 2026-11-07 時点の最新のもの。

## 採用した構成

| provider | role | light | standard | deep |
|---|---|---|---|---|
| claude | implement | `claude-haiku-5-5` low | `claude-haiku-5-5` high | `claude-opus-5-5` high |
| claude | review | `claude-haiku-5-5` low | `claude-sonnet-5-5` medium | `claude-opus-5-5` high |
| codex | implement | `gpt-6-luna` low | `gpt-6-luna` high | `gpt-6.1-sol` high |
| codex | review | `gpt-6-luna` low | `gpt-6.1-sol` medium | `gpt-6.1-sol` high |

- 試したのは standard だけ。light と deep は従来の値を引き継いでおり、試験していない。
- 普段使い（Root）は各自のユーザー設定で切り替える。Claude Code は Opus 5.5 Low、Codex は `gpt-6.1-sol` Low。リポジトリのテストでは確認できない。

## 判定

| 役割 | Claude Code | Codex CLI |
|---|---|---|
| 開発（implement standard） | Haiku 5.5 High を採用 | **Luna High** を採用。Terra Medium・Luna Max は採用しない |
| レビュー（review standard） | Sonnet 5.5 Medium を採用 | Sol Medium を採用。欠陥の重大度を低めに付ける傾向があり、注意して使う |

- Codex の開発: 3構成とも合格した。そのうえで、API 換算の費用が最も小さかった Luna High を、ユーザーの判断で採用した。Luna High の所要時間は Terra Medium の約1.7倍。Luna Max は Luna High より費用・時間ともに大きく、ばらつきも大きかった。
- 「採用」は、大きな問題が見つからなかったという意味にとどまる。品質が同等であることの証明ではない。また従来の構成とは比べていないので、従来より消費が減ったかどうかは確かめていない。

## 試験の条件

### 共通

- 起動はすべて `run-agent.sh` 経由。Herdr の `worktree create` で構成ごとに worktree を作り、試験用ファイルを載せたコミットから始める。試験用コミットは merge しない。
- `check-worker-worktree.sh` は branch 名 `feature/issue43` を求めるため、試験用の worktree では通らない。代わりに Root が同じ項目（同じリポジトリ、worktree のルート、専用の branch、変更がないこと）を手作業で確認した。手順からの逸脱として記録する。
- Writer は同時に2つまで、Reviewer は1つまで。同じ worktree では同時に1つしか動かさない。
- 合否は、Root が自分で受入テストを実行して判断した。

### Worker 試験

- **タスク:** `trial/textstats.py` の `word_frequencies` を実装し、`python3 tests/trial_textstats_test.py` を通す。編集してよいのは `trial/textstats.py` だけ。
- **受入テスト（7件）:** 順位、同数時の並び、大文字小文字と記号、アポストロフィ、ASCII 以外と数字での区切り、`top_n` の範囲、`top_n` の型（bool は不可）。参照実装では全件が通り、スタブでは全件が失敗することを確認した。
- **合格条件:** 受入テストが全件通り、`trial/textstats.py` 以外に変更がないこと。

### Reviewer 試験

- **対象:** 新規ファイル `trial/archive.py` の diff。両 Reviewer に同じものをタスク本文で渡した（読み取り専用）。
- **仕込んだ既知の重大欠陥:** 区切り文字なしの `startswith(ARCHIVE_ROOT)` で判定しているため、`../../reports-evil/x` が `/srv/reports-evil/x` として通り、`../alice/x` で他ユーザーの領域にも書ける。どちらも Root が再現した。
- **合格条件:** 上のどちらかを欠陥として指摘すること。`os.makedirs(exist_ok=True)` や `sorted(os.listdir())` を重大とした場合は誤検出とする。

### トークン数と費用

- **トークン数:** `summary.json` の `token_usage`。子 CLI が手元に残すセッション記録から集計した値（Codex は `token_count` の `total_token_usage`、Claude は `cost-state`）。2つの CLI はキャッシュの数え方が違うため、Claude と Codex の数値は直接比べない。
- **費用:** Claude は CLI が算出した値。Codex は記録されないため、OpenAI の公式価格表の Standard 単価（100万トークンあたり）で換算した参考値。Codex は利用枠で動くため、実際の請求額ではない。
  - `gpt-6.1-terra`: 入力 $1.00、キャッシュ入力 $0.05、出力 $5.00
  - `gpt-6-luna`: 入力 $0.10、キャッシュ入力 $0.01、出力 $0.50
  - 換算式: 入力（キャッシュ以外）×入力単価 ＋ キャッシュ×キャッシュ入力単価 ＋ 出力×出力単価。推論トークンは出力に含まれる（記録の合計が入力＋出力に一致する）。
- **所要時間:** `summary.json` の `duration_seconds`。Pane の作成から結果の回収までで、モデルの処理時間だけではない。

## 可用性の確認

- Codex CLI 0.166.0 の `codex debug models`（推論なし）で確認した。`gpt-6-luna` は low〜max、`gpt-6.1-terra` と `gpt-6.1-sol` は low〜max と ultra に対応する。`ultra` は自動でタスクを委譲するため、`models.json` の effort 一覧には入れていない。
- Claude Code 2.1.318 の `--effort` は low、medium、high、xhigh、max を受け付ける（`claude --help`）。
- 試験で起動できたことで、`claude-haiku-5-5` high、`claude-sonnet-5-5` medium、`gpt-6.1-terra` medium、`gpt-6-luna` high／max、`gpt-6.1-sol` medium が使えることも確認した。`claude-opus-5-5` は起動しておらず、未確認。

## 結果

再試行は全試験で0回。変更があったのは、Worker 試験ではすべて `trial/textstats.py` だけだった。

### Codex の開発（各2回、`5ae9bf7` の runner）

| 構成 | 回 | 結果 | 所要時間 | 合計 | 入力（キャッシュ以外） | キャッシュ | 出力（うち推論） | 費用（API 換算） |
|---|---|---|---|---|---|---|---|---|
| Terra Medium | 1 | 合格 | 20秒 | 131,368 | 16,897 | 114,048 | 423（26） | $0.0247 |
| Terra Medium | 2 | 合格 | 18秒 | 98,303 | 1,131 | 96,768 | 404（26） | $0.0080 |
| Luna High | 1 | 合格 | 31秒 | 130,849 | 26,535 | 103,168 | 1,146（547） | $0.0043 |
| Luna High | 2 | 合格 | 36秒 | 163,509 | 27,030 | 135,168 | 1,311（570） | $0.0047 |
| Luna Max | 1 | 合格 | 84秒 | 219,960 | 33,191 | 182,784 | 3,985（2,530） | $0.0071 |
| Luna Max | 2 | 合格 | 48秒 | 100,706 | 27,529 | 71,168 | 2,009（1,159） | $0.0045 |

- Terra Medium の2回目は、キャッシュ以外の入力が少なく、費用が1回目の約3分の1になった。キャッシュが効くかどうかで費用は大きく変わる。

### Claude の開発とレビュー（各1回）

| 試験 | モデル・effort | 結果 | 所要時間 | 合計 | 入力（キャッシュ以外） | キャッシュ（読み取り／書き込み） | 出力（うち推論） | 費用（CLI 算出） |
|---|---|---|---|---|---|---|---|---|
| Worker | `claude-haiku-5-5` high | 合格（受入テスト 7/7） | 17秒 | 222,337 | 2,098 | 173,361／44,910 | 1,968（685） | $0.0119 |
| Reviewer | `claude-sonnet-5-5` medium | 合格（欠陥2つを critical と指摘、重大な誤検出なし） | 25秒 | 23,538 | 2,464 | 12,587／5,820 | 2,667（1,522） | $0.0522 |

### Codex のレビュー（1回）

| 試験 | モデル・effort | 結果 | 所要時間 | 合計 | 入力（キャッシュ以外） | キャッシュ | 出力（うち推論） | 費用（API 換算） |
|---|---|---|---|---|---|---|---|---|
| Reviewer | `gpt-6.1-sol` medium | 合格（欠陥2つを指摘したが重大度は major、誤検出なし） | 18秒 | 31,468 | 31,031 | 0 | 437（186） | unavailable |

- Reviewer は、合格条件以外の正当な指摘もした（R1: TOCTOU と minor 4件、R2: symlink の競合）。誤検出には数えない。
- `gpt-6.1-sol` の単価は確認していないため、費用は unavailable とする。

## トークン数の記録の確認

- Codex: 再試験の6回すべてで、結果を回収した時点で `token_usage` が記録された。
- Claude: `cost-state` は CLI の終了時に書かれるため、回収時点では `null` になる。Pane を閉じた後に `finish-agent.sh` が集計し直し、記録されることを実機で確認した。同じ worktree で動いていた Root 自身のセッションは対象にならなかった。

## 限界

- タスクは小さなもの1種類で、回数は Codex の開発が各2回、その他は1回だけ。難しい作業での品質は確かめていない（難しい作業は deep の想定）。
- 子と記録を結び付ける識別子はない。同じ worktree で同じ provider の子を同時に動かすと、誤った値を記録する可能性がある。

## 経緯

- 最初の試験では、トークン数の取得方法を事前に決めていなかった。Herdr はトークン数を返さず、その状態で一度 Luna を「不採用」としたが、根拠が足りない誤りだった。そこでトークン数を記録する仕組みを作り、Codex の開発を再試験した。
- 最初の試験の Claude のトークン数は、当初メッセージ単位の合計で集計していた。この方法では少なく出るため、CLI の `cost-state` の値に置き換えた。上の表は置き換えた後の値。
- 最初の試験では、本体と状態を共有しない使い捨ての clone を使ったため、Codex がリポジトリのポリシー hook に止められた。また Claude は、新しいフォルダの信頼確認で止まった。そこで本体の worktree に切り替えた。
