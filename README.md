# NOOR | نور — Flutter (R7, 1.4.0+6)

تطبيق تعليمي إسلامي للأطفال. هذا المستودع هو المصدر الوحيد للتطبيق.

## البناء الفعلي (GitHub Actions: `.github/workflows/android.yml`)
1. العثور على المشروع: `pubspec.yaml` في الجذر، أو أحدث ملف ZIP في الجذر (الأعلى رقم `_R<n>`).
2. `tool/static_checks.py` + `validate_noor_content.py` (JSON، الأصول، الاستيرادات، المنهج، القرآن، غياب مفاتيح التوقيع).
3. `flutter pub get` ثم `dart format lib test` ثم `flutter analyze` ثم `flutter test`.
4. التوقيع: من أسرار GitHub (`KEYSTORE_BASE64`, `KEYSTORE_PASSWORD`, `KEY_ALIAS`, `KEY_PASSWORD`). على `main` والوسوم يفشل البناء إن غابت. في الفروع وطلبات الدمج بدونها يُبنى APK اختبار بمفتاح مؤقت باسم `NOOR-APK-CI-TestKey-NOT-FOR-RELEASE`.
5. `flutter build apk --release` ثم التحقق من التوقيع والإصدار بـ `apksigner` و`aapt2`.
6. الناتج: APK موقّع + ZIP المصدر المنسّق. لا يُنتج AAB.

## المحتوى
- `assets/content/legacy/`: الدروس والألعاب والقرآن (114 سورة / 6236 آية) والمنهج الأسبوعي والوسائط.
- العمر معلومة للتخصيص فقط ولا يُخفي أي محتوى.
- المحتوى التحريري غير المراجع يظهر بتنبيه «قيد المراجعة» ولا يُعتمد دينيًا قبل مراجعة مختصة.

## محليًا
`flutter pub get && flutter analyze && flutter test && python3 tool/static_checks.py .`
للبناء الموقّع محليًا أنشئ `android/key.properties` خارج Git (مُتجاهَل).

## ملفات قديمة في المستودع (لا تُطبَّق)
`noor_upgrade/` و`.github/noor-overlay*` و`noor-enhancements.patch*` أقدم من هذا المصدر؛ تطبيقها يُرجع التطبيق لنسخة سابقة.

## الهوية البصرية
أعد توليد الأيقونات والشعار بـ `python3 tool/gen_brand.py` (يتطلب Pillow). الألوان: نيلي `#1B2A5E`، تركواز `#12B5A6`، ذهبي `#FFC94D`.

## الإصدار الحالي: R8 (1.5.0+7)
واجهة «جزيرة النور»: خريطة عالم، قصة بفصول، حركات وألعاب. التفاصيل في `docs/R8_CHANGES.md`.

## الإصدار الحالي: R9 (1.6.0+8)
وضع ليلي يتبع النظام، مشهد خرائط بزخارف وسحب/نجوم، أصوات جديدة، وقائمة بخمس وجهات. التفاصيل في `docs/R9_CHANGES.md`. لإعادة توليد الأصوات: `python3 tool/gen_sounds.py`.
