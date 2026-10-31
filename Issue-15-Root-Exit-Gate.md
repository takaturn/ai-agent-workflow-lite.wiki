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

