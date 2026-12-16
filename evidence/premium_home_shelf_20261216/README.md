# Premium Home shelf and review fixes, 2026-12-16

Pixel 8 Pro (husky) and Pixel 11 Pro (grizzly), Android 17, Vector 2.2, YouTube 21.49.127, YouTube Music 9.50.51.
Production test APK SHA-256 `58c88ca23dce78657aa944627f77ccfdc4c75061989d4029f104cf7e4dcee27e`. The self-check
APK (not for release) is `c57048ff9890de02d42e4b9141c61196c8a7fe91ee43d5b1a23ebfe5450dca9e`.
[Shelf transaction](../../source/xax/transactions/premium-home-shelf-20261216/README.md) ·
[album hook fix](../../source/xax/transactions/review-fixes-20261216/README.md).

| Status | Check | Result |
| --- | --- | --- |
| EXECUTED | Before the change, Pixel 8 Pro Home feed | The 1.5.0 build showed the "Download, watch offline, and game on with YouTube Premium" shelf (Featured videos, Try 1 month button). |
| EXECUTED | Diagnostic builds that logged feed rows and their payloads | Ordinary Mix rows hold `SPunlimited` from **Play next in queue**, so the browse ID alone is not enough for rows. Home rows were `lockup.eml-fe` RenderNext items or ad layouts. |
| EXECUTED | Self-check build on Pixel 8 Pro | `Premium shelf self-check (expected 3)=3`; all other startup self-checks passed. |
| EXECUTED | Production build on Pixel 8 Pro | All startup self-checks passed. Five ad layouts were replaced while scrolling Home, and there were no crashes. |
| EXECUTED | Production build on Pixel 11 Pro | The build installed and YouTube started with the startup self-checks passing and no crashes. The phone was locked, so the feed was not inspected. |
| EXECUTED | YouTube Music on Pixel 8 Pro | The album header hook installed first, followed by the bottom-sheet and menu opener hooks. All 12 download protocol and 15 Premium UI self-checks passed. |
| BLOCKED | Live Premium shelf removal | YouTube did not serve the shelf again in about 30 cold starts with diagnostic builds. |
