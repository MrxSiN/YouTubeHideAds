# Hot-path optimization, 2026-12-10

Development build 1.4.4 (169) from store SHA-256 `6998346206e181ec2479a1e23da74ce966523f033696edd2588e19dd97d834fa`
([transactions](../../source/xax/transactions/optimize-20261210/README.md)), APK SHA-256
`80fa39ecc8e0fd918dc445d801ef0e1f7f776c85181b1940f098d80419a5975d`, installed on both phones.

| Status | File | What it shows |
| --- | --- | --- |
| EXECUTED | `pixel8-startup-home.log` | Pixel 8 Pro, YouTube 21.47.483: startup self-checks pass, `Feed post rows filtered` ×10 while scrolling Home. |
| EXECUTED | `pixel11-startup-home.log` | Pixel 11 Pro, YouTube 21.49.127: startup self-checks pass, `Feed post rows filtered` ×19 and feed ad components replaced while scrolling Home. |
| EXECUTED | `pixel11-shorts-30.jpg`, `pixel11-shorts.log` | 30 Shorts with no post; `Shorts post removed` ×3. |
| EXECUTED | `pixel11-swipe-sides.jpg` | Brightness → volume → brightness (36, 68, 92) inside the 16:9 area. |
| EXECUTED | `pixel8-shorts-30.jpg`, `pixel8-shorts-30-counters.jpg` | **Hide posts in Shorts** on: 30 Shorts, no `1/N` counter or Post chip; `Shorts post removed` logged. |
| EXECUTED | `pixel8-swipe-sides.jpg` | Brightness → volume → brightness: the indicator switches side and level (38, 64, 96) inside the 16:9 area. |
| MEASURED | — | `classes2.dex` +372 bytes; APK size unchanged. |
| NOT MEASURED | — | Per-call latency and allocations. |
| NOT RUN | — | YouTube Music. |
