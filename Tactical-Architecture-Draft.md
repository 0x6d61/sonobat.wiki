# MCP profileによる戦術管制とWorkerの分離案

> 状態：検討用の草案。
> このページは将来の構成案を示すものであり、現行版の実装状況は示さない。

## 分離の目的

従来のSonobatでは、一つのAgentが全体状況の判断と個々のActionの実行を兼ねていた。

そのAgentへすべてのMCPツールを公開すると、局所的な作業を依頼した場合でも全体の探索や次の戦術判断へ進める。

この構成では、戦術管制とWorkerへ異なるMCPツールを公開する。

どちらも同じSonobatと同じ世界状態を利用するが、担当する役割に不要な操作は公開しない。

```text
                         Sonobat
                  同じ実装と同じ世界状態
                    ┌────────┴────────┐
                    │                 │
             tactical profile   worker profile
                    │                 │
                 戦術管制           Worker
              全体状況を判断      局所問題を処理
                    │                 │
                    └────────┬────────┘
                             ▼
                        世界状態を更新
```

## 用語

戦術管制とWorkerが共有する情報を**世界状態**と呼ぶ。

Sonobatへ登録する作業単位を**Action**と呼ぶ。

未処理のActionをWorkerへ渡す仕組みを**Action Queue**と呼ぶ。

接続時に公開するMCPツールとResourceの組を**MCP profile**と呼ぶ。

## SonobatとMCPクライアントの境界

**戦術管制**は、Engagement全体の状態を読み、次のActionを決めるMCPクライアントの役割である。

**Worker**は、自身が扱えるActionを取得し、その局所的な作業を実行するMCPクライアントの役割である。

Codex、Claude Code、Hermes、専用プログラムのいずれも、接続するprofileに応じて戦術管制またはWorkerになれる。

SonobatはMCPサーバーとして世界状態とAction Queueを管理する。

Sonobatは戦術を決めず、外部コマンドを実行せず、Workerを起動しない。

戦術管制がWorkerを直接起動するか、常駐WorkerがAction Queueを確認するかは、MCPクライアント側の構成で決める。

## profileの種類

初期実装では `tactical`、`worker`、`full` の三つを用意する。

### tactical profile

`tactical` profileは、世界状態の全体像を読み、Actionを計画するための操作を公開する。

公開する操作は次のとおりである。

- AttackDataGraphの検索、走査、集計
- Attack Pathの検索
- 欠損に基づくAction候補の取得
- EngagementとRunの作成、参照、更新
- 起点Actionの投入
- Actionの一覧、優先順位変更、中止
- 実行履歴の参照
- Findingと危険度の参照、更新
- 知識ベースの検索

`tactical` profileでは、Actionの取得、取得期限の更新、実行履歴の開始、Artifactの登録、ツール出力の取り込みを公開しない。

### worker profile

`worker` profileは、割り当てられた局所問題を処理して結果を返すための操作を公開する。

公開する操作は次のとおりである。

- 自身が扱えるActionの取得
- 指定されたActionの取得
- Actionに必要な局所情報の取得
- 取得期限の更新
- 実行履歴の開始と終了
- 標準出力と標準エラーのArtifact登録
- ツール出力の取り込み
- Actionの完了と失敗
- 親Actionの範囲内での子Action投入
- 自身が担当するActionと子Actionの参照

`worker` profileでは、Engagement全体への無制限な検索、Action候補の生成、起点Actionの投入、他のActionの優先順位変更、Findingと危険度の全体操作を公開しない。

### full profile

`full` profileは現行のMCPツールをすべて公開する。

既存利用者の後方互換性と保守作業のために残すが、戦術管制とWorkerを分離する運用では使用しない。

`full` profileは役割分離を保証しないため、新しい接続設定では `tactical` または `worker` を明示する。

## profileによる制限の実装

SonobatはMCPサーバー作成時にprofileを受け取り、そのprofileに含まれるツールとResourceだけを登録する。

```ts
createMcpServer(db, {
  profile: 'tactical',
});
```

profileはツール内の説明文だけで表現しない。

たとえば現行の `ops` は一つのツール内に複数の操作を持つため、profileごとに入力スキーマと処理の登録を分ける。

Workerへ `ops` をそのまま公開すると、入力スキーマを通じて戦術管制用の操作も見えるためである。

共通のRepositoryは再利用し、MCPへの登録部分だけをprofileごとに分ける。

## 標準入出力でのprofile選択

現行の標準入出力接続では、環境変数でprofileを選ぶ。

```json
{
  "mcpServers": {
    "sonobat-tactical": {
      "command": "sonobat",
      "env": {
        "SONOBAT_MCP_PROFILE": "tactical"
      }
    },
    "sonobat-worker": {
      "command": "sonobat",
      "env": {
        "SONOBAT_MCP_PROFILE": "worker"
      }
    }
  }
}
```

