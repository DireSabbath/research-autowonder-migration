> [English](README.md) | [简体中文](README.zh-CN.md) | [繁體中文](README.zh-TW.md) | [Español](README.es.md) | [Deutsch](README.de.md) | [Français](README.fr.md) | [日本語](README.ja.md) | [Português](README.pt.md) | [한국어](README.ko.md) | [العربية](README.ar.md) | [Русский](README.ru.md) | [Italiano](README.it.md)

# Migration AutoWonder : Java → Python

Dépôt de recherche pour une migration 1:1 complète d'AutoWonder — une plateforme de livraison logicielle multi-agents — de son implémentation de référence Java vers Python. L'arbre Java reste en lecture seule et continue de tourner comme maître de référence ; l'implémentation Python est construite en parallèle et comparée à lui.

**État :** plan finalisé (v3.0) ; l'implémentation Python est en cours dans `ai-sdlc/auto-wonder-py/`. Ce dépôt contient le plan de migration, les contraintes de code et la partie déjà versionnée du projet Python.

## Contenu du dépôt

| Chemin | Rôle |
| --- | --- |
| `auto-wonder-py-migration-plan.md` | Le plan de migration complet : périmètre, inventaire des paquets, pile technique, arborescence, vérification, critères d'acceptation |
| `AGENTS.md` | Contraintes de code Python qui s'appliquent à tous les fichiers de cet arbre |
| `ai-sdlc/auto-wonder/` | Implémentation de référence Java (lecture seule, sous-arbre synchronisé par la communauté ; ne jamais modifier) |
| `ai-sdlc/auto-wonder-py/` | Implémentation Python, organisée en `frontend/` + `backend/` |

## Périmètre de la migration

- 53 paquets Java de premier niveau, 1 012 fichiers source principaux et 481 fichiers de test : tous les domaines sont inclus, aucun n'est reporté ni retiré.
- Le contrat est 1:1 : schéma de 84 tables, trames du protocole WebSocket de l'exécuteur, claims et secret JWT, bcrypt `$2a$`, format de chiffré AES-GCM, enveloppe `Result` et codes d'erreur, chemins/paramètres/champs camelCase de l'API, isolation des tenants, 18 tâches planifiées.
- L'implémentation est réorganisée : MyBatis XML → SQLAlchemy 2.0, threads Tomcat → asyncio, tests Java → scénarios pytest équivalents (par scénario, pas fichier par fichier).
- Acceptation : toutes les pages du front end React existant fonctionnent, le protocole de l'exécuteur existant est totalement compatible et toute la surface d'API est équivalente.

## Pile technique

| Décision | Choix |
| --- | --- |
| Python | 3.12, géré par `uv` |
| Web | FastAPI + uvicorn |
| ORM | SQLAlchemy 2.0 async + asyncmy (vrai MySQL dans les tests, pas de SQLite) |
| Migrations | Alembic, stamp uniquement (le côté Java reste la seule source de DDL) |
| Cache et verrous | redis-py (`redis.asyncio`) |
| Authentification | PyJWT (HS256), bcrypt, cryptography (AES-GCM) |
| Stockage | aioboto3 (S3/MinIO) + oss2 |
| Tâches | APScheduler (`AsyncIOScheduler`) |
| Qualité | ruff, mypy, pytest, pytest-asyncio, import-linter |

## Contraintes strictes

1. Ne jamais écrire dans `ai-sdlc/auto-wonder/` : un `git archive` + `rsync --delete` communautaire remplace tout ce sous-arbre. Toutes les ressources référencées sont copiées en un seul sens par `backend/scripts/sync_from_java.py`.
2. Le schéma est le contrat : réutiliser `autowonder-schema.sql`, mapper les tables existantes, ne jamais reconcevoir.
3. Le protocole est le contrat : implémenter `scheduler-executor-protocol.md` §5 trame par trame pour que les exécuteurs npm existants se connectent au serveur Python sans modification.
4. Multiplateforme : Windows 11 + Git Bash + Docker Desktop ; outillage d'abord en Python, aucune dépendance exclusivement POSIX.

## Lancer en local

Les ports sont décalés par rapport à la pile Java (MySQL 33061 / Redis 63791 / MinIO 9000 / API 7002).

```bash
cd ai-sdlc/auto-wonder-py/backend
uv run python scripts/sync_from_java.py && uv run python scripts/bootstrap_env.py
docker compose -f verify/compose/deps.yml -f verify/compose/app.yml up -d --build
uv run python -m verify smoke
```

`python -m verify` propose aussi `up`, `down`, `logs`, `authchain`, `logscan`, `parity`, `dispatch-e2e` et `pages`. La matrice de vérification et les critères finaux d'acceptation se trouvent aux §8 et §11 de `auto-wonder-py-migration-plan.md`.
