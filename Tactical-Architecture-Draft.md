# MissionとActionによる戦術管制案

> 状態：検討用の草案。
> このページは設計判断と実装履歴を残す。
> 現行仕様は[[Architecture]]、実装状況は[[Implementation Status]]を正本とする。

## 設計の目的

従来のSonobatでは、一つのAgentが戦術の判断と個々の作業を兼ねていた。

この構成では、調査目的を管理する戦術管制と、個々の作業を処理するWorkerを分離する。

Sonobatは両者が共有するMCPサーバーとして、作業の構造、調査で得た情報、その根拠を保存する。

```text
                         戦術管制
             Missionの進捗と調査結果を確認する
                            │
                  次のActionを投入する
                            │
              ┌─────────────┼─────────────┐
              ▼             ▼             ▼
          SubAgent A    SubAgent B    SubAgent C
           Action A      Action B      Action C
              │             │             │
              └─────────────┼─────────────┘
                            ▼
                         Sonobat
              結果、根拠、作業履歴を保存する
                            │
                            ▼
                         戦術管制
```

## 用語

戦術管制が達成しようとする調査目的を**Mission**と呼ぶ。

Workerが処理する最小の作業単位を**Action**と呼ぶ。

Missionに属するActionと、Actionから派生した子Actionの構造を**Mission Tree**と呼ぶ。

調査で識別した対象、性質、関係を保持するグラフを**Attack Data Graph**と呼ぶ。

Action、Execution、Artifactの由来を追跡する構造を**Artifact Tree**と呼ぶ。

WorkerがArtifactから読み取った事実を**Observation**と呼ぶ。

Observationを根拠として管理する、対応または報告の対象を**Finding**と呼ぶ。

ペネトレーションテスト中に発見した認証情報を**Credential**と呼ぶ。

CredentialはAttack Data GraphのNodeとして保存し、Artifact Treeから発見の根拠を追跡する。

Actionを処理するSubAgentの役割を**Worker**と呼ぶ。

## 三つの構造

Sonobatは作業、調査対象、根拠を一つの構造へまとめない。

三つの構造は異なる問いに答える。

```text
Mission Tree                 Attack Data Graph
Mission                      Host
 ├─ Action                    └─ Network Endpoint
 │   └─ Child Action              └─ HTTP Origin
 └─ Action                            └─ Web Endpoint

Artifact Tree
Action
 └─ Execution
     └─ Artifact
         └─ Observation
             ├─ NodeとEdgeの根拠
             └─ Findingの根拠
```

Mission Treeは、何を目的として、どの作業を実行したかを表す。

Attack Data Graphは、何を発見し、対象同士がどのように関係するかを表す。

Artifact Treeは、どの実行結果から情報を読み取ったかを表す。

CredentialはAttack Data Graphに属し、Observationを介して根拠となるArtifactへ関連付ける。

## SonobatとAgentの境界

SonobatはMission、Action、Attack Data Graph、Artifact Tree、Observation、Findingを保存する。

Sonobatはこれらを検索し、登録し、関連付けるMCP操作を提供する。

Sonobatは戦術を決めず、SubAgentを起動せず、外部コマンドを実行しない。

戦術管制はSonobatを使うMCPクライアントの役割であり、特定のAgent製品には依存しない。

WorkerもMCPクライアントの役割であり、戦術管制が利用するAgent基盤のSubAgent機能で起動する。

SubAgentの起動方法と利用できるツールはAgent基盤ごとに異なるため、Sonobatの仕様では固定しない。

## 戦術管制の処理

戦術管制はMissionを作成し、目的、対象範囲、達成条件を設定する。

戦術管制はMissionの進捗、未完了Action、Attack Data Graph、Finding、実行履歴を読み、次のActionを決める。

独立して処理できるActionが複数ある場合、戦術管制は複数のSubAgentを並列に起動できる。

どのActionを同時に起動し、どの時点で再判断するかは戦術管制の実行時の判断とする。

Sonobatには並列実行のまとまりを表す単位を追加しない。

一部のActionが失敗した場合も、完了したActionのArtifactとObservationは保存し、次の判断に利用する。

戦術管制が使うAgent製品、SubAgentの最大並列数、再計画の方法はSonobatの仕様では定めない。

## Workerの処理

WorkerはAction IDからActionとAction Contextを取得し、そのActionだけを処理する。

Workerは次の順序で処理する。

1. Actionと関連する情報をSonobatから取得する。
2. 対象範囲と停止条件を確認する。
3. 許可された実行ファイルへ検証済みの引数配列を渡す。
4. ExecutionとArtifactをSonobatへ登録する。
5. Artifactを解釈し、ObservationをSonobatへ登録する。
6. 追加調査が必要であれば、現在のActionを親として子Actionを登録する。
7. Actionを完了または失敗にする。

