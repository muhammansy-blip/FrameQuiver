<div align="center">

<img src="docs/screenshot-main.png" alt="FrameQuiver" width="140">

# FrameQuiver

**A lightweight game recorder for Windows, with Instant Replay and hardware encoding.**

[![Release](https://img.shields.io/github/v/release/muhammansy-blip/FrameQuiver?label=release&color=orange)](https://github.com/muhammansy-blip/FrameQuiver/releases/latest)
[![Downloads](https://img.shields.io/github/downloads/muhammansy-blip/FrameQuiver/total?label=downloads&color=blue)](https://github.com/muhammansy-blip/FrameQuiver/releases)
[![Platform](https://img.shields.io/badge/platform-Windows%2010%20%7C%2011-informational)](#requirements)
[![License](https://img.shields.io/badge/license-proprietary-red)](LICENSE.md)

[Downloads](#download) • [Highlights](#highlights) • [Showcase](#showcase) • [Quick Start](#quick-start) • [Requirements](#requirements) • [FAQ](#faq)

**English** | [العربية](#العربية)

</div>

---

## English

## Download

Get the latest `FrameQuiver-x.y.z-x64.zip` from the **[Releases page](../../releases/latest)**, unzip it anywhere, and run `FrameQuiver.exe`. No installer, no admin rights.

- Windows may show a SmartScreen warning the first time since the build isn't code-signed: **More info → Run anyway**.
- Check your download against the SHA-256 printed on the release page:
  `(Get-FileHash .\FrameQuiver-x.y.z-x64.zip).Hash`

## Highlights

- 🪶 **Light**: idles around 25 MB of RAM; records without a background render pipeline running all the time.
- 🎬 **Instant Replay**: keeps the last 1–120 minutes in a rolling buffer, saved with one shortcut.
- 🎮 **Low impact on gameplay**: a "Prioritize gameplay" mode and GPU-side scaling keep the recorder out of the game's way.
- 🚀 **Hardware encoding**: AV1, then H.265, then H.264 on your graphics card, with automatic fallback to software H.264.
- 🖥️ **Window or full screen**: Windows Graphics Capture or DXGI, with an option to hide the yellow capture border.
- 🔊 **Audio**: game-only or whole-device audio, AAC at 96 or 128 kbps.
- ⌨️ **Global shortcuts** you can customize, plus a tray icon so it keeps working while hidden.
- 🔄 **Updates itself**: checks GitHub on launch and offers new releases.

## Showcase

<p align="center">
  <img src="docs/screenshot-main.png" alt="FrameQuiver main window" width="600">
</p>

<p align="center"><em>Main window: capture source, video/audio settings, and Instant Replay controls.</em></p>

<p align="center">
  <img src="docs/screenshot-about.png" alt="FrameQuiver About dialog" width="320">
</p>

<p align="center"><em>About dialog, with version info and a direct line to the developer.</em></p>

## Quick Start

1. Unzip and run `FrameQuiver.exe`. Your settings are kept between versions.
2. Choose **App window** or **Full screen**, then resolution, FPS and encoder.
3. Shortcuts: **Alt+F9** start/stop recording, **Alt+Shift+F10** toggle Instant Replay, **Alt+F10** save the last minutes.
4. **X** hides the app next to the clock; Replay keeps running. Right-click the tray icon → **Exit FrameQuiver** to quit fully.
5. Recordings land in `Videos\FrameQuiver`.

## Requirements

- Windows 10 22H2 or Windows 11, 64-bit.
- A graphics card with hardware video encoding is recommended. Tested on NVIDIA (RTX 3060). AMD and Intel use the encoder their driver provides but are untested so far. Without hardware encoding, FrameQuiver falls back to software H.264 — start with 720p/30 on weaker machines.

## FAQ

**Does it support my graphics card?**
It uses whatever encoder your driver exposes through Media Foundation (AV1 → H.265 → H.264, then software H.264). Verified on NVIDIA; AMD and Intel should work the same way but haven't been tested yet.

**Does FrameQuiver update itself?**
Yes — it checks this repository's releases on launch and offers to update. You can also check manually: right-click the title bar → **Check for updates**.

**Is the source code available?**
No. FrameQuiver is proprietary, distributed in binary form only. See [LICENSE.md](LICENSE.md).

## Copyright and license

Copyright © 2026 Muhammad Mansy. All rights reserved. FrameQuiver is proprietary, binary-only software: free to download and use, but you may not decompile, reverse engineer, modify, redistribute, or resell it. See [LICENSE.md](LICENSE.md).

---

## العربية

## التحميل

نزل اخر ملف `FrameQuiver-x.y.z-x64.zip` من **[صفحة Releases](../../releases/latest)**، فكه في اي مكان وشغل `FrameQuiver.exe`. مفيش تثبيت ومفيش صلاحيات مدير.

- ويندوز ممكن يظهر تحذير SmartScreen اول مرة لان الملف مش موقع: **More info → Run anyway**.
- اتاكد من الملف اللي نزلته بمقارنة SHA-256 المكتوب في صفحة الريليز:
  `(Get-FileHash .\FrameQuiver-x.y.z-x64.zip).Hash`

## المميزات

- 🪶 **خفيف**: حوالي 25 ميجا رام وهو شغال في الخلفية.
- 🎬 **Instant Replay**: بيحتفظ باخر 1 لـ120 دقيقة في حافظة دائرية، وتحفظها بضغطة اختصار.
- 🎮 **تاثير خفيف على اللعبة**: وضع "Prioritize gameplay" وتحجيم بالكارت بيخليه ما يتقلش على اللعب.
- 🚀 **ترميز بالكارت**: AV1 ثم H.265 ثم H.264، وبيرجع تلقائي لـ H.264 بالمعالج لو محتاج.
- 🖥️ **نافذة او شاشة كاملة**: WGC او DXGI، مع خيار اخفاء الاطار الاصفر.
- 🔊 **الصوت**: صوت اللعبة بس او صوت الجهاز كله، AAC بمعدل 96 او 128 kbps.
- ⌨️ **اختصارات عامة تقدر تغيرها**، وايقونة جنب الساعة عشان يفضل شغال وهو مخفي.
- 🔄 **بيحدث نفسه**: بيشيك على GitHub لما يفتح ويعرض عليك الاصدارات الجديدة.

## البداية السريعة

1. فك الـ ZIP وشغل `FrameQuiver.exe`. اعداداتك بتفضل محفوظة بين الاصدارات.
2. اختار **App window** او **Full screen**، وبعدين الدقة والفريمات والمرمز.
3. الاختصارات: **Alt+F9** بداية/وقف التسجيل، **Alt+Shift+F10** تشغيل/ايقاف Instant Replay، **Alt+F10** حفظ اخر دقايق.
4. **X** بيخفي البرنامج جنب الساعة والـ Replay بيفضل شغال. كليك يمين على الايقونة واختار **Exit FrameQuiver** عشان تقفله خالص.
5. التسجيلات بتتحفظ في `Videos\FrameQuiver`.

## المتطلبات

- ويندوز 10 22H2 او ويندوز 11، 64 بت.
- يفضل كارت شاشة بيدعم الترميز بالعتاد. متجرب على NVIDIA (RTX 3060). كروت AMD وIntel بتستخدم المرمز اللي تعريفها بيوفره بس لسه ماتجربتش. من غير ترميز بالكارت البرنامج بيرجع لـ H.264 بالمعالج، فابدا بـ720p/30 على جهاز اضعف.

## اسئلة شائعة

**بيدعم كارت الشاشة بتاعي؟**
بيستخدم اي مرمز تعريف كارتك بيوفره عن طريق Media Foundation (AV1 ثم H.265 ثم H.264، وبعدين H.264 بالمعالج). متاكد منه على NVIDIA؛ AMD وIntel المفروض يشتغلوا نفس الطريقة بس لسه ماتجربوش.

**البرنامج بيحدث نفسه؟**
ايوه، بيشيك على ريليزات الريبو لما يفتح ويعرض عليك التحديث. تقدر كمان تشيك بايدك: كليك يمين على شريط العنوان واختار **Check for updates**.

**السورس متاح؟**
لا. FrameQuiver برنامج مملوك وبيتوزع بصيغته التنفيذية بس. التفاصيل في [LICENSE.md](LICENSE.md).

## حقوق النشر والترخيص

جميع الحقوق محفوظة © 2026 Muhammad Mansy. برنامج FrameQuiver مملوك ويوزع بصيغته التنفيذية فقط: مجاني للتحميل والاستخدام، لكن لا يجوز فك تجميعه او عمل هندسة عكسية له او تعديله او اعادة توزيعه او بيعه. التفاصيل في [LICENSE.md](LICENSE.md).
