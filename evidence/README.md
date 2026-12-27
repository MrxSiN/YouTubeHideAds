# Evidence index

The latest release is **1.5.2, versionCode 172**
(`io.github.mrxsin.youtubehideads`, tag `v1.5.2`). Dated
directories are immutable measurements of their named builds; their prose may say canonical/installed
relative to that session. Those statements do not identify today's source store or APK. Preserve
original hashes, screenshots, logs and measurements when documentation changes.

| Session | Builds and scope |
| --- | --- |
| [Release 1.5.2](release_1_5_2_20261227/README.md) | 172. Reset confirmation, version transactions, signed APK, YouTube 21.51.370 and Music 9.51.51 startup and background playback on both phones |
| [Background playback and diagnostics](background_diagnostics_20261227/README.md) | Development build on 1.5.1 (171), YouTube 21.51.370 and Music 9.51.51: issue #34 before and after, diagnostics pages with a deliberately broken role |
| [Caption placement with a hidden shopping shelf](../source/xax/transactions/landscape-caption-insets-20261208/README.md) | Development build on 1.4.4 (169). Physical-device reproduction, host method inspection, and a signed caption placement candidate |
| [Landscape shopping shelf](../source/xax/transactions/landscape-commission-20261207/README.md) | Development build on 1.4.4 (169). Before and after on a Pixel 11 Pro using the same commission-tagged video |
| [Release 1.4.4](release_1_4_4_20261207/README.md) | 169. Version transactions, signed APK, installed as an update, YouTube 21.47.483 and Music startup checks |
| [Settings, statistics, downloads picker, issue #24](settings_downloads_20261206/README.md) | Development build on 1.4.3 (168): settings hub and pages, local statistics, quality picker with chunked download and mux, timely-shelf fix; YouTube and Music startup, 720p/1080p/2160p saves, issue #24 before and after |
| [Downloads 1DM and abstract callers](downloads_1dm_20261202/README.md) | Development build on 1.4.2 (167): caller-deoptimization fix, 1DM and share-sheet external downloads, Always ask switch, in-app downloads above 1080p; YouTube and Music startup, share sheet, 1DM and Free Download Manager, a 2160p60 HDR download |
| [Release 1.4.3](release_1_4_3_20261203/README.md) | 168. Version transactions, signed APK, installed as an update, YouTube 21.47.483 and Music startup checks |
| [Release 1.4.2](release_1_4_2_20261202/README.md) | 167. Version transactions, signed APK, installed as an update, YouTube 21.47.483 and Music startup checks |
| [YouTube 21.47.483](youtube_2147_20261201/README.md) | 1.4.1 (166) on YouTube 21.47.483: failed background-playback and downloads roles, development builds: startup, background playback (regular and kids), in-app download, Music startup, Music settings entry alignment and re-attach, Music page colors; XAX 0048 pin check; ThreadsHideAds mechanism review |
| [Release 1.4.1](release_1_4_1_20261130/README.md) | 166. Version transactions, signed APK (new key 1218cf62), installed as an update over the development build, YouTube and Music startup checks |
| [Music 9.47.52](music_947_20261130/README.md) | 1.4.1 (166) code, measured on a versionCode 165 development APK: kids-policy discovery fix, Music live settings and the new signing key; before/after Music startup, screen-off playback, live Upgrade-tab toggle, YouTube startup regression |
| [Release 1.4.0](release_1_4_0_20261118/README.md) | 165. Version transactions, release-signed APK installed over 1.3.0, YouTube and Music startup and video-open checks |
| [Hot-path fixes](perf_20261118/README.md) | 164. Progress-hook null guard, hot-path regex and resource-lookup removal in YouTube and Music, before/after device profiles, latest XAX reproduction |
| [Music audio playback](music_audio_20261118/README.md) | 163. Native replay, both queue transitions, exclusive-audio hooks, negative controls and YouTube regression |
| [Premium controls and downloads](downloads_20261117/README.md) | 162; native replay, real Music/YouTube saves and exports, seven controlled cache cases, scoped device checks and limits |
| [Music native welcome, build 161, 2026-11-17](music_welcome_20261117/README.md) | Native transactions and fixture replay, seven controlled host-layout cancellation cases, final APK checks and YouTube regression; naturally served controller acceptance remains unobserved |
| [Music Premium controls, build 160, 2026-11-16–17](music_premium_20261116/README.md) | Native BF/XAX transactions, physical Upgrade/account/settings on/off/master controls, playback and YouTube regression; reference-mealbar observation and release signing limits explicit |
| [Music background playback, build 159, 2026-11-16](music_background_20261116/README.md) | Native BF/XAX implementation and replay, independent settings, physical Music playback checks and YouTube regression; development signing distinguished from release signing |
| [Music ads, build 158, 2026-11-16](music_ads_20261116/README.md) | Native transaction replay/build; Music 9.45.51 ad hooks and five independent settings; YouTube 21.45.88 startup/settings regression; development packaging and untested surfaces distinguished |
| [Development build 157 (1.3.0), 2026-11-14](release_1_3_0_20261114/README.md) | 157 on YouTube 21.45.88: one settings page, default speed and quality, captions, Return YouTube Dislike, player tweaks, blacklist, DeArrow thumbnails, audit fixes, a same-day rebuild (More videos sheet swipe fix, runtime trimming); dislike fetch blocked by the phone's HTTPS filter, mobile-data quality and live streams not run |
| [Development build 156 (1.2.1), 2026-11-14](release_1_2_1_20261114/README.md) | 156 on YouTube 21.45.88: live chat no longer starts a volume swipe (#6), Skip live Shorts keyed on the player's live state (the old trigger never fired on 21.45), Remember live stream position; real live Short not encountered |
| [Release 1.2.0, 2026-10-30](release_1_2_0_20261030/README.md) | 154-155, released as 1.2.0: YouTube 21.43.523 background playback and SponsorBlock player discovery fixes, display name, update check (HEAD redirect, YouTube-style dialog) and prefilled problem report; live network blocked by the phone's HTTPS filter |
| [Device performance, DexKit cache and link background playback, 2026-10-28](device_perf_20261028/README.md) | 135-153, released as 1.1.0: bridge rework (22.7 % to 0.05 % of YouTube CPU), DexKit threads and result cache (first screen 0.35 s sooner), background playback from links; A/B timings and cache invalidation checks |
| [YouTube-style UI, Shorts and languages, 2026-10-27/28](ui_redesign_20261027/README.md) | 132: settings section above Account, shared page design, Compatibility & diagnostics, inline SponsorBlock icon and menu, Shorts components, live-Short skipping, swipe pill, nine languages; 11 startup + 64 UI checks, live skips; probes labelled; dark theme only |
| [Background playback, 2026-10-27](background_playback_20261027/README.md) | 131: 664 startup checks, scoped regular/Pinkfong screen-off and notification tests, disabled behavior, unchanged native inputs and original preferences restored; hardware/UI limits documented |
| [Slider phone acceptance, build 127, 2026-10-22](sponsorblock_slider_device_20261022/README.md) | 127: installed digest, 636 startup + 64 UI checks, dark/light, endpoints, keyboard, save/reopen and settings restoration |
| [SponsorBlock sliders, build 124, 2026-10-22](sponsorblock_slider_20261022/README.md) | 124: historical local-build snapshot; subsequently rejected during phone testing (see code 127 session) |
| [SponsorBlock UI, build 123, 2026-10-22](sponsorblock_ui_20261022/README.md) | 123: native YouTube presentation, visual color picker, 636 startup + 28 UI checks |
| [SponsorBlock, build 111, 2026-10-21](sponsorblock_20261021/README.md) | 111: 636 checks, player/menu controls, cache/retry, preview/review, markers and settings transfer; production writes untested |
| [Release 1.0.0, 2026-10-18](release_20261018/README.md) | Historical 100: shared `liband3.so`, new package; 531 checks, every hook installed, installed digest |
| [AI/audio, branding and topics, 2026-10-18](ai_audio_branding_20261018/README.md) | 77: AI/audio live off/on, video pixels and restored preferences; controlled topics/App info on 75, initial cache fetch on 76 |

Pre-release sessions are summarized in the [changelog](../CHANGELOG.md): feed filters 74,
Playables/swipes 67, sponsored Shorts 60, ad surfaces 44, SponsorBlock/panels 39, ad hooks 29,
XAX-only 27 and settings 26. Their raw logs and screenshots were removed before the first public
release.

## Current authoritative records

- [Current development identity and native hashes](music_ads_20261116/build.json)
- [Tagged baseline identity](sponsorblock_slider_device_20261022/build.json)
- [Current external compiler and pinned inputs](../toolchains.json)
- [Build 77 device settings](ai_audio_branding_20261018/device-checks.json) and [verification](ai_audio_branding_20261018/verification.json)

A component-replacement log alone does not prove all layout/blank-space behavior. Progress movement
alone does not prove video playback. A fixture or controlled hook positive is not a naturally
served ad/shelf. [Current coverage](../docs/FEATURE_COVERAGE.md) and
[remaining limits](../docs/COMPATIBILITY.md) keep those distinctions explicit.