WorkerはMission全体を再計画せず、別のMissionへActionを投入しない。

Workerが作成した子Actionは自動実行せず、戦術管制が内容を確認して実行を決める。

Workerはlease中のExecutionから子Actionを提案し、Sonobatは `proposed` 状態で保存する。

子Actionの対象は親Actionから継承するか、親の対象配下に限定する。

戦術管制が採用した子Actionだけを `queued` へ遷移させる。

## 一つのMCPでの役割分担

初期実装では、戦術管制とWorkerが一つのSonobat MCPを共有する。

SubAgentが親AgentのMCP接続を継承するAgent基盤でも、戦術管制からWorkerを起動できる構成を優先するためである。

MCP操作は戦術管制向けとWorker向けに分けるが、同じ接続へ公開する。

Worker向け操作ではAction IDを必須にし、そのActionに関連する情報と状態だけを扱う。

この入力制約はWorkerが局所作業から外れにくくするが、戦術管制向け操作の呼び出しを技術的に禁止しない。

初期実装の役割分離は、Action、SubAgentへの指示、MCP操作の入力制約による論理的な分離である。

Agent基盤がSubAgentごとのMCP操作制限へ対応した場合は、戦術管制向け操作とWorker向け操作を別profileとして公開できる。

profile分離は将来の選択肢であり、初期実装の前提にはしない。

## Missionの構造

Missionは実行コマンドや一回の並列実行を表さず、複数のActionを通して達成する調査目的を表す。

```json
{
  "id": "mission-123",
  "objective": "対象Webアプリケーションの攻撃面を明らかにする",
  "targets": [
    { "type": "node", "id": "http-origin-456" }
  ],
  "successConditions": [
    "到達可能なEndpointと入力点が記録されている",
    "調査結果の根拠となるArtifactを追跡できる"
  ],
  "stopConditions": [
    "Engagementの対象範囲を外れる",
    "追加の承認が必要になる"
  ]
}
```

Missionには次の情報を持たせる。

- Mission ID
- Engagement IDとRun ID
- 自然言語で記述した目的
- 対象を示す型付き参照の配列
- 達成条件
- 停止条件
- 状態
- 作成日時と完了日時

Missionの状態は、配下のActionがすべて完了したことだけでは決めない。

Missionの達成は戦術管制がAttack Data Graph、Finding、Artifactを確認して判断する。

SonobatはMissionの達成条件を機械的に判定しない。

## Actionの構造

ActionはWorkerが一回に処理する局所作業を表す。

```json
{
  "id": "action-123",
  "missionId": "mission-123",
  "parentActionId": null,
  "kind": "endpoint_discovery",
  "objective": "対象から未発見のEndpointを列挙する",
  "targets": [
    { "type": "node", "id": "http-origin-456" }
  ],
  "expectedOutputs": ["artifact", "observations"],
  "stopConditions": [
    "Missionの対象範囲を外れる",
    "追加の承認が必要になる"
  ]
}
```

Actionには次の情報を持たせる。

- Action IDとMission ID
- 親Action ID
- Actionの種類
- 局所作業の目的
- 対象を示す型付き参照の配列
- 期待する出力
- 停止条件
- Queue、lease、attempt、状態に関する情報

実行ファイルと引数はActionの自由記述から組み立てない。

Worker側の許可された実行方法か、Action種類ごとの検証済み変換によって決める。

## Mission Tree

Missionには一件以上のActionを所属させる。

WorkerがActionの処理中に追加作業を発見した場合は、同じMissionに子Actionを登録する。

子Actionは親と同じEngagement、Run、Missionを継承する。

```text
Mission：Webの攻撃面を明らかにする
 ├─ Action：HTTP Originを特定する
 ├─ Action：Endpointを探索する
 │   └─ 子Action：発見した管理画面を調査する
 └─ Action：入力点を抽出する
```

`mission_id` はActionが属する調査目的を表す。

`parent_action_id` は追加作業がどのActionから派生したかを表す。

## Action Context

WorkerがActionを処理するためにSonobatから取得する局所情報を**Action Context**と呼ぶ。

Action Contextには次の情報を含め、Issue 42で実装した。

- Actionと所属するMission
- 対象Node
- Actionの種類に応じた隣接NodeとEdge
- 関連するObservationとArtifact
- 既知のFinding
- EngagementとMissionの対象範囲
- 親Actionと先行するExecution

Action ContextはAttack Data Graph全体を返さない。

