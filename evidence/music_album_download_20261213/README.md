# YouTube Music album downloads on Pixel 8 Pro

Physical Pixel 8 Pro with YouTube Music 9.49.53. The signed test APK installed as an update.
Its SHA-256 is `7726935b8b46edebc5d6d69a504b8cfd20d37c6893c6e67fe0bf3a1ca3a23908`.
[Source and replay](../../source/xax/transactions/music-album-download-20261213/README.md).

| Status | Check | Result |
| --- | --- | --- |
| EXECUTED | Baseline album Download button with In-app downloads on | “Guitar Dreamers Perform The Cranberries (Instrumental)” opened the Premium trial sheet. |
| EXECUTED | Same album on the signed update | One tap showed Downloading on the album page. Music later showed Download complete. |
| EXECUTED | External downloads with Always ask which app on | The Download button on “No Need to Argue” opened Android's share sheet with a link. |
| EXECUTED | Music startup | All 12 download protocol and 15 Premium UI self-checks passed. The album header hook installed. |
| NOT RUN | External album transfer | The check stopped at Android's share sheet. |

[In-app routing log](in-app-routing.log)
