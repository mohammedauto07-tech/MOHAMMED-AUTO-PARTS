# محمد قطع غيار – MOHAMMED AUTO PARTS

مشروع متجر وإدارة تشغيلية لقطع غيار السيارات، مهيأ للعمل على GitHub Pages/Firebase Hosting مع Firebase.

## ما تتضمنه الحزمة
- واجهة عربية متجاوبة قابلة للتحويل للإنجليزية.
- أقسام أولية للمتجر، المنتجات، المخزون، الطلبات، العملاء، الموظفين، الشحن، المالية، المرتجعات والإعدادات.
- Firebase Web SDK config placeholder.
- Firestore وStorage rules كبداية مقيدة.
- Cloud Functions: تهيئة المالك، إضافة منتج، حجز مخزون ذري، إلغاء طلب وتحرير الحجز، حركة مخزون، حدث إنشاء الطلب.
- إعداد Firebase Hosting.

## ما لم يصبح تكاملاً إنتاجياً بعد
لا يوجد مزود دفع أو شحن محدد، ولا webhook دفع/شحن موثّق، ولا SMS أو بريد أو FCM فعّال، ولا تكامل ZATCA. هذه تحتاج حسابات المزود ومفاتيح سرية واختبارات واعتماداً. صفحة المتجر الحالية ليست checkout إنتاجياً. لا تفتح قواعد البيانات قبل إكمال مصفوفة الصلاحيات واختبارها.

## المتطلبات
- Node.js 20
- Firebase CLI
- مشروع Firebase خاص بهذا المتجر
- تفعيل Authentication وFirestore وStorage وApp Check
- إعداد Firebase Web App

## إعداد الربط
1. انسخ إعدادات Web App العامة من Firebase Console إلى `public/firebase.js`.
2. لا تضع service account أو مفاتيح API سرية لمزود دفع/شحن في ملفات الواجهة أو GitHub.
3. فعّل مزود تسجيل الدخول الذي تقرره للمتجر.
4. عيّن App Check لموقع الويب.
5. جهّز سر التهيئة `OWNER_BOOTSTRAP_SECRET` عبر Firebase Secret Manager، ولا ترسله في المحادثات أو تضعه في Git.
6. راجع آلية تهيئة المالك مع مطور موثوق قبل نشر الدالة؛ bootstrapOwner تحتاج حماية تشغيلية إضافية/إزالة بعد أول استخدام.

## التثبيت والنشر (بعد المراجعة)
```bash
npm --prefix functions install
firebase login
firebase use YOUR_FIREBASE_PROJECT_ID
firebase deploy --only firestore:rules,storage,functions,hosting
```

لا تنفذ النشر على مشروع إنتاجي قبل اختبار Emulator Suite ومراجعة القواعد. GitHub Pages يمكنه استضافة `public` كواجهة ثابتة، لكنه لا يشغّل Cloud Functions؛ وظائف الخلفية تعمل على Firebase.

## تصميم المخزون
`availableQty = physicalQty - reservedQty`.
الحجز يتم في `reserveStock` داخل معاملة Firestore، ويجب أن تمر كل عمليات checkout عبر هذه الدالة. لا تسمح للعميل بتعديل `reservedQty` مباشرة.

## مجموعات Firestore المقترحة
users, products, categories, vehicles, compatibility, inventory, stockMovements, orders, orderItems, payments, shipments, employees, roles, activityLogs, returns, invoices, coupons, settings.

## تنبيه
هذه حزمة تنفيذ تأسيسية موسعة وليست شهادة اكتمال أو امتثال. يلزم إكمال التحقق من الهوية والصلاحيات، مزودي الدفع والشحن، الفواتير الإلكترونية، سياسات PDPL، الاختبارات والنسخ الاحتياطي قبل البيع الفعلي.
