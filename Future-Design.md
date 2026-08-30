# 将来設計

このページは未実装の拡張だけを記録する。

現在の実装は[[Architecture]]を参照する。

vNextの論理構成と責務の配置は[[vNext Target Architecture]]を参照する。

## HTTP transport

stdioに加えてMCP Streamable HTTPへ対応する構想がある。

実装時には認証、認可、TLS、session isolation、request size limitを定義する。

## PostgreSQL

SQLiteとPostgreSQLを設定で選択できるDB adapterを検討する。

repositoryの意味論を共通化し、DB固有SQLをadapterとMigrationの境界へ閉じ込める。

## 自動処理

次の処理は未実装である。

- scheduler
- finding materializer
- risk aggregator

これらを追加しても、Sonobatが外部コマンドを実行する構成にはしない。
