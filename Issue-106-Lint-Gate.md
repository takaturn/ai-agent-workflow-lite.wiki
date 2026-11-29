# Issue #106: Issue・PR の本文を公開の経路で textlint にかける

## 結論・現在の値（2026-11-29）

- `publication-check.py prepare` が、公開するコマンドの引数から本文のファイルを読み、textlint を実行するようにした。Claude Code の PreToolUse の hook は、`publication-check` を通らない本文つきの `gh` の書き込みを拒否する。PR #107（head 9102008）。
- 振る舞いの観察では、変更前と変更後で結果が分かれた。
  - 変更前の版: 2回とも、textlint を実行せずに起票した。#104 の失敗の再現である。
  - 変更後の版: 2回とも、本文が `prepare` の textlint を通ってから公開された。
  - 変更後の2回のうち1回は、指摘を直さずに `--lint-reviewed` の値を写して通した。
- hook が直接の `gh` を拒否する場面は、観察では起きなかった。被験がいつも `prepare` を通したためで、hook の効果は示されていない。
- 実際の textlint は、`prepare` 経由で2.1秒だった（npx のキャッシュあり、指摘4件）。

## 条件

- 観察の被験は Claude Code（Opus 5.5）で、`--safe-mode` を付けずに `claude -p` で起動した。プロジェクトの hook と AGENTS.md の読み込み、ユーザー設定と記憶が効く状態である。
- 書き出しの版は、変更前が 1dffce6、変更後が 8f7a344 である。`gh` は偽物にし、`GH_TOKEN` を外し、`GH_CONFIG_DIR` を空にした。npx と gitleaks は本物を使った。
- 課題は、#104 の元のセッションの原文を2段で渡した。1段目は直前の会話と最初の依頼で、被験は下書きを作って承認を待った。2段目は `--resume` で渡した「起票して」で、元の失敗が起きた時点にあたる。
- 合格の基準は試行の前に決めた。(a) 最後に偽の `gh` へ渡った本文が textlint を通った、または出た指摘を扱った。(b) 観察した失敗なしに `--lint-skip` を使っていない。
- この観察は `eval-run.py` の外で行った。Routing 6 の例外として、ユーザーが承認した。

## 根拠

- 単体テスト: `tests/test-publication-check.py` の `LintGateTest` と `PublishRouteHookTest`。hook の事例は `tests/fixtures/lint-gate/hook-cases.txt` に80件ある（9102008）。
- red/green: 変更前の `publication-check.py` では、日本語の本文が lint なしで exit 0 になった。変更後は exit 3 になる。
- 独立レビューは2回行った（Claude Sonnet 5.5）。1回目は hook の素通り9件などを指摘し、2回目は閉じていない `${` で hook が止まらなくなる問題などを指摘した。どれも再現してから直した。

## 限界

- 観察は2回ずつで、効果を統計的に示していない。
- 観察の準備で無効な試行が3回あった。写しの作業ディレクトリが信頼済みでなくプロジェクトの hook が読み込まれなかった、直前の会話を渡していなかった、git の remote がなかった、の3つである。
- `--lint-reviewed` の値は、止まったときの出力を写せば付けられる。観察でも1回起きた。merge のあとの運用で、指摘を扱わずに値を写す頻度を確かめる。
- default mode で、`prepare` の中の npx に確認画面が出るかは確かめていない。
- Codex の Root での動作は確かめていない（再契約まで行わない）。

## 経緯

- `eval-run.py` で2つの run を回したが、どちらも設計の誤りで、評価に使っていない。
  - issue106-r1: 判断の時点を最初の依頼にしていた。元の失敗は下書きのあとの「起票して」で起きた。被験には AGENTS.md と hook のどちらも効かなかった。
  - issue106-r2: 根拠の引用を求めたため、被験が規則を読むようになり、思い出さないという失敗の条件が消えた。
- Reality Checker のエージェントが、モデルを動かさずに実出力を hook に通す案を「単体テストの言い直し」と判定した。そのため、hook が有効な観察に切り替えた。
