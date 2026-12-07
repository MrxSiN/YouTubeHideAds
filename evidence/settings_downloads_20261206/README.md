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


## Fourth development build: optimization pass

This build ([build record](build-4.json), store `09cd2868…0f0b`, APK `1d18f364…f836`) optimizes the code added in
this branch. It was tested on the same phone over the same Wi-Fi. For the A/B runs the third build was rebuilt from
its store; the rebuild reproduced its APK SHA-256 `4f461b0e…8586`. Both builds downloaded the same video,
`dQw4w9WgXcQ` (213 s), and each time is from the Save tap to the `saved to Download/YouTube` log line.

| Check | Result |
| --- | --- |
| The stage applies and `xaxc verify` exits 0. Replay on the 1.4.3 store is byte-identical, and a stale replay is rejected. | EXECUTED |
| YouTube startup: every self-check passes, every hook installs, and no failure is logged ([log](youtube-startup-dev-4.log)). | EXECUTED |
| **Issue #24.** Video `TwI3bRy7YdI` in landscape fullscreen shows no box, and `Player timely shelf hidden` is logged once, with the cached id and view. | EXECUTED |
| **1080p MP4 (84,396,135 bytes).** Third build: 23.0 s and 22.1 s. This build: 14.5, 15.1, 15.6 and 18.0 s. Where it was logged, the download took 7.8 and 11.6 s, and the mux plus copy took 7.3 and 6.4 s. | MEASURED |
| **1080p file.** Same byte size as the third build. The boxes parse as `ftyp`, `free`, `mdat` and `moov`, with a 213.09 s duration, an `avc1` video track and an `mp4a` sound track. | EXECUTED |
| **2160p WebM (362,046,874 bytes).** Third build: 66.6 s. This build: 67.1 and 71.1 s; in the second run the download took 47.0 s and the mux plus copy 24.1 s. The network limits this size, so there is no measurable gain. | MEASURED |
| **Audio only.** A 3,449,447-byte M4A in 1.5 s. | EXECUTED |
| **Statistics without opening the settings.** YouTube was force-stopped and the settings were not opened. After the feed was scrolled and a video watched for 70 s, the persisted totals rose from 117 to 130 (video ads) and from 98 to 112 (feed) (read with root from the module's preferences file). | EXECUTED |
| **New uploads.** `TwI3bRy7YdI` and `19AtPWz66ug` (3–4 days old) list no qualities, on this build and on the rebuilt third build alike; older videos list 3 to 9. Download with another app is still offered. It is not caused by this pass. | EXECUTED |
| The 1DM handoff, Download in YouTube, ADM and FDM (code unchanged in this pass) | NOT RUN |

The first try of this build failed after the ranges were fetched, because `ExecutorService.shutdown` was called as a
virtual method (`IncompatibleClassChangeError`). It was fixed before the runs above. The test files were deleted
afterwards. No screenshots were kept.


## Fifth development build: file names for other apps, 2026-12-07

This build ([build record](build-5.json), store `d498f2d2…c437`, APK `dc8f20d7…a723`) adds the video title as
`extra_filename` to **Download with another app**. Same phone, YouTube 21.47.483, 1DM and FDM 6.36.0.7132.

| Check | Result |
| --- | --- |
| The stage applies and `xaxc verify` exits 0. Replay on the 1.4.3 store is byte-identical, and a stale replay is rejected (`WORKSPACE-EXPECTED-ROOT`). Before the edit, the generator reproduced the fourth build's batch and store byte for byte. | EXECUTED |
| **FDM, fourth build.** 1DM was uninstalled, so FDM opened (after Android asked FDM or FDM Browser). A 1-hour video downloaded as `untitled.mp4`, 321,410,216 bytes, 3600.0 s, `avc1` 1920×1080 and `mp4a`. | EXECUTED |
| **FDM file name.** Sent straight to `SendActivity` over adb: `android.intent.extra.TITLE`, `android.intent.extra.SUBJECT`, `title`, `filename` and a `#name` fragment are ignored (a direct file gets its name from the URL path). A title line before the link is "Invalid parameter". A real YouTube playlist link with the title as its last path segment still returns the playlist (HTTP 200), but FDM names it `untitled.mp4`. FDM gives senders no way to set a name for HLS. | EXECUTED |
| **1DM extras.** Sent to `UrlHandlerDownloader` with a real playlist link: `extra_filename` and `com.android.extra.filename` set the name, and 1DM removes `:` and `/`; `extra_title` does not. | EXECUTED |
| **1DM, this build.** "Me at the zoo" → Download → Download with another app: 1DM lists every quality as `Me at the zoo.mp4`, and the saved file is `Download/1DM/Videos/Me at the zoo.mp4` (444,915 bytes, 18.9 s, `avc1` 320×240 and `mp4a`). | EXECUTED |
| ADM and the share-sheet path with this build | NOT RUN |

The test downloads were left on the phone for the owner to delete. The playlist link was read with root from FDM's own log and is
not kept. No screenshots were kept.
