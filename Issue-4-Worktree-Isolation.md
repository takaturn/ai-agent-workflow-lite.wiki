# Issue #4: Worker別branch/worktree分離

## 結論・現在の値（2026-10-11、PR #7、`517488e`）

- 専用の管理の仕組みや永続の台帳を増やさず、Git 標準の worktree と読み取り専用の Shell（`check-worker-worktree.sh`）で割り当てを確かめる。当時の原則は 1 Issue = 1 branch = 1 worktree = 1 PR、branch は `feature/issue<N>`、worktree の basename は `issue-<N>-<worker-id>`。
- Root は割り当てを直列に準備し、Worker ID・Issue・branch・実体の絶対パスを稼働中の全割り当てと照合する。1つでも同じなら次の委譲を拒否する。
- worktree は編集の分離で、別の worktree へのアクセスを防ぐ sandbox ではない。同じ worktree を2つのプロセスに渡すことは、Shell や Git の checkout の制約だけでは防げない。
- 失敗時に実運用の worktree を自動で削除・reset・merge しない。

## 条件

- `tests/test-worktree.sh` は一時の Git リポジトリに2つの worktree を作って確かめる。テスト用の割り当てで、実 AI Worker の起動の証跡ではない。

## 根拠

- PASS したもの: 割り当ての出力、不正なパス・命名・Issue 番号・worktree のルート以外の拒否、checkout 済みの branch の重複と既存 branch の新規作成の拒否、別ファイルの編集・差分・branch の分離、片方の subshell が exit 17 で終わったあとも他方を commit できること、未追跡・追跡済みの汚れと detached HEAD の拒否、破損 index による `git status` の失敗時の拒否。
- Root の重複照合（実 Worker なし、Python の assert）: 独立の2件は重複なし、同じ割り当ての再投入は4項目すべてを検出、パスだけ同じ候補はパスの重複だけを検出、別表記のパスは実体パスに正規化されて一致し拒否。

## 限界

- 実 AI Worker の2体の並行や Pane の停止は #5 の範囲。実運用の稼働中 Worker 一覧に対する照合はしていない。
- 確認 Shell 単体が二重割り当てを自動で拒否することの証明ではなく、Root が直列に照合する運用の検証である。

## 経緯

- レビューで、`[[ -z $(git status ...) ]]` が終了コードを見ず、破損 index で `git status` が失敗しても空出力を clean と誤認する欠陥が見つかった。実 Git の破損 index で修正前 FAIL（誤って許可）→修正後 PASS を確かめた。
- 「1 Issue = 1 branch」は、#46 で同じ Issue に2つの Writer を割り当てる形に広げた。
