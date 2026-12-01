> [English](README.md) | [简体中文](README.zh-CN.md) | [繁體中文](README.zh-TW.md) | [Español](README.es.md) | [Deutsch](README.de.md) | [Français](README.fr.md) | [日本語](README.ja.md) | [Português](README.pt.md) | [한국어](README.ko.md) | [العربية](README.ar.md) | [Русский](README.ru.md) | [Italiano](README.it.md)

# AutoWonder 迁移：Java → Python

AutoWonder（多智能体软件交付平台）从 Java 参考实现完整 1:1 迁移到 Python 的研究仓库。Java 树保持只读并继续运行，作为黄金参考；Python 实现与之并行搭建并逐域对拍。

**状态：** 方案已定稿（v3.0）；Python 实现正在 `ai-sdlc/auto-wonder-py/` 中建设。本仓库包含迁移方案、编码约束，以及已经提交的那部分 Python 工程。

## 仓库内容

| 路径 | 用途 |
| --- | --- |
| `auto-wonder-py-migration-plan.md` | 完整迁移方案：范围、包清单、技术栈、目录树、验证方式、验收标准 |
| `AGENTS.md` | 约束本目录下所有文件的 Python 编码规范 |
| `ai-sdlc/auto-wonder/` | Java 参考实现（只读，社区同步子树，禁止修改） |
| `ai-sdlc/auto-wonder-py/` | Python 实现，按 `frontend/` + `backend/` 组织 |

## 迁移范围

- Java 侧 53 个顶层包、1,012 个主源文件、481 个测试文件全部纳入，没有域被延后或裁剪。
- 契约层 1:1：84 张表 schema、执行器 WebSocket 协议全部帧、JWT claim 与密钥、bcrypt `$2a$`、AES-GCM 密文格式、`Result` 信封与错误码、API 路径/参数/camelCase 字段、tenant 隔离、18 个定时任务。
- 实现层等价重组：MyBatis XML → SQLAlchemy 2.0，Tomcat 线程池 → asyncio，Java 测试 → 等价 pytest 场景（逐场景，不逐文件）。
- 验收：现有 React 前端全部页面可用、现有执行器协议全量兼容、全 API 面等价。

## 技术栈

| 决策 | 选择 |
| --- | --- |
| Python | 3.12，由 `uv` 管理 |
| Web | FastAPI + uvicorn |
| ORM | SQLAlchemy 2.0 async + asyncmy（测试连真 MySQL，禁用 SQLite） |
| 迁移 | Alembic 仅 stamp（DDL 唯一来源仍是 Java 侧） |
| 缓存与锁 | redis-py（`redis.asyncio`） |
| 鉴权 | PyJWT（HS256）、bcrypt、cryptography（AES-GCM） |
| 存储 | aioboto3（S3/MinIO）+ oss2 |
| 定时 | APScheduler（`AsyncIOScheduler`） |
| 质量 | ruff、mypy、pytest、pytest-asyncio、import-linter |

## 硬约束

1. 绝不写入 `ai-sdlc/auto-wonder/`：社区 `git archive` + `rsync --delete` 会整体替换该子树。所有引用资产由 `backend/scripts/sync_from_java.py` 单向拷出。
2. Schema 即契约：复用 `autowonder-schema.sql`，SQLAlchemy 映射现有表，不重设计。
3. 协议即契约：逐字段实现 `scheduler-executor-protocol.md` §5 的帧，保证现有 npm 执行器零改动接入 Python 服务端。
4. 跨平台：Windows 11 + Git Bash + Docker Desktop；工具链 Python 优先，禁 POSIX-only 依赖。

## 本机启动

端口与 Java 栈错开（MySQL 33061 / Redis 63791 / MinIO 9000 / API 7002）。

```bash
cd ai-sdlc/auto-wonder-py/backend
uv run python scripts/sync_from_java.py && uv run python scripts/bootstrap_env.py
docker compose -f verify/compose/deps.yml -f verify/compose/app.yml up -d --build
uv run python -m verify smoke
```

`python -m verify` 还提供 `up`、`down`、`logs`、`authchain`、`logscan`、`parity`、`dispatch-e2e` 和 `pages`。验证矩阵与终验收标准见 `auto-wonder-py-migration-plan.md` 的 §8 与 §11。
