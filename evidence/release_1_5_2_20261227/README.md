# Release 1.5.2 checks, 2026-12-27

APK `YouTubeHideAds-v1.5.2.apk`, SHA-256 `11d1951e80be6d4eb9a898eb9f2c727afb09fde29d9a0ae8e40944ddd019f5df`, versionCode 172, signer
`1218cf622afdf8ecec0d46b7a13b6377013d865ec7dc86303098a27a065e4c0f`, from store SHA-256
`3c147aafd7426ff40165800290735b70cf6c385cdfb13b1b1e08039e303cc43f` ([transactions](../../source/xax/transactions/release-1.5.2/README.md)).
Pixel 8 Pro and Pixel 11 Pro, Android 17, Vector 2.2, YouTube 21.51.370, YouTube Music 9.51.51, installed as an update.

| Status | Device | What was checked |
| --- | --- | --- |
| EXECUTED | Both | YouTube and Music startup: every self-check passed and no crash was logged. |
| EXECUTED | Both | YouTube and Music kept playing after Home and with the screen off (issue #34). |
| EXECUTED | Pixel 8 Pro | **Reset to defaults** opened the [confirmation](reset-confirmation.png). Cancel left the preference file unchanged; OK cleared it. The original settings were then restored. |
| NOT RUN | Pixel 11 Pro | Reset confirmation. |
| NOT RUN | — | The confirmation text in languages other than English, and light theme. |

Both YouTube logs show Premium offer unresolved (YouTube removed that view in 21.49) and the Music download hooks
unavailable, as expected outside Music. On the Pixel 11 Pro, the AI channel list could not be refreshed, so its saved
copy was used; the cause was not investigated. The diagnostics pages were checked on the
[preceding development build](../background_diagnostics_20261227/README.md).

Startup logs: [Pixel 8 YouTube](pixel8-youtube-startup.log), [Pixel 8 Music](pixel8-music-startup.log),
[Pixel 11 YouTube](pixel11-youtube-startup.log), [Pixel 11 Music](pixel11-music-startup.log).
