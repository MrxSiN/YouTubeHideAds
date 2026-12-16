# Download picker fallback on Pixel 8 Pro, 2026-12-12

Physical Pixel 8 Pro, Android 17, YouTube 21.49.127. The signed development APK installed as a
1.5.0/code 170 update. APK SHA-256
`f527a3fd1c4854a8c6a479f781a29509a1cd150ba5e91b5a176cd7ebee55a240`.
[Native transaction and exact roots](../../source/xax/transactions/download-picker-fallback-20261212/README.md).

| Status | Check | Result |
| --- | --- | --- |
| EXECUTED | Public protobuf player responses | VISIONOS returned no streaming data for `TwI3bRy7YdI` and `19AtPWz66ug`. iOS returned direct streams for both, and sample byte-range requests returned HTTP 206. |
| EXECUTED | Picker on stock 1.5.0, `TwI3bRy7YdI` | Showed “No downloadable streams” and logged zero choices. |
| EXECUTED | Picker after the update, `TwI3bRy7YdI` | Showed nine choices including 2160p WebM, 144p MP4 and Audio only. |
| EXECUTED | **Save to phone**, `TwI3bRy7YdI`, 144p | Saved 16,133,089 bytes to `Download/YouTube`. The MP4 has a 806.1504 s duration, H.264 video at 256×144 (19,327 samples) and AAC audio (34,718 samples). |
| EXECUTED | Picker after the update, `19AtPWz66ug` | Showed seven choices including 1080p to 144p MP4 and Audio only. |
| EXECUTED | Picker control, `dQw4w9WgXcQ` | The video with working VISIONOS choices still showed nine options, including 2160p WebM and Audio only. |
| NOT RUN | YouTube offline-library download and Music | The phone test covered the YouTube watch-page picker and Save to phone. |
