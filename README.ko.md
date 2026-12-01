> [English](README.md) | [简体中文](README.zh-CN.md) | [繁體中文](README.zh-TW.md) | [Español](README.es.md) | [Deutsch](README.de.md) | [Français](README.fr.md) | [日本語](README.ja.md) | [Português](README.pt.md) | [한국어](README.ko.md) | [العربية](README.ar.md) | [Русский](README.ru.md) | [Italiano](README.it.md)

# AutoWonder 마이그레이션: Java → Python

AutoWonder(멀티 에이전트 소프트웨어 딜리버리 플랫폼)를 Java 참조 구현에서 Python으로 완전 1:1 마이그레이션하는 연구 저장소입니다. Java 트리는 읽기 전용으로 유지되며 골든 마스터로 계속 실행되고, Python 구현은 병렬로 구축해 그것과 대조합니다.

**상태:** 계획 확정(v3.0). Python 구현은 `ai-sdlc/auto-wonder-py/`에서 진행 중입니다. 이 저장소에는 마이그레이션 계획, 코딩 제약, 그리고 이미 커밋된 Python 프로젝트 일부가 들어 있습니다.

## 저장소 내용

| 경로 | 용도 |
| --- | --- |
| `auto-wonder-py-migration-plan.md` | 전체 마이그레이션 계획: 범위, 패키지 목록, 스택, 디렉터리 트리, 검증, 인수 기준 |
| `AGENTS.md` | 이 트리의 모든 파일에 적용되는 Python 코딩 제약 |
| `ai-sdlc/auto-wonder/` | Java 참조 구현(읽기 전용, 커뮤니티 동기화 서브트리, 편집 금지) |
| `ai-sdlc/auto-wonder-py/` | Python 구현, `frontend/` + `backend/` 구성 |

## 마이그레이션 범위

- Java 쪽 최상위 패키지 53개, 기본 소스 파일 1,012개, 테스트 파일 481개를 모두 포함하며, 연기되거나 잘린 도메인은 없습니다.
- 계약은 1:1입니다: 84개 테이블 스키마, 실행기 WebSocket 프로토콜의 모든 프레임, JWT claim과 비밀 키, bcrypt `$2a$`, AES-GCM 암호문 형식, `Result` 봉투와 오류 코드, API 경로/파라미터/camelCase 필드, tenant 격리, 18개 예약 작업.
- 구현은 동등하게 재구성합니다: MyBatis XML → SQLAlchemy 2.0, Tomcat 스레드 → asyncio, Java 테스트 → 동등한 pytest 시나리오(파일 단위가 아니라 시나리오 단위).
- 인수 기준: 기존 React 프런트엔드의 모든 페이지가 동작하고, 기존 실행기 프로토콜이 완전히 호환되며, 전체 API 표면이 동등할 것.

## 스택

| 결정 | 선택 |
| --- | --- |
| Python | 3.12, `uv`로 관리 |
| Web | FastAPI + uvicorn |
| ORM | SQLAlchemy 2.0 async + asyncmy(테스트는 실제 MySQL, SQLite 금지) |
| 마이그레이션 | Alembic은 stamp만(DDL의 유일한 출처는 여전히 Java 쪽) |
| 캐시와 잠금 | redis-py (`redis.asyncio`) |
| 인증 | PyJWT(HS256), bcrypt, cryptography(AES-GCM) |
| 스토리지 | aioboto3(S3/MinIO) + oss2 |
| 작업 | APScheduler (`AsyncIOScheduler`) |
| 품질 | ruff, mypy, pytest, pytest-asyncio, import-linter |

## 강제 사항

1. `ai-sdlc/auto-wonder/`에는 절대 쓰지 않습니다. 커뮤니티 `git archive` + `rsync --delete`가 이 서브트리 전체를 교체합니다. 참조 자산은 `backend/scripts/sync_from_java.py`가 한 방향으로 복사합니다.
2. 스키마가 계약입니다: `autowonder-schema.sql`을 재사용하고 기존 테이블을 매핑하며 다시 설계하지 않습니다.
3. 프로토콜이 계약입니다: `scheduler-executor-protocol.md` §5의 프레임을 필드 단위로 구현해 기존 npm 실행기가 수정 없이 Python 서버에 접속하게 합니다.
4. 크로스 플랫폼: Windows 11 + Git Bash + Docker Desktop. 도구는 Python 우선이며 POSIX 전용 의존성은 쓰지 않습니다.

## 로컬 실행

포트는 Java 스택과 겹치지 않게 어긋나 있습니다(MySQL 33061 / Redis 63791 / MinIO 9000 / API 7002).

```bash
cd ai-sdlc/auto-wonder-py/backend
uv run python scripts/sync_from_java.py && uv run python scripts/bootstrap_env.py
docker compose -f verify/compose/deps.yml -f verify/compose/app.yml up -d --build
uv run python -m verify smoke
```

`python -m verify`는 `up`, `down`, `logs`, `authchain`, `logscan`, `parity`, `dispatch-e2e`, `pages`도 제공합니다. 검증 매트릭스와 최종 인수 기준은 `auto-wonder-py-migration-plan.md`의 §8과 §11에 있습니다.
