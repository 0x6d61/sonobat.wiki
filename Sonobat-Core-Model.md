# Sonobat Core Model

このページは、Sonobatの現行設計を定義するcanonical documentである。

Sonobatは、侵入テスト中の調査結果を保持、検索するMCP Serverである。

AI Agentのコンテキスト外に調査状態を保存する外部作業記憶として機能する。

Sonobat自身は侵入テストを計画せず、攻撃ツールを実行せず、次の調査を決めない。

## Coreの範囲

Sonobat Coreが管理する情報は、次の四種類である。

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

**Assessment**は、どのHTBマシンまたはペネトレーションテスト案件の情報かを区別するnamespaceである。

Assessmentは、同じDBに複数の調査を保存するための境界でもある。

Entity、Relation、Activity、Artifactは必ず一つのAssessmentに属する。

Coreは、この四種類の保存、検索、関連付けに集中する。

## EntityとRelation

調査対象について確認できた情報は**Entity**として保存する。

Entityの例は、IPアドレス、ホスト名、ドメイン、ポート、プロトコル、サービス、Webアプリケーション、Web endpoint、アカウント、Credential、脆弱性である。

Entity間の確認済みの関係は**Relation**として保存する。

```text
Host
  └─ EXPOSES → Port 80
                  └─ RUNS → HTTP Service
                                └─ SERVES → Web Application
```

最小のEntityは、次の情報を持つ。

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

最小のRelationは、次の情報を持つ。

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

Entityの自然キーはAssessment内で一意とする。

```text
UNIQUE(assessment_id, kind, natural_key)
```

Relationのsourceとtargetは、Relationと同じAssessmentに属する。

未確認の推測をEntityやRelationへ保存しない。

確認できない可能性や次に試す案は、Codexの判断材料として扱い、Coreの別概念へ増やさない。

CredentialはEntityの一種である。

Credentialの実値は、通常のpropertiesへ保存しない。

実値を扱う境界が必要になった場合は、opaqueなsecret referenceと別のSecret Storeを追加する。

## Artifact

各ツールの生の調査結果は**Artifact**として外部保存し、Sonobatには参照だけを保存する。

Artifactの例は、nmap output、subfinder output、ffuf output、HTTP response、screenshot、shell output、scannerのJSONまたはXMLである。

最小のArtifactは、次の情報を持つ。

```text
Artifact
  id
  assessmentId
  uri
  mediaType?
  activityId?
  createdAt
```

local filesystemでは、`uri`にAssessment配下の相対pathを使う。

絶対path、root外へのpath、許可されていないsymbolic linkは登録しない。

Artifact contentはSQLiteへ格納しない。

SonobatはArtifactの形式を解釈しない。

必要な情報を読み取るParserは、CodexまたはCore外のadapterが担当する。

一つのActivityが複数Artifactを生成できる。

ArtifactをActivityへ関連付けない場合も許可する。

## Activity

実行した調査とその結果は**Activity**として記録する。

Activityは履歴であり、Action queueや次の作業を表すobjectではない。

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

`kind`はnmap、HTTP request、credential attemptなどの調査種別を表す。

`description`は、何を試したかを短く記録する。

`target`は対象EntityのIDや安全なtarget referenceを記録する。

`status`は`started`、`completed`、`failed`のいずれかとする。

実行が切断された場合は、Activityを`started`のまま残す。

同じ調査を再実行する場合は、新しいActivityを追加する。

retry counter、lease owner、availableAt、priority、approval stateはActivityへ持たせない。

commandを保存する場合は、Credentialやtokenを含まないsanitized invocationだけを保存する。

raw outputはActivityへ複製せず、Artifactへ保存する。

ActivityのresultSummaryは、Codexが解釈した短い結果である。

SonobatはresultSummaryの正しさを判定しない。

## Codexとの責務境界

Codexは、考えて、決定して、実行する。

```text
Plan
Decide
Execute
Interpret
```

Codexの責務は、現在の状態から次の調査を考え、nmap、subfinder、curlなどを実行し、出力を解釈し、重要な情報を選び、次の方針を決めることである。

Sonobatは、Codexが得た情報を保持する。

```text
Store
Query
Structure
Recall
```

