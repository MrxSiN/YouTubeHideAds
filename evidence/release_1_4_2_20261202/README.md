# Release 1.4.2 (versionCode 167), 2026-12-02

[Build identities](build.json) · [version transactions](../../source/xax/transactions/release-1.4.2/README.md) ·
feature checks of the same code: [YouTube 21.47.483 and Music settings](../youtube_2147_20261201/README.md).

## Construction

**EXECUTED:** two version transactions on the YouTube 21.47 store, each verified; full replay from the 1.4.1 store is
byte-identical. `xaxc build-signed` (XAX `f02b613`) built the APK. `apksigner verify`: v2, one signer, certificate
`1218cf62…4c0f`. Badging: 1.4.2 / 167. Against the last tested development build only version strings, the
update-check constant and the module record differ.

## Device checks

Pixel 8 Pro, Android 17, Vector, YouTube 21.47.483, YouTube Music 9.47.52.

| Status | Observation |
| --- | --- |
| EXECUTED | Installed as an update over the 1218cf62-signed development build; package reports 1.4.2 / 167. |
| EXECUTED | YouTube cold start: every self-check true; module lines equal to the tested 21.47 development build except the timing-dependent `Music download current-track binding published`. [Log](youtube-startup.log) |
| EXECUTED | Music cold start: 18 hook-installed lines including the settings root page hook; no failure lines. [Log](music-startup.log) |

The first YouTube start after installing lacked the background-playback lines because the screen turned off before
YouTube's first Context refresh; the next start logged all of them.

**NOT RUN on this APK:** playback, downloads and the Music settings UI (run on development builds of the same code,
linked above), installation over 1.4.0 or older (signing key change in 1.4.1), other devices and app versions.
