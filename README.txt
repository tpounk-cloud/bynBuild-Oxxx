خطوات إنشاء APK (على كمبيوتر فيه Node.js و Android Studio):

1) افتح الطرفية داخل هذا المجلد ونفّذ:
   npm install
   npx cap add android
   npx cap sync android

2) افتح المشروع في Android Studio:
   npx cap open android
   ثم: Build > Build Bundle(s) / APK(s) > Build APK(s)

3) ستجد الملف في:
   android/app/build/outputs/apk/debug/app-debug.apk

التطبيق يفتح الموقع مباشرة، وأي تحديث على الموقع يظهر تلقائيًا دون إعادة بناء APK.

بدون كمبيوتر: استخدم pwabuilder.com أو webintoapp.com وأدخل الرابط:
https://oxxo-expeditions.netlify.app/
