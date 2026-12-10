# Release 1.5.0 checks, 2026-12-10

APK `YouTubeHideAds-v1.5.0.apk`, SHA-256 `36c7065c2be2362b1531e307235b3ed53bfdba19ef0dc76a33248c45a724411e`, versionCode 170, signer
`1218cf622afdf8ecec0d46b7a13b6377013d865ec7dc86303098a27a065e4c0f`, from store SHA-256
`0880f436cc0535ecdcffb50c4f6bb5d3e6afd413b6495df201a71d145506c7aa` ([transactions](../../source/xax/transactions/release-1.5.0/README.md)).

| Status | File | What it shows |
| --- | --- | --- |
| EXECUTED | `pixel8-youtube-music-startup.log` | Pixel 8 Pro, YouTube 21.47.483 and Music 9.47.52, installed as an update: 18 self-checks pass, every hook installs. |
| EXECUTED | `pixel11-youtube-music-startup.log` | Pixel 11 Pro, YouTube 21.49.127 and Music 9.47.52: 18 self-checks pass; Premium offer unresolved (view removed in 21.49). |
| EXECUTED | — | Runtime: Pixel 8 Pro Home `Feed post rows filtered` ×19, feed ad components replaced, `Video ad suppressed`; Pixel 11 Pro `Shorts post removed`, sponsored Shorts removed; no crash on either. |
| NOT RUN | — | Non-English locale in-app checks. |
