# Downloads in YouTube and Music

Each host's settings have **In-app downloads**, **External downloads** and **Export downloads** (since 1.4.0;
in YouTube on the Downloads page of the settings hub since 1.4.4). Both modes default off and use that host's own
preferences. They are independent of Hide ads. If both are enabled, external downloads take priority.
On a YouTube watch page, the module's Download button and YouTube's own Download action can open the
[quality sheet](#quality-picker-and-save-to-phone). In Music, use **Download** in a song's menu.
A matched song menu action uses the selected song
in either download mode. For the native Premium sheet command, the module reads the song ID from the
open menu. Direct offline upsell endpoints can carry the song ID in their own parameters.
On Music album pages, the header Download button uses the album's own playlist ID when Music
would open a Premium sheet. In-app downloads pass the album to Music's offline library. External
downloads pass the album's Music playlist link to the configured downloader or Android share sheet.

Download labels and guidance use English fallbacks. Physical checks and untested cases are recorded in the dated
evidence: [build 162](../evidence/downloads_20261117/README.md), [1DM and share sheet](../evidence/downloads_1dm_20261202/README.md),
[quality sheet](../evidence/settings_downloads_20261206/README.md),
[picker stream fallback](../evidence/download_picker_fallback_20261212/README.md),
[Music download fallback](../evidence/music_download_fallback_20261212/README.md),
[Music song menus](../evidence/music_menu_download_20261212/README.md),
[Music audio handoff](../evidence/music_download_transfers_20261213/README.md),
[Music download recovery](../evidence/music_download_recovery_20261213/README.md) and
[Music album downloads](../evidence/music_album_download_20261213/README.md).
Not yet run on a device: a forced Music iOS fallback, a controlled HTTP 403 retry, and an album link
reaching an external downloader past the share sheet. In-app Music transfers can still end in Music's
error state; tapping Download again resubmits them.

Enable In-app downloads to save the current player item using the host's offline library and
quality selection. YouTube has a download button beside its player controls and a current-video
action in settings. Music's matched native player download action uses the same path.
Matched download actions with an unambiguous video or playlist ID are converted to native ADD
commands. A matched Music song menu can route the download inside its serial command and preserve
the menu close action. Tapping Download again for a failed Music track resubmits it through
Music's save flow. The hook recognizes Music's failed state and ignores the stale saved-library
match for that call. Music manages the transfer and the offline entry. Removal, refresh, unrelated
purchases and other command containers retain their original behavior. Other playlist page coverage
varies by host.

Outside the quality sheet, external downloads send a canonical watch or playlist link as plain text to the first available
supported app: Seal, YTDLnis, NewPipe, 1DM+, 1DM, then 1DM Lite. When none of them takes the link,
Android's share sheet opens with it, so any other downloader can receive it. One package-manager query
per tap lists the apps that accept the link, and the highest-ranked listed app is chosen from that answer.
Turn on **Always ask which
app** (`external_downloads_chooser`, off by default) to skip the list and get the share sheet on every
tap. Install and configure a downloader separately. No account tokens, signed stream URLs or cookies
are passed to the downloader. On Android 11 and newer a listed app is only tried when the host can see
it; otherwise the share sheet is used.

In-app downloads offer every quality the video has, up to 4320p, including 50/60 fps and HDR streams:
the dialog lists only the heights the video's streams provide and the phone can play (a 4K60 video shows
2160p and 1440p above 1080p; on a Pixel 8 Pro an 8K video also stops at 2160p, as YouTube's own player does). YouTube's offline code already knows the 1440p, 2160p and 4320p offline types; the module adds
them to the format list (a fixed list decoded once per offlineability response, not rebuilt) and raises the 1080p limit YouTube passes to its offline quality controller,
only while In-app downloads is the active mode (restart the app after changing it). The host picks the
stream codec (AV1, VP9 or H.264) and audio itself. Large downloads need the space: 2160p60 is roughly
1 GB for five minutes. External downloads remain the way to get files outside the app.

Choose **Choose export folder** once in each app, grant access to a folder, then choose
**Export downloads**. Keep the app open until it finishes. **Cancel export** requests cooperative
cancellation. Completed files remain; owned temporary files and incomplete output documents are
removed on handled failure or cancellation. This increment has no foreground service or recovery
after process termination.

## Quality picker and Save to phone

<img src="images/download-picker.png" width="240" alt="Download quality picker">

The module's player Download button (either mode) opens a quality sheet, styled like YouTube's own More menu. So does YouTube's own Download button
when External downloads is on and a watch page is showing; elsewhere it keeps the external path.

- **Choices.** The picker reads the video's adaptive formats and offers H.264 MP4 up to
  1080p and VP9 WebM above it, highest first. Each video choice is paired with the largest M4A or Opus track, and
  "Audio only · M4A" is added last. Each line shows its size. If the VISIONOS lookup yields no usable choices, the
  picker tries a public iOS player request for the same video. For videos with multiple audio tracks, the picker
  accepts the original track without dynamic range compression. Ciphered, DRM, expired and unsupported streams
  are excluded.
- **Save to phone.** The download runs on a background thread with notification progress. Video and audio are
  split into HTTP range requests of at most 10 MB (googlevideo throttles larger single requests), and four
  workers fetch them in parallel into app cache files. Each range has up to 4 tries, backing off 0.7 s × try, with
  15 s connect and 30 s read timeouts. The job thread joins the ranges in order and alone updates the
  notification; a failed range stops the pool. `MediaMuxer` then copies the samples into one MP4 or WebM in the
  app cache without re-encoding, and one sequential copy writes it through MediaStore to
  `Download/YouTube/<title>.<ext>` (muxing straight into the MediaStore descriptor was the slowest step). The entry
  stays pending until the copy finishes and is deleted on failure; cache files are always removed. Tapping the
  "done" notification opens the file. On a Pixel 8 Pro over Wi-Fi, 1080p (84 MB) took 14.5–18.0 s, against
  22.1–23.0 s before. 2160p WebM (362 MB) took 67–71 s, against 66.6 s before, because there the network limits
  the download ([evidence](../evidence/settings_downloads_20261206/README.md)).
- **Download in YouTube** (shown in in-app mode) adds the video or track to the current app's offline library.
  If Music's current player response and VISIONOS lookup lack a usable stream, Music tries the public
  iOS response for the same track.
- **Download with another app** sends YouTube's HLS master playlist (`hlsManifestUrl`), not the watch-page link.
  The playlist lists every quality with its audio track, so download managers such as 1DM fetch and merge it into
  one file with sound; pick the quality in that app (1DM marks the merged entries *Experimental*). The first
  installed of 1DM+, 1DM, 1DM Lite, ADM Pro, ADM and FDM opens directly. Otherwise, or with **Always ask which app**
  on, the share sheet opens. A watch-page link fails in plain download managers ("The url returned a web page"),
  and YouTube no longer sends single-file streams with sound here, so a direct stream link would have no audio.
  The playlist is tied to this phone's IP address and expires after about six hours. The video title goes along
  as `extra_filename`, so 1DM names the file after it (`Me at the zoo.mp4`). FDM reads no name from the share
  intent, nor from the playlist link's path, and saves HLS downloads as `untitled.mp4`; use **Save to phone** for a
  titled file there.

Music selects **Audio only · M4A** by default when that option is available. The picker checks the
audio URL with a one-byte range request and tries the public iOS response if the first source fails
the check. With the audio row selected, **Download with another app** sends a verified, unexpired
audio URL to a download manager such as 1DM, with the track title and `.m4a` filename. The picker
can still hand off an available HLS playlist or the canonical Music watch link.

The sheet sends no account tokens or cookies.

## Architecture and bounds

All implementation is native XAX. The existing Brainfuck AND3 gate authorizes effects after XAX
validates settings, structural roles, identity, thread and freshness. Startup installers are guarded
independently. Twelve protocol checks run before download hooks are installed. Discovery uses
semantic anchors, signatures and relationships rather than host class names or version offsets.
Current player models, command routers, loggers and view roots are weakly referenced where retained.
The current-item action checks its displayed item again at click time.
Navigation invalidation runs on the main thread: a different valid video ID clears the binding,
while reopening the same validated video preserves it when the host reuses its player.

The host owns download scheduling, database state, playback and native quality selection. A
bounded off-main response hook marks suitable public streams offline eligible and supplies the
host's offline policy. Existing usable current-item streams are preferred. Public iOS and VISIONOS
requests obtain direct streams without forwarding account headers or cookies. HTTPS player requests
reject redirects, use four-second connection/read timeouts,
an eight-second read deadline and a four-MiB body limit. Expired, ciphered, DRM and unsupported
formats are rejected. The Cronet GET override applies only to eligible registered plain streams, including
the iOS fallback when used by Music;
it does not change arbitrary host traffic. See the [exact contract](../contracts/downloads_inputs.json).

Export reads the host's completed offline rows and existing cache key through host APIs. It does
not persist keys or log stream URLs. Only the supported cache encryption type is accepted; DRM
samples are rejected. The EXI2 index must pass its checksum and EOF validation. Cache spans must
be unique, contiguous and canonically inside the selected stream root. AES-CTR output uses the
cache's nonce and position rules, including unaligned spans. MediaExtractor validates tracks;
compatible audio/video pairs use MediaMuxer. Incompatible pairs export separately.

Each export is limited to 16 databases, 100 items, two streams per item, four GiB per stream and
one hour. Index limits are 64 MiB, 65,536 entries, 64 metadata fields per entry and one MiB per
metadata value. Copying uses a 64-KiB buffer. One job runs per host. SAF output is created with a
unique partial name and renamed only after closing successfully. Export never removes host downloads.

Private or restricted videos, paid content, unavailable streams, DRM, unsupported cache revisions,
other downloaders, background process survival and every future host version are outside the
verified scope. Public endpoint behavior can change independently of the app version.

## Reference

Behavior and protocol references were inspected at Morphe commit
[`31234a8465683a389bcfba25ad636fd1cd38fd02`](https://github.com/MorpheApp/morphe-patches/tree/31234a8465683a389bcfba25ad636fd1cd38fd02),
including the YouTube/Music Downloads patches, shared BaseInAppDownloadsPatch,
OfflineVideoExporter, offline/player-response schemas, visitor requests and activity command router.
The adaptation follows this repository's shared XAX/BF host architecture. No Morphe Java/Kotlin
implementation or patcher is packaged. Existing [Morphe terms](../LICENSES/Morphe-NOTICE.txt)
remain in source and APK resources.

The cache index checksum follows the primary
[ExoPlayer CachedContentIndex implementation](https://github.com/google/ExoPlayer/blob/r2.19.1/library/datasource/src/main/java/com/google/android/exoplayer2/upstream/cache/CachedContentIndex.java).