環境変数を省略した場合は、後方互換性のため `full` を使用する。

標準入出力接続では、各MCPクライアントが別々のSonobatプロセスを起動する。

各プロセスは同じ `SONOBAT_DB_PATH` を指定することで、同じSQLiteデータベースを共有する。

この構成で書き込み競合が問題になった場合は、単一のSonobatへ接続するHTTP構成を別段階で検討する。

標準入出力でのprofile選択は、Agentが役割を外れて操作することを防ぎやすくする仕組みであり、認証境界ではない。

同じ利用者が接続設定を変更できる環境では、別のprofileへ接続できるためである。

将来HTTP接続を追加する場合は、認証した接続主体へprofileを割り当て、クライアントから送られたprofile名だけを信用しない。

## Workerへ渡す局所情報

Workerが全体検索を使わずにActionを処理できるように、SonobatはAction単位の情報を返す。

この情報を**Action Context**と呼ぶ。

Action Contextには次の情報を含める。

- Actionの目的、種類、引数
- 親Action
- 対象となるHost、Service、Endpoint
- 関連するObservationとArtifact
- Engagementの対象範囲と実行規約
- 既知の結果と重複を避けるための情報

WorkerはAction Contextから局所問題を処理し、Engagement全体を検索して次の戦術を決めない。

Action Contextの内容はActionの種類に応じて絞り込み、対象と無関係な認証情報やArtifactを返さない。

## Actionの取得方法

Workerの起動方法をSonobatが定めないため、Actionの取得方法は二つ用意する。

戦術管制などの外部クライアントがWorkerへAction IDを渡す場合、Workerは指定されたActionを取得する。

```text
claim_action(actionId, workerId)
```

常駐Workerが次の局所問題を探す場合、Workerは処理可能なActionをAction Queueから取得する。

```text
poll_action(workerId, kinds)
```

`poll_action` はWorkerへ具体的なActionを提示し、局所問題へ誘導する入口として残す。

どちらの操作も取得者と取得期限を記録し、同じActionを複数のWorkerへ同時に渡さない。

## Workerの実行を始める主体

SonobatはWorkerを起動しないため、Workerの実行開始には外部の主体が必要になる。

戦術管制を担当するAgentが別のAgentを起動できる場合は、起動時にAction IDと `worker` profileの接続設定を渡す。

常駐Workerを使う場合は、プロセス管理機構がWorkerを起動し、Worker自身が `poll_action` を呼ぶ。

複数のAgent製品を使い分ける必要が生じた場合は、ActionとWorkerを対応付ける外部Dispatcherを置ける。

これらはMCPクライアント側の構成であり、Sonobatの実装範囲には含めない。

## 世界状態

戦術管制とWorkerが判断に使う情報は、いずれもSonobatに保存する。

次の情報が「世界状態」を構成する。

| 情報 | 内容 |
|---|---|
| AttackDataGraph | 対象、サービス、接続先、入力、認証情報、脆弱性 |
| Artifact | ツール出力とグラフ更新の証跡 |
| Engagement | 対象範囲と実行規約 |
| Run | 一回の実行単位 |
| Action Queue | 未処理、処理中、完了した作業とその親子関係 |
| 実行履歴 | 実行者、入出力、終了状態、エラー、所要時間 |
| Finding | 発見事項と現在の状態 |

Action Queueは当面Sonobatの一部としてSQLiteに保存する。

外部メッセージブローカーは、Actionの状態と実行履歴を二つのシステム間で同期する必要が生じるため、初期実装では導入しない。

## Actionの親子関係

戦術管制が投入する作業を**起点Action**と呼ぶ。

Workerが起点Actionまたは別の子Actionから派生させた作業を**子Action**と呼ぶ。

```text
起点Action：Web攻撃面を調べる
 ├─ 子Action：ffufで接続先を探す
 │   ├─ 子Action：/adminの入力項目を調べる
 │   └─ 子Action：/adminをnucleiで検査する
 └─ 子Action：仮想ホストを探す
```

Workerは作業中に追加調査が必要だと判断した場合、現在のActionを親として子Actionを登録できる。

子Actionには次の制約を設ける。

- `parent_action_id` に現在のActionを指定する
- 親と同じ `engagement_id` を使う
- 原則として親と同じ `run_id` を使う
- 親の対象範囲を超えない
- 同じ内容の実行中Actionを重複して投入しない

親Actionは、自身の処理結果を記録した時点で完了とする。

子Actionの完了待ちと結果集約は戦術管制が世界状態を見て判断するため、初期実装では `waiting_children` のような状態を追加しない。

## Actionの状態遷移

初期実装では、現行スキーマの状態を維持する。

