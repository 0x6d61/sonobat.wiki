# vNext Target Architecture

このページは、Sonobat vNextの論理構成と責務の配置を定義する。

現在の実装は[[Architecture]]を参照する。

状態遷移、Engagement isolation、EvidenceLink、secret、MCP APIの詳細は、Phase 4の個別設計で確定する。

関連Issueは[#60](https://github.com/0x6d61/sonobat/issues/60)と[#61](https://github.com/0x6d61/sonobat/issues/61)である。

## 設計の対象

Sonobat Coreは、認可されたペネトレーションテストの共有状態と証拠を管理する。

Coreが扱う責務は次の八領域である。

- authorization boundary
- shared state
- objectives
- bounded work
- confirmed facts
- hypotheses
- evidence references
- execution coordination

Sonobat Coreは、Agentの役割、LLMによる推論、外部コマンドの実行、Knowledge Baseの取得と索引作成を扱わない。

## 採用する構成

vNextは、Domain、Application、Infrastructure、Interfacesの四区分を採用する。

Repository portはApplicationに置く。

DomainがRepositoryを呼ぶ構成にはしない。

永続化を必要とする処理はApplication Use CaseがRepository portを介して実行する。

```text
                         Composition Root
                              src/index.ts
                                  |
                 +----------------+----------------+
                 |                                 |
                 v                                 v
          Interfaces                         Infrastructure
          MCP adapter                       SQLite adapter
                 |                          Filesystem adapter
                 v                                 |
          Application <----------------------------+
          Use Cases and Ports
                 |
                 v
              Domain
       Entities, Value Objects,
       Policies, State Transitions
```

依存方向は次の規則に固定する。

```text
interfaces     -> application -> domain
infrastructure -> application -> domain
composition root -> interfaces + application + infrastructure
domain         -> no outer layer
```

InfrastructureがApplicationへ依存するのは、Applicationが宣言したportを実装するためである。

InterfacesとInfrastructureは相互に依存しない。

Composition Rootだけが具象adapterを選び、Use Caseへ注入する。

## ディレクトリ構成

最初の移行では、次の構成を上限とする。

```text
src/
├── domain/
│   ├── engagement.ts
│   ├── mission.ts
│   ├── action.ts
│   ├── graph.ts
│   ├── hypothesis.ts
│   ├── artifact.ts
│   ├── errors.ts
│   └── policies/
│       └── engagement-boundary.ts
├── application/
│   ├── ports/
│   │   ├── engagement-repository.ts
│   │   ├── mission-repository.ts
│   │   ├── action-repository.ts
│   │   ├── graph-repository.ts
│   │   ├── hypothesis-repository.ts
│   │   ├── artifact-repository.ts
│   │   └── transaction-manager.ts
│   ├── engagements/
│   ├── missions/
│   ├── actions/
│   ├── graph/
│   ├── hypotheses/
│   └── artifacts/
├── infrastructure/
│   ├── sqlite/
│   │   ├── migrations/
│   │   └── repositories/
│   └── filesystem/
│       └── artifact-store.ts
├── interfaces/
│   └── mcp/
│       ├── server.ts
│       └── tools/
├── kb/
└── index.ts
```

空のディレクトリを一括作成しない。

最初のUse Caseを移すときに、そのUse Caseが必要とするファイルだけを追加する。

`src/kb/`はSonobat Coreの四区分に含めない。

現行の`src/engine/`はHackTricksの取得と索引作成を担っているため、移行時に`src/kb/`へ改名する。

物理packageや別repositoryへの分離は、この設計では決めない。

## Domainの責務

Domainは、永続化方式とtransportを知らない純粋なTypeScriptとして実装する。

Domainへ置くものは、Domain Entity、Value Object、純粋な状態遷移、複数概念にまたがる純粋なpolicyである。

Domain Entityはclassである必要はない。

現行の規模では、`readonly`な型と副作用のない関数を基本とし、隠すべき不変条件が増えた場合だけclassを選ぶ。

DomainはZod、better-sqlite3、MCP SDK、Node.jsのFilesystem API、環境変数に依存しない。

外部入力のZod検証はInterfacesで行う。

DB rowとの変換はInfrastructureで行う。

Domain errorは、外部へ返す文面やMCP error codeを持たない。

## Applicationの責務

Applicationは、一回の利用目的を表すUse Caseを実行する。

各Use Caseは、対象をRepository portから読み、authorizationと不変条件を検証し、Domainの状態遷移を適用して、transaction内で保存する。

たとえばActionの完了は、次の一連の処理を一つのUse Caseとして持つ。

```text
CompleteAction
  1. Engagement contextを確認する
  2. ActionをEngagement内で取得する
  3. Leaseの所有者と期限を確認する
  4. 完了または失敗への遷移を適用する
  5. 必要な証拠参照を関連付ける
  6. transactionをcommitする
```

ApplicationはSQL、MCP response、Filesystem pathの実解決を扱わない。

Use Caseは一つのpublic methodか関数を公開し、入力と出力にApplication DTOを使う。

同じ検証を複数Use Caseが必要とする場合も、最初から汎用serviceへまとめない。

三箇所以上で同じ規則が現れた時点で、Domain policyかApplication serviceへの抽出を判断する。

## Repository portの責務

Repository portは、Use Caseが必要とする保存と取得の契約を宣言する。

汎用CRUD Repositoryは作らない。

`findById(id)`のようにEngagementを指定しない取得は、CoreのUse Case向けportへ置かない。

Engagement scopedな取得は、少なくとも`engagementId`とobject IDを受け取る。

```ts
export interface ActionRepository {
  findById(engagementId: string, actionId: string): Promise<Action | undefined>;
  save(action: Action): Promise<void>;
}
```

上記の`Promise`はportの統一契約である。

SQLite adapterが同期APIを使う場合も、Applicationは将来の非同期adapterへ切り替えられる。

ただし、既存処理の最初の抽出で同期契約を維持した方が変更範囲を狭められる場合は、非同期化を別PRへ分ける。

queueからのlease取得のように原子的な更新を必要とする操作は、単純な`find`と`save`へ分解しない。

その操作は競合制御を含む専用portとして宣言する。

Applicationは、取得後に更新するだけでは守れないDBの原子性まで再実装しない。

## Infrastructureの責務

Infrastructureは、Applicationが宣言したportをSQLiteとFilesystemへ対応付ける。

SQLite固有のSQL、partial unique index、transaction、row mappingは`infrastructure/sqlite/`へ閉じ込める。

Artifact pathのresolve、許可rootの検証、実ファイルの存在確認は`infrastructure/filesystem/`へ置く。

ただし、「Artifactが一つのEngagementに属する」という規則はDomainとApplicationが強制する。

Filesystem adapterだけにauthorization boundaryを任せない。

MigrationはInfrastructureに属するが、schemaが表す不変条件はDomain設計と一致させる。

Applicationの検証をDB constraintで補強できる場合は、両方を実装する。

## Interfacesの責務

Interfacesは、外部protocolをApplication DTOへ変換するadapterである。

MCP toolはZodで入力を検証し、対応するUse Caseを一回呼び、結果をMCP responseへ変換する。

MCP handlerはRepositoryとDatabaseを直接生成しない。

MCP handlerは状態遷移、lease所有権、親子Action、Engagement境界を判断しない。

Domain errorからMCP errorへの変換は、Interfacesの共通error mapperへ置く。

stdio transportの接続と依存の組み立ては`src/index.ts`が担う。

将来HTTP transportを追加する場合も、同じUse Caseを利用する。

## Domain conceptの配置

この表の「Entity」はDDD上の分類を指す。

Attack Data Graphの`Entity`という概念は、表中で「Graph Entity」と記す。

| Concept | Domainでの分類 | Domainに置く内容 | 主なApplication Use Case | 主なportとadapter |
|---|---|---|---|---|
| Engagement | Entity、aggregate boundary | ID、scope、policy、lifecycle | create、get、close | EngagementRepository、SQLite adapter |
| Mission | Entity | objective、targets、success conditions、stop conditions、lifecycle | create、list、complete、cancel | MissionRepository、SQLite adapter |
| Action | Entity | bounded work、parent provenance、lifecycle | create、get、list、complete、fail、cancel | ActionRepository、SQLite adapter |
| Action Lease | Value Object | owner、expiry、lease状態の判定 | lease、renew、complete、recover stale lease | ActionQueue port、SQLite adapter |
| Graph Entity | Entity | kind、natural key、properties | upsert、get、list | GraphRepository、SQLite adapter |
| Relation | Entity | kind、source、target、properties | upsert、list | GraphRepository、SQLite adapter |
| Hypothesis | Entity | claim、status、validation result、event生成規則 | create、evaluate、list | HypothesisRepository、SQLite adapter |
| Artifact | Entity | location、media type、producer参照 | register、get、list | ArtifactRepository、Filesystem ArtifactStore、SQLite adapter |
| EvidenceLink | Entity | Artifactとtargetの関連、provenance | link、unlink、list evidence | EvidenceRepository、SQLite adapter |

Action Leaseは独立IDを持つaggregateにしない。

LeaseはActionの実行調整状態を表し、Action IDによって識別するValue Objectとして始める。

Lease履歴や複数leaseの監査要件が生じた場合は、独立Entityへの変更を別の設計判断とする。

EvidenceLinkは独自の参照とlifecycleを持つため、現時点ではEntityに分類する。

最小schemaと採否は[#64](https://github.com/0x6d61/sonobat/issues/64)で確定する。

## Value Object

次の値は、意味と検証規則を共有する場合にValue Objectとして置く。

- EngagementId
- ActionLease
- ArtifactLocation
- lifecycle status
- EntityNaturalKey

すべてのstringへ個別のwrapper classを作らない。

Engagement boundaryを誤って取り違える危険があるIDと、正規化や比較規則を持つ値を優先する。

日時の生成はApplicationから注入したClockを使い、Domainの状態遷移へ現在時刻を引数で渡す。

これによりDomain testは実時間へ依存しない。

## Domain policy

複数のDomain Entityにまたがる不変条件は、純粋なpolicy関数としてDomainへ置く。

候補は次の規則である。

- Relationのsourceとtargetが同じEngagementに属する
- Child ActionがparentのEngagementを継承する
- EvidenceLinkのArtifactとtargetが同じEngagementに属する
- closed Engagementへの状態変更を拒否する

Repositoryからobjectを取得する処理はDomain policyへ入れない。

Application Use Caseが必要なobjectを取得し、その値をpolicyへ渡す。

## Domain Service

移行開始時にはDomain Serviceを作らない。

現在候補となるEngagement境界、親子Action、EvidenceLinkの規則は、入力を受けて判定する純粋なpolicy関数で表現できるためである。

複数のDomain Entityを使って新しいDomain上の結果を導く処理が生じ、どのEntityにも所属させられない場合にだけDomain Serviceを追加する。

Repositoryへのアクセスやtransactionを必要とする処理はDomain ServiceではなくApplication Serviceに置く。

## Transaction

複数のwriteを一単位にするUse Caseは、ApplicationがTransactionManager portを使って境界を宣言する。

transactionの開始、commit、rollbackはSQLite adapterが実装する。

Domain Entityはtransactionを知らない。

Actionの完了とEvidenceLinkの追加のように途中状態を公開できない処理は、同じtransactionで保存する。

## 現行実装との対応

現行の`src/mcp/tools/`はInterfacesへ移る。

ただし、各handlerが持つ入力schemaとMCP response変換だけを残し、Repository呼び出しとbusiness ruleはApplicationへ移す。

現行の`src/db/repository/`はInfrastructureへ移る。

ただし、親子Actionの継承、lease、retry、状態遷移などの規則はそのまま移動せず、DomainとApplicationへ分ける。

現行の`src/types/`は一括移動しない。

vNextで残す概念だけをUse Caseの移行に合わせて`src/domain/`へ移す。

`McpProfile`と旧Proposerの型はDomainへ移さない。

現行の`src/db/migrations/`は、最初のUse Case抽出では移動しない。

物理的なファイル移動とbusiness ruleの抽出を同じPRで行うと差分が広がるため、Infrastructureの配置変更は後続PRに分ける。

## 採用しない案

### Repository portをDomainへ置く案

Domain Entityと純粋なpolicyは永続化を必要としないため、Repository contractをDomainへ置かない。

Repositoryを必要とするのはUse Caseであり、portをApplicationへ置く方が依存の理由を限定できる。

### すべてをclassとaggregateにする案

現行モデルの多くはデータと少数の不変条件で構成されている。

すべてをclassへ変換すると、移行差分とmapping codeが増える一方で、境界の強制には直接寄与しない。

### 汎用CRUD serviceを作る案

Engagement、Action、Graph Entityでは、同じ`update`でも必要なauthorizationと不変条件が異なる。

汎用CRUDへ集約すると、呼び出し側が規則を知る構造へ戻るため採用しない。

### Event sourcingを導入する案

Hypothesis Eventの監査履歴は維持するが、Core全体をEvent Sourcingへ変更しない。

現在の要件はSQLiteの状態テーブルと必要な履歴テーブルで満たせる。

### 最初にpackage分割する案

論理境界が安定する前にpackageを分けると、変更のたびに公開interfaceとbuild構成まで更新する必要が生じる。

最初は単一package内のディレクトリ境界として実装する。

## 移行規則

新構成への移行は、Use Case単位のvertical sliceで進める。

各sliceは、characterization test、Application Use Case、必要なport、既存Repositoryを包むadapter、MCP handlerの委譲、Wiki更新を同じPRへ含める。

最初のsliceは[#68](https://github.com/0x6d61/sonobat/issues/68)で確定する。

候補はActionの完了処理である。

この処理はlease所有権、状態遷移、永続化を含み、Application layerを導入する価値を小さな範囲で検証できる。

schema変更、MCP tool名の変更、profile廃止は最初のsliceへ含めない。

## 完了後の読み方

個別操作の意味は`application/<area>/<use-case>.ts`を起点に読む。

Domainの状態遷移と不変条件は`domain/`を読む。

SQLiteへの保存方法は`infrastructure/sqlite/`を読む。

MCP schemaとresponseは`interfaces/mcp/`を読む。

この分担により、外部protocol、利用目的、Domain rule、永続化方式を別々に変更できる。
