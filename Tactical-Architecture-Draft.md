# MissionとWaveによる戦術管制案

> 状態：検討用の草案。
> このページは将来の構成案を示すものであり、現行版の実装状況は示さない。

## 分離の目的

従来のSonobatでは、一つのAgentが全体状況の判断と個々のActionの実行を兼ねていた。

この構成では、全体を判断する戦術管制と、局所問題を処理するWorkerを分離する。

戦術管制は一回の判断で並列実行できるAction群を作り、各ActionをMissionとしてSubAgentへ渡す。

SubAgentの結果をSonobatへ保存した後、戦術管制は更新後の世界状態から次のAction群を作る。

```text
                       戦術管制
                  世界状態を読み、Waveを作る
                           │
                ┌──────────┼──────────┐
                ▼          ▼          ▼
            Mission A  Mission B  Mission C
                │          │          │
            SubAgent A  SubAgent B  SubAgent C
                │          │          │
                └──────────┼──────────┘
                           ▼
                        Sonobat
                    世界状態と証跡を更新
                           │
                           ▼
                       戦術管制
```

## 用語

戦術管制とWorkerが共有する情報を**世界状態**と呼ぶ。

Sonobatへ登録する作業単位を**Action**と呼ぶ。

Workerへ渡すActionの目的、対象、既知の事実、期待する出力、停止条件をまとめたものを**Mission**と呼ぶ。

戦術管制が同じ時点の世界状態から作り、並列実行するAction群を**Wave**と呼ぶ。

Missionを処理するSubAgentの役割を**Worker**と呼ぶ。

## SonobatとAgentの境界

SonobatはMCPサーバーとして世界状態、Wave、Action、Mission、実行履歴、Artifactを保存する。

Sonobatは世界状態の検索、Missionの取得、結果の登録に必要なMCPツールを提供する。

Sonobatは戦術を決めず、SubAgentを起動せず、外部コマンドを実行しない。

戦術管制はSonobatを使うMCPクライアントの役割であり、Codex、Claude Code、Hermes、専用プログラムのいずれでもよい。

WorkerもMCPクライアントの役割であり、戦術管制が利用するAgent基盤のSubAgent機能で起動する。

SubAgentの起動方法と利用できるツールはAgent基盤ごとに異なるため、Sonobatの仕様では固定しない。

## 戦術管制の処理

戦術管制は、Sonobatから世界状態と未完了Actionを読み、次に調べる局所問題を選ぶ。

独立して処理できる局所問題は同じWaveへまとめ、それぞれをMissionとして登録する。

戦術管制はMission IDを渡してSubAgentを起動し、各SubAgentの終了を待つ。

Wave内のSubAgentが終了した後、戦術管制はSonobatから世界状態を読み直す。

一部のMissionが失敗した場合も、成功したMissionの結果は世界状態へ残し、次のWaveを決める材料にする。

戦術管制が使うAgent製品、SubAgentの最大並列数、再計画の方法はSonobatの仕様では定めない。

## Workerの処理

WorkerはMission IDからMissionを取得し、その局所問題だけを処理する。

Workerは次の順序で処理する。

1. Missionと関連する局所情報をSonobatから取得する。
2. 対象と停止条件を確認する。
3. 許可された実行ファイルへ検証済みの引数配列を渡す。
4. 実行履歴とArtifactをSonobatへ登録する。
5. ツール出力をSonobatへ取り込む。
6. 追加調査が必要であれば、現在のActionを親として子Actionを登録する。
7. Actionを完了または失敗にする。

WorkerはEngagement全体を再計画せず、別の起点Actionを投入しない。

ただし、この役割分離が技術的な権限制約になるかは、SubAgentごとにMCPツールを制限できるかどうかに依存する。

制限できないAgent基盤では、MissionとSubAgentへの指示による論理的な分離として扱う。

## 一つのMCPでの役割分担

初期実装では、戦術管制とWorkerが一つのSonobat MCPを共有する。

SubAgentが親AgentのMCP接続を継承するAgent基盤でも、戦術管制からWorkerを起動できる構成を優先するためである。

