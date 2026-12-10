# Yovia Chat — نسخة الويندوز

نفس التطبيق ونفس السيرفر ونفس يوفيا AI، بس بيشتغل كبرنامج ويندوز.

## اللي محتاجه على جهازك (مرة واحدة)

1. **Flutter SDK**: نزّله من https://docs.flutter.dev/get-started/install/windows واتأكد إن `flutter` بيشتغل من الـ PowerShell (`flutter --version`).
2. **Visual Studio 2022 Community** (مجاني): وقت التسطيب اختار شغلة **"Desktop development with C++"**. دي الحاجة الوحيدة اللي Flutter محتاجها عشان يبني لويندوز.
3. اتأكد إن الاتنين شغالين:
   ```
   flutter doctor
   ```
   لازم تلاقي علامة صح جنب **Visual Studio** و**Windows**.
4. لو Windows مش ظاهر:
   ```
   flutter config --enable-windows-desktop
   ```

## تشغيل المشروع

```
git clone https://github.com/shenuodayoussef2-boop/Yovia-Chat-Windows.git
cd Yovia-Chat-Windows
flutter pub get
flutter run -d windows
```

## تعمل نسخة توزعها

```
flutter build windows --release
```

الملفات هتطلع في `build\windows\x64\runner\Release\` — انسخ الفولدر ده كله (فيه الـ exe وملفات الـ dll) ووزّعه.

## ملاحظات صريحة

- **البناء لازم يكون على ويندوز**. مفيش طريقة تبني نسخة ويندوز من لينكس أو ماك، عشان كده المشروع هنا جاهز ومتأكد منه بالكود، لكن أول بناء حقيقي هيحصل على جهازك.
- **الإشعارات**: تذكيرات الرسايل وإشعارات الرسايل شغالة على الأندرويد. على ويندوز لسه مش متوصلة (مكتبة الإشعارات مش بتدعمها)، فالتذكير بيظهر جوه التطبيق بس.
- **التخزين** على ويندوز بيستخدم نفس قاعدة البيانات المحلية بس بمكتبة مختلفة (sqflite_common_ffi) وبتتحفظ في فولدر بيانات التطبيق.
- **نفس بوابة الخصوصية**: أي حاجة فيها يوفيا مش بتبعت للسيرفر غير لما توافق، ونص الرسايل بس، من غير أسماء ولا أرقام. نفس نقطة النهاية `https://yovia-ai-one-cyan.vercel.app/api/agent` ومفيش أي مفتاح جوه البرنامج.
- الصور: اختيار صورة من الجهاز شغال، الكاميرا لأ.
