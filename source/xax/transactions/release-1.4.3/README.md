# Release 1.4.3 version transactions

Two exact-root native transactions on the [issue #22 downloads store](../downloads-1dm-20261202/README.md)
(commit `6e88ba5`, store SHA-256 `9c9a30c9…a116`). The [manifest](manifest.json) records every root and digest.

| Stage | Change |
| --- | --- |
| `00-update-check.batch` | The update-check version constant 1004002 becomes 1004003 (`const` edit in its function). |
| `01-version.batch` | Four string literals move from 1.4.2 to 1.4.3 (`YouTubeHideAds/1.4.3`, `YouTube Hide Ads 1.4.3 (168)`, `1.4.3 (168)`, `1.4.3`), and the module record moves to `version_name` 1.4.3, `version_code` 168 and branding BLAKE3 `fa30c43532d441b14f084ceb3a59a5a24bdadcc76c75a58a774322cf95d2d15e`. Each is a same-length `object 6` replacement (`replace <CID> @v`). |

As for 1.4.2, the two are separate stages because a `const` edit and replacements that rebuild the same function
reject in one batch.

The branding archive is built as for 1.4.2 (AAPT2 9.3.1-15703166, framework input `168d5bad…81be`,
`res/raw/morphe_notice.txt` in CRLF) from the manifest with `versionName="1.4.3"`. The same commands on the 1.4.2
manifest reproduce the 1.4.2 archive's BLAKE3 `0e7a1c09…9d8b`.

**EXECUTED** (XAX `f02b613`): each stage edits and verifies; replaying the six downloads stages and these two from
the 1.4.2 store reproduces the final store byte for byte; reapplying stage 00 is rejected (`WORKSPACE-EXPECTED-ROOT`).
No stored object contains `1.4.2`, `(167)`, the old branding digest or the old update-check constant afterwards.
