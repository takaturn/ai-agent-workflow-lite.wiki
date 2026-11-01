# Issue #15: Root終了ゲートの設計判断と検証範囲

Rootの終了前に、明示した必要作業、既存の子run summary、起動ゲートの停止状態を照合する薄いcheckerを追加した。自然言語の「完了」は証拠に使わない。必要なWiki/Issue/PR更新はタスクごとに登録し、投稿とread-backを別項目にする。

子runはtask ID、親pane、worktree、run ID、予約IDを照合し、宣言したworktreeのrunner保存先から未登録summaryも検出する。予約前の失敗、返却済み未受入、cleanup未確認を通常完了にしない。ユーザー停止とタスク全体の予算停止を優先し、子の起動枠上限はRootの独立した実行可能作業と分ける。

Codex Stop接続は任意の例として同梱し、有効化しない。継続回数と期限はGit管理外のprivate stateに保存する。非managed hookには定義ごとのtrustが必要であり、今回のfixture検証はhookの有効・trusted状態や実機での継続成功を証明しない。

モデルなしfixtureは終了checker21件と起動ゲート9件が成功し、runner/pair/finish/worktreeの関連fixtureも成功した。独立Reviewerは予約前失敗の見落とし、明示停止の判定順序、異常入力後の停止状態などを指摘し、Rootが修正・検証した。公開記録の真実性と必要作業一覧の完全性はRootの申告に依存し、checkerだけで外部サービスを検証しない。

今回の作業中、Rootが未完了の公開準備を残したまま最終応答した。これは目的に対する実運用上の失敗として記録する。後から実run summaryと必要作業を登録してcheckerを実行すると、実行可能作業が残る間は `incomplete`、外部書込みの承認待ちだけになった後は `stopped / blocked_work` を返した。入力は事後作成であり、実際のStop hookがRootの終了を止めた証拠ではない。

このページにはruntime state、内部path、認証情報、agent transcriptを掲載しない。PRとIssueの正式リンク・CI・外部記録のread-backは公開後に別途確認する。

## 公開後の確認

