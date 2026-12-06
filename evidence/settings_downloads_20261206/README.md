# Settings hub, statistics, download picker and issue #24, 2026-12-06

This is a development build from [this transaction](../../source/xax/transactions/settings-downloads-20261206/README.md)
([build record](build.json)), tested on a Pixel 8 Pro with Android 17, YouTube 21.47.483 and YouTube Music 9.47.52.
These are device runs, not emulator runs.

| Check | Result |
| --- | --- |
| The stage applies and `xaxc verify` exits 0 with XAX `f02b613`. Replay on the 1.4.3 store is byte-identical, and a stale replay is rejected. | EXECUTED |
| YouTube startup: every self-check passes, every hook installs, and no failure is logged ([log](youtube-startup-dev.log)). | EXECUTED |
| Music startup: every hook installs and no failure is logged ([log](music-startup-dev.log)). | EXECUTED |
| **Settings hub.** You → Settings → YouTube Hide Ads opens the hub: summary card, then Protection, Watching and More tiles. Ads & promotions, Player, Statistics and About each open as their own page, with segmented rows, red headers and working switches ([image](settings-first-build.png)). | EXECUTED |
| **Statistics.** The page shows the total, the last 7 days, the per-type bars and SponsorBlock "19 segments skipped · 9 min 15 s". | EXECUTED |
| **Picker.** With External downloads on, YouTube's own Download button opens the picker. On a 4K video it lists 2160p and 1440p WebM, 1080p to 144p MP4 and Audio only M4A, each with a size ([image](picker-first-build.png)). | EXECUTED |
| **720p.** Save to phone gives a 27.8 MB MP4 in `Download/YouTube`: 213 s, H.264 1280×720 plus AAC; the container parses with the expected tracks. | EXECUTED |
| **1080p.** Save to phone gives an 82 MB MP4 in 22.6 s: 12.6 s download and 10 s mux. | MEASURED |
| **2160p.** Save to phone gives a 362 MB WebM (VP9 + Opus) in about 60 s. | MEASURED |
| The picker's **In app** button (in-app mode), **Audio only** save, and **Other app** | NOT RUN |
| **Issue #24, before.** On the previous development build (no shelf fix), video `TwI3bRy7YdI` in landscape fullscreen, an empty translucent rounded box appears at the bottom left when `shopping_timely_shelf` is replaced. The view dump shows it is `app:id/player_timely_shelf_view` at 187,1128–1383,1308. | EXECUTED (reproduced) |
| **Issue #24, after.** The same video and frame show no box, with `Player timely shelf hidden` and `Component replaced: shopping_timely_shelf…` both logged. | EXECUTED |
| The reporter's own device (different phone and ROM) | NOT RUN |

The downloaded test files were deleted from the phone afterwards. Screenshots are cropped to remove the status bar
and video content.

## Second development build: settings in YouTube's own style

The first build's settings used cards, a red gradient and colored icon chips, which do not match current YouTube. This
build ([build record](build-2.json), store `71006f48…8c2f`, APK `20570b49…eb0c`) restyles them after YouTube's
own screens. The same phone was used.

| Check | Result |
| --- | --- |
| Reference: YouTube 21.47.483's You → Settings, Settings → General and Time management, captured on the phone | EXECUTED |
| The stage applies and `xaxc verify` exits 0. Replay on the 1.4.3 store is byte-identical, and a stale replay is rejected. | EXECUTED |
| YouTube startup: every self-check passes, every hook installs, and no failure is logged ([log](youtube-startup-dev-2.log)). | EXECUTED |
| **Hub.** Bold white Protection, Watching and More headers, dividers between groups, white outline icons, single-line titles, and "29 removed" beside Statistics ([image](../../docs/images/settings-pages.png)). | EXECUTED |
| **Pages.** Player, Ads & promotions and About open in YouTube's unmodified rows, with switches working. | EXECUTED |
| **Statistics.** Laid out like Time management: headline, blue 7-day bars (Mon…Today), Today, Last 7 days and total rows, By type, SponsorBlock "9 min 15 s", and Reset. | EXECUTED |
| Downloads and issue #24 code | Unchanged from the first build; not re-run on this build. |

## Third development build: download sheet and Download with another app

Reported: the picker did not look like YouTube, and Other app did not download. 1DM received
`https://www.youtube.com/watch?v=…` and showed "Error: The url returned a web page" (reproduced, EXECUTED). This build
([build record](build-3.json), store `35f77347…3bd7`, APK `4f461b0e…8586`) was tested on the same phone with 1DM installed.

| Check | Result |
| --- | --- |
| **Investigation.** The VISIONOS player response has 27 adaptive streams, no progressive (video with sound) streams, and an `hlsManifestUrl`. Its master playlist has video variants from 144p to 2160p, each pointing at an AAC audio group. A text share with two links reaches 1DM as the first link only. | EXECUTED |
| The stage applies and `xaxc verify` exits 0. Replay on the 1.4.3 store is byte-identical, and a stale replay is rejected. | EXECUTED |
| YouTube startup: every self-check passes, every hook installs, and no failure is logged ([log](youtube-startup-dev-3.log)). | EXECUTED |
| **Sheet.** ⋯ → Download opens a bottom sheet in YouTube's menu style: handle, *Download quality*, the title, 2160p WebM to 144p MP4 and Audio only with sizes, then Save to phone and Download with another app ([image](../../docs/images/download-picker.png)). | EXECUTED |
| **Another app, one tap.** 1DM's downloader opens directly (`cmp=idm.internet.download.manager/…UrlHandlerDownloader`) and lists every quality up to 3840×2160 from the playlist. | EXECUTED |
| **1DM file.** The 144p *Experimental* entry gives `256x144-Default-seg.mp4`: 4.05 MB, 213 s, VP9 video plus AAC audio. It was deleted afterwards. | EXECUTED |
| **First attempt.** An explicit component check with `Intent.resolveActivity` crashed YouTube (`ActivityNotFoundException` for the uninstalled 1DM+). It was fixed with `PackageManager.resolveActivity` before this build. | EXECUTED |
| **Save to phone: Audio only.** A 3.4 MB M4A in `Download/YouTube`. It was deleted afterwards. | EXECUTED |
| Download in YouTube (in-app mode), ADM, FDM, and the share-sheet fallback with **Always ask which app** on | NOT RUN |

1DM names the file after the playlist (`256x144-Default-seg`), not the video title. The share-sheet screenshot is
not kept because it shows personal contacts.
