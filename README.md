# حكايتنا — Hikayatna

مشروع أندرويد كامل لألبوم «حكايتنا». التطبيق بيعرض ملف الألبوم
`app/src/main/assets/index.html` جوه WebView بملء الشاشة، وده نفس الألبوم
اللي اتبنى منه ملف `Hikayatna.apk` الموجود في جذر المستودع.

## البنية

```text
Hikayatna/
├── settings.gradle
├── build.gradle
├── gradle.properties
├── gradlew
├── gradlew.bat
├── gradle/wrapper/
│   ├── gradle-wrapper.jar
│   └── gradle-wrapper.properties
├── Hikayatna.apk                 # نسخة جاهزة للتثبيت
└── app/
    ├── build.gradle
    ├── proguard-rules.pro
    └── src/main/
        ├── AndroidManifest.xml
        ├── assets/index.html     # الألبوم نفسه، عدّله من هنا
        ├── java/com/younis/hikayatna/MainActivity.java
        └── res/                  # أيقونة القطة والقلوب وموارد التطبيق
```

## البناء

المتطلبات: Android Studio حديث، أو JDK 17 مع Android SDK 35.

من Android Studio: افتح مجلد المشروع، واستنى Gradle Sync يخلص، وبعدين
شغّل التطبيق أو اختر **Build → Build App Bundle(s) / APK(s) → Build APK(s)**.

من سطر الأوامر:

```bash
./gradlew assembleDebug
```

الـAPK الناتج هيكون في:

```text
app/build/outputs/apk/debug/app-debug.apk
```

على ويندوز استخدم `gradlew.bat assembleDebug` بدل `./gradlew`.

## التعديل

- تعديل الألبوم نفسه: `app/src/main/assets/index.html`
- تعديل سلوك التطبيق أو الـWebView:
  `app/src/main/java/com/younis/hikayatna/MainActivity.java`
- تغيير الأيقونة: ملفات `ic_launcher*` جوه `app/src/main/res/mipmap-*`
- تغيير اسم الحزمة أو رقم الإصدار: `app/build.gradle`

## ملاحظات

- أقل إصدار أندرويد مدعوم: Android 8.0 ‏(API 26).
- الصلاحية الوحيدة هي `INTERNET`، ودي عشان خط Google اللي الألبوم
  بيستخدمه في شاشة القفل السحري.
- مفيش أي كود مراقبة أو صلاحيات مخفية في المشروع.
- نسخة Debug بتتوقّع بمفتاح Debug المحلي بتاع جهاز البناء. لو هتنشر
  تحديثات فوق نسخة مثبّتة أصلاً، لازم توقّع بنفس المفتاح، وإلا أندرويد
  هيرفض التحديث وهيطلب إلغاء تثبيت النسخة القديمة الأول. ملفات مفاتيح
  التوقيع مش مرفوعة على GitHub لأسباب أمنية.
