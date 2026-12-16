# Release 1.5.1 transactions

Two exact-root native transactions on the [Home feed Premium shelf store](../premium-home-shelf-20261216/README.md)
(store SHA-256 `24d2753f…11c5`). The [manifest](manifest.json) records every root and digest.

| Stage | Change |
| --- | --- |
| `00-update-check.batch` | The update-check version constant 1005000 becomes 1005001 (`const` edit in `F77`). |
| `01-version.batch` | `1.5.1`, `1.5.1 (171)`, `YouTube Hide Ads 1.5.1 (171)` and `YouTubeHideAds/1.5.1`. The module record moves to `version_name` 1.5.1, `version_code` 171 and branding BLAKE3 `23065ef309eb1069ffa5a30e7a49302c991e7e504ce60248bdddbab3cfa346cb`. All are same-length `object 6` replacements. |

The branding archive is linked from `source/branding` (manifest `versionName` 1.5.1) with AAPT2 9.3.1-15703166, the
android-37.0 `android.jar` and the notice in CRLF. The same commands with versionName 1.5.0 reproduce the 1.5.0
archive (BLAKE3 `1cb645bb…bfae`) byte for byte.

## Verification

| Status | Check |
| --- | --- |
| EXECUTED | Pinned XAX `f02b613` (ledger 0048): both stages edit and verify. Reapplying stage 01 to its output is rejected (`WORKSPACE-EXPECTED-ROOT`). |
| EXECUTED | Signed APK: package `io.github.mrxsin.youtubehideads`, versionCode 171, versionName 1.5.1, APK Signature Scheme v2, signer `1218cf62…4c0f` (same as 1.5.0). |
| EXECUTED | Installed as an update on the Pixel 8 Pro and the Pixel 11 Pro with YouTube 21.49 and Music 9.50.51. Each passes all 18 YouTube and Music startup self-checks with no crash. |
| EXECUTED | Issue #31's video `iIMVKL-CIEI` opens the quality sheet with nine choices, from 2160p60 WebM to Audio only. |

[Evidence](../../../../evidence/release_1_5_1_20261216/README.md).
