# Shorts posts and diagnostics status, 2026-12-10

Development build 1.4.4 (169) from store SHA-256 `e9029589…b069`
([transactions](../../source/xax/transactions/shorts-posts-20261210/README.md)), APK SHA-256
`ef2b554b33a8c0410e563f38cee151a89359c5f385b022b4b3b1e5aaf91a96af` (earlier runs used candidates without the later stages: `887730ba…1cc2` lacked stages 02–03, `6384107f…511d` lacked stage 03), branding BLAKE3 `de9a924c…a5d1`.
Installed on both phones over wireless adb.

| Status | File | What it shows |
| --- | --- | --- |
| EXECUTED | `pixel8-youtube-21.47.483-startup.log` | Pixel 8 Pro (development device), every self-check passes, Shorts feed removal hooks installed. |
| EXECUTED | `pixel8-diagnostic-posts-frames-8-22.jpg` | Diagnostic build, switch on but old detection: posts still at frames 8 and 22. Their entries were the two holding the `Ugkx` post ID. |
| EXECUTED | `pixel8-shorts-on-40.jpg`, `pixel8-shorts-on.log` | Switch on: 40 Shorts, no post, `Shorts post removed` ×4. |
| EXECUTED | `pixel8-shorts-off-30.jpg` | Switch off: a `1/7` post at frame 8, nothing removed. |
| EXECUTED | `pixel8-diagnostics-page.png` | **Feature status** with **OK** rows (captured on the first candidate, which had the same diagnostics changes). |
| EXECUTED | `pixel11-youtube-21.49.127-startup.log` | Pixel 11 Pro (release validation device), YouTube 21.49.127: all hooks except Premium offer, whose class YouTube removed. |
| EXECUTED | `pixel11-diagnostics-page.jpg`, `pixel11-diagnostics-rows.txt` | Pixel 11 Pro, 21.49.127: all rows OK except Premium promotions (Not detected). |
| EXECUTED | `pixel11-shorts-on-40.jpg`, `pixel11-shorts-on.log` | Switch turned on in the Feed page; 40 Shorts, no post, `Shorts post removed` ×3. |
| EXECUTED | `pixel8-shorts-settings-page.jpg` | Stage 03: the switch is on the Shorts page. |
| EXECUTED | `pixel8-swipe-hud-brightness.jpg`, `pixel8-swipe-hud-volume.jpg` | Stage 03: fullscreen indicators inside the centered 16:9 area. |
| EXECUTED | `pixel11-shorts-settings-page.jpg`, `pixel11-swipe-hud-brightness.jpg`, `pixel11-swipe-hud-volume.jpg` | Stage 03 on the Pixel 11 Pro (2856×1280, YouTube 21.49.127): switch on the Shorts page; indicators inside the centered 16:9 area. |
| NOT RUN | — | YouTube Music. |

Scrolling used `adb shell input swipe`; repeated frames are a Short that did not advance on that swipe.
