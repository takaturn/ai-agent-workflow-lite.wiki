# Issue #11: review-findings 受入記録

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
