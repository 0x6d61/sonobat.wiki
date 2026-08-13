# Sonobat アーキテクチャ

このページは Sonobat v0.5.2 の実装を基準とする。将来構想は末尾に分離し、実装済み機能として扱わない。

## 文書の同期ルール

実装と記述が競合する場合は、`src/`、migration、testを正とする。MCP tool/resource、schema、
repository、parser、transport、entrypoint、環境変数を変更するときは、同じ変更単位でこのページと
[[Implementation Status]]を更新する。未実装の構想は「未実装の目標アーキテクチャ」にのみ記載する。

## 目的と責務

Sonobat は、自律ペネトレーションテスト向けの AttackDataGraph と MCP Server である。
スキャン結果を証跡として取り込み、再利用可能な攻撃グラフへ正規化し、データの欠損から次の
アクション候補を提案する。また、継続的テストの engagement、run、action queue、finding、
risk snapshot を同じ SQLite DB に保存する。

Sonobat が現在担う責務は次のとおり。

- nmap XML、ffuf JSON、nuclei JSONL の parse、artifact 登録、graph への normalize
- `nodes` / `edges` の CRUD、走査、attack-path preset
- graph の欠損に基づく action 候補の提案
- HackTricks の取得、増分 index、FTS5 検索
- engagement、run、action queue、action execution の永続化と MCP 操作
- finding lifecycle と risk snapshot の永続化と MCP 操作
- stdio transport による MCP tools/resources の公開

コマンド実行、scheduler、finding materializer、risk aggregator は Sonobat の外部責務であり、
現在の MCP Server は任意コマンドを実行しない。

## 実装構成

```text
MCP client / external controller / worker
                  │
                  │ MCP over stdio
                  ▼
             MCP Server
       ┌──────────┼───────────┐
       │          │           │
 graph/KB tools  ops tool  findings tool
       │          │           │
       ├──────────┼───────────┤
       │ Engine / Repositories│
       │ parser, ingest,       │
       │ normalize, propose,   │
       │ KB index, graph query │
       └──────────┬───────────┘
                  │
                  ▼
       SQLite (better-sqlite3)
```

`src/index.ts` が唯一の entrypoint である。DB を開いて migration を実行し、MCP Server を
stdio transport に接続する。HTTP entrypoint と DB adapter はまだ存在しない。

## データフロー

### スキャン結果の取り込み

1. 外部の runner/agent が許可されたツールを実行する。
2. `ingest_file` が指定ファイルを読み、`artifacts` に証跡を登録する。
3. tool 固有 parser が入力を中間表現へ変換する。
4. normalizer が `nodes` と `edges` を transaction 内で upsert する。
5. `propose` が graph の欠損を調べ、次の action 候補を返す。

ファイルパスは resolve 後に呼び出し時の working directory 配下であることを検証する。

### 継続的テスト

1. 外部 controller が `ops` で engagement と run を作成する。
2. controller が action を enqueue する。
3. 外部 worker が action を lease (`poll_action`) する。
4. worker が scope/policy と実行権限を検証し、Sonobat の外でコマンドを実行する。
5. worker が execution と artifact/ingest の結果を Sonobat に記録する。
6. finding と risk snapshot は `findings` tool 経由で記録する。

現在、手順1、2、3、5、6の保存・操作APIは実装済みだが、controller、worker、scheduler、
finding materializer、risk aggregator 自体は未実装である。

## Graph model

v4 migration で旧エンティティテーブルを `nodes` / `edges` に置き換えた。

### Node kinds

`host`, `vhost`, `service`, `endpoint`, `input`, `observation`, `credential`,
`vulnerability`, `cve`, `svc_observation` の10種。

確定的な entity は natural key により冪等に upsert する。observation、credential、
vulnerability、svc_observation は UUID を含む natural key を使う。

### Edge kinds

次の13種を公開する。

```text
HOST_SERVICE
HOST_VHOST
SERVICE_ENDPOINT
SERVICE_INPUT
SERVICE_CREDENTIAL
SERVICE_VULNERABILITY
SERVICE_OBSERVATION
ENDPOINT_INPUT
ENDPOINT_VULNERABILITY
ENDPOINT_CREDENTIAL
INPUT_OBSERVATION
VULNERABILITY_CVE
VHOST_ENDPOINT
```

edge は `(kind, source_id, target_id)` で一意である。node/edge の `props_json` は書き込み時に
Zod schema で検証し、`evidence_artifact_id` で証跡へ関連付けられる。MCP `mutate` で証跡を
省略した場合は manual artifact を使用する。

## 永続化

