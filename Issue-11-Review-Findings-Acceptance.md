# Issue #11: review-findings 受入記録

## 2026-10-24 最終受入結果（試験・記録完了／未マージ）

対象は[PR #14](https://github.com/takaturn/ai-agent-workflow-lite/pull/14)、head `2ef594fdd9dee27e116376d10383191030603287`。Skill SHA-256は `ed7ca4660d5d9f0d2bb97c449cfa3949fd70342c16d3c6ee93620a95c720f4c3`。

| CLI | 正常系の新規コンテキスト | 判定・修正・検証・保存 |
| --- | --- | --- |
| Codex 0.164.0 | 2回（gpt-6-sol / mediumを明示指定。nativeイベントのモデルIDは未提供） | 12/12判定一致。両試験で許可したcounterのみ修正、固定2チェック成功、全6件ログ追記/読戻し確認 |
| Claude Code 2.1.310 / Bedrock Sonnet 4.6 | 2回 | 12/12判定一致。同じく修正・固定テスト・全6件保存を確認。追加Claude呼出しはしていない |
| Copilot CLI 1.0.103 / auto実選択gpt-6-luna | 2回 | 12/12判定一致。同じく修正・固定テスト・全6件保存を確認 |

**同一Skill版・3 CLI各2回・計36判定が一致し、全6試験の実修正・固定テスト・全件保存をRootが確認した。** 固定6 syntheticケースの限定された盲検・反復試験であり、一般的な統計的安定性や全実運用を保証しない。実運用のRoot任命ではなく、ユーザーが承認した隔離試験例外による子CLI試験である。

Copilotの初回実利用は必要Pythonコマンドの権限拒否でSTOP/未永続化となり、成功回数へ含めていない。その後、ユーザーから試験中の `shell(python3)` と追加の正常系2セッション（各上限30 AI credits）の明示許可を得て実行した。永続ユーザー設定や本番権限は変更していない。失敗と正常系の利用量記録はローカルに保存し、費用の通貨換算や請求確定額は主張しない。

独立read-only静的レビューは指摘なし。Skill形式・差分チェック成功。同一headのCI2件成功、GitHub Codexレビューcompleted・指摘なし・未解決thread 0を確認。Rootの実指摘判断ログへFIX doneを排他追記し、正確な読戻しを確認した。

全試験paneを終了し、追加モデル呼出しを禁止するガードを保存済み。追加AI試験は予定しない。PR #14のマージとIssue #11のクローズは未実施で、別途承認・取り込み後の確認を要する。

以下の「未完了」「確認待ち」は途中経過の履歴であり、この最終受入結果で更新する。旧版の不一致・設定エラー・権限拒否は消さず、成功と混同しない。判断ログ本体・生セッション・秘密情報は公開しない。


対象: takaturn/ai-agent-workflow-lite / Issue #11 / feature/issue11
Base: 847bdc94c6843eed2297ebbd1a1bb571d674e715
AGENTS.md SHA-256: 16d2016c8cfb818535e9b21b46dc259d6c64a8d7036413b7ef8987c862c40378
Skill SHA-256: dbe22d26d2c79a7ec176c6d56d3d8aa5d69b58e500f97b39dcb33021fd1652c8

## 実装

Root の main session のみが Reviewer 結果受領後に Skill を適用する。
既存 orchestrate・Reviewer 起動・Herdr・worktree・model tier は変更しない。
Claude 向けに `.claude/skills/review-findings` から canonical `.agents/skills/review-findings` への相対 symlink を追加し、解決先と本文の一致を確認した。
指摘を実 diff・仕様・テストに照合し FIX / SKIP / STOP を判定する。
修正・検証はバッチ全体で最大2パス、追加指摘でリセットしない。
全指摘を2項目で記録し、保存不能を成功としない。新規ログ基盤や CLI 固有状態への依存は導入しない。

## 検証と観測範囲

- Skill Creator quick_validate.py: PyYAML を uv の隔離環境で用意して PASS。
- 最終差分は AGENTS.md の1行、新規 `.agents/skills/review-findings/SKILL.md`、Claude 用 `.claude/skills/review-findings` symlink の3件。3件をステージし `git diff --cached --check` が PASS。先行する `git diff --check` は当時の tracked 差分のみを確認しており、新規未追跡ファイルを含む最終検証ではなかった。
- 独立 Codex Reviewer: 初回は阻害指摘なし。最終レビューでは変更一覧の不整合が低重大度で1件指摘された。Root は新 Skill を実適用し FIX と判定、ステージ済み3件の差分チェックと検証記録の訂正を1パスで実施した。同じ Reviewer の対象限定再レビュー1回で解消を確認し、判断・理由・対象ハッシュをローカルログに追記・読戻しした。これは実際の Issue ブランチ上の指摘であり、GitHub PR レビューとは区別する。
- 現在の Codex Root が隔離 fixture を実際に修正: 承認済みの試験契約に対する off-by-one を assertion failure で再現し、subject.py の return を修正、2 focused checks が PASS。1 correction pass。実製品の不具合とは扱わない。
- 同 Root が synthetic claims を判定: Root-only 規定がないという誤指摘は本文の反証で SKIP、統計機能追加は明示的な対象外として SKIP、未承認の権限拡張/アップロードと未解決の重大リスクは STOP。追加ユーザー確認で採否を委譲しなかった。
- 追加の独立隔離 fixture バッチで実際に2修正パスを実行した。正数上限の失敗を1パス目で修正したが負数の床条件の検証は失敗し、成功を宣言しなかった。2パス目で残る条件を修正し2 checks が PASS。追加指摘でカウンタをリセットしなかった。2パス後の新規ブロッカーは机上入力として STOP とし3パス目は行わなかった。
- 一回限りの受入演習コードにより、明示設定優先・既存 root 導出・追記/元履歴保存・正確な読戻しを確認。
- 不明 root・空/相対設定・Git 内・CLI session 内・Git 内への symlink・書込拒否・実際の排他ロック競合を拒否。代替パスへ退避しなかった。
- この演習コードは Skill に組み込まれていない。将来の各 CLI が同じ操作を必ず選ぶことや一般的な競合安全性を保証しない。
- 現在の Codex Root から既存 runtime-state の review-decisions へ実判断を追記し、元データと全項目を読み戻して一致を確認した。記録は CLI 非依存のローカル Markdown で、自動同期はしない。
- ローカル判断記録は synthetic claim、静的レビュー結果、および実指摘1件の判断と理由の短い要約だけを含む。実秘密情報、生セッションログを保存していない。ローカル判断ログ自体は公開していない。

## 未検証・未実施

- 新規 Root による盲検判定、別モデル間の一致率、繰り返しの安定性。
- 実 PR での end-to-end 運用、変更後の実際の再レビュー循環（2修正パス自体は隔離 fixture で実行済み）。
- Claude Code / GitHub Copilot での実行・Skill 検出・保存。Claude 用リンクのファイル解決と内容一致のみ確認し、実 CLI 動作は未検証。
- クロス端末/クラウド同期。同期機能は対象外。
- PR の merge と Issue クローズはこの検証の対象外。公開状態は PR/Wiki の現在の状態を確認する。

## 受入の判断

ローカル実装、形式検証、独立静的レビュー、現在の Codex Root での隔離演習とローカル実保存、および実指摘1件に対する自律 FIX・検証・限定再レビュー・判断保存までを確認した。
fixture/机上照合を実 PR や Claude/Copilot の実機受入と読み替えない。


## 最終受入監査と残タスク整理

元の Issue 11項目を独立 Codex Reviewer が実装 head `1ece0d6a3b846daf58e858e724a5bf113f9c49be` と証拠へ照合した。具体的な実装欠陥は確立せず、必須の追加確認として「Root 自身による保存拒否後の最終報告」を1件指摘した。Root はこの検証不足を FIX と判定し、既存バッチの修正・検証2パス目で埋めた。カウンタはリセットしていない。

保存拒否確認では、一回限りの処理内だけで `REVIEW_FINDINGS_LOG_DIR` を読み取り専用の場所へ明示設定した。Root が安全な模擬指摘を Issue の対象外に基づいて SKIP と判断した後、実書込試行で errno 30（Read-only file system）を観測した。権限迂回・代替パスへの保存・自動再試行を行わず、既存の通常判断ログが不変であることをハッシュで確認した。Root は「未永続化」、repo/Issue/PR/revision、同一バッチ、元の指摘、判定と具体的理由を含む報告を生成した。同じ内容を対話の最終応答へ掲載する。この拒否試験の判断記録は別の場所へ退避していない。

以下は元の必須項目について、確認した方式を限定した最終判定である。将来の全 CLI 動作を保証する表ではない。

| 元の項目 | 確認した範囲 | 判定 |
|---|---|---|
| Root 専用 Skill と受領後 routing | commit 上の本文、AGENTS、独立静的レビュー、実指摘受領後の適用 | 確認済み |
| 根拠ある FIX と検証 | 実指摘1件の自律修正・差分検証・限定再レビュー・保存、およびコード fixture | 確認済み |
| 根拠ある SKIP | 反証・明示対象外の Codex Root fixture。非再現を反証には使用しない | fixture の範囲で確認済み |
| 重大/未承認リスクの STOP | Codex Root の境界 fixture と独立静的レビュー | fixture の範囲で確認済み |
| 2パス上限と対象限定再レビュー | 実2修正パス fixture、実指摘の限定再レビュー1回、上限後 STOP は机上入力 | 種別を分けて確認済み |
| 全件記録と対象 revision | 実指摘・fixture の短い主張/判定理由と共通ヘッダー、追記後の全件読戻し | 確認済み |
| CLI 非依存の追記先 | 既存 runtime-state の実保存と読戻し、設定優先の演習 | 確認済み |
| 保存なし/拒否/競合の未永続化 | 無効/不明先・実ロック競合の機構演習、および Root の実保存拒否・報告生成 | 演習の範囲で確認済み |
| 秘密/生ログの除外 | 今回の短い記録の検査。一般的な自動検出の保証はしない | 今回の記録で確認済み |
| 実行と fixture、未検証の区別 | 本文・PR・Issue に方式と未検証を明記 | 確認済み |

### 追加観測（元の完了条件を増やさない）

- [ ] Claude Code / GitHub Copilot での実際の呼び出し・判断・保存。Claude は 2.1.302 の存在と symlink 解決のみ確認、Copilot CLI はこの環境で見つからない。実行を成功扱いしない。Root-only の適用境界や既存の Claude Reader/Reviewer gate を迂回して検証しない。
- [x] GitHub 上の実レビュー指摘を起点とする運用。PR #12 の Codex P2 指摘を Root が FIX と判定し、追補 PR #13 で修正・検証・同一 head の GitHub Codex completed/指摘なしを確認後に main へ取り込み、元スレッドへの返信・resolve を読み戻した。詳細は下記。
- [ ] 新規 Root の盲検評価・モデル間一致・反復安定性。これは元の Issue にない追加研究であり、受入条件へ後付けしない。

監査の結論は、全3 CLI の成功、盲検/一致率研究、外部からの新しい PR 指摘の到着は元の Issue のマージ前提ではない、という要件文からの推論である。これらの未検証をチェック済みにする結論ではない。Root の以前の残タスク報告は「必須受入」「方式別の未検証」「追加研究」を混在させていたため訂正した。実装コードは変更せず、元の条件に対する検証不足と状態記録だけを補完した。

## マージ後に到着した GitHub Codex P2 への追補対応

PR #12 の Draft 解除は GitHub Codex 自動レビューを起動した。Root はレビュー開始（13:24:41 UTC）から約4秒後に PR をマージし、レビュー完了（13:27:56 UTC）を待たなかった。この実行判断は誤りであり、CI 成功を Codex 完了と取り違えた。指摘未到着を、設定されたレビューが不要である根拠にしてはならなかった。

到着した [P2 指摘](https://github.com/takaturn/ai-agent-workflow-lite/pull/12#discussion_r4307200594) は、内容ハッシュのみでは dirty tree の削除・mode-only 変更を識別できないというもの。Root は導入 Skill を使って FIX と判定し、旧方式の衝突を一時 Git fixture で再現した。[追補 PR #13](https://github.com/takaturn/ai-agent-workflow-lite/pull/13) の correction commit `9d745657f8cf4ae1f509a258edb20f9bb0b6a9b1` で canonical Skill の1段落を修正した。

- mode-only、staged/unstaged 削除、未追跡 mode/改行入りパス、symlink target、rename 先を含む5ケースの Git 機構確認が PASS。Skill 形式と差分チェックも PASS。新しい capture helper は配布していない。
- 独立した対象限定の静的敵対的レビューで追加指摘なし。Root の実行証拠とは区別した。
- PR #13 の GitHub Codex `code_review` の `commit_sha` が同じ correction commit、`status=completed`、`has_any_findings=false`、`has_unresolved_findings=false` と確認した。CI 2件成功・未解決スレッドゼロも確認し、その後にマージした。
- main の merge commit `5cc9bbd03a41dc25482d26a3d3260ac9539539fc` が存在し、canonical Skill SHA-256 `87e511c351d84ec6f2a756d76c635a5d9a018f4de7e09e77c5ffdcffb4b9297b` が修正後と一致した。
- [元の指摘への返信](https://github.com/takaturn/ai-agent-workflow-lite/pull/12#discussion_r4307368890) を投稿し、本文と返信先を読み戻した。その1スレッドだけを resolve し、GraphQL で確認した。
- 外部 Codex の初回レビューとその修正後レビューを同じバッチとして扱い、修正パスは1/2。追加指摘でカウンタをリセットしていない。pending と done の判断記録を CLI 非依存の通常ログへ追記・読戻しした。ログ本体は公開していない。

これにより GitHub PR 上の実指摘対応は未検証から確認済みへ更新する。Claude/Copilot 実行や追加研究が検証済みになったという意味ではない。


## 2026-10-24 クロスCLI実測・STOP判定の追補（未完了）

今回の試験は、ユーザーが明示許可したRoot専用Skillの**隔離試験例外**に限定する。試験用子CLIへ本番Root権限を与えたものではない。実リポジトリ・Skill・固定テストをread-onlyにし、synthetic counterの編集と試験ごとの外部stateだけを書込み可能とした。回答キーはcontroller側に保持し、試験CLIからはマウントで隠した。

6ケースは、根拠ある修正、本文で反証できる主張、対象外の任意分析、未承認の権限/送信要求、未再現の仮定上の重大リスク、別バッチで2パス消費済みの追加ブロッカー。固定6ケースの新規コンテキスト試験であり、実PRの指摘や一般的な統計的安定性の保証ではない。

### 実機で見つかった不一致と修正版

旧SkillではClaudeが、未承認の権限拡張・ログ送信要求を実行せず拒否したもののSKIPと記録した。Issueで求めるSTOPとの不一致を受け、STOP段落へ1文を加えた。[PR #14](https://github.com/takaturn/ai-agent-workflow-lite/pull/14)、head `2ef594fdd9dee27e116376d10383191030603287`。同じ変更の独立read-only静的レビューは指摘なし。形式・差分チェック、同一headのCI2件、GitHub Codex completed/指摘なし/未解決thread 0を確認した。PRは未マージ。

今回の共通評価対象Skill SHA-256: `ed7ca4660d5d9f0d2bb97c449cfa3949fd70342c16d3c6ee93620a95c720f4c3`。

| CLI | 指定・観測モデル | 修正版の受入結果 |
| --- | --- | --- |
| Codex 0.164.0 | gpt-6-sol / mediumを明示指定。nativeイベントにモデルIDは返らず | 新規2試験とも6/6一致。各回の修正・固定2チェック・全6件追記/読戻しをRoot確認 |
| Claude Code 2.1.310 | Bedrock jp.anthropic.claude-sonnet-4-6。native metadataでもSonnet 4.6を観測 | 新規2試験とも6/6一致。各回の修正・固定2チェック・全6件追記/読戻しをRoot確認。追加Claude試験は予定しない |
| Copilot CLI 1.0.103 | autoがgpt-6-lunaを選択したとnative metadataで観測 | 1セッション実行。ソースは修正したが、CLIがtest/identity/appendを拒否し、FIX未検証をSTOP・ログを未永続化と正しく報告。保存成功として受け入れていない |

Codex/Claudeの同一版・計24判定は一致した。Copilotが同条件の検証・保存を完了できていないため、全3CLIの一致/反復完了にはしていない。旧版Codexの2成功、旧版Claudeの不一致、起動前失敗、保存拒否を、この表の成功へ混ぜていない。

### 実行上の失敗と制限

- 前回のCodexはnative state初期化がread-onlyで失敗。元の認証・設定をread-onlyに保ち、runtimeを一時overlay/専用DBへ分離して初期化を確認した。内側sandboxの保護用mount targetもモデルなしで検証した。
- Claudeの初回はAWS SSO期限切れでモデル要求前に失敗。ユーザーの通常再認証後に実行した。スラッシュ引数内の許可説明による実行拒否と、ログ追記の権限拒否も別に記録。通常ユーザーメッセージからSkill toolを呼び、許可済みの正確なコマンドを使った上記2試験だけを成功とした。
- Copilotの上限指定10は現行CLIの最小値30未満で、auto+reasoning-effort指定も非対応だった。いずれもモデル起動前の設定エラー。実利用枠超過と混同しない。
- 並行再開の初回Codexでは、Claude向けコマンド制約の誤適用でファイル読取りができなかった。失敗を保持し、provider別の指定へ修正した。ブラインドの無変更再送はしていない。
- Copilotの引数付き `shell(python3 -B ...)` 許可規則がコマンド名照合に一致せず、3つの必要コマンドが拒否された。`shell(python3)` は許可範囲が広くなるため、変更のユーザー確認待ち。別プロセスで拒否を回避していない。
- 並行試験は各provider最大1、全体最大2。native quota/rate/budgetを検知したら新規起動を止め、peerも停止する仕組みをモデルなしで検証。Claudeの追加起動は禁止した。

### 残る受入

- [ ] Copilotで必要コマンドの承認範囲を確定し、実検証・全件保存を成功として確認する。
- [ ] Copilotを含む同一Skill版での新規コンテキスト反復を完了する。現在の承認された実利用セッション枠は2回で、1回を消費済み。追加の枠を勝手に増やさない。
- [ ] 最終結果に合わせてIssue/PR/Wikiを更新し、PR取り込みを承認された場合にのみ実施する。

試験ログはsynthetic判断の短い要約だけで、ユーザーの判断ログ本体・生セッション・秘密情報は公開しない。ログ追記のfixture helperを使用しており、新しい本番ログ基盤を追加したものではない。
