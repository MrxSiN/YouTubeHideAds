# Music 9.47.52 kids policy, live settings and signing key

Apply these exact-root transactions to the release 1.4.0 store (commit `05f2ed4`). The
[manifest](manifest.json) records every input/output root and store digest.

| Stage | Change |
| --- | --- |
| `00-kids-discovery.batch` | The kids-policy matcher keeps `protoShorty("VILZ")` and replaces `addUsingNumber(45638079)` with `addInvoke(MethodMatcher().declaredClass("com.google.android.apps.youtube.music.watchpage.ui.WatchWhileLayout"))`. Music 9.47.52 no longer has the literal, so discovery found no candidate and background playback stayed native. |
| `01-toggle-reload-flag.batch` | YouTube's switch handler also commits `music_reload_pending = true` (never read in YouTube). |
| `02-music-activity-reload.batch` | The MusicActivity resume callback (after `onResume`) reads the flag, clears it and calls `Activity.recreate()` once. |
| `03-signing-key.edit` | `XAXEDIT1` record: the package and its signing policy name certificate `1218cf62…` (the key shared with TwitterHideAds) instead of `3c4644a0…`; request and snapshot are rebuilt by the engine. |
| `04-music-toggle-reload-flag.batch` | Music's own switch handler (it refreshes Music's snapshot) commits the same flag. |

Use native `xaxc edit INPUT TRANSACTION OUTPUT`, then `xaxc verify OUTPUT REPORT` after each stage.
Callees are named by CID because function handles move between stages. Stage 03 was written with the
pinned XAX's `xax_selfhost_edit.edit_record` (`REPLACE_REFERENCE`); native `xaxc edit` and the Python
`apply_reference` produce the same store byte for byte.

## Building

The canonical store is a snapshot without external digests. For a build, write a build snapshot
whose root lists the BLAKE3 of the 13 pinned inputs and of the signing transport (`xax_build.snapshot`
with `external_digests`), then:

```text
xaxc build-signed BUILD-SNAPSHOT APK PROVENANCE TRANSPORT TRANSPORT INPUT...
```

The 11 native libraries and the third-party DEX (`classes4.dex`) equal those in the 1.4.0 APK. The
branding archive reproduces its pinned digest `6316cbd2…` with AAPT2 9.3.1 and the pinned framework
input when `res/raw/morphe_notice.txt` has CRLF line endings, as in the 1.4.0 archive. The signing
transport (`XAX-APK-RSA-CAP-1`) is made from the keystore outside the repository and never stored.

EXECUTED: each stage verifies; replay of all five stages from the 1.4.0 store reproduces the final
store byte for byte; reapplying stage 00 to a later store is rejected (status 1).
[Evidence](../../../../evidence/music_947_20261130/README.md).