SQLite と `better-sqlite3` を使用し、`PRAGMA foreign_keys = ON` と
`PRAGMA user_version` による migration v0〜v5を適用する。

主要テーブルは次のとおり。

| 領域 | テーブル |
|---|---|
| legacy/ingest | `scans`, `artifacts` |
| graph | `nodes`, `edges` |
| knowledge base | `technique_docs`, `technique_docs_fts` |
| operation | `engagements`, `runs`, `action_queue`, `action_executions` |
| finding/risk | `findings`, `finding_events`, `risk_snapshots` |

Migration履歴:

| Version | 内容 |
|---|---|
| v0 | ベーススキーマ |
| v1 | `datalog_rules` 追加 |
| v2 | `vulnerabilities.status` 追加 |
| v3 | `technique_docs` と FTS5 追加 |
| v4 | graph-native `nodes` / `edges` へ移行 |
| v5 | KB増分index、運用・finding・riskテーブル、lineage columnsを追加 |

v5の詳細なtable、index、backfill設計は [[v5 DB Design]] を参照する。

## Graph query と propose

Graph query repository は recursive CTEによる有向走査、TypeScript BFSによる到達可能nodeと
最短path、次の6つのattack-path presetを提供する。

- `attack_surface`
- `critical_vulns`
- `credential_exposure`
- `unscanned_services`
- `vuln_by_host`
- `reachable_services`

`propose(hostId?)` は、service、endpoint、input、observation、active vulnerability、vhostの
欠損を調べ、`nmap_scan`、`ffuf_discovery`、`parameter_discovery`、`value_collection`、
`value_fuzz`、`vhost_discovery`、`nuclei_scan` を候補として返す。これは提案のみであり実行しない。

## MCP interface

現在は stdio transport のみを提供する。

### Tools（8）

| Tool | 責務 |
|---|---|
| `query` | node一覧・詳細、graph走査、summary、attack-path preset |
| `mutate` | node/edgeの追加、node更新・削除 |
| `ingest_file` | nmap/ffuf/nuclei outputの登録・正規化 |
| `propose` | 欠損駆動action候補 |
| `search_kb` | HackTricks FTS5検索 |
| `index_kb` | HackTricks clone/pullと増分index |
| `ops` | engagement/run/action queue/action execution |
| `findings` | finding/finding event/risk snapshot |

`ops` と `findings` は action parameter で各repository操作を多重化したtoolである。

### Resources（4）

| URI | 内容 |
|---|---|
| `sonobat://nodes` | node一覧（`kind` queryでfilter可能） |
| `sonobat://nodes/{id}` | node、入出edge、隣接node |
| `sonobat://summary` | node種別、edge、artifactの件数 |
| `sonobat://techniques/categories` | technique category一覧 |

## Knowledge base

`index_kb` は指定path、または `SONOBAT_DATA_DIR` 配下のHackTricksを対象にする。既定のdata rootは
`~/.sonobat/data/`。path未指定時はrepositoryをshallow cloneし、既存なら `git pull --ff-only`
した後、MarkdownをH2単位でchunk化する。`file_mtime` の比較により新規・更新・削除fileだけを
FTS5 indexへ反映する。Git操作にはshell文字列ではなく `execFile` を使う。

## Source layout

```text
src/
├── index.ts
├── db/
│   ├── migrate.ts
│   ├── migrations/       # v0〜v5
│   └── repository/       # graph、KB、operation、finding、risk
├── engine/               # normalize、ingest、propose、KB index、Git/data-dir
├── mcp/
│   ├── server.ts
│   ├── resources.ts
│   └── tools/            # query/mutate/ingest/propose/kb/ops/findings
├── parser/               # nmap XML、ffuf JSON、nuclei JSONL
└── types/                # graph、parser、engine、operational
```

## Runtime configuration

| 変数 | 既定値 | 内容 |
|---|---|---|
| `SONOBAT_DB_PATH` | `sonobat.db` | SQLite DB path |
| `SONOBAT_DATA_DIR` | `~/.sonobat/data/` | HackTricks等のdata root |

## 未実装の目標アーキテクチャ

- MCP Streamable HTTP transport（認証・認可・session isolation・request size limitを含む）
- SQLite / PostgreSQLを選択できるadapterと双方のmigration/contract tests
- Sonobatを共有するTactical ControllerとWorker
- scheduler、finding materializer、risk aggregator

Workerを実装する場合もMCP Serverに任意コマンド実行を混在させない。Workerはscope/policyを検証し、
許可されたexecutableと引数配列のみを実行する。queue lease、owner、期限、attempt、execution、artifactを
監査可能な形で保存し、実行権限との境界を維持する。
