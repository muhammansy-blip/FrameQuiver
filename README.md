# FrameQuiver

**English** | [العربية](#العربية)

## English

**A lightweight game recorder for Windows.** Record your gameplay, and never miss a great moment: Instant Replay keeps the last few minutes in the background, and one shortcut saves them as a video. It is built to stay out of the game's way, with hardware encoding on your graphics card.

### Download

Get the latest `FrameQuiver-x.y.z-x64.zip` from the **[Releases page](../../releases/latest)**, unzip it anywhere, and run `FrameQuiver.exe`. No installer needed.

### What it does

- **Continuous recording**: start and stop with a shortcut, saved as MP4.
- **Instant Replay**: keep the last 1–120 minutes (default 2) and save them whenever you want.
- **Capture an app window or a full screen** (Windows Graphics Capture or DXGI), with an option to hide the yellow capture border.
- **Audio**: game-only audio, whole-device audio, or off. AAC at 96 or 128 kbps.
- **Video**: 720p or 1080p at 30 or 60 FPS. Quality presets (Compact, Balanced, High detail, Very high detail) or a manual bitrate.
- **Hardware encoding**: tries AV1, then H.265, then H.264 on your graphics card, and falls back to software H.264 if needed.
- **Low impact on gameplay**: a "Prioritize gameplay" mode reduces the recorder's load.
- **Custom global shortcuts** and a tray icon, so it keeps working while hidden.
- **Updates itself**: offers new versions when you start it.

### Quick start

1. Unzip and run `FrameQuiver.exe`. Your settings are kept between versions.
2. Choose **App window** or **Full screen**, then resolution, FPS and encoder.
3. Shortcuts: **Alt+F9** start/stop recording, **Alt+Shift+F10** turn Instant Replay on/off, **Alt+F10** save the last minutes. You can change them in the app.
4. The **X** button hides the app next to the clock and Replay keeps working. To quit completely, right-click the tray icon and choose **Exit FrameQuiver**.
5. Recordings are saved in `Videos\FrameQuiver`.

### Requirements

- Windows 10 22H2 or Windows 11, 64-bit.
- A graphics card with hardware video encoding is recommended. Tested on NVIDIA (RTX 3060). AMD and Intel use the encoders their drivers provide but have not been tested yet. Without hardware encoding it uses the CPU, so start with 720p/30.

### Updates

FrameQuiver checks this page when it starts and offers to update itself when a newer release is published. To check manually, right-click the title bar and choose **Check for updates**.

### Copyright and license

Copyright © 2026 Muhammad Mansy. All rights reserved. FrameQuiver is proprietary, binary-only software: free to download and use, but you may not decompile, reverse engineer, modify, redistribute, or resell it. See [LICENSE.md](LICENSE.md).

---

## العربية

**مسجّل ألعاب خفيف لويندوز.** سجّل لعبتك ومتفوّتش أي لحظة حلوة: خاصية Instant Replay بتحتفظ بآخر دقايق في الخلفية، وبضغطة اختصار واحدة تتحفظ فيديو. البرنامج مصمم إنه ما يتقلش على اللعبة، وبيرمّز الفيديو بكارت الشاشة.

### التحميل

نزّل آخر ملف `FrameQuiver-x.y.z-x64.zip` من **[صفحة Releases](../../releases/latest)**، فُكّه في أي مكان وشغّل `FrameQuiver.exe`. مفيش تثبيت.

### بيعمل إيه

- **تسجيل مستمر**: بداية ووقف بالاختصار، والفيديو بيتحفظ MP4.
- **Instant Replay**: بيحتفظ بآخر 1 لـ120 دقيقة (الافتراضي دقيقتين) وتحفظها وقت ما تحب.
- **تصوير نافذة برنامج أو الشاشة كلها** (WGC أو DXGI)، مع خيار تشيل الإطار الأصفر.
- **الصوت**: صوت اللعبة بس، أو صوت الجهاز كله، أو من غير صوت. AAC بمعدل 96 أو 128 kbps.
- **الفيديو**: 720p أو 1080p بـ30 أو 60 فريم. إعدادات جودة جاهزة (Compact وBalanced وHigh detail وVery high detail) أو معدل بت بتحدده بإيدك.
- **ترميز بالكارت**: بيجرّب AV1 ثم H.265 ثم H.264 على كارت الشاشة، ولو مش متاح بيرجع لـ H.264 بالمعالج.
- **تأثير خفيف على اللعبة**: وضع "Prioritize gameplay" بيقلل حمل المسجّل.
- **اختصارات عامة تقدر تغيّرها** وأيقونة جنب الساعة، فالبرنامج يفضل شغّال وهو مخفي.
- **بيحدّث نفسه**: بيعرض عليك الإصدارات الجديدة لما تفتحه.

### البداية السريعة

1. فُكّ الـ ZIP وشغّل `FrameQuiver.exe`. إعداداتك بتفضل محفوظة بين الإصدارات.
2. اختار **App window** أو **Full screen**، وبعدين الدقة والفريمات والمرمّز.
3. الاختصارات: **Alt+F9** بداية/وقف التسجيل، **Alt+Shift+F10** تشغيل/إيقاف Instant Replay، **Alt+F10** حفظ آخر دقايق. تقدر تغيّرهم من البرنامج.
4. زر **X** بيخفي البرنامج جنب الساعة والـ Replay بيفضل شغّال. عشان تقفله خالص: كليك يمين على الأيقونة واختار **Exit FrameQuiver**.
5. التسجيلات بتتحفظ في `Videos\FrameQuiver`.

### المتطلبات

- ويندوز 10 22H2 أو ويندوز 11، 64 بت.
- يُفضَّل كارت شاشة بيدعم الترميز بالعتاد. متجرّب على NVIDIA (RTX 3060). كروت AMD وIntel بتستخدم المرمّزات اللي تعريفها بيوفرها بس لسه ماتجرّبتش. من غير ترميز بالكارت البرنامج بيشتغل على المعالج، فابدأ بـ720p/30.

### التحديثات

البرنامج بيشيّك على الصفحة دي لما يفتح، ويعرض عليك التحديث لما ينزل إصدار أحدث. ولو عايز تشيّك بإيدك: كليك يمين على شريط العنوان واختار **Check for updates**.

### حقوق النشر والترخيص

جميع الحقوق محفوظة © 2026 Muhammad Mansy. برنامج FrameQuiver مملوك ويُوزَّع بصيغته التنفيذية فقط: مجاني للتحميل والاستخدام، لكن لا يجوز فك تجميعه أو عمل هندسة عكسية له أو تعديله أو إعادة توزيعه أو بيعه. التفاصيل في [LICENSE.md](LICENSE.md).

---

© 2026 Muhammad Mansy. All rights reserved. Binary distribution only.
