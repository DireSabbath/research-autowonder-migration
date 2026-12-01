> [English](README.md) | [简体中文](README.zh-CN.md) | [繁體中文](README.zh-TW.md) | [Español](README.es.md) | [Deutsch](README.de.md) | [Français](README.fr.md) | [日本語](README.ja.md) | [Português](README.pt.md) | [한국어](README.ko.md) | [العربية](README.ar.md) | [Русский](README.ru.md) | [Italiano](README.it.md)

# AutoWonder-Migration: Java → Python

Forschungsrepository für die vollständige 1:1-Migration von AutoWonder — einer Plattform für Softwarelieferung mit mehreren Agenten — von der Java-Referenzimplementierung nach Python. Der Java-Baum bleibt schreibgeschützt und läuft weiter als Golden Master; die Python-Implementierung entsteht parallel und wird dagegen verglichen.

**Status:** Plan abgeschlossen (v3.0); die Python-Implementierung entsteht in `ai-sdlc/auto-wonder-py/`. Dieses Repository enthält den Migrationsplan, die Coding-Vorgaben und den bereits eingecheckten Teil des Python-Projekts.

## Inhalt des Repositories

| Pfad | Zweck |
| --- | --- |
| `auto-wonder-py-migration-plan.md` | Der vollständige Migrationsplan: Umfang, Paketinventar, Stack, Verzeichnisbaum, Verifikation, Abnahmekriterien |
| `AGENTS.md` | Python-Coding-Vorgaben für jede Datei in diesem Baum |
| `ai-sdlc/auto-wonder/` | Java-Referenzimplementierung (schreibgeschützt, community-synchronisierter Teilbaum; niemals bearbeiten) |
| `ai-sdlc/auto-wonder-py/` | Python-Implementierung, gegliedert in `frontend/` + `backend/` |

## Migrationsumfang

- 53 oberste Java-Pakete, 1.012 Hauptquelldateien, 481 Testdateien — alle Domänen enthalten, keine zurückgestellt oder gestrichen.
- Der Vertrag ist 1:1: Schema mit 84 Tabellen, alle Frames des Executor-WebSocket-Protokolls, JWT-Claims und -Secret, bcrypt `$2a$`, AES-GCM-Chiffreformat, der `Result`-Umschlag und die Fehlercodes, API-Pfade/-Parameter/-camelCase-Felder, Tenant-Isolierung, 18 geplante Jobs.
- Die Implementierung wird neu gruppiert: MyBatis XML → SQLAlchemy 2.0, Tomcat-Threads → asyncio, Java-Tests → äquivalente pytest-Szenarien (nach Szenario, nicht Datei für Datei).
- Abnahme: jede Seite des bestehenden React-Frontends funktioniert, das bestehende Executor-Protokoll ist vollständig kompatibel und die gesamte API-Oberfläche ist äquivalent.

## Stack

| Entscheidung | Wahl |
| --- | --- |
| Python | 3.12, verwaltet von `uv` |
| Web | FastAPI + uvicorn |
| ORM | SQLAlchemy 2.0 async + asyncmy (echtes MySQL in Tests, kein SQLite) |
| Migrationen | Alembic, nur stamp (die Java-Seite bleibt die einzige DDL-Quelle) |
| Cache und Sperren | redis-py (`redis.asyncio`) |
| Auth | PyJWT (HS256), bcrypt, cryptography (AES-GCM) |
| Speicher | aioboto3 (S3/MinIO) + oss2 |
| Jobs | APScheduler (`AsyncIOScheduler`) |
| Qualität | ruff, mypy, pytest, pytest-asyncio, import-linter |

## Harte Vorgaben

1. Niemals in `ai-sdlc/auto-wonder/` schreiben: Ein Community-`git archive` + `rsync --delete` ersetzt diesen ganzen Teilbaum. Alle referenzierten Assets werden von `backend/scripts/sync_from_java.py` in eine Richtung herauskopiert.
2. Das Schema ist der Vertrag: `autowonder-schema.sql` wiederverwenden, die vorhandenen Tabellen abbilden, niemals neu entwerfen.
3. Das Protokoll ist der Vertrag: `scheduler-executor-protocol.md` §5 Frame für Frame umsetzen, damit bestehende npm-Executoren unverändert an den Python-Server anbinden.
4. Plattformübergreifend: Windows 11 + Git Bash + Docker Desktop; Werkzeuge zuerst in Python, keine POSIX-only-Abhängigkeiten.

## Lokal starten

Die Ports sind gegenüber dem Java-Stack versetzt (MySQL 33061 / Redis 63791 / MinIO 9000 / API 7002).

```bash
cd ai-sdlc/auto-wonder-py/backend
uv run python scripts/sync_from_java.py && uv run python scripts/bootstrap_env.py
docker compose -f verify/compose/deps.yml -f verify/compose/app.yml up -d --build
uv run python -m verify smoke
```

`python -m verify` bietet außerdem `up`, `down`, `logs`, `authchain`, `logscan`, `parity`, `dispatch-e2e` und `pages`. Die Verifikationsmatrix und die endgültigen Abnahmekriterien stehen in §8 und §11 von `auto-wonder-py-migration-plan.md`.
