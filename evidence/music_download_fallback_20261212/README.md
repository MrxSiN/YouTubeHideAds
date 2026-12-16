# YouTube Music downloads on Pixel 8 Pro, 2026-12-12

Physical Pixel 8 Pro, Android 17, YouTube Music 9.49.53 and 1DM 20.0. The signed development APK
installed as an update. APK SHA-256
`2f69bd7aa93b1b7f4e6f9731b6a721b178e678cd2ff4f94726b0f38b9c1ee8af`.
[Native transaction and store hashes](../../source/xax/transactions/music-download-fallback-20261212/README.md).

| Status | Check | Result |
| --- | --- | --- |
| EXECUTED | Final Music startup | All 12 downloads protocol checks passed and the download hooks installed. |
| EXECUTED | Music offline library, `09LTT0xwdfw` | The in-app action dispatched the native save command. The final build showed the test track with the completed checkmark in **Downloaded songs**. The preceding test build also logged a registered plain-stream GET for this download. |
| EXECUTED | **Save to phone**, `09LTT0xwdfw` | On the preceding build, the selected-by-default M4A was saved under `Download/YouTube`. The final build retains the same save path. |
| EXECUTED | External mode, `09LTT0xwdfw` | With **External downloads** enabled, the final build selected **Audio only · M4A** by default and opened 1DM's single-file dialog. 1DM saved the track under its Music folder with the title and `.m4a` extension. |
| MEASURED | File identity | Both files contained 3,522,673 bytes and had the same SHA-256. The audio-only MP4 container reported AAC, 9,372 samples and 217.6174 s. |
| NOT RUN | Forcing the native iOS fallback on the phone | The native source supplied a usable response during the device test. |
| NOT RUN | Other external download managers | The handoff test used 1DM. |

The initial device build exposed an app-context read during the startup self-check that prevented
the download hooks from initializing. The final build guards the context and checks the Music host
only for an iOS client URL. Music's original mode was restored after the external test.
