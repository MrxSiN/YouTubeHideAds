# Downloads: abstract-caller fix, 1DM and the share sheet (issue #22)

Apply these exact-root transactions to the release 1.4.2 store (commit `18d5f55`). The [manifest](manifest.json)
records every input/output root and store digest.

| Stage | Change |
| --- | --- |
| `00-deoptimize-concrete-callers.batch` | Shared helper `F828` deoptimizes every DexKit caller of a method before it is hooked. On the reporter's LSPosed 2.2.2 one caller of the Cronet plain-stream `build()` resolved to the abstract `org.chromium.net.UrlRequest$Builder.build()`, `deoptimize` threw `IllegalArgumentException: Cannot deoptimize abstract methods`, and the whole downloads discovery stopped (`Downloads discovery failed; native behavior preserved`). The helper now reads `Executable.getModifiers()` and skips a caller that is `abstract` or `native` (mask `0x500`): such a method has no code to inline or deoptimize, so it counts as done. Every other caller is deoptimized as before. The fix is in the shared helper, so every hook installed through it (downloads, the Music queue and others) gets it. |
| `01-external-downloaders.batch` | External downloads (`F322` in the 1.4.2 store). After Seal, YTDLnis and NewPipe the chain now tries 1DM+ (`idm.internet.download.manager.plus`), 1DM (`idm.internet.download.manager`) and 1DM Lite (`idm.internet.download.manager.adm.lite`). When none of them takes the link, Android's share sheet (`Intent.createChooser` on the same `ACTION_SEND text/plain` intent) opens instead of the old "Install Seal, YTDLnis or NewPipe" toast, so any installed downloader can receive it. A new switch, **Always ask which app** (`external_downloads_chooser`, off), skips the chain and opens the share sheet on every tap. The settings page (`F504`) gains that row and the External downloads summary names 1DM and the share sheet. The double-tap debounce, the canonical URL and the "no tokens, cookies or stream URLs" rule are unchanged. |

New labels use English fallbacks like the other download strings; the branding archive is unchanged.

Use native `xaxc edit INPUT TRANSACTION OUTPUT`, then `xaxc verify OUTPUT REPORT` after each stage. `edit` can
exit 0 while writing a rejection record, so check that the output is a store (or render it with `xaxc edit`).
Batches name callees by handle against their stated root.

EXECUTED with XAX `f02b613` (ledger 0048): each stage applies and verifies; replaying both stages from the 1.4.2
store reproduces the final store byte for byte; reapplying stage 00 to the final store is rejected
(`WORKSPACE-EXPECTED-ROOT`). Functions 883 → 884 (the share-sheet helper).
Device checks: [evidence](../../../../evidence/downloads_1dm_20261202/README.md).
