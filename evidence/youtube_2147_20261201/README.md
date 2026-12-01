# YouTube 21.47.483: failed hooks and ThreadsHideAds review, 2026-12-01

Pixel 8 Pro, Android 17, Vector, module 1.4.1 (166), YouTube 21.47.483 (1561317016), YouTube Music 9.47.52.

## Log analysis

EXECUTED: cold start of YouTube 21.47.483 with 1.4.1. [Log](youtube-21.47.483-startup-1.4.1.log). Every self-check
true. Two roles fail, and the feature isolation holds: everything else installs and works (video ad suppressed,
SponsorBlock request and cache, components replaced).

| Line | Cause (checked in the pulled APK with `dexdump`) |
| --- | --- |
| `Background playback candidates: []`, then `roles unresolved/ambiguous` | The kids-policy controller is now `private final void rpp.s(int, boolean, boolean, boolean, bkbg)`, with the same 5/2/3/19 literals. The 1.4.1 matcher wanted `VILL`, public final, second parameter the player enum. Morphe's 21.46+ fingerprint (`KidsBackgroundPlaybackPolicyControllerFingerprint`, commit `6cad6cf7`) agrees on the new shape. |
| `Downloads offline response roles unresolved/ambiguous` | The anchor string `Some error occurred when reading from the cache player response` is gone. The same role is `arjx.c(arjv)allx`, which reads, shares or fetches the offline player response; its unique string is `Shared in-flight offline player request did not complete for `. |

Fixes: [transactions](../../source/xax/transactions/youtube-21.47-20261201/README.md). EXECUTED: edit, verify,
byte-identical replay, stale-root rejection, with both the 0036 and the 0048 compiler.

## Development build and device checks

[Build record](build.json). XAX `f02b613` (ledger 0048) built two APKs in one signing session. The unchanged 1.4.1
store gives an APK byte-identical to the 1.4.1 release (`3f513905…`), which is the check behind the pin move. The
fixed store gives `5ce0b36f…`, signed `1218cf62…`; only `classes.dex` and `classes2.dex` differ from 1.4.1. Same
versionCode 166, installed with `install -r` over 1.4.1.

| Status | Observation |
| --- | --- |
| EXECUTED | YouTube cold start: legacy kids query `[]`, fallback `private final void rpp.s(int, boolean, boolean, boolean, bkbg)`, all five background hooks installed; downloads parser resolved and offline response hook installed; 31 hook-installed lines, no failure. [Log](youtube-21.47.483-startup-dev.log) |
| EXECUTED | Regular video (`dQw4w9WgXcQ`) and Made for Kids video (`XqZsoesa55w`, [watch page](kids-video-playing.png)): YouTube's audio track stays `started` after Home (12 s) and after 20 s screen off. Log: `Background playback authorized: kids policy` and `authorized: eligibility`. [Log](youtube-21.47.483-playback-downloads-dev.log) |
| EXECUTED | In-app download of `kJQP7kiw5Fk` from the player button: `Downloads: declined offline response replaced` (the after-hook on the new role), native quality dialog, plain-stream GET; both streams (itag 139 and 394) fully transferred in the offline database, listed under Downloads. The test download was then deleted; the library is back to its 6 earlier videos. |
| EXECUTED | Music 9.47.52 cold start on the same APK: 17 hook-installed lines, no failure. [Log](music-9.47.52-startup-dev.log) |

NOT RUN: Bluetooth/lock-screen controls, incoming calls, playback of a video saved through the new path, other
devices and YouTube versions. A release build (new versionCode and version strings) is a separate step.

EXECUTED: cold start of Music 9.47.52 with 1.4.1: 17 hook-installed lines, no failure. [Log](music-9.47.52-startup-1.4.1.log).

## Second development build: Music settings UI (stages 02-03)

