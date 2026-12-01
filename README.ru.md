> [English](README.md) | [简体中文](README.zh-CN.md) | [繁體中文](README.zh-TW.md) | [Español](README.es.md) | [Deutsch](README.de.md) | [Français](README.fr.md) | [日本語](README.ja.md) | [Português](README.pt.md) | [한국어](README.ko.md) | [العربية](README.ar.md) | [Русский](README.ru.md) | [Italiano](README.it.md)

# Миграция AutoWonder: Java → Python

Исследовательский репозиторий для полной миграции 1:1 AutoWonder — платформы доставки программного обеспечения с несколькими агентами — с эталонной реализации на Java на Python. Дерево Java остаётся доступным только для чтения и продолжает работать как golden master; реализация на Python создаётся параллельно и сверяется с ним.

**Статус:** план утверждён (v3.0); реализация на Python ведётся в `ai-sdlc/auto-wonder-py/`. В репозитории хранятся план миграции, ограничения по коду и уже закоммиченная часть проекта на Python.

## Что содержит репозиторий

| Путь | Назначение |
| --- | --- |
| `auto-wonder-py-migration-plan.md` | Полный план миграции: объём, перечень пакетов, стек, дерево каталогов, проверка, критерии приёмки |
| `AGENTS.md` | Ограничения на код Python, действующие для каждого файла в этом дереве |
| `ai-sdlc/auto-wonder/` | Эталонная реализация на Java (только чтение, синхронизируемое сообществом поддерево; никогда не редактировать) |
| `ai-sdlc/auto-wonder-py/` | Реализация на Python, устроенная как `frontend/` + `backend/` |

## Объём миграции

- 53 пакета верхнего уровня Java, 1 012 основных исходных файлов, 481 файл тестов — все домены включены, ничего не отложено и не сокращено.
- Контракт 1:1: схема из 84 таблиц, все кадры протокола WebSocket исполнителя, claims и секрет JWT, bcrypt `$2a$`, формат шифротекста AES-GCM, конверт `Result` и коды ошибок, пути/параметры/поля camelCase API, изоляция tenant, 18 плановых задач.
- Реализация перегруппирована: MyBatis XML → SQLAlchemy 2.0, потоки Tomcat → asyncio, тесты Java → эквивалентные сценарии pytest (по сценариям, а не по файлам).
- Приёмка: работают все страницы существующего фронтенда на React, существующий протокол исполнителя полностью совместим, вся поверхность API эквивалентна.

## Стек

| Решение | Выбор |
| --- | --- |
| Python | 3.12, управляется `uv` |
| Web | FastAPI + uvicorn |
| ORM | SQLAlchemy 2.0 async + asyncmy (в тестах настоящий MySQL, без SQLite) |
| Миграции | Alembic, только stamp (единственный источник DDL — по-прежнему сторона Java) |
| Кеш и блокировки | redis-py (`redis.asyncio`) |
| Аутентификация | PyJWT (HS256), bcrypt, cryptography (AES-GCM) |
| Хранилище | aioboto3 (S3/MinIO) + oss2 |
| Задачи | APScheduler (`AsyncIOScheduler`) |
| Качество | ruff, mypy, pytest, pytest-asyncio, import-linter |

## Жёсткие ограничения

1. Никогда не писать в `ai-sdlc/auto-wonder/`: общественный `git archive` + `rsync --delete` заменяет это поддерево целиком. Все используемые ресурсы копируются в одну сторону скриптом `backend/scripts/sync_from_java.py`.
2. Схема — это контракт: переиспользовать `autowonder-schema.sql`, отобразить существующие таблицы, ничего не перепроектировать.
3. Протокол — это контракт: реализовать `scheduler-executor-protocol.md` §5 кадр за кадром, чтобы существующие исполнители npm подключались к серверу Python без изменений.
4. Кроссплатформенность: Windows 11 + Git Bash + Docker Desktop; инструменты в первую очередь на Python, без зависимостей только для POSIX.

## Локальный запуск

Порты смещены относительно стека Java (MySQL 33061 / Redis 63791 / MinIO 9000 / API 7002).

```bash
cd ai-sdlc/auto-wonder-py/backend
uv run python scripts/sync_from_java.py && uv run python scripts/bootstrap_env.py
docker compose -f verify/compose/deps.yml -f verify/compose/app.yml up -d --build
uv run python -m verify smoke
```

`python -m verify` также предоставляет `up`, `down`, `logs`, `authchain`, `logscan`, `parity`, `dispatch-e2e` и `pages`. Матрица проверки и окончательные критерии приёмки — в §8 и §11 файла `auto-wonder-py-migration-plan.md`.
