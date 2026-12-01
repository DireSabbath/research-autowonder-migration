> [English](README.md) | [简体中文](README.zh-CN.md) | [繁體中文](README.zh-TW.md) | [Español](README.es.md) | [Deutsch](README.de.md) | [Français](README.fr.md) | [日本語](README.ja.md) | [Português](README.pt.md) | [한국어](README.ko.md) | [العربية](README.ar.md) | [Русский](README.ru.md) | [Italiano](README.it.md)

# Migração do AutoWonder: Java → Python

Repositório de pesquisa para migrar o AutoWonder — uma plataforma de entrega de software com múltiplos agentes — da implementação de referência em Java para Python, com equivalência 1:1 completa. A árvore Java permanece somente leitura e continua rodando como padrão de referência; a implementação em Python é construída em paralelo e comparada com ela.

**Estado:** plano finalizado (v3.0); a implementação em Python está em andamento em `ai-sdlc/auto-wonder-py/`. Este repositório contém o plano de migração, as restrições de código e a parte já versionada do projeto Python.

## Conteúdo do repositório

| Caminho | Finalidade |
| --- | --- |
| `auto-wonder-py-migration-plan.md` | O plano completo de migração: escopo, inventário de pacotes, stack, árvore de diretórios, verificação, critérios de aceitação |
| `AGENTS.md` | Restrições de código Python que se aplicam a todos os arquivos desta árvore |
| `ai-sdlc/auto-wonder/` | Implementação de referência em Java (somente leitura, subárvore sincronizada pela comunidade; nunca editar) |
| `ai-sdlc/auto-wonder-py/` | Implementação em Python, organizada em `frontend/` + `backend/` |

## Escopo da migração

- 53 pacotes Java de nível superior, 1.012 arquivos-fonte principais e 481 arquivos de teste: todos os domínios incluídos, nenhum adiado ou cortado.
- O contrato é 1:1: esquema de 84 tabelas, quadros do protocolo WebSocket do executor, claims e segredo JWT, bcrypt `$2a$`, formato de texto cifrado AES-GCM, envelope `Result` e códigos de erro, caminhos/parâmetros/campos camelCase da API, isolamento de tenant e 18 tarefas agendadas.
- A implementação é reorganizada: MyBatis XML → SQLAlchemy 2.0, threads do Tomcat → asyncio, testes Java → cenários pytest equivalentes (por cenário, não arquivo por arquivo).
- Aceitação: todas as páginas do front end React existente funcionam, o protocolo do executor existente é totalmente compatível e toda a superfície de API é equivalente.

## Stack

| Decisão | Escolha |
| --- | --- |
| Python | 3.12, gerenciado pelo `uv` |
| Web | FastAPI + uvicorn |
| ORM | SQLAlchemy 2.0 async + asyncmy (MySQL real nos testes, sem SQLite) |
| Migrações | Alembic, apenas stamp (o lado Java continua sendo a única fonte de DDL) |
| Cache e bloqueios | redis-py (`redis.asyncio`) |
| Autenticação | PyJWT (HS256), bcrypt, cryptography (AES-GCM) |
| Armazenamento | aioboto3 (S3/MinIO) + oss2 |
| Tarefas | APScheduler (`AsyncIOScheduler`) |
| Qualidade | ruff, mypy, pytest, pytest-asyncio, import-linter |

## Restrições rígidas

1. Nunca escrever em `ai-sdlc/auto-wonder/`: um `git archive` + `rsync --delete` da comunidade substitui toda essa subárvore. Todos os recursos referenciados são copiados em um único sentido por `backend/scripts/sync_from_java.py`.
2. O esquema é o contrato: reutilizar `autowonder-schema.sql`, mapear as tabelas existentes, nunca redesenhar.
3. O protocolo é o contrato: implementar `scheduler-executor-protocol.md` §5 quadro a quadro para que os executores npm existentes se conectem ao servidor Python sem alterações.
4. Multiplataforma: Windows 11 + Git Bash + Docker Desktop; ferramentas primeiro em Python, sem dependências exclusivas de POSIX.

## Executar localmente

As portas são deslocadas em relação ao stack Java (MySQL 33061 / Redis 63791 / MinIO 9000 / API 7002).

```bash
cd ai-sdlc/auto-wonder-py/backend
uv run python scripts/sync_from_java.py && uv run python scripts/bootstrap_env.py
docker compose -f verify/compose/deps.yml -f verify/compose/app.yml up -d --build
uv run python -m verify smoke
```

`python -m verify` também oferece `up`, `down`, `logs`, `authchain`, `logscan`, `parity`, `dispatch-e2e` e `pages`. A matriz de verificação e os critérios finais de aceitação estão nos §8 e §11 de `auto-wonder-py-migration-plan.md`.
