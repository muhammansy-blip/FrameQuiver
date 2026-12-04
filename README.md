# FrameQuiver

**A lightweight game recorder for Windows.** Record your gameplay, and never miss a great moment: Instant Replay keeps the last few minutes in the background, and one shortcut saves them as a video. Built to stay out of the game's way, with hardware encoding on your graphics card.

**مسجّل ألعاب خفيف لويندوز.** سجّل لعبتك، وخاصية Instant Replay بتحفظ آخر دقايق في الخلفية، وبضغطة اختصار واحدة تتحول لفيديو. مصمم إنه ما يتقلش على اللعبة، وبيرمّز بكارت الشاشة.

## Download / التحميل

Get the latest `FrameQuiver-x.y.z-x64.zip` from the **[Releases page](../../releases/latest)**, unzip it anywhere, and run `FrameQuiver.exe`. No installer needed.

## What it does

- **Continuous recording**: start and stop with a shortcut, saved as MP4.
- **Instant Replay**: keep the last 1–120 minutes (default 2) and save them whenever you want.
- **Capture an app window or a full screen** (Windows Graphics Capture or DXGI), with an option to hide the yellow capture border.
- **Audio**: game-only audio, whole-device audio, or off. AAC at 96 or 128 kbps.
- **Video**: 720p or 1080p at 30 or 60 FPS. Quality presets (Compact, Balanced, High detail, Very high detail) or a manual bitrate.
- **Hardware encoding**: tries AV1, then H.265, then H.264 on your graphics card, and falls back to software H.264 if needed.
- **Low impact on gameplay**: a "Prioritize gameplay" mode reduces the recorder's load.
- **Custom global shortcuts** and a tray icon, so it keeps working while hidden.
- **Updates itself**: offers new versions when you start it.

## Quick start

1. Unzip and run `FrameQuiver.exe`. Your settings are kept between versions.
2. Choose **App window** or **Full screen**, then resolution, FPS and encoder.
3. Shortcuts: **Alt+F9** start/stop recording, **Alt+Shift+F10** turn Instant Replay on/off, **Alt+F10** save the last minutes. You can change them in the app.
4. The **X** button hides the app next to the clock and Replay keeps working. To quit completely, right-click the tray icon and choose **Exit FrameQuiver**.
5. Recordings are saved in `Videos\FrameQuiver`.

## Requirements

- Windows 10 22H2 or Windows 11, 64-bit.
- A graphics card with hardware video encoding is recommended. Tested on NVIDIA (RTX 3060). AMD and Intel use the encoders their drivers provide but have not been tested yet. Without hardware encoding it uses the CPU, so start with 720p/30.

## Updates

FrameQuiver checks this page when it starts and offers to update itself when a newer release is published. To check manually, right-click the title bar and choose **Check for updates**.

© 2026 Muhammad Mansy. All rights reserved. Binary distribution only.
