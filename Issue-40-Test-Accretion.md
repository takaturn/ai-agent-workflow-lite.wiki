# Issue #40: テスト群の肥大化を抑える規則と、CI の所要時間

## 結論・現在の値（2026-11-07 確認）

- CI はジョブ `guards`・`herdr`・`step-times` の3つ。最も長いジョブは `guards` の38秒（分割前の1ジョブは約97秒）。準備の工程を除いたテスト工程の合計は87秒から58秒になった。
- 見直しのきっかけは、テスト工程の合計が70秒を超えたとき、または1工程が15秒を超えたとき（仮の値）。`step-times` ジョブ（`tests/ci-step-times.py`）が毎回 `$GITHUB_STEP_SUMMARY` に表示し、CI は失敗させない。
- 工程ごとの変化（CI）: policy-guard 20→10秒、finish-agent 13→7秒、delegation-hook 11→6秒、publication-check 9→4秒。test-runner.sh は約11秒のままで、待ちではなく呼び出しの回数による。
- 規則は `tests/README.md` にあり、AGENTS.md から参照される。

## 条件

- 時間は GitHub の ubuntu-latest の runner での値。ローカルとの比は工程によって違った（policy-guard はほぼ同じ、finish-agent はローカルが約2倍）。
- 承認済みの fixture の中で絶対パスを持つのは、`.git/config` の remote URL と `FETCH_HEAD` だけだった。承認状態は内容のハッシュで照合するので、ディレクトリを丸ごと複製しても成り立つ。

## 根拠

- 実装は PR #61（head `4ca35e085f5fdfbac2fb40029d73bc74607233b7`、merge `bce22df82f382bdf8fc2e0da42554a33f58a9cfb`）。CI の値は run 42362411972（変更前は main の run 42355230363）。
- 失われる確認がないことの確認: unittest 65件と実行された subTest 20件が、変更の前後で一致した。対象スクリプトの変異17件のうち16件は、旧テストと新テストで FAIL の集合が一致した。残る1件（finish-agent の再試行を5回から3回にする）は、新テストだけが検出した。
- 複製の手順の変異: remote URL を付け直さない版では31件、状態をテスト間で共有する版では22件が FAIL した。偽の scanner と環境を共有する版では、FAIL は0件だった。

## 限界

- 変異6件は、旧テストでも新テストでも検出されなかった。Reviewer の検証で、うち1件（event の `cwd` が絶対パスかの検査）は同じ行の別の照合と同じ結果になる変異で、残り5件は検出の穴と分かった（#62）。
- 偽の scanner と環境を複製元と共有しても、どのテストも FAIL しない。
- 70秒と15秒の閾値は仮の値で、まだ調整していない。

## 経緯

- 並列化の検討を飛ばしたことから、着手時に成果物を列挙して判断を記録させる Issue #63 ができた。
- Reviewer に Issue-10 の採点を頼み忘れ、採点のためだけに2回目の起動をした。
