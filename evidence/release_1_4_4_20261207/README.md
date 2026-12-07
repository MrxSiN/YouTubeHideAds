# Release 1.4.4 (versionCode 169), 2026-12-07

[Build identities](build.json) · [version transactions](../../source/xax/transactions/release-1.4.4/README.md) ·
feature checks of the same code: [settings, statistics, download picker and issue #24](../settings_downloads_20261206/README.md).

## Construction

**EXECUTED:** two version transactions on the settings and downloads store, each verified; full replay from the 1.4.3
store is byte-identical. `xaxc build-signed` (XAX `f02b613`) built the APK. `apksigner verify`: v2, one signer,
certificate `1218cf62…4c0f`. Badging: 1.4.4 / 169. Application DEX 714,264 bytes (1.4.3: 662,272).

## Device checks

Pixel 8 Pro, Android 17, Vector, YouTube 21.47.483, YouTube Music 9.47.52.

| Status | Observation |
| --- | --- |
| EXECUTED | Installed as an update over the fifth development build; package reports 1.4.4 / 169. |
| EXECUTED | YouTube cold start: all self-checks true, including the 12-case downloads protocol check; the self-check and hook-installed lines equal the fourth development build's; no failure lines. [Log](youtube-startup.log) |
| EXECUTED | Music cold start: 19 hook-installed lines, as in 1.4.3; no failure lines. [Log](music-startup.log) |

**NOT RUN on this APK:** playback, downloads, external downloads and the settings UI (run on development builds of
the same code, linked above), installation over 1.4.0 or older (signing key change in 1.4.1), other devices and app
versions.
