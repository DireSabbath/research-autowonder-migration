> [English](README.md) | [简体中文](README.zh-CN.md) | [繁體中文](README.zh-TW.md) | [Español](README.es.md) | [Deutsch](README.de.md) | [Français](README.fr.md) | [日本語](README.ja.md) | [Português](README.pt.md) | [한국어](README.ko.md) | [العربية](README.ar.md) | [Русский](README.ru.md) | [Italiano](README.it.md)

# Migrazione di AutoWonder: Java → Python

Repository di ricerca per una migrazione 1:1 completa di AutoWonder — una piattaforma di delivery software multi-agente — dall'implementazione di riferimento in Java a Python. L'albero Java resta in sola lettura e continua a girare come golden master; l'implementazione Python viene costruita in parallelo e confrontata con esso.

**Stato:** piano finalizzato (v3.0); l'implementazione Python è in corso in `ai-sdlc/auto-wonder-py/`. Questo repository contiene il piano di migrazione, i vincoli di codice e la parte già versionata del progetto Python.

## Contenuto del repository

| Percorso | Scopo |
| --- | --- |
| `auto-wonder-py-migration-plan.md` | Il piano di migrazione completo: ambito, inventario dei pacchetti, stack, albero delle directory, verifica, criteri di accettazione |
| `AGENTS.md` | Vincoli di codice Python validi per ogni file di questo albero |
| `ai-sdlc/auto-wonder/` | Implementazione di riferimento in Java (sola lettura, sottoalbero sincronizzato dalla community; non modificare mai) |
| `ai-sdlc/auto-wonder-py/` | Implementazione Python, organizzata in `frontend/` + `backend/` |

## Ambito della migrazione

- 53 pacchetti Java di primo livello, 1.012 file sorgente principali e 481 file di test: tutti i domini inclusi, nessuno rinviato o tagliato.
- Il contratto è 1:1: schema di 84 tabelle, frame del protocollo WebSocket dell'esecutore, claim e segreto JWT, bcrypt `$2a$`, formato del cifrato AES-GCM, envelope `Result` e codici di errore, percorsi/parametri/campi camelCase dell'API, isolamento dei tenant, 18 job pianificati.
- L'implementazione è riorganizzata: MyBatis XML → SQLAlchemy 2.0, thread Tomcat → asyncio, test Java → scenari pytest equivalenti (per scenario, non file per file).
- Accettazione: tutte le pagine del front end React esistente funzionano, il protocollo dell'esecutore esistente è pienamente compatibile e l'intera superficie API è equivalente.

## Stack

| Decisione | Scelta |
| --- | --- |
| Python | 3.12, gestito da `uv` |
| Web | FastAPI + uvicorn |
| ORM | SQLAlchemy 2.0 async + asyncmy (MySQL reale nei test, niente SQLite) |
| Migrazioni | Alembic, solo stamp (il lato Java resta l'unica fonte di DDL) |
| Cache e lock | redis-py (`redis.asyncio`) |
| Autenticazione | PyJWT (HS256), bcrypt, cryptography (AES-GCM) |
| Archiviazione | aioboto3 (S3/MinIO) + oss2 |
| Job | APScheduler (`AsyncIOScheduler`) |
| Qualità | ruff, mypy, pytest, pytest-asyncio, import-linter |

## Vincoli rigidi

1. Non scrivere mai in `ai-sdlc/auto-wonder/`: un `git archive` + `rsync --delete` della community sostituisce tutto quel sottoalbero. Tutte le risorse referenziate vengono copiate in una sola direzione da `backend/scripts/sync_from_java.py`.
2. Lo schema è il contratto: riusare `autowonder-schema.sql`, mappare le tabelle esistenti, non riprogettare mai.
3. Il protocollo è il contratto: implementare `scheduler-executor-protocol.md` §5 frame per frame, così che gli esecutori npm esistenti si colleghino al server Python senza modifiche.
4. Multipiattaforma: Windows 11 + Git Bash + Docker Desktop; strumenti prima di tutto in Python, nessuna dipendenza solo POSIX.

## Avvio in locale

Le porte sono sfalsate rispetto allo stack Java (MySQL 33061 / Redis 63791 / MinIO 9000 / API 7002).

```bash
cd ai-sdlc/auto-wonder-py/backend
uv run python scripts/sync_from_java.py && uv run python scripts/bootstrap_env.py
docker compose -f verify/compose/deps.yml -f verify/compose/app.yml up -d --build
uv run python -m verify smoke
```

`python -m verify` offre anche `up`, `down`, `logs`, `authchain`, `logscan`, `parity`, `dispatch-e2e` e `pages`. La matrice di verifica e i criteri finali di accettazione sono nei §8 e §11 di `auto-wonder-py-migration-plan.md`.
