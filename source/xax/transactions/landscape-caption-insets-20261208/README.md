# Caption placement with a hidden shopping shelf

On YouTube 21.47.483, the subtitle overlay combines the player’s existing insets with a second rectangle supplied by the timely shelf controller. Setting the shelf frame to `GONE` leaves that second input active. The caption overlay then reserves the shelf's height even though the shelf is hidden.

YouTube ad startup resolves the caption inset method through the existing DexKit session. It requires the exact two-object signature, calls to `Rect.height()` and `Rect(int, int, int, int)`, and reads of the four rectangle edges. The supplied host APK has one method with that shape. With a unique match and two validated `Rect` arguments, the existing Brainfuck AND3 policy authorizes returning the first rectangle. YouTube's existing insets still position captions around its controls. Unexpected arguments pass to the native method. The [transaction manifest](manifest.json) records the XAX edit.

## Verification

| Status | Check |
| --- | --- |
| EXECUTED | The previous build on a Pixel 11 Pro reproduced raised captions on `VD77qMIEVUI` around 0:50. The native shelf frame was `GONE` while the caption container ended at the shelf’s top edge in the 2,856 × 1,280 landscape player. |
| EXECUTED | Static inspection of the installed YouTube 21.47.483 APK found one method matching the signature, rectangle calls, and edge fields. Its caller combines the timed shelf and player inset streams for captions. |
| EXECUTED | DexKit 2.3.0 built for Linux matched that same method with the production query on the pulled APK. This checked discovery on the desktop. |
| EXECUTED | The pinned XAX verifier passed. Independent replay matched the store byte for byte, and stale replay was rejected with `WORKSPACE-EXPECTED-ROOT`. |
| EXECUTED | `apksigner` verified the existing v2 signer for the 1.4.4 / 169 development APK, SHA-256 `bbb2eaa00fb6521d4d0f2026f5638fca25e02dc5982c2964ae0bcedf79c1526c`. Payload differences from the previous development build were limited to `classes.dex` and `classes2.dex`, and both DEX checksums verified. |
| BLOCKED | Caption placement and hook installation on the signed build. The Pixel 11 Pro was unavailable over ADB after the build. |

### Device follow-up

| Status | Check |
| --- | --- |
| EXECUTED | After reconnecting the Pixel 11 Pro, `adb install -r` succeeded and the installed package matched the signed APK digest above. YouTube 21.47.483 logged `Shopping shelf caption inset hook installed`, and all logged module self-checks passed. |
| MEASURED | On `VD77qMIEVUI` at about 0:50, the fullscreen caption container used all 1,280 px of the player height. It had ended at 1,064 px in the previous build. With controls hidden, the two-line caption window occupied y=1,036–1,184. With controls shown again, it moved above the seekbar to y=775–923. The shelf was `GONE` across the fullscreen re-entry. |
| EXECUTED | On the first fullscreen entry from paused portrait playback, the second caption line overlapped the seekbar until the controls were toggled. The subsequent re-entry positioned both lines above the seekbar. |

The same upstream heads were checked as for the [shelf fix](../landscape-commission-20261207/README.md#toolchain-pins). Pinned XAX 0048 verified and built the change. The BBC policy binaries and their budgeted ABI are retained, and the build used the native CLI without XAX-MCP.
