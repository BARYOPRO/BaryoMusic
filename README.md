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
- Refined Now Playing seek bar and media-volume controls.
- Optional in-app update checks and verified APK downloads from the official GitHub release.
- Music and library data stay on the device; no account or streaming service is required.

## Download Baryo Music 2.14.2

There are **five APK download choices**: four architecture-specific builds and one universal APK. The release also retains separately named Samsung ARM64 and ARM32 aliases for easier identification.

| Download | Architecture / device | File |
|---|---|---|
| Samsung / ARM64 | `arm64-v8a`; most Samsung phones, including Android 12 devices | [Download APK](https://github.com/BARYOPRO/BaryoMusic/releases/download/v2.14.2/BaryoMusic-Samsung-Android12-arm64-v8a.apk) |
| ARM32 | `armeabi-v7a`; 32-bit ARM phones | [Download APK](https://github.com/BARYOPRO/BaryoMusic/releases/download/v2.14.2/BaryoMusic-Samsung-Android12-arm32-armeabi-v7a.apk) |
| Intel 32-bit | `x86` Android devices | [Download APK](https://github.com/BARYOPRO/BaryoMusic/releases/download/v2.14.2/BaryoMusic-2.14.2-x86-release.apk) |
| Intel 64-bit | `x86_64` Android devices | [Download APK](https://github.com/BARYOPRO/BaryoMusic/releases/download/v2.14.2/BaryoMusic-2.14.2-x86_64-release.apk) |
| Universal | Includes all four supported architectures; larger file | [Download APK](https://github.com/BARYOPRO/BaryoMusic/releases/download/v2.14.2/BaryoMusic-2.14.2-universal-release.apk) |

Minimum Android version: **Android 8.0 (API 26)**. Android's NDK officially lists four supported Android ABIs. The universal APK is the fifth download choice, not a fifth ABI; experimental RISC-V is not included. See [Android NDK ABI documentation](https://developer.android.com/ndk/guides/abis).

### Update from inside the app

In Baryo Music 2.14.0 or later, open **Settings → More → App updates**. The app checks the official GitHub Releases API when you open that page; it does not run background checks. If a newer release exists, tap **Download and verify APK**. Before installation, Baryo checks the GitHub-provided SHA-256 digest, package name, version, Android compatibility and signing certificate. Android's package installer then asks you to confirm.

Android may ask you to allow **Baryo Music** to install apps from this source in system settings. This is a per-app Android setting and only the device owner can approve it; Baryo cannot silently grant it. The first move from Baryo Music 2.13.0 must be installed from GitHub because the in-app updater was introduced in 2.14.0. After that, compatible future releases can be obtained through the app.

### Samsung installation

Most Samsung phones use the 64-bit ARM build. If your phone reports a 32-bit ARM system, use ARM32. If you do not know the architecture, choose Universal. To sideload, allow **My Files** to install unknown apps when Android prompts you.

### Signing compatibility

Baryo Music 2.14.2 is signed with the existing Baryo Music signing certificate. Some older GitHub builds may use a different certificate; Android will block an in-place update from those builds. If that happens, uninstall the older app first; its local app data may be removed.

## فارسی

برای بیشتر گوشی‌های سامسونگ، فایل **Samsung / ARM64** را بگیر. اگر گوشی پردازندهٔ ۳۲بیتی دارد، فایل **ARM32** را انتخاب کن. در صورت تردید، APK یونیورسال مناسب است. حداقل نسخهٔ موردنیاز Android 8.0 است.

Android چهار ABI رسمی دارد؛ گزینهٔ پنجم، APK یونیورسال است و ABI جداگانه محسوب نمی‌شود. RISC-V آزمایشی در این نسخه ارائه نشده است.

### تغییرات صفحهٔ پخش

نوار پیشرفت آهنگ دستگیرهٔ حلقه‌ای متحرک و مسیر گرادیانی خواناتری دارد. کنترل صدا نیز در کارت جداگانه با درصد واضح نمایش داده می‌شود.

### به‌روزرسانی از داخل برنامه

در نسخهٔ ۲٫۱۴٫۰ و بالاتر، از مسیر **تنظیمات ← بیشتر ← به‌روزرسانی برنامه** آخرین انتشار رسمی GitHub را بررسی کن. بررسی پس‌زمینه انجام نمی‌شود. اگر نسخهٔ تازه‌ای بود، **دانلود و بررسی فایل** را بزن. برنامه checksum، شناسه، نسخهٔ اندروید و گواهی امضای APK را بررسی می‌کند؛ سپس نصب‌کنندهٔ خود Android برای تأیید نهایی باز می‌شود.

ممکن است Android بخواهد اجازهٔ نصب برنامه از منبع Baryo Music را در تنظیمات فعال کنی. این مجوز را فقط کاربر دستگاه می‌تواند تأیید کند و برنامه نمی‌تواند بی‌اجازه آن را فعال کند. چون قابلیت به‌روزرسانی در نسخهٔ ۲٫۱۴٫۰ اضافه شده، برای حرکت از نسخهٔ ۲٫۱۳٫۰ به بعد باید اولین نصب را از GitHub انجام بدهی؛ پس از آن نسخه‌های سازگار را می‌توان از داخل برنامه دریافت کرد.

**سازگاری امضا:** نسخهٔ ۲٫۱۴٫۲ با گواهی امضای فعلی Baryo Music ساخته شده است. بعضی نسخه‌های قدیمی‌تر GitHub ممکن است گواهی متفاوت داشته باشند؛ Android اجازهٔ به‌روزرسانی مستقیم نمی‌دهد و ممکن است برای نصب لازم باشد نسخهٔ قبلی حذف شود که می‌تواند داده‌های محلی را پاک کند.

## Release files only

This repository provides release APK downloads and this guide. It does not publish the app source code, debug APKs or signing keys.
