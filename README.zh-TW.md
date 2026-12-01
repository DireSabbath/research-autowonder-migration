> [English](README.md) | [简体中文](README.zh-CN.md) | [繁體中文](README.zh-TW.md) | [Español](README.es.md) | [Deutsch](README.de.md) | [Français](README.fr.md) | [日本語](README.ja.md) | [Português](README.pt.md) | [한국어](README.ko.md) | [العربية](README.ar.md) | [Русский](README.ru.md) | [Italiano](README.it.md)

# AutoWonder 遷移：Java → Python

AutoWonder（多代理軟體交付平台）從 Java 參考實作完整 1:1 遷移到 Python 的研究倉庫。Java 樹保持唯讀並繼續執行，作為黃金參考；Python 實作與之並行建置並逐域對拍。

**狀態：** 方案已定稿（v3.0）；Python 實作正在 `ai-sdlc/auto-wonder-py/` 中建置。本倉庫包含遷移方案、編碼約束，以及已經提交的那部分 Python 工程。

## 倉庫內容

| 路徑 | 用途 |
| --- | --- |
| `auto-wonder-py-migration-plan.md` | 完整遷移方案：範圍、套件清單、技術棧、目錄樹、驗證方式、驗收標準 |
| `AGENTS.md` | 約束本目錄下所有檔案的 Python 編碼規範 |
| `ai-sdlc/auto-wonder/` | Java 參考實作（唯讀，社群同步子樹，禁止修改） |
| `ai-sdlc/auto-wonder-py/` | Python 實作，依 `frontend/` + `backend/` 組織 |

## 遷移範圍

- Java 側 53 個頂層套件、1,012 個主源檔案、481 個測試檔案全部納入，沒有領域被延後或裁剪。
- 契約層 1:1：84 張表 schema、執行器 WebSocket 協定全部訊框、JWT claim 與金鑰、bcrypt `$2a$`、AES-GCM 密文格式、`Result` 信封與錯誤碼、API 路徑/參數/camelCase 欄位、tenant 隔離、18 個定時任務。
- 實作層等價重組：MyBatis XML → SQLAlchemy 2.0，Tomcat 執行緒池 → asyncio，Java 測試 → 等價 pytest 情境（逐情境，不逐檔案）。
- 驗收：現有 React 前端全部頁面可用、現有執行器協定全量相容、全 API 面等價。

## 技術棧

| 決策 | 選擇 |
| --- | --- |
| Python | 3.12，由 `uv` 管理 |
| Web | FastAPI + uvicorn |
| ORM | SQLAlchemy 2.0 async + asyncmy（測試連真 MySQL，禁用 SQLite） |
| 遷移 | Alembic 僅 stamp（DDL 唯一來源仍是 Java 側） |
| 快取與鎖 | redis-py（`redis.asyncio`） |
| 鑑權 | PyJWT（HS256）、bcrypt、cryptography（AES-GCM） |
| 儲存 | aioboto3（S3/MinIO）+ oss2 |
| 定時 | APScheduler（`AsyncIOScheduler`） |
| 品質 | ruff、mypy、pytest、pytest-asyncio、import-linter |

## 硬性約束

1. 絕不寫入 `ai-sdlc/auto-wonder/`：社群 `git archive` + `rsync --delete` 會整體替換該子樹。所有引用資產由 `backend/scripts/sync_from_java.py` 單向拷出。
2. Schema 即契約：沿用 `autowonder-schema.sql`，SQLAlchemy 映射現有表，不重新設計。
3. 協定即契約：逐欄位實作 `scheduler-executor-protocol.md` §5 的訊框，保證現有 npm 執行器零改動接入 Python 服務端。
4. 跨平台：Windows 11 + Git Bash + Docker Desktop；工具鏈 Python 優先，禁 POSIX-only 相依。

## 本機啟動

連接埠與 Java 棧錯開（MySQL 33061 / Redis 63791 / MinIO 9000 / API 7002）。

```bash
cd ai-sdlc/auto-wonder-py/backend
uv run python scripts/sync_from_java.py && uv run python scripts/bootstrap_env.py
docker compose -f verify/compose/deps.yml -f verify/compose/app.yml up -d --build
uv run python -m verify smoke
```

`python -m verify` 另提供 `up`、`down`、`logs`、`authchain`、`logscan`、`parity`、`dispatch-e2e` 和 `pages`。驗證矩陣與終驗收標準見 `auto-wonder-py-migration-plan.md` 的 §8 與 §11。
