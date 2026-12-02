# Downloads: abstract-caller fix, 1DM, the share sheet and 1440p-4320p in-app downloads (issue #22)

Apply these exact-root transactions to the release 1.4.2 store (commit `18d5f55`). The [manifest](manifest.json)
records every input/output root and store digest.

| Stage | Change |
| --- | --- |
| `00-deoptimize-concrete-callers.batch` | Shared helper `F828` deoptimizes every DexKit caller of a method before it is hooked. On the reporter's LSPosed 2.2.2 one caller of the Cronet plain-stream `build()` resolved to the abstract `org.chromium.net.UrlRequest$Builder.build()`, `deoptimize` threw `IllegalArgumentException: Cannot deoptimize abstract methods`, and the whole downloads discovery stopped (`Downloads discovery failed; native behavior preserved`). The helper now reads `Executable.getModifiers()` and skips a caller that is `abstract` or `native` (mask `0x500`): such a method has no code to inline or deoptimize, so it counts as done. Every other caller is deoptimized as before. The fix is in the shared helper, so every hook installed through it (downloads, the Music queue and others) gets it. |
| `01-external-downloaders.batch` | External downloads (`F322` in the 1.4.2 store). After Seal, YTDLnis and NewPipe the chain now tries 1DM+ (`idm.internet.download.manager.plus`), 1DM (`idm.internet.download.manager`) and 1DM Lite (`idm.internet.download.manager.adm.lite`). When none of them takes the link, Android's share sheet (`Intent.createChooser` on the same `ACTION_SEND text/plain` intent) opens instead of the old "Install Seal, YTDLnis or NewPipe" toast, so any installed downloader can receive it. A new switch, **Always ask which app** (`external_downloads_chooser`, off), skips the chain and opens the share sheet on every tap. The settings page (`F504`) gains that row and the External downloads summary names 1DM and the share sheet. The double-tap debounce, the canonical URL and the "no tokens, cookies or stream URLs" rule are unchanged. |
| `02-quality-list-1440-4320.batch` | In-app downloads, quality list (`F530` in the 1.4.2 store). The format list the module supplies in the offlineability renderer gains 4320p, 2160p and 1440p (YouTube's own offline format types 10, 9 and 8, which its `HD_1440`/`HD_2160`/`HD_4320` enum and type-to-height table already define) ahead of 1080p, 720p, 480p, 360p, 144p and audio. |
| `03-quality-list-always.batch` | Offlineability hook (`F714`): the module's list now replaces the format list every time instead of only when YouTube sent none, so the higher types are always offered to the dialog. Availability is still forced free by the existing per-format map; the dialog and offline header fields are unchanged. |
| `04-quality-height-limit.batch` | YouTube keeps only the offline types whose height is at or below a limit given to its offline quality controller's constructor (1080 on 21.47.483). A new guarded installer (run beside the other download installers, with the same failure handler) finds that constructor structurally: `<init>` with five parameters, the first `android.content.SharedPreferences` and the third `int`, that calls `Map.keySet()`; exactly one match is required, otherwise it logs `Downloads quality limit role unresolved/ambiguous; native limit kept`. Its hooker replaces the `int` with 4320 only when the downloads mode is in-app, the original limit is between 1 and 4319, and the shared Brainfuck AND3 gate agrees; it logs `Downloads quality limit raised to 4320p (was 1080p)`. YouTube still builds the dialog from the streams the video really has: a 2160p60 video offers 2160p and 1440p, not 4320p. |

New labels use English fallbacks like the other download strings; the branding archive is unchanged.

Use native `xaxc edit INPUT TRANSACTION OUTPUT`, then `xaxc verify OUTPUT REPORT` after each stage. `edit` can
exit 0 while writing a rejection record, so check that the output is a store (or render it with `xaxc edit`).
Batches name callees by handle against their stated root.

EXECUTED with XAX `f02b613` (ledger 0048): each stage applies and verifies; replaying all five stages from the 1.4.2
store reproduces the final store byte for byte; reapplying stage 00 to the final store is rejected
(`WORKSPACE-EXPECTED-ROOT`). Functions 883 → 888 (the share-sheet helper; the limit hooker, installer, wrapper and runner).
Device checks: [evidence](../../../../evidence/downloads_1dm_20261202/README.md).
