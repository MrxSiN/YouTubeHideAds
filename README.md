<div align="center">

<img src="docs/icon.svg" width="120" alt="YouTube Hide Ads">

# YouTube Hide Ads

**English** · [简体中文](README.zh-CN.md) · [繁體中文](README.zh-TW.md) · [Español](README.es.md) · [Português](README.pt.md) · [Русский](README.ru.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [Bahasa Indonesia](README.id.md) · [Bahasa Melayu](README.ms.md)

**An Xposed module that removes ads from YouTube, with every decision written in Brainfuck and the rest in XAX.**

[![Release](https://img.shields.io/github/v/release/MrxSiN/YouTubeHideAds?color=5B3DF5&label=release&style=for-the-badge)](https://github.com/MrxSiN/YouTubeHideAds/releases)
[![Downloads](https://img.shields.io/github/downloads/MrxSiN/YouTubeHideAds/total?color=3DDC84&logo=android&logoColor=fff&style=for-the-badge)](https://github.com/MrxSiN/YouTubeHideAds/releases)
[![Android](https://img.shields.io/badge/Android-9.0%2B-3DDC84?logo=android&logoColor=fff&style=for-the-badge)](#install)
[![Sponsor](https://img.shields.io/badge/Sponsor-%E2%9D%A4-EA4AAA?logo=githubsponsors&logoColor=fff&style=for-the-badge)](https://github.com/sponsors/MrxSiN)

<img src="docs/images/settings-pages.png" width="720" alt="Settings hub, Player page and Statistics dashboard">

</div>

## Features

- **Ads removed before they show:** video and Shorts ads, feed and search ads, Premium and fullscreen promotions (including Premium shelves in the Home feed). No blank slots.
- **SponsorBlock built in**, with colored segments on the seekbar and a player button for manual skip, voting and submissions.
- **Player:** default speed and quality, preferred caption languages, background playback, original audio, remember live position, tap to seek, loop, a speed button, and the Return YouTube Dislike count.
- **Gestures:** swipe brightness on the left and volume on the right in fullscreen, never over live chat, panels or the More videos sheet. The indicators sit where they would on a 16:9 screen, clear of punch-hole cameras.
- **Feed:** hide Shorts shelves, posts, previews, Playables and AI channels, a channel and keyword blacklist, and DeArrow thumbnails.
- **Shorts:** hide individual buttons and panels, hide community posts in the Shorts player, and skip live Shorts.
- **Settings in YouTube's style** under **You → Settings → YouTube Hide Ads**, in YouTube's language (10 languages): the same look as YouTube's own Settings, with a page per section.
- **Statistics:** a local dashboard of ads removed (last 7 days, by type) and SponsorBlock time saved. No account, history, video IDs or network.
- **Downloads:** pick a quality (up to 4K) and save straight to `Download/YouTube`, or hand it to a download manager such as 1DM with sound. In YouTube Music, download songs from their menu and albums from their page, in the app or as M4A. See [downloads](docs/DOWNLOADS.md).

The new extras are off by default. Every setting and its default is listed in [docs](docs/README.md#settings-and-defaults).

**YouTube Music** (since 1.4.0), with its own settings page under **Account → Settings → YouTube Hide Ads**:
ad hiding, Premium promotions, [background playback](docs/MUSIC_BACKGROUND_PLAYBACK.md),
[exclusive audio and an optional Audio/Video switch](docs/MUSIC_AUDIO_PLAYBACK.md). Both apps also get optional
[in-app and external downloads with export](docs/DOWNLOADS.md), off by default. SponsorBlock is YouTube only.
Details: [Music ads](docs/MUSIC_ADS.md) · [Premium controls](docs/MUSIC_PREMIUM_PROMOTIONS.md) ·
[YouTube Premium header](docs/YOUTUBE_PREMIUM_PROMOTIONS.md).

## Install

1. Get the APK from [Releases](https://github.com/MrxSiN/YouTubeHideAds/releases) or [modules.lsposed.org](https://modules.lsposed.org/module/io.github.mrxsin.youtubehideads).
2. Enable it in [Vector](https://github.com/JingMatrix/Vector) or LSPosed (libxposed API 102) with YouTube, and YouTube Music if you want it, in scope.
3. Force-stop the app and open it again.

Needs Android 9 or newer on arm64, and root for the framework. The module itself asks for no permissions.

## Compatibility

| YouTube | Module | Status |
|---|---|---|
| 21.49.127, YouTube Music 9.50.51 | 1.5.1 (build 171) | ✅ Working |
| 21.49.127, YouTube Music 9.47.52 | 1.5.0 (build 170) | ✅ Working |
| 21.47.483, YouTube Music 9.47.52 | 1.5.0 (build 170) | ✅ Working |
| 21.47.483, YouTube Music 9.47.52 | 1.4.4 (build 169) | ✅ Working |
| 21.47.483, YouTube Music 9.47.52 | 1.4.3 (build 168) | ✅ Working |
| 21.47.483, YouTube Music 9.47.52 | 1.4.2 (build 167) | ✅ Working |
| 21.45.88, YouTube Music 9.47.52 | 1.4.1 (build 166) | ✅ Working (reinstall: new signing key) |
| 21.45.88, YouTube Music 9.46.51 | 1.4.0 (build 165) | ✅ Working |
| 21.45.88 | 1.3.0 (build 157) | ✅ Working |
| 21.43.523 | 1.2.0 | ✅ Working |
| 21.42.243 | 1.1.0 | ✅ Working |

Tested on a Pixel 8 Pro and a Pixel 11 Pro with Android 17 and Vector 2.2. YouTube 21.49 no longer has the Premium offer view, so Compatibility & diagnostics shows that one switch as Not detected. YouTube renames its internal classes in most
updates. The module finds its targets again by their structure, and turns a feature off rather than guess
when it can't. History: [changelog](CHANGELOG.md) · details: [compatibility](docs/COMPATIBILITY.md).

## Known limits

- HTTPS-filtering apps such as AdGuard can block SponsorBlock, the update check, dislike counts and DeArrow; see [below](#sponsorblock-or-update-check-never-connects).
- DeArrow replaces thumbnails, not titles. YouTube's own speed menu still shows 1x after a default speed is applied.
- Default quality on mobile data, live Shorts and automatic-caption blocking have not been tested on a phone.
- Checked in dark theme on one phone only. Text added since 1.3.0 is in English.
- Free Download Manager saves files from **Download with another app** as `untitled.mp4`; 1DM and **Save to phone** use the video title.

Everything tested and untested: [feature coverage](docs/FEATURE_COVERAGE.md).

## Troubleshooting

| Problem | Try |
|---|---|
| No `YouTubeHideAds:` lines in the framework log | Check that YouTube is in scope, then force-stop it. |
| A feed switch seems ignored | Reload the feed. |
| Broken after a YouTube update | Use **About → Compatibility & diagnostics → Report a problem**. |

### SponsorBlock or update check never connects

This also covers dislike counts and DeArrow. The log shows `NOT_ENOUGH_SCTS`. An HTTPS-filtering app is re-signing the connection, and YouTube's
certificate-transparency check refuses it. In AdGuard, add these to **HTTPS filtering → Exclusions**:
`sponsor.ajay.app`, `github.com`, `returnyoutubedislikeapi.com`, `dearrow-thumb.ajay.app`. Then restart YouTube.

## How it works

Brainfuck decides and XAX acts. Nine Brainfuck policies decide, for example, whether a component is an
ad, whether a seek may skip a segment, or whether a touch is a swipe. They are compiled ahead of time to
AArch64 by [BBC](https://github.com/MrxSiN/BBC). Hooks, discovery, settings and networking are one
[XAX](https://github.com/MrxSiN/XAX) store, compiled to DEX. The repository has no Java, Kotlin or C
application source.

[Architecture](docs/ARCHITECTURE_BRAINFUCK_XAX.md) · [build](docs/BUILD.md) · [all docs](docs/README.md) · [evidence](evidence/README.md)

## Support

If the module is useful to you, you can [sponsor its development](https://github.com/sponsors/MrxSiN).

## Credits and license

[DexKit](https://github.com/LuckyPray/DexKit), [libxposed](https://github.com/libxposed/api),
[Vector](https://github.com/JingMatrix/Vector), [SponsorBlock](https://sponsor.ajay.app),
[Return YouTube Dislike](https://returnyoutubedislike.com), [DeArrow](https://dearrow.ajay.app),
[AiSList](https://github.com/Override92/AiSList) (CC BY-NC 4.0, not bundled), and
[Morphe Patches](https://github.com/MorpheApp/morphe-patches), used as a behavior reference
([notice](LICENSES/Morphe-NOTICE.txt)).

GPL-3.0-or-later. See [NOTICE](NOTICE) and [upstream provenance](docs/UPSTREAM_PROVENANCE.md).
This project is not affiliated with Google or YouTube.
