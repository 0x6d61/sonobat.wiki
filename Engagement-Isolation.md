# Engagement Isolation

このページは、Engagementをauthorization boundaryとして扱うためのデータ境界と移行手順を定義する。

設計はApplication layer中心の最小構成を前提とする。

関連Issueは[#60](https://github.com/0x6d61/sonobat/issues/60)と[#63](https://github.com/0x6d61/sonobat/issues/63)である。

## 境界の意味

**Engagement isolation**は、別Engagementのobjectを読み書きしたり、参照関係を作ったりできないことを意味する。

これは二つの条件で成立する。

1. Applicationが、caller contextと対象objectのEngagementを照合する。
2. Databaseが、同じEngagementに属さない参照を保存できないようにする。

MCP Clientが`engagementId`を入力するだけではauthorizationにならない。

stdio transportでは認証主体が存在しないため、プロセスへ接続できる主体を信頼境界とする。

将来のHTTP transportでは、認証adapterが`allowedEngagementIds`を含むcaller contextを作り、同じApplication検証へ渡す。

## 必須不変条件

次の規則を全てのUse Caseで守る。

```text
Any domain object belongs to exactly one Engagement.
No read or write crosses an Engagement boundary.
relation.engagement == source.engagement == target.engagement.
```

対象objectはMission、Action、Entity、Relation、Hypothesis、Artifact、EvidenceLinkである。

Engagement自身は自分のIDで識別し、別Engagementへの参照を持たない。

Child Actionはparent ActionのEngagementを継承する。

Hypothesisのmission、Artifactのproducer Action、EvidenceLinkのtargetも同じEngagementに属する。

## Application context

Use Caseは、object IDと別にEngagement contextを受け取る。

最小形は次の情報で足りる。

```text
EngagementContext
  engagementId
  actorId?
  allowedEngagementIds?
```

`actorId`は操作主体を監査するためのopaqueな識別子である。

`allowedEngagementIds`は、認証adapterが複数のEngagementを許可する場合に使う。

stdioの初期実装では`allowedEngagementIds`を省略し、プロセスへ接続できる主体を信頼する。

Applicationは、処理の最初に次を確認する。

1. `engagementId`が空でない。
2. Engagementが存在する。
3. `allowedEngagementIds`がある場合、対象IDを含む。
4. Engagementが`active`である場合だけwriteを許可する。
5. 取得した全objectの`engagementId`がcontextと一致する。

contextへ指定されたIDとobjectのIDが異なる場合、objectの存在を別Engagementへ漏らさず、同じNotFoundまたはForbidden系のエラーへ変換する。

## Repositoryの契約

新しいUse Caseから呼ぶRepositoryは、Engagementを指定しない取得を提供しない。

最小の呼び出し形は次のとおりである。

```text
entities.findById(engagementId, entityId)
entities.findByNaturalKey(engagementId, kind, naturalKey)
entities.list(engagementId, kind?)
relations.findById(engagementId, relationId)
relations.list(engagementId, entityId?)
artifacts.findById(engagementId, artifactId)
```

upsertやcreateも、Engagement contextを受け取る。

Repositoryは、指定されたEngagementに属さないobjectを返さない。

既存の`findById(id)`のようなメソッドは、移行期間の互換コードとして残してよい。

新しいMCP handlerからは呼ばない。

一覧と集計もEngagementを条件にする。

全Engagementの件数を返す管理操作は、明示的な管理権限を持つ別Use Caseとして扱う。

## Schemaの方向

### Entity

Entityへ`engagement_id`を追加する。

一意性は次で定義する。

```text
UNIQUE(engagement_id, kind, natural_key)
```

Entity ID自体は既存のUUIDを維持してよい。

UUIDが衝突しないことと、自然キーが別Engagementで再利用できることは別の規則である。

### Relation

Relationへ`engagement_id`を追加する。

sourceとtargetのobjectが同じEngagementに属することをDBでも確認できるようにする。

SQLiteでは、Entitiesに`UNIQUE(engagement_id, id)`を作り、Relationから次の複合外部キーを張る。

```text
FOREIGN KEY (engagement_id, source_entity_id)
  REFERENCES entities(engagement_id, id)
FOREIGN KEY (engagement_id, target_entity_id)
  REFERENCES entities(engagement_id, id)
```

Applicationは保存前にもsourceとtargetを読み、同じEngagementであることを検証する。

### MissionとAction

MissionとActionは現行schemaにも`engagement_id`がある。

ApplicationはAction作成時に、指定されたMissionが同じEngagementであることを確認する。

Child Actionは入力のEngagementを採用せず、parentから継承する。

将来のschema変更では、`(engagement_id, mission_id)`と`(engagement_id, parent_action_id)`の整合性を複合外部キーで補強する。

### Hypothesis

Hypothesisは現行schemaにも`engagement_id`がある。

Missionを指定する場合は、MissionのEngagementと一致することを確認する。

Hypothesis EventはHypothesisからEngagementを導出し、別EngagementのArtifactを指定できないようにする。

### Artifact

ArtifactはActionからEngagementを導出できる。

vNext schemaでは、queryとEvidenceLinkの検証を単純にするため`engagement_id`を明示的に保持する。

保存時は、指定したActionのEngagementから値を設定し、入力値を信用しない。

### EvidenceLink

EvidenceLinkのArtifactとtargetは同じEngagementでなければならない。

最小schemaとtarget種別は[#64](https://github.com/0x6d61/sonobat/issues/64)で決める。

## MCPでの扱い

Engagement scopedな操作は、入力schemaに`engagementId`を含める。

ただし入力値の検証をMCP toolだけで完了させない。

MCP toolはZodで型を確認し、Applicationへcontextを渡す。

Applicationがobjectの所属、callerの許可、Engagementのstatusを検証する。

`query.summary`のような全体集計は、Engagementを受け取らない形を廃止する。

profileの違いは境界を変えない。

Worker profileを廃止しても、全てのcallerが同じApplication検証を通る。

## エラーの意味

外部へ返す文面はadapterが決めるが、Applicationでは少なくとも次を区別する。

- `EngagementRequired`
- `EngagementNotFound`
- `EngagementAccessDenied`
- `ObjectNotInEngagement`
- `CrossEngagementReference`
- `EngagementClosed`
- `LegacyUnscopedData`

別Engagementに存在するobjectを指定した場合、callerがそのEngagementへアクセスできないときは、objectの存在を推測できる応答を返さない。

監査ログにはactor、Engagement、操作種別、object ID、結果を残す。

secret valueとobjectのproperties全体をエラーへ含めない。

## 既存DBの移行

v9のEntityとRelationにはEngagementがない。

そのため、既存objectを自動的に複数Engagementへ割り当てることはできない。

### 移行前提

移行前にDBのバックアップを作成する。

既存Graphを一つのEngagementへ割り当てる場合は、operatorがtarget Engagementを明示する。

複数Engagementへの割り当てが必要な場合は、Entityごとのmappingを入力する。

mappingがないEntityを推測で割り当てない。

### 段階

1. 新しいmigrationでEntityとRelationへ一時的なnullable `engagement_id`を追加する。
2. ArtifactはActionのEngagementから、Hypothesisは既存の`engagement_id`から値を埋める。
3. Entityへoperatorのmappingを適用する。
4. Relationはsourceとtargetが同じEngagementを持つ場合だけ値を埋める。
5. 所属を確定できないEntityとRelationは、通常のqueryとwriteから隔離し、移行エラーとして報告する。
6. 未割り当て行が0件であることを確認する。
7. SQLiteのtable rebuildで`engagement_id NOT NULL`と複合外部キーを有効にする。
8. scoped RepositoryとApplication Use CaseへMCPを切り替える。
9. 旧unscoped queryを削除する。

既存migrationを書き換えない。

移行途中にプロセスが停止しても再実行できるmappingと検証結果を保存する。

Migrationの実装詳細とrollback手順は、schema変更を実装するIssueで別途定義する。

## テスト計画

Application testでは、二つのEngagementを作り、object IDとcontextを入れ替えた操作が拒否されることを確認する。

Relation testでは、異なるEngagementのsourceとtargetを保存できないことを確認する。

Listとsummary testでは、別Engagementの件数とobjectが結果へ混ざらないことを確認する。

Action、Mission、Artifact、Hypothesisの参照を跨がせ、Applicationが拒否することを確認する。

SQLite testでは、Applicationを経由しない直接insertも複合外部キーで拒否されることを確認する。

closed Engagementのread許可とwrite拒否を別々に確認する。

## 実装順序

最初の実装ではschemaを変更せず、Applicationにcontext検証を追加する。

EntityとRelationの既存unscoped queryを新しいMCP経路から外す。

次にmigrationとscoped Repositoryを追加し、二重の検証を有効にする。

最後に互換メソッドとlegacy mappingを削除する。

この順序なら、schema変更前に不正な呼び出しをテストで検出できる。
