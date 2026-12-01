> [English](README.md) | [简体中文](README.zh-CN.md) | [繁體中文](README.zh-TW.md) | [Español](README.es.md) | [Deutsch](README.de.md) | [Français](README.fr.md) | [日本語](README.ja.md) | [Português](README.pt.md) | [한국어](README.ko.md) | [العربية](README.ar.md) | [Русский](README.ru.md) | [Italiano](README.it.md)

# AutoWonder Migration: Java → Python

Research repo for a full 1:1 migration of AutoWonder — a multi-agent software delivery platform — from its Java reference implementation to Python. The Java tree stays read-only and keeps running as the golden master; the Python implementation is built in parallel and compared against it.

**Status:** Plan finalized (v3.0); the Python implementation is under construction in `ai-sdlc/auto-wonder-py/`. This repo holds the migration plan, the coding constraints, and the part of the Python project already committed.

## What this repo contains

| Path | Purpose |
| --- | --- |
| `auto-wonder-py-migration-plan.md` | The full migration plan: scope, package inventory, stack, directory tree, verification, acceptance criteria |
| `AGENTS.md` | Python coding constraints that apply to every file in this tree |
| `ai-sdlc/auto-wonder/` | Java reference implementation (read-only, community-synced subtree; never edit) |
| `ai-sdlc/auto-wonder-py/` | Python implementation, laid out as `frontend/` + `backend/` |

## Migration scope

- 53 top-level Java packages, 1,012 main source files, 481 test files — every domain included, none deferred or trimmed.
- The contract is 1:1: 84-table schema, executor WebSocket protocol frames, JWT claims and secret, bcrypt `$2a$`, AES-GCM ciphertext format, the `Result` envelope and error codes, API paths/parameters/camelCase fields, tenant isolation, 18 scheduled jobs.
- The implementation is regrouped: MyBatis XML → SQLAlchemy 2.0, Tomcat threads → asyncio, Java tests → equivalent pytest scenarios (by scenario, not file by file).
- Acceptance: every page of the existing React front end works, the existing executor protocol is fully compatible, and the entire API surface is equivalent.

## Stack

| Decision | Choice |
| --- | --- |
| Python | 3.12, managed by `uv` |
| Web | FastAPI + uvicorn |
| ORM | SQLAlchemy 2.0 async + asyncmy (real MySQL in tests, no SQLite) |
| Migrations | Alembic, stamp only (the Java side stays the only DDL source) |
| Cache and locks | redis-py (`redis.asyncio`) |
| Auth | PyJWT (HS256), bcrypt, cryptography (AES-GCM) |
| Storage | aioboto3 (S3/MinIO) + oss2 |
| Jobs | APScheduler (`AsyncIOScheduler`) |
| Quality | ruff, mypy, pytest, pytest-asyncio, import-linter |

## Hard constraints

1. Never write into `ai-sdlc/auto-wonder/`: a community `git archive` + `rsync --delete` replaces that whole subtree. Referenced assets are copied out one way by `backend/scripts/sync_from_java.py`.
2. The schema is the contract: reuse `autowonder-schema.sql`, map the existing tables, never redesign.
3. The protocol is the contract: implement `scheduler-executor-protocol.md` §5 frame by frame so the existing npm executors connect to the Python server unchanged.
4. Cross-platform: Windows 11 + Git Bash + Docker Desktop; Python-first tooling, no POSIX-only dependencies.

## Run locally

Ports are offset from the Java stack (MySQL 33061 / Redis 63791 / MinIO 9000 / API 7002).

```bash
cd ai-sdlc/auto-wonder-py/backend
uv run python scripts/sync_from_java.py && uv run python scripts/bootstrap_env.py
docker compose -f verify/compose/deps.yml -f verify/compose/app.yml up -d --build
uv run python -m verify smoke
```

`python -m verify` also offers `up`, `down`, `logs`, `authchain`, `logscan`, `parity`, `dispatch-e2e` and `pages`. The verification matrix and the final acceptance criteria are in §8 and §11 of `auto-wonder-py-migration-plan.md`.
