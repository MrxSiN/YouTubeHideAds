# Shorts posts and diagnostics status

Four exact-root native transactions on the [Home feed photo carousel store](../feed-photo-posts-20261208/README.md)
(store SHA-256 `e4a93a8b…de40`). The [manifest](manifest.json) records every root and digest.

| Stage | Change |
| --- | --- |
| `00-shorts-posts-diagnostics.batch` | **Hide posts in Shorts**, and the diagnostics wording. See below. |
| `01-branding.batch` | The module record's branding BLAKE3 moves to `de9a924cd04880e497c11f387fccac557c78c8282a1ccc72894248a44c04a5d1`, the archive rebuilt with the new and changed strings (same-length `object 6` replacement). |
| `02-background-event.batch` | `F314` (the startup background playback observer) also records `Background playback player observer installed` in the diagnostics event list (`F597`); it only went to logcat, so the **Background playback** row read Not detected on the Pixel 11 Pro although the feature worked. |
| `03-shorts-row-swipe-hud.batch` | The **Hide posts in Shorts** row moves from the Feed page (`F675` at this root) to the Shorts page (`F228`), after **Skip live Shorts**, built like that row (`F759` reads, `F563` builds). The swipe brightness and volume indicators (`F412`) add `max(0, (width − height × 16 / 9) / 2)` of the decor view to their 32 dp side margin, so on screens wider than 16:9 they sit where they would on a 16:9 screen, clear of punch-hole cameras; portrait and 16:9 screens are unchanged. The live-chat panel offset (`F672`) still applies on top. |

## Hide posts in Shorts

On YouTube 21.47.483, a community post (for example a `1/10` photo carousel with a **Post** chip) arrives in the
Shorts sequence as an ordinary `ReelWatchEndpoint` command, not as a `ReelNonVideoContentEndpoint`. A diagnostic
build logged all 81 sequence entries of a 30-Short scroll: every command carried only the ReelWatchEndpoint
extension, and the non-video extension was always its default instance. The two post entries differ in the
endpoint's params: they hold field 38, a 36-character community post ID starting `Ugkx`. The params are base64
text inside the endpoint bytes, so the fixed bytes `b2 01 24 55 67 6b 78` appear as `sgEkVWdre`, `IBJFVna3` or
`yASRVZ2t4`, one per byte alignment. Both posts contained `IBJFVna3`; none of the 43 videos contained any of the
three.

- New `@shorts_post(entry)`: with the switch on, it reads the entry's ReelWatchEndpoint through the existing
  ShortsBindings extension reader (slots 2 and 4), serializes it with protobuf-lite's kept `toByteArray`, and
  matches the three signatures. The Brainfuck AND3 feed gate (`F384`, posts feature index 3) authorizes removal.
- `F224`, the shared entry filter behind the pre-pager, paired-append and insert hooks, keeps an entry the ad
  classifier passes unless `@shorts_post` matches it. Posts share the removal count that gates the list rewrite,
  so `@shorts_post` takes each one back out of the Shorts ad statistic (slot 8) and logs `Shorts post removed`.
- New `@post_enabled(Context)` reads `hide_shorts_posts` (default off). `F808` adds the **Hide posts in Shorts**
  row after **Hide posts**. The generic switch handler stores it by its tag.
- Missing bindings, a null endpoint or any reflection failure keep the entry (the hooks are protective).

The feed key table (`F422`) and gate (`F384`) are unchanged. A batch that replaced `F422` while a supplied function
called one of its callers (`F466`) came back unchanged, and one combined with the string replacements failed
verify with `XAX.IDENTITY.OBJECT_MISSING`, so the new code reads its key directly and uses the existing posts gate.

## Diagnostics status

- `Compatible` → `OK`, `Not available on this YouTube version` → `Not detected`, `Feature compatibility` →
  `Feature status`, `Check compatibility with this YouTube version` → `Check which features work on this phone`
  (`replace <CID>`, same translation keys; all 10 languages updated in `source/branding`).
- `F41`: **Settings entry** looked for `YouTube lifecycle hook installed`, which no build logs any more, so it was
  never OK. It now reads `Settings lifecycle hook installed`. **Background playback** looked for the line logged
  only after the first video; it now reads `Background playback player observer installed`, logged at startup.

## Verification

| Status | Check |
| --- | --- |
| EXECUTED | Pinned XAX `f02b613` (ledger 0048): each stage edits and verifies; replaying all four from the base store reproduces the final store byte for byte (SHA-256 `e9029589…b069`); reapplying stage 00, 02 or 03 is rejected (`WORKSPACE-EXPECTED-ROOT`). |
| EXECUTED | Branding rebuilt with AAPT2 9.3.1-15703166 and the android-37.0 `android.jar` (SHA-256 `bf1b4387…f177`); the same commands on the unchanged resources reproduce the previous archive except its stale 1.4.3 manifest. |
| EXECUTED | Pixel 8 Pro, YouTube 21.47.483: every startup self-check passes; with the switch on, 40 Shorts showed no post and the log has `Shorts post removed` ×4; with it off, a `1/7` post showed and nothing was removed. The row appears off by default and the switch saves `hide_shorts_posts`. |
| EXECUTED | Pixel 8 Pro: the diagnostics page shows **Feature status** and **OK**. |
| EXECUTED | Pixel 11 Pro, YouTube 21.49.127: every startup hook installs except Premium offer (its class was removed in 21.49); the Settings entry and Background playback lines the page reads are logged. |
| EXECUTED | Pixel 11 Pro, YouTube 21.49.127, after stage 02: every Feature status row reads **OK** except Premium promotions (Not detected; the view no longer exists). **Hide posts in Shorts** was turned on through the Feed page; 40 Shorts showed no post and the log has `Shorts post removed` ×3, no crash. |
| EXECUTED | Pixel 8 Pro (2992×1344), after stage 03: the Shorts page shows **Hide posts in Shorts** under Skip live Shorts and the Feed page no longer has it; in fullscreen the brightness and volume indicators sit about 290 px in from the screen edges, inside the centered 16:9 area. |
| EXECUTED | Pixel 11 Pro (2856×1280, YouTube 21.49.127), after stage 03: the switch is on the Shorts page; the fullscreen indicators sit inside the centered 16:9 area, clear of the punch-hole. |
| NOT RUN | YouTube Music; the off state on the Pixel 11 Pro (checked on the Pixel 8 Pro). |

[Evidence](../../../../evidence/shorts_posts_20261210/README.md).
