# 戦術管制アーキテクチャ案

> 状態: 検討用の草案。このページに記載した機能は、まだ実装されていない。

## 1. 目的

Sonobatを共有世界状態として、戦術管制が全体を見て次のActionを決め、複数のWorkerが
個々のActionを並列処理する。Workerの結果でSonobatが更新され、戦術管制が次の判断を行う。

```text
                       戦術管制
                   全体状況だけを見る
                           │
                  「次に何をやるか？」
                           ▼
                      Action Queue
                 ┌─────────┼─────────┐
                 ▼         ▼         ▼
             Worker A  Worker B  Worker C
                 │         │         │
               局所問題    局所問題    局所問題
                 │         │         │
                 └─────────┼─────────┘
                           ▼
                        Sonobat
                           │
                     世界状態を更新
                           │
                           ▼
                       戦術管制
```

## 2. 基本方針

- 戦術管制は全体を見る。
- Workerは取得した局所問題だけを処理する。
- Sonobatは世界状態とAction Queueを管理する。
- Sonobat自身は外部コマンドを実行しない。
- 初期実装では必要最小限の仕組みだけを作り、必要性が確認できるまで複雑な制御を追加しない。

## 3. 戦術管制

戦術管制はEngagement全体の状況を読み、次に行うことを決定する。

担当すること:

- AttackDataGraph、Finding、Run、Action Queue、実行結果を読む
- 未調査箇所や危険度、進捗から次のActionを決める
- 起点ActionをAction Queueへ投入する
- 不要になったActionを中止する
- Workerの結果で世界状態が変わったら再判断する

担当しないこと:

- nmap、ffuf、nucleiなどのコマンドを直接実行しない
- 個々のツール出力を直接解析しない
- Workerの局所的な処理手順まで決めない

初期実装では、一定間隔でSonobatの状態を確認する単純な方式でよい。

## 4. Worker

WorkerはAction Queueから自身が処理できるActionを取得し、結果をSonobatへ返す。

担当すること:

- 自身が扱える種類のActionだけを取得する
- 実行履歴、標準出力・標準エラーのArtifact、終了状態、エラーを記録する
- ツール出力をSonobatへ取り込み、世界状態を更新する
- 親Actionの範囲内で必要になった追加作業を子Actionとして登録する
- 取得期限内に完了できない場合は期限を更新するか、安全に再試行可能な状態へ戻す

安全上の最低条件:

- Actionを実行する直前に、対象がEngagementの対象範囲内であることを確認する
- シェル文字列を直接実行せず、許可された実行ファイルと引数配列を使う
- 子Actionで親Actionの対象範囲を拡張しない

これ以外の高度な能力登録、Worker間調整、複雑な予算管理は、必要性が確認されるまで導入しない。

## 5. Sonobat

Sonobatは戦術管制とWorkerが共有する状態を保存し、Action Queueの整合性を守る。

担当すること:

- AttackDataGraph（`nodes` / `edges`）の保存と検索
- Engagement、Run、Action、実行履歴、Artifact、Findingの保存
- Actionの投入、取得、期限更新、完了、失敗、中止
- 同じActionの重複投入と複数Workerによる同時取得の防止
- Artifactの取り込みとグラフの更新
- 戦術管制とWorkerに対する接続口の提供

担当しないこと:

- 外部コマンドの実行
- 次の戦術を決めること
- Worker固有の処理手順を持つこと

Action Queueは当面Sonobatの一部としてSQLiteに保持する。外部メッセージブローカーは使わない。

## 6. 世界状態

世界状態は、Sonobatが保持する次の情報の総称とする。

| 情報 | 内容 |
|---|---|
| AttackDataGraph | 対象、サービス、接続先、入力、認証情報、脆弱性など |
| Artifact | ツール出力とグラフ更新の証跡 |
| Engagement / Run | 対象範囲、規約、実行単位 |
| Action Queue | 未処理、処理中、完了した作業と親子関係 |
| 実行履歴 | 実行者、入出力、終了状態、エラー、所要時間 |
| Finding | 発見事項とその状態 |

危険度の集計や履歴は必要になった時点で追加する。初期の制御循環には必須としない。

## 7. Actionの親子関係

