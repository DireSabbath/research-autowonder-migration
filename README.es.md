> [English](README.md) | [简体中文](README.zh-CN.md) | [繁體中文](README.zh-TW.md) | [Español](README.es.md) | [Deutsch](README.de.md) | [Français](README.fr.md) | [日本語](README.ja.md) | [Português](README.pt.md) | [한국어](README.ko.md) | [العربية](README.ar.md) | [Русский](README.ru.md) | [Italiano](README.it.md)

# Migración de AutoWonder: Java → Python

Repositorio de investigación para migrar AutoWonder —una plataforma de entrega de software con múltiples agentes— de su implementación de referencia en Java a Python, con una equivalencia 1:1 completa. El árbol Java permanece de solo lectura y sigue ejecutándose como patrón oro; la implementación en Python se construye en paralelo y se compara contra él.

**Estado:** Plan cerrado (v3.0); la implementación en Python está en construcción en `ai-sdlc/auto-wonder-py/`. Este repositorio contiene el plan de migración, las restricciones de código y la parte del proyecto Python ya confirmada.

## Contenido del repositorio

| Ruta | Propósito |
| --- | --- |
| `auto-wonder-py-migration-plan.md` | El plan completo de migración: alcance, inventario de paquetes, stack, árbol de directorios, verificación, criterios de aceptación |
| `AGENTS.md` | Restricciones de código Python que se aplican a todos los archivos de este árbol |
| `ai-sdlc/auto-wonder/` | Implementación de referencia en Java (solo lectura, subárbol sincronizado por la comunidad; nunca editar) |
| `ai-sdlc/auto-wonder-py/` | Implementación en Python, organizada como `frontend/` + `backend/` |

## Alcance de la migración

- 53 paquetes Java de nivel superior, 1,012 archivos fuente principales y 481 archivos de prueba: todos los dominios incluidos, ninguno aplazado ni recortado.
- El contrato es 1:1: esquema de 84 tablas, tramas del protocolo WebSocket del ejecutor, claims y secreto JWT, bcrypt `$2a$`, formato de texto cifrado AES-GCM, el sobre `Result` y los códigos de error, rutas/parámetros/campos camelCase de la API, aislamiento de tenant y 18 tareas programadas.
- La implementación se reorganiza: MyBatis XML → SQLAlchemy 2.0, hilos de Tomcat → asyncio, pruebas Java → escenarios pytest equivalentes (por escenario, no archivo por archivo).
- Aceptación: todas las páginas del front end React existente funcionan, el protocolo del ejecutor existente es totalmente compatible y toda la superficie de API es equivalente.

## Stack

| Decisión | Elección |
| --- | --- |
| Python | 3.12, gestionado por `uv` |
| Web | FastAPI + uvicorn |
| ORM | SQLAlchemy 2.0 async + asyncmy (MySQL real en las pruebas, sin SQLite) |
| Migraciones | Alembic, solo stamp (el lado Java sigue siendo la única fuente de DDL) |
| Caché y bloqueos | redis-py (`redis.asyncio`) |
| Autenticación | PyJWT (HS256), bcrypt, cryptography (AES-GCM) |
| Almacenamiento | aioboto3 (S3/MinIO) + oss2 |
| Tareas | APScheduler (`AsyncIOScheduler`) |
| Calidad | ruff, mypy, pytest, pytest-asyncio, import-linter |

## Restricciones estrictas

1. Nunca escribir en `ai-sdlc/auto-wonder/`: un `git archive` + `rsync --delete` de la comunidad reemplaza todo ese subárbol. Todos los recursos referenciados se copian en un solo sentido con `backend/scripts/sync_from_java.py`.
2. El esquema es el contrato: reutilizar `autowonder-schema.sql`, mapear las tablas existentes, nunca rediseñar.
3. El protocolo es el contrato: implementar `scheduler-executor-protocol.md` §5 trama por trama para que los ejecutores npm existentes se conecten al servidor Python sin cambios.
4. Multiplataforma: Windows 11 + Git Bash + Docker Desktop; herramientas primero en Python, sin dependencias exclusivas de POSIX.

## Ejecución local

Los puertos están desplazados respecto al stack Java (MySQL 33061 / Redis 63791 / MinIO 9000 / API 7002).

```bash
cd ai-sdlc/auto-wonder-py/backend
uv run python scripts/sync_from_java.py && uv run python scripts/bootstrap_env.py
docker compose -f verify/compose/deps.yml -f verify/compose/app.yml up -d --build
uv run python -m verify smoke
```

`python -m verify` también ofrece `up`, `down`, `logs`, `authchain`, `logscan`, `parity`, `dispatch-e2e` y `pages`. La matriz de verificación y los criterios finales de aceptación están en §8 y §11 de `auto-wonder-py-migration-plan.md`.
