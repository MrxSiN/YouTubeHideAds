# YouTube Music downloads on Pixel 8 Pro, 2026-12-13

Physical Pixel 8 Pro, Android 17, YouTube Music 9.49.53 and 1DM 20.0. The signed APK installed as an update. Its SHA-256 is `1a0e4e023f1338e7e0c433530eac37fcac6b7d1cf14fbaa38d36eec8dbf8f80d`. [Source and replay](../../source/xax/transactions/music-download-recovery-20261213/README.md).

| Status | Check | Result |
| --- | --- | --- |
| EXECUTED | Reproduce a persistent failed Music download | “Together Forever (2022 - Remaster)” showed the failed exclamation icon in Downloaded songs. A build that invoked Music's retry action left that entry in the failed state. |
| EXECUTED | Retry the same track on the final APK | One Download tap on the song's search menu resubmitted the native save. The log recorded a media GET and the exact song gained a completed checkmark in Downloaded songs. |
| EXECUTED | Three-dot menu on Home | The baseline Download row for “The Animal” showed the red Premium badge and trial text. The badge-only build hid both for “The Animal” and “How You Remind Me,” which completed a fresh download. The final APK's Home menu for “Criminal” showed the Download icon and title with both promotional elements absent. |
| EXECUTED | Fresh in-app download on the final APK | “Criminal” started from that Home menu and gained a completed checkmark. |
| EXECUTED | External handoff on the final APK | The same Home menu opened the M4A picker. 1DM accepted the transfer and saved `Criminal.m4a` without HTTP 403. |
| MEASURED | Completed M4A file on the phone | 4,144,532 bytes in the 1DM Music download folder. |
| EXECUTED | Download settings | Music showed the in-app and external toggles and the export action. **Download current song** was absent. |
| EXECUTED | Music startup | All 12 download protocol checks and all 15 Music Premium UI checks passed. |
| NOT RUN | Forced HTTP 403 on the final APK | The 1DM handoff completed at the first attempt. |

[Failed track before](failed-track.png) · [Recovered track after](recovered-track.png) · [Native resubmission log](native-resubmit.log)

The phone's download mode was restored with In-app downloads enabled and External downloads disabled.