```text
queued ──取得──> running ──完了──> succeeded
  │                 │
  │                 ├─再試行──> queued
  │                 ├─失敗────> failed
  │                 └─中止────> canceled
  └─中止─────────────────────> canceled
```

WorkerがActionを取得すると、Sonobatは取得者と取得期限を記録する。

Workerは処理を続ける間、必要に応じて取得期限を更新する。

取得期限が切れたActionは、試行回数が残っている場合に限り、別のWorkerが再取得できる。

Workerは完了または失敗を記録するときに、対応する実行履歴も残す。

## MCPを介した状態更新

```text
1. 戦術管制がtactical profileで全体状況を読む
2. 戦術管制が起点Actionを投入する
3. Workerがworker profileでActionを取得する
4. WorkerがAction Contextを読む
5. Workerが対象範囲を確認してツールを実行する
6. Workerが実行履歴とArtifactを記録する
7. Workerがツール出力をSonobatへ取り込む
8. Workerが必要に応じて子Actionを投入する
9. WorkerがActionを完了または失敗にする
10. 戦術管制が更新後の世界状態から次のActionを決める
```

## 現行実装との差分

現行のv0.5.2は、すべてのMCPツールとResourceを一つの接続へ公開する。

Action Queueには優先順位、重複排除、試行回数、取得者、取得期限、`parent_action_id` がある。

`poll_action` は一件のActionをトランザクション内で取得できるが、Actionの種類を指定できず、期限切れActionを回収しない。

実行履歴のRepositoryは作成と完了を実装しているが、MCPの `ops` は実行履歴の取得と一覧だけを公開する。

`ingest_file` はArtifactを作成できるが、Engagement、Run、Action実行との関連を保存しない。

## Sonobatで最初に実装する範囲

### MCP profile

- `tactical`、`worker`、`full` のprofileを定義する
- MCPサーバー作成時にprofileを受け取る
- profileごとに登録するツール、操作、Resourceを分ける
- `ops` の入力スキーマと処理をprofileごとに分ける
- `SONOBAT_MCP_PROFILE` で標準入出力接続のprofileを選ぶ
- profile未指定時は `full` として既存利用者との後方互換性を維持する
- 不正なprofile名を起動時に拒否する

### Worker向け操作

- `claim_action` を追加する
- `poll_action` に処理可能なAction種類の指定を追加する
- Action Contextを取得する操作を追加する
- 取得中のWorkerだけが取得期限を更新できる操作を追加する
- 取得者が一致しない完了要求と失敗要求を拒否する
- 期限切れActionを再取得可能な状態へ戻す
- 試行回数が上限に達したActionを失敗として扱う

### 子Action

- 親から `engagement_id` と `run_id` を継承する子Action投入操作を追加する
- 親Actionの存在を検証する
- 親子のEngagementとRunが一致することを検証する
- 親の対象範囲を超える子Actionを拒否する
- 直接の子Action一覧とActionの系統を取得できるようにする

### 実行履歴とArtifact

- 実行履歴を開始するMCP操作を追加する
- 終了状態、終了コード、エラー、Artifactを記録して実行履歴を終了するMCP操作を追加する
- 標準出力と標準エラーをArtifactとして登録する方法を追加する
- `ingest_file` に `engagementId`、`runId`、`actionExecutionId` を追加する
- 取り込んだArtifactをEngagement、Run、Action実行へ関連付ける
- Actionの完了または失敗と実行履歴の終了を一つのトランザクションで保存する

### テスト

- profileごとに公開されるツール、操作、Resourceを検証する
- Worker profileから戦術管制用の操作を呼べないことを検証する
- profile未指定時の後方互換性を検証する
- `claim_action` と `poll_action` の取得競合を検証する
- Action種類による取得対象の絞り込みを検証する
- 取得期限の更新と期限切れ後の再取得を検証する
- 取得者が異なる更新、完了、失敗の拒否を検証する
- 不正な親子関係と対象範囲外の子Actionを検証する
- ArtifactからAction実行までの由来を検証する
- 実行履歴の終了とActionの状態更新が同時に成功または失敗することを検証する

Workerによるコマンド実行、戦術管制の判断、Workerの起動、MCPクライアントの実装は、この範囲に含めない。

HTTP接続、PostgreSQL対応、外部メッセージブローカーも、この範囲に含めない。

## 未決事項

次の五点は、Sonobatの実装へ着手する前に決める必要がある。

1. `tactical` と `worker` の双方に公開する共通Resourceをどこまで認めるか。
2. `poll_action` が単一のAction種類と複数のAction種類のどちらを受け取るか。
3. 期限切れActionを取得処理の中で回収するか、専用MCP操作で回収するか。
4. 標準出力と標準エラーをファイルパスで登録するか、MCPの内容として登録するか。
5. Actionの完了と実行履歴の終了を一つのMCP操作にするか、別々の操作にするか。
