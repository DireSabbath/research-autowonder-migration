> [English](README.md) | [简体中文](README.zh-CN.md) | [繁體中文](README.zh-TW.md) | [Español](README.es.md) | [Deutsch](README.de.md) | [Français](README.fr.md) | [日本語](README.ja.md) | [Português](README.pt.md) | [한국어](README.ko.md) | [العربية](README.ar.md) | [Русский](README.ru.md) | [Italiano](README.it.md)

# AutoWonder マイグレーション：Java → Python

AutoWonder（マルチエージェント型ソフトウェアデリバリープラットフォーム）を Java のリファレンス実装から Python へ完全 1:1 で移行するための研究リポジトリです。Java ツリーは読み取り専用のまま稼働を続け、ゴールデンマスターとして機能します。Python 実装は並行して構築し、それと突き合わせます。

**状態：** 計画は確定済み（v3.0）。Python 実装は `ai-sdlc/auto-wonder-py/` で進行中です。本リポジトリには移行計画、コーディング制約、およびコミット済みの Python プロジェクトの一部が含まれます。

## リポジトリの内容

| パス | 目的 |
| --- | --- |
| `auto-wonder-py-migration-plan.md` | 移行計画の全体：範囲、パッケージ一覧、スタック、ディレクトリツリー、検証、受け入れ基準 |
| `AGENTS.md` | このツリー内のすべてのファイルに適用される Python コーディング制約 |
| `ai-sdlc/auto-wonder/` | Java リファレンス実装（読み取り専用、コミュニティ同期のサブツリー。編集禁止） |
| `ai-sdlc/auto-wonder-py/` | Python 実装（`frontend/` + `backend/` 構成） |

## 移行範囲

- Java 側のトップレベルパッケージ 53 個、メインソース 1,012 ファイル、テスト 481 ファイルをすべて対象とし、保留や削減したドメインはありません。
- 契約は 1:1：84 テーブルのスキーマ、エグゼキュータ WebSocket プロトコルの全フレーム、JWT の claim と秘密鍵、bcrypt `$2a$`、AES-GCM の暗号文形式、`Result` エンベロープとエラーコード、API のパス/パラメータ/camelCase フィールド、tenant 分離、18 個のスケジュールジョブ。
- 実装は等価に再構成：MyBatis XML → SQLAlchemy 2.0、Tomcat スレッド → asyncio、Java テスト → 等価な pytest シナリオ（ファイル単位ではなくシナリオ単位）。
- 受け入れ：既存 React フロントエンドの全ページが動作し、既存エグゼキュータプロトコルが完全互換で、API 面が全体として等価であること。

## スタック

| 決定 | 選択 |
| --- | --- |
| Python | 3.12（`uv` で管理） |
| Web | FastAPI + uvicorn |
| ORM | SQLAlchemy 2.0 async + asyncmy（テストは実 MySQL、SQLite は使用しない） |
| マイグレーション | Alembic は stamp のみ（DDL の唯一の出所は Java 側のまま） |
| キャッシュとロック | redis-py（`redis.asyncio`） |
| 認証 | PyJWT（HS256）、bcrypt、cryptography（AES-GCM） |
| ストレージ | aioboto3（S3/MinIO）+ oss2 |
| ジョブ | APScheduler（`AsyncIOScheduler`） |
| 品質 | ruff、mypy、pytest、pytest-asyncio、import-linter |

## 厳守事項

1. `ai-sdlc/auto-wonder/` には決して書き込みません。コミュニティの `git archive` + `rsync --delete` がこのサブツリー全体を置き換えます。参照資産は `backend/scripts/sync_from_java.py` が一方向にコピーします。
2. スキーマが契約です：`autowonder-schema.sql` を再利用し、既存テーブルをマッピングし、再設計はしません。
3. プロトコルが契約です：`scheduler-executor-protocol.md` §5 のフレームをフィールド単位で実装し、既存の npm エグゼキュータが無改修で Python サーバーに接続できるようにします。
4. クロスプラットフォーム：Windows 11 + Git Bash + Docker Desktop。ツールは Python 優先で、POSIX 専用の依存は使いません。

## ローカル起動

ポートは Java スタックとずらしてあります（MySQL 33061 / Redis 63791 / MinIO 9000 / API 7002）。

```bash
cd ai-sdlc/auto-wonder-py/backend
uv run python scripts/sync_from_java.py && uv run python scripts/bootstrap_env.py
docker compose -f verify/compose/deps.yml -f verify/compose/app.yml up -d --build
uv run python -m verify smoke
```

`python -m verify` には `up`、`down`、`logs`、`authchain`、`logscan`、`parity`、`dispatch-e2e`、`pages` もあります。検証マトリクスと最終受け入れ基準は `auto-wonder-py-migration-plan.md` の §8 と §11 にあります。
