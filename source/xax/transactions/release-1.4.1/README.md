# Release 1.4.1 version transactions

Seven exact-root native transactions on the [Music 9.47.52 store](../music-fixes-20261130/README.md)
(commit `9aaf879`, store SHA-256 `97c3c899…fa7f`). The [manifest](manifest.json) records every input and output root
and store digest.

| Stage | Change |
| --- | --- |
| `00-label.edit`, `01-label.edit` | The `YouTubeHideAds/1.4.0` user-agent literal becomes `YouTubeHideAds/1.4.1` in both functions that use it. |
| `02-label.edit` | `YouTube Hide Ads 1.4.0 (165)` becomes `YouTube Hide Ads 1.4.1 (166)`. |
| `03-label.edit` | `1.4.0 (165)` becomes `1.4.1 (166)`. |
| `04-label.edit` | `1.4.0` becomes `1.4.1`. |
| `05-update-check.edit` | The update-check version constant 1004000 becomes 1004001. |
| `06-metadata.edit` | Module record: `version_name` 1.4.1, `version_code` 166, branding archive BLAKE3 `8e534079e6a31904ff46c65762e8c2905b7858b78557174447ef94a765be96d3`. |

Each record is a `REPLACE_REFERENCE` (stage 05: `SET_CONSTANT`) written with the pinned XAX `fa6d2ed`'s
`xax_selfhost_edit.edit_record`. Every replacement is the same length as the text it replaces.
Apply with native `xaxc edit INPUT TRANSACTION OUTPUT`, then `xaxc verify OUTPUT REPORT`.

The branding archive is `aapt2 compile --dir source/branding/res` and `aapt2 link -I FRAMEWORK --manifest
source/branding/AndroidManifest.xml` with AAPT2 9.3.1-15703166, the pinned framework input (SHA-256 `168d5bad…81be`)
and `res/raw/morphe_notice.txt` in CRLF line endings. The same commands on the 1.4.0 manifest reproduce the 1.4.0
archive's BLAKE3 `6316cbd2…8698`.

**EXECUTED:** each stage edits and verifies (native `xaxc`, status 0); a replay of all seven stages from the input
store reproduces the final store byte for byte; reapplying stage 00 to the final store is rejected (status 1).
No stored string contains `1.4.0` or `(165)` afterwards.
