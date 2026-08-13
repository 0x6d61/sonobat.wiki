# Sonobatアーキテクチャ

このページはIssue 36のfeature branchにおける実装を基準とする。

検討中の設計は[[Tactical Architecture Draft]]を参照する。

## 文書の同期ルール

実装と記述が競合する場合は、`src/`、Migration、testを正とする。

MCP tool、resource、schema、repository、transport、entrypoint、環境変数を変更するときは、このページと[[Implementation Status]]を同じ変更単位で更新する。

## 責務

Sonobatは、戦術管制とWorkerがMission、Action、Attack Data Graph、Artifact Treeを共有するMCP Serverである。

Sonobatは調査目的、作業キュー、調査結果、根拠、FindingをSQLiteへ保存する。

Sonobatは戦術を判断せず、SubAgentを起動せず、外部コマンドを実行しない。

WorkerはSonobatの外部でArtifactを解釈し、Observationとして登録する。

## 実装構成

```text
                  戦術管制
                     │
              MissionとAction
                     │
                     ▼
              Sonobat MCP Server
       ┌─────────────┼─────────────┐
       │             │             │
 Mission Tree  Attack Data Graph  Artifact Tree
       │             │             │
       └─────────────┼─────────────┘
                     │
                     ▼
            SQLite（Migration v8）
                     ▲
                     │
                  Worker
        Execution、Artifact、Observation
```

`src/index.ts`がstdio transportのentrypointである。

HTTP entrypointとPostgreSQL adapterは存在しない。

## Mission Tree

Missionは戦術管制が達成しようとする調査目的である。

ActionはWorkerが処理する最小作業である。

```text
Mission
 ├─ Action
 │   └─ Child Action
 └─ Action
```

Actionの `mission_id` は所属するMissionを表す。

Actionの `parent_action_id` は作業が派生した経緯を表す。

子Actionは親のEngagement、Run、Missionを継承する。

Workerが提案した子Actionは `proposed` 状態で保存し、`poll_action` の取得対象に含めない。

子Actionが対象を省略した場合は親Actionの対象を継承し、対象を指定した場合は親の対象またはその配下のNodeだけを許可する。

戦術管制が `ops` MCP toolの `adopt_action` 操作で採用すると、子Actionを `queued` へ遷移させる。

Missionの達成は戦術管制が判断し、Sonobatは達成条件を機械的に判定しない。

MissionとActionの対象は `node`、`finding`、`action` の型付き参照として検証する。

参照先の存在、Engagement所属、明示されたNodeまたはHostのscopeを登録時に検証する。

## Attack Data Graph

Attack Data Graphは型付きの `nodes` と `edges` で構成する。

Node型とEdge型の追加および意味の変更はMigrationで定義する。

v6では `graph_node_kinds` と `graph_edge_kinds` に利用可能な型を登録する。

Credentialはペネトレーションテスト中に発見した認証情報を表すNodeである。

CredentialとService、Endpointなどの関係はEdgeで表す。

Credentialを発見した根拠はObservationからArtifact Treeへ追跡する。

Network EndpointはHost、Transport、Portの組で識別する。

HTTP OriginはNetwork Endpoint、Scheme、Host名、Portの組で識別する。

Web EndpointはHTTP Origin、Method、Pathの組で識別する。

Migration v8は既存ServiceとEndpointを残しながら新モデルのNodeとEdgeを作成する。

## Artifact Tree

Artifact TreeはActionの実行と、調査結果の由来を表す。

```text
Action
 └─ Execution
     └─ Artifact
         └─ Observation
             ├─ Node
             ├─ Edge
             └─ Finding
```

ObservationはWorkerがArtifactから読み取った事実である。

`observe` MCP toolはObservationの保存、NodeとEdgeの反映、Findingの作成または更新、各要素の関連付けを一つのトランザクションで実行する。

いずれかの反映に失敗した場合は、同じ操作で追加または更新したObservation、Node、Edge、Finding、Finding Eventを残さない。

Finding Eventには根拠となるArtifact IDを保存する。

Workerは `worker` MCP toolでExecutionを開始し、標準出力、標準エラー、生成ファイルをArtifactとして登録する。

Workerが内容をBase64で渡した場合、Sonobatは `SONOBAT_ARTIFACT_DIR` 配下へ権限 `0600` で保存する。

既存ファイルを登録する場合は、シンボリックリンクを解決した実体が同じ管理領域内にある通常ファイルだけを受け付ける。

