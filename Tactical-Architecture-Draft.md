# 戦術管制アーキテクチャ草案

このページは将来設計の草案であり、現在の実装を説明するものではない。

現在の仕様は[[Architecture]]を参照する。

用語とデータの配置は[[Terms and Responsibilities]]を参照する。

## 設計の目的

戦術の判断と個々の作業を同じAgentへ任せると、Workerが局所的な探索を続け、Mission全体の優先順位を見失う場合がある。

この混同を避けるため、戦術管制とWorkerを異なるMCP profileとして分離する。

SonobatのDBとMCP Serverは一つのまま共有する。

```text
Tactical Controller
        │
        │ Missionと全体状況を確認する
        │ 次のActionを登録する
        ▼
    Action Queue
        │
        │ SubAgentをWorkerとして起動する
        ▼
      Worker
        │
        │ Actionを処理する
        │ Artifactと結果を登録する
        ▼
      Sonobat
        │
        │ 対象モデルと評価を更新する
        └──────────────> Tactical Controller
```

常駐Workerの管理機構はSonobatへ含めない。

戦術管制を担当するAgentが利用可能なSubAgent機能を使い、必要なときだけWorkerを起動する。

SubAgentの起動方法はAgent製品ごとに異なるため、Sonobatの仕様では規定しない。

## MCP profile

接続時に `tactical` または `worker` profileを選択する。

`full` profileは設けない。

### tactical profile

戦術管制は次の操作を行う。

- EngagementとMissionを管理する
- Attack Data Graphと評価を読む
- Actionを登録する
- Workerが提案した子Actionを採用または却下する
- Missionの達成を判断する

戦術管制はWorker向けのAction取得操作を利用できない。

### worker profile

Workerは次の操作を行う。

- 自身が扱える種類のActionだけを取得する
- Actionの状態と試行履歴を更新する
- ツール出力をArtifact用ディレクトリへ保存する
- Artifactへの相対パスを登録する
- 出力を解釈し、Entity、Relation、仮説、検証結果を登録する
- 親Actionの範囲内で子Actionを提案する
- 期限内に完了できないActionの期限を更新するか、安全に再試行できる状態へ戻す

WorkerはMissionを完了できず、任意のActionを直接実行対象にできない。

profileはAgentの意図を保証する仕組みではなく、MCP Serverが許可する操作を制限する仕組みである。

戦術管制とWorkerが同じ資格情報で両方のprofileへ接続できる構成では、役割分離を保証できない。

接続設定と利用可能なMCP ServerをAgentごとに分ける必要がある。

## 運用モデル

運用情報はEngagement、Mission、Actionの三階層で管理する。

```text
Engagement
 └─ Mission
     ├─ Action
     └─ Action
         └─ Child Action
```

RunとExecutionは独立した主要概念にしない。

一回のAgent活動、再試行、Workerの交代はActionの状態と試行履歴として記録する。

### 子Action

Workerは、処理中のActionを完了するために必要な追加作業だけを子Actionとして提案できる。

子Actionは親Actionと同じEngagementとMissionを継承する。

Workerが提案した子Actionは直ちに実行せず、戦術管制が採用した後に実行対象へ移す。

この制約により、WorkerがMissionの範囲を独自に広げることを防ぐ。

## 対象モデル

Sonobatは特定ツールや固定的な攻撃手順に依存しない。

調査対象をEntity、対象間の関係をRelationとして保存する。

対象IP、Virtual Host、公開ポート、Service、重要なWeb Endpoint、CredentialはEntityとして表現できる。

Password Hash、Private Key、API Key、Token、Certificateは独立したEntity型にせず、`Credential.kind`で区別する。

認可されたMCPクライアントからの通常のqueryには、Credentialの `value`を保存値のまま返す。

EntityとRelationの集合がAttack Data Graphである。

型の追加規約は設定ファイルではなくMigrationで定義する。

## 評価

Sonobatには、次の判断に必要な仮説と検証結果を保存する。

- 脆弱性仮説と検証結果
- 初期侵入と権限昇格の成立条件
- 未確認の前提条件とblocker
- 棄却した高コストな仮説と棄却理由
- 仮説を支持または否定するArtifact

Missionの達成と仮説の採否は戦術管制が判断する。

Sonobatは評価を保存するが、判断は行わない。

## Artifactの保存境界

ツールの生出力と大容量ファイルはSonobatのDBへ格納しない。

初期実装のArtifactは `id`、`action_id`、`path`だけを持つ。

`path`は `SONOBAT_ARTIFACT_DIR`を基準とする相対パスである。

環境変数が未設定の場合は `~/.sonobat/artifacts`を使用する。

Sonobatはパスを解決し、Artifact用ディレクトリの外を指すパスを拒否する。

```text
Sonobat DB
 └─ Artifact path

~/.sonobat/artifacts/
 ├─ ツールの生出力
 ├─ HTTP raw response
 ├─ 標準出力と標準エラー
 ├─ 大量の列挙結果
 ├─ PCAP
 ├─ 取得したソースコード
 ├─ 辞書
 ├─ スクリーンショット
 └─ セッションログ
```

SHA-256、ファイルサイズ、MIME type、検証状態は初期実装へ含めない。

CredentialなどのEntityと評価から、根拠となるArtifactを参照できるようにする。

## ツール出力の解釈

WorkerはArtifactを解釈し、後続の判断に必要な情報だけをSonobatへ登録する。

Sonobat CoreはNmap、ffuf、linPEASなどの固有形式を知らない。

決定的なParserが必要な場合は、任意利用の外部Adapterとして実装する。

## Sonobatの実装範囲

最初にSonobatへ実装する項目は次のとおりである。

1. Engagement、Mission、Actionのrepositoryと状態遷移
2. 親子Actionの提案、採用、却下
3. tactical profileとworker profileの操作制限
4. EntityとRelationを扱う汎用的な対象モデル
5. 仮説、検証結果、成立条件、棄却理由の保存
6. Artifactへの相対パスの登録と安全な解決
7. `SONOBAT_ARTIFACT_DIR`と既定値 `~/.sonobat/artifacts`
8. CredentialなどのEntityおよび評価からArtifactへの根拠参照

次の項目はSonobatの実装範囲に含めない。

- 戦術管制Agentそのもの
- Worker Agentそのもの
- SubAgentの起動処理
- 任意コマンドの実行
- 常駐Workerのプロセス管理
- 特定ツール専用Parser
- SHA-256やproof検証
- scheduler

## セキュリティ境界

SonobatはActionを実行しない。

WorkerはActionを実行する前にEngagementのscopeとpolicyを確認する。

MCP Serverはprofileごとに操作を制限し、WorkerによるMission完了やActionの直接採用を拒否する。

Artifactの登録と参照では、絶対パスとArtifact用ディレクトリ外への逸脱を拒否する。

Credentialの `value`は通常のqueryで返すが、サーバーログとMCP errorには出さない。

Credentialを含むDBとArtifact用ディレクトリはGitへ追加しない。
