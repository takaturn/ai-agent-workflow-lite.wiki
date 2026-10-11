# Issue #4: Worker別branch/worktree分離

## 対象と成果物

- Issue: https://github.com/takaturn/ai-agent-workflow-lite/issues/4
- 親Issue: https://github.com/takaturn/ai-agent-workflow-lite/issues/2
- PR: https://github.com/takaturn/ai-agent-workflow-lite/pull/7
- 実装commit: `517488e`（feature/issue4）
- 検証日: 2026-10-11

## 設計判断

専用管理フレームワーク・永続台帳を増やさず、Git標準のworktree作成と読取専用Shellで割当を確認する。原則は1 Issue = 1 branch = 1 worktree = 1 PR。branchはfeature/issue<N>、worktree basenameはissue-<N>-<worker-id>。

Rootは割当を直列に準備し、Worker ID・Issue・branch・実体の絶対パスを全稼働中割当と照合する。同じworktreeを2プロセスへ渡すことはShell単体やGitのcheckout制約では防げない。編集分離であり、他worktreeへのアクセスを禁止するsandboxではない。run-agent.shの変更・Herdr並行起動は含めない。失敗時に実運用worktreeを自動削除・reset・mergeしない。

## 実行した検証

`bash tests/test-worktree.sh` は一時Gitリポジトリに2つのworktreeを作成し、次を確認した。実体の割当対応はworker-a / Issue 4 / feature/issue4 / issue-4-worker-aとworker-b / Issue 5 / feature/issue5 / issue-5-worker-b。両方の確認Shell出力とGit worktree一覧を照合し、Issue・branch・パスは独立。これはテスト用割当であり、実AI Workerの起動証跡ではない。

- 割当出力: PASS
- 不正パス・命名・Issue番号・worktreeルート以外の拒否: PASS
- checkout済みbranchの重複割当と既存branch新規作成の拒否: PASS
- 別ファイルの編集、差分、branch、worktree一覧の分離: PASS
- 片方のsubshellがexit 17で終了した後、他方の変更を保持しcommit可能: PASS
- 未追跡/追跡済みの汚れ、detached HEADを拒否し編集内容を保持: PASS
- 破損indexによるGit status失敗時の割当拒否: PASS

`bash tests/test-runner.sh`、`bash -n scripts/*.sh tests/*.sh`、`git diff --check` もPASS。テスト終了時に削除するのはテスト自身が作った一時領域のみ。

## レビューで見つかった欠陥と修正

旧実装は `[[ -z $(git status ...) ]]` で終了コードを検査せず、破損indexでgit statusが失敗しても空出力をcleanと誤認した。実Gitの破損indexを使う回帰テストが修正前にFAIL（誤って割当許可）、終了コードを明示確認する修正後にPASS。

サブディレクトリ検査テストは命名検査で先に拒否されていた。正しいbasenameのサブディレクトリへ変更し、worktreeルートではないことによる拒否理由を確認した。

## 検証範囲と残課題

実Gitの編集分離とプロセス終了後の継続を検証した。実AI Workerを2体並行起動した結果やHerdr Pane停止の証明ではない（#5の範囲）。実運用の稼働中Worker一覧に対するRoot照合は未実施。時間・tokens・費用比較はunavailableであり、コスト削減は主張しない。

リモートCIはPRのChecksを参照。PR作成・証跡共有だけでIssue #4を完了/close扱いにはしない。

## 追加検証: Rootの重複割当照合

2026-10-11、実Workerを起動せず、一時Gitリポジトリの2 worktreeと確認Shellの出力を使い、READMEの直列照合手順をPythonのassertで実行した。既存割当の各行と候補のWorker ID・Issue・branch・実体パスを比較し、一つでも同値なら次の委譲を拒否する。

- 独立した2件の割当: 重複なし、PASS
- 同じ割当を再投入: 4項目すべての重複を検出、PASS
- Worker/Issue/branchは異なるがpathが同一の候補: pathの重複だけを検出、PASS。これは照合用の不正候補であり、確認Shellが正常出力した割当ではない。
- 別表記のパス: 確認Shellが実体パスへ正規化し、既存割当と一致して拒否、PASS
- 検証後も両worktreeはclean、実Worker起動なし、PASS

確認Shell単体の自動二重割当拒否を証明したものではない。Rootが全割当を直列に照合する運用手順の検証である。実稼働Worker照合は#4の必須条件とせず、この検証を同一worktree重複割当項目の根拠とする。実AI Workerの並行・Pane停止検証は#5へ残す。
