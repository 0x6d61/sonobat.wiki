# Sonobatを利用する戦術管制とWorker

> 状態：検討用の草案。
> このページは将来の構成案を示すものであり、現行版の実装状況は示さない。

## 構成の目的

Sonobatを介して、全体を判断する役割と個々の作業を実行する役割を分離する。

戦術管制とWorkerが共有する情報を**世界状態**と呼ぶ。

Sonobatへ登録する作業単位を**Action**と呼ぶ。

未処理のActionをWorkerへ渡す仕組みを**Action Queue**と呼ぶ。

全体の判断は戦術管制が担い、個々の作業は複数のWorkerが並列に処理する。

Workerの結果をSonobatへ保存すると、戦術管制は更新後の状態から次の作業を決められる。

戦術管制とWorkerは、Sonobatの実装に含まれるプロセスではない。

どちらもSonobatのMCPを利用する外部クライアントの役割であり、Codex、Claude Code、Hermes、専用プログラムのいずれでもよい。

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

この構成では、判断、実行、状態管理を別々の役割へ割り当てる。

**戦術管制**は、Engagement全体の状態を読み、次のActionを決めるMCPクライアントの役割である。

戦術管制は起点Actionの投入と不要なActionの中止を行うが、外部コマンドは実行しない。

**Worker**は、自身が扱えるActionを取得し、その局所的な作業を実行するMCPクライアントの役割である。

Workerはツールの実行結果をSonobatへ返すが、Engagement全体の戦術は決めない。

**Sonobat**は、戦術管制とWorkerが共有する状態を保存し、Action Queueの状態遷移をMCPで提供するサーバーである。

Sonobatは外部コマンドを実行せず、戦術も決めない。

この分担により、Workerを増やしても全体判断と共有状態の置き場所は変わらない。

## 戦術管制が扱う範囲

戦術管制は、AttackDataGraph、Finding、Run、Action Queue、実行結果からEngagement全体の状況を読む。

その状況から未調査箇所、危険度、進捗を評価し、次の起点Actionを投入する。

Workerの結果によって世界状態が変わった場合は、更新後の状態から次のActionを選び直す。

戦術管制が状態を確認する頻度と判断方法は、Sonobatの仕様では定めない。

## Workerが扱う範囲

Worker役のMCPクライアントは、Actionの取得から結果の記録までを担当する。

- 自身が扱える種類のActionだけを取得する
- 実行履歴、標準出力と標準エラーのArtifact、終了状態、エラーを記録する
- ツール出力をSonobatへ取り込み、世界状態を更新する
- 親Actionの範囲内で必要になった作業を子Actionとして登録する
- 取得期限内に完了できない場合は、期限を更新するか、安全に再試行できる状態へ戻す

Workerをどのようなプロセスやエージェントとして実装するかは、Sonobatの仕様では定めない。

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

SonobatはMCPツールとして次の操作を提供する。

- Actionの投入
- WorkerによるActionの取得
- 取得期限の更新
- Actionの完了、失敗、中止
- 期限切れActionの再取得
- 実行中Actionの重複排除
- 実行履歴の開始と終了
- Artifactの登録とAction実行への関連付け
- ツール出力の取り込みと由来の保存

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

## MCPを介した状態更新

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

## 現行実装との差分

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

実行履歴のリポジトリは作成と完了を実装しているが、MCPの `ops` は実行履歴の取得と一覧だけを公開している。

`ingest_file` はArtifactを作成できるが、Engagement、Run、Action実行との関連を保存しない。

したがって、次の機能を追加する必要がある。

- Actionの種類を指定した取得
- 取得期限の更新
- 期限切れActionを `queued` へ戻す処理
- Actionの親子検索
- 親子のEngagementとRunが一致することの検証
- 実行履歴を開始して完了するMCP操作
- 標準出力と標準エラーのArtifactを登録するMCP操作
- Artifactと取り込み結果へEngagement、Run、Action実行の由来を保存する処理

## Sonobatで最初に実装する範囲

この段階では、SonobatのAction QueueとMCPツールだけを変更する。

### Actionの取得

- Workerが処理できるActionの種類を指定して取得できるようにする
- 優先順位と投入時刻による現行の取得順序を維持する
- 複数のWorkerが同じActionを取得しないことをトランザクションで保証する

### 取得期限の管理

- 取得中のWorkerだけが取得期限を更新できるようにする
- 取得期限が切れたActionを再取得可能な状態へ戻す
- 試行回数が上限に達したActionは失敗として扱う
- 取得者が一致しない完了要求と失敗要求を拒否する

### 子Actionの管理

- `parent_action_id` で親Actionを指定して子Actionを投入できるようにする
- 親Actionの存在を検証する
- 親子の `engagement_id` が一致することを検証する
- `run_id` を指定する場合は親子で一致することを検証する
- 親から `engagement_id` と `run_id` を継承する子Action投入操作を追加する
- 直接の子Action一覧とActionの系統を取得できるようにする

### MCPツール

- `poll_action` に処理可能なAction種類の指定を追加する
- 取得期限を更新する操作を `ops` に追加する
- 子Actionを投入する操作を `ops` に追加する
- 子Action一覧またはActionの系統を取得する操作を `ops` に追加する
- 実行履歴を開始する操作を `ops` に追加する
- 実行履歴へ終了状態、終了コード、エラー、Artifactを記録する操作を `ops` に追加する
- 標準出力と標準エラーをArtifactとして登録する方法を追加する
- `ingest_file` に `engagementId`、`runId`、`actionExecutionId` を関連付ける入力を追加する
- 既存のMCPツールと標準入出力接続の後方互換性を維持する

### 由来の保存

- 実行履歴をActionとRunへ関連付ける
- 標準出力と標準エラーのArtifactを実行履歴へ関連付ける
- 取り込んだArtifactをEngagement、Run、Action実行へ関連付ける
- 取り込みで作成または更新したNodeとEdgeをArtifactへ関連付ける
- Actionの完了または失敗と実行履歴の終了を一つのトランザクションで保存する

### テスト

- Action種類による取得対象の絞り込みを検証する
- 複数Workerによる取得競合を検証する
- 取得期限の更新と期限切れ後の再取得を検証する
- 取得者が異なる更新、完了、失敗の拒否を検証する
- 親が存在しない子Actionの拒否を検証する
- EngagementまたはRunが親と異なる子Actionの拒否を検証する
- 重複排除と再試行回数の境界を検証する
- MCPを介した実行履歴の開始と終了を検証する
- ArtifactからAction実行までの由来を検証する
- 実行履歴の終了とActionの状態更新が同時に成功または失敗することを検証する

Workerによるコマンド実行、戦術管制の判断、MCPクライアントの実装は、この範囲に含めない。

HTTP接続、PostgreSQL対応、外部メッセージブローカーも、この範囲に含めない。

## 未決事項

次の六点は、Sonobatの実装へ着手する前に決める必要がある。

1. `poll_action` が単一のAction種類と複数のAction種類のどちらを受け取るか。
2. 期限切れActionを取得処理の中で回収するか、専用MCP操作で回収するか。
3. 取得期限と更新間隔の既定値をいくつにするか。
4. 子Action専用の投入操作を追加するか、既存の `enqueue_action` を拡張するか。
5. 標準出力と標準エラーをファイルパスで登録するか、MCPの内容として登録するか。
6. Actionの完了と実行履歴の終了を一つのMCP操作にするか、別々の操作にするか。
