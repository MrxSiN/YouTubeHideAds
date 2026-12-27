# Testing

Release 1.5.2 adds no packaged self-check. Reset to defaults is a device check: **Cancel** must leave the saved preferences
unchanged, and **OK** must clear them. Back up `shared_prefs/youtubehideads.xml` first and restore it afterwards.
[Record](../evidence/release_1_5_2_20261227/README.md).

A background playback check needs more than the startup log: play a video, press Home, turn the screen off, and confirm
Android still lists a started audio player for the app. Read logs live with `adb logcat -s YouTubeHideAds`, because a
256 KiB log buffer can drop the startup lines within seconds. After changing the diagnostics page, also check a build
in which one role cannot be found: its row must read **Not detected**. [Record](../evidence/background_diagnostics_20261227/README.md).

Release 1.5.1 adds no packaged self-check. Its YouTube and Music startup must pass the existing 18 checks. The
Premium shelf matcher was checked once by a test-only build that ran it on seven inputs at startup
(`Premium shelf self-check (expected 3)=3`); that build is not shipped.
[Record](../source/xax/transactions/premium-home-shelf-20261216/README.md).

Release 1.4.4 adds no packaged self-check; its YouTube startup must still pass every existing check,
including the twelve download protocol cases. The settings hub, statistics, quality sheet saves (720p, 1080p,
2160p), 1DM naming and issue #24 before/after are device checks of development builds of the same code,
recorded in [the evidence](../evidence/settings_downloads_20261206/README.md). The release APK itself was checked for install and startup only
([record](../evidence/release_1_4_4_20261207/README.md)).

Build 163 adds 51 packaged Music audio checks: twelve Boolean authorization/caller-scope cases and
39 title, ID, publisher, candidate-selection, bounded-response, identity and wire-encoding cases.
Physical queue and gesture acceptance is recorded separately, including native presentation control
and the process cache. [Evidence and limits](../evidence/music_audio_20261118/README.md) ·
[Expected vectors](../testdata/music_audio_vectors.json).

Build 162 adds twelve packaged download protocol checks. Native cache fixtures are a separate
test graph: a valid export, a gap, duplicate spans, bad index checksum, incomplete stream, rejected
encryption type and cancellation exercise the shared exporter. Real host downloads and exports
are recorded separately from those controlled cases. The ordinary APK must exclude the fixture
mode marker and match production DEX. [Behavior and limits](DOWNLOADS.md).

Build 161 adds twelve welcome startup checks and a separate native host-layout fixture carrier.
Seven controlled cases exercise unchanged production scheduling/cancel functions with controlled
listeners. The final APK excludes that carrier; all four DEX payloads match production, and final
Music/YouTube checks run again after replacing the fixture APK. Native controller/server delivery
remains a separate unobserved positive. [Scoped evidence](../evidence/music_welcome_20261117/README.md).

Build 160 adds fifteen packaged Music Premium checks: all eight native AND3 inputs and seven
navigation enum names. Device acceptance distinguishes Upgrade/account positives, switch-off and
master-off controls from unobserved mealbar presentation. YouTube regression uses the same
production DEX in a temporary YouTube-only development package.
[Requirements](../testdata/music_premium_vectors.json) ·
[Execution evidence](../evidence/music_premium_20261116/README.md).

Music build 159 adds 12 packaged background checks: all eight native Boolean combinations and four
host classifier cases, bringing Music startup coverage to 108 cases with the existing 96 ad cases.
The hooks share the runtime classifier and unchanged YouTube BF gate used by those checks.
[Fixtures](../testdata/music_background_playback_vectors.json) keep forced integration requirements
separate from [actual device evidence](../evidence/music_background_20261116/README.md), including
disabled behavior, ad-master independence, ordinary/kids screen-off playback and native pause.

Music build 158 adds 26 packaged startup cases: eight native AND3 combinations, six Premium path
cases, six general-ad path cases and six own-payload compact-banner cases. It also runs the existing
70 ad checks. [Vectors](../testdata/music_ads_vectors.json) list separate integration requirements;
their presence does not imply every natural ad surface was delivered.
[Music device evidence and limitations](../evidence/music_ads_20261116/README.md).

Background playback adds 28 packaged startup checks to the existing 636:
eight native AND3 inputs, fourteen player-name cases and six scoped experiment cases.
[Fixtures](../testdata/background_playback_vectors.json) include separate integration acceptance
requirements; fixture presence is not evidence of their execution.
[Development build 131 evidence](../evidence/background_playback_20261027/README.md) records actual
device playback/control/settings results, negative development candidates and untested scenarios.
The existing 64-case SponsorBlock UI suite is a separate live-context check, not part of the 664 startup checks.