Sonobatは実データからSHA-256を計算し、Workerが指定した値と一致しないArtifactを拒否する。

Artifact一件の上限は `SONOBAT_ARTIFACT_MAX_BYTES` で設定し、既定値を10 MiBとする。

Workerは `poll_action` へ対応可能なAction種類を渡し、その種類に一致するActionだけを取得する。

長時間のActionでは、lease所有者が `worker` MCP toolで期限を更新する。

期限切れのActionはQueueへ戻し、別のWorkerが再取得できる。

ArtifactにはEngagement、Run、Mission、Action、Executionの参照を保存する。

Executionを終了するときはlease所有者と期限を検証し、ExecutionとActionを一つのトランザクションで更新する。

失敗したActionは既存の再試行規則に従ってQueueへ戻す。

## Action Context

Action ContextはWorkerが一つのActionを処理するために取得する局所情報である。

`missions` MCP toolの `context` 操作は、Action、Mission、対象Node、関連Edgeを返す。

Action ContextにはEngagementのscopeとpolicy、親Action、先行Execution、Observation、Artifact、Findingも含める。

取得するEdgeの種類と深さはAction種類へ固定しない。

呼び出しごとに対象Node、Edgeの種類、深さを指定する。

Credential Nodeと `secret` に分類されたArtifactは、明示的に要求しない限り返さない。

## Parserを持たない入力

Sonobat Coreはnmap、ffuf、nucleiの出力形式を解釈しない。

専用Parser、normalizer、`ingest_file` はIssue 34で削除した。

Workerが任意のArtifactを解釈し、共通のObservation形式でSonobatへ登録する。

`propose` が返すAction種類にも特定の実行ツール名を含めない。

## 永続化

SQLiteと `better-sqlite3` を使用し、`PRAGMA foreign_keys = ON` と `PRAGMA user_version` でMigrationを管理する。

主要テーブルは次のとおり。

| 領域 | テーブル |
|---|---|
| Mission Tree | `missions`, `action_queue` |
| Artifact Tree | `action_executions`, `artifacts`, `observations` |
| Observationの由来 | `observation_nodes`, `observation_edges`, `observation_findings` |
| Attack Data Graph | `nodes`, `edges`, `graph_node_kinds`, `graph_edge_kinds` |
| Operation | `engagements`, `runs` |
| FindingとRisk | `findings`, `finding_events`, `risk_snapshots` |
| Knowledge Base | `technique_docs`, `technique_docs_fts` |

Migration v6はMission、ActionのMission所属、Observationの由来、Node型とEdge型の登録表を追加する。

Migration v7はArtifactへMission、Action、Media Type、機密区分を追加する。

Migration v8はNetwork Endpoint、HTTP Origin、Web Endpointと関連Edgeを追加する。

## MCP interface

現在はstdio transportのみを提供する。

### Tools

| Tool | 責務 |
|---|---|
| `query` | Node一覧、詳細、Graph走査、summary、attack-path preset |
| `mutate` | NodeとEdgeの追加、Nodeの更新と削除 |
| `propose` | Graphの欠損に基づくAction候補 |
| `search_kb` | HackTricksの全文検索 |
| `index_kb` | HackTricksの取得と増分index |
| `ops` | Engagement、Run、Action Queue、Execution |
| `findings` | Finding、Finding Event、Risk Snapshot |
| `missions` | Mission、Mission Tree、Action Context |
| `observe` | ObservationとGraph変更の原子的登録 |
| `worker` | Executionの開始、Artifact登録、ExecutionとActionの終了 |

### Resources

| URI | 内容 |
|---|---|
| `sonobat://nodes` | Node一覧 |
| `sonobat://nodes/{id}` | Node、Edge、隣接Node |
| `sonobat://summary` | Node、Edge、Artifactの件数 |
| `sonobat://techniques/categories` | Technique category一覧 |

## Source layout

```text
src/
├── index.ts
├── db/
│   ├── migrate.ts
│   ├── migrations/       # v0からv8
│   └── repository/       # Mission、Action、Observation、Graph、Operation
├── engine/               # propose、KB index、Git、data-dir
├── mcp/
│   ├── server.ts
│   ├── resources.ts
│   └── tools/
└── types/
```

## 未実装の構成

- MCP Streamable HTTP transport
- SQLiteとPostgreSQLを選択するadapter
- MCP profileによる戦術管制とWorkerの技術的な権限分離
- scheduler、finding materializer、risk aggregator

Workerを実装する場合もMCP Serverに任意コマンド実行を混在させない。
