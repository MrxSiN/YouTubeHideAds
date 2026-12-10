# Home feed photo posts

The Android Home feed can render a swipeable community photo post as a generic RenderNext lockup. On YouTube 21.47.483, a carousel with a `1/10` counter remained visible after enabling **Hide posts**, refreshing Home, and restarting the app.

DexKit resolves the RenderNext item type and the feed's two collection insertion methods by structure. The post filter checks the row's own payload for the lockup template and the length-prefixed `FEpost_home` browse ID. The existing **Hide posts** preference and Brainfuck AND3 gate authorize omitting matched rows from a copy of the incoming collection. Missing or ambiguous bindings preserve host behavior. The [transaction manifest](manifest.json) records the native edit.

## Verification

| Status | Check |
| --- | --- |
| EXECUTED | Pinned XAX 0048 verified the store. Independent replay matched it byte for byte. Replay against the edited root was rejected. |
| EXECUTED | Eight desktop callback cases covered post rows, ordinary lockups, missing or malformed payloads, the off setting, a denied Brainfuck reply, and preserving the original collection. The desktop harness used host and Brainfuck adapters. |
| EXECUTED | `apksigner` verified the existing v2 signer. The installed 1.4.4 / 169 development APK matched SHA-256 `74db8e7ca4e5f530dd585a6e5a498084702b9ce6c4c3c45206ad4303cbb8b687`. |
| EXECUTED | On the Pixel 11 Pro, YouTube 21.47.483 logged `Feed post row filter installed` and `Feed post rows filtered`. The 72-case feed startup self-check passed and regular video cards remained visible. |
| EXECUTED | On the same APK, cold-starting with **Hide posts** off showed a `1/10` photo carousel immediately after the Kaiju video. Cold-starting with the setting on showed the same Kaiju video followed by the Boeing and Airbus video, with no carousel or empty space between them. The setting was left on. |
| NOT RUN | Other devices and YouTube versions. |

Upstream `main` heads matched the [shopping shelf toolchain inspection](../landscape-commission-20261207/README.md#toolchain-pins). The build used pinned XAX 0048 and the existing Brainfuck policy binaries. XAX-MCP was not used.
