# دفعة 02 — حماية التلاعب بمبلغ وطريقة الدفع

**التاريخ:** 2026-05-16  
**الحالة:** Programmatically closed, check pending  

## السبب
حماية طلبات الدفع من الاعتماد على قيم `payload` القادمة من الواجهة في الحسابات الحرجة (مبلغ، اسم البند، المسار المشمول)، خصوصًا بعد ملاحظات سابقة حول خطورة التلاعب بالمدفوعات.

## نطاق الدفعة
- اختبارات smoke مخصصة لمنع tampering في `/payment.requests` و `/payment.discount-codes/preview`.
- لا تغييرات UI/تصميم/تصنيفات.
- لا تغييرات على RBAC/API broad أو Pagination أو SEO.

## ما تم تنفيذه
1. إضافة/تحسين سكربت فحص الدفع:
   - `scripts/smoke-payment-tampering-contract.mjs`
   - التحقق من:
     - استخدام resolver موثوق للحسابات (`buildTrustedPaymentTarget`).
     - عدم الاعتماد على `payload.amount` في حساب المبلغ النهائي.
     - حفظ `itemName / packageId / includedCourseIds / currency` من مصدر موثوق.
     - التحقق من ownership/discount عبر معرفات موثوقة.
     - التحقق من سلوك `/discount-codes/preview`.
2. تشغيل فحوص batch:
   - `npm run smoke:payment-tampering` (نجح).
   - `npm --prefix server run build` (نجح).
   - `npm run smoke:api-phase4` (نجح).
   - `npm run typecheck` (نجح).
   - `npm run build` (نجح).
3. تحديث حالة الدفعة في:
   - `docs/SPARK_BATCH_LEDGER_AR.md`.

## الملفات المعدّلة في هذه الدفعة
- `scripts/smoke-payment-tampering-contract.mjs` (ملف جديد)
- `docs/SPARK_BATCH_LEDGER_AR.md` (تحديث حالة الدفعة)

## الملفات التي كانت معدّلة مسبقًا ولم تُمسّ في هذه الدفعة
- `package.json`
- `dashboards/admin/FinancialManager.tsx`
- `dashboards/admin/PlatformIntegrationsManager.tsx`
- `dashboards/admin/SchoolPortalManager.tsx`
- `server/src/routes/auth.routes.ts`
- `server/src/routes/content.routes.ts`
- `server/src/routes/notification.routes.ts`
- `server/src/routes/payment.routes.ts`
- `server/src/services/notificationService.ts`
- `services/api.ts`
- `docs/project-handover/10_BACKLOG_FOR_NEXT_AGENT.md`
- `docs/project-handover/17_STRICT_BATCH_RULE_AR.md`
- `docs/project-handover/README.md`
- `docs/NEXT_SESSION_HANDOVER_AR.md`
- `docs/BATCH_GOOGLE_CALLBACK_COMPAT_ALIAS_2026-05-14_AR.md`
- `docs/BATCH_INTEGRATIONS_RUNTIME_AUDIT_2026-05-14_AR.md`
- `docs/BATCH_INTEGRATIONS_RUNTIME_GUARD_2026-05-14_AR.md`
- `docs/BATCH_INTEGRATIONS_TEST_DELIVERY_2026-05-14_AR.md`
- `docs/BATCH_INTEGRATIONS_SECRET_HARDENING_2026-05-14_AR.md`
- `docs/BATCH_INTEGRATIONS_PRODUCTION_CHECKLIST_2026-05-14_AR.md`
- `docs/BATCH_INTEGRATIONS_HISTORY_RESTORE_2026-05-14_AR.md`
- `docs/BATCH_PAYMENT_COUNTRY_PRESETS_2026-05-14_AR.md`
- `docs/BATCH_PAYMENT_ADMIN_UI_PRESETS_SUMMARY_2026-05-14_AR.md`
- `docs/BATCH_PAYMENT_REQUESTS_SERVER_PAGINATION_2026-05-14_AR.md`
- `docs/BATCH_PAYMENT_REQUEST_FILTERS_COUNTRY_METHOD_2026-05-14_AR.md`
- `docs/BATCH_PAYMENT_REQUESTS_GLOBAL_SUMMARY_RESET_FILTERS_2026-05-14_AR.md`
- `docs/BATCH_SUPERVISOR_REPORTS_FINAL_2026-05-14_AR.md`
- `docs/BATCH_ROLE_ACCEPTANCE_VERCEL_2026-05-14_AR.md`
- `scripts/smoke-data-visibility-regression-contract.mjs`
- `scripts/smoke-integrations-runtime-contract.mjs`
- `server/src/models/PlatformIntegrationHistory.ts`
- `BATCH_00_CURRENT_STATE_VERIFICATION_2026-05-14_AR.md`
- `DATA_VISIBILITY_REGRESSION_TESTS_2026-05-14_AR.md`

## الفحوص
- `npm run typecheck` → نجح
- `npm run build` → نجح
- `npm --prefix server run build` → نجح
- `npm run smoke:payment-tampering` → نجح (7/7 checks)
- `npm run smoke:api-phase4` → نجح
- `npm run smoke:payment-providers` → فشل (1/7 checks)

### نتيجة `smoke:payment-providers` الفاشلة
- الرسالة الناقصة المتوقعة غير موجودة في الشيفرة/الرسالة الحالية:
  - "طريقة الدفع غير متاحة لهذه الدولة حاليًا"
- هذا الفشل مرتبط باختبار رسائل/صياغة لا يعوق منطق حماية tampering نفسه.

## فحص الإنتاج
- تمت فحوصات البناء والـ smoke على البيئة المحلية.
- فحص `smoke:payment-providers` لم يُغلق بنجاح هنا بسبب فرق في النص العربي/نموذج الرسالة الحالية.
- الحالة الإنتاجية للدفعة: `Programmatically closed, check pending`.

## المخاطر المتبقية
- يلزم تعديل/تحديث `scripts/smoke-payment-provider-readiness-contract.mjs` أو تقاطعه على نص الرسالة الحالية حتى يُغلق فحص `smoke:payment-providers` بالكامل.
- لا يوجد تغيير بنيوي يرفع أمان المسارات المالية بشكل إضافي خارج نطاق الدفعة.

## ملاحظات مهمّة للمالك/الحساب القادم
- الدفعة نفذت الحماية الأساسية ضد التلاعب في الحسابات عبر سكربت تفتيش صارم على Backend.
- أي تعديل لاحق على مسارات `/requests` يجب أن يظل يعتمد على `buildTrustedPaymentTarget` ولا يأخذ `amount/itemName/includedCourseIds` من الواجهة.
- الدفعة لم تُغلق نهائيًا بسبب فشل smoke واحد لا يتعلق مباشرة بالـtampering الأساسي.

## الدفعة التالية المقترحة
BATCH 03 — Platform Integration Secrets Security
