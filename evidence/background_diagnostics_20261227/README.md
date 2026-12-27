# Background playback and diagnostics, 2026-12-27

Pixel 8 Pro and Pixel 11 Pro, Android 17, Vector 2.2, YouTube 21.51.370, YouTube Music 9.51.51.
Development APK (still labelled 1.5.1/171) SHA-256 `1bf4dfc359b7a1d0a1efc86d95721e3fefdc412798ede1eb47d1b0f47f725536`, built from store SHA-256
`9ccc372ed3072d29881e051f50e97724ff0daa7b1decf323a5fbac8f2ae5542b` by the XAX compiler with SHA-256
`9f04325a8162accc5070a0f61939e90ecaa1c73c5a2b5c28d0ce83524bb180d8`. `apksigner` verified its v2 signature.
[Transaction](../../source/xax/transactions/background-diagnostics-20261227/README.md).

"Audio continues" means the app's media session was PLAYING and Android listed a started audio player for that app.

| Status | Device | Check | Result |
| --- | --- | --- | --- |
| EXECUTED | Pixel 8 Pro | Release 1.5.1, YouTube, press Home | Audio stopped (session STOPPED, no audio player). Log: `Background playback roles unresolved/ambiguous`. |
| EXECUTED | Pixel 8 Pro | This build, YouTube, Home and then screen off | Audio continues. |
| EXECUTED | Pixel 8 Pro | This build, Music, Home and then screen off | Audio continues. Exclusive audio hooks installed and authorized. |
| EXECUTED | Pixel 8 Pro | Diagnostics page in YouTube and in Music | Every feature row read OK, matching the startup logs. |
| EXECUTED | Pixel 11 Pro | This build, Music, Home and then screen off, phone locked | Audio continues. |
| EXECUTED | Pixel 11 Pro | This build, YouTube, Home and then screen off | Audio continues. Earlier attempts with the phone locked did not start the video. |
| EXECUTED | Pixel 11 Pro | Diagnostics page in YouTube and in Music | Every feature row seen read OK. Music's Premium promotions row was scrolled past without being read. |

These two checks used earlier builds of the same change, before the Music diagnostics link was added:

| Status | Device | Check | Result |
| --- | --- | --- | --- |
| EXECUTED | Pixel 8 Pro | Background playback switched off, press Home | Audio stopped, as in stock YouTube. The switch was turned back on. |
| EXECUTED | Pixel 8 Pro | Test-only build with one background role made impossible to find | The Background playback row read **Not detected**; the other rows shown with it read OK. |

Startup logs: [Pixel 8 YouTube](pixel8-youtube-startup.log), [Pixel 8 Music](pixel8-music-startup.log),
[Pixel 11 YouTube](pixel11-youtube-startup.log), [Pixel 11 Music](pixel11-music-startup.log).

**Limits**

- OK means the hooks were installed. Apart from background playback, features were checked at startup, not each in use.
- Two earlier playback readings on the Pixel 8 Pro (one per app, soon after installing an update) showed PAUSED while an
  audio player was active, with almost no module log. The log buffer had already dropped the startup lines. The cause of the PAUSED
  reading was not found, and it did not recur in the later runs.
- YouTube resuming a video after a Short opened over it is closed: **NOT RUN**.
- `Premium offer unresolved` is expected: YouTube removed that view in 21.49.
