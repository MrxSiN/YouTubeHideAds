# Release 1.4.4 version transactions

Two exact-root native transactions on the [settings, statistics and downloads store](../settings-downloads-20261206/README.md)
(commit `982c4fa`, store SHA-256 `d498f2d2…c437`). The [manifest](manifest.json) records every root and digest.

| Stage | Change |
| --- | --- |
| `00-update-check.batch` | The update-check version constant 1004003 becomes 1004004 (`const` edit). The function is `F829` in this store; it was `F833` before the settings transaction added 30 functions. |
| `01-version.batch` | Four string literals move from 1.4.3 to 1.4.4 (`YouTubeHideAds/1.4.4`, `YouTube Hide Ads 1.4.4 (169)`, `1.4.4 (169)`, `1.4.4`), and the module record moves to `version_name` 1.4.4, `version_code` 169 and branding BLAKE3 `9824f7a81e2f199aaae55800f65d04fcc9d72a3c04ddce728fb8d514c8aa4a65`. Each is a same-length `object 6` replacement (`replace <CID> @v`). |

As before, the two are separate stages because a `const` edit and replacements that rebuild the same function
reject in one batch.

The branding archive is built as for 1.4.3 (AAPT2 9.3.1-15703166, the android-37.0 `android.jar` with SHA-256 `bf1b4387…f177`,
`res/raw/morphe_notice.txt` in CRLF) from the manifest with `versionName="1.4.4"`. The same commands on the 1.4.3
manifest reproduce the 1.4.3 archive's BLAKE3 `fa30c435…d15e`.

**EXECUTED** (XAX `f02b613`): each stage edits and verifies; replaying the settings stage and these two from the
1.4.3 store reproduces the final store byte for byte; reapplying stage 00 is rejected (`WORKSPACE-EXPECTED-ROOT`).
No stored object contains `1.4.3`, `(168)` or the old branding digest afterwards.