戦術管制が投入するActionを起点Actionとする。

```text
起点Action: Web攻撃面を調べる
 ├─ 子Action: ffufで接続先を探す
 │   ├─ 子Action: /adminの入力項目を調べる
 │   └─ 子Action: /adminをnucleiで検査する
 └─ 子Action: 仮想ホストを探す
```

Workerは作業中に追加調査が必要だと分かった場合、現在のActionを親として子Actionを登録できる。

子Actionの最低限の規則:

- `parent_action_id` に現在のActionを指定する
- 親と同じ `engagement_id` を使う
- 原則として親と同じ `run_id` を使う
- 親の対象範囲を超えない
- 同じ内容の実行中Actionがあれば重複して投入しない

親Actionは、自身の処理結果を記録した時点で完了としてよい。子Actionの完了待ちや結果集約は
戦術管制が世界状態を見て判断する。初期実装では `waiting_children` のような追加状態を導入しない。

## 8. Actionの状態

現行の状態を基本とする。

```text
queued ──取得──> running ──完了──> succeeded
  │                 │
  │                 ├─再試行──> queued
  │                 ├─失敗────> failed
  │                 └─中止────> canceled
  └─中止─────────────────────> canceled
```

- WorkerがActionを取得すると、取得者と取得期限を記録する。
- 処理が続いている間は、必要に応じて取得期限を更新する。
- 取得期限が切れたActionは、試行回数が残っていれば別のWorkerが再取得できる。
- 完了・失敗時には必ず実行履歴を残す。

初期実装では世代番号などを追加せず、現行の取得者と取得期限を使う。期限切れWorkerからの遅延更新が
実際に問題になった場合に、競合防止方式を追加する。

## 9. 処理の流れ

```text
1. 戦術管制がSonobatの全体状況を読む
2. 戦術管制が次の起点Actionを投入する
3. Workerが自身の扱えるActionを取得する
4. Workerが対象範囲を確認し、ツールを実行する
5. Workerが実行履歴とArtifactを記録する
6. Workerがツール出力をSonobatへ取り込む
7. 必要であればWorkerが子Actionを投入する
8. WorkerがActionを完了または失敗にする
9. 戦術管制が更新後の世界状態を読み、次を判断する
```

## 10. 接続方法

現在の標準入出力MCPは維持する。

初期実装では、戦術管制とWorkerを同じ環境で動かし、既存MCPまたはSonobatの公開操作を使う。
別ホストから接続する必要が生じた段階で、認証付きのMCP Streamable HTTPを追加する。

PostgreSQL対応も、複数ホスト構成やSQLiteの同時実行制約が問題になった段階で進める。

## 11. 最初に実装する範囲

### 第1段階: Action Queueの不足機能

- Workerが扱えるActionだけを取得するための種類指定
- 取得期限の更新
- 期限切れActionの再取得
- 親子Actionの登録と一覧
- 親子でEngagementとRunが一致することの検証

### 第2段階: Worker

- 独立したWorkerプロセス
- 許可されたツールと引数配列による実行
- 実行履歴とArtifactの記録
- Sonobatへの取り込み
- 子Actionの登録

### 第3段階: 戦術管制

- 全体状況の取得
- 次のActionを決める単純な判断循環
- 起点Actionの投入
- 停止条件

HTTP、PostgreSQL、高度な危険度集計、複雑な予算管理は、この三段階には含めない。

## 12. 現行実装から再利用できるもの

- `engagements`, `runs`, `action_queue`, `action_executions`
- `parent_action_id`、優先順位、重複排除、試行回数、取得者、取得期限
- Actionと実行履歴のリポジトリ、`ops` MCPツール
- Artifact取り込み、AttackDataGraph、Findingのリポジトリ

追加が必要なもの:

- Action種類を指定した取得
- 取得期限の更新と期限切れActionの再取得
- Actionの親子検索と整合性検証
- 独立したWorker
- 戦術管制

## 13. 未決事項

1. Workerを一つの汎用プロセスにするか、ツール別に分けるか。
2. 子Actionを作れるAction種類を制限するか。
3. 取得期限と更新間隔の既定値をいくつにするか。
4. 初期の戦術管制が、どの情報から次のActionを決めるか。
