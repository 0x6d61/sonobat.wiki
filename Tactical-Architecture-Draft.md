# Tactical Architecture Draft

> Status: Draft for discussion. This page does not describe an implemented release.

## 1. Goal

Sonobatを共有World Stateとして、Tactical Controllerが全体戦術を決定し、複数Workerが局所的な
問題を並列処理する。実行結果はSonobatへ戻され、更新されたWorld Stateを次の戦術判断に使う。

```text
                    Tactical Controller
                  global state / risk / progress
                            │
                    decide next actions
                            ▼
               Sonobat-owned Action Queue
                 ┌──────────┼──────────┐
              lease       lease       lease
                 ▼          ▼           ▼
             Worker A   Worker B    Worker C
              local       local       local
             problem     problem     problem
                 │          │           │
                 └──────────┼───────────┘
                            ▼
                         Sonobat
          execution / artifact / graph / finding / risk
                            │
                     World State update
                            │
                            ▼
                    Tactical Controller
```

## 2. Design principles

1. **One shared World State** — ControllerとWorkerは同じSonobatを介して状態を共有する。
2. **Global and local separation** — 全体戦術はController、局所的な作業分解と実行はWorkerが担う。
3. **Queue ownership** — Action QueueはSonobatが所有し、leaseと状態遷移の整合性を保証する。
4. **No arbitrary execution in Sonobat** — Sonobatのserver processは任意コマンドを実行しない。
5. **Evidence first** — 実行結果はexecutionとartifactを経由してgraph/findingへ反映する。
6. **Auditable autonomy** — 誰が何を判断・実行・派生させたかを追跡可能にする。
7. **Policy at execution time** — queue投入時だけでなくWorkerの実行直前にもscope/policyを検証する。

## 3. Components

### 3.1 Tactical Controller

Tactical Controllerはengagement全体を俯瞰し、次の戦術を決定する。

Responsibilities:

- graph、finding、risk snapshot、run、queue、executionの全体状況を読む
- engagementの目的、優先順位、残りbudget、停止条件を評価する
- root actionをAction Queueへ投入する
- actionのpriority変更、cancel、pause/resumeを指示する
- stalled/failed actionやWorker不足を検知し、再計画する
- scope拡張や高risk actionなど、Worker権限外の判断を行う

Non-responsibilities:

- nmap、ffuf、nuclei等のcommandを直接実行しない
- 個々のtool outputを直接parseしない
- queue itemをleaseしてWorkerの代わりに処理しない

Controllerは常駐processを想定するが、初期実装では一定間隔でSonobatをpollする構成でもよい。

### 3.2 Worker

Workerはqueueからactionをleaseし、限定された局所問題を処理する。

Responsibilities:

- 自身が扱えるaction kindだけをleaseする
- engagement scope/policy、action budget、tool allowlistを実行直前に検証する
- shell stringではなく、許可されたexecutableと引数配列を実行する
- action execution、stdout/stderr artifact、exit status、errorを記録する
- tool outputをSonobatへingestし、World Stateを更新する
- 親actionの範囲内で必要になったfollow-upを子actionとして登録する
- lease期限内に完了できない場合はheartbeat/renew、または安全に失敗・再試行可能な状態へ戻す

Non-responsibilities:

- engagement全体の優先順位を変更しない
- scopeやpolicyを拡張しない
- 親actionより強い権限を子actionへ付与しない
- Sonobatを迂回して共有状態を確定しない

Workerはaction kindやtoolごとにspecializeできる。複数Workerが同じkindを処理しても、leaseにより
同じactionの同時実行を防ぐ。

### 3.3 Sonobat

SonobatはWorld State、Action Queue、監査記録を一貫して管理するcontrol/data planeである。

Responsibilities:

- AttackDataGraph (`nodes` / `edges`) の永続化とquery
- engagement、run、action、execution、artifact、finding、riskの永続化
- action enqueue、dedupe、lease、renew、complete、fail、cancelのatomicな状態遷移
- Controller/Worker向けの認証・認可されたAPI
- artifact ingest、normalize、graph query、KB search
- action treeとlineageの照会
- immutableまたは追記型の監査event

Non-responsibilities:

- 外部scan commandの実行
- Tactical Controllerの戦術判断
- Worker固有のtool orchestration

初期段階ではAction QueueをSQLiteに保持する。複数host/processから接続する段階では、HTTP transportと
PostgreSQL adapterを追加する。外部message brokerへの分離は必要性が確認されるまで行わない。

