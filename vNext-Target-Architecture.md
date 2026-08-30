# vNext Target Architecture

このページは、Sonobat vNextの論理構成と責務の配置を定義する。

現行実装のsource、migration、testが、実装状態の一次情報である。

状態遷移、Engagement isolation、EvidenceLink、secret、MCP APIの詳細は、Phase 4の個別Issueで確定する。

Engagement境界の設計は[[Engagement Isolation]]を参照する。

ArtifactとEvidenceLinkの設計は[[Evidence Model]]を参照する。

Credentialとsecretの設計は[[Credential Secrets]]を参照する。

MCP APIの設計は[[MCP API]]を参照する。

関連Issueは[#60](https://github.com/0x6d61/sonobat/issues/60)と[#61](https://github.com/0x6d61/sonobat/issues/61)である。

## 方針

Sonobat vNextには、DDDの用語体系とClean Architectureの層分割を全面導入しない。

現在の規模では、抽象化を先に増やすと、ひとつの処理を追うためのファイル数と変換コードが増えるからである。

必要な変更は、MCP handlerとRepositoryに分散した業務ルールを、目的ごとの**Application Use Case**へ集めることである。

この構成を**Application layer中心のモジュラーモノリス**と呼ぶ。

```text
MCP tools
    |
    v
Application Use Cases
    |
    v
Existing repositories
    |
    v
SQLite and filesystem
```

Domain専用ディレクトリ、Repository port、Infrastructure層、Interfaces層は最初から作らない。

別DB、別transport、独立packageが実際に必要になったときに、その境界だけを追加する。

## 最小ディレクトリ構成

最初の移行では、既存構成にApplication layerを追加する。

```text
src/
├── application/
│   ├── engagements/
│   ├── missions/
│   ├── actions/
│   ├── graph/
│   ├── hypotheses/
│   └── artifacts/
├── db/
│   ├── migrate.ts
│   ├── migrations/
│   └── repository/
├── mcp/
│   ├── server.ts
│   └── tools/
├── types/
├── engine/
└── index.ts
```

空のディレクトリを先に作らない。

Use Caseを移すときに、その領域のファイルだけを追加する。

`src/engine/`は当面そのまま残す。

このディレクトリの実体はHackTricksの取得と索引作成であり、Core Domainとは別の機能だからである。

将来の論理名は`kb`とするが、物理的な改名はApplication layerの移行と分ける。

## 各ディレクトリの責務

### `src/application/`

Application layerは、外部から一回の目的として呼び出される処理をUse Caseとして持つ。

Use CaseはRepositoryから必要な情報を読み、Engagement境界と状態遷移を検証し、更新を一単位として保存する。

Action完了のように複数のRepositoryへ書き込む処理は、ひとつのUse Caseから呼び出す。

Use CaseはMCP SDKとSQLを知らない。

既存Repositoryの同期APIを最初の移行で使い続けてもよい。

### `src/db/repository/`

RepositoryはSQLiteからの取得、保存、検索、原子的なDB操作を担う。

DB制約と競合制御を必要とする処理はRepositoryに残す。

たとえばActionのlease取得は、期限切れの回収と次のActionの選択を一つのtransactionで実行する必要がある。

一方で、Engagementをまたぐ参照の許可、MissionとActionの意味、MCPで返すエラーの判断はRepositoryの責務にしない。

既存Repositoryを一度に作り直さない。

Use Caseの導入に合わせて、呼び出し側へ漏れている業務ルールを少しずつ移す。

### `src/mcp/tools/`

MCP toolはZodによる入力検証、Use Caseの呼び出し、結果のMCP responseへの変換だけを行う。

MCP toolはRepositoryを直接生成しない。

状態遷移、lease所有権、親子Action、Engagement境界の判断も行わない。

### `src/types/`

既存のTypeScript型を当面の共有データ型として使う。

型をDomain Entity、Value Object、Aggregateへ一括分類し直さない。

同じ値の検証規則が複数Use Caseに現れた場合にだけ、純粋な関数を追加する。

`McpProfile`と旧Proposer用の型は、後続の削除Issueで扱う。

### `src/index.ts`

`src/index.ts`はDB、Repository、Use Case、MCP toolを組み立てるComposition Rootとする。

profileの選択とMCP serverの起動は当面残すが、Use Caseへprofileを渡さない。

### `src/engine/`

HackTricksのGit操作、Markdown解析、mtime管理、FTS5検索を保持する。

KBの責務をCoreのUse Caseへ混ぜない。

## 概念の配置

概念ごとにDDD上の分類を割り当てる作業は行わない。

実装上の型、業務ルール、ユースケース、保存先を次の表で分ける。

| 概念 | 型とルール | 主なUse Case | 保存先 |
|---|---|---|---|
| Engagement | 既存のEngagement型。statusとscopeの検証関数を必要時に追加する | create、get、close | `engagements` |
| Mission | 既存のMission型。completion条件の検証関数を必要時に追加する | create、list、complete、cancel | `missions` |
| Action | 既存のAction型。parent継承とlifecycleをUse Caseから呼び出す | create、lease、renew、complete、fail、cancel | `actions` |
| Action Lease | `actions`のlease列と原子的Repository操作 | lease、renew、complete、recover stale lease | `actions` |
| Entity | 既存のGraph Entity型。Engagement付き検索をUse Caseから要求する | upsert、get、list | `entities` |
| Relation | 既存のRelation型。source、target、Engagementの一致を検証する | upsert、list | `relations` |
| Hypothesis | 既存のAttackHypothesis型。状態変更と履歴追加を一つの処理にする | create、evaluate、list | `attack_hypotheses`、`hypothesis_events` |
| Artifact | 既存のArtifact型。Action従属からEngagement付き参照へ広げる設計を別Issueで決める | register、get、list | `artifacts` とartifact directory |
| EvidenceLink | 新規schemaの候補。採否と最小schemaは[#64](https://github.com/0x6d61/sonobat/issues/64)で決める | link、unlink、list evidence | 後続migration |

Action Leaseは最初から別テーブルやwrapper classにしない。

現在の`actions`テーブルが持つlease列と、競合を含むRepository操作で要件を満たせるためである。

EvidenceLinkも、設計が確定するまで既存の`artifactId`を置き換えない。

Credentialのsecret value分離は[#65](https://github.com/0x6d61/sonobat/issues/65)で扱う。

## Application Use Caseの境界

Use Caseは、業務上ひとつの結果として扱う処理を単位にする。

たとえばAction完了は、次の順序で実行する。

```text
CompleteAction
  1. callerが対象Engagementへアクセスできることを確認する
  2. Engagement内でActionを取得する
  3. leaseの所有者と期限を確認する
  4. completedまたはfailedへの遷移を検証する
  5. Actionと関連する証拠参照を保存する
  6. 途中状態を公開せずcommitする
```

この順序をMCP handlerと複数Repositoryへ分散させない。

Use Caseを追加する前に、既存挙動をcharacterization testで固定する。

Use CaseのテストではSQLiteの詳細を検証せず、入力、出力、拒否される操作を検証する。

Repositoryのテストでは、SQL制約、transaction、lease競合を検証する。

## Engagement境界の扱い

Engagementはauthorization boundaryである。

Entity、Relation、Artifact、Hypothesisを含む主要objectは、必ず一つのEngagementに紐付ける。

Use Caseは、callerのcontextと対象objectのEngagementを照合してからRepositoryを呼ぶ。

Repositoryの取得と一覧操作も、可能な限りEngagementを引数に含める。

RelationはsourceとtargetのEngagementが一致しない場合に保存しない。

Applicationでの検証に加え、DBで表現できる一意制約と外部キーを追加する。

詳細な状態遷移と検証表は[#62](https://github.com/0x6d61/sonobat/issues/62)と[#63](https://github.com/0x6d61/sonobat/issues/63)で決める。

## 抽象化を追加する条件

抽象化は、将来の可能性ではなく、現在の重複か変更要求に対応するために追加する。

- Repository port：SQLite以外のadapterを実際に追加するとき
- Interfaces層：MCP以外のtransportを実際に追加するとき
- Infrastructure層：外部adapterが複数となり、`db`と`mcp`の配置で責務を表せなくなったとき
- 純粋なDomain関数：同じ不変条件が複数Use Caseで必要になったとき
- wrapper class：文字列の取り違えを型で防ぐ必要がテストで確認されたとき
- package分割：論理境界が安定し、独立した公開versionが必要になったとき

それまでは、既存のディレクトリと単純な関数を使う。

## 移行の順序

移行は一つのUse Caseを縦に通す小さなPRで行う。

```text
1. 既存挙動をcharacterization testで固定する
2. application/<area>/<use-case>.tsを追加する
3. Use Caseから既存Repositoryを呼ぶ
4. MCP handlerをUse Caseの委譲へ変更する
5. Use Caseに移せた業務ルールをRepositoryから削る
6. format、lint、typecheck、test、buildを実行する
7. Wikiを同じ変更単位で更新する
```

最初の実装候補はAction完了であり、詳細は[#68](https://github.com/0x6d61/sonobat/issues/68)で確定する。

schema変更、profile廃止、KBの物理分離を最初のPRへ含めない。

段階的移行の全体順序は[#67](https://github.com/0x6d61/sonobat/issues/67)で管理する。

## 採用しない構成

次の構成は、現在の移行では採用しない。

- 全概念をAggregateへ分類する
- 全ての値にValue Objectのclassを作る
- Domain ServiceとApplication Serviceを先に分ける
- 全Repositoryにportとadapterを作る
- MCP、Application、Domain、Infrastructure、Portsを別packageにする
- DB変更をEvent Sourcingへ置き換える

これらを拒否する理由は、現在の課題である業務ルールの分散を解消するために必要な変更範囲を超えるからである。

## 現行ファイルとの対応

現行の`src/mcp/tools/`は、Use Caseを呼ぶ薄いadapterへ変える。

現行の`src/db/repository/`は、SQLiteの保存と原子的操作を残す。

現行の`src/types/domain.ts`と`src/types/engagement.ts`は、最初の移行で移動しない。

現行の`src/mcp/server.ts`と`src/index.ts`は、依存を組み立ててadapterを起動する場所として整理する。

現行の`src/engine/`は、CoreのUse Caseへ依存させない。

## 非目標

- DDDへの全面移行
- Clean Architectureへの全面移行
- 全コードの書き直し
- 大量のclass、port、packageの追加
- SQLiteからPostgreSQLへの移行
- Graph DBの導入
- multi-agent frameworkの導入
- Pentesting Agentの実装
- LLM推論と外部コマンド実行の追加
