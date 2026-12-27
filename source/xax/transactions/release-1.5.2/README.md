# Release 1.5.2 transactions

Three exact-root native transactions on the [background playback and diagnostics store](../background-diagnostics-20261227/README.md)
(store SHA-256 `9ccc372e…542b`). The [manifest](manifest.json) records every root and digest.

| Stage | Change |
| --- | --- |
| `00-reset-confirmation.batch` | **Reset to defaults** opens a dialog with Android's own Cancel and OK buttons. The previous reset code runs only after OK. |
| `01-update-check.batch` | The update-check version constant 1005001 becomes 1005002. |
| `02-version.batch` | `1.5.2`, `1.5.2 (172)`, `YouTube Hide Ads 1.5.2 (172)` and `YouTubeHideAds/1.5.2`. The module record moves to `version_name` 1.5.2, `version_code` 172 and branding BLAKE3 `e3a782a6c4d718ce0b3d98efbb877634c4e5f30e064abd4a55ac71e149687edb`. |

The branding archive is linked from `source/branding` (manifest `versionName` 1.5.2) with AAPT2 9.3.1-15703166, the
android-37.0 `android.jar` and the notice in CRLF. It adds the string `s_reset_confirm` in English and nine
translations. The same commands on the 1.5.1 sources reproduce the 1.5.1 archive byte for byte.

## Verification

| Status | Check |
| --- | --- |
| EXECUTED | Pinned XAX compiler: all stages edit, the final store verifies, and an independent replay gives the same bytes. Applying stage 00 to the final store is rejected (`STALE_ROOT`). |
| EXECUTED | Signed APK: package `io.github.mrxsin.youtubehideads`, versionCode 172, versionName 1.5.2, APK Signature Scheme v2 verified by `apksigner`, signer `1218cf62…4c0f` (same as 1.5.1). |
| EXECUTED | Device checks on both phones. [Evidence](../../../../evidence/release_1_5_2_20261227/README.md). |
