# ملاحظات للتطوير
- التطبيق كله في `index.html` (HTML + CSS + JS بدون مكتبات)، ويُنشر عبر GitHub Pages من فرع main.
- واجهة عربية RTL. البيانات في IndexedDB باسم `mohandis-mara` (مخزنا items وphotos)؛ لا تغيّر أسماء الحقول دون ترحيل للبيانات القديمة.
- التقارير تُبنى ككتل (blocks) تُعرض HTML للطباعة وتُحوّل إلى DOCX بمولّد داخلي (دالة exportWord).
- اختبر أي تعديل بـ Playwright (google-chrome) قبل الدفع.
- أنواع العناصر في items: settings, report, visit, project, corr (مراسلة), initiative, monthly. سجل المساجد يُشتق تلقائياً من حقل mosque.
- المراسلات تُستورد بلصق نص صفحة الوارد من نظام المراسلات (parseCorrText): مرسل، رقم من 9 خانات، موضوع، مقتطف، تاريخ. لا يوجد ربط مباشر بالنظام (نظام داخلي بلا واجهة برمجية).
