# 実装状況と目標アーキテクチャ

## 現在の実装（v0.5.2）

- DB: SQLite（better-sqlite3）、graph-native な `nodes` / `edges` と運用テーブル
- Migration: v0〜v5。`PRAGMA user_version` で管理
- Parser: nmap XML、ffuf JSON、nuclei JSONL
- Engine: normalize、ingest、欠損駆動 propose、HackTricks の増分 index
- Graph query: recursive CTE と 6 種類の attack-path preset
- Repository: node、edge、graph query、technique doc、engagement、run、action queue、
  action execution、finding、risk snapshot
- MCP: stdio transport、8 tools、4 resources

MCP tools は `query`、`mutate`、`ingest_file`、`propose`、`search_kb`、`index_kb`、
`ops`、`findings`。`ops` が engagement/run/action/execution を扱い、`findings` が finding と
risk snapshot を扱う。

## 目標アーキテクチャ（未実装）

次の拡張は方針であり、現在の実装済み機能として扱わないこと。

- stdio に加えて HTTP（MCP Streamable HTTP）で接続できるサーバー
- SQLite / PostgreSQL を設定で選択できる DB adapter と migration
- 同じ Sonobat を共有する Tactical Controller と Worker
  - Tactical Controller は graph、run、queue、finding を読み、次の action を投入する
  - Worker は action を lease し、許可されたコマンドを実行する
  - Worker は execution、artifact、ingest 結果を Sonobat に記録する
- scheduler、finding materializer、risk aggregator

Runner/Worker によるコマンド実行は現時点では Sonobat の外部責務である。実装する際は、
Sonobat の MCP Server 自体に任意コマンド実行を混在させず、queue lease と実行権限の境界を
明示すること。

