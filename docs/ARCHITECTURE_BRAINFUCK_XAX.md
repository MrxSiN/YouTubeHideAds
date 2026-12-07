# Architecture

Release 1.4.4 adds native XAX for the settings hub and pages, local statistics, the download quality
sheet and the timely-shelf fix, with five new static carrier fields. No BF policy changes: statistics read the
existing removal counters, and the sheet's actions go through the existing download gates. Statistics flush on a
one-minute single-thread timer and write nothing when no count changed. Save to phone fetches 10 MB ranges with
four workers, joins them in order on the job thread and muxes without re-encoding. The shelf view is cached
weakly, so a layout pass normally costs one reference check. [Transaction](../source/xax/transactions/settings-downloads-20261206/README.md).

Development build 163 adds independent Music exclusive-audio and Audio/Video controls. Native XAX
discovers unique host roles, limits the shared restriction override to the discovered caller,
fetches public counterpart metadata off main and uses Music's native queue executor to advance.
The existing BF AND3 authorizes effects. Weak UI/queue bindings, single-job ownership and exact
item identities bound lifecycle and rollback. [Design and limits](MUSIC_AUDIO_PLAYBACK.md).

Development build 162 adds shared native XAX download command, player-response, public-stream,
external intent and bounded cache-export paths, reusing the existing BF AND3 authorization.
Each host owns its settings, offline database, scheduler and media lifecycle. Retained player,
router/logger and view identities are weak. Guarded installers and current-item revalidation
isolate failures. YouTube Premium header rewriting uses the shared component architecture.
[Downloads](DOWNLOADS.md) · [Premium controls](YOUTUBE_PREMIUM_PROMOTIONS.md).

Build 161 extends the shared Music Premium gate to native welcome offers. A bounded structural
binding hook retains a candidate weakly and posts one native UI callback. It revalidates layout,
attachment, ancestry, controls and BF authorization before invoking the host cancel handler.
Separate welcome readiness isolates discovery/callback failure from existing Music features.
[Design](MUSIC_PREMIUM_PROMOTIONS.md).

Development build 160 extends Music's master-gated Premium switch to native account, membership,
navigation and mealbar roles. A separate holder, structural relationships, bounded discovery,
weak view bookkeeping and main-thread effects share the existing BF gate and guarded Music startup.
Host-only Material classes are resolved with the Music ClassLoader through reflection.
[Promotion design](MUSIC_PREMIUM_PROMOTIONS.md).

Development build 159 adds Music background eligibility and kids-policy hooks to Music's existing
startup DexKit session. It shares YouTube's unchanged typed AND3 gate, preference getter, protective
hook installer, bounded caller deoptimization and settings rows. A separate holder publishes attached
Music Context and complete-install readiness; the independent default-on preference is read on each
eligible call. Music owns all playback and media-session actions. [Music background design](MUSIC_BACKGROUND_PLAYBACK.md).
Background discovery runs inside the same synchronous completed-future startup guard used by
YouTube. Unexpected failures clear its readiness and preserve the following ad/settings startup;
the shared DexKit session remains on its owning thread.

Development build 158 adds a separate Music host startup that shares initialization, ad discovery,
native BF policies and the settings scaffold with YouTube. Music exposes ads only; its package-local
preferences are read from an attached Application before UI creation. YouTube's existing feature
startup remains separate. [Music architecture and scope](MUSIC_ADS.md).

Development build 132 changes presentation only. The settings entry is a section built from
YouTube's own group-title and icon-row layouts, attached above Account and moved with the list's
scroll offset. Every module page shares one scaffold, heading and row vocabulary. Startup install,
resolve and self-check messages also enter one bounded event list that the Compatibility &
diagnostics page reads; hot paths record nothing. The SponsorBlock control is an icon in the
player's top bar, and its menu is a floating card matching the player settings menu.
Shorts components reuse the component hook: path names (and, for the anonymous
comment/share/remix buttons, the existing element serializer) identify a match, a snapshot published
on settings refresh supplies the switches, and AND3 authorizes. Live streams are recognized in the
player progress hook (playbackType 9): once per playback, live-Short skipping advances a shown Shorts
pager through AND3, and the remembered live position is saved or restored with the player's own seek. The same hook also drives default speed, default video quality,
dislike counts and the speed button on each tick, each call guarded so a failure cannot skip SponsorBlock's work.
Startup installers are guarded one by one. The blacklist reuses the AI-channel component path. Every user-visible literal goes through one lookup, `tr`, which reads the
module's string resources with YouTube's configuration and falls back to English.
[Evidence](../evidence/ui_redesign_20261027/README.md).

