# Release 1.4.2 version transactions

Two exact-root native transactions on the [YouTube 21.47 store](../youtube-21.47-20261201/README.md)
(commit `0b5ede1`, store SHA-256 `7ff724be…b06f`). The [manifest](manifest.json) records every root and digest.

| Stage | Change |
| --- | --- |
| `00-update-check.batch` | The update-check version constant 1004001 becomes 1004002 (`const` edit in its function). |
| `01-version.batch` | Four string literals move from 1.4.1 to 1.4.2 (`YouTubeHideAds/1.4.2`, `YouTube Hide Ads 1.4.2 (167)`, `1.4.2 (167)`, `1.4.2`), and the module record moves to `version_name` 1.4.2, `version_code` 167 and branding BLAKE3 `0e7a1c09966cff96fd6c2bda939d2bbaa2649433a5a5f7322139e3dba0fe9d8b`. Each is a same-length `object 6` replacement (`replace <CID> @v`). |

The two are separate stages because a `const` edit and replacements that rebuild the same function reject in one
batch (`WORKSPACE.RELATION_CONFLICT`).

The branding archive is built as for 1.4.1 (AAPT2 9.3.1-15703166, framework input `168d5bad…81be`,
`res/raw/morphe_notice.txt` in CRLF) from the manifest with `versionName="1.4.2"`. The same commands on the 1.4.1
manifest reproduce the 1.4.1 archive's BLAKE3 `8e534079…96d3`.

**EXECUTED** (XAX `f02b613`): each stage edits and verifies; replaying every stage from the 1.4.1 store through the
YouTube 21.47 stages and these two reproduces the final store byte for byte. No stored object contains `1.4.1`,
`(166)`, the old branding digest or the old update-check constant afterwards.
