# Sonobat Core Model

このページは、Sonobatの現行設計を定義するcanonical documentである。

Sonobatは、認可されたペネトレーションテスト中の調査結果を保持、検索するMCP Serverである。

AI Agentのコンテキスト外に調査状態を保存する外部作業記憶として機能する。

Sonobat自身は、調査を計画せず、外部ツールを実行せず、次の調査を決めない。

## Coreの範囲

Sonobat Coreは、次の五つの要素だけを扱う。

```text
Assessment
│
├── Entity
│     └── Relation
│
├── Activity
│
└── Artifact
```

Assessmentは、一つのHTBマシンまたはペネトレーションテスト案件を表すnamespaceである。

Entity、Relation、Activity、Artifactは、必ず一つのAssessmentに属する。

Coreは、確認済み情報、調査履歴、生データへの参照の保存と検索に集中する。

## Assessment

Assessmentは、同じDBに複数の調査を保存するための境界である。

Assessmentは、識別子、名前、作成時刻、更新時刻を持つ。

Assessmentの識別子は、全てのCore操作で`assessmentId`として指定する。

## EntityとRelation

調査対象について確認できた情報は、Entityとして保存する。

Entityの例は、IPアドレス、ホスト名、ドメイン、ポート、プロトコル、サービス、Webアプリケーション、Web endpoint、アカウント、Credential、脆弱性である。

現行schemaで登録できるEntity kindは、次の通りである。

- **ip_address**：確認したIPアドレスを表す。
- **host**：IPアドレスや名前で識別したホストを表す。
- **virtual_host**：HTTPのHostヘッダーや名前ベースの仮想ホストを表す。
- **network_endpoint**：ホストから到達できるtransport endpointを表す。
- **service**：network endpoint上で稼働するサービスを表す。
- **application**：確認したWebアプリケーションやその他のアプリケーションを表す。
- **web_endpoint**：HTTP methodとpathで識別するWeb endpointを表す。
- **account**：確認したユーザーやサービスアカウントを表す。
- **credential**：アカウントやサービスに関連するCredentialを表す。
- **vulnerability**：確認した脆弱性を表す。

この一覧にないkindは、EntityRepositoryから登録できない。

Vhostは`virtual_host` Entityとして登録し、scheme、hostname、portをpropertiesへ保存する。

```text
kind: virtual_host
naturalKey: vhost:https://app.example.com:443
properties:
  hostname: app.example.com
  scheme: https
  port: 443
```

Entity間の確認済みの関係は、Relationとして保存する。

```text
Host
  └─ EXPOSES → Port 80
                  └─ RUNS → HTTP Service
                                └─ SERVES → Web Application
```

Entityの最小形は、次の情報を持つ。

```text
Entity
  id
  assessmentId
  kind
  naturalKey
  properties
  createdAt
  updatedAt
```

Relationの最小形は、次の情報を持つ。

```text
Relation
  id
  assessmentId
  kind
  sourceEntityId
  targetEntityId
  properties
  createdAt
```

Entityの`naturalKey`は、Assessment内で一意とする。

```text
UNIQUE(assessment_id, natural_key)
```

Relationのsourceとtargetは、Relationと同じAssessmentに属する。

別Assessmentに属するEntityをRelationで接続する操作は拒否する。

未確認の推測は、EntityやRelationとして保存しない。

Credentialは、Entityの一種として扱う。

Credentialの実値を、通常のログ、エラー、ファイル名、natural keyへ含めない。

## Activity

実行した調査と、その結果はActivityとして記録する。

Activityは、調査履歴であり、次の作業や作業割り当てを表すものではない。

```text
Activity
  id
  assessmentId
  kind
  description
  target?
  status
  startedAt
  finishedAt?
  resultSummary?
  errorSummary?
  createdAt
```

`kind`は、nmap、HTTP request、credential attemptなどの調査種別を表す。

`description`は、何を試したかを短く記録する。

`target`は、対象EntityのIDまたは安全なtarget referenceを記録する。

`status`は、`started`、`completed`、`failed`のいずれかとする。

同じ調査を再実行する場合は、新しいActivityを追加する。

Activityはappend-onlyであり、queue、lease、retry counter、priority、approval stateを持たない。

## Artifact

各ツールの生の調査結果は、Artifactとして外部保存する。

Sonobatには、Artifactの内容ではなく参照とmetadataだけを保存する。

Artifactの例は、nmap output、subfinder output、ffuf output、HTTP response、screenshot、shell output、scannerのJSONまたはXMLである。

```text
Artifact
  id
  assessmentId
  activityId?
  path
  mediaType?
  sha256?
  capturedAt
  createdAt
```

local filesystemでは、`path`に`SONOBAT_ARTIFACT_DIR`配下の相対pathを使う。

絶対path、root外へのpath、許可されていないsymbolic linkは登録しない。

ArtifactをActivityへ関連付けない場合も許可する。

SonobatはArtifactの形式を解釈しない。

## Codexとの責務境界

Codexは、考えて、決定して、実行して、解釈する。

```text
Plan
Decide
Execute
Interpret
```

Sonobatは、Codexが得た情報を保存し、検索し、構造化し、想起できる形で返す。

```text
Store
Query
Structure
Recall
```

Sonobatは、Agent、Planner、Worker、Executor、Role、Agentの起動方法を知らない。

Sonobatは、外部コマンド、作業割り当て、retry、approvalを管理しない。

Sonobatは、Codexの思考過程と会話履歴を保存しない。

## 調査サイクル

一つの調査サイクルは、次の順序で進む。

```text
1. CodexがSonobatからAssessmentの現在状態を取得する
2. Codexが次の調査を決める
3. Codexが外部ツールを実行する
4. Codexがraw outputをArtifactとして登録する
5. Codexがoutputを解釈する
6. Codexが確認できたEntityとRelationを登録する
7. Codexが実行と結果をActivityとして記録する
8. Codexが更新された状態を再取得する
```

最初のnmapでは、Codexがnmapを実行し、nmap.txtをArtifactとして登録する。

Codexは、Host、Port 22、Port 80のEntityを登録し、Hostから各PortへのEXPOSES Relationを登録する。

Codexは、nmapの実行結果を`completed`のActivityとして記録する。

## MCP API

Sonobatは、全てのClientへ同じCore toolを公開する。

```text
assessments
  create | get | list

mutate
  upsert_entity | upsert_relation

query
  list_entities | get_entity | list_relations | list_artifacts | summary

activities
  record | get | list

artifacts
  register | get | list
```

Graph、Activity、Artifactの操作は、`assessmentId`で対象namespaceを指定する。

MCP toolは、Agent role、Worker profile、作業キューを要求しない。

## 現在の永続化

SQLiteのmigration v12で、Assessment、Entity、Relation、Activity、ArtifactのCore schemaを使用する。

旧Engagement、Mission、Action、Hypothesis、Worker用のテーブルは、現行schemaから削除している。

旧Mission、Action、Hypothesis、Worker用のMCP toolとprofile分岐も、現行serverから削除している。

Artifactは、`SONOBAT_ARTIFACT_DIR`配下のファイルを相対pathで参照する。

## 導入しない概念

- Mission
- Action queue
- Worker
- Planner
- Agent role
- Lease
- retry strategy
- approval workflow
- Hypothesis
- LLMの思考過程
- Codexとの会話履歴
- 攻撃ツールの実行制御

これらはCodexまたは外部Agent基盤の責務である。

Sonobatは、store、retrieve、structureに集中する。