## 4. World State

World Stateは単一tableではなく、Sonobatが保持する次の状態の総称とする。

| State | Purpose |
|---|---|
| AttackDataGraph | 観測済みasset、service、endpoint、input、credential、vulnerability等 |
| Artifacts | tool outputとgraph更新のevidence |
| Engagement/Run | scope、policy、目的、実行cycle |
| Action Queue | 未処理・処理中・完了した作業と親子関係 |
| Executions | 各attemptの実行者、入出力、結果、所要時間 |
| Findings/Events | findingの現在状態と変更履歴 |
| Risk Snapshots | 時点ごとの集約risk |

World Stateの更新は可能な限りtransactionalに行い、少なくともexecution、artifact、ingest結果の
lineageを切らさない。

## 5. Action model

### 5.1 Root and child actions

- Controllerが作る戦術上の開始点をroot actionとする (`parent_action_id = NULL`)。
- Workerが局所問題を分解して作るfollow-upをchild actionとする。
- childは同じ `engagement_id` と原則同じ `run_id` を継承する。
- action treeは「なぜこの作業が発生したか」を示す監査lineageでもある。

Example:

```text
root: enumerate_web_attack_surface(host-1)
 ├─ child: ffuf_discovery(service-1)
 │   ├─ child: parameter_discovery(endpoint-/admin)
 │   └─ child: nuclei_scan(endpoint-/admin)
 └─ child: vhost_discovery(service-1)
```

### 5.2 Child-action constraints

Workerがchildを作成できるのは、次の条件をすべて満たす場合に限る。

- parent actionを現在leaseしているWorker本人である
- targetがengagement scope内である
- childのrequired capabilityがparentのdelegated capability以下である
- depth、child count、time、attempt、request rate等のbudget内である
- active dedupe keyが重複しない
- parent、child、targetの関係を監査eventへ記録する

次の場合はchildを直接queueへ入れず、Controllerへescalationを返す。

- 新しいtargetやscope拡張が必要
- destructive/high-risk capabilityが必要
- credential使用やprivilege escalationの承認が必要
- budgetを超過する
- policy判断が曖昧または競合する

### 5.3 Proposed lifecycle

```text
queued ──lease──> running ──complete──> succeeded
  │                  │
  │                  ├─retryable failure──> queued (available_at in future)
  │                  ├─terminal failure───> failed
  │                  └─cancel─────────────> canceled
  └─cancel────────────────────────────────> canceled
```

Leaseが期限切れになった `running` actionは、attempt/budgetが残っていれば再取得可能にする。
古いlease ownerからのcomplete/failはfencing tokenまたはlease versionで拒否する。

### 5.4 Parent completion semantics (draft)

推奨案:

- Worker自身の処理が終わりchildを作成した場合、parentを `waiting_children` にする。
- 全childがterminal stateになったら、結果を集約してparentを `succeeded` または `failed` にする。
- 任意childの失敗で親を失敗させるかは、parentのcompletion policyで指定する。
- parentのcancelは未開始childへ伝播する。実行中childは安全な中断要求を受ける。

`waiting_children` とcompletion policyは現行schemaにないため、採用時は新migrationが必要になる。

## 6. Control loop

```text
1. Controller reads a consistent global view
2. Controller plans and enqueues root actions
3. Worker leases one compatible action
4. Worker validates scope/policy/capability/budget
5. Worker starts an execution attempt
6. Worker executes an allowlisted tool
7. Worker stores artifacts and requests ingest
8. Sonobat updates graph/finding lineage
9. Worker creates bounded child actions when needed
10. Worker completes/fails the action
11. Controller observes the new World State and replans
```

Controllerの判断cycleとWorkerの実行cycleは非同期である。Controllerは各actionの終了を同期的に待たず、
World Stateのversion/eventを基準に再評価できるようにする。

## 7. API boundary (draft)

既存stdio MCPは後方互換のため維持する。分散構成ではMCP Streamable HTTPまたは内部HTTP APIを追加する。

Controller-oriented operations:

- read engagement/run/global summary
- query graph and attack paths
- list queue/action tree/executions/findings/risk
- enqueue root action
- reprioritize/cancel/pause/resume
- receive or poll World State changes

Worker-oriented operations:

- register Worker identity and capabilities
- lease compatible action
- renew lease/heartbeat
- start/finish execution
- upload artifact and ingest result
- enqueue bounded child action
- complete/fail/release action

