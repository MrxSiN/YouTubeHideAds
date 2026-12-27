# Feature coverage

Release **1.5.2** (versionCode 172) restores background playback on YouTube 21.51 (issue #34) and exclusive audio on Music
9.51, shows OK on Compatibility & diagnostics only when every hook a feature needs was installed, adds that page to Music,
and asks for confirmation before **Reset to defaults**. [Release checks](../evidence/release_1_5_2_20261227/README.md) ·
[background playback evidence](../evidence/background_diagnostics_20261227/README.md).

Release **1.5.1** (versionCode 171) adds the quality sheet's public iOS fallback (issue #31), YouTube Music song-menu,
album, retry and verified M4A downloads, and Home feed Premium shelf removal. Downloads were checked on the Pixel 8
Pro. The Premium shelf was covered by a startup self-check only, because YouTube did not serve it during testing.
[Release checks](../evidence/release_1_5_1_20261216/README.md) ·
[Premium shelf](../evidence/premium_home_shelf_20261216/README.md).

The development build after 1.4.4 adds **Hide posts in Shorts** (Shorts page, off by default), places the swipe
indicators as on a 16:9 screen, reports **OK** / **Not detected** on Compatibility & diagnostics, and optimizes the
post filters and swipe indicator updates. Tested on the Pixel 8 Pro (YouTube 21.47.483) and the Pixel 11 Pro
(YouTube 21.49.127); YouTube Music was not run. [Shorts posts evidence](../evidence/shorts_posts_20261210/README.md) ·
[optimization evidence](../evidence/optimize_20261210/README.md).

Release **1.4.4** (versionCode 169) adds YouTube's settings hub with a page per section, a local
Statistics page with Reset, a download quality sheet (**Save to phone** with parallel ranged fetches and a
`MediaMuxer` mux into `Download/YouTube`; **Download with another app** with the HLS playlist and the title,
which 1DM uses as the file name) and the fix for the empty timely-shelf box in fullscreen (issue #24). The
sheet's Download in YouTube button, ADM, the share-sheet path and the reporter's own device were not run; Free Download Manager names
HLS downloads `untitled.mp4`. [Evidence](../evidence/settings_downloads_20261206/README.md).

Release **1.4.3** adds 1DM and share-sheet external downloads, the **Always ask which app** switch and in-app
downloads above 1080p, and skips abstract and native callers when deoptimizing (issue #22). [Evidence](../evidence/downloads_1dm_20261202/README.md).

Development build **163** adds Music [exclusive audio and counterpart switching](MUSIC_AUDIO_PLAYBACK.md).
The left-half gesture changes the native queue entry; the right-half presentation control remains
native. It does not add Always play song mode or support remote queues. Device observations and
untested external controllers are listed in [the evidence](../evidence/music_audio_20261118/README.md).

Development build **162** adds [YouTube Premium header coverage](YOUTUBE_PREMIUM_PROMOTIONS.md)
and [shared download modes/export](DOWNLOADS.md). The download guide lists supported entry
points and bounded export behavior. It does not claim complete Morphe menu parity, restricted/DRM
content, arbitrary cache revisions or process-death recovery.

Build **161** adds cancellation for Music's native welcome promo layout family. Seven controlled
host-layout cases cover both accepted layouts, education and unmatched-layout exclusions, Premium
off, master off and restoration. Final APK startup/settings, playback and YouTube regression are
separate from that test harness. Naturally served welcome/controller cancellation was not observed
again after the prior dismissal. [Exact scope and evidence](../evidence/music_welcome_20261117/README.md).

Development build **160** implements Music Upgrade/account/membership/reference-mealbar promotion
controls under the existing Premium switch. [Dated evidence](../evidence/music_premium_20261116/README.md)
separates physical Upgrade/account on/off/master checks, packaged checks and unobserved surfaces.
The newer audio/video-switch trial BottomSheet remains unsupported; this is not full Morphe parity.
[Design and scope](MUSIC_PREMIUM_PROMOTIONS.md).

Development build **159** adds Music background playback on the same physical Music **9.45.51**
environment. Twelve new packaged checks, independent on/off persistence, ad-master independence,
ordinary Home/screen-off playback, a Baby Shark/Pinkfong screen-off case and native pause behavior
are recorded in [dated evidence](../evidence/music_background_20261116/README.md). The same page now
has ads and Player controls; YouTube keeps its existing startup and settings suites. This is a
development build, with separate device signing and explicit untested interruption/version cases.

Development build **158** adds YouTube Music **9.45.51** on the physical Pixel 8 Pro,
Android 17/API 37, Vector 2.2/API 102. Its ad activation/component/fullscreen hooks resolve;
96 startup policy checks and the five-switch settings persistence checks pass. YouTube
**21.45.88** retains its 664 startup and 64 settings UI checks. These counts do not establish
naturally served ads or full Morphe parity. Music SponsorBlock, player/feed extras, native Upgrade
and Get Music Premium entries are outside this increment.
[Exact artifacts, device checks and remaining limits](../evidence/music_ads_20261116/README.md).

Development build 131 adds independent background playback: scoped runtime eligibility and kids
policy hooks, background settings capability and automatic foreground-resume prevention. Regular
and Pinkfong screen-off/media-control observations, policy checks, disabled behavior and remaining
hardware/UI limits are recorded in [dated evidence](../evidence/background_playback_20261027/README.md).

Latest release: **1.3.0, versionCode 157**; [device checks](../evidence/release_1_3_0_20261114/README.md) (1.2.0: [device checks](../evidence/release_1_2_0_20261030/README.md); 1.1.0: [device checks](../evidence/device_perf_20261028/README.md)). The rows below
keep the development build on which each behavior was first exercised. Development build **127**:
[Slider phone checks](../evidence/sponsorblock_slider_device_20261022/README.md) cover 636 startup + 64 UI cases,
dark/light rendering, endpoints, keyboard and saved-color persistence.
Evidence below retains the build on which each behavior was exercised;
636 final-build startup checks do not turn controlled cases into server-delivered positives.

| Surface | Implemented behavior and proof |
| --- | --- |
| Video ads | Two player hooks; live suppression logged |
| Feed/search ads | Shared component parser; live search replacement paths logged |
| Shopping/products | Live product_carousel and products_in_video_with_preview replacement logged |
| Premium components/banners | Independent BF gate and organic exceptions; natural positive pending |
| Native Premium offer | Controlled real-view off/on/off measurement 129/0/129 px; visibility preserved |
| Fullscreen promotions | _interstitial fact and shared BF decision; controlled real-hook suppression; natural positive pending |
| Shopping/Premium panel | Typed PAproduct/jumpahead real-hook tests; natural positive pending |
| Sponsored Shorts | Native video/image facts and BF pre-pager entry removal; paired metadata retained; live removal and advancing frames |
| Empty containers | Typed EmptyComponent replacement; complete independent empty-space/layout proof pending |
| Playables | Live game shelves/cards and Explore-row removal; off/on and cold-start restoration |
| Feed previews/posts/Shorts | Independent switches, live removals and root-header cleanup; Shorts tab/player preserved |
| Explore more topics | Own-heading/context fixtures and controlled actual-hook on/off with History negative; natural Home shelf pending |
| AI channels | Two independent AiSList switches, whole Unicode handles and persistent cache; high-confidence live search off/on |
| Force original audio | Typed multi-language original selection; native Hindi when off / English original when on; video advances |
| Fullscreen controls | Brightness/media volume, restoration, disabled toggles and native tap/hold tested; the build 132 side pill HUD was rendered through a development probe, a real finger swipe was not captured. Build 156: an `adb` drag on fullscreen live chat scrolls the chat and starts no swipe, a drag on the video still sets volume ([#6](https://github.com/MrxSiN/YouTubeHideAds/issues/6)). Build 157 rebuild: while the end-of-video More videos sheet is shown, left and right drags log no swipe; before opening it and after closing it, swipes work again |
| Shorts components | Ten switches on the shared component hook; like, comments, share and remix observed hidden on the phone; others fixture/path based |
| Hide posts in Shorts | Posts arrive as ReelWatchEndpoint entries whose params hold a `Ugkx` community post ID; on: 40 Shorts with no post on each phone, off: posts return. Relies on that ID staying in the endpoint params. |
| Skip live Shorts | Build 156 keys on the player's live playbackType (9) once per playback and advances the pager with a synthetic drag through AND3; an inverted probe skipped every Short and the next one played. The earlier component-name trigger never fired on 21.45. No real live Short encountered |
| Remember live stream position | Build 156: saved every 5 s, restored after force-stop and reopen (a 24 s rewind restored within 3 s) on a 24/7 stream; a stream that ends and non-24/7 streams untested |
| Settings page, build 157 | One page with sections and inline rows; the Player, Feed and About rows rendered and saved on the phone. New strings are English only ([checks](../evidence/release_1_3_0_20261114/README.md)) |
| Default playback speed | Build 157: `Default speed applied: 1.5, player reports 1.5` on videos, 2 on Shorts (feature build); manual change kept. YouTube's speed menu still reads 1x; music has no own default (BLOCKED) |
| Default video quality | Build 157: Wi-Fi limit 480p selected 480p (first combined build) and 240p on a 240p-only video, Shorts limit 240p selected 240p on 5 Shorts; mobile data and live streams NOT RUN |
| Captions | Build 157: automatic selection read (a preferred language was applied on the feature build); blocking automatic captions NOT RUN; bilingual captions BLOCKED |
| Return YouTube Dislike | Build 157: real fetch BLOCKED by the phone's HTTPS filtering (`NOT_ENOUGH_SCTS`); count drawn under the dislike icon only with a pre-seeded probe build (not shipped); percentage mode NOT RUN |
| Player tweaks | Build 157: Speed button taps logged 1.25x; Loop and Tap to seek checked on the feature build; fullscreen tap to seek, Shorts and live NOT RUN |
| Blacklist | Build 157: Save wrote the prefs on the final APK; a blocked channel's item left Home on the feature build; comments, replies, posts, playlists and mixes not covered |
| DeArrow | Build 157: hook installed, Home thumbnails load, branding cached; titles BLOCKED |
| Languages | 259 strings in nine languages through one lookup; rendering verified with a forced zh-CN probe |
| SponsorBlock | Bounded retry, origin-scoped cache, ten category modes/colors, seekbar markers, manual skip/undo, preview/review/submission, votes, exclusions, statistics and settings transfer; production POSTs untested |
| Settings and branding | Own section above Account in YouTube Settings, YouTube-style pages, Compatibility & diagnostics (YouTube and Music), persistent preferences and a confirmed reset, exact YouTubeHideAds title and static shield/strike adaptive/monochrome icon |

[Settings/defaults and master dependencies](README.md#settings-and-defaults) are listed centrally.
Playables, feed filters, AI filters, swipes and original audio are independent of the ad master.
The master gates ad switches and SponsorBlock's effective enabled state.

## Behavior boundaries

Feed changes apply when components load; reload existing feeds. Preview/topics use their own English
headings and preserve ordinary shelves/History. Hiding feed Shorts leaves navigation/player usable.
Sponsored entries are removed before pager insertion; no automatic pager navigation is installed.

AI filtering applies only to supported own Home/related/search video and Shorts cards with validated
context. Channel rows, playlists and protected library/subscription contexts remain. Both community
list filters default off; optional lists can contain mistakes. Downloads are public fixed-URL GETs
with four-hour persistent caching. A warnlist-positive live card remains untested. There is no
in-app reporting/statistics or full Morphe per-scope configuration.

Original audio defaults on. It requires exactly one non-auto-dubbed ID ending .4 in a validated
multi-track list on the main thread. Unknown/ambiguous roles preserve native selection. A weak
controller/array check prevents repeated switching and respects a manual choice on the same list.
Switch changes apply to a fresh list/controller, normally the next video.

Fullscreen swipes are limited to the actual regular fullscreen player Activity. Brightness is
window-local and restores its prior value; volume uses the media stream. Controls/center/edges and
horizontal movement pass through, with native tap/hold replay. Advanced gesture options, persisted
brightness, real multi-pointer cases and fixed-volume routes are not certified.

SponsorBlock's implemented controls, API boundaries and validation limits are listed in
[the SponsorBlock guide](SPONSORBLOCK_API_RESEARCH.md). Unknown player types fail closed. Production
community writes and full upstream patch parity are not certified. Client/OS spoofing,
attribution-only hiding and end-screen interception are not implemented. Standalone feed/search/shopping,
cleanup and resolver BF programs are building blocks, not additional installed runtime hooks.

## Evidence

- [AI/audio, branding and controlled topics](../evidence/ai_audio_branding_20261018/README.md): final 77; controlled topics/App info milestone 75; initial list fetch milestone 76.
- Feed filters (`feed_filters_20261017`, removed before 1.0.0): final 74; live identification 72.
- Playables and swipes (`playables_swipes_20261017`, removed before 1.0.0): final 67, earlier Playables milestone 65.
- Sponsored Shorts (`shorts_sponsored_20261017`, removed before 1.0.0): final 60 and rejected navigation experiment.
- Controlled ad surfaces (`ad_surfaces_20261017`, removed before 1.0.0): final 44.
- SponsorBlock and panel roles (`remaining_20261016`, removed before 1.0.0): final 39.
- Earlier ad policy checks (`ad_hooks_20261016`, removed before 1.0.0): final 29.

Only the environment in [COMPATIBILITY.md](COMPATIBILITY.md) is certified.
