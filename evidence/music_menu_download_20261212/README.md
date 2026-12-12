# YouTube Music song menu downloads on Pixel 8 Pro, 2026-12-12

Physical Pixel 8 Pro, Android 17, YouTube Music 9.49.53 and 1DM 20.0. ADB installed the
signed development APK as an update. Its SHA-256 is
`8e16d95df80af800e60e9ec691a6fdd20dbcfbac284516a8412552aa134fbb99`.
[Native transactions and canonical store](../../source/xax/transactions/music-menu-download-20261212/README.md).

| Status | Check | Result |
| --- | --- | --- |
| EXECUTED | Build, replay and startup | The pinned XAX compiler verified and built the source. A fresh transaction replay reproduced the canonical bytes and a stale replay was rejected. The installed build passed all 12 download protocol checks. |
| EXECUTED | Original Premium sheet | The baseline opened the Premium sheet on the native Download tap. The final build redirected the Download tap from Home’s song menu and the top video result’s menu in Search, then closed the native menu. |
| EXECUTED | In-app download | “Falling Inside the Black” from Home and “Together Forever (2022 Remaster)” from the top video result entered the native download flow on the final build and later showed the library’s error icon. On the preceding build, the song “Together Forever” from Search and its extended mix completed in Downloaded songs. “Zombie” entered the library and later showed a download error. |
| EXECUTED | External downloader | The final build opened the picker with Audio only M4A selected from Home and Search and handed the selected stream to 1DM. 1DM reported HTTP 403 for “Sick of It” and on the final “Never Gonna Give You Up (2022 Remaster)” attempt. The preceding build’s Search menu handoff saved the latter as a 3,458,673-byte M4A in 1DM. |
| NOT RUN | Other app versions and download managers | Device testing used the Music and 1DM versions listed above. |

The phone’s original Music mode was restored after testing, with In-app downloads enabled and External downloads disabled.