APIはController roleとWorker roleを分離し、Workerがglobal policyや他Workerのleaseを変更できないようにする。

## 8. Consistency and concurrency

- action leaseはDB transaction内でcompare-and-setする。
- lease ownerに加えてfencing token/lease versionを持たせ、期限切れWorkerの遅延writeを拒否する。
- enqueueはengagement単位のdedupe keyでactive actionの重複を防ぐ。
- artifact ingestはidempotency keyまたはsha256で再送に耐える。
- ControllerはWorld State versionを用いて古いsnapshotに基づく重複計画を抑制する。
- SQLite構成は単一Sonobat processをwriter境界とし、複数processがDB fileを直接共有しない。

## 9. Security boundary

- engagementにtarget scope、exclusion、rate limit、許可action/capabilityを保存する。
- Workerは認証されたidentityと宣言済みcapabilityを持つ。
- executableはallowlistから選び、引数は構造化schemaで検証する。
- shell interpolationと任意shell commandを禁止する。
- credential/token/target secretをlog、error、queue paramsへ不用意に保存しない。
- artifact path、size、content type、retentionを検証する。
- HTTPではTLS、authentication、role authorization、session isolation、request size limitを必須とする。
- Controller/Workerの判断とSonobatの状態遷移を監査eventとして記録する。

## 10. Failure handling

| Failure | Expected behavior |
|---|---|
| Worker crash | lease expiry後に別Workerがretry |
| Duplicate delivery | dedupe/idempotencyにより二重実行・二重ingestを抑制 |
| Late Worker result | fencing token不一致なら状態更新を拒否し、artifactはorphan扱いで監査可能にする |
| Sonobat disconnect | Workerは新規実行を始めず、安全なcheckpointからretry |
| Controller crash | queue/Workerは継続可能。復帰後にWorld Stateから再計画 |
| Policy changed | 未開始actionを再検証し、違反actionをblock/cancel |
| Child explosion | depth/count/budget制限で拒否しControllerへescalate |

## 11. Delivery phases

### Phase 1: Formalize local semantics

- action tree、child constraints、completion policyを仕様化
- repository contractとSQLite migrationを追加
- lease expiry、retry、fencing、child validationのtestを追加
- stdio MCPの後方互換性を維持

### Phase 2: Worker boundary

- standalone Worker package/process
- capability registry、tool allowlist、scope/policy validator
- structured executable/args runners
- execution/artifact/ingest reporting

### Phase 3: Networked Sonobat

- authenticated Streamable HTTP/internal API
- session/role isolation、request limits
- PostgreSQL adapterとSQLite/PostgreSQL contract tests
- Controller/WorkerがDBへ直接接続しない構成

### Phase 4: Tactical Controller

- global-state projection
- planning/replanning loop
- budget、priority、stop conditions、escalation
- event-driven updateまたはefficient polling

### Phase 5: Materialization and aggregation

- finding materializer
- risk aggregator
- scheduler
- observabilityとoperational dashboard向けprojection

## 12. Open decisions

1. Workerが作れるchild action kind/capabilityをどの単位で制限するか。
2. 最大depth、child count、time/cost/request budgetのdefault値。
3. `waiting_children` をaction stateに追加するか、別dependency tableで表現するか。
4. 親の成功条件をall/any/best-effortのどれで表現するか。
5. ControllerがWorld State更新をpollするか、event streamを購読するか。
6. Worker specializationを静的設定にするか、capability registrationにするか。
7. MCP Streamable HTTPだけで内部APIを統一するか、Worker用HTTP APIを分けるか。
8. 最初からPostgreSQLを必須にするか、単一Sonobat writer + SQLiteを移行段階として残すか。

## 13. Current implementation reuse

現行v0.5.2から再利用できるもの:

- `engagements`, `runs`, `action_queue`, `action_executions`
- `parent_action_id`, priority, dedupe, attempt, lease owner/expiry
- action/execution repositoriesと `ops` MCP tool
- artifact ingest、AttackDataGraph、finding/risk repositories

追加・強化が必要なもの:

- action tree queryとparent/child validation
- lease renew、fencing token、expired lease recovery
- capability/budget/policy model
- child completion semanticsとescalation
- Controller/Worker identitiesとrole authorization
- standalone WorkerとTactical Controller
- network transportとDB adapter boundary
