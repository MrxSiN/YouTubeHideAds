# Documentation

Current release: **YouTube Hide Ads 1.5.2, versionCode 172** (tag `v1.5.2`).
[Release checks](../evidence/release_1_5_2_20261227/README.md) record the APK digest, signer and scoped phone checks.
Release history: [changelog](../CHANGELOG.md) · [release notes](../RELEASE_NOTES.md).
Development builds 111 to 152 between 1.0.0 and 1.1.0, and 154 before 1.2.0, are named by build number.
Dated evidence describes its named build, not the current checkout.

| Guide | Contents |
| --- | --- |
| [Feature coverage](FEATURE_COVERAGE.md) | What ships, live versus controlled proof, omissions |
| [Compatibility](COMPATIBILITY.md) | Tested environment and remaining limitations |
| [Build](BUILD.md) | External compilers, branding-v2 requirement, inputs and install |
| [Architecture](ARCHITECTURE_BRAINFUCK_XAX.md) | Responsibilities, callbacks, state and request bounds |
| [Language boundary](LANGUAGE_BOUNDARY.md) | BF/XAX implementation versus static data and external tools |
| [Native ABI](BRAINFUCK_ABI.md) | Packaged policies, byte layouts and authorization |
| [BF source style](BRAINFUCK_SOURCE_STYLE.md) | Annotations, commands and runtime limits |
| [DexKit resolution](DEXKIT_RESOLUTION.md) | Structural anchors, typed roles and failure behavior |
| [Testing](TESTING.md) | Startup checks, fixtures and device acceptance |
| [SponsorBlock](SPONSORBLOCK_API_RESEARCH.md) | Retrieval, playback controls, community actions and settings transfer |
| [Background playback](BACKGROUND_PLAYBACK.md) | Runtime gates, independent switch, policy, upstream research and limits |
| [YouTube Music ads](MUSIC_ADS.md) | Music host startup, shared ad architecture, settings and limits |
| [YouTube Music background playback](MUSIC_BACKGROUND_PLAYBACK.md) | Independent playback switch, structural restriction hooks and shared BF policy |
| [YouTube Music audio playback](MUSIC_AUDIO_PLAYBACK.md) | Exclusive audio, optional Audio/Video switch and native queue lifecycle |
| [YouTube Music Premium promotions](MUSIC_PREMIUM_PROMOTIONS.md) | Upgrade/account/membership/mealbar/welcome controls and explicit limits |
| [YouTube Premium promotions](YOUTUBE_PREMIUM_PROMOTIONS.md) | You-page header actions and own-thumbnail payload coverage |
| [Downloads and export](DOWNLOADS.md) | Both hosts, modes, current-item actions, cache export and bounds |
| [Morphe inventory](MORPHE_AD_PATCH_INVENTORY.md) | Inspected references and implemented equivalents |
| [Provenance](UPSTREAM_PROVENANCE.md) | References, mutable lists, licenses and compiler history |
| [Evidence index](../evidence/README.md) | Dated milestones and rejected experiments |

## Settings and defaults

