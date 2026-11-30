# Music 9.47.52 compatibility and live settings, 2026-11-30

Pixel 8 Pro, Android 17, Vector, YouTube Music **9.47.52**, YouTube **21.45.88**.

## Before: release 1.4.0 (165)

**EXECUTED:** cold start, [log](music-9.47.52-startup-1.4.0.log). Background playback logs
`roles unresolved/ambiguous`: eligibility resolves (`aakx.k(amda)`), the kids role has no candidate.
Music 9.47.52's DEX has no `45638079` literal. Statically, exactly one `(int, L, boolean)void`
method invokes a `WatchWhileLayout` method: `jlr.c(int, hux, boolean)`, public final, `hux` an enum.
The Morphe-style `Optional.get()` anchor matches two methods and was not used.
Names are observations, not selectors.

## After: this source, development APK

[Transactions](../../source/xax/transactions/music-fixes-20261130/README.md), final store SHA-256
`97c3c899069b8e75fd07df17d2e594586d243f339ab3d41d05b04d9b60edfa7f`. Built with `build-signed`,
signed by `1218cf622afdf8ecec0d46b7a13b6377013d865ec7dc86303098a27a065e4c0f` (APK Signature Scheme v2,
verified by apksigner). APK SHA-256 `7d8b9df13fa4293aba0d76071452823dd2993e51a5da00f396c04ac63d82223b`, versionCode 165 (not a release; bump before releasing).
Against the 1.4.0 APK only `classes.dex` (`fdb767ffda239612331d0ec0924e3e80bde98662d8c142a0b10574477f2e0cf2`) and `classes2.dex` (`2d2530dcca761efb5ca2537c221e64a9b5b197d0faa011ccbb94fea37f8a68a5`) differ;
native libraries, `classes3.dex`, `classes4.dex` and resources are identical.

Installing it required uninstalling the 3c4644a0-signed module; Vector then listed it disabled with no
scope until the owner re-enabled YouTube and YouTube Music.

- **EXECUTED, Music startup** ([log](music-9.47.52-startup-dev.log)): kids candidate
  `jlr.c(int, hux, boolean)`; background hooks install; eligibility and kids authorizations logged.
  Every other Music self-check passes and every hook installs.
- **MEASURED, background playback:** a track started from a link stays PLAYING at Home and after
  25 s with the screen off (power state Dozing); Music's AudioTrack (uid 10470) is `state:started`.
  This was an earlier APK of the same session (stages 00-03); stage 04 changes only Music's switch handler.
- **EXECUTED, live settings** ([activity events](music-live-settings-events.log)): with Premium
  promotions off after a cold start, the Upgrade tab shows ([screenshot](upgrade-tab-premium-off.png)).
  Switching it on wrote `premium_promotions=true` and `music_reload_pending=true`. Back to Music:
  MusicActivity was destroyed and created once in the same process (pid unchanged), the flag became
  false, and the Upgrade tab was gone ([screenshot](upgrade-tab-hidden-after-live-toggle.png)).
  The first attempt (stages 00-03 only) wrote no flag, because Music uses its own switch handler;
  stage 04 fixes that.
- **EXECUTED, YouTube regression** ([log](youtube-21.45.88-startup-dev.log)): ad policy (70 cases) and
  SponsorBlock (277 cases) self-checks pass; 31 hook-installed lines; no failed or unresolved role.

**NOT RUN:** live toggling of background playback or exclusive audio during an already playing track;
other Music versions; LSPatch.
