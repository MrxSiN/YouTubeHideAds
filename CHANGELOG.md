# Changelog

## 1.5.2 — 2026-12-27 (versionCode 172)

- **Background playback** works again on YouTube 21.51 (issue #34).
- **Compatibility & diagnostics** shows OK only when every hook a feature needs was installed. YouTube Music now has this
  page too, at the end of the module's settings.
- **Exclusive audio playback** works again on YouTube Music 9.51.
- **Reset to defaults** asks for confirmation before it clears your settings.
- DexKit updated to 2.3.1.
- [Fix transactions](source/xax/transactions/background-diagnostics-20261227/README.md) ·
  [release transactions](source/xax/transactions/release-1.5.2/README.md) · [fix evidence](evidence/background_diagnostics_20261227/README.md) · [release checks](evidence/release_1_5_2_20261227/README.md).

## 1.5.1 — 2026-12-16 (versionCode 171)

- **Downloads in YouTube:** when the usual stream lookup has no usable formats, the quality sheet tries a public iOS
  player response, so videos that showed no choices now list them (issue #31). Videos with several audio tracks use
  the original track. [Transaction](source/xax/transactions/download-picker-fallback-20261212/README.md).
- **Downloads in YouTube Music:** **Download** in a song's menu and the album page's Download button download instead
  of opening the Premium sheet, in either download mode. The picker defaults to **Audio only · M4A**, checks the link
  first, and **Download with another app** hands a verified M4A with the track title to apps such as 1DM. Tapping
  Download on a failed track submits it again, and the Premium badge is gone from the Download menu row.
  [Fallback](source/xax/transactions/music-download-fallback-20261212/README.md) ·
  [song menus](source/xax/transactions/music-menu-download-20261212/README.md) ·
  [audio checks](source/xax/transactions/music-download-transfers-20261213/README.md) ·
  [recovery](source/xax/transactions/music-download-recovery-20261213/README.md) ·
  [albums](source/xax/transactions/music-album-download-20261213/README.md).
- **Premium promotions:** YouTube Premium shelves in the Home feed, such as "Download, watch offline, and game on with
  YouTube Premium", are hidden. [Transaction](source/xax/transactions/premium-home-shelf-20261216/README.md).
- **Fix:** the Music album download hook installs even when Music's menu hook can't be found.
  [Transaction](source/xax/transactions/review-fixes-20261216/README.md).
- [Release transactions](source/xax/transactions/release-1.5.1/README.md) ·
  [evidence](evidence/release_1_5_1_20261216/README.md).

## 1.5.0 — 2026-12-10 (versionCode 170)

- **New: Hide posts in Shorts** (Shorts page, off by default) removes community posts, such as `1/10` photo
  carousels, from the Shorts player before they reach the pager.
- **Home feed:** **Hide posts** also removes swipeable photo carousel posts.
  [Transaction](source/xax/transactions/feed-photo-posts-20261208/README.md).
- **Fullscreen:** the empty shopping shelf box is hidden, and captions no longer leave room for it.
  [Shelf](source/xax/transactions/landscape-commission-20261207/README.md) ·
  [captions](source/xax/transactions/landscape-caption-insets-20261208/README.md).
- **Translations:** settings, player and caption options, statistics, downloads, update prompts, SponsorBlock
  messages and YouTube Music controls are translated into all nine languages.
  [Transactions](source/xax/transactions/localization-20261208/README.md) ·
  [ported onto this release](source/xax/transactions/release-1.5.0/README.md).
- **Compatibility & diagnostics:** a working feature now reads **OK** instead of "Compatible", and one whose hook
  has not been seen reads **Not detected** instead of "Not available on this YouTube version". The section is
  **Feature status**. **Settings entry** and **Background playback** read the lines this build actually logs at
  startup, so they no longer show as Not detected while working.
- **Gestures:** the brightness and volume indicators are placed as if the screen were 16:9, so on taller phones
  they no longer sit at the screen edge next to the punch-hole camera.
- **Faster:** a Home feed update no longer copies the incoming list unless a post is in it, and a feed row no
  longer builds a string before its first check. Hide posts in Shorts looks up its serializer once per process,
  and the swipe indicators no longer request a layout on every finger move.
  [Optimization](source/xax/transactions/optimize-20261210/README.md) · [evidence](evidence/optimize_20261210/README.md).
- [Transaction](source/xax/transactions/shorts-posts-20261210/README.md) ·
  [evidence](evidence/shorts_posts_20261210/README.md).

## 1.4.4 — 2026-12-07 (versionCode 169)

- **Settings:** the YouTube settings page now looks like YouTube's own Settings: white outline icons, bold group
  headers and dividers. Each section opens its own page in YouTube's native rows: Ads & promotions, SponsorBlock,
  Feed, Shorts, Player, Gestures, Downloads, Statistics and About.
- **Statistics:** a local dashboard laid out like YouTube's Time management, with the total removed, the last 7 days, removals by type and SponsorBlock time
  saved. Counters are aggregated in memory, a repeated component counts once per one-minute window, and totals are
  written at most once a minute, only when something changed. Counting and saving start with the first watch-page
  layout, so totals persist even if the settings are never opened. It keeps no account data, watch history or video IDs, and makes no network calls. Reset is
  on the page.
- **Downloads:** the player Download button, and YouTube's own Download button in external mode, open a quality
  sheet styled like YouTube's own menus: 4K/1440p WebM, 1080p and below MP4, or Audio only, each with its size. **Save to phone** downloads 10 MB
  ranges on four parallel workers with notification progress, and muxes into `Download/YouTube` without
  re-encoding (1080p: 84 MB in 14.5–18 s on a Pixel 8 Pro, down from 22–23 s). **Download with another app** now sends YouTube's HLS playlist instead of the
  watch link, so 1DM and other download managers get the video with sound (1DM no longer fails with "The url
  returned a web page") ([#22](https://github.com/MrxSiN/YouTubeHideAds/issues/22)). 1DM names the file after
  the video title. FDM still saves it as `untitled.mp4`, because it takes no file name from other apps.
- **Fixed:** an empty translucent box at the bottom left in fullscreen after a shopping shelf was hidden
  ([#24](https://github.com/MrxSiN/YouTubeHideAds/issues/24)).
- [Transaction](source/xax/transactions/settings-downloads-20261206/README.md) ·
  [version transactions](source/xax/transactions/release-1.4.4/README.md) ·
  [evidence](evidence/settings_downloads_20261206/README.md) · [release checks](evidence/release_1_4_4_20261207/README.md).

## 1.4.3 — 2026-12-03 (versionCode 168)

- Downloads no longer stop at startup on LSPosed when a hooked method's caller is abstract
  (`Cannot deoptimize abstract methods: UrlRequest$Builder.build()`, [#22](https://github.com/MrxSiN/YouTubeHideAds/issues/22)).
  The shared caller-deoptimization helper now skips abstract and native callers.
- External downloads: 1DM+, 1DM and 1DM Lite join Seal, YTDLnis and NewPipe. When no listed app takes the
  link, Android's share sheet opens instead of an install hint. New switch **Always ask which app** opens the
  share sheet on every tap.
- In-app downloads are no longer capped at 1080p: the quality dialog offers 1440p, 2160p and 4320p when the video
  has them (including 60 fps and HDR), and only the qualities the video has.
- Lower download cost: external downloads make one package-manager query per tap instead of up to six, and
  the in-app quality list is one stored constant instead of being rebuilt (about 40 calls) on every
  offlineability response. Application DEX 356 bytes smaller than the first 1440p-4320p build.
- Toolchains: BBC pin moves to `61c5c4d`; XAX `f02b613` and XAX-MCP `543ac3c` are still latest.
- [Transactions](source/xax/transactions/downloads-1dm-20261202/README.md) ·
  [version transactions](source/xax/transactions/release-1.4.3/README.md) ·
  [evidence](evidence/downloads_1dm_20261202/README.md) · [release checks](evidence/release_1_4_3_20261203/README.md).

## 1.4.2 — 2026-12-02 (versionCode 167)

- YouTube 21.47.483: background playback (kids-policy controller now `void(int, boolean, boolean, boolean, ref)`) and
  in-app downloads (offline player-response anchor string removed) resolve again through a second fingerprint that
  runs only when the first is not unique.
- YouTube Music: the Settings entry uses Music's own row layout and is attached again whenever Music recreates its
  root settings page; the module page uses a black background and Music's 24 dp row inset.
- Dead discovery work and an unreachable color fallback removed; DEX 312 bytes smaller.
- Toolchains: XAX `f02b613` (ledger 0048), BBC `ff47c76`, XAX-MCP `543ac3c`.
- [Transactions](source/xax/transactions/youtube-21.47-20261201/README.md) ·
  [version transactions](source/xax/transactions/release-1.4.2/README.md) ·
  [evidence](evidence/youtube_2147_20261201/README.md) · [release checks](evidence/release_1_4_2_20261202/README.md).

## 1.4.1 — 2026-11-30 (versionCode 166)

- Music 9.47.52: background playback works again. The kids-policy lookup no longer needs the
  experiment number Music removed; it now matches the method that calls `WatchWhileLayout`.
- Music settings apply without restarting Music. After a switch changes, Music's main screen is
  rebuilt once when you return to it (for example, the Upgrade tab appears or disappears at once).
- **New signing key.** Releases are now signed with the key shared with TwitterHideAds
  (`1218cf62…`). Android cannot update 1.4.0 or older in place: uninstall the module, install the
  new APK, then enable it again in Vector for YouTube and YouTube Music. Your settings stay, because
  they are stored in YouTube and YouTube Music.
- Version strings, the update-check version (1004001) and the branding archive move to 1.4.1 through seven
  [version transactions](source/xax/transactions/release-1.4.1/README.md).
- [Evidence](evidence/music_947_20261130/README.md).

## 1.4.0 — 2026-11-18 (versionCode 165)

Release of development builds 158-164: YouTube Music support (ads, Premium promotions, background playback,
exclusive audio, Audio/Video switch), downloads and export in both apps, the YouTube Premium header, the
progress-hook crash fix and the hot-path performance work. Version strings, the update-check version and the
branding archive move to 1.4.0. [Release checks](evidence/release_1_4_0_20261118/README.md).

## Development build 164 (1.3.0, unreleased) — 2026-11-18

- Fix the player progress hook throwing `NullPointerException: null receiver` when YouTube reports
  progress before the player response exists. It happened 1-2 times per video open; each one made
  Vector log a stack trace and skip that tick's work.
- Stop compiling regular expressions per feed component and per player-state call; results unchanged.
- Resolve the player button container once per process, shared by the download, speed and
  SponsorBlock buttons, instead of on every layout pass (about 1 % of YouTube's CPU while scrolling).
- Music: find the Audio/Video pill with two resource lookups per tap instead of two per visible
  view, and skip the ad gate's native call when no ad marker matched.
- Build with the latest XAX (`fa6d2ed`, ledger 0036 seed). [Evidence](evidence/perf_20261118/README.md).

## Development build 163 (1.3.0, unreleased) — 2026-11-18

- Add **Exclusive audio playback** to Music, on by default, with a scoped external-controller
  restriction override and independent BF authorization.
- Add **Enable Audio/Video switch**, off by default. Tap the left half of the native player pill
  to find a matching song or music video and switch through Music's native queue.
- Verify counterpart type, title and publisher; guard jobs against stale tracks and paused
  Activities, and limit rollback to newly inserted queue items. [Design and limits](docs/MUSIC_AUDIO_PLAYBACK.md).
- [Native replay, APK identities and device evidence](evidence/music_audio_20261118/README.md).

## Development build 162 (1.3.0, unreleased) — 2026-11-17

- Extend YouTube Premium promotion removal to the You-page header and typed promotion thumbnails.
- Add independent, default-off in-app and external download modes to YouTube and Music, with
  current-item actions, native offline quality selection and external downloader guidance.
- Add folder selection, completed-download export and cooperative cancellation using the shared
  XAX/BF host architecture. [Scope and bounds](docs/DOWNLOADS.md).
- [Native replay, artifact identities and scoped physical-device evidence](evidence/downloads_20261117/README.md).

## Development build 161 (1.3.0, unreleased) — 2026-11-17

- Add native Music welcome-offer cancellation under **Premium promotions**, using structural
  discovery, runtime layout identity and the existing Brainfuck authorization.
- Use the matched native cancel action after view attachment; preserve disabled settings,
  excluded education layouts and candidates without a matching layout identity.
- [Build and scoped execution evidence](evidence/music_welcome_20261117/README.md).

## Development build 160 (1.3.0, unreleased) — 2026-11-16

- Extend Music's **Premium promotions** switch to the Upgrade tab, Get Music Premium account
  entry, membership label and reference promotion mealbar. Restart Music after changing it.
- Reuse shared settings, BF authorization and native XAX discovery/hook architecture.
  [Scope and limits](docs/MUSIC_PREMIUM_PROMOTIONS.md) include the separate unsupported
  audio/video-switch trial dialog; this does not unlock paid entitlements.
- [Build and physical-device evidence](evidence/music_premium_20261116/README.md).

## Development build 159 (1.3.0, unreleased) — 2026-11-16

- Add **Background playback** to YouTube Music's shared settings page under Player controls,
  default on and independent of Hide ads. Restart Music after changing it.
- Use native XAX structural eligibility/kids-policy hooks with the existing Brainfuck authorization
  gate and unchanged native inputs. Music keeps control of playback and media controls.
- [Build and physical-device checks](evidence/music_background_20261116/README.md) record Music
  9.45.51 acceptance, YouTube regression, separate development signing and untested cases.

## 1.3.0 — 2026-11-14 (versionCode 157)

Collects development builds 156 and 157, listed below, and supports YouTube 21.45.88.

### Development build 157 (1.3.0) — 2026-11-14

- **One settings page.** YouTube Hide Ads now opens as a single page with sections (Ads & promotions, SponsorBlock,
  Player, Shorts, Feed & content, About). Feature settings are inline; only Captions, SponsorBlock and Shorts
  components keep sub-pages.
- **Swipe pill moved.** Brightness docks at the right edge and volume at the left. With a fullscreen panel open,
  the pill docks beside the panel.
- **Default playback speed** (Player, YouTube default): separate speeds for videos and Shorts, 0.25x to 2x,
  applied once per playback. A manual change is kept. Live streams are left alone.
- **Default video quality** (Player, Auto): the highest quality not above a limit, set separately for Wi-Fi and
  Ethernet, mobile data, Shorts and live streams.
- **Captions** (Player, off): ordered preferred caption languages and an option to stop automatic captions.
  Bilingual captions are not built.
- **Return YouTube Dislike** (Player, off): dislike count, or percentage, under the dislike button on the watch page.
  Read only, no votes are sent.
- **Player tweaks** (Player, each off): Tap to seek, Loop video and a Speed button (1x, 1.25x, 1.5x, 2x) in the
  player's top bar.
- **Blacklist** (Feed & content, off): hide feed, search and related items by channel or keyword, and optionally
  comments.
- **DeArrow thumbnails** (Feed & content, off): community thumbnails, or YouTube's still frame from the middle of
  the video. Titles are not replaced.
- A double-tap seek length setting was built and removed before release; YouTube already has its own
  **Double-tap to seek** setting with the same values.
- **More videos sheet fix.** Dragging on the end-of-video **More videos** sheet in fullscreen no longer changes
  brightness or volume; the swipe gate starts no swipe while the sheet is shown.
- **Less runtime work.** The swipe gate resolves its view ids once per process instead of on every touch. Speed,
  dislike and speed-button work share one guard per progress tick. With the Speed button off, the tick stops after
  one preference read. Return YouTube Dislike reuses the dislike host found earlier instead of walking the view
  tree every second. An unused helper was removed from the store.
- Audit fixes: each startup installer is guarded on its own, so one failure no longer skips the rest; the new
  per-tick calls cannot skip SponsorBlock's work; video quality no longer mistakes a failed selection for a manual
  choice; DeArrow requests carry Glide's default headers.

Tested on YouTube 21.45.88 (Pixel 8 Pro): startup, settings, default speed, speed button, blacklist Save, video
quality on Wi-Fi and Shorts, captions, DeArrow thumbnails, swipes and 0 crashes. Not run or limited: Return YouTube
Dislike could not fetch because AdGuard's HTTPS filtering on the test phone blocks it (BLOCKED); the YouTube speed
menu still reads 1x after a default speed is applied; the mobile-data quality path, live streams and automatic-caption
blocking were NOT RUN; DeArrow titles and music-video speed are BLOCKED. New strings are English only.
The same-day rebuild (473 functions) was checked on the phone for startup, the More videos sheet, the speed button
and dislike drawing on a probe build; see the evidence addendum.
[Evidence](evidence/release_1_3_0_20261114/README.md).

### Development build 156 (1.2.1) — 2026-11-14

- **Fullscreen live chat no longer changes the volume** ([#6](https://github.com/MrxSiN/YouTubeHideAds/issues/6)).
  A touch on a shown fullscreen panel (live chat, comments, description) starts no brightness or volume swipe, and
  the swipe zones now span only the video beside the panel.
- **Skip live Shorts works on YouTube 21.45.** Its trigger waited for a Shorts layout component that 21.45 no longer
  sends, so it never fired. It now uses the player's own live state and moves the pager with a short swipe, so the
  next Short plays at once.
- **Remember live stream position** (Player controls, off by default): resumes an ongoing live stream where you
  left it instead of at the live edge. Behavior after Morphe's patch of the same name; 24/7 streams may not resume.
- With SponsorBlock off, the progress hook still runs when a live switch is on; SponsorBlock's own work stays off.

Tested on YouTube 21.45.88 (Pixel 8 Pro): all startup checks, the chat swipe, saving and restoring a rewound live
position, and the skip mechanism with an inverted probe. A real live Short did not appear. New strings are English
only. [Evidence](evidence/release_1_2_1_20261114/README.md).

## 1.2.0 — 2026-10-30 (versionCode 155)

Collects development builds 154 and 155, listed below, and supports YouTube 21.43.523.

### Development build 155 (1.2.0) — 2026-10-30

- **Check for updates** (About, on by default): once per YouTube start, off the main thread, the module
  sends one bodiless `HEAD` to `github.com/…/releases/latest` and reads the tag from the redirect (no
  JSON, no GitHub API rate limit). A newer `vX.Y.Z` shows a dialog in YouTube's own modern style
  (24 dp rounded raised surface, YouTube text styles, stacked pill buttons); **Update** opens the
  release page, **Later** closes it. Failures are logged as `Update check failed: …` and never shown.
- **Report a problem** (Compatibility & diagnostics): opens a new GitHub issue with the compatibility
  report filled in. Nothing is sent until you submit it on GitHub. The copy button and the issue link
  share one report builder; constant URL parts are encoded at build time.
- The per-process "already checked" marker no longer holds the first Activity; only a weak reference is kept.
- Force original audio was already part of the module (on by default, under Player controls); it was
  checked again on 21.43.523 (`Original audio selected: en.4`).
- README: troubleshooting entry for HTTPS-filtering apps (exclude `sponsor.ajay.app` and `github.com`).

Tested on the same Pixel and YouTube 21.43.523: no startup regressions, switch saved and restored, one
`HEAD` per start, the dialog with both buttons (against a local redirect, since this phone's HTTPS filter
breaks github.com inside YouTube), the copied report header (`1.2.0 (155)`) and the prefilled issue link.
New strings are English only.

### Development build 154 (1.1.1) — 2026-10-30

YouTube 21.43.523 support ([issue #3](https://github.com/MrxSiN/YouTubeHideAds/issues/3)).

- Fix: background playback was off on 21.43. The background-settings caller now also calls
  `Iterator.hasNext()` and `Optional.isPresent()`, so the settings role was ambiguous and the whole
  feature failed closed. The callee must now be declared in one of YouTube's own classes.
- Fix: SponsorBlock skipping was off on 21.43. The progress method calls the same accessor twice;
  discovery counted call sites instead of distinct methods. The player hook installs again.
- The module is now named **YouTube Hide Ads** (label, settings section, report), like the other modules.
- The About page and compatibility report showed `1.1.0 (132)`; they now show the real version.
- A failed SponsorBlock request logs its cause (`SponsorBlock request error: …`).

Tested on Pixel 8 Pro, Android 17, Vector 2.2, YouTube 21.43.523: all startup suites pass, every
background role resolves, audio continues after Home and with the screen off for a video opened from a link.

- GitHub Actions: `Release CI` checks contracts, the source boundary and tag/version agreement on
  every push, and verifies each published release APK (package, version, release signing certificate,
  SHA-256 in the release notes). `xposed-sync` then mirrors the verified release to
  Xposed-Modules-Repo automatically again.

## 1.1.0 — 2026-10-28 (versionCode 153)

The first release since 1.0.0. It collects development builds 111 to 153, listed below.

- **Background playback**, including Made for Kids videos and videos opened from a link; its own
  switch, independent of Hide ads and SponsorBlock.
- **Settings and pages**: a YouTubeHideAds section above Account in YouTube Settings, YouTube-style
  module pages, and a Compatibility & diagnostics page with a copyable report.
- **SponsorBlock**: bounded retry and cross-video cache, ten category modes and colors with a visual
  picker, manual skip/undo, segment preview, submission and voting, channel exclusions, statistics,
  settings transfer, a player icon beside autoplay and a floating menu like YouTube's own.
- **Shorts**: hide ten individual buttons and panels, and skip live Shorts.
- **Swipe controls** shown as a YouTube-style pill with icon, level and value.
- **Languages**: 简体中文, 繁體中文, Español, Português, Русский, 日本語, 한국어, Bahasa Indonesia and
  Bahasa Melayu, following YouTube's language.
- **Faster**: the Brainfuck bridge no longer reopens the APK on each policy call (it was about 23 %
  of YouTube's CPU while scrolling and playing), and DexKit results are cached per YouTube build,
  so YouTube shows its first screen about 0.35 s sooner after the first launch.

Tested on a Pixel 8 Pro, Android 17, Vector 2.2 (API 102), YouTube 21.42.243.
[Device checks](evidence/device_perf_20261028/README.md).

## Development build 153 — 2026-10-28

Fix: background playback now continues when a video was opened from a link. The player was created
before the background hooks were ready, so the module never saw it and left YouTube's restriction in
place. The player observer is now installed at startup; overrides still need every existing check.

## Development build 152 — 2026-10-28

Cold start: DexKit answers are cached per YouTube build in YouTube's `code_cache`, so after the first
start the hook search takes about 80 ms instead of 460 ms and YouTube's first screen appears about
0.35 s sooner. The same hooks, checks and diagnostics run; a YouTube or module update, or a damaged
file, simply rebuilds the cache.

## Development build 143 — 2026-10-28

Cold start: the main-thread hook search runs DexKit on 8 threads instead of 2, so YouTube shows
its first screen about 0.27 s sooner on a Pixel 8 Pro. The same hooks resolve.

## Development build 135 — 2026-10-28

Faster on the phone, same behaviour. The Brainfuck bridge reopened the module APK on every policy
call; that path was about 23 % of YouTube's CPU while scrolling and playing, and is now under 0.1 %.
Policy calls no longer allocate a tape or path string, and the background playback flag hook skips
the policy call for flags it can never change. All startup self-checks pass and features behave as
in build 132. [Profile and checks](evidence/device_perf_20261028/README.md).

## Development build 132 — 2026-10-27

The module is named **YouTubeHideAds** throughout. In YouTube Settings it now has its own
**YouTubeHideAds** section above Account, made from YouTube's own heading and icon-row layouts. It
scrolls with the list instead of staying pinned. The module page uses the same scaffold, headings
and rows as the SponsorBlock pages.

New **Compatibility & diagnostics** page under About: module, Android, build, YouTube and framework
versions; whether each feature's hooks resolved on this YouTube version; self-check totals;
session counters; and a copyable report for bug reports.

SponsorBlock's "SB" overlay button is replaced by an icon beside autoplay in the player's top bar.
Its menu matches the player settings menu: floating rounded card, drag handle, icons and chevrons.
Full-screen pages extend behind the system bars, and segment rows show category and time range.
New Shorts section: **Hide Shorts components** (ten switches: like, comments, share, remix, save,
sound, subscribe, title, suggestions and info panels, paused-overlay buttons) and **Skip live
Shorts**, both off by default. Swipe controls now show a pill on the side being swiped with a
YouTube icon, a vertical level and the value, held briefly after release.

The module speaks the viewer's YouTube language: 简体中文, 繁體中文, Español, Português, Русский, 日本語,
한국어, Bahasa Indonesia and Bahasa Melayu join English ([issue #2](https://github.com/MrxSiN/YouTubeHideAds/issues/2)).
The README is available in the same languages.

Existing policies, hooks, native inputs and preferences are unchanged; new removals use the existing
AND3 policy. [Build and device checks](evidence/ui_redesign_20261027/README.md).

## Development build 131 — 2026-10-27

Adds **Background playback** under Player controls, enabled by default and independent of Hide ads
and SponsorBlock. Brainfuck's existing AND3 policy authorizes structurally resolved XAX hooks for
regular playback eligibility, the Made for Kids controller, background settings and the single
automatic foreground-resume experiment. No play commands, Premium spoof, services or wake locks.

Discovery runs on a worker, requires unique typed roles, deoptimizes relevant callers and enables
the complete set only after validation and installation. Settings use existing save/reset behavior;
restart YouTube after a change to discard native caches. Native dependencies and all existing
startup suites are unchanged. Morphe attribution is preserved in source and packaged resources.

[Build, verification and device limitations](evidence/background_playback_20261027/README.md) ·
[Implementation and reference research](docs/BACKGROUND_PLAYBACK.md).

## Development build 127 — 2026-10-22

The color picker's four sliders share a rounded 16 dp track, a vertical 4 × 44 dp handle,
handle spacing and an endpoint marker, using the geometry in YouTube 21.42.243's bundled
modern slider style. Colors follow YouTube's active theme; native dragging, keyboard input,
accessibility and the existing 48 dp touch targets remain in place.

Fixed module resource visibility, binary XML initialization and range-reset keyboard increments
found by phone testing. The inactive-track tint is applied once for proper contrast.
[Build and phone verification](evidence/sponsorblock_slider_device_20261022/README.md): 636 startup + 64 UI cases,
dark/light rendering, endpoints, keyboard and saved-color persistence pass.

## Development build 123 — 2026-10-22

SponsorBlock uses YouTube-native preference rows, text styles, themed pages and a compact player bottom sheet. Category colors use a live visual picker with presets and red, green, blue and opacity sliders. Back navigation, keyboard handling and accessible touch targets are shared across the forms. Existing settings, playback policies and API behavior are preserved.

[Device checks and limits](evidence/sponsorblock_ui_20261022/README.md). The package remains an XAX host plus unchanged BF/native policies.

## Development build 111 — 2026-10-21

SponsorBlock now has bounded retry, a cross-video cache, native player/settings controls, ten
category modes and colors, manual skip/undo, preview/review/submission, voting/category correction,
channel exclusions, local/community statistics, private identity, and desktop settings transfer.
Community POSTs are explicit and never automatically retried; view reporting defaults off.

Targets YouTube 21.41.525. XAX-only host; existing BF/native inputs preserved. The shell release
mirror was removed; mirroring is now manual. See [current evidence](evidence/sponsorblock_20261021/README.md)
for checks and remaining validation limits.

## 1.0.0 — 2026-10-18

First public release.

- Package is now `io.github.mrxsin.youtubehideads` (was `org.youtubehideads.module`), in line with the
  author's other modules on Xposed-Modules-Repo. versionCode 100. Preferences live in YouTube's own
  data and carry over, but the module must be enabled once in the manager under its new name.
- The seven three-input gates (Premium upsell, Shorts ad slot, Playables, fullscreen swipe, feed
  section, AI channel, original audio) share one native library, `liband3.so`, compiled from one
  source, `source/brainfuck/and3.bf`. Before, they shipped seven identical copies. The APK drops from
  17 to 11 native libraries and is about 97 KB smaller. The policy bytes and decision call sites are
  unchanged.
- Removed authored Brainfuck that never shipped (feed/search/shopping, resolver, cleanup and the
  older two-stage SponsorBlock programs), the legacy BFH1/BFR1 offline protocol and its vectors,
  fixtures with no runner, and pre-release device evidence.
- Every Brainfuck header now names the shipped ABI (`bfc_call_v1`).
- Releases are mirrored automatically to Xposed-Modules-Repo, which feeds modules.lsposed.org.

Verified on a Pixel 8 Pro, Android 17, YouTube 21.41.525 and Vector 2.2. All 531 startup self-checks
pass and every hook installs. The installed APK matches the published digest. Per-feature off/on UI
checks were last run on build 77; see `evidence/release_20261018`.

## Pre-release builds

Development builds were not published. Milestones, by versionCode:

- 77: AI-channel filters (AiSList high/medium confidence), forced original audio, static branding.
- 74: Feed switches for preview videos, Explore more topics, posts and feed Shorts.
- 67: Playables removal and fullscreen brightness/volume swipes.
- 60: Sponsored Shorts removed before the pager is built.
- 44: Premium, fullscreen and engagement-panel promotions.
- 39: SponsorBlock retrieval through a hash prefix, with guarded player seeks.
- 29: Native ad component and panel policies, live player/component suppression.
- 27: Brainfuck and XAX only. Conventional-language sources were removed.
- 26: YouTube-style settings page with defaults owned by Brainfuck.