| Group | Setting | Default | Ad master dependency |
| --- | --- | --- | --- |
| Ads | Hide ads | On | Master switch |
| Ads | Video and Shorts ads | On | Yes |
| Ads | Feed and search ads | On | Yes |
| Ads | Premium promotions | On | Yes |
| Ads | Fullscreen promotions | On | Yes |
| SponsorBlock | Enable skipping | On | Yes |
| SponsorBlock | Sponsor, self-promotion | On | Yes, and SponsorBlock enabled |
| SponsorBlock | Interaction, intro, outro, preview, filler, music off-topic | Off | Yes, and SponsorBlock enabled |
| Content | Hide Playables | On | No |
| Feed | Hide preview videos | On | No |
| Feed | Hide Explore more topics | On | No |
| Feed | Hide posts | On | No |
| Feed | Hide Shorts in feeds | Off | No |
| Feed | Hide AI channels | Off | No |
| Feed | Hide likely AI channels | Off | No |
| Player controls | Swipe brightness | On | No |
| Player controls | Swipe volume | On | No |
| Player controls | Force original audio | On | No |
| Player controls | Background playback | On | No |
| Music / Player controls | Background playback (`background_playback`, Music's own storage) | On | No |
| Music / Player controls | Exclusive audio playback (`music_exclusive_audio`) | On | No |
| Music / Player controls | Enable Audio/Video switch (`music_audio_video_switch`) | Off | No |
| Both hosts / Downloads | In-app downloads (`in_app_downloads`) | Off | No |
| Both hosts / Downloads | External downloads (`external_downloads`, takes priority) | Off | No |
| Both hosts / Downloads | Always ask which app (`external_downloads_chooser`, share sheet on every tap) | Off | No |
| Both hosts / Downloads | Export folder (`downloads_export_tree`) | Unset | No |
| Player controls | Remember live stream position | Off | No |
| Player controls | Default playback speed, videos (`speed_video`, string) and Shorts (`speed_shorts`, string); 0.25 to 2, missing = YouTube default | YouTube default | No |
| Player controls | Default video quality (`quality_wifi`, `quality_mobile`, `quality_shorts`, `quality_live`, int 0 Auto, 1 144p to 8 2160p) | 0 (Auto) | No |
| Player controls | Preferred caption languages (`captions_languages`, string, e.g. `en,ms,ja`, at most 10) | Empty (off) | No |
| Player controls | Never turn on auto-generated captions (`captions_no_asr`) · Do not turn captions on automatically (`captions_no_auto`) | Off | No |
| Player controls | Return YouTube Dislike (`ryd_enabled`) · Dislikes as percentage (`ryd_percentage`) | Off | No |
| Player controls | Tap to seek (`player_tap_seek`) · Loop video (`player_loop`) · Speed button (`player_speed_button`) | Off | No |
| Feed | Blacklist channels (`blacklist_channels_enabled`) · keywords (`blacklist_keywords_enabled`) · comments (`blacklist_comments`) | Off | No |
| Feed | Blacklist entries (`blacklist_channels`, `blacklist_keywords`, one per line, at most 100 of 64 characters) | Empty | No |
| Feed | DeArrow thumbnails (`dearrow_thumbs`, int 0 Off, 1 DeArrow, 2 Still frame) | 0 (Off) | No |
| Shorts | Hide like, comments, share, remix, save, sound, subscribe, title, suggestions/info panels, paused-overlay buttons (ten switches) | Off | No |
| Shorts | Skip live Shorts | Off | No |
| Shorts | Hide posts in Shorts (`hide_shorts_posts`) | Off | No |
| About | Check for updates (`update_check`) | On | No |
| Statistics | Local counters: totals per type (`stats_t…`), seven day buckets (`stats_k0`–`stats_k6` day, `stats_d0`–`stats_d6` count) and `stats_since`. **Reset** clears only these keys | Empty until the first removal | No |

YouTube's settings page (since 1.4.4) is a hub laid out like YouTube's own Settings. Its *Protection*, *Watching*
and *More* groups open one page each: Ads & promotions, SponsorBlock, Feed, Shorts, Player, Gestures, Downloads,
Statistics and About. The switches and keys above are unchanged; only where they appear moved. Statistics writes
at most once a minute and only when a count changed. It stores no video IDs, history or account data and makes no
network calls. The Downloads page and the player Download button open the [quality sheet](DOWNLOADS.md#quality-picker-and-save-to-phone)
(**Save to phone**, **Download in YouTube**, **Download with another app**).

Settings and pages follow YouTube's language: English, 简体中文, 繁體中文, Español, Português, Русский, 日本語, 한국어, Bahasa Indonesia and Bahasa Melayu. The diagnostics page is under About → Compatibility & diagnostics (in Music, at the end of the module's page); its **Report a problem** row opens a prefilled GitHub issue. The update check and its strings are English only for now.

Ad and SponsorBlock defaults/master gating are computed by their BF snapshots. Independent content
and player preferences use XAX/Android defaults and final BF authorization. Turning Hide ads off
does not disable those independent features. Settings and AI caches live in YouTube's private data.
**Reset to defaults** asks for confirmation; **Cancel** changes nothing. Reset uses the existing preference reset; clearing YouTube data also loses preferences/caches.
Reload feeds for removal changes. Original audio applies to a fresh track list/controller, normally
the next video; a manual choice on the current loaded list remains usable.
Background playback reads its independent saved switch on each eligible call. Restart YouTube
after changing it to discard native cached capabilities. [Implementation and limits](BACKGROUND_PLAYBACK.md).
Music's build 159 switch follows the same preference design in Music's private storage. Restart Music
after changing it. [Music implementation and limits](MUSIC_BACKGROUND_PLAYBACK.md).

## Source and contracts

Music build 160 extends its existing **Premium promotions** switch to native Upgrade, account,
membership and reference-mealbar surfaces. It stays on by default and follows Hide ads;
restart Music after changing it. [Coverage and limits](MUSIC_PREMIUM_PROMOTIONS.md).

[Canonical XAX source](../source/xax/README.md) · [Static branding](../source/branding/README.md)

- [Component facts](../contracts/ad_component_inputs.json)
- [Feed sections](../contracts/feed_section_inputs.json)
- [Swipes](../contracts/player_swipe_inputs.json)
- [AI channels](../contracts/ai_channel_inputs.json)
- [Original audio](../contracts/original_audio_inputs.json)
- [Background playback](../contracts/background_playback_inputs.json)

## Repository layout

```
source/brainfuck/          and3, video slot, SponsorBlock window and pipeline
source/brainfuck-runtime/  settings snapshots, ad component, panel and fullscreen policies
source/xax/                the canonical XAX store: hooks, discovery, settings, network, actions
source/branding/           manifest, icons, shapes and translated strings (static XML)
contracts/                 input byte orders for the component, feed, swipe, AI and audio gates
testdata/                  fixtures recorded for the startup self-checks
evidence/                  dated build identities and device logs
docs/                      architecture, ABI, build, testing and compatibility
```

## Documentation changes

Keep current behavior in these guides and exact identities in dated build records. Label live
positives, controlled hook tests and fixtures separately. Preserve old logs, hashes and measurements.
Documentation-only edits do not rerun or extend device certification. Removed conventional-language
sources and history documents remain available in Git history.
