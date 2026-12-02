# Downloads fix and 1DM / share-sheet external downloads, 2026-12-02

Development build from [these transactions](../../source/xax/transactions/downloads-1dm-20261202/README.md)
([build record](build.json)), for [issue #22](https://github.com/MrxSiN/YouTubeHideAds/issues/22).
Pixel 8 Pro, Android 17, Vector 2.2, YouTube 21.47.483, YouTube Music 9.47.52.

| Check | Result |
| --- | --- |
| Both stages apply and `xaxc verify` with XAX `f02b613`; replay from the 1.4.2 store is byte-identical; a stale replay rejects | EXECUTED |
| YouTube startup: every self-check passes; both Cronet plain-stream hooks, all download hooks and background playback hooks install ([log](youtube-21.47.483-startup-dev.log)) | EXECUTED |
| Music startup: download, Audio/Video queue (its deoptimization step goes through the changed helper), background and Premium hooks install ([log](music-startup-dev.log)) | EXECUTED |
| Settings page shows **Always ask which app** under External downloads, with the new summary | EXECUTED |
| External downloads on, no Seal/YTDLnis/NewPipe/1DM installed, Download from a video's ⋯ menu: Android's share sheet (`com.android.intentresolver/.ChooserActivityLauncher`) opens with `https://www.youtube.com/watch?v=19AtPWz66ug`; the old toast no longer appears | EXECUTED |
| The reporter's failure (`Cannot deoptimize abstract methods: UrlRequest$Builder.build()` on LSPosed 2.2.2) | NOT RUN: this phone runs Vector, where both callers resolve to concrete methods and discovery already passed. The fix is checked by construction: abstract and native callers are skipped before `deoptimize`. |
| Sending to an installed 1DM+, 1DM or 1DM Lite | NOT RUN: none installed. The same `F97` path as Seal/YTDLnis/NewPipe is used with their package names. |
| **Always ask which app** on (with External downloads on), Download tap | EXECUTED: the share sheet opens, no crash. With no listed downloader installed this cannot be told apart from the fall-through path. |

The share-sheet screenshot is not kept because it shows personal contacts. Both switches were set back
off afterwards.

## Second development build: external managers and in-app downloads above 1080p

Store `5c1f017e…d24d` (stages 02-04), APK SHA-256 `3310676e66adf86e86e531921218c7cff3ac17e6a2e65d65394d2266c5733012`,
same phone. 1DM (`idm.internet.download.manager`) and Free Download Manager (`org.freedownloadmanager.fdm`) installed.

| Check | Result |
| --- | --- |
| External downloads on, Always ask off, Download tap | EXECUTED: the intent goes straight to 1DM (`pkg=idm.internet.download.manager`); 1DM has two share targets of its own (downloader and browser), so Android asks which; "1DM" then opens 1DM with the link. 1DM's own first-run prompts were left alone. |
| Always ask on, Download tap | EXECUTED: the share sheet lists both 1DM and Free Download Manager. |
| Investigation | YouTube 21.47.483 defines offline types `HD_1440`=8, `HD_2160`=9, `HD_4320`=10 and maps them to 1440/2160/4320; its quality controller keeps only types at or below a constructor limit, 1080 here. The public stream response for the test video has plain 2160p60 VP9, VP9.2 HDR and AV1 streams. Adding types to the list alone did not change the dialog (EXECUTED, experiment build `a30ee2b4…`, and with the list always replaced, `f68c9588…`). |
| Limit hook | EXECUTED: `Downloads quality limit hook installed`, then `raised to 4320p (was 1080p)` ([log](youtube-quality-limit.log)). |
| Download dialog, `LXb3EKWsInQ` (4K60 HDR) | EXECUTED: 2160p 927 MB, 1440p 529 MB, 1080p 196 MB … audio 5 MB; no 4320p, which the video does not have. |
| 2160p download | EXECUTED: YouTube's offline database shows itag 701 (AV1 2160p60 HDR) 966,132,483 of 966,132,483 bytes plus audio itag 251, complete. Online playback afterwards selected 2160p60 HDR. |
| Playing the download with the network off | First try NOT RUN: turning Wi-Fi off also cut wireless ADB. Then EXECUTED with YouTube's app uid blocked by root `iptables`/`ip6tables` REJECT rules (the feed no longer loads): from Downloads, the video plays through `c2.google.av1.decoder` at width 3840, the module logs `selected 2160p60 HDR`, and frames advance ([log](youtube-2160p-offline-playback.log)). Both rules were removed afterwards. |
| Dialog on a 1080p-only video (`19AtPWz66ug`, public streams 144-1080) | EXECUTED: 1080p 48 MB, 720p, 480p, 360p, 144p, audio; nothing above 1080p. |
| Dialog on an 8K video (`N1-Jmq7BLFE`, public streams include 4320p AV1) | EXECUTED: 2160p 989 MB, 1440p 561 MB and below; no 4320p. YouTube's own player quality menu on this phone also stops at 2160p60 HDR, so the 8K AV1 stream is filtered by the host's device capability check, not by the module. 4320p download on a phone that plays 8K: NOT RUN. |
| Music with this build | NOT RUN. |

## Third development build: lower download cost (stage 05)

Store `9c9a30c9…a116` (root `56718db6…5002`, stages 00-05, 885 functions), APK SHA-256
`75881644a43f7e3e13f15a79f4b0cecd3abfe9177a3fc39b1499271fba99cd5f` (4,641,263 bytes), same phone and apps as above,
1DM and Free Download Manager installed, Vector.

| Check | Result |
| --- | --- |
| Replay 00-05 from the 1.4.2 store with XAX `f02b613`: byte-identical store; `xaxc verify` passes; reapplying 05 rejects (`WORKSPACE-EXPECTED-ROOT`) | EXECUTED |
| Application DEX (`classes2.dex`, SHA-256 prefix `17e1f75c835116ba`) | MEASURED: 662,260 bytes; stage 04 build 662,616 (−356); 1.4.2 660,500 (+1,760). The other three DEX files are unchanged. |
| Quality-limit installer (DexKit constructor search) | MEASURED: about 16 ms on the first launch after install (cold DexKit cache), about 1 ms when warm. |
| YouTube startup self-checks | EXECUTED: all pass. |
| Download dialog on the 8K video (`N1-Jmq7BLFE`) | EXECUTED: unchanged, 2160p 989 MB, 1440p … audio. |
| External downloads on, Always ask off, Download tap | EXECUTED: goes straight to 1DM (1DM's own two-target resolver appears, as before). |
| Always ask on, Download tap | EXECUTED: the share sheet lists 1DM and Free Download Manager. |
| Music startup | EXECUTED: clean. |
| Gating the quality-limit installer on the downloads mode at install time | EXECUTED and reverted: `ActivityThread.currentApplication()` is not set yet when installers run, so the gate always skipped the hook. Not in the store; the mode check stays in the hooker. |
| Review of the other touched functions | No change: the caller-deoptimization helper's `Executable.getModifiers()` runs once per caller at hook install next to `deoptimize` itself; the limit installer is one DexKit query; the limit hooker runs when YouTube constructs its offline quality controller, not per item; the settings rows are built when the page opens. None is on a per-feed-item or per-frame path. |

Preferences restored afterwards: in-app downloads on, external downloads off, Always ask off.
