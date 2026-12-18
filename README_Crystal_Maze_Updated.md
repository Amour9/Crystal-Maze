# Crystal Maze

لعبة متاهة ثلاثية الأبعاد بكاميرا third-person. اللاعب بيدخل متاهة عشوائية، ولازم يجمع **10 كريستالات** عشان البوابة الحمراء تختفي، وبعدين يعدي فتحة المخرج في الحيطة الخارجية. الوقت بيتسجل، وأحسن وقت بيتحفظ محلياً.

- **المحرك:** Unity 6000.3.9f1 (Built-in Render Pipeline)
- **اللغة:** C#
- **الـInput:** Unity Input System
- **الـUI:** uGUI

## الفريق

| الاسم | الرقم الجامعي | الدور |
|---|---|---|
| Omar Osama Moghazi | 320240119 | أنظمة اللاعب، كاميرا Third-Person، منطق اللعبة والمؤقت |
| Omar Emad Farouk | 320240001 | توليد المتاهة، بناء الحيطان والأرضية، البوابة والمخرج |
| Amgad Diaa | 320230177 | تصميم الكريستالات وتوهجها، منطق التجميع، HUD والرسائل |

## المتطلبات

- Unity Hub
- Unity Editor **6000.3.9f1**

## طريقة التشغيل

1. انسخ الريبو: `git clone https://github.com/Ahmedtamer226/CRYSTAL-MAZE.git`
2. افتح Unity Hub، واضغط **Add project from disk**، واختار فولدر `crystal-maze`.
3. اقبل تفعيل الـInput System الجديد لو Unity سألك.
4. من **File > Open Scene** افتح `Assets/Scenes/SampleScene.unity`.
5. اضغط **Play** ▶.

المتاهة بتتبني تلقائياً وقت التشغيل من `CrystalMazeBootstrap.cs`، فمش محتاج تضيف أي Prefab.

## التحكم

| الإدخال | الوظيفة |
|---|---|
| WASD أو الأسهم | الحركة في الأربع اتجاهات (بالنسبة للكاميرا) |
| Space أو زرار A في الـGamepad | القفز |
| Left Stick | الحركة بالـGamepad |
| زرار الماوس اليمين مع تحريك الماوس | تدوير الكاميرا حوالين الروبوت |
| R | إعادة بناء المتاهة من الأول |

## الهدف

1. اجمع الكريستالات العشرة.
2. البوابة الحمراء هتختفي بعد آخر كريستال.
3. امشي في فتحة المخرج الخضرا اللي في الحيطة الخارجية.

## البناء (Build)

1. من **File > Build Profiles** (أو **Build Settings**) اختار المنصة.
2. اضغط **Add Open Scenes** عشان تضيف `SampleScene`. لازم تعمل ده، لأن قائمة السينات فاضية في المشروع.
3. اضغط **Build**.

## هيكل المشروع

```text
Assets/
  CrystalMaze/Scripts/
    CrystalMazeBootstrap.cs   بناء اللعبة كلها وقت التشغيل
    MazeLayout.cs             توليد المتاهة (DFS) وحساب المسافات (BFS)
    MazeBuilder.cs            بناء الأرضية والحيطان والبوابة والمخرج
    ThirdPersonController.cs  حركة الروبوت
    ThirdPersonCamera.cs      الكاميرا
    Crystal.cs                الكريستال وتوهجه
    ExitZone.cs               تسجيل الوصول للمخرج
    GameController.cs         العداد والوقت وأحسن وقت
    HUD.cs                    النصوص على الشاشة
  Scenes/SampleScene.unity
ProjectSettings/              إعدادات Unity (الإصدار 6000.3.9f1)
Packages/manifest.json        الباكجات
```

## معلومات إضافية

- الشخصية والكريستالات مبنية من أشكال primitives، مش موديلات مستوردة.
- المواد بتستخدم Standard shader، مفيش URP.
- أحسن وقت بيتحفظ في `PlayerPrefs` بالمفتاح `CrystalMaze_BestTime`.