MCP操作は戦術管制向けとWorker向けに分けるが、同じ接続へ公開する。

Worker向け操作ではMission IDとAction IDを必須にし、そのMissionに関連する局所情報と状態だけを扱う。

この制約はWorkerが局所問題から外れにくくするが、戦術管制向け操作の呼び出しを技術的に禁止しない。

初期実装の役割分離は、Mission、SubAgentへの指示、MCP操作の入力制約による論理的な分離である。

Agent基盤がSubAgentごとのMCPツール制限へ対応した場合は、戦術管制向け操作とWorker向け操作を別profileとして公開できる。

profile分離は将来の選択肢であり、初期実装の前提にはしない。

## Missionの構造

Missionは実行コマンドそのものではなく、Workerが処理する局所問題を表す。

```json
{
  "actionId": "action-123",
  "waveId": "wave-4",
  "kind": "endpoint_discovery",
  "objective": "対象サービスの未発見Endpointを列挙する",
  "targets": [
    { "type": "node", "id": "service-456" }
  ],
  "knownFactNodeIds": ["host-123", "service-456"],
  "expectedOutputs": ["artifact", "endpoint_nodes", "execution_result"],
  "stopConditions": [
    "Engagementの対象範囲を外れる",
    "追加の承認が必要になる"
  ]
}
```

Missionには次の情報を持たせる。

- Action IDとWave ID
- Actionの種類
- 自然言語で記述した目的
- 対象を示す型付き参照の配列
- Workerへ提示する既知の事実を表すNode IDの配列
- 期待する出力
- 停止条件
- 親Action ID

実行ファイルと引数はMissionの自由記述から組み立てない。

Worker側の許可された実行方法か、Action種類ごとの検証済み変換によって決める。

## グラフの粒度

現行のService Nodeは、Host、Transport、Portの組で識別する。

HTTP Endpoint Nodeは、Service、Method、Pathの組で識別する。

この粒度は、スキャンで観測した事実を重複なく保存する用途には合っている。

しかし、Missionの対象をService一件へ固定すると、Host全体、複数Service、特定Endpoint、特定Input、攻撃経路全体を扱えない。

Missionは特定のNode種類へ固定せず、`targets` で一件以上の対象を参照する。

`targets` の各要素には対象の種類とIDを持たせる。

初期実装では `node`、`finding`、`action` を対象の種類として認める。

Findingは運用テーブルにあり、ActionはAction Queueにあるため、すべての対象をNode IDとして表すことはできない。

| Missionの例 | 対象Node |
|---|---|
| HostのServiceを列挙する | Host |
| 一つのServiceからEndpointを探す | Service |
| 複数のWeb Serviceを比較する | 複数のService |
| Endpointの入力を探す | Endpoint |
| Inputの値を検証する | Input |
| Findingを再検証する | Findingと関連するVulnerability Node |
| 攻撃経路を検証する | 経路を構成する複数のNode |

PortはServiceの属性であり、Missionの最上位単位にはしない。

同じPortでもHostが異なれば別のServiceであり、同じServiceでも複数のEndpointとInputを持つためである。

Mission専用に対象そのものを複製せず、型付き参照によって既存のNode、Finding、Actionを指す。

Action Contextを作るときに、`targets` から必要なNode、隣接Edge、Finding、先行Actionを取得する。

## HTTPデータモデルの粒度

現行モデルではServiceをHost、Transport、Portの組で識別する。

Serviceが表すのはネットワーク上の接続点であり、この識別方法は維持する。

しかし、一つのHTTP Serviceは複数のHost名とWebアプリケーションを提供できる。

現行Endpointの自然キーはService、Method、Pathの組であるため、同じService上の異なるHost名に同じPathがあると一つのEndpointへ畳み込まれる。

現行Inputの自然キーもService、Location、Nameの組であるため、異なるEndpointにある同名Inputを区別できない。

この問題を解くため、ServiceとEndpointの間に**HTTP Origin**を表すNodeを置く。

HTTP OriginはScheme、Host名、Portの組を表す。

