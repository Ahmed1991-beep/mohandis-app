# ملاحظات للتطوير
- التطبيق كله في `index.html` (HTML + CSS + JS بدون مكتبات)، ويُنشر عبر GitHub Pages من فرع main.
- واجهة عربية RTL. البيانات في IndexedDB باسم `mohandis-mara` (مخزنا items وphotos)؛ لا تغيّر أسماء الحقول دون ترحيل للبيانات القديمة.
- التقارير تُبنى ككتل (blocks) تُعرض HTML للطباعة وتُحوّل إلى DOCX بمولّد داخلي (دالة exportWord).
- اختبر أي تعديل بـ Playwright (google-chrome) قبل الدفع.
- أنواع العناصر في items: settings, report, visit, project, corr (مراسلة), initiative, monthly. سجل المساجد يُشتق تلقائياً من حقل mosque.
- المراسلات تُستورد بلصق نص صفحة الوارد من نظام المراسلات (parseCorrText): مرسل، رقم من 9 خانات، موضوع، مقتطف، تاريخ. لا يوجد ربط مباشر بالنظام (نظام داخلي بلا واجهة برمجية).
- قائمة مساجد المحافظة تُستورد من ملف Excel الوزارة داخل المتصفح (readXlsx) وتُخزن محلياً كعناصر type=mosquedb (id = 'mq:'+رقم الحصر). لا ترفع ملف القائمة إلى المستودع: فيه أسماء وهواتف وأرقام حسابات.
- المزامنة: مستودع GitHub خاص (الافتراضي Ahmed1991-beep/mohandis-data) عبر GitHub REST من المتصفح. data/items.json (العناصر + tomb للمحذوفات، الأحدث updated يفوز) وphotos/<id>.jpg. المفتاح في localStorage فقط (mohandis-sync-token) ولا يُحفظ في items أو النسخ الاحتياطية.
- ملف الموقع والجودة: عناصر type=sitedoc مرتبطة بمشروع (projectId, kind, no, status, f). المخططات في DOCS (حقول text/num/date/time/sel/area/rows/check/tpl/photo؛ حقول الصور تنتهي بـ Photo)، والتقارير المولّدة في GENS/genBlocks، والتقييم في sdEval. بنود BOQ في project.boq.
