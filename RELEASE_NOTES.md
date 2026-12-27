# YouTube Hide Ads v1.5.2

## What's new since 1.5.1

- **Background playback** works again on YouTube 21.51 (issue #34).
- **Compatibility & diagnostics** shows OK only when every hook a feature needs was installed. YouTube Music now has
  this page too, at the end of the module's settings.
- **Exclusive audio playback** works again on YouTube Music 9.51.
- **Reset to defaults** asks for confirmation before it clears your settings.
- DexKit updated to 2.3.1.

### Known issues

- OK on Compatibility & diagnostics means the feature's hooks were installed, not that it was tried in use.
- On YouTube 21.51, a video may not resume by itself after you close a Short opened over it. This was not tested.
- In-app YouTube Music downloads can still end in Music's error state; tapping Download again resubmits them.
- SponsorBlock, Return YouTube Dislike and DeArrow are YouTube only.
- Free Download Manager saves downloads from **Download with another app** as `untitled.mp4`.
- AdGuard and similar apps with a system HTTPS certificate stop SponsorBlock, dislikes, Audio/Video search and the
  update check from connecting. [Details](README.md#sponsorblock-or-update-check-never-connects).

### Verified

Pixel 8 Pro (development device) and Pixel 11 Pro (release validation device) with YouTube 21.51.370, YouTube Music
9.51.51, Android 17 and Vector: startup self-checks, and playback after Home and with the screen off in both apps.
[Release checks](evidence/release_1_5_2_20261227/README.md) ·
[background playback and diagnostics](evidence/background_diagnostics_20261227/README.md).

Other app versions, devices and 32-bit/x86 ABIs are not certified. The APK is arm64-v8a only.

### Version metadata

- Version name: `1.5.2`
- Android version code: `172`
- Package: `io.github.mrxsin.youtubehideads`
- Git tag: `v1.5.2`
- APK filename: `YouTubeHideAds-v1.5.2.apk`
- APK SHA-256: `11d1951e80be6d4eb9a898eb9f2c727afb09fde29d9a0ae8e40944ddd019f5df`
- Signing certificate SHA-256: `1218cf622afdf8ecec0d46b7a13b6377013d865ec7dc86303098a27a065e4c0f`

### Installing

Install the APK over 1.4.1 or newer; settings are kept in each app's data. Coming from 1.4.0 or older, uninstall
first (the signing key changed in 1.4.1), install, then enable the module again for YouTube and YouTube Music.

# YouTube Hide Ads v1.5.1

## What's new since 1.5.0

- **Downloads in YouTube.** Videos whose quality sheet was empty now list their choices: when the usual lookup has
  no usable formats, the module tries a public iOS player response (issue #31).
- **Downloads in YouTube Music.** **Download** in a song's menu and on an album page works in both download modes
  instead of opening the Premium sheet. The picker defaults to **Audio only · M4A**, and **Download with another app**
  hands a checked M4A link with the track title to apps such as 1DM. Tapping Download on a failed track retries it.
- **Premium promotions.** YouTube Premium shelves in the Home feed are hidden.
- **Fix.** The Music album download hook no longer depends on the menu hook.

### Known issues

- The Home feed Premium shelf removal follows Morphe's rule and a startup self-check. YouTube did not show the shelf
  again during testing, so removing a live one was not observed.
- In-app YouTube Music downloads can still end in Music's error state; tapping Download again resubmits them.
- Not tested on a phone: a forced iOS fallback in Music, a controlled HTTP 403 retry, and an album link reaching an
  external downloader past Android's share sheet.
- On YouTube 21.49 the Premium offer view no longer exists, so Compatibility & diagnostics shows Premium promotions
  as Not detected.
- SponsorBlock, Return YouTube Dislike and DeArrow are YouTube only.
- Free Download Manager saves downloads from **Download with another app** as `untitled.mp4`.
- AdGuard and similar apps with a system HTTPS certificate stop SponsorBlock, dislikes, Audio/Video search and the
  update check from connecting. [Details](README.md#sponsorblock-or-update-check-never-connects).

### Verified

Pixel 8 Pro (development device) and Pixel 11 Pro (release validation device) with YouTube 21.49, YouTube Music
9.50.51, Android 17 and Vector: all 18 startup self-checks, and issue #31's video in the quality sheet.
[Release checks](evidence/release_1_5_1_20261216/README.md) ·
[Premium shelf](evidence/premium_home_shelf_20261216/README.md) ·
[picker fallback](evidence/download_picker_fallback_20261212/README.md) ·
[Music downloads](evidence/music_download_recovery_20261213/README.md).

Other app versions, devices and 32-bit/x86 ABIs are not certified. The APK is arm64-v8a only.

### Version metadata

- Version name: `1.5.1`
- Android version code: `171`
- Package: `io.github.mrxsin.youtubehideads`
- Git tag: `v1.5.1`
- APK filename: `YouTubeHideAds-v1.5.1.apk`
- APK SHA-256: `55749e9c64957738ce8abd5a7f6e237e51b4d84d1a9ede50ecb508e40b25ecae`
- Signing certificate SHA-256: `1218cf622afdf8ecec0d46b7a13b6377013d865ec7dc86303098a27a065e4c0f`

### Installing

Install the APK over 1.4.1 or newer; settings are kept in each app's data. Coming from 1.4.0 or older, uninstall
first (the signing key changed in 1.4.1), install, then enable the module again for YouTube and YouTube Music.

# YouTube Hide Ads v1.5.0

## What's new since 1.4.4

- **Hide posts in Shorts.** A new switch on the Shorts page (off by default) removes community posts, such as `1/10`
  photo carousels, from the Shorts player.
- **Home feed.** **Hide posts** also removes swipeable photo carousel posts.
- **Fullscreen.** The empty shopping shelf box is hidden, and captions no longer leave room for it.
- **Gestures.** The brightness and volume indicators sit where they would on a 16:9 screen, clear of punch-hole
  cameras on taller phones.
- **Compatibility & diagnostics.** Working features read **OK**; a hook that was not seen reads **Not detected**.
  Settings entry and Background playback no longer show as missing while they work.
- **Translations.** Settings, player and caption options, statistics, downloads, update prompts, SponsorBlock
  messages and YouTube Music controls are now translated into all nine languages.
- **Faster.** Feed updates, the Shorts post check and swipe indicator updates do less work per call.

### Known issues

- Hide posts in Shorts recognizes a post by the community post ID YouTube puts in it; if YouTube changes that, posts
  show again and nothing else is affected.
- On YouTube 21.49 the Premium offer view no longer exists, so Compatibility & diagnostics shows Premium promotions
  as Not detected.
- SponsorBlock, Return YouTube Dislike and DeArrow are YouTube only.
- Free Download Manager saves downloads from **Download with another app** as `untitled.mp4`.
- AdGuard and similar apps with a system HTTPS certificate stop SponsorBlock, dislikes, Audio/Video search and the
  update check from connecting. [Details](README.md#sponsorblock-or-update-check-never-connects).

### Verified

Pixel 8 Pro (development device) with YouTube 21.47.483 and Pixel 11 Pro (release validation device) with YouTube
21.49.127, Android 17, Vector: startup checks, Home post filtering, Hide posts in Shorts on and off, the 16:9 swipe
indicators, and the diagnostics page. [Release checks](evidence/release_1_5_0_20261210/README.md) ·
[Shorts posts](evidence/shorts_posts_20261210/README.md) · [optimization](evidence/optimize_20261210/README.md).

Other app versions, devices and 32-bit/x86 ABIs are not certified. The APK is arm64-v8a only.

### Version metadata

- Version name: `1.5.0`
- Android version code: `170`
- Package: `io.github.mrxsin.youtubehideads`
- Git tag: `v1.5.0`
- APK filename: `YouTubeHideAds-v1.5.0.apk`
- APK SHA-256: `36c7065c2be2362b1531e307235b3ed53bfdba19ef0dc76a33248c45a724411e`
- Signing certificate SHA-256: `1218cf622afdf8ecec0d46b7a13b6377013d865ec7dc86303098a27a065e4c0f`

### Installing

Install the APK over 1.4.1 or newer; settings are kept in each app's data. Coming from 1.4.0 or older, uninstall
first (the signing key changed in 1.4.1), install, then enable the module again for YouTube and YouTube Music.

# YouTube Hide Ads v1.4.4

## What's new since 1.4.3

- **New settings.** The YouTube settings page now looks like YouTube's own Settings: outline icons, bold group headers
  and dividers. Each section opens its own page: Ads & promotions, SponsorBlock, Feed, Shorts, Player, Gestures,
  Downloads, Statistics and About.
- **Statistics.** A local page with the total removed, the last 7 days, removals by type and SponsorBlock time saved.
  It stays on the phone: no account data, watch history, video IDs or network calls. Reset is on the page.
- **Download quality sheet.** The player Download button, and YouTube's own Download button in external mode, open a
  sheet with 4K/1440p WebM, 1080p and below MP4, or Audio only, each with its size.
  - **Save to phone** downloads with notification progress and saves `Download/YouTube/<title>.mp4` without
    re-encoding (1080p, 84 MB: 14.5–18 s on a Pixel 8 Pro).
  - **Download with another app** sends YouTube's HLS playlist instead of the watch link, so 1DM and other download
    managers get the video with sound ([#22](https://github.com/MrxSiN/YouTubeHideAds/issues/22)). 1DM names the
    file after the video title.
- **Fixed:** an empty translucent box at the bottom left in fullscreen after a shopping shelf was hidden
  ([#24](https://github.com/MrxSiN/YouTubeHideAds/issues/24)).

### Known issues

- SponsorBlock, Return YouTube Dislike and DeArrow are YouTube only.
- Free Download Manager saves downloads from **Download with another app** as `untitled.mp4`: it takes no file name
  from other apps. Use **Save to phone** or 1DM for a titled file.
- Some videos uploaded in the last few days list no qualities in the sheet; Download with another app still works.
- Downloads: private, paid, DRM or restricted videos are not supported; an export stops if the app is closed.
- AdGuard and similar apps with a system HTTPS certificate stop SponsorBlock, dislikes, Audio/Video search and the
  update check from connecting. [Details](README.md#sponsorblock-or-update-check-never-connects).
- New strings are English only.

### Verified

Pixel 8 Pro, Android 17, Vector, YouTube 21.47.483 and YouTube Music 9.47.52, on development builds of the same code:
the settings pages and statistics, 720p, 1080p, 2160p and audio-only saves, 1DM (named after the title) and FDM
hand-offs, and the fullscreen box fix. This APK then installed as an update and passed YouTube and Music startup checks.
[Release checks](evidence/release_1_4_4_20261207/README.md) · [feature checks](evidence/settings_downloads_20261206/README.md).

Other app versions, devices and 32-bit/x86 ABIs are not certified. The APK is arm64-v8a only.

### Version metadata

- Version name: `1.4.4`
- Android version code: `169`
- Package: `io.github.mrxsin.youtubehideads`
- Git tag: `v1.4.4`
- APK filename: `YouTubeHideAds-v1.4.4.apk`
- APK SHA-256: `de1f60c9e78f53b358fb04df2e695a2190879a8afabe0c8e4b08d9720326314b`
- Signing certificate SHA-256: `1218cf622afdf8ecec0d46b7a13b6377013d865ec7dc86303098a27a065e4c0f`

### Installing

Install the APK over 1.4.1, 1.4.2 or 1.4.3; settings are kept in each app's data. Coming from 1.4.0 or older, uninstall
first (the signing key changed in 1.4.1), install, then enable the module again for YouTube and YouTube Music.

# YouTube Hide Ads v1.4.3

## What's new since 1.4.2

- **Downloads work again on LSPosed** when YouTube's code has an abstract method where the module expected a real one
  (`Cannot deoptimize abstract methods`, [#22](https://github.com/MrxSiN/YouTubeHideAds/issues/22)).
- **External downloads: 1DM+, 1DM and 1DM Lite** join Seal, YTDLnis and NewPipe. If none of them is installed,
  Android's share sheet opens so any downloader can take the link. New switch **Always ask which app** shows the share
  sheet on every tap.
- **In-app downloads above 1080p:** the quality dialog offers 1440p, 2160p and 4320p when the video has them,
  including 60 fps and HDR.
- Downloads do less work per tap and per video.

### Known issues

- SponsorBlock, Return YouTube Dislike and DeArrow are YouTube only.
- Downloads: private, paid, DRM or restricted videos are not supported; an export stops if the app is closed.
- In-app downloads list only the qualities the phone can play: on a Pixel 8 Pro an 8K video stops at 2160p, as
  YouTube's own player does. Higher qualities need the storage (2160p60 is roughly 1 GB for five minutes).
- AdGuard and similar apps with a system HTTPS certificate stop SponsorBlock, dislikes, Audio/Video search and the
  update check from connecting. [Details](README.md#sponsorblock-or-update-check-never-connects).
- New strings are English only.

### Verified

Pixel 8 Pro, Android 17, Vector, YouTube 21.47.483 and YouTube Music 9.47.52, on development builds of the same code:
the share sheet and 1DM received links, and a 2160p60 HDR video downloaded completely and played with the network
blocked. The original LSPosed 2.2.2 failure was not reproduced on this phone; the fix holds by construction. This
APK then installed as an update and passed YouTube and Music startup checks.
[Release checks](evidence/release_1_4_3_20261203/README.md) · [feature checks](evidence/downloads_1dm_20261202/README.md).

Other app versions, devices and 32-bit/x86 ABIs are not certified. The APK is arm64-v8a only.

### Version metadata

- Version name: `1.4.3`
- Android version code: `168`
- Package: `io.github.mrxsin.youtubehideads`
- Git tag: `v1.4.3`
- APK filename: `YouTubeHideAds-v1.4.3.apk`
- APK SHA-256: `8ba0d3ccfa8c568037199c36516ed14fa1207247695d9202fc179bf6b3373819`
- Signing certificate SHA-256: `1218cf622afdf8ecec0d46b7a13b6377013d865ec7dc86303098a27a065e4c0f`

### Installing

Install the APK over 1.4.1 or 1.4.2; settings are kept in each app's data. Coming from 1.4.0 or older, uninstall first
(the signing key changed in 1.4.1), install, then enable the module again for YouTube and YouTube Music.

# YouTube Hide Ads v1.4.2

## What's new since 1.4.1

- **YouTube 21.47: background playback works again**, including Made for Kids videos. YouTube changed the method the
  module used for its kids-policy check; the module now also recognizes the new one.
- **YouTube 21.47: in-app downloads work again.** YouTube removed the text the module used to find the saved-video
  response; the module now finds it another way.
- **YouTube Music settings:** the YouTube Hide Ads **Settings** entry lines up with Music's own settings rows, and it no
  longer disappears after you open another settings page and go back. The module's page in Music now uses Music's black
  background and row spacing.

### Known issues

- SponsorBlock, Return YouTube Dislike and DeArrow are YouTube only.
- Downloads: private, paid, DRM or restricted videos are not supported; an export stops if the app is closed.
- AdGuard and similar apps with a system HTTPS certificate stop SponsorBlock, dislikes, Audio/Video search and the
  update check from connecting. [Details](README.md#sponsorblock-or-update-check-never-connects).
- New strings are English only.

### Verified

Pixel 8 Pro, Android 17, Vector, YouTube 21.47.483 and YouTube Music 9.47.52, on development builds of the same code:
a regular and a Made for Kids video kept playing at Home and with the screen off, an in-app download saved completely,
and the Music settings entry stayed aligned after opening another page and going back. This APK then installed as an
update and passed YouTube and Music startup checks.
[Release checks](evidence/release_1_4_2_20261202/README.md) · [feature checks](evidence/youtube_2147_20261201/README.md).

Other app versions, devices and 32-bit/x86 ABIs are not certified. The APK is arm64-v8a only.

### Version metadata

- Version name: `1.4.2`
- Android version code: `167`
- Package: `io.github.mrxsin.youtubehideads`
- Git tag: `v1.4.2`
- APK filename: `YouTubeHideAds-v1.4.2.apk`
- APK SHA-256: `92e40f3eecaa5ca001e6bbbac49a519bd3dbf7adad3ab9b816b3c67db12d5ac3`
- Signing certificate SHA-256: `1218cf622afdf8ecec0d46b7a13b6377013d865ec7dc86303098a27a065e4c0f`

### Installing

Install the APK over 1.4.1; settings are kept in each app's data. Coming from 1.4.0 or older, uninstall first (the
signing key changed in 1.4.1), install, then enable the module again for YouTube and YouTube Music.

# YouTube Hide Ads v1.4.1

## What's new since 1.4.0

- **YouTube Music 9.47.52: background playback works again.** Music removed the value the module used to find its
  kids-policy check; the module now finds that check another way.
- **Music settings apply without a restart.** After you change a switch, Music's main screen is rebuilt once when you
  go back to it (for example, the Upgrade tab appears or disappears at once).

### New signing key: reinstall required

1.4.1 is signed with a new key (certificate SHA-256 `1218cf62…4c0f`, shared with TwitterHideAds). Android cannot
update 1.4.0 or older in place:

1. Uninstall YouTube Hide Ads.
2. Install this APK.
3. In Vector or LSPosed enable the module again for `com.google.android.youtube` and, for Music,
   `com.google.android.apps.youtube.music`, then force-stop and reopen the apps.

Your settings stay, because they are stored in YouTube and YouTube Music.

### Known issues

- SponsorBlock, Return YouTube Dislike and DeArrow are YouTube only.
- Downloads: private, paid, DRM or restricted videos are not supported; an export stops if the app is closed.
- AdGuard and similar apps with a system HTTPS certificate stop SponsorBlock, dislikes, Audio/Video search and the
  update check from connecting. [Details](README.md#sponsorblock-or-update-check-never-connects).
- New strings are English only.

### Verified

Pixel 8 Pro, Android 17, Vector, YouTube Music 9.47.52 and YouTube 21.45.88, on a development build of the same code
(versionCode 165): Music startup checks passed and every hook installed, a track kept playing at Home and with the
screen off, the Upgrade tab followed the Premium switch without a restart, and YouTube's startup self-checks passed.
This APK then installed as an update and passed YouTube and Music startup checks.
[Release checks](evidence/release_1_4_1_20261130/README.md) · [feature checks](evidence/music_947_20261130/README.md). The 1.4.1 version transactions change only version strings, the
update-check constant and the module record.

Other app versions, devices and 32-bit/x86 ABIs are not certified. The APK is arm64-v8a only.

### Version metadata

- Version name: `1.4.1`
- Android version code: `166`
- Package: `io.github.mrxsin.youtubehideads`
- Git tag: `v1.4.1`
- APK filename: `YouTubeHideAds-v1.4.1.apk`
- APK SHA-256: `3f513905ca239254ed96e82fb9298f4ee5fee1178a8d515e5628ed954e9a0398`
- Signing certificate SHA-256: `1218cf622afdf8ecec0d46b7a13b6377013d865ec7dc86303098a27a065e4c0f`

# YouTube Hide Ads v1.4.0

## What's new since 1.3.0

- **YouTube Music support** ([#5](https://github.com/MrxSiN/YouTubeHideAds/issues/5)). Add YouTube Music to the module's
  scope to get its own settings page (Account → Settings → YouTube Hide Ads) with:
  - ad hiding: audio/video ads, sponsored and Premium components, fullscreen promotions;
  - Premium promotions: Upgrade tab, Get Music Premium entries, membership upsell, promotion mealbar, welcome offer;
  - background playback (on by default);
  - exclusive audio playback (on by default) and an optional Audio/Video switch on the left half of the player pill.
- **Downloads in YouTube and YouTube Music**, off by default: in-app downloads with native quality selection, or
  hand-off to Seal, YTDLnis or NewPipe, plus export of completed downloads to a folder you choose.
- **YouTube Premium promotions:** the Premium button in the You-page header is removed too.
- **Fixed:** a crash inside the player progress hook at the start of every video, which skipped that moment's
  SponsorBlock and player work.
- **Faster:** no regex compiling or resource-name lookups on hot paths. While scrolling, the module's share of YouTube's
  CPU from its layout listener fell from about 1.3 % to 0.3 %, and in YouTube Music from about 1.9 % to 0.4 %.

### Known issues

- SponsorBlock, Return YouTube Dislike and DeArrow are YouTube only.
- In Music, restart the app after changing a switch.
- Downloads: private, paid, DRM or restricted videos are not supported; an export stops if the app is closed.
- AdGuard and similar apps with a system HTTPS certificate stop SponsorBlock, dislikes, Audio/Video search and the
  update check from connecting. [Details](README.md#sponsorblock-or-update-check-never-connects).
- New strings are English only.

### Verified

Pixel 8 Pro, Android 17, Vector 2.2, YouTube 21.45.88 and YouTube Music 9.46.51: this APK installed over 1.3.0, all
startup checks passed and every hook installed in both apps with 0 hook crashes, and a video ad was suppressed. The
same code (build 164) passed ad and component removal, SponsorBlock, the download button, the Music Audio/Video switch
and Music background playback after Home and screen off. Music Premium/welcome surfaces were not served during testing;
download save/export was verified by the development builds, not re-run on this APK.
[Release checks](evidence/release_1_4_0_20261118/README.md) · [Performance and feature checks](evidence/perf_20261118/README.md).

Other app versions, devices and 32-bit/x86 ABIs are not certified. The APK is arm64-v8a only.

### Version metadata

- Version name: `1.4.0`
- Android version code: `165`
- Package: `io.github.mrxsin.youtubehideads`
- Git tag: `v1.4.0`
- APK filename: `YouTubeHideAds-v1.4.0.apk`
- APK SHA-256: `a9a3ffc23217a35e7c0f0e1071cc9ce89fe60787d4fc10e9ec481ced3e8853a0`

### Installing

Install the APK over 1.3.0; settings are kept in each app's data. In Vector or LSPosed keep
`com.google.android.youtube` in scope and add `com.google.android.apps.youtube.music` for Music, then force-stop
and reopen the app. If you used a YouTube Hide Ads development package for Music, disable it first.

# YouTube Hide Ads v1.3.0

## What's new since 1.2.0

- **Works with YouTube 21.45.88.**
- **One settings page.** YouTube Hide Ads opens as a single page with sections (Ads & promotions, SponsorBlock,
  Player, Shorts, Feed & content, About) and inline settings.
- **New, all off or neutral by default:**
  - Default playback speed, separately for videos and Shorts.
  - Default video quality, separately for Wi-Fi, mobile data, Shorts and live streams.
  - Preferred caption languages, and an option to stop automatic captions.
  - Return YouTube Dislike (read only, no votes are sent).
  - Tap to seek, Loop video and a Speed button in the player's top bar.
  - Channel and keyword blacklist for feed, search, related items and optionally comments.
  - DeArrow thumbnails.
  - Remember live stream position.
- **Fullscreen live chat no longer changes the volume.** A drag on an open live chat, comments or description
  panel, or on the end-of-video More videos sheet, starts no brightness or volume swipe.
  ([#6](https://github.com/MrxSiN/YouTubeHideAds/issues/6))
- **Skip live Shorts works again** on YouTube 21.45.
- **Swipe pill moved:** brightness docks right and volume left, beside an open fullscreen panel.
- Startup installers are guarded one by one, so one failure no longer skips the rest.

### Known issues

- YouTube's speed menu still shows 1x after a default speed is applied.
- AdGuard and similar apps with a system HTTPS certificate stop SponsorBlock, Return YouTube Dislike and the update
  check from connecting (`NOT_ENOUGH_SCTS`). Exclude those hosts from HTTPS filtering.
  [Details](README.md#sponsorblock-or-update-check-never-connects).
- New strings are English only.

### Verified

Pixel 8 Pro, Android 17, Vector 2.2, YouTube 21.45.88: all 22 hooks installed at startup, the settings page,
default speed, speed button, blacklist, video quality on Wi-Fi and Shorts, captions, DeArrow thumbnails, SponsorBlock,
both swipes and the live chat drag, with 0 crashes. Return YouTube Dislike fetching was BLOCKED on the test phone by
HTTPS filtering; mobile-data quality, live streams and automatic-caption blocking were NOT RUN.
[Device checks and limits](evidence/release_1_3_0_20261114/README.md).

Other YouTube versions, devices and 32-bit/x86 ABIs are not certified. The APK is arm64-v8a only.

### Version metadata

- Version name: `1.3.0`
- Android version code: `157`
- Package: `io.github.mrxsin.youtubehideads`
- Git tag: `v1.3.0`
- APK filename: `YouTubeHideAds-v1.3.0.apk`
- APK SHA-256: `3d11356e56eba2e8e329b248b4eaa17903eb9f0db4e64281ea154df9cce70665`

### Installing

Install the APK over 1.2.0; settings are kept in YouTube's data. Keep `com.google.android.youtube` as
the only scope in Vector or LSPosed, then force-stop and reopen YouTube.

# YouTube Hide Ads v1.2.0

## What's new since 1.1.0

- **Works with YouTube 21.43.523.** Background playback and SponsorBlock skipping had stopped working
  after the YouTube update; both are back. ([#3](https://github.com/MrxSiN/YouTubeHideAds/issues/3))
- **Update check.** Once each time YouTube starts, the module asks GitHub whether a newer release
  exists and, if so, shows a YouTube-style dialog with **Update** (opens the release page) and
  **Later**. It is on by default; turn it off under **About → Check for updates**.
- **Report a problem.** **About → Compatibility & diagnostics → Report a problem** opens a new GitHub
  issue with the compatibility report already filled in. Nothing is sent until you submit it.
- **New name: YouTube Hide Ads**, matching the other modules. Settings, package and saved preferences
  are unchanged.
- The About page and compatibility report show the real version again (1.1.0 showed `1.1.0 (132)`).
- SponsorBlock request failures are now logged with their cause.

### Known issue: HTTPS filtering apps

AdGuard and similar apps, when their certificate is installed as a system certificate, stop
SponsorBlock and the update check from connecting (`NOT_ENOUGH_SCTS` in the log). Exclude
`sponsor.ajay.app` and `github.com` from HTTPS filtering. [Details](README.md#sponsorblock-or-update-check-never-connects).

### Verified

Pixel 8 Pro, Android 17, Vector 2.2 (libxposed API 102), YouTube 21.43.523: every startup self-check
passes and every hook installs; background playback continued after Home and with the screen off for a
video opened from a link; original audio was selected on a multi-language video; the update dialog and
both buttons, the switch and the prefilled issue were checked. [Device checks and limits](evidence/release_1_2_0_20261030/README.md).

Other YouTube versions, devices and 32-bit/x86 ABIs are not certified. The APK is arm64-v8a only.

### Version metadata

- Version name: `1.2.0`
- Android version code: `155`
- Package: `io.github.mrxsin.youtubehideads`
- Git tag: `v1.2.0`
- APK filename: `YouTubeHideAds-v1.2.0.apk`
- APK SHA-256: `d984de2fda0ca0e29d1b98823142915f6a54403f9d12a86f687c7950661e6d0d`

### Installing

Install the APK over 1.1.0; settings are kept in YouTube's data. Keep `com.google.android.youtube` as
the only scope in Vector or LSPosed, then force-stop and reopen YouTube.

# YouTube Hide Ads v1.1.0

## What's new since 1.0.0

- **Background playback**, including Made for Kids videos and videos opened from a link. It has its
  own switch under Player and does not depend on Hide ads or SponsorBlock. Restart YouTube after
  changing it.
- **A YouTubeHideAds section** above Account in YouTube Settings, YouTube-style module pages and a
  **Compatibility & diagnostics** page with a copyable report.
- **SponsorBlock**: a player icon beside autoplay with a floating menu like YouTube's own, ten category
  modes and colors with a visual picker, manual skip/undo, segment preview, submission and voting,
  channel exclusions, statistics, settings transfer, bounded retry and a cross-video cache.
- **Shorts**: hide ten individual buttons and panels, and skip live Shorts. Both are off by default.
- **Swipe controls** shown as a pill with YouTube's brightness or volume icon, a level and the value.
- **Nine more languages**, following YouTube's language: 简体中文, 繁體中文, Español, Português,
  Русский, 日本語, 한국어, Bahasa Indonesia and Bahasa Melayu.
- **Lighter and faster.** The Brainfuck bridge used to reopen the module APK on every policy call,
  which was about 23 % of YouTube's CPU while scrolling and playing; it is now under 0.1 %. DexKit
  results are cached per YouTube build, so after the first launch YouTube shows its first screen about
  0.35 s sooner.

### Verified

Pixel 8 Pro, Android 17, Vector 2.2 (libxposed API 102), YouTube 21.42.243: all 11 startup self-check
suites pass and every hook installs, with or without the DexKit cache. Ads and sponsored Shorts were
removed, SponsorBlock lookups and original audio worked, and background playback continued from the
feed and from a link (Home and screen off) and stopped when its switch was off.
[Device checks and limits](evidence/device_perf_20261028/README.md).

Other YouTube versions, devices and 32-bit/x86 ABIs are not certified. The APK is arm64-v8a only.

### Version metadata

- Version name: `1.1.0`
- Android version code: `153`
- Package: `io.github.mrxsin.youtubehideads`
- Git tag: `v1.1.0`
- APK filename: `YouTubeHideAds-v1.1.0.apk`
- APK SHA-256: `80029979ada6a92fe1805994f9abe45cc4a4a898027a971adc2e8d297ac66060`

### Installing

Install the APK over 1.0.0; settings are kept in YouTube's data. Keep `com.google.android.youtube` as
the only scope in Vector or LSPosed, then force-stop and reopen YouTube.

# YouTube Hide Ads v1.0.0

## First public release

Removes YouTube ads and unwanted feed content, skips SponsorBlock segments, and adds fullscreen brightness/volume swipes and original-audio selection. Policy decisions are compiled Brainfuck; the host is a single XAX semantic store.

### Features

- Video, feed/search and shopping ads; sponsored Shorts removed before the pager is built.
- Premium, fullscreen and engagement-panel promotions.
- SponsorBlock: privacy-preserving hash-prefix lookup, guarded seeks; sponsor and self-promotion on by default.
- Playables, preview videos, Explore more topics and posts hidden by default; feed Shorts optional.
- Optional AI-channel filters (high and medium confidence AiSList lists).
- Fullscreen swipes: left edge brightness, right edge media volume.
- Prefers the original audio track on multi-language videos.
- Settings under **YouTube → You → Settings → YouTubeHideAds**.

### Changed since the last development build

- New package `io.github.mrxsin.youtubehideads` (was `org.youtubehideads.module`).
- Seven identical gate libraries merged into one `liband3.so`. The APK has 11 native libraries instead of 17 and is about 97 KB smaller. Behavior is unchanged.

### Verified

- Pixel 8 Pro, Android 17, YouTube 21.41.525, Vector 2.2 (libxposed API 102): all 531 startup self-checks pass and every hook installs. The installed APK matches the published SHA-256.
- Per-feature off/on UI checks were last run on development build 77 with the same policy bytes.

Other YouTube versions, devices and 32-bit/x86 ABIs are not certified. The APK is arm64-v8a only.

### Version metadata

- Version name: `1.0.0`
- Android version code: `100`
- Package: `io.github.mrxsin.youtubehideads`
- Git tag: `v1.0.0`
- APK filename: `YouTubeHideAds-v1.0.0.apk`
- APK SHA-256: `0c57a68a23baafc5a8b619bee3057ef7785c7d866853ebd45c4c81baa69ceb2b`

### Installing

Install the APK, enable **YouTubeHideAds** in Vector or LSPosed with `com.google.android.youtube` as the only scope, then force-stop and reopen YouTube. If a development build (`org.youtubehideads.module`) is installed, uninstall it first. Your settings are kept in YouTube's data.
