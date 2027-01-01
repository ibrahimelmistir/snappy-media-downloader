# Snappy: Media Downloader for Windows

Snappy is a desktop media downloader for Windows. Paste a link, pick the quality, and it saves the video or the audio. No ads, no pop-ups, no accounts, no tracking.

**[Download the installer](https://github.com/ibrahimelmistir/snappy-media-downloader/releases/latest)** · 103 MB · Windows 10/11 (64-bit) · version 1.0

## What it does

- One link at a time, or a batch (one URL per line)
- Video: 4K UHD, 1080p, 720p or 480p (MP4)
- Audio: MP3 320 kbps, MP3 192 kbps, or the original M4A
- Playlists, subtitles (SRT), and plain direct file links
- Download queue with live speed, pause and resume, and retry for failed items
- Library of finished files, with an "open folder" shortcut
- Settings: download folder, filename template, concurrent downloads, speed limit, metadata and tags, cover thumbnail, automatic subtitles, browser cookies for your own logged-in content, and an optional proxy
- 1,600+ supported sites through yt-dlp, plus generic direct links
- English and Arabic interface, light and dark themes
- One-click engine updates: yt-dlp is downloaded from its official GitHub releases and checked against the published SHA-256

## Install

1. Download `Snappy-Setup.com` from the [latest release](https://github.com/ibrahimelmistir/snappy-media-downloader/releases/latest).
2. Run it. The installer is not code-signed, so Windows SmartScreen may warn that the publisher is unknown. Windows shows that warning for any new program that has not built up a reputation yet, not only for a suspicious one. If you downloaded the file from this repository's Releases page, you can compare its SHA-256 with the checksum below to confirm it is the exact file published there. Whether to run it is your call.
3. Requirements: Windows 10 or 11, 64-bit, and the Microsoft Edge WebView2 runtime. Windows 11 has it built in; on Windows 10 it is usually already there, and if not, the free [WebView2 runtime](https://developer.microsoft.com/microsoft-edge/webview2/) takes a minute to install.
4. To remove it, uninstall from Windows Settings → Apps, like any other program.

## Verify the download

Official SHA-256 of `Snappy-Setup.com` in the v1.0.0 release:

```
3376bf1915ad6848c522630e9dacae5edb5d6ff63fd321bd6c8712e5ae089a00
```

To check it on Windows, run `Get-FileHash .\Snappy-Setup.com -Algorithm SHA256` in PowerShell and compare the value. A match confirms the file is the one published in this release, downloaded intact. It does not tell you what the program does or that it is safe to run.

Code signing the installer is a possible future step if the app reaches wider distribution.

## What is inside the installer

| Component | Version | License |
| --- | --- | --- |
| Snappy (app, installer, uninstaller) | 1.0.0 | © Ibrahim Abdelal |
| yt-dlp | 2026.12.12 | Unlicense (public domain) |
| FFmpeg and ffprobe | 9.1 "essentials" build from gyan.dev | GPL v3 |

The bundled yt-dlp and FFmpeg binaries are the official upstream builds, byte for byte. See [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md) for licenses and source links.

## Privacy

Snappy has no ads, no telemetry, and no user accounts. Its window is a local WebView2 view; the only network traffic is the media site you download from, the optional yt-dlp update check against GitHub releases (SHA-256 verified), and the optional FFmpeg update from gyan.dev.

## Please use it responsibly

Download your own content, Creative Commons media, and other material you have the right to save. Snappy does not bypass DRM, and it does not unlock paid or private content you are not entitled to. Respect each site's terms of service.

## Source

This repository ships the ready-to-install Windows build. The application source is not published here yet.

## العربية

**سنابي** برنامج ويندوز لتنزيل الفيديو والصوت من أي موقع، بدون إعلانات ولا نوافذ منبثقة ولا تتبّع.

- الصق الرابط، اختر الجودة، ويتم التنزيل: فيديو بجودة 4K أو 1080p أو 720p أو 480p، أو صوت MP3 بجودة 320 أو 192، أو ملف M4A الأصلي.
- قوائم تشغيل وترجمات (SRT) وروابط ملفات مباشرة، وطابور تنزيل بالسرعة المباشرة مع الإيقاف والاستكمال.
- أكثر من ١٦٠٠ موقع مدعوم، وواجهة عربية وإنجليزية، ووضع ليلي.
- بدون إعلانات أو حسابات أو تتبّع.

**التثبيت:** نزّل الملف `Snappy-Setup.com` من صفحة [أحدث إصدار](https://github.com/ibrahimelmistir/snappy-media-downloader/releases/latest) ثم شغّله. المثبّت غير موقّع رقميًا، لذلك قد يعرض ويندوز تحذير SmartScreen بأن الناشر غير معروف. ويندوز يعرض هذا التحذير لأي برنامج جديد لم يبنِ سمعة بعد، وليس للبرامج المشبوهة فقط. إذا نزّلت الملف من صفحة الإصدارات في هذا المستودع، يمكنك مقارنة بصمة SHA-256 الخاصة به مع البصمة أدناه للتأكد أنه نفس الملف المنشور. والقرار في النهاية قرارك.

**التحقق من الملف المنزّل:** بصمة SHA-256 الرسمية للملف `Snappy-Setup.com` في الإصدار v1.0.0:

```
3376bf1915ad6848c522630e9dacae5edb5d6ff63fd321bd6c8712e5ae089a00
```

في PowerShell: `Get-FileHash .\Snappy-Setup.com -Algorithm SHA256`. لو طابقت البصمة، يبقى الملف هو نفسه المنشور في هذا الإصدار ووصل سليمًا. وهذا لا يعني أنه يضمن سلامة البرنامج ولا يخبرك بما يفعله.

التوقيع الرقمي للمثبّت خطوة ممكنة في المستقبل إذا انتشر البرنامج على نطاق أوسع.

نزّل ما تملكه أو ما لديك حق حفظه فقط. البرنامج لا يتجاوز الحماية الرقمية (DRM).

