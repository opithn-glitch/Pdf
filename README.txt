CYBERACADEMY - تعليمات التشغيل
================================
1) ارفع كل محتويات هذا المجلد إلى مستودع GitHub (الفرع main).
2) فعّل GitHub Pages: Settings > Pages > Deploy from branch > main / root.
3) لإضافة محاضرة: ضع ملف PDF داخل lectures/<المادة>/ ثم أضف سطرها في lectures.json:
   { "name": "محاضرة 2", "path": "lectures/drawing/محاضرة2.pdf" }
4) لإضافة مادة: أضف كائناً جديداً داخل subjects (id, name, files).
5) ملاحظة: ضع ملف محاضرة الرسم الحقيقي في lectures/drawing/محاضرة1.pdf، أو احذف مادة الرسم من lectures.json إذا لم يكن موجوداً.
6) للتجربة محلياً لا تفتح index.html بالنقر المزدوج (fetch يتطلب خادماً)، استخدم: python -m http.server