Sonobatの責務は、調査結果、Entity、Relation、Activity、Artifactを保存し、過去の状態を検索できる形で返すことである。

SonobatはCodexの思考過程や会話履歴を保存しない。

Sonobatは、Agent、Planner、Worker、Executor、Role、Agentの起動方法を知らない。

Sonobatは外部コマンドを実行しない。

## HTBでの一サイクル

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

CodexはHost、Port 22、Port 80のEntityを登録し、Hostから各PortへのEXPOSES Relationを登録する。

Codexはnmapの実行結果を`completed`のActivityとして記録する。

次のCodex実行では、AssessmentのGraph、Activity、Artifactを検索して調査を再開する。

## MCP APIの最小形

MCP toolは、Assessmentを指定する操作と、Assessmentを管理する操作を分ける。

```text
assessments
  create | get | list

graph
  upsert_entity | get_entity | list_entities
  upsert_relation | get_relation | list_relations

activities
  record | get | list

artifacts
  register | get | list
```

全てのAssessment scoped operationは`assessmentId`を必須とする。

`graph`はEntityとRelationだけを扱う。

`activities.record`は、一回の調査と結果をappendする。

`artifacts.register`は、raw outputのURIとmetadataを保存する。

現在状態を一度に取得する必要がある場合は、`assessments.get_context`を追加する。

この操作はEntity、Relation、Activity、Artifactをまとめて返すread operationであり、計画や推論を生成しない。

KB検索はCoreのGraph操作へ混ぜない。

HackTricks機能を残す場合は、別の`kb` adapterとして扱う。

## Assessment isolation

Assessmentは単なる入力fieldではなく、全てのCore dataのnamespaceである。

Applicationは、callerが指定したAssessmentと、対象objectのAssessmentが一致することを確認する。

Repositoryの新しい検索メソッドも、Assessmentを条件に含める。

Entity、Relation、Activity、Artifactを別Assessmentへ関連付ける操作は拒否する。

stdioでは、プロセスへ接続できる主体を信頼する。

将来のHTTP transportでは、認証adapterがcallerの許可AssessmentをApplicationへ渡す。

MCP Clientが任意の`assessmentId`を入力できても、Applicationの所属検証を通過しない限り読み書きできない。

## 永続化の方向

Assessmentは、移行期間中は既存の`engagements`テーブルを物理的に再利用してよい。

ApplicationとMCPでは、公開名を`assessmentId`へ統一する。

EntityとRelationへ`assessment_id`を追加し、Assessment内のnatural key制約を作る。

ArtifactはActivityからAssessmentを導出し、必要に応じて`assessment_id`を明示的に保存する。

Activityには専用テーブルを追加する。

Mission、Action、Hypothesis、Lease、Worker用のテーブルは、新しいCore APIから参照しない。

既存テーブルを削除する時期は、旧APIを利用するclientがなくなった後に別Issueで決める。

## 段階的な移行

Big Bang Rewriteを行わない。

1. 新しいAssessmentとActivityの型、repository、MCP schemaを設計する。
2. 既存EngagementをAssessmentとして読む互換層を追加する。
3. Activityの保存と検索だけを追加する。
4. Entity、Relation、ArtifactのRepositoryへAssessment条件を追加する。
5. `get_context`で現在状態をまとめて取得できるようにする。
6. Codex側の呼び出しを新APIへ切り替える。
7. Mission、Action、Hypothesis、Worker、profileの旧経路を停止する。
8. 利用されなくなった旧schemaと互換コードを後続migrationで削除する。

EntityへAssessmentを割り当てられない既存行を推測で移行しない。

既存データのmappingが必要な場合は、operatorがAssessmentを明示する。

移行中も、未所属行を通常のcontext queryへ混ぜない。

## 最初に実装するPR

最初のPRは、Action completeの抽出ではなくActivityのappendとqueryを対象にする。

既存Repositoryのqueue、lease、retryを変更せず、新しいActivityRepositoryを追加する。

MCPへ`activities` toolを追加し、recordとlistを提供する。

Activityの保存と検索をテストし、raw outputをArtifactへ保存する責務は後続PRへ分ける。

このPRでAssessment schemaの全面変更を行わない。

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