取得するEdgeの種類と深さはAction種類へ固定せず、Actionごとの要求と対象範囲から決める。

対象と無関係なCredentialやArtifactはAction Contextから除外する。

## Artifact TreeとObservation

Artifact Treeは、Actionの実行と取得したデータの由来を保存する。

```text
Action
 └─ Execution
     ├─ Artifact：標準出力
     ├─ Artifact：標準エラー
     └─ Artifact：ツールが生成したファイル
```

Artifactは原文を保持し、Artifactを解釈した結果はObservationとして別に保存する。

Artifactの内容はSonobatが管理する許可rootへ保存する。

Sonobatは容量上限とSHA-256を実データで検証し、管理領域外のファイルとシンボリックリンクによる逸脱を拒否する。

標準出力と標準エラーはBase64内容として登録できる。

`secret` に分類したArtifactは明示的に許可された取得だけに返す。

Observationには、内容、対象への参照、根拠となるArtifact ID、登録主体、確信度を持たせる。

同じArtifactを異なるWorkerが再解釈した場合も、原文を失わずにObservationを比較できる。

Attack Data GraphのNodeとEdge、およびFindingから根拠となるObservationを追跡できる。

Observationの保存、対応するNodeとEdgeの反映、Findingの作成または更新は一つのトランザクションで行う。

Finding Eventには根拠となるArtifact IDを保存する。

## WorkerによるArtifactの解釈

Sonobat Coreはnmap、ffuf、nucleiなどのツール名と出力形式を知らない。

WorkerはArtifactの形式を解釈してObservationを登録する。

```text
Artifact
 └─ Worker
        │
        ▼
   Observation
        │
        ├─ Attack Data Graph
        └─ Finding
```

Observationには根拠となるArtifactと登録主体を残す。

既存のnmap、ffuf、nuclei Parserとツール固有の取り込み処理は削除する。

## Attack Data Graphの拡張性

Attack Data Graphは型付きのNodeとEdgeを維持する。

型をなくして任意のJSONだけを保存すると、検索、重複排除、経路探索の意味が一定しないためである。

Node型とEdge型は追加できるようにし、Sonobat Coreを特定のツールや固定的な攻撃手順へ結び付けない。

Node型とEdge型の追加および意味の変更はMigrationで定義する。

PortはHost配下の固定的な階層ではなく、Network Endpointの属性として扱う。

Webの構造はNetwork Endpointと同一視せず、HTTP OriginとWeb Endpointを関係で接続する。

```text
Host
 └─ exposes → Network Endpoint（tcp/443）
                  └─ serves → HTTP Origin（https://example.test）
                                  └─ exposes → Web Endpoint（GET /admin）
```

この構造では、HTTPが既定外のPortで動作する場合と、一つのNetwork Endpointが複数のHTTP Originを提供する場合を表現できる。

HTTP以外のProtocolについても、必要なNode型とEdge型を拡張として追加する。

MissionとActionの対象は特定のNode型へ固定せず、型付き参照によってNode、Finding、Actionを指す。

### Credential

Credentialはパスワード、トークン、APIキー、秘密鍵、ハッシュなど、ペネトレーションテスト中に発見した認証情報を表すNodeである。

CredentialとPrincipal、認証先、到達可能な資源の関係はEdgeで表す。

```text
Artifact
 └─ Observation ─ asserts → Credential
                              ├─ belongs_to → Principal
                              ├─ valid_for → Service
                              └─ grants_access_to → Resource
```

Credential NodeはAttack Data Graphの一部として検索と経路探索の対象にする。

Artifact TreeはCredentialを発見した根拠を保持する。

## 処理の流れ

```text
1. 戦術管制がMissionを作成する
2. 戦術管制がMissionにActionを登録する
3. 戦術管制がAction IDを渡してSubAgentを起動する
4. WorkerがActionとAction Contextを取得する
5. Workerがツールを実行し、ExecutionとArtifactを登録する
6. WorkerがArtifactを解釈し、Observationを登録する
7. SonobatがObservationをAttack Data GraphまたはFindingへ関連付ける
8. Workerが必要に応じて子Actionを登録する
9. WorkerがActionを完了または失敗にする
10. 戦術管制がMissionの進捗、調査結果、未完了Actionを確認する
11. 戦術管制が次のActionを選ぶか、Missionを完了する
```

## 現行実装との差分

現行実装にはMission、Mission Tree、Action Queue、Execution、Artifact、Observation、Attack Data Graphがある。

MissionとActionの対象参照は型付きスキーマで検証し、参照先、Engagement所属、NodeとHostのscopeを確認する。

