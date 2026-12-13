# Issue #105 textlint の依存をロックファイルで固定する

PR #133。textlint とその推移的な依存 362 件を `.agents/tools/textlint/package-lock.json` で固定し、Skill の手順と `publication-check.py prepare` の両方を `npm ci --ignore-scripts` に切り替えた。

## 結論・決めたこと

- 範囲: Issue 作成のあとに #106 が `prepare` の中で npx を使うようにしたので、ユーザーの承認を得て `lintgate.py` も範囲に入れ、Issue 本文を書き直した（2026-12-13）。
- ロックファイルの2つのファイルは保護対象に入れた。最初の本文は入れないとしていたが、`prepare` の中で承認なしに動くコードを決めるファイルになるため、Reviewer の指摘を受けてユーザーが変更を決めた。
- 失敗の区分 `npx-failed` は `install-failed` に改めた。古い名前は受け付けない。
- `npm ci` は `prepare` 1回につき1度。時間切れは `npm ci` と textlint の実行のそれぞれに100秒。
- textlint は `node` 経由で動かす。一時ディレクトリが noexec でも動かすため（Reviewer の指摘）。
- `AGENTS.md:17` の事前承認は、`prepare` が自分で行う2つの実行だけ。手で `npm ci` を再実行して原因を調べるのは承認の対象外と明記した。
- 挙動の評価（orchestrate Routing 6）は対象外とした。事前承認の範囲と、ほかの実行に承認が要る扱いが変わらないため。Reviewer は、省いた理由を記録する条件で受け入れた。

## 測定・確認

- ロックファイルの作成: npm 11.21.3、Node v26.15.0、`npm install --package-lock-only --ignore-scripts`。362件すべてに `resolved` と `integrity` があった。
- 実際の registry から入れる `prepare` は約2.4秒で動き、指摘を含む本文で4つのルールの指摘が出た（キャッシュあり）。
- 全テストが通った。`tests/test-publication-check.py` の assert は減らさず、4つ足した。

## 進め方

- Writer 2体（lintgate とテスト、Skill と AGENTS.md と文書）を並列に動かした。共有するのはロックファイルの置き場所だけで、Issue 本文で先に決めた。
- Reviewer は3回（Issue 本文の案、その結果を受けた実装、独立レビュー）。途中で、ユーザーが止めた起動が承認の枠を1回使っていたことが分かった。止めた起動も枠を消費する。
- 当初は範囲を広げたあとに直列か並列かを決め直していなかった。ユーザーの質問で分かり、並列に変えた。

## 限界・残るリスク

- ロックファイルを作り直す時点で、すでに公開された汚染された版を取り込みうる。
- 取得したコードは textlint の実行時に Root の権限で動く。
- キャッシュのない初回の `npm ci` が100秒を超えると `install-failed` になる。測っていない。
- `npm audit` の moderate の脆弱性（Issue 作成時の3件）は再確認していない。
- `npm` が `PATH` にない場合や時間切れの場合のテストはない。
- #127（承認なしで実行できる入口）は、`run_textlint()` の呼び方と区分の名前が変わったので、本文の書き直しが要る。
