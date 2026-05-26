# تقرير الدفعة 18 — خطة ترحيل SEO BrowserRouter
**التاريخ:** 2026-05-16
**الموديل:** GPT-5.3-Codex / High
**الحالة:** مكتملة ✅

## ما تم
- مراجعة وضع التوجيه الحالي في التطبيق: استخدام `HashRouter` في `App.tsx`.
- مراجعة طبقة SEO الحالية: canonical/robots في الواجهة + `seo.routes.ts` + `public/robots.txt` + `public/sitemap.xml`.
- مراجعة إعدادات Vercel الحالية وتأكيد وجود rewrite شامل إلى `index.html` (قاعدة جيدة للانتقال إلى BrowserRouter).
- توثيق خطة ترحيل مرحلية آمنة إلى BrowserRouter بدون تنفيذ Runtime في هذه الدفعة.

## الحالة الحالية (Current State)
- التطبيق يعمل عبر `HashRouter`.
- الروابط المفهرسة في SEO backend تحتوي `/#/`.
- `robots.txt` الحالي يتضمن قواعد منع على مسارات hash.
- `vercel.json` يحتوي بالفعل على rewrite مناسب لـ SPA (`/:path* -> /index.html`).

## هدف الدفعة
- وضع خطة تنفيذ آمنة للانتقال إلى BrowserRouter مع الحفاظ على:
  - عدم كسر الروابط الحالية.
  - استمرار الحماية لمسارات private/noindex.
  - توافق SEO عبر canonical/sitemap/robots.

## خطة التنفيذ المرحلية المقترحة
1. Phase 1 (تهيئة):
- إضافة طبقة توافق قراءة legacy hash links وتحويلها إلى pathname/query نظيفين.
- الإبقاء مؤقتًا على قبول روابط `/#/` عبر redirect client-side.

2. Phase 2 (التحويل):
- استبدال `HashRouter` بـ `BrowserRouter` في التطبيق.
- تحديث توليد canonical/meta ليعتمد على pathname الحقيقي.

3. Phase 3 (SEO backend/public):
- تحديث `seo.routes.ts` لإنتاج روابط نظيفة بدون `#` في sitemap.
- تحديث `robots.txt` (backend/public) لقواعد noindex على المسارات الخاصة بدون hash.

4. Phase 4 (hardening):
- اختبار refresh مباشر على المسارات العميقة.
- اختبار redirect من روابط `/#/...` القديمة.
- تثبيت اختبارات smoke:seo وsmoke:frontend route loading بعد التبديل.

## معايير القبول للدفعة التنفيذية القادمة
- المسارات العامة تعمل عبر BrowserRouter مع reload بدون 404.
- المسارات الخاصة تحمل `noindex` بشكل صحيح.
- sitemap/robots لا تحتوي روابط hash.
- روابط hash القديمة تستمر بالوصول عبر redirect آمن.

## الملفات المعدّلة في هذه الدفعة
| الملف | نوع التغيير | السبب |
|-------|------------|-------|
| SEO_BROWSERROUTER_MIGRATION_PLAN_2026-05-14_AR.md | إنشاء | توثيق خطة الترحيل للدفعة 18 |
| docs/SPARK_BATCH_LEDGER_AR.md | تعديل | تحديث حالة الدفعة 18 إلى Fully closed |
| docs/SPARK_EXECUTION_ROADMAP_AR.md | تعديل | إضافة تحديث إغلاق الدفعة 18 |
| PROJECT_STATUS.md | تعديل | تحديث الحالة الحالية إلى الدفعة 18 مغلقة بالكامل |

## الملفات التي كانت معدّلة مسبقاً ولم يتم لمسها
| الملف | السبب |
|-------|-------|
| لا ينطبق | الدفعة 18 تخطيطية وتم الالتزام بنطاقها |

## نتائج الفحوصات
| الأمر | النتيجة | ملاحظات |
|------|---------|---------|
| npm --prefix server run build | ✅ | نجح |
| npm run typecheck | ✅ | نجح |
| npm run build | ✅ | نجح |
| npm run smoke:seo | ✅ | نجح |
| npm run smoke:health-readiness | ✅ | نجح |

## التحقق اليدوي
| السيناريو | النتيجة |
|-----------|---------|
| مراجعة وجود HashRouter الحالي | ✅ |
| مراجعة rewrites في vercel.json | ✅ |
| مراجعة توليد sitemap/robots الحالي | ✅ |

## فحص الإنتاج
- الدفعة تخطيطية ولا تتضمن تغييرات Runtime أو نشر Endpoint جديد.
- جاهزية التنفيذ موثقة للدفعة التالية.

## المخاطر المتبقية
- الانتقال الفعلي يحتاج إدارة دقيقة لـ legacy hash links.
- يجب الحفاظ على noindex للمسارات الخاصة بعد التحول.

## مشاكل اكتُشفت خارج نطاق الدفعة (لا تُصلح الآن)
- لا ينطبق.

## الدفعة التالية المقترحة
BATCH-19 — SEO BrowserRouter Safe Implementation
