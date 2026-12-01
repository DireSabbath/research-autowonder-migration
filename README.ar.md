> [English](README.md) | [简体中文](README.zh-CN.md) | [繁體中文](README.zh-TW.md) | [Español](README.es.md) | [Deutsch](README.de.md) | [Français](README.fr.md) | [日本語](README.ja.md) | [Português](README.pt.md) | [한국어](README.ko.md) | [العربية](README.ar.md) | [Русский](README.ru.md) | [Italiano](README.it.md)

# ترحيل AutoWonder: من Java إلى Python

مستودع بحثي لترحيل AutoWonder — منصة تسليم برمجيات متعددة الوكلاء — من التنفيذ المرجعي بلغة Java إلى Python بترحيل كامل 1:1. تبقى شجرة Java للقراءة فقط وتواصل العمل كمرجع ذهبي، ويُبنى تنفيذ Python بالتوازي ويُقارَن به.

**الحالة:** الخطة نهائية (v3.0)؛ تنفيذ Python قيد الإنشاء في `ai-sdlc/auto-wonder-py/`. يحتوي هذا المستودع خطة الترحيل وقيود كتابة الكود والجزء الملتزَم بالفعل من مشروع Python.

## محتوى المستودع

| المسار | الغرض |
| --- | --- |
| `auto-wonder-py-migration-plan.md` | خطة الترحيل الكاملة: النطاق، جرد الحزم، التقنيات، شجرة الأدلة، التحقق، معايير القبول |
| `AGENTS.md` | قيود كتابة كود Python التي تنطبق على كل ملف في هذه الشجرة |
| `ai-sdlc/auto-wonder/` | التنفيذ المرجعي بلغة Java (للقراءة فقط، شجرة فرعية تُزامنها المجتمع؛ لا تُعدّلها أبداً) |
| `ai-sdlc/auto-wonder-py/` | تنفيذ Python، منظّم كـ `frontend/` + `backend/` |

## نطاق الترحيل

- 53 حزمة Java عليا و1,012 ملف مصدري رئيسي و481 ملف اختبار — جميع النطاقات مشمولة، ولا شيء مؤجَّل أو محذوف.
- العقد بنسبة 1:1: مخطط من 84 جدولاً، وكل إطارات بروتوكول WebSocket للمنفِّذ، وclaims ومفتاح JWT، وbcrypt `$2a$`، وصيغة النص المشفّر AES-GCM، ومغلّف `Result` وأكواد الأخطاء، ومسارات/معاملات/حقول camelCase في الAPI، وعزل tenant، و18 مهمة مجدولة.
- يُعاد تنظيم التنفيذ: MyBatis XML ← SQLAlchemy 2.0، وخيوط Tomcat ← asyncio، واختبارات Java ← سيناريوهات pytest مكافئة (بحسب السيناريو لا بحسب الملف).
- القبول: كل صفحة في واجهة React الحالية تعمل، وبروتوكول المنفِّذ الحالي متوافق تماماً، وسطح الAPI كله مكافئ.

## التقنيات

| القرار | الاختيار |
| --- | --- |
| Python | 3.12، يديره `uv` |
| الويب | FastAPI + uvicorn |
| ORM | SQLAlchemy 2.0 async + asyncmy (MySQL حقيقي في الاختبارات، دون SQLite) |
| الترحيلات | Alembic بـ stamp فقط (يبقى جانب Java المصدر الوحيد لـ DDL) |
| التخزين المؤقت والأقفال | redis-py (`redis.asyncio`) |
| المصادقة | PyJWT (HS256) وbcrypt وcryptography (AES-GCM) |
| التخزين | aioboto3 (S3/MinIO) + oss2 |
| المهام | APScheduler (`AsyncIOScheduler`) |
| الجودة | ruff وmypy وpytest وpytest-asyncio وimport-linter |

## قيود صارمة

1. لا تكتب أبداً في `ai-sdlc/auto-wonder/`: فأمر `git archive` + `rsync --delete` المجتمعي يستبدل هذه الشجرة الفرعية بالكامل. تُنسخ الأصول المرجعية في اتجاه واحد عبر `backend/scripts/sync_from_java.py`.
2. المخطط هو العقد: أعد استخدام `autowonder-schema.sql` واربط الجداول الموجودة ولا تُعِد التصميم.
3. البروتوكول هو العقد: نفّذ إطارات `scheduler-executor-protocol.md` §5 حقلاً بحقل ليتصل المنفّذون الحاليون بـ npm بخادم Python دون أي تعديل.
4. عبر المنصات: Windows 11 + Git Bash + Docker Desktop؛ الأدوات تبدأ بـ Python، دون اعتماديات خاصة بـ POSIX فقط.

## التشغيل محلياً

المنافذ منزاحة عن حزمة Java (MySQL 33061 / Redis 63791 / MinIO 9000 / API 7002).

```bash
cd ai-sdlc/auto-wonder-py/backend
uv run python scripts/sync_from_java.py && uv run python scripts/bootstrap_env.py
docker compose -f verify/compose/deps.yml -f verify/compose/app.yml up -d --build
uv run python -m verify smoke
```

يوفّر `python -m verify` أيضاً `up` و`down` و`logs` و`authchain` و`logscan` و`parity` و`dispatch-e2e` و`pages`. مصفوفة التحقق ومعايير القبول النهائية في §8 و§11 من `auto-wonder-py-migration-plan.md`.