[PR #21](https://github.com/takaturn/ai-agent-workflow-lite/pull/21) のHEAD `d810b52` でCI 2件成功。移動前のshellパスを参照していたCIを修正し、各shellファイルを個別に構文検査する。checker fixture 21件も再実行して成功した。Issue #15の受入チェックリストと未実施範囲を更新・読み戻し済み。以前のpush/PR作成待ちは解消した。

独立レビュー後、policy guardは送信先の選択baseに含まれないfeature側commitを検査する設計とした。base選択は人の運用判断であり、意図的なhook迂回を防ぐ隔離ではない。実効Stop hookの有効化・trust・実機継続は未検証。実機AI試験と有効化は別途合意する範囲で、実装とfixtureの受入から実機成功を推定しない。PRはDraft、マージ・Issue閉鎖は未実施。

## hook互換性の復旧

`3ade7cc` と `8c47b1b` でsession worktreeの照合、旧hook呼出しとの互換性を修正した。人手commit・再承認後、Rootのtool実行と承認検査が復旧した。policy guard24件・native hook14件の成功を人の端末で確認。候補の独立レビューと、配布用commandの停止Git拒否・通常7ケースの試験を実施した。新定義の実効trustとRoot Stop hookの実機受入は別であり、未確認のままとする。

委譲前の実行経路確認と、終了前の残作業確認をorchestrateに追加した。ルールの追加を将来の遵守の証明とは扱わない。保護対象commitを人手に限定する現行運用の見直しは未実装で、次の設計課題として残す。

## AIローカル更新への移行完了

`293da3d` を人手commit・再承認し、保護対象のAIローカルcommitを許可する運用へ移行した。公開と実効guard更新は人の正確なcommit承認まで停止する。guard25件・公開ラッパー13件・native hook14件成功。独立レビューと実旧guardからの移行fixtureを実施した。公開receiptは承認stateとsnapshotも固定する。以前の運用見直し未実装という記述は履歴であり、現在は導入済み。Root Stop hookの実機受入とは別の成果である。

## 最新の実機確認結果（2026-10-31）

専用環境のCodex CLI 0.166.0 / gpt-6-luna lowをHerdrで1回起動し、同一sessionの8ケースを確認しました。人がStop定義をtrustし、配布checkerと同一ソースの実Stop呼出し11回を観測しました。未完了からの自動継続と完了終了、承認待ち・明示停止・予算停止・不正入力・上限の停止を確認し、未完了保持ケースは実際に2回継続後に打ち切られました。対象paneを終了しcleanupを読み戻しました。

これは制御したfixture stateによるCLI接続試験です。自然な業務での作業一覧の完全性、実際のprovider予算枯渇やCtrl-C、本番Rootへの有効化は未確認です。以前の「実機未実施」はこの専用環境の範囲で解消しました。本番へ自動導入されるものではありません。マージ・Issue閉鎖は保留中です。


## 再設計と通常利用への接続結果（2026-11-01、PR #21 `2f20866`）

### 方針の変更
以前の方式（Rootが手動でsessionを登録する）は、Rootがルールを守ることが前提になっていました。登録漏れがあると検査されないため、元の問題が登録のところで再発します。そこで次の方式に変更しました。

- 各CLIのユーザー設定に、SessionStart/Stopのhookを1回だけ登録します。Herdr上でこのrepositoryにいて、子paneではないsessionを、自動でRootと判定します。
- Rootが書くのは作業一覧 `work.json` だけです。子runは、自分のpaneから起動したsummaryを自動で照合します。
- 作業一覧のないsessionは、1回だけblockして宣言を求めます。未宣言のまま完了扱いにはしません。
- 継続はユーザーのturnごとに最大10回・3600秒です。明示停止・予算停止・権限待ちのときは終了させます。
- 想定するのは「作業を忘れて終了するAI」です。改ざん対策は対象外とし、docsに明記しました。

PR #21はmainの上に1つのcommitとしてまとめ直しました。#22のpolicy guardとは次のように統合しています。

- 保護対象の必須リストに、`.claude/settings.json` と `.agents/skills` を加えた。
- 新しいbranchのpush時に検査する範囲は、送信先のbaseを照合する方式で判定する。

### 補足の受入項目に対する状況
- [x] **Root CLIと起動方法、設定の読込み・trust**
  - 対象はCodex 0.166.0とClaude Code 2.1.316で、どちらもHerdrのpaneから起動します。
  - hookはユーザー設定に置き、Codexは `/hooks` でtrustしました。Codexでは `writable_roots` への追加も必要で、手順をdocsに記載しています。
- [x] **登録を通常の作業開始に組み込む**
  - 手動での登録は不要になりました。案内はSessionStartで行います。
  - 未宣言は1回blockし、その後は `work_not_declared` で停止します。完了とは区別しています。
- [x] **revisionを固定した実機確認**（`882b0e3`、詳細は `docs/root-exit-gate.md`）
  - Claude Code Root：未宣言のときのblock、作業が残っているときの継続、子runの `collect_result` と `verify_and_accept`、受入・cleanup後に完了、CI待ちの間は終了させない、権限待ちだけなら停止。
  - Codex Root：SessionStartを受けて宣言、完了で終了。制御入力で作業を残させたときは、3回継続させてから完了で終了。
  - 実際の作業状態から取得したもの：summary、ledger、pane。制御入力で試したもの：Codexの「作業を残して終了」の指示。
- [ ] **停止優先・継続上限・他Rootとの分離**
  - fixtureでは確認済みです。実機では、明示停止・上限到達・他Rootとの同時実行をまだ試していません。

### 未確認・制約
- resumeやfork後のsession IDの扱い
- 作業一覧の完全性は、Rootの申告に依存します
- 子Claudeの起動は、#24の版チェック（`2.1.314` のみ許可）により `2.1.316` では拒否されます（このIssueの対象外）
- hookは今、PRのworktreeを指しています。マージ後に本体checkoutへ切り替えます

マージとIssueのcloseは保留しています。

## 追記：停止優先・継続上限・分離の実機確認と、失敗runの解決（2026-11-01、PR #21 `04c5378`）

Codex 0.166.0（gpt-6-luna）をRootとして、制御入力で確認しました。hookのscriptは `882b0e3` から変わっていません。

- [x] **継続上限：** readyの作業を実行しないよう指示しました。Stopは10回継続させた後、`continuation_count_limit` で停止しました。
- [x] **停止優先：** `explicit_stop` を宣言すると、readyの作業が残っていても継続させずに停止しました。
- [x] **他Rootとの分離：** 別のRoot（Claude Code）が起動した子runを受入前のまま残しました。Codex Rootは影響されずに完了で終了し、その子runは起動したRoot側で `verify_and_accept` として挙がりました。

これで、補足の受入4項目すべてを実機で確認しました。

### 失敗runの解決
- **追加した理由：** 試験中に、失敗したrunの解決を記録する手段がないことが分かりました。このままでは、子runが1件失敗するだけでRootの終了判定が `blocked_work` のまま残り、ユーザーの対処が必要になります。
- **追加したもの：** `finish-agent.sh --failed <summary> '<診断>'` を追加しました。残っている子paneは本人確認のうえ閉じ、layoutから消えたことを確かめてから、Rootの診断を `failure_resolution` に記録します。
- **確認：** fixtureのテストと、モデルを使わずに作った実際の `prelaunch_error` のrunで確認しました。

### その他
- 子run（Codex light）の回答は2回とも誤りでした。受入の記録で不合格としています。今回の確認対象はlifecycleです。
- Claude Codeでは、resumeした後もsession IDが保たれることを確認しました。Codexのresumeとforkは未確認です。

マージとIssueのcloseは保留しています。