WorkerがAction単位のAction Contextを取得するMCP操作は実装済みである。

WorkerはArtifactをEngagement、Run、Mission、Action、Executionへ関連付けて保存できる。

ツール固有のParser、正規化処理、`ingest_file` はSonobat Coreから削除している。

Observationの保存、NodeとEdgeの反映、Findingの作成または更新は一つのトランザクションで実行する。

## Sonobatで実装する範囲

### MissionとAction

- Missionを保存するMigrationとRepositoryを追加する（実装済み）
- Actionへ `mission_id` を追加する（実装済み）
- Missionの作成、取得、更新、完了を扱うMCP操作を追加する（実装済み）
- Actionの入力を検証するZodスキーマを定義する（実装済み）
- Actionの型付き対象参照が存在し、MissionとEngagementの対象範囲に含まれることを検証する（実装済み）
- Mission TreeとAction Contextを取得するMCP操作を追加する（実装済み）
- 子Actionへ親のEngagement、Run、Missionを継承する（実装済み）
- 子Actionを自動実行せず、戦術管制が採用できる状態で保存する（実装済み）

### Artifact TreeとObservation

- Executionの開始と終了を登録するMCP操作を追加する（実装済み）
- 終了状態、終了コード、エラーをExecutionへ記録する（実装済み）
- 標準出力、標準エラー、生成ファイルをArtifactとして登録する（実装済み）
- ArtifactをEngagement、Run、Mission、Action、Executionへ関連付ける（実装済み）
- Observationを検証して登録するスキーマとMCP操作を追加する（実装済み）
- Observationから根拠となるArtifactと登録主体を追跡できるようにする（実装済み）
- Node、Edge、Findingを根拠となるObservationへ関連付ける（実装済み）
- Actionの終了とExecutionの終了を一つのトランザクションで保存する（実装済み）

### Attack Data Graph

- 汎用的なObservationからNodeとEdgeを登録する操作を追加する（実装済み）
- Node型とEdge型を拡張できる登録規約を定義する（実装済み）
- Network EndpointをAddress、Transport、Portの組で識別する（実装済み）
- HTTP OriginをScheme、Host名、Portの組で識別する（実装済み）
- Web EndpointをHTTP Origin、Method、Pathの組で識別する（実装済み）
- Inputを親Node、Location、Nameの組で識別する（実装済み）
- 既存のServiceとEndpointを残し、新モデルを追加するMigrationを定義する（実装済み）

### MCP操作

- 戦術管制向け操作とWorker向け操作を区別できる名前と入力スキーマにする（実装済み）
- Worker向けのExecutionとArtifactをlease中のActionへ関連付ける（実装済み）
- MissionとActionの対象がEngagementのscopeに含まれることを検証する（実装済み）
- 一つのMCP接続で戦術管制とSubAgentの双方が必要な操作を利用できるようにする（実装済み）
- MCP profileによる技術的な権限分離は将来構成とする

### Parserの削除

- Sonobat Coreが受け取るObservationの共通スキーマを定義する（実装済み）
- WorkerがArtifactを読み、Observationを登録するためのMCP操作を追加する（実装済み）
- 既存のnmap、ffuf、nuclei Parserとツール固有の取り込み処理を削除する（実装済み）

### テスト

- Missionの対象範囲と状態遷移を検証する（実装済み）
- ActionがMissionに所属し、子Actionが親のMissionを継承することを検証する（実装済み）
- Action Contextから対象外の機密情報を除外することを検証する（実装済み）
- ExecutionとArtifactからAction、Mission、Runまでの由来を検証する（実装済み）
- ObservationからArtifactと登録主体を追跡できることを検証する（実装済み）
- Node、Edge、Findingから根拠となるObservationを追跡できることを検証する（実装済み）
- 同じArtifactを再処理した場合の重複排除を検証する（実装済み）
- 同じPort上の異なるHTTP Originにある同一Pathを区別できることを検証する（実装済み）
- 異なる親Nodeにある同名Inputを区別できることを検証する（実装済み）

SubAgentの起動、戦術管制の判断、Workerによるコマンド実行、MCPクライアントの実装はSonobatの範囲に含めない。

## 確定した方針

- Missionの達成は戦術管制が判断する
- Action Contextで取得するEdgeの種類と深さはAction種類へ固定しない
- Observationの保存とAttack Data Graphへの反映は一つのトランザクションで行う
- Node型とEdge型の追加および変更はMigrationで定義する
- 既存のnmap、ffuf、nuclei Parserは削除する
- CredentialはAttack Data GraphのNodeとし、Artifact Treeから発見の根拠を追跡する
