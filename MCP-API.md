# MCP API

このページは、Sonobat vNextで公開するMCP toolの最小構成を定義する。

設計はApplication layer中心のモジュラーモノリス、状態遷移、Engagement isolation、Evidence modelを前提とする。

関連Issueは[#60](https://github.com/0x6d61/sonobat/issues/60)と[#66](https://github.com/0x6d61/sonobat/issues/66)である。

## APIの単位

MCPでは、Domain領域ごとに一つのtoolを公開し、そのtool内の`action`で操作を選ぶ。

```text
engagements
missions
actions
graph
hypotheses
artifacts
kb
```

この分け方は、現在のtool数を大きく増やさず、`worker`、`query`、`mutate`のような責務が曖昧な名前をなくすために採用する。

一つのtoolへ全操作を集約しない。

領域ごとに入力と不変条件が異なるため、全操作を一つのenumへ入れると、任意フィールドと条件分岐が増えるからである。

## 細粒度toolとの比較

| 方式 | 長所 | 問題 | 判断 |
|---|---|---|---|
| 操作ごとに一つのtool | schemaが小さく、MCP clientの補完が明確 | tool数と登録コードが増える | 現時点では採用しない |
| Domain領域ごとにaction enum | 領域と不変条件をtool名で示せる。既存実装から移しやすい | 条件付き入力の説明が必要 | 採用する |
| 全操作を一つのtoolへ集約 | 登録するtoolが一つだけ | schemaが大きく、権限境界が曖昧になる | 採用しない |

action enumを採用しても、Application Use Caseは操作ごとに一つ置く。

MCP toolのenum分岐へ業務ルールを戻さない。

## 共通入力

Engagement内の状態を読む、または書く操作は`engagementId`を必須とする。

MCP toolはZodで入力型を検証し、Applicationへcontextを渡す。

ApplicationはEngagementの存在、callerの許可、status、対象objectの所属を検証する。

`engagementId`を入力しただけで、別Engagementへのアクセスが許可されたことにはしない。

Actionのlease操作では、`workerId`ではなく`actorId`または`executorId`を使う。

これらはAgent roleを表さないopaqueな識別子である。

## `engagements`

Engagementの作成、参照、終了を扱う。

```text
actions: create | get | list | close
```

`create`はname、environment、scope、policyを受け取る。

`get`と`close`はidを受け取る。

`list`はstatus filterを任意で受け取る。

`close`は`active -> closed`を実行し、closedに対する再実行は同じ結果を返す。

closedからchild objectへのwriteは拒否する。

## `missions`

Missionのobjectiveとlifecycleを扱う。

```text
actions: create | get | list | complete | cancel | tree
```

`create`は`engagementId`、objective、targets、successConditions、stopConditionsを受け取る。

`list`と`tree`は`engagementId`を必須とする。

`get`、`complete`、`cancel`はidと`engagementId`を受け取る。

Missionの完了をAction完了数から自動判定しない。

terminal Missionへの新しいAction作成とlease取得は拒否する。

## `actions`

Actionの作成、参照、lease、結果、再試行を扱う。

```text
actions: create | get | list | accept | lease | renew | complete | fail | retry | cancel
```

| action | 主な入力 | 説明 |
|---|---|---|
| create | `engagementId`、kind、dedupeKey、missionId?、parentActionId? | queuedまたはproposedのActionを作る |
| get | `engagementId`、id | Actionを一件返す |
| list | `engagementId`、missionId? | Engagement内のActionを返す |
| accept | `engagementId`、id | proposedをqueuedへ移す |
| lease | `engagementId`、actorId、kinds、leaseSeconds? | queuedを原子的にleaseする |
| renew | `engagementId`、id、actorId、leaseSeconds? | ownerの期限を更新する |
| complete | `engagementId`、id、actorId、result? | 有効なleaseを完了する |
| fail | `engagementId`、id、actorId、error? | 有効なleaseを失敗にする |
| retry | `engagementId`、id | 上限内のfailedをqueuedへ戻す |
| cancel | `engagementId`、id | proposedまたはqueuedをcancelする |

`lease`はlease owner、期限、attempt countの更新を一つのRepository操作として実行する。

`complete`と`fail`はowner一致と期限内を必須とする。

期限切れはfailedではなくqueuedへの回収として扱う。

`proposed`はWorker roleではなく、実行前の受入待ち状態である。

旧APIの`adopt`は移行期間だけ`accept`のaliasにする。

## `graph`

EntityとRelationの登録と参照を扱う。

```text
actions: upsert_entity | get_entity | list_entities |
         upsert_relation | get_relation | list_relations | summary
```

全actionで`engagementId`を必須とする。

Entityのupsertは、そのEngagement内の`kind`と`naturalKey`を一意性の単位にする。

Relationのupsertは、sourceとtargetが同じEngagementに属することをApplicationで確認する。

`summary`はEngagement単位の件数だけを返す。

全Engagementを横断するsummaryは、一般のMCP toolへ公開しない。

現行の`mutate`と`query`は、移行期間だけ同じUse Caseを呼ぶcompatibility aliasとして残す。

新しいbusiness ruleをlegacy toolへ追加しない。

## `hypotheses`

Hypothesisの作成、参照、検証を扱う。

```text
actions: create | get | list | evaluate
```

`create`、`list`は`engagementId`を必須とする。

`evaluate`は`open`から`validated`、`rejected`、`dismissed`への一方向遷移だけを許可する。

評価結果とHypothesis Eventは同じtransactionで保存する。

現行の`evaluations`は移行期間だけ同じUse Caseを呼ぶaliasとして残し、新schemaでは`hypotheses`を使う。

## `artifacts`

Artifactの登録、参照、EvidenceLinkの操作を扱う。

```text
actions: register | get | list | link_evidence | list_evidence
```

`register`は`engagementId`、pathまたはuri、producerActionId?を受け取る。

ActionからEngagementを導出できる場合、入力のEngagementをそのまま保存しない。

`link_evidence`は`engagementId`、artifactId、targetType、targetIdを受け取る。

Artifact、target、linkのEngagementが一致しない場合は拒否する。

Artifact contentの取得とParser実行はCoreの責務にしない。

現行の`worker.register_artifact`は、移行期間だけ`artifacts.register`へ委譲する。

## `kb`

HackTricks Knowledge Baseの検索と索引更新を扱う。

```text
actions: search | index
```

KBはAssessment Stateとは別の情報であるため、通常のEngagement contextを必要としない。

KB toolはEntity、Relation、Action、Credentialを読み書きしない。

現行の`search_kb`と`index_kb`は、移行期間はそのまま残してよい。

別のDomain toolへKB操作を混ぜない。

## Authorizationとエラー

MCP toolの入力検証は、Applicationのauthorization検証を置き換えない。

Applicationは、Engagement、object所属、actor、lease、lifecycleを検証する。

エラーresponseは、機械判定できるcodeと人間向けmessageを含める。

少なくとも次のcodeを共通化する。

- `EngagementRequired`
- `EngagementNotFound`
- `EngagementAccessDenied`
- `ObjectNotFound`
- `ObjectNotInEngagement`
- `InvalidTransition`
- `LeaseNotOwned`
- `LeaseExpired`
- `AttemptLimitReached`
- `SecretAccessDenied`

messageへCredentialのvalue、Action params全体、Artifact contentを含めない。

## profileの廃止

vNextでは一つのMCP serverが全てのCore toolを登録する。

`SONOBAT_PROFILE`は新しいApplication Use Caseへ渡さない。

移行期間はprofileを受け取るentrypointを互換モードとして残してよい。

互換モードでも、profileによってEngagement境界とbusiness ruleを変えない。

互換期間の終了後に`McpProfile`、`worker` tool、profile分岐を削除する。

## 移行手順

1. 新しいtool名と既存toolの両方を同じApplication Use Caseへ接続する。
2. 新しいschemaのcharacterization testを追加する。
3. 呼び出し側を新しいDomain toolへ切り替える。
4. deprecation期間を置き、legacy toolの利用箇所を記録する。
5. legacy toolと`SONOBAT_PROFILE`を削除する。

互換toolへ新しい検証を重複実装しない。

Tool名の変更とDB schema変更を同じPRへ含めない。

最初の実装PRは[#68](https://github.com/0x6d61/sonobat/issues/68)で決める。

## テスト計画

profileに関係なく同じCore tool一覧が返ることを確認する。

各Engagement scoped toolが`engagementId`なしの入力を拒否することを確認する。

別Engagementのobject、Relation、Artifact、Hypothesis、Actionを参照できないことを確認する。

leaseのowner不一致、期限切れ、同時取得を確認する。

legacy aliasと新toolが同じUse Case結果を返すことを確認する。

Credential valueとArtifact contentがエラーresponseへ漏れないことを確認する。

## 非目標

- MCP toolの実装
- HTTP transportの実装
- Agent workflowの設計
- toolごとの独立package作成
- KBの物理repository分割