```text
Host
 └─ Service（tcp/443）
     ├─ HTTP Origin（https://www.example.test:443）
     │   └─ Endpoint（GET /admin）
     │       └─ Input（query: id）
     └─ HTTP Origin（https://api.example.test:443）
         └─ Endpoint（GET /admin）
             └─ Input（query: id）
```

Endpointの自然キーはHTTP Origin、Method、Pathの組へ変更する。

Endpoint固有のInputはEndpoint、Location、Nameの組で識別する。

複数のEndpointで同じ入力概念を共有したい場合は、同一Nodeへ畳み込まず、別の関連Edgeまたは共通概念Nodeで表現する。

既存の `vhost` をHTTP Originへ拡張するか、新しい `http_origin` Nodeを追加するかはMigration設計で決める。

SchemeとPortを含まない現行 `vhost` はHTTP Originと同じ意味ではないため、名前だけを置き換えることはできない。

HTTP以外のServiceは、現時点ではService単位のまま扱う。

共有フォルダー、データベース、認証Realmなど、Service配下の資源を区別する必要が生じたProtocolについてだけNodeを追加する。

## Action Context

WorkerがMissionを処理するためにSonobatから取得する局所情報を**Action Context**と呼ぶ。

Action Contextには次の情報を含める。

- Mission
- 対象Node
- Missionの種類に応じた隣接NodeとEdge
- 関連するObservationとArtifact
- 既知のFinding
- Engagementの対象範囲と実行規約
- 親Actionと先行する実行結果

Action Contextはグラフ全体を返さない。

Missionの種類と対象Nodeから必要な範囲を決め、対象と無関係な認証情報やArtifactを除外する。

## Waveの構造

WaveはRunの中に作成する。

```text
Run
 ├─ Wave 1
 │   ├─ Action A
 │   ├─ Action B
 │   └─ Action C
 ├─ Wave 2
 │   ├─ Action D
 │   └─ Action E
 └─ Wave 3
     └─ Action F
```

Waveには次の情報を持たせる。

- Engagement IDとRun ID
- Wave番号
- 作成時点の世界状態を識別する情報
- 状態
- 作成日時と完了日時

Actionには `wave_id` を追加し、どの判断時点で作られたMissionかを追跡する。

Waveの状態は `planned`、`running`、`completed`、`partial`、`canceled` とする。

一つ以上のActionが失敗しても、他のActionの結果を利用できる場合は `partial` とする。

## Actionの親子関係

戦術管制がWaveへ登録するActionを**起点Action**と呼ぶ。

WorkerがMissionの処理中に派生させたActionを**子Action**と呼ぶ。

子Actionは親と同じEngagementとRunを継承する。

子Actionは原則として親と同じWaveへ属するが、戦術管制の再判断が必要な場合はQueueへ残し、次のWaveで採用する。

初期実装では、Workerが作成した子Actionを自動実行しない。

戦術管制が世界状態と子Actionを確認し、実行するActionを次のWaveへ登録する。

この扱いにより、Workerが局所問題の範囲を超えてSubAgentを増殖させることを防ぐ。

## 状態更新の流れ

```text
1. 戦術管制が世界状態を読む
2. 戦術管制がWaveとMissionを登録する
3. 戦術管制がMission IDを渡してSubAgentを起動する
4. WorkerがMissionとAction Contextを取得する
5. Workerがツールを実行する
6. Workerが実行履歴、Artifact、取り込み結果を登録する
7. Workerが必要に応じて子Actionを登録する
8. WorkerがActionを完了または失敗にする
9. 戦術管制がWaveの結果と更新後の世界状態を読む
10. 戦術管制が次のWaveを作る
```

## 現行実装との差分

現行のv0.5.2にはRun、Action Queue、`parent_action_id`、実行履歴、Artifact、AttackDataGraphがある。

Actionの目的と対象は自由形式の `params_json` に保存できるが、Missionとして検証するスキーマはない。

Waveを保存するテーブルと、ActionをWaveへ関連付ける列はない。

WorkerがMission単位の局所情報を取得するMCP操作もない。

