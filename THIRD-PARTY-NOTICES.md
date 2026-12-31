# Third-party notices

Snappy's installer bundles two open-source media engines. Both are the official upstream builds, unmodified.

## yt-dlp

- Version: 2026.12.12 (`engines/yt-dlp.exe`, SHA-256 `4ecf269cf8d492df9a1e5c8b52658a2b531bb18cb7739045229707fa3d8c76b6`, identical to the official release asset and its published `SHA2-256SUMS`)
- Project: https://github.com/yt-dlp/yt-dlp
- License: Unlicense (public domain). Text: https://github.com/yt-dlp/yt-dlp/blob/master/LICENSE

## FFmpeg and ffprobe

- Version: 9.1 "essentials" build from gyan.dev (`engines/ffmpeg.exe`, `engines/ffprobe.exe`, byte-identical to that release)
- Build source: https://www.gyan.dev/ffmpeg/builds/
- Project: https://ffmpeg.org/
- License: GNU General Public License version 3 or later. The build is configured with `--enable-gpl --enable-version3` and includes GPL components such as libx264 and libx265.
- License text: https://www.gnu.org/licenses/gpl-3.0.txt
- Corresponding source: FFmpeg releases are published at https://ffmpeg.org/releases/ and the build scripts and configuration used for the gyan.dev Windows builds are described at https://www.gyan.dev/ffmpeg/builds/#about-these-builds . For the exact source of a given binary, use the version reported by `ffmpeg -version` from that build together with the published build configuration.

FFmpeg is distributed here as a separate executable that Snappy runs; it is not linked into Snappy's own code.

## Microsoft Edge WebView2

Snappy's window uses the WebView2 runtime that ships with Windows. It is not redistributed here.

- Information: https://developer.microsoft.com/microsoft-edge/webview2/
- License: Microsoft software license terms for the WebView2 Runtime
