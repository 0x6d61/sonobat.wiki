# 用語と責務

このページはSonobatのドメイン上の用語と責務を定義する。
現在の物理スキーマと実装構成は[[Architecture]]を参照する。

Sonobatが扱う情報を、運用、証跡、対象モデル、評価の四領域に分ける。

この分類は保存先を決めるための境界であり、画面やMCP toolの分類ではない。

```text
運用
 ├─ Engagement
 ├─ Mission
 ├─ Action
 └─ Execution

証跡
 ├─ Artifact
 └─ Observation

対象モデル
 ├─ Entity
 └─ Relation

評価
 ├─ Finding
 ├─ Finding Event
 ├─ Attack Hypothesis
 └─ Score History
```

## 四領域の境界

**運用**は、誰が何を調査し、どの作業を実行したかを管理する。

運用データは調査対象そのものを表さない。

**証跡**は、Workerが取得した原文と、その原文から読み取った内容を保存する。

証跡は観測を記録するが、その内容を現在の事実として確定しない。

**対象モデル**は、調査で識別した対象と、現在採用している対象間の関係を表す。

対象モデルは探索に使う現在の投影であり、観測と訂正の履歴は証跡に残す。

**評価**は、対応すべき問題と、成立する可能性がある攻撃経路を管理する。

評価は対象モデルを参照するが、対象そのものとは区別する。

## 運用

### Engagement

調査を実施するには、許可された対象範囲と方針を一つの単位として管理する必要がある。

この単位を**Engagement**と呼ぶ。

Engagementはscopeとpolicyを保持し、配下のMissionとActionが越えてはならない境界を定める。

Engagementは一回のコマンド実行や一回の調査周期を表さない。

### Mission

戦術管制が達成しようとする調査目的を**Mission**と呼ぶ。

Missionは目的、対象、達成条件、停止条件を保持する。

Missionの達成は戦術管制が判断し、Sonobatは達成条件を自動判定しない。

「Webの攻撃面を調べる」「取得したCredentialで到達可能なSystemを調べる」がMissionの例である。

### Action

MissionをWorkerが処理できる大きさへ分けた最小作業を**Action**と呼ぶ。

Actionは実行方法ではなく、目的、対象、期待する出力、停止条件を定める。

Workerが追加作業を必要と判断した場合は、処理中のActionを親として子Actionを提案する。

子Actionは `proposed` 状態で保存し、戦術管制が採用した後に `queued` へ移す。

### Execution

一つのActionを実際に試した履歴を**Execution**と呼ぶ。

再試行した場合は同じActionに複数のExecutionが属する。

Executionは実行主体、入力、終了状態、終了コード、エラー、開始時刻、終了時刻を記録する。

Actionは「何をするか」を表し、Executionは「実際にどうなったか」を表す。

## 証跡

### Artifact

Workerが取得した原文を**Artifact**と呼ぶ。

標準出力、標準エラー、HTTP response、JSON、ソースコード、スクリーンショット、調査レポートがArtifactの例である。

Artifactは内容を解釈せず、取得元となるEngagement、Mission、Action、Executionを追跡できるようにする。

### Observation

WorkerがArtifactを解釈して読み取った内容を**Observation**と呼ぶ。

Observationは根拠となるArtifact、登録主体、内容、確信度、登録時刻を保持する。

一つのArtifactを複数回解釈した場合は、原文を共有する複数のObservationとして保存する。

ObservationはEntityまたはRelationの根拠になり、FindingまたはAttack Hypothesisの評価に利用される。

Observationと現在採用している事実は同一ではない。

再検証によって解釈が変わっても、元のObservationは証跡として残す。

## 対象モデル

### Entity

調査対象として識別し、他の対象と区別して参照するものを**Entity**と呼ぶ。

Host、Network Endpoint、Application、API、Account、Credential、Organization、Dataset、Software ComponentがEntityの例である。

Entityは自然キーによって同じ対象を重複登録しないようにする。

Mission、Action、Artifact、Findingは調査対象ではないため、Entityに含めない。

### Relation

二つのEntity間で現在採用している関係を**Relation**と呼ぶ。

「HostがNetwork Endpointを公開する」「AccountがApplicationで認証できる」「APIがDatasetを返す」がRelationの例である。

Relationはsource Entity、relation kind、target Entityを持つ。

