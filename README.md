# Baryo Music

**A bilingual, offline-first Android music player for music stored on your device.**

پخش‌کنندهٔ موسیقی آفلاین دوزبانه برای فایل‌های موسیقی ذخیره‌شده روی گوشی.

## Features

- Browse and play local songs, albums, artists, genres, folders and playlists.
- Background playback, notification controls, Android Auto browsing and editable queue.
- True crossfade between queued tracks, playback speed and sleep timer.
- Eleven equalizer sound profiles, device presets and per-band adjustment.
- Optional Bass Boost; strength control appears only when the active device effect supports it.
- Persian and English interface, with light and dark themes.
- Music stays on the device; the app does not need an account or streaming service.

## Download Baryo Music 2.13.0

There are **five APK download choices**: four architecture-specific builds and one universal APK.

| Download | Architecture / device | File |
|---|---|---|
| Samsung / ARM64 | `arm64-v8a`; most Samsung phones, including Android 12 devices | [Download APK](https://github.com/BARYOPRO/BaryoMusic/releases/download/v2.13.0/BaryoMusic-Samsung-Android12-arm64-v8a.apk) |
| ARM32 | `armeabi-v7a`; 32-bit ARM phones | [Download APK](https://github.com/BARYOPRO/BaryoMusic/releases/download/v2.13.0/BaryoMusic-Samsung-Android12-arm32-armeabi-v7a.apk) |
| Intel 32-bit | `x86` Android devices | [Download APK](https://github.com/BARYOPRO/BaryoMusic/releases/download/v2.13.0/BaryoMusic-2.13.0-x86-release.apk) |
| Intel 64-bit | `x86_64` Android devices | [Download APK](https://github.com/BARYOPRO/BaryoMusic/releases/download/v2.13.0/BaryoMusic-2.13.0-x86_64-release.apk) |
| Universal | Includes all four supported architectures; larger file | [Download APK](https://github.com/BARYOPRO/BaryoMusic/releases/download/v2.13.0/BaryoMusic-2.13.0-universal-release.apk) |

Minimum Android version: **Android 8.0 (API 26)**. Android's NDK officially lists four supported Android ABIs. The universal APK is the fifth download choice, not a fifth ABI; experimental RISC-V is not included. See [Android NDK ABI documentation](https://developer.android.com/ndk/guides/abis).

### Samsung installation

Most Samsung phones use the 64-bit ARM build. If your phone reports a 32-bit ARM system, use ARM32. If you do not know the architecture, choose Universal. To sideload, allow **My Files** to install unknown apps when Android prompts you.

### Important upgrade note

This release has a different signing certificate from older GitHub builds. Android cannot install it as an in-place update over those builds. Uninstall the old app first; local app data may be removed.

## فارسی

برای بیشتر گوشی‌های سامسونگ، فایل **Samsung / ARM64** را بگیرید. اگر گوشی پردازندهٔ ۳۲بیتی دارد، فایل **ARM32** را انتخاب کنید. در صورت تردید، APK یونیورسال مناسب است. حداقل نسخهٔ موردنیاز Android 8.0 است.

Android چهار ABI رسمی دارد؛ گزینهٔ پنجم، APK یونیورسال است و ABI جداگانه محسوب نمی‌شود. RISC-V آزمایشی در این نسخه ارائه نشده است.

**توجه:** امضای این نسخه با نسخه‌های قدیمی GitHub متفاوت است؛ برای نصب باید نسخهٔ قبلی را حذف کنید و ممکن است داده‌های محلی برنامه پاک شوند.

## Release files only

This repository provides release APK downloads and this guide. It does not publish the app source code, debug APKs or signing keys.
