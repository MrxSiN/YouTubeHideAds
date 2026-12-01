# YouTube 21.47.483 discovery fixes and Music settings UI

Apply these exact-root transactions to the release 1.4.1 store (commit `003710e`). The
[manifest](manifest.json) records every input/output root and store digest.

| Stage | Change |
| --- | --- |
| `00-background-kids-shape.batch` | Background playback, kids-policy controller. YouTube 21.46+ changed it from public final `void(int, PlayerEnum, ref)` to private final `void(int, boolean, boolean, boolean, ref)`, so the `VILL` query found nothing and the whole feature stayed native. New `@kids_pick` keeps the legacy query and, only when it is not unique, queries `protoShorty("VIZZZL")` with numbers 5, 19 and 3 (the policy literals). New `@kids_shape` replaces the inline legacy checks: three parameters, the second the discovered player enum, the third a reference, public final; or five parameters, the fifth a reference, final and not static. Everything else in `F761` is the 1.4.1 graph. The kids hook (`F726`) is unchanged: its `arg1/arg2 != null` test holds for both shapes (boxed booleans in the new one), and it still needs the regular-player context and the AND3 reply. |
| `01-downloads-offline-anchor.batch` | Downloads, offline player-response role. YouTube 21.47 removed the anchor string `Some error occurred when reading from the cache player response`. New `@offline_find` keeps that query and, only when it is not unique, anchors `Shared in-flight offline player request did not complete for ` with the same `LL` shorty (unique on 21.47.483: `arjx.c(arjv)allx`). The downstream `fromBytes` resolver is unchanged and still resolves one method (`as([BJ)Lallx;`; its sibling `at` lacks the `invoke-static, move-result-object, check-cast` run). |
| `02-music-settings-entry.batch` | Music Settings entry. The "Settings" row now inflates Music's own `preference_material` layout (icon, summary and widget frame hidden), so its label lines up with Music's rows; the old builder remains the fallback when the layout is absent. The entry was attached only from `SettingsCompatActivity.onWindowFocusChanged(true)`, so after a sub-page (General, Playback…) and Back, Music rebuilt its list without it and a tap at its old place opened General. A protective after-hook on `SettingsHeadersFragment.onViewCreated(View, Bundle)` (Music's root settings page) now finds `list_container` in each new view and runs the existing attach, which de-duplicates by tag. It is installed through the completed-future guard; a missing class only logs `Music settings root page hook unavailable` and the focus hook still works. |
| `03-music-theme-colors-inset.batch` | Music page look. In Music only (package check): rows from `preference_material` and section titles use a 24 dp start inset (Music's measured 72 px row inset; YouTube keeps 16 dp), and the page and menu background color is `#000000` (YouTube Music has only a dark theme; its own settings pages measure pure black, while its `yt_sys_color_baseline_base_background` and `ytBaseBackground` resolve to `#0F0F0F` in the page's context). This stage also added an Android-attribute color fallback; stage 04 removes it. |

| `04-trim-dead-work.batch` | Removes work the earlier stages left behind. Background discovery no longer runs the old inline kids checks that `@kids_shape` replaced (15 nodes: `getModifiers`, a `getParameterTypes` array allocation, two array loads, `isPrimitive`, `Objects.equals` and their compares). The color resolver core returns to the 1.4.1 body: both hosts define all seven YouTube color attributes, so the Android-attribute fallback from stage 03 could never run; the Music black-background wrapper stays. One function fewer (884 → 883). |

The fallbacks in 00 and 01 are tried only after the legacy fingerprint fails to be unique, so builds that already
resolved keep their exact roles. Names such as `rpp.s` and `arjx.c` are observations, not selectors.

A generic shape-tolerant retry inside the shared string+shorty helpers was tried and dropped: one downloads resolver
probes those helpers with a shape it expects to be absent, the retry turned that absence into a wrong match, and
`Downloads offlineability hook installed` disappeared on 21.47.483 (EXECUTED on device). Shared helpers keep their
exact semantics; fallbacks stay per role.

Use native `xaxc edit INPUT TRANSACTION OUTPUT`, then `xaxc verify OUTPUT REPORT` after each stage. `edit` can
exit 0 while writing a rejection record, so check that the output is a store (or render it with `xaxc edit`).
Batches name callees by handle against their stated root.

EXECUTED with XAX `f02b613` (ledger 0048): each stage applies and verifies; replaying all five stages from the 1.4.1
store reproduces the final store byte for byte; reapplying a stage to a later store is rejected
(`WORKSPACE-EXPECTED-ROOT`). Stages 00 and 01 were also verified with the 0036 compiler.
Device checks: [evidence](../../../../evidence/youtube_2147_20261201/README.md).