Release **1.2.0/code 155** acceptance on YouTube 21.43.523: every startup suite passes and every hook
installs; background playback from a link (Home, screen off), original audio, the update dialog (local
redirect), the update switch and the prefilled issue link were exercised.
[Evidence](../evidence/release_1_2_0_20261030/README.md).

Release **1.1.0/code 153** acceptance: all 11 startup suites pass with and without the DexKit cache;
hook, candidate and self-check log lines match build 143; cached, invalidated and corrupted cache files
behave correctly; background playback continues from feed and link and stops when switched off.
[Checks](../evidence/device_perf_20261028/README.md).

The following acceptance history describes development build 127 and earlier milestones:

Acceptance of development build **127** on the environment in [COMPATIBILITY.md](COMPATIBILITY.md):
All 636 startup cases and 64 UI cases pass in dark and confirmed light contexts. Phone checks cover
all four touch endpoints, Tab/one-step keyboard adjustment, opacity-preserving presets, save/reopen,
process-restart persistence and restoration of original settings.
[Exact build, rejected candidates and remaining limits](../evidence/sponsorblock_slider_device_20261022/README.md).

The table combines current startup checks with explicitly dated earlier device experiments; it is
not a claim that every historical test was repeated on 1.0.0. [Evidence index](../evidence/README.md).

| Check | Evidence |
| --- | --- |
| Ad policies | 368 component + 16 panel fixtures, reference and compiled AArch64 emulation (fixture files removed before 1.0.0) |
| Requested ad surfaces | 24 new native/reference cases; controlled real Premium view and actual fullscreen/panel/Shorts hook calls pass |
| SponsorBlock policies | 14 window + 768 pipeline + 1,026 settings cases, reference and AArch64 emulation (fixture files removed before 1.0.0) |
| Settings exhaustive reference check | 39,366 valid present/value/default/master states |
| Current packaged startup | Original 531 + 18 network + 20 controls + 67 integration = 636 checks; device results in the current evidence |
| Actual retrieval | Four-hex-digit prefix response with 123 video records; exact local ID yields one segment |
| Actual seek | Sponsor end 68,509 ms; outro end 76,737 ms; successful typed player result logged |
| Category defaults | Outro off initially; enabling it permits the same video's skip |
| No data | Public jNQXAC9IVRw response has zero matching segments; no seek |
| Live | Playing news stream type 9/duration 0; no SponsorBlock fetch or seek |
| Compatibility | Factory APK analyzed; downgrade rejected by Android, current app preserved |

JSON checks reject wrong video identity, unsupported category/action, string timestamps, reversed
ranges, negative and sub-millisecond-negative starts, wrong arity and invalid UUIDs. Decimal endpoint
conversion is checked exactly. Packaged BF replies must match both action and endpoint bytes.

External BrainfuckCC (now BBC) tests.reference.execute and Unicorn are test tooling, not repository source.
Fixtures contain data only. The XAX graph contains the actual startup self-checks; no fallback
implementation ships. Build via BUILD.md, install, force-stop YouTube and capture ADB logcat.
Hook installation alone does not prove positive removal of every surface.

Evidence and remaining limits: remaining_20261016 (`remaining_20261016`, removed before 1.0.0).
Controlled ad-surface milestone: ad_surfaces_20261017 (`ad_surfaces_20261017`, removed before 1.0.0).
Sponsored Shorts evidence: shorts_sponsored_20261017 (`shorts_sponsored_20261017`, removed before 1.0.0).

Live Shorts feed entries are removed before pager insertion. Device fixtures check paired tracking
data, off/empty/all-ad/last-ad/mismatched inputs, response-copy preservation and initial seeds.
Playback acceptance compares video pixels several seconds apart, including after manual transitions;
progress or position changes alone are insufficient. The old auto-navigation evidence is rejected.
Temporary diagnostic builds explicitly omit unchanged SponsorBlock vectors; final builds preserve
all 347 original checks.

## Historical Playables and fullscreen swipes (2026-10-17)

Build 67 adds 24 Playables and 28 swipe cases. All 399 startup checks pass on the Pixel. Swipe
cases cover eight native gate inputs, twelve bounded level calculations and eight intent cases.