実行履歴のRepositoryは作成と完了を実装しているが、MCPでは取得と一覧だけを公開する。

`ingest_file` はArtifactを作成できるが、Engagement、Run、Action実行との関連を保存しない。

## Sonobatで実装する範囲

### Mission

- MissionのZodスキーマを定義する
- `params_json` へMissionを保存し、読み書き時に検証する
- `targets` の型付き参照と `knownFactNodeIds` が存在することを検証する
- 対象がEngagementの対象範囲に含まれることを検証する
- MissionとAction Contextを取得するMCP操作を追加する

### HTTPデータモデル

- HTTP Originを表すNodeとEdgeを定義する
- HTTP OriginをScheme、Host名、Portの組で識別する
- EndpointをHTTP Origin、Method、Pathの組で識別する
- Endpoint固有のInputをEndpoint、Location、Nameの組で識別する
- 既存のService配下にあるEndpointとInputを移行するMigrationを追加する
- ffufとnucleiの正規化処理でHTTP Originを解決する
- Virtual Host探索結果をHTTP Originへ関連付ける

### Wave

- Waveを保存する新しいMigrationを追加する
- Actionへ `wave_id` を追加する
- Waveの作成、開始、完了、中止、一覧を扱うRepositoryを追加する
- WaveとMissionを登録するMCP操作を追加する
- WaveごとのActionと実行結果を取得するMCP操作を追加する

### MCP操作

- 戦術管制向け操作とWorker向け操作を区別できる名前と入力スキーマにする
- Worker向け操作でMission IDとAction IDを必須にする
- Worker向け操作がMission外のAction、Node、Findingを更新しないことを検証する
- 一つのMCP接続で戦術管制とSubAgentの双方が必要な操作を利用できるようにする
- 将来profileを追加できるよう、共通処理をMCP登録部分から分離する

### 実行履歴とArtifact

- 実行履歴を開始するMCP操作を追加する
- 終了状態、終了コード、エラー、Artifactを記録して実行履歴を終了するMCP操作を追加する
- 標準出力と標準エラーをArtifactとして登録する方法を追加する
- `ingest_file` に `engagementId`、`runId`、`actionExecutionId` を追加する
- 取り込んだArtifactをEngagement、Run、Action実行へ関連付ける
- Actionの完了または失敗と実行履歴の終了を一つのトランザクションで保存する

### 子Action

- 親からEngagementとRunを継承する子Action登録操作を追加する
- 親Actionと対象Nodeの存在を検証する
- 子Actionを自動実行せず、戦術管制が次のWaveへ採用できる状態で保存する
- 親子関係とActionの系統を取得できるようにする

### テスト

- Missionスキーマと型付き対象参照の検証を行う
- Host、Service、Endpoint、Input、Finding、複数対象を指定したMissionを検証する
- 同じPort上の異なるHTTP Originにある同一Pathを区別できることを検証する
- 異なるEndpointにある同名Inputを区別できることを検証する
- Waveの状態遷移とActionの関連付けを検証する
- 戦術管制向け操作とWorker向け操作の入力範囲を検証する
- Worker向け操作がMission外の状態を変更できないことを検証する
- Workerが対象外NodeのAction Contextを取得できないことを検証する
- 実行履歴とArtifactからAction、Wave、Runまでの由来を検証する
- 子Actionが親のEngagementとRunを継承することを検証する

SubAgentの起動、戦術管制の判断、Workerによるコマンド実行、MCPクライアントの実装はSonobatの範囲に含めない。

## 未決事項

次の五点は実装前に決める必要がある。

1. Wave作成時点の世界状態を、時刻、連番、監査Event IDのどれで識別するか。
2. Workerが登録した子Actionを同じWaveへ追加できる条件を設けるか、常に次のWave候補とするか。
3. Action Contextで辿るEdgeの種類と深さをAction種類ごとに固定するか。
4. Missionの期待する出力と停止条件を列挙値にするか、自然言語を許可するか。
5. 既存の `vhost` をHTTP Originへ拡張するか、新しい `http_origin` Nodeを追加するか。