Background playback in development build 131 follows the same boundary: BF authorizes the final
override using the unchanged AND3 library, and XAX owns preferences, validated player context,
asynchronous DexKit discovery and scoped API 102 hooks. It adds no player-control command, service,
timer, polling loop or wake lock. The background state holder is separate from existing features.
[Detailed design](BACKGROUND_PLAYBACK.md) · [Evidence](../evidence/background_playback_20261027/README.md).

The following architecture history describes the original release:

Release 1.0.0 (versionCode 100): 123 functions, 11 native paths (9 policy libraries plus JNI bridge and DexKit), one pinned
branding input. [Exact build](../evidence/ai_audio_branding_20261018/build.json) · [Settings/defaults](README.md#settings-and-defaults)

Annotated Brainfuck is compiled by external [BBC](https://github.com/MrxSiN/BBC) (formerly BrainfuckCC) into AArch64 bfc_call_v1 libraries.
The canonical XAX store becomes DEX, manifest, libxposed metadata and a signed APK.
YouTube hooks supply facts through XAX/Bfp1Bridge; exact Brainfuck replies authorize typed actions.

The canonical store owns Android/libxposed, DexKit, reflection, settings, HTTPS/JSON and byte
transport. One component extractor serves parser and fullscreen callbacks. The engagement hook uses
YouTube's typed identifier helper instead of protobuf text. Brainfuck owns final ad/category authorization,
ad/SponsorBlock defaults and master gating, and timestamp-window comparisons. Independent content/
player preference defaults and structural string/context classification are XAX operations.

Nine policy libraries ship, plus the external JNI bridge and DexKit. The seven AND3 gates
share `liband3.so` and keep separate semantic call sites. There is no on-device BF
interpreter. Startup runs 531 checks: 70 ad, 277 SponsorBlock, 24 Playables, 28 swipe, 72 feed and 60 AI/audio
cases through the actual packaged libraries/JNI and host classifiers. Failed checks disable the
corresponding feature.

SponsorBlock uses a single worker and CompletableFuture exception handling. A validated configurable HTTPS origin
receives a four-hex-digit SHA-256 prefix. The complete response is bounded to 256 KiB and 1,024 video
records, with at most 100 segments for the exact local video ID. Read/connect timeouts are four
seconds; an elapsed deadline and read-count limit bound successful reads. Redirects are disabled.
Connections disconnect on completion, including errors. Failed or absent data produces no seek.

SponsorBlock requests stay disabled until the first saved-preference refresh.

Retrieval permits three bounded attempts and an origin/video-scoped LRU cache; see the [SponsorBlock contract](../contracts/sponsorblock_inputs.json).
An in-flight request finishes into its original job. The current player never consumes a previous
job's response. Main-thread checks bind the player instance, video ID and CPn generation token,
and revalidate the current asset immediately before a BF-authorized seek. Completed UUIDs prevent
repeated seeks within the same generation. Unknown playback types fail closed.

There is no Activity. The page attaches inside YouTube Settings; preferences live in YouTube storage.
Clearing YouTube data resets them. Category defaults are enabled/sponsor/selfpromo on; others off.

Feed filters share the existing typed component replacement hook. FeedBindings owns only context
roles and readiness; classification, per-section preferences and native authorization remain
separate functions. The resolver reuses the existing DexKit lifetime and typed serializer. Feed
changes add no worker, scrolling observer or player callback. [Feed contract](../contracts/feed_section_inputs.json).

AI filtering reuses the component hook, own-element serializer, context guard and typed empty
component factory. Previously authorized ad/feed removal returns first; AI failure cannot undo it.
Separate functions parse handles, match sets, fetch/cache public lists and authorize via BF. The
high-confidence and warnlist preferences are independent and default off. Requests run as two bounded
CompletableFutures with separate connections; successful sets persist for four hours. No video data
is sent. ExtraBindings holds immutable published sets, request state and audio bindings/readiness.

Original audio resolves the typed format-record array, update callback, current controller and its
String setter through a single DexKit lifetime. After the update, the main-thread callback requires
2..128 tracks and exactly one non-dubbed `.4` ID. BF authorization precedes the setter. A weak
controller plus array equality avoids repeated changes and respects a manual choice on the same list.
Unknown bindings preserve native behavior. Settings/reset and persistence reuse the existing builders.

## Where code goes

```
YouTube process
  XAX module (DEX) ------------> Bfp1Bridge.run --JNI--> lib<policy>.so
  hooks, DexKit roles             input bytes            nine AOT Brainfuck policies
  settings page, HTTPS/JSON            ^                       |
  typed actions                        |   exact reply only    |
                                       +-----------------------+
```

One rule: if it touches YouTube, Android, the network or JNI, XAX does it; if it decides whether to act on
what XAX found, Brainfuck decides.

| Surface | Where | What it does |
| --- | --- | --- |
| Video ads | player ad activation and ad layout | Suppresses the ad slot when Brainfuck confirms a structural ad fact and a safe transition. |
| Feed, search and shopping ads | the component parser, found by DexKit | Replaces a confirmed paid component with YouTube's own empty component. |
| Sponsored Shorts | Shorts response, insertion and pager seed | Removes video/image ad entries with their tracking data, before the pager exists. |
| Premium, fullscreen, panels | offer view, fullscreen dialog, engagement panel by typed identifier | Hides marketing surfaces without touching entitlement or subscription management. |
| Feed sections, Playables, AI channels | the same component hook | Removes only the matched section or card; channel rows and playlists stay. |
| SponsorBlock | player seek/duration bridges and native seekbar | Bounded prefix retrieval, category modes, colored markers, manual controls and explicit community actions. |

## Static resources and lifecycle

The settings page attaches to YouTube; there is no module Activity or permission request. Static
branding XML supplies the exact YouTubeHideAds title, short description and adaptive/monochrome
shield icon. AAPT2 compiles these resources; the external branding-v2 profile packages their pinned
archive alongside XAX-generated DEX. See [BUILD.md](BUILD.md).

Discovery requires unique typed roles; missing/ambiguous bindings leave that feature unchanged.
Process-local caches/state are rebuilt on restart; only preferences and AI list caches persist.
There is no persistent DexKit resolver cache or general dynamic hot-unhook lifecycle.

## SponsorBlock presentation

`sb_ui_slider` loads its static layout and drawables using resources resolved from libxposed's
public module ApplicationInfo. The binary parser advances to the layout tag, and YouTube's Context
constructs the native SeekBar from literal XML dimensions. Module drawables are applied separately,
avoiding host package-visibility lookups and resource-ID collisions. Current YouTube foreground colors
tint the handle, active track and endpoint; a single translucent tint colors the inactive track.
The picker finalizes keyboard increments after setting its range. Existing listeners and ARGB/save
callbacks are retained. XML sizing preserves the declared Android 9 minimum without API-29 sizing calls.


Shared XAX view functions resolve YouTube resources by name and build native preference rows, themed actions, fields, selectors and page containers. Page functions own navigation and form layout; existing playback, validation, settings commit and community-action callbacks retain their contracts. The color picker converts Android slider values into the existing ARGB setting at one boundary. Weak dialog references support Back navigation and dismiss the page stack before player preview. The normal player button belongs to YouTube’s controls layout; the manual skip prompt remains on the player overlay. No obfuscated UI resource IDs are pinned.