On YouTube 21.41.525, the real Explore drawer loses only Playables; adjacent rows remain contiguous.
The direct games page loses its cards. Turning Hide Playables off restores cards after a cold
start. Its toggle was restored on through the same UI.

Actual fullscreen tests bind to MainActivity, show Brightness/Volume percentage overlays, change
brightness 5 to 31 to 5% and media volume 0 to 6 to 0, and restore the system-managed window brightness
on fullscreen exit. Taps reveal native controls and long holds show the native 2x indicator.
Horizontal movement leaves brightness/volume unchanged. Both switches off leave the fullscreen
window override NaN and media volume 0. Both switches and Hide Playables were restored on.
Temporary stay-awake was restored to 0; the feature never writes system brightness.

Shorts video content advances in two clips separated by a manual swipe. The captured log records
three sponsored entries removed before pager creation. Pixel comparisons exclude progress and
side controls; visual review confirms changes inside video content. No swipe action is logged
in Shorts. Real multi-pointer gestures, fixed-volume routes and another app version remain untested.

Evidence: playables_swipes_20261017 (`playables_swipes_20261017`, removed before 1.0.0).

## Historical feed switches (2026-10-17, build 74)

All 471 startup checks pass: the previous 399 plus 72 feed cases. The latter cover eight native BF
gates, component paths/payloads (including History and ordinary-shelf negatives), defaults, four
context combinations and authorization edge cases. Authored BF reference execution and packaged
binary alias equality also pass. Final semantic construction verifies; the installed APK hash
matches the promoted artifact. Only the existing f5/f9/f20 functions change from build 67.

Actual UI checks verify all four switches and on/on/on/off persistence across cold start. Live
preview/post/Shorts off/on evidence includes root-header cleanup and advancing Shorts video pixels.
The final build has no component probes. A live Home Explore more topics positive was not served;
its English-heading positive and History negative remain fixture coverage. Other locales are
unverified. Temporary stay-awake was restored to 0. Exact artifacts, milestone attribution and
remaining limits: feed evidence (`feed_filters_20261017`, removed before 1.0.0).

## AI/audio, branding and controlled topics (build 77)

[testdata/ai_audio_vectors.json](../testdata/ai_audio_vectors.json) records the actual 60 startup
cases: 16 native Boolean gates, 10 original-ID cases, 13 handle validation cases, 13 membership
cases and eight root-card cases. Unicode/case folding, partial-handle negatives, UC-ID/comment
rejection, auto-dubbed and malformed originals are covered. Authored BF reference checks and
packaged alias equality pass. Semantic reconstruction, all input digests and installed APK match.

Final-build high-confidence AI off/on search, original audio off/on native menus, controller
selection log and two video-content frames pass. Cache fetch counts came from intermediate 76;
controlled topics and App info branding came from 75. Milestones are explicitly labeled and not
represented as final-build network or natural topics proof. Final settings persisted and USB
stay-awake returned to 0. No data clear/uninstall or report submission occurred. Separate warnlist
live-positive, unknown versions and a natural Home topics shelf remain unchecked.
[Current evidence](../evidence/ai_audio_branding_20261018/README.md).

## Documentation and artifact checks

For documentation-only edits, validate local Markdown/image links and heading anchors, check JSON
contracts/fixtures still parse, compare stated identities with dated build records and run git diff
--check. Keep runtime source, native inputs, logs, measurements and the APK unchanged. Do not claim
a device rerun from a documentation check. The earlier Python/JVM conformance harness is absent;
its paths in the legacy contract identify historical tooling, not runnable repository commands.

## SponsorBlock presentation (build 123)

The existing 636 startup checks are unchanged. A separate 28-case check runs once with a live YouTube Context when the first SponsorBlock page opens. It checks named native resources, preference children and IDs, contrast, action touch targets, private-ID masking, selection state, color/opacity round trips, slider height, preset updates and weak-dialog cleanup. Device navigation, theme, keyboard and saved-color evidence is in [the UI session](../evidence/sponsorblock_ui_20261022/README.md). Production writes are not part of UI testing.

## Slider phone checks (build 127)

The 64 UI cases include the previous 28 presentation cases plus 36 slider geometry/range checks.
Phone failures in resource visibility, binary XML positioning and keyboard increments were fixed
before accepting code 127. Real light rendering was checked after YouTube's theme transition
settled; an interim dark screenshot was not counted as light proof. Landscape, RTL, TalkBack,
Android 9 and other devices remain untested. [Evidence](../evidence/sponsorblock_slider_device_20261022/README.md).
