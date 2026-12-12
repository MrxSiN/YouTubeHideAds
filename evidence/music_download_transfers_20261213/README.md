# YouTube Music download checks on Pixel 8 Pro, 2026-12-13

Physical Pixel 8 Pro, Android 17, YouTube Music 9.49.53 and 1DM 20.0. The signed development APK installed as an update. Its SHA-256 is `04f4cca903b2df536e6e9b6c31525af5888260bc979cf98d719a40cbbb411586`. [Canonical store and replay](../../source/xax/transactions/music-download-transfers-20261213/README.md).

| Status | Check | Result |
| --- | --- | --- |
| EXECUTED | Music settings | The Downloads section showed both download mode switches and the export action. **Download current song** was absent. |
| EXECUTED | 1DM on the final APK | Search → video menu → **Download** → **Download with another app** opened 1DM with the M4A track. 1DM completed `Rick Astley - Together Forever (Official Video) [4K Remaster].m4a` without HTTP 403. |
| MEASURED | Completed 1DM file | 3,292,364 bytes, 203.384 seconds, one AAC track with 8,759 samples. |
| EXECUTED | Native Music transfer on the final APK | The same video’s menu triggered a native save. Music retried and reported `Error reading from network`. The in-app failure remains open. |
| EXECUTED | In-app transfer investigation | The prior build routed the tap for “Sick of It” and logged native transfer retries. A completed checkmark for that track was later observed in the library. The iOS-first test build routed “Falling Inside the Black” and “Together Forever (2022 - Remaster)” to Music’s library. Both entries ultimately displayed the download error icon. The iOS-first experiment was removed from the final APK. |
| NOT RUN | Controlled HTTP 403 on the final APK | The device test completed on the first 1DM attempt. No specific 403 response was forced to exercise the alternate-client branch. |

The phone’s original mode was restored with In-app downloads enabled and External downloads disabled.
