# Release 1.4.3 (versionCode 168), 2026-12-03

[Build identities](build.json) · [version transactions](../../source/xax/transactions/release-1.4.3/README.md) ·
feature checks of the same code: [downloads, 1DM and 1440p-4320p](../downloads_1dm_20261202/README.md).

## Construction

**EXECUTED:** two version transactions on the downloads store, each verified; full replay from the 1.4.2 store is
byte-identical. `xaxc build-signed` (XAX `f02b613`) built the APK. `apksigner verify`: v2, one signer, certificate
`1218cf62…4c0f`. Badging: 1.4.3 / 168. Application DEX 662,272 bytes (1.4.2: 660,500).

## Device checks

Pixel 8 Pro, Android 17, Vector, YouTube 21.47.483, YouTube Music 9.47.52.

| Status | Observation |
| --- | --- |
| EXECUTED | Installed as an update over the stage 05 development build; package reports 1.4.3 / 168. |
| EXECUTED | YouTube cold start: all 9 self-checks true; every module line of the 1.4.2 release log is present, plus `Downloads quality limit hook installed` and `raised to 4320p (was 1080p)`; no failure lines. [Log](youtube-startup.log) |
| EXECUTED | Music cold start: 19 hook-installed lines; no failure lines. The quality-limit hook also installs and raises the limit in Music, which shares the offline quality controller. [Log](music-startup.log) |

The first two YouTube starts ran behind the lock screen and lacked the background-playback lines (YouTube's first
Context refresh had not happened); with the lock screen dismissed, the third start logged all of them.

**NOT RUN on this APK:** playback, downloads, external downloads and the settings UI (run on development builds of
the same code, linked above), installation over 1.4.0 or older (signing key change in 1.4.1), other devices and app
versions.
