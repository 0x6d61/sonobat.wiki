# 用語と責務

このページはSonobatの目標となるドメイン設計を定義する。
現在の物理スキーマと実装構成は[[Architecture]]を参照する。

Sonobatが管理する情報は、運用、対象モデル、評価、証跡参照の四領域に分ける。

```text
運用
 ├─ Engagement
 ├─ Mission
 └─ Action

対象モデル
 ├─ Entity
 └─ Relation

評価
 ├─ 脆弱性仮説
 ├─ 検証結果
 ├─ 成立条件
 └─ 棄却した仮説

証跡参照
 └─ Artifact
```

## 運用

### Engagement

許可された調査範囲と方針を管理する単位を**Engagement**と呼ぶ。

Engagementは対象、実施期間、禁止事項など、配下のMissionとActionが越えてはならない境界を保持する。

### Mission

戦術管制が達成しようとする調査目的を**Mission**と呼ぶ。

Missionは目的、対象、達成条件、停止条件を保持する。

「Webの攻撃面を調べる」「取得した資格情報の影響範囲を確認する」がMissionの例である。

Missionの達成は戦術管制が判断し、Sonobatは自動判定しない。

### Action

MissionをWorkerが処理できる大きさへ分けた最小作業を**Action**と呼ぶ。

Actionは目的、対象、期待する結果、停止条件、状態、担当Worker、試行回数、開始時刻、終了時刻、結果を保持する。

Workerが追加作業を必要と判断した場合は、処理中のActionを親とする子Actionを提案できる。

子Actionは戦術管制が採用した後に実行対象となる。

RunとExecutionは独立した主要概念にしない。

一回のAgent活動はActionで追跡し、再試行やWorkerの交代はActionの状態と試行履歴として扱う。

## 対象モデル

### Entity

調査対象として識別し、他の対象と区別して参照するものを**Entity**と呼ぶ。

Entityの例は次のとおりである。

- IP Address
- Host
- Virtual Host
- Network Endpoint
- Service
- Application
- Web Endpoint
- Account
- Credential
- Vulnerability

Credentialはペネトレーションテスト中に発見した資格情報を表し、Attack Data Graphの一部として保存する。

Password、Password Hash、Private Key、API Key、Access Token、Refresh Token、Session Token、Certificateは別のEntity型にせず、`Credential.kind`で区別する。

```text
Credential
 ├─ kind
 ├─ principal
 ├─ value
 └─ state
```

認可されたMCPクライアントからの通常のqueryには、Credentialの `value`を保存値のまま返す。

一方、サーバーログとMCP errorにはCredentialの `value`を出さない。

Credentialを含むDBとArtifact用ディレクトリはGitへ追加しない。

### Relation

二つのEntity間で現在採用している関係を**Relation**と呼ぶ。

```text
IP Address ─ identifies ─> Host
Host ─ exposes ─> Network Endpoint
Network Endpoint ─ runs ─> Service
Virtual Host ─ routes_to ─> Application
Application ─ exposes ─> Web Endpoint
Credential ─ authenticates_to ─> Service
```

Entity型とRelation型の追加規約はMigrationで定義する。

設定ファイルによって実行時に型を増やす方式は採用しない。

### Attack Data Graph

EntityとRelationを組み合わせた探索用モデルを**Attack Data Graph**と呼ぶ。

```text
Attack Data Graph = Entity + Relation
```

Mission、Action、評価、ArtifactはAttack Data Graphへ含めない。

NodeとEdgeは物理実装を説明するときだけ使い、ドメイン用語にはEntityとRelationを使う。

## 評価

Agentが判断を再開するために必要な仮説と検証結果を**評価**として保存する。

評価には次の情報を含める。

- 脆弱性仮説
- 仮説の検証結果
- 初期侵入の成立条件
- 権限昇格の成立条件
- 未確認の前提条件
- 成立を妨げている条件
- 仮説を支持または否定するArtifact
- 棄却した高コストな仮説と棄却理由

棄却した仮説も削除しない。

戦術管制が同じ高コストな調査を繰り返さないためである。

評価はEntityとRelationを参照するが、調査対象そのものではないためAttack Data Graphとは分けて保存する。

## 証跡参照

### Artifact

Sonobatの外部に保存したファイルへの参照を**Artifact**と呼ぶ。

初期実装では次の情報だけを保持する。

```text
Artifact
 ├─ id
 ├─ action_id
 └─ path
```

Artifactの `path` は、`SONOBAT_ARTIFACT_DIR`を基準とする相対パスとして保存する。

環境変数が未設定の場合、`SONOBAT_ARTIFACT_DIR`の既定値は `~/.sonobat/artifacts` とする。

```text
DBに保存する値:
engagements/example/missions/web-surface/actions/scan-ports/output.xml

実際のファイル:
~/.sonobat/artifacts/engagements/example/missions/web-surface/actions/scan-ports/output.xml
```

Sonobatは起動時に `~` をホームディレクトリへ展開する。

相対パスを解決した結果がArtifact用ディレクトリの外へ出る場合は登録と参照を拒否する。

絶対パスと、`../`によってArtifact用ディレクトリの外へ出るパスも受け付けない。

SHA-256、ファイルサイズ、MIME type、検証状態は初期実装に含めず、必要になった時点で追加する。

## ファイルに保存する情報

次の情報はDBへ取り込まず、Artifact用ディレクトリへファイルとして保存する。

- Nmap、ffuf、linPEASなどの生出力
- HTTP raw response
- Exploit試行の標準出力と標準エラー
- 大量の列挙結果
- PCAP
- 取得したソースコード
- 辞書
- スクリーンショット
- セッションログ

Workerはファイルを解釈し、後続の判断に必要な情報だけをEntity、Relation、評価としてSonobatへ登録する。

Sonobat CoreはNmapやffufなどの固有形式を知らない。

決定的なParserが必要な場合は、Sonobat Coreの外部にある任意のAdapterとして利用する。

## 情報の流れ

```text
Engagement
 └─ Mission
     └─ Action
         ├─ Artifactへの相対パス
         ├─ EntityとRelationの更新
         └─ 仮説と検証結果の更新
```

CredentialなどのEntityから、その発見根拠となるArtifactを参照できるようにする。

Artifactからは、そのファイルを取得したAction、Mission、Engagementまで辿れるようにする。

## SonobatとAgentの責務

Sonobatは四領域の構造化データ、関連、状態遷移、Artifactへの相対パスを保存する。

Sonobatは外部コマンドを実行せず、SubAgentを起動せず、Missionの達成や仮説の採否を判断しない。

戦術管制はMissionを管理し、対象モデルと評価を読んで、次のActionと仮説の採否を決める。

Workerは割り当てられたActionを処理し、ツール出力をArtifact用ディレクトリへ保存する。

WorkerはArtifactへの相対パスと、出力から読み取ったEntity、Relation、評価をSonobatへ登録する。

Workerが必要な追加作業を見つけた場合は、親Actionの範囲内で子Actionを提案する。
