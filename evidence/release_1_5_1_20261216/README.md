# Release 1.5.1 checks, 2026-12-16

APK `YouTubeHideAds-v1.5.1.apk`, SHA-256 `55749e9c64957738ce8abd5a7f6e237e51b4d84d1a9ede50ecb508e40b25ecae`, versionCode 171, signer
`1218cf622afdf8ecec0d46b7a13b6377013d865ec7dc86303098a27a065e4c0f`, from store SHA-256
`4cbed2e78ce14eb6d2dd4fda594bf64979fbf09638662052fc3bd9be30105a56` ([transactions](../../source/xax/transactions/release-1.5.1/README.md)).

| Status | File | What it shows |
| --- | --- | --- |
| EXECUTED | `pixel8-youtube-music-startup.log` | Pixel 8 Pro, YouTube 21.49.127 and Music 9.50.51, installed as an update: 18 self-checks pass, no crash. |
| EXECUTED | `pixel11-youtube-music-startup.log` | Pixel 11 Pro, YouTube 21.49.128 and Music 9.50.51: 18 self-checks pass, no crash. |
| EXECUTED | `issue-31-quality-sheet.png` | Pixel 8 Pro: the video from issue #31 (`iIMVKL-CIEI`) offers nine choices, 2160p60 WebM to Audio only. |
| EXECUTED | — | Both logs show Premium offer unresolved (the view was removed in 21.49). In YouTube, the Music album and menu download hooks log unavailable, as expected outside Music. |
| BLOCKED | — | Live Home feed Premium shelf removal: YouTube did not serve the shelf during testing. See the [shelf evidence](../premium_home_shelf_20261216/README.md). |
| NOT RUN | — | Non-English locale in-app checks. |
