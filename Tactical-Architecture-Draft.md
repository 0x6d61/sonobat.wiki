# 戦術管制とWorkerの構成案

> 状態：検討用の草案。
> このページは将来の構成案を示すものであり、現行版の実装状況は示さない。

## 構成の目的

Sonobatを介して、全体を判断する処理と個々の作業を実行する処理を分離する。

戦術管制とWorkerが共有する情報を**世界状態**と呼ぶ。

Sonobatへ登録する作業単位を**Action**と呼ぶ。

未処理のActionをWorkerへ渡す仕組みを**Action Queue**と呼ぶ。

全体の判断は戦術管制が担い、個々の作業は複数のWorkerが並列に処理する。

Workerの結果をSonobatへ保存すると、戦術管制は更新後の状態から次の作業を決められる。

```text
                       戦術管制
                   全体状況だけを見る
                           │
                  「次に何をやるか？」
                           ▼
                      Action Queue
                 ┌─────────┼─────────┐
                 ▼         ▼         ▼
             Worker A  Worker B  Worker C
                 │         │         │
               局所問題    局所問題    局所問題
                 │         │         │
                 └─────────┼─────────┘
                           ▼
                        Sonobat
                           │
                     世界状態を更新
                           │
                           ▼
                       戦術管制
```

## 構成要素の責務

この構成では、判断、実行、状態管理を別々の構成要素へ割り当てる。

**戦術管制**は、Engagement全体の状態を読み、次のActionを決める構成要素である。

戦術管制は起点Actionの投入と不要なActionの中止を行うが、外部コマンドは実行しない。

**Worker**は、自身が扱えるActionを取得し、その局所的な作業を実行する構成要素である。

Workerはツールの実行結果をSonobatへ返すが、Engagement全体の戦術は決めない。

**Sonobat**は、戦術管制とWorkerが共有する状態を保存し、Action Queueの状態遷移を管理する構成要素である。

Sonobatは外部コマンドを実行せず、戦術も決めない。

この分担により、Workerを増やしても全体判断と共有状態の置き場所は変わらない。

## 戦術管制が扱う範囲

戦術管制は、AttackDataGraph、Finding、Run、Action Queue、実行結果からEngagement全体の状況を読む。

その状況から未調査箇所、危険度、進捗を評価し、次の起点Actionを投入する。

Workerの結果によって世界状態が変わった場合は、更新後の状態から次のActionを選び直す。

初期実装では変更通知を導入せず、一定間隔でSonobatを確認する方式とする。

## Workerが扱う範囲

Workerの責務は、Actionの取得から結果の記録までに限定する。

- 自身が扱える種類のActionだけを取得する
- 実行履歴、標準出力と標準エラーのArtifact、終了状態、エラーを記録する
- ツール出力をSonobatへ取り込み、世界状態を更新する
- 親Actionの範囲内で必要になった作業を子Actionとして登録する
- 取得期限内に完了できない場合は、期限を更新するか、安全に再試行できる状態へ戻す

Workerに高度な能力登録、Worker間の調整、複雑な予算管理は持たせない。

これらの機能は、単純なWorkerでは処理できない事例が確認されてから検討する。

ただし、機能を減らしても実行時の安全確認は省けない。

WorkerはActionの実行直前に対象がEngagementの対象範囲内であることを確認し、許可された実行ファイルへ検証済みの引数配列を渡す。

Workerはシェル文字列を直接実行せず、子Actionによって親Actionの対象範囲を広げない。

## Sonobatが保持する世界状態

戦術管制とWorkerが判断に使う情報は、いずれもSonobatに保存する。

次の情報が「世界状態」を構成する。

| 情報 | 内容 |
|---|---|
| AttackDataGraph | 対象、サービス、接続先、入力、認証情報、脆弱性 |
| Artifact | ツール出力とグラフ更新の証跡 |
| Engagement | 対象範囲と実行規約 |
| Run | 一回の実行単位 |
| Action Queue | 未処理、処理中、完了した作業とその親子関係 |
| 実行履歴 | 実行者、入出力、終了状態、エラー、所要時間 |
| Finding | 発見事項と現在の状態 |

危険度の集計と履歴は現行スキーマに存在するが、初期の制御循環では必須としない。

## Sonobatが管理するAction Queue

Action Queueは当面Sonobatの一部としてSQLiteに保存する。

別のメッセージブローカーを追加すると、Actionの状態とSonobat内の実行履歴を二つのシステム間で同期する必要が生じる。

現時点ではその同期を必要とする規模や配信要件がないため、外部メッセージブローカーは導入しない。

