# Sonobatアーキテクチャ

このページは現在の実装を記述する。

vNextの設計は[[vNext Target Architecture]]を参照する。

用語と責務は[[Terms and Responsibilities]]を参照する。

戦術管制とWorkerの連携は[[Tactical Controller and Worker]]を参照する。

未実装の拡張は[[Future Design]]を参照する。

## 文書の同期

実装と記述が競合する場合は、source、Migration、testを正とする。

MCP tool、schema、repository、entrypoint、環境変数を変更するときは、このページも同じ変更単位で更新する。

## 責務

Sonobatは、戦術管制とWorkerが運用情報、Attack Data Graph、評価、Artifactへの参照を共有するMCP Serverである。

Sonobatは外部コマンドを実行せず、SubAgentを起動せず、Missionの達成や仮説の採否を判断しない。

~~~text
戦術管制
  │ MissionとActionを管理する
  ▼
Sonobat tactical profile
  │
  ├─ Engagement
  ├─ Mission
  ├─ Action
  ├─ EntityとRelation
  ├─ Attack Hypothesis
  └─ Artifact path
  ▲
  │ Actionを処理して結果を登録する
Sonobat worker profile
  ▲
  │
Worker
~~~

戦術管制とWorkerは同じSQLite DBを共有する。

## 運用モデル

運用情報はEngagement、Mission、Actionの三階層で管理する。

~~~text
Engagement
 └─ Mission
     ├─ Action
     └─ Action
         └─ Child Action
~~~

RunとExecutionは現在のモデルに含めない。

Actionは状態、試行回数、lease所有者、lease期限、最終エラーを保持する。

Workerが提案した子Actionは proposed 状態で保存する。

戦術管制が採用するまで、poll_actionはその子Actionを返さない。

## Attack Data Graph

Attack Data GraphはEntityとRelationで構成する。

利用可能なEntity型は entity_kinds、Relation型は relation_kindsへMigrationで登録する。

Entityは型、自然キー、任意のproperties、根拠となるArtifact IDを持つ。

Relationは型、接続元Entity、接続先Entity、任意のproperties、根拠となるArtifact IDを持つ。

NodeとEdgeは現在のモデルに含めない。

### Credential

Password、Password Hash、Private Key、API Key、Token、CertificateはCredential Entityへ統合する。

種類は Credential.kind、値は Credential.valueへ保存する。

認可されたMCPクライアントのqueryには Credential.valueを保存値のまま返す。

サーバーログとMCP errorにはCredentialの値を出さない。

## 評価

攻撃仮説は attack_hypothesesへ保存する。

仮説は目的、前提条件、blocker、検証結果、状態、棄却理由、根拠Artifactを持つ。

状態変更は hypothesis_eventsへ追加し、検証または棄却に至った経緯を残す。

棄却した高コストな仮説も削除しない。

## Artifact

ツールの生出力と大容量ファイルはSQLiteへ格納しない。

Artifactテーブルは id、action_id、path の三列だけを持つ。

pathは SONOBAT_ARTIFACT_DIRを基準とする相対パスである。

既定のArtifact用ディレクトリは ~/.sonobat/artifacts/ である。

絶対パス、Artifact用ディレクトリの外へ出る相対パス、外部を指すシンボリックリンクは拒否する。

Workerはファイルを書き込んだ後、その相対パスを登録する。

## MCP profile

起動時に SONOBAT_PROFILEを必ず指定する。

値は tacticalまたは workerであり、full profileは存在しない。

### tactical

| Tool | 責務 |
|---|---|
| engagements | Engagementの作成と参照 |
| missions | Missionの作成、参照、完了、Tree取得 |
| actions | Actionの作成、参照、子Actionの採用 |
| query | EntityとRelationの参照 |
| mutate | EntityとRelationの登録 |
| evaluations | 攻撃仮説と検証結果の管理 |
| search_kb | Knowledge Baseの検索 |
| index_kb | Knowledge Baseの更新 |

### worker

| Tool | 責務 |
|---|---|
| worker | Actionの取得、期限更新、完了、Artifact登録、子Action提案 |
| query | EntityとRelationの参照 |
| mutate | EntityとRelationの登録 |
| evaluations | 仮説と検証結果の登録 |

## 永続化

SQLiteとbetter-sqlite3を使用する。

MigrationはPRAGMA user_versionで管理し、現在の最新版はv9である。

| 領域 | テーブル |
|---|---|
| 運用 | engagements、missions、actions |
| 対象モデル | entities、relations、entity_kinds、relation_kinds |
| 評価 | attack_hypotheses、hypothesis_events |
| 証跡参照 | artifacts |
| Knowledge Base | technique_docs、technique_docs_fts |

## Transport

現在はstdio transportだけを提供する。

src/index.tsがentrypointである。
