# Landscape shopping shelf

The existing Brainfuck filter removes `shopping_timely_shelf` content. Its native frame can stay visible in fullscreen if the activity becomes available after the startup listener attempts. The activity capture path (`F636`) now binds the existing layout listener on the main thread. When the listener binds to a different decor view (`F861`), it invalidates the cached shelf view so the next layout resolves the shelf in the new window. The [transaction manifest](manifest.json) records the native edit.

## Verification

| Status | Check |
| --- | --- |
| EXECUTED | Pinned XAX 0048 applied and verified the transaction. Independent replay matched the store byte for byte. Reapplying the transaction was rejected with `WORKSPACE-EXPECTED-ROOT`. |
| EXECUTED | The signed development APK used version 1.4.4 / 169 and SHA-256 `220ef65b5f4e98f1cad4e8eaafee978ef43009683fb8e7c852474e568b86d04`. `apksigner` verified the existing v2 signer. APK payload comparison showed changes in `classes.dex` and `classes2.dex` only. |
| EXECUTED | Pixel 11 Pro, YouTube 21.47.483, video `VD77qMIEVUI`. The published 1.4.4 APK showed the empty frame in landscape. With the development APK, `Player timely shelf hidden` was logged, the frame was `GONE`, and the box disappeared. The same frame stayed `GONE` after exiting and re-entering fullscreen. Captions and playback controls were visible. |
| EXECUTED | All YouTube startup self-checks passed on the development APK. |
| NOT RUN | Other devices, YouTube versions, and YouTube Music. |

## Toolchain pins

Upstream `main` heads checked were XAX `b9108b768c86eeb1c266f1fbc3ed818e183e3a23`, BBC `b1c7e0fc118317fc003190b2d8cad5f585519d3b`, and XAX-MCP `58f7adf8e58c1ae11114f5d217a101ca65c4f6e9`. The pinned XAX 0048 compiler verified, replayed, and built the change. Updating it requires a separate replay and APK comparison. BBC's current shared-library path still requires a 65,536-cell tape and ignores the instruction budget, so the packaged 4,096-cell budgeted policies stay pinned. The build used the native CLI without XAX-MCP.
