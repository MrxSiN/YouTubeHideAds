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