Built by the agent with the owner's saved signing transport (outside the repository): `13109a14…`, signed `1218cf62…`,
source `46811e1a…` ([build record](build.json), `apk_dev2`). Before: [Music Settings](music-settings-entry-before.png)
showed the entry's header and "Settings" at 48 px while Music's rows start at 72 px, and after opening a sub-page and
pressing Back the entry was missing (the dump listed Family Center at the top; a tap at the entry's place opened General).

| Status | Observation |
| --- | --- |
| EXECUTED | YouTube 21.47.483 cold start: the same module lines as the tested first build (timing-dependent playback lines excluded). [Log](youtube-21.47.483-startup-dev2.log) |
| EXECUTED | Music 9.47.52: 18 hook-installed lines including `Music settings root page hook installed`; `Settings section attached` on opening Settings and again after Playback → Back. [Log](music-9.47.52-settings-dev2.log). The `visible native player pill unresolved` line also appears with 1.4.1. |
| EXECUTED | Entry after Back: header and "Settings" start at 72 px like Family Center and General. [Screenshot](music-settings-entry-after-back.png) |
| EXECUTED | Module page: background `#000000` (Music's settings measure `#000000`; before it was `#0F0F0F`), rows and section titles at 72 px. [Screenshot](music-module-page.png). Switches keep their existing look. |
| EXECUTED, dropped | A generic shape-tolerant retry in the shared string+shorty helpers matched `izq.e(Map, bkrp, String, bkro)` for a probe that expects no match, and YouTube lost `Downloads offlineability hook installed`. Removed before this build. |

## Third development build: trim (stage 04)

`96f728a5…`, signed `1218cf62…`, source `7ff724be…` ([build record](build.json), `apk_dev3`). `classes2.dex` 660,804 →
660,492 bytes. MEASURED with log timestamps, four YouTube cold starts each, same phone and session:

| Span | Before (dev2) | After (dev3) |
| --- | --- | --- |
| First module line → `Ad hook discovery finished` | 21, 21, 21, 21 ms | 395*, 22, 21, 22 ms |
| `Background playback self-check` → hooks installed (worker) | 16, 31, 16, 9 ms | 509*, 29, 15, 16 ms |

\* first launch after install, with ART compiling the new DEX. The removed work is below this measurement's resolution;
the gain is fewer calls and one fewer array allocation per start, plus a smaller DEX. Music cold start: the root-page hook
installs within the same millisecond as the line before it (three runs), so it was left in place.

EXECUTED on dev3: YouTube module lines identical to the tested first build ([log](youtube-21.47.483-startup-dev3.log));
Music entry aligned and re-attached after General → Back; module page background `#000000`.

NOT RUN on the second build: YouTube playback and download behavior (its YouTube code paths equal the first build's,
whose checks are above), Music playback, light theme, other languages.

## ThreadsHideAds mechanisms against YouTubeHideAds

Source-level read of ThreadsHideAds `fd99595` (Java/C host, hand-written BF core) and the 1.4.1 XAX store
(function views from `xaxc edit`, foreign names decoded from the store).

| Mechanism | ThreadsHideAds | YouTubeHideAds 1.4.1 | Outcome |
| --- | --- | --- | --- |
| Alternative fingerprints | Shape relaxed (3+ parameters), every concrete implementation hooked, unique-or-nothing | Unique roles only, one fingerprint per role | Added for the two broken roles, legacy first. Other roles have no observed drift; not changed. |
| Init timing, retries | `Application.attach` guard, BF retry schedule 250 ms / 1 s / 3 s | API 102 `onPackageReady` gives the final class loader; one guarded synchronous startup plus background worker | Already covered. The failures seen are structural and deterministic; a retry would repeat them. |
| Feature isolation | Install steps report independently | Per-feature holders and readiness, guarded installers | Already present; this log shows it working. |
| Typed early boundaries | Pando accessors, cache writes | Component parser, Shorts response, player response, typed panel identifier | Already present. |
| Weak identity caches | Direct-mapped weak organic-item cache, weak verdict cache | Weak maps/refs (36 uses), DexKit result cache keyed by query bytes | No measured hot spot; not added. |
| Recycled views | Marker-owned restore, bounded deferred retry | Mostly model replacement; weak view bookkeeping where views are touched | Already covered for the views it touches. |
| Thread safety | Per-thread engines, persistent state serialized | Per-thread DexKit session, main-thread effects, single workers | Already covered. |
| Hot reload, hook ids | `autoHotReload`, `setId`, old handles unhooked, state handed over | None | Missing. Needs a v3 carrier (`auto_hot_reload`, XAX ledger ≥ 0040; MrxSiN/XAX#133). The pin is now ledger 0048, so the remaining work is the carrier migration and `onHotReloading`/`onHotReloaded`. |
| Live settings | Policy read per call | Snapshots refreshed on save; Music recreates its activity once | Already present. YouTube background playback still documents a restart because YouTube caches the capability. |
| Policy in BF | State machines, retries, install order in BF | BF authorizes effects (AND3 and eight policy libraries); discovery validation is XAX | Unchanged: this repository's boundary puts discovery in XAX. |
| Tests | JVM parity, randomized vectors, host benchmarks | Startup self-checks through the packaged libraries, vectors in `testdata/` | Unchanged; the new discovery code is structural and is checked on device, not by vectors. |
