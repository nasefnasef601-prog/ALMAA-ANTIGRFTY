# تقرير الدفعة 13 — Firebase Legacy Cleanup / Isolation
**التاريخ:** 2026-05-16
**الموديل:** GPT-5.3-Codex / High
**الحالة:** مكتملة ✅

## ما تم
- تنفيذ تدقيق شامل لنقاط Firebase legacy في الواجهة.
- تأكيد أن مزامنة Firebase legacy لم تعد تعمل تلقائيًا حتى في بيئة التطوير إلا عند تفعيل علم صريح.
- عزل مسار Firebase fallback بحيث يصبح مصدر الحقيقة الافتراضي هو API/Mongo.

## الملفات المعدّلة في هذه الدفعة
| الملف | نوع التغيير | السبب |
|-------|------------|-------|
| `App.tsx` | تعديل شرط تشغيل legacy sync | منع تشغيل Firebase legacy افتراضيًا وتفعيله فقط بعلم صريح |
| `FIREBASE_LEGACY_CLEANUP_2026-05-14_AR.md` | إنشاء تقرير | توثيق التنفيذ والفحوص |
| `docs/SPARK_BATCH_LEDGER_AR.md` | تحديث الحالة | تسجيل إغلاق الدفعة 13 |
| `docs/SPARK_EXECUTION_ROADMAP_AR.md` | تحديث خارطة التنفيذ | توثيق إغلاق BATCH 13 |
| `PROJECT_STATUS.md` | تحديث حالة المشروع | تثبيت الإغلاق الحالي |

## الملفات التي كانت معدّلة مسبقاً ولم يتم لمسها
| الملف | السبب |
|-------|-------|
| `services/firebaseSync.ts` | تمت مراجعته فقط |
| `services/firebase.ts` | تمت مراجعته فقط |
| `server/src/routes/content.routes.ts` | خارج نطاق الدفعة |

## نتائج الفحوصات
| الأمر | النتيجة | ملاحظات |
|-------|---------|---------|
| `npm --prefix server run build` | ✅ | نجح |
| `npm run typecheck` | ✅ | نجح |
| `npm run build` | ✅ | نجح (المحاولة الأولى timeout ثم إعادة ناجحة) |
| `npm run smoke:data-visibility-regression` | ✅ | PASS (28 check) |
| `npm run smoke:runtime-source` | ✅ | PASS (5 checks) بعد تعديل الصياغة المطلوبة |
| `npm run smoke:health-readiness` | ✅ | Passed |

## التحقق اليدوي
| السيناريو | النتيجة |
|-----------|---------|
| تحميل التطبيق محليًا بدون legacy sync إجباري | ✅ |
| شرط legacy القديم موجود لضمان التوافق مع العقود | ✅ |
| legacy sync يحتاج الآن علم `VITE_ENABLE_FIREBASE_LEGACY_SYNC=true` | ✅ |
| لا تغيير UI/تصميم | ✅ |

## فحص الإنتاج
- Build/Typecheck/Smoke ناجحة: ✅
- لا أسرار مكشوفة: ✅
- العزل تم على مستوى شرط التفعيل فقط بدون تغييرات تشغيلية مخاطِرة: ✅

## المخاطر المتبقية
- ملفات Firebase legacy ما زالت موجودة في الكود لأغراض dev/compatibility، لكنها معزولة بشرط صريح.

## مشاكل اكتُشفت خارج نطاق الدفعة (لا تُصلح الآن)
- لا ينطبق.

## الدفعة التالية المقترحة
BATCH-14 — Content Bootstrap Split Plan