Relationを支持するObservationは別に保存し、Relationから根拠を追跡できるようにする。

相反するObservationがある場合は履歴をRelationへ埋め込まず、証跡と評価に残す。

### Attack Data Graph

EntityとRelationを組み合わせた探索用モデルを**Attack Data Graph**と呼ぶ。

```text
Attack Data Graph = Entity + Relation
```

Attack Data GraphはSonobatが扱う全データの総称ではない。

Mission、Action、Artifact、Finding、Attack HypothesisをGraphへ押し込まない。

NodeとEdgeは物理実装を説明するときだけ使い、ドメイン用語にはEntityとRelationを使う。

## 評価

### Finding

調査結果のうち、報告、対応、受容の判断が必要な問題を**Finding**と呼ぶ。

Findingはtitle、severity、confidence、state、対象Entity、根拠を保持する。

Vulnerability Entityは対象世界で識別した弱点を表し、Findingはその弱点をどう扱うかという評価を表す。

同じ弱点でもEngagementや評価方針が異なれば、Findingの状態は異なる可能性がある。

### Finding Event

Findingの発見、再観測、状態変更を記録するイベントを**Finding Event**と呼ぶ。

Finding Eventは変更前、変更後、根拠となるArtifact、変更時刻を保持する。

Findingの現在状態だけを更新して履歴を失うことを避けるために保存する。

### Attack Hypothesis

複数のEntity、Relation、Observationを結び、目的へ到達できる可能性を表した攻撃仮説を**Attack Hypothesis**と呼ぶ。

Attack Hypothesisは、単にGraph上で見つかった経路ではない。

順序、前提条件、blocker、未確認のStep、代替Step、成功確率を持つため、専用の評価データとして扱う。

```text
Attack Hypothesis
 ├─ Objective
 ├─ Steps
 ├─ Preconditions
 ├─ Blockers
 ├─ Supporting Observations
 ├─ Status
 └─ Current Score
```

戦術管制はAttack Hypothesisを比較し、次に検証するActionを決める。

Sonobatは仮説と根拠を保存するが、どの仮説を採用するかは判断しない。

### Score History

FindingまたはAttack Hypothesisの評価値が変化した履歴を**Score History**と呼ぶ。

Score Historyは評価値、評価方式、変更理由、根拠、記録時刻を保持する。

現在値だけを上書きせず、追加の証拠やblockerによって評価が変わった過程を追跡する。

## 情報の流れ

Workerが取得したデータは、証跡を経由して対象モデルと評価へ反映する。

```text
Engagement
  └─ Mission
       └─ Action
            └─ Execution
                 └─ Artifact
                      └─ Observation
                           ├─ Entity
                           ├─ Relation
                           ├─ Finding
                           └─ Attack Hypothesis
```

EntityとRelationからは根拠となるObservationを辿り、Observationから原文のArtifactと実行したActionまで戻れるようにする。

FindingとAttack Hypothesisからも、評価に使用したObservationとArtifactを追跡できるようにする。

## SonobatとAgentの責務

Sonobatは四領域のデータ、関連、状態遷移、証跡を保存する。

SonobatはSubAgentを起動せず、外部コマンドを実行せず、Missionの達成やAttack Hypothesisの採用を判断しない。

戦術管制はMissionを管理し、対象モデルと評価を読んで、次のActionとAttack Hypothesisの採否を決める。

Workerは割り当てられたActionだけを処理し、Execution、Artifact、ObservationをSonobatへ登録する。

Workerが必要な追加作業を見つけた場合は、親Actionの範囲内で子Actionを提案する。

## 分類例

| 情報 | 領域 | 保存する概念 |
|---|---|---|
| `example.test` | 対象モデル | Entity |
| `tcp/443` | 対象モデル | Entity |
| `alice`という利用者アカウント | 対象モデル | Entity |
| `alice`が管理画面へログインできる | 対象モデル | Relation |
| ログイン成功時のHTTP response | 証跡 | Artifact |
| responseからログイン成功を読み取った記録 | 証跡 | Observation |
| 管理画面に認可不備があるという報告対象 | 評価 | Finding |
| Credential取得から管理画面到達までの経路候補 | 評価 | Attack Hypothesis |
| 仮説の成功確率が0.6から0.9へ変わった記録 | 評価 | Score History |
| 管理画面の認可を検証する作業 | 運用 | Action |
