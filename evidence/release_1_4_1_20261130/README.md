# Release 1.4.1 (versionCode 166), 2026-11-30

[Build identities](build.json) · [Version transactions](../../source/xax/transactions/release-1.4.1/README.md) ·
feature checks of the same code: [Music 9.47.52](../music_947_20261130/README.md).

## Construction

**EXECUTED:** seven version transactions on the Music 9.47.52 store, each verified; replay byte-identical, stale replay
rejected. The build snapshot declares the BLAKE3 of 13 inputs and the signing transport; `xaxc build-signed`
(XAX `fa6d2ed`) built the APK. `apksigner verify`: v2, one signer, certificate `1218cf62…4c0f`. Badging: 1.4.1 / 166.
Against the 1.4.0 release APK only `AndroidManifest.xml`, `classes.dex` and `classes2.dex` differ. The transport was
made from the keystore outside the repository and deleted after the build.

## Device checks

Pixel 8 Pro, Android 17, Vector, YouTube 21.45.88, YouTube Music 9.47.52.

| Status | Observation |
| --- | --- |
| EXECUTED | Installed as an update over the 1218cf62-signed development build (165); package reports 1.4.1 / 166. |
| EXECUTED | YouTube cold start: every self-check true, 29 hook-installed lines, no failure or exception lines. [Log](youtube-startup.log) |
| EXECUTED | Music cold start: background playback (kids policy resolved), Premium UI, audio policy and Audio/Video self-checks passed; 14 hook-installed lines. [Log](music-startup.log) |

Music logged `Audio/Video visible native player pill unresolved` 14 s after start with no player open. 1.4.1 does not
change that code.

**NOT RUN:** installing over the 3c4644a0-signed 1.4.0 (Android refuses; uninstall required, as in the release notes),
playback, live-settings and download checks on this APK (run on the same code's development APK), other devices
and versions.
