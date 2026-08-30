# State Machines and Leases

このページは、Sonobat vNextの主要objectとAction Leaseの状態遷移を定義する。

設計はApplication layer中心の最小構成を前提とする。

全ての状態変更はApplication Use Caseが入口となり、Repositoryは原子的な保存と競合制御を担う。

関連Issueは[#60](https://github.com/0x6d61/sonobat/issues/60)と[#62](https://github.com/0x6d61/sonobat/issues/62)である。

## 状態名の扱い

状態名はDomain上の意味と、現在のSQLiteに保存されている値を分けて扱う。

Actionでは、現在の`running`を「lease取得済み」の状態として維持する。

新しいmigrationで`leased`へ名前を変更する作業は、状態遷移の確定と分ける。

Hypothesisでは、vNextの意味を`open`に統一する。

現在の`proposed`と`active`は、移行期間中にApplicationが`open`として解釈する。

## Engagement

Engagementは、認可された調査の境界を表す。

```text
active ── close ──> closed
```

| 現在 | 操作 | 次の状態 | 条件 |
|---|---|---|---|
| active | close | closed | callerがEngagementを操作できる |
| closed | close | closed | 同じ結果を返すidempotent操作 |
| closed | child objectへのwrite | 拒否 | closedはterminal |

`closed`から`active`へ戻す操作は提供しない。

closed Engagementはreadを許可するが、Mission、Action、Entity、Relation、Hypothesis、Artifactの新規作成と更新を拒否する。

期限切れleaseの回収は、実行を開始しないmaintenance操作として別途扱う。

maintenanceを外部APIとして公開する場合も、closed Engagementから新しいleaseを取得できない条件を維持する。

現行の`engagements`テーブルは任意のstatus文字列を受け付けるため、Applicationが`active`と`closed`だけを許可する。

## Mission

MissionはEngagement内のobjectiveを表す。

```text
active ── complete ──> completed
   │
   └──── cancel ─────> cancelled
```

| 現在 | 操作 | 次の状態 | 条件 |
|---|---|---|---|
| active | complete | completed | callerがMissionを操作できる |
| active | cancel | cancelled | callerがMissionを操作できる |
| completed | complete | completed | idempotent操作として許可してよい |
| cancelled | cancel | cancelled | idempotent操作として許可してよい |
| completedまたはcancelled | その他のwrite | 拒否 | terminal |

`completed`と`cancelled`から`active`へ戻す操作は提供しない。

Missionの完了は、Actionの完了数から自動判定しない。

Missionを完了しても、既存Actionを自動的に`completed`や`cancelled`へ変更しない。

新しいActionの作成と未取得Actionのlease取得は、terminal Missionに対して拒否する。

すでにleaseを持つActionの完了を許可するかどうかは、Action完了Use Caseのpolicyとして決める。

初期実装では、Engagementがactiveであり、leaseが有効であれば完了を記録できる。

## Action

Actionは、objectiveを実行可能な単位へ分けたwork itemを表す。

```text
proposed ── accept ──> queued
                         │
                         ├─ lease ──> running
                         │              │
                         │              ├─ complete ──> completed
                         │              ├─ fail ──────> failed
                         │              └─ expiry ─────> queued
                         │
                         └─ cancel ──> cancelled

failed ── retry ──> queued
```

| 現在 | 操作 | 次の状態 | 条件 |
|---|---|---|---|
| proposed | accept | queued | callerが採用権限を持つ |
| queued | lease | running | EngagementとMissionが実行可能で、期限とattempt上限を満たす |
| running | renew | running | ownerが一致し、leaseが期限内 |
| running | complete | completed | ownerが一致し、leaseが期限内 |
| running | fail | failed | ownerが一致し、leaseが期限内 |
| running | expiry recovery | queued | lease期限を過ぎ、別のcallerが原子的に回収する |
| queued | cancel | cancelled | callerがActionを操作できる |
| proposed | cancel | cancelled | callerがActionを操作できる |
| failed | retry | queued | `attemptCount < maxAttempts` |
| completedまたはcancelled | any write | 拒否 | terminal |
| failed | retry | 拒否 | attempt上限に達した |

`proposed`はWorkerのroleを表さない。

まだ実行対象として受け入れていないActionを表す状態として残し、将来のAPIでは`accept`などの中立的な名前を使う。

現行の`adopt`は、移行期間中は`accept`と同じ遷移として扱う。

`failed`は、実行結果が失敗したActionを表す。

失敗を再試行する場合は、暗黙に再投入せず、認可されたcallerが`retry`を呼び出して`queued`へ戻す。

`attemptCount`はlease取得回数を数える。

期限切れleaseの再取得も新しいattemptとして数える。

`maxAttempts`に達したActionは`failed`のまま保持し、別のActionへ自動変換しない。

ActionのpriorityとavailableAtによる選択順は、状態遷移とは別のRepository責務として維持する。

## Action Lease

LeaseはActionに対する実行調整情報であり、独立した作業objectではない。

初期構成では`actions`テーブルの`lease_owner`と`lease_expires_at`を使う。

ownerはWorker固有の型ではなく、callerが提示するopaqueなactorまたはexecutor識別子として扱う。

Lease取得は、次の条件を一つのtransactionで満たす。

1. `state = 'queued'`である
2. `available_at <= now`である
3. `attempt_count < max_attempts`である
4. 対象Engagementがactiveである
5. 対象Missionが存在する場合、そのMissionがactiveである
6. ownerと期限を設定する
7. `attempt_count`を一つ増やす
8. `state`を`running`へ変更する

同じActionを二つのcallerへ返さないため、選択と更新を分離しない。

Lease更新はownerが一致し、期限が切れていない場合だけ許可する。

期限切れ後のownerによるrenewとcompleteは拒否する。

期限切れleaseを回収するcallerは、現在のownerを引き継がない。

回収後のActionは`queued`となり、次のlease取得で新しいownerが設定される。

finishが`completed`または`failed`へ遷移するとき、lease ownerと期限を消去する。

leaseの期限を更新する操作は、Actionの業務結果を更新しない。

## Executor failureと切断

Executorが失敗を報告できる場合は、現在のownerが`fail`を呼び出す。

Executorが切断して報告できない場合は、leaseの期限切れを待って回収する。

期限切れだけではActionを`failed`にしない。

一時的な切断と実行結果の失敗を区別するためである。

期限切れの回収を何度も繰り返した場合も、attempt上限に達するまでActionを再取得できる。

attempt上限に達した後は、Actionを自動で再投入しない。

## Hypothesis

Hypothesisは、まだ事実として確定していない主張を表す。

```text
open ── validate ──> validated
  │
  ├─ reject ────────> rejected
  └─ dismiss ───────> dismissed
```

| 現在 | 操作 | 次の状態 | 条件 |
|---|---|---|---|
| open | validate | validated | validation resultを保存する |
| open | reject | rejected | reject理由を保存できる |
| open | dismiss | dismissed | dismiss理由を保存する |
| validated、rejected、dismissed | evaluate | 拒否 | terminal |

`validated`は事実そのものへ変換しない。

EntityやRelationを追加する場合は、別の明示的な操作として実行する。

状態変更ごとに`hypothesis_events`へ履歴を追加する。

イベント履歴は削除せず、現在状態と履歴の更新を同じtransactionで保存する。

現行schemaの`proposed`とRepository APIの`active`は、移行期間だけ`open`のlegacy aliasとして受け付ける。

新しいMCP schemaでは`open`を使う。

## 禁止される操作

次の操作はApplication Use Caseで拒否する。

- closed Engagementへのwrite
- 別EngagementのobjectをAction、Relation、Hypothesis、Artifactへ関連付ける
- terminal Missionへの新規Action作成またはlease取得
- ownerが異なるActionのrenew、complete、fail
- 期限切れActionのrenew、complete、fail
- terminal Actionの状態変更
- `maxAttempts`に達したActionのretry
- terminal Hypothesisの再評価
- HypothesisをEntityやRelationとして暗黙に確定する

Repositoryは、これらの検証に必要な原子的更新とDB制約を補強する。

Repositoryだけへ検証を置かない。

## 実装順序

状態値のrenameを先に行わず、既存の`running`、`proposed`、`active`をApplicationで正規化する。

最初のPRではAction完了Use Caseを抽出し、owner、期限、状態遷移、失敗時のlease消去をcharacterization testで固定する。

retry、cancel、Mission terminal時のAction扱いは、状態表に沿った専用操作として後続PRで追加する。

Migrationが必要になった場合は、既存migrationを書き換えず新しいversionを追加する。

実装の最初のPR単位は[#68](https://github.com/0x6d61/sonobat/issues/68)で管理する。
