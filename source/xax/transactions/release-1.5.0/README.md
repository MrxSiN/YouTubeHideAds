# Release 1.5.0 transactions

Ten exact-root native transactions on the [hot-path optimization store](../optimize-20261210/README.md)
(store SHA-256 `69983462…34fa`). The [manifest](manifest.json) records every root and digest.

| Stages | Change |
| --- | --- |
| `00`–`07` (`-l10n-`) | The [localization transactions](../localization-20261208/README.md) of pull request #30, ported from the 1.4.4 store onto this one. |
| `08-update-check.batch` | The update-check version constant 1004004 becomes 1005000 (`const` edit). |
| `09-version.batch` | `YouTubeHideAds/1.5.0`, `YouTube Hide Ads 1.5.0 (170)`, `1.5.0 (170)` and `1.5.0`, and the module record moves to `version_name` 1.5.0, `version_code` 170 and branding BLAKE3 `1cb645bb33bfb13c2298737029303d1e5d49cf3a2e3175837b11f2d06403bfae`. Same-length `object 6` replacements. |

## Porting the localization

Pull request #30 was built on the 1.4.4 store; the 1.5.0 branch had changed that store, so its batches could not
replay as they are. Each stage was ported against the store as it stood at that point:

- A function #30 names by handle maps to this store by CID when the function is unchanged. Otherwise it maps by its
  body with handles abstracted, and the callees decide between look-alikes: two twins that register different
  stage-0 callbacks resolve through the localized callbacks.
- None of #30's twenty rewritten functions had been changed on this branch, so each rewrite applies as written.
- #30's stage 01 replaced one function whose original replay left it unchanged; stage 02 changes it. The port
  drops that no-op so the result matches #30's.
- On this store #30's stage 04 came back unchanged as one batch: its first rewrite calls two functions that its
  second replacement rebuilds. It is split into one sub-batch per replacement (`04`–`06`), each with all supplied
  string objects and only the functions it needs.
- #30's branding stage is not ported; `09-version.batch` pins the archive built from the merged resources.

Every string literal #30 adds is in the result, and no literal added on this branch is lost.

## Verification

| Status | Check |
| --- | --- |
| EXECUTED | Pinned XAX `f02b613` (ledger 0048): every stage edits and verifies; replaying all ten reproduces the final store byte for byte (SHA-256 `0880f436…c7aa`); reapplying stage 09 is rejected (`WORKSPACE-EXPECTED-ROOT`). |
| EXECUTED | Branding archive linked with AAPT2 9.3.1-15703166 and the android-37.0 `android.jar` from the merged `source/branding` (manifest `versionName` 1.5.0, notice in CRLF). |
| EXECUTED | Signed APK: package `io.github.mrxsin.youtubehideads`, versionCode 170, versionName 1.5.0, signer `1218cf62…4c0f`. |
| EXECUTED | Installed as an update on the Pixel 8 Pro (YouTube 21.47.483) and the Pixel 11 Pro (YouTube 21.49.127), both with YouTube Music 9.47.52: all 18 YouTube and Music startup self-checks pass on each; only Premium offer is unresolved on 21.49.127, where the view no longer exists; no crash. Home post filtering, video ad suppression and Shorts post removal were logged. |
| NOT RUN | In-app checks in a non-English locale. |

[Evidence](../../../../evidence/release_1_5_0_20261210/README.md).