Sonobatは次の操作を提供する。

- Actionの投入
- WorkerによるActionの取得
- 取得期限の更新
- Actionの完了、失敗、中止
- 期限切れActionの再取得
- 実行中Actionの重複排除

複数のWorkerが同じActionを同時に取得しないように、Actionの取得はデータベーストランザクション内で行う。

## Actionの親子関係

戦術管制が投入する作業を**起点Action**と呼ぶ。

Workerが起点Actionまたは別の子Actionから派生させた作業を**子Action**と呼ぶ。

```text
起点Action：Web攻撃面を調べる
 ├─ 子Action：ffufで接続先を探す
 │   ├─ 子Action：/adminの入力項目を調べる
 │   └─ 子Action：/adminをnucleiで検査する
 └─ 子Action：仮想ホストを探す
```

Workerは作業中に追加調査が必要だと判断した場合、現在のActionを親として子Actionを登録できる。

子Actionには次の制約を設ける。

- `parent_action_id` に現在のActionを指定する
- 親と同じ `engagement_id` を使う
- 原則として親と同じ `run_id` を使う
- 親の対象範囲を超えない
- 同じ内容の実行中Actionを重複して投入しない

親Actionは、自身の処理結果を記録した時点で完了とする。

子Actionの完了待ちと結果集約は戦術管制が世界状態を見て判断するため、初期実装では `waiting_children` のような状態を追加しない。

## Actionの状態遷移

初期実装では、現行スキーマの状態を維持する。

```text
queued ──取得──> running ──完了──> succeeded
  │                 │
  │                 ├─再試行──> queued
  │                 ├─失敗────> failed
  │                 └─中止────> canceled
  └─中止─────────────────────> canceled
```

WorkerがActionを取得すると、Sonobatは取得者と取得期限を記録する。

Workerは処理を続ける間、必要に応じて取得期限を更新する。

取得期限が切れたActionは、試行回数が残っている場合に限り、別のWorkerが再取得できる。

Workerは完了または失敗を記録するときに、対応する実行履歴も残す。

初期実装では世代番号を追加しない。

期限切れWorkerからの遅延更新が実際に競合を起こした場合に、世代番号などの競合防止方式を検討する。

## 世界状態が更新される流れ

```text
1. 戦術管制がSonobatから全体状況を読む
2. 戦術管制が起点Actionを投入する
3. Workerが自身の扱えるActionを取得する
4. Workerが対象範囲を確認してツールを実行する
5. Workerが実行履歴とArtifactを記録する
6. Workerがツール出力をSonobatへ取り込む
7. Workerが必要に応じて子Actionを投入する
8. WorkerがActionを完了または失敗にする
9. 戦術管制が更新後の世界状態から次のActionを決める
```

## 現行実装と追加機能

現行のv0.5.2には、次の要素が実装されている。

- `engagements`、`runs`、`action_queue`、`action_executions`
- `parent_action_id`
- 優先順位、重複排除、試行回数、取得者、取得期限
- Actionと実行履歴のリポジトリ
- `ops` MCPツール
- Artifactの取り込み
- AttackDataGraphとFindingのリポジトリ
- トランザクション内で一件のActionを取得する処理

ただし、現行実装のAction取得処理はActionの種類を指定できず、`queued` 状態だけを取得対象とする。

したがって、次の機能を追加する必要がある。

- Actionの種類を指定した取得
- 取得期限の更新
- 期限切れActionを `queued` へ戻す処理
- Actionの親子検索
- 親子のEngagementとRunが一致することの検証
- 独立したWorker
- 戦術管制

## 実装の順序

最初に、Actionの種類を指定した取得、取得期限の更新、期限切れActionの再取得、親子Actionの検証をSonobatへ追加する。

次に、許可されたコマンドの実行、実行履歴とArtifactの記録、結果の取り込み、子Actionの登録を行うWorkerを実装する。

最後に、全体状況を定期的に読み、起点Actionを投入する戦術管制を実装する。

この範囲にはHTTP接続、PostgreSQL対応、外部メッセージブローカー、複雑な予算管理を含めない。

これらは単一環境の構成で要件を満たせないと確認された場合に、別の設計変更として扱う。

## 未決事項

次の四点は、実装へ着手する前に決める必要がある。

1. Workerを一つの汎用プロセスにするか、Actionの種類ごとに分けるか。
2. Workerが子Actionとして登録できるActionの種類を制限するか。
3. 取得期限と更新間隔の既定値をいくつにするか。
4. 初期の戦術管制が、どの情報から次のActionを決めるか。
