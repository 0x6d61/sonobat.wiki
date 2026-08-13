# 実装状況と目標アーキテクチャ

## Issue 34とIssue 36の実装

Issue 34でMissionとArtifact Treeを中心とする構成へ変更し、Issue 36でWorker向けの実行ライフサイクルを追加している。

- DB：SQLite（better-sqlite3）、Migration v0からv8
- Mission：目的、対象、達成条件、停止条件、状態を保存
- Target validation：型付き参照、参照先、Engagement所属、NodeとHostのscopeを検証
- Action：`mission_id` と `parent_action_id` によるMission Tree
- Artifact Tree：Action、Execution、Artifact、Observationの由来を保存
- Artifact保存：許可root、容量上限、SHA-256検証、Base64内容の管理領域への保存
- Observation：保存、NodeとEdgeの反映、Findingの作成または更新を一つのトランザクションで実行
- Attack Data Graph：Credentialを含む型付きNodeとEdge
- HTTP Graph：Network Endpoint、HTTP Origin、Web Endpoint
- 型定義：Node型とEdge型をv6 Migrationの登録表へ保存
- Action Context：対象Graph、scope、policy、親Action、Execution、Observation、Artifact、Findingを取得
- Parser：nmap、ffuf、nucleiの専用Parserとツール固有取り込みを削除
- Propose：特定ツール名を含まないAction種類へ変更
- Worker lifecycle：Executionの開始、Artifact登録、ExecutionとActionの原子的な終了
- Worker lease：対応可能なAction種類による取得、期限更新、期限切れActionの再取得
- 子Action提案：親の対象範囲を継承した `proposed` Actionの登録と戦術管制による採用
- MCP：stdio transport、10 tools、4 resources

MCP toolsは `query`、`mutate`、`propose`、`search_kb`、`index_kb`、`ops`、
`findings`、`missions`、`observe`、`worker` である。

`missions` はMissionの操作、Mission Tree、Action Contextを扱う。

`observe` はArtifactの解釈結果を受け取り、Observation、Attack Data Graph、Finding、Finding Eventの変更を原子的に保存する。

`worker` はleaseを検証し、Executionの開始、Artifact内容の保存、子Actionの提案、ExecutionとActionの終了を扱う。

`ops` の `adopt_action` は、戦術管制が採用した `proposed` Actionだけを実行待ちへ移す。

`secret` に分類されたArtifactは、明示的に許可したRepository取得とAction Contextだけに含める。

Missionの達成はSonobatが判定せず、戦術管制が確定する。

WorkerによるArtifactの解釈とコマンド実行はSonobatの外部責務である。

## 未実装の目標アーキテクチャ

- stdioに加え、MCP Streamable HTTPで接続できるサーバー
- SQLiteとPostgreSQLを設定で選択できるDB adapterとMigration
- Agent基盤が対応した場合のMCP profile分離
- scheduler、finding materializer、risk aggregator

SonobatのMCP Server自体には任意コマンド実行を追加しない。

WorkerはActionを取得し、外部で許可されたコマンドを実行して、Execution、Artifact、ObservationをSonobatへ記録する。
