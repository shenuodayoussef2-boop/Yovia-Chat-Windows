# سير البناء (GitHub Actions)

الملف `windows-workflow.yml` هو اللي بيبني نسخة الويندوز على سيرفرات GitHub ويرفعها كـ Release.

**مكانه الصح:** `.github/workflows/windows.yml`

التوكن الحالي مش معاه صلاحية `workflow`، فمش قادر يرفعه في مكانه. الطريقة الأسهل:

1. افتح: https://github.com/shenuodayoussef2-boop/Yovia-Chat-Windows/new/main?filename=.github/workflows/windows.yml
2. انسخ كل محتوى `ci/windows-workflow.yml` والصقه.
3. اضغط Commit changes.

أول ما الملف ينزل على `main`، البناء بيشتغل لوحده، وبعد ما يخلص هتلاقي zip جاهز في صفحة Releases باسم «يوفيا شات للويندوز».

أو: ضيف صلاحية `workflow` للتوكن، وأنا أرفعه وأشغّله.
