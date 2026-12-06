# Settings hub, statistics, download picker and issue #24, 2026-12-06

This is a development build from [this transaction](../../source/xax/transactions/settings-downloads-20261206/README.md)
([build record](build.json)), tested on a Pixel 8 Pro with Android 17, YouTube 21.47.483 and YouTube Music 9.47.52.
These are device runs, not emulator runs.

| Check | Result |
| --- | --- |
| The stage applies and `xaxc verify` exits 0 with XAX `f02b613`. Replay on the 1.4.3 store is byte-identical, and a stale replay is rejected. | EXECUTED |
| YouTube startup: every self-check passes, every hook installs, and no failure is logged ([log](youtube-startup-dev.log)). | EXECUTED |
| Music startup: every hook installs and no failure is logged ([log](music-startup-dev.log)). | EXECUTED |
| **Settings hub.** You → Settings → YouTube Hide Ads opens the hub: summary card, then Protection, Watching and More tiles. Ads & promotions, Player, Statistics and About each open as their own page, with segmented rows, red headers and working switches ([image](../../docs/images/settings-pages.png)). | EXECUTED |
| **Statistics.** The page shows the total, the last 7 days, the per-type bars and SponsorBlock "19 segments skipped · 9 min 15 s". | EXECUTED |
| **Picker.** With External downloads on, YouTube's own Download button opens the picker. On a 4K video it lists 2160p and 1440p WebM, 1080p to 144p MP4 and Audio only M4A, each with a size ([image](../../docs/images/download-picker.png)). | EXECUTED |
| **720p.** Save to phone gives a 27.8 MB MP4 in `Download/YouTube`: 213 s, H.264 1280×720 plus AAC; the container parses with the expected tracks. | EXECUTED |
| **1080p.** Save to phone gives an 82 MB MP4 in 22.6 s: 12.6 s download and 10 s mux. | MEASURED |
| **2160p.** Save to phone gives a 362 MB WebM (VP9 + Opus) in about 60 s. | MEASURED |
| The picker's **In app** button (in-app mode), **Audio only** save, and **Other app** | NOT RUN |
| **Issue #24, before.** On the previous development build (no shelf fix), video `TwI3bRy7YdI` in landscape fullscreen, an empty translucent rounded box appears at the bottom left when `shopping_timely_shelf` is replaced. The view dump shows it is `app:id/player_timely_shelf_view` at 187,1128–1383,1308. | EXECUTED (reproduced) |
| **Issue #24, after.** The same video and frame show no box, with `Player timely shelf hidden` and `Component replaced: shopping_timely_shelf…` both logged. | EXECUTED |
| The reporter's own device (different phone and ROM) | NOT RUN |

The downloaded test files were deleted from the phone afterwards. Screenshots are cropped to remove the status bar
and video content.
