# GEM EMPIRE: RISE OF WORLDS

نسخة MVP قابلة للعب على الهاتف والكمبيوتر، وتدعم النشر كـ PWA وبناء APK تجريبي عبر GitHub Actions.

## محتويات المشروع
- `index.html`, `style.css`, `game.js`: اللعبة وواجهتها.
- `manifest.webmanifest`, `sw.js`, `assets/icon.svg`: تثبيت PWA والعمل دون اتصال بعد أول تحميل ناجح.
- `.github/workflows/deploy.yml`: نشر نسخة الويب على GitHub Pages.
- `.github/workflows/build-android-apk.yml`: إنشاء APK تجريبي باستخدام Capacitor.
- `capacitor.config.json`: إعداد تطبيق Android.

## رفع المشروع
1. ارفع **كل محتويات هذا المجلد** إلى جذر المستودع على الفرع `main`.
2. اجعل المستودع Public إذا كنت على GitHub Free وتريد استخدام Pages.
3. من Settings → Pages اختر Source = GitHub Actions.
4. سيعمل نشر الويب تلقائياً عند كل Push إلى `main`.

## بناء APK
1. افتح تبويب Actions.
2. اختر `GEM EMPIRE Android APK`.
3. اضغط Run workflow واختر `main`.
4. بعد نجاح التشغيل افتح صفحة التشغيل وانزل إلى Artifacts.
5. حمّل `GEM-EMPIRE-Android-APK.zip`، فك ضغطه وثبّت `app-debug.apk`.

## ملاحظات
- APK الناتج Debug APK للتجربة والتثبيت اليدوي، وليس إصدار متجر Google Play موقّعاً.
- هذه نسخة لعبة MVP بواجهة جزيرة إيزومترية 2.5D ولوحة دمج؛ ليست لعبة 3D كاملة.
- تقدم اللاعب محفوظ محلياً على الجهاز والمتصفح.
- ملف APK لا يمكن اعتباره جاهزاً إلا بعد نجاح تشغيل GitHub Actions.
