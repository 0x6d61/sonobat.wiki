# 戦術管制とWorker

このページは、現在実装している戦術管制とWorkerの役割分担を説明する。

データモデルとMCP toolの一覧は[[Architecture]]を参照する。

## 分離する理由

戦術の判断と個々の作業を同じAgentへ任せると、Workerが局所的な探索を続け、Mission全体の優先順位を見失う場合がある。

Sonobatは接続時のMCP profileを分け、戦術管制とWorkerへ異なるtoolを公開する。

SonobatのDBとMCP Server実装は共通である。

~~~text
Tactical Controller
        │
        │ Missionと全体状況を確認する
        │ 次のActionを登録する
        ▼
    Action Queue
        │
        │ Agent基盤がSubAgentを起動する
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
~~~

## 戦術管制

戦術管制はEngagementとMissionを管理し、Attack Data Graphと評価を読んで次のActionを登録する。

Workerが提案した子Actionの採否、Missionの達成、攻撃仮説の採否も戦術管制が判断する。

戦術管制はworker toolを利用できない。

## Worker

Workerは対応可能な種類のActionだけを取得し、leaseを期限内に更新する。

Workerはツール出力をArtifact用ディレクトリへ保存し、相対パスと解釈したEntity、Relation、仮説、検証結果を登録する。

追加作業が必要な場合は、親Actionの範囲内で子Actionを提案する。

WorkerはMissionを完了できず、子Actionを自分で採用できない。

## 子Action

Workerが提案した子Actionは proposed 状態で保存する。

子Actionは親のEngagementとMissionを継承する。

戦術管制が採用すると queuedへ移り、Workerが取得できるようになる。

## Workerの起動

SonobatはWorkerを起動しない。

戦術管制を担当するAgentが、利用するAgent基盤のSubAgent機能でWorkerを起動する。

SubAgentの起動方法、利用モデル、並列数、常駐processの管理はSonobatの仕様に含めない。

## profileの境界

profileはAgentの意図を保証する仕組みではなく、MCP Serverが公開する操作を制限する仕組みである。

一つのAgentへ両方のMCP接続を渡すと、役割分離は保証できない。

戦術管制とWorkerには、それぞれ必要なprofileだけを接続設定として渡す。

## コマンド実行

Sonobatは任意コマンドを実行しない。

コマンドの許可、対象scopeの確認、引数の検証、processの実行はWorker側で行う。

SonobatはActionと結果を共有する境界だけを提供する。
