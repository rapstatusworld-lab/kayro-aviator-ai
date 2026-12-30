KAYRO AVIATOR AI - APK BUILD PROJECT
====================================

මෙය Android APK එකක් සෑදීමට සූදානම් කළ project එකකි. APK එක GitHub Actions හරහා නොමිලේ build කරගැනීමට workflow එක ඇතුළත් කර ඇත.

වැදගත්:
- මෙම version එකේ 888starz app එකෙන් automatic data reading හෝ live connection නැත.
- Multiplier අගයන් ඔබම ඇතුළත් කළ යුතුය.
- මෙහි trend summary එක පැරණි ඇතුළත් කළ දත්ත පමණක් විස්තර කරයි. ඊළඟ crash multiplier එක විශ්වාසදායකව අනාවැකි කීමට හෝ guaranteed betting signals ලබාදීමට මෙයට නොහැක.

GitHub හරහා APK build කිරීම:
1. https://github.com/new වෙත ගොස් repository එකක් සාදන්න. නම: kayro-aviator-ai
2. Repository එක Public හෝ Private ලෙස සාදා Create repository ඔබන්න.
3. Project එකේ සියලුම files සහ folders ඒ ආකාරයටම repository එකට upload කරන්න. විශේෂයෙන් .github/workflows/build-apk.yml ගොනුව තිබිය යුතුයි.
4. Upload කර commit කළ පසු repository එකේ Actions tab එකට යන්න.
5. Build KAYRO AVIATOR AI APK workflow එක තෝරා Run workflow ඔබන්න (push එකකින්ද build එක ස්වයංක්‍රීයව ආරම්භ වේ).
6. Build එක සාර්ථක වූ විට workflow run එකේ Artifacts යටතේ KAYRO-AVIATOR-AI-debug-APK download කරන්න.
7. ZIP එක extract කර app-debug.apk එක Android phone එකට install කරන්න. Android එකෙන් unknown app install permission ඉල්ලුවොත් GitHub/Browser හෝ File Manager සඳහා අවසර දෙන්න.

Build settings:
- Android Gradle Plugin: 8.7.3
- Gradle: 8.9
- Java: 17
- Compile/Target SDK: 35
- Minimum SDK: 23
