# Settings hub, statistics, download quality picker and the timely-shelf fix

This is one exact-root native transaction on the release 1.4.3 store (commit `2c2206f`, store SHA-256
`bfc22a51…c9d6`). The [manifest](manifest.json) records the roots and digests. Function handles below are
1.4.3 handles.

| Area | Change |
| --- | --- |
| Settings | **Hub.** The single YouTube settings page (`F818`) becomes a list laid out like YouTube's own Settings (measured on 21.47.483): bold white group headers (*Protection*, *Watching*, *More*), full-width dividers, and 54 dp rows with a white 24 dp YouTube outline icon and a 16 sp title. Statistics shows the total removed as a grey value. **Pages.** Each row opens its own full-screen page built from the existing section builders, in YouTube's own unmodified rows: Ads & promotions, SponsorBlock, Feed, Shorts, Player, Gestures, Downloads, Statistics and About. **Statistics page.** Laid out like YouTube's Time management: a headline, a 7-day bar chart in YouTube blue labelled Mon…Today, label/value rows, then *By type* and *SponsorBlock* groups. There are no cards, gradients or colored icons. |
| Statistics | Everything is local. The hide paths already count removals in an `AtomicLongArray`. Component replacements (`F330`, `F765`) now count a component key once per one-minute window (`StatsBindings.recent`, one `putIfAbsent` of a shared value; the timer clears it each minute), so re-binding the same shelf is not counted again. A single-thread timer, armed on the main thread by the first watch-page layout, flushes deltas once a minute (`StatsBindings.flushed`) into SharedPreferences, and opens no editor when nothing changed: totals per type, one bucket per day for the last 7 days, and a start date. **Reset** clears those keys only. There are no identifiers, history, account data or network calls. |
| Downloads | **Picker.** The module's player button (`F478`, in either download mode) opens a quality sheet. So does YouTube's own Download command (`F156`) where it used to hand the link to an external app, when a watch page is showing. The sheet is styled like YouTube's own More menu: floating, 12 dp corners, the menu background, a drag handle, then *Download quality* with the video title, one radio row per quality (label in white, container and size in grey), and icon + text actions. Qualities come from the VISIONOS player response's adaptive formats: H.264 up to 1080p, VP9 WebM above, and best M4A or Opus audio by size. **Save to phone** splits video and audio into 10 MB ranges that four workers fetch in parallel (4 tries each, 15/30 s timeouts); the job thread joins them in order and alone updates the notification. It then muxes video and audio with `MediaMuxer` (MP4 or WebM, no re-encode) into the app cache and copies the result into `Download/YouTube` through MediaStore in one sequential write. **Download in YouTube** (in-app mode only) uses the old offline path. **Download with another app** sends the same response's `hlsManifestUrl` (StreamingData field 5), with the title as `android.intent.extra.SUBJECT` and as `extra_filename`, which 1DM uses as the file name. It lists every quality with its audio group, and download managers fetch and merge it into one file with sound; the quality is picked in that app. The first installed of 1DM+, 1DM, 1DM Lite (each by its downloader activity), ADM Pro, ADM or FDM opens directly, checked with `PackageManager.resolveActivity`. Otherwise, or with **Always ask which app** on, the share sheet opens. Without a manifest the old share chain sends the watch link. YouTube no longer offers single-file progressive streams in this response, so a direct stream link would give video without sound. |
| Issue #24 | YouTube's decor global-layout listener (`F702`) now also sets `player_timely_shelf_view` to `GONE`. That frame only hosts `shopping_timely_shelf`, which the always-on component filter already empties. Its translucent rounded background stayed as an empty box at the bottom left in fullscreen. The id is resolved once per process (`ShelfBindings.id`) and the view is cached weakly (`ShelfBindings.view`), so a layout normally costs one `WeakReference.get`, `isAttachedToWindow` and `getVisibility`; a detached view falls back to one `findViewById`. It logs `Player timely shelf hidden`. |
| Carrier | It adds five static fields: `StatsBindings.flushed`, `StatsBindings.recent`, `DlBindings.pending`, `ShelfBindings.id` and `ShelfBindings.view`. |

Functions go from 885 to 915. New labels use English fallbacks, and the branding archive is unchanged.

The batch is generated output and is not maintained by hand. Every new string literal is non-empty, because an
empty JVM string constant makes `xaxc verify` exit 2 without a report
([MrxSiN/XAX#340](https://github.com/MrxSiN/XAX/issues/340)).

**EXECUTED** with XAX `f02b613` (ledger 0048, compiler SHA-256 `9f04325a…80d8`):
- the stage applies and `xaxc verify` exits 0;
- replaying it on the 1.4.3 store reproduces `d498f2d2…c437` byte for byte;
- reapplying it to the output is rejected (`WORKSPACE-EXPECTED-ROOT`).

Device checks: [evidence](../../../../evidence/settings_downloads_20261206/README.md).
