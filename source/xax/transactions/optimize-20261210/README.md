# Hot-path optimization of the changes since 1.4.4

Two exact-root native transactions on the [Shorts posts, diagnostics and swipe indicator store](../shorts-posts-20261210/README.md)
(store SHA-256 `e9029589…b069`). The [manifest](manifest.json) records every root and digest. They change only
functions added or edited since the `v1.4.4` tag that run per feed insertion, per Shorts sequence entry or per
touch move. Behavior is unchanged.

| Stage | Function role | Change |
| --- | --- | --- |
| `00-shorts-method-slot.batch` | Shorts feed removal installer | `ShortsBindings` grows from 8 to 9 slots; slot 8 holds the cached `toByteArray` Method. Startup work is otherwise identical. |
| `01-hot-paths.batch` | Home feed insertion (post row filter) | Scans the incoming collection with its iterator and copies it into an `ArrayList` only when a post row is present. Before, every insertion copied the whole collection. |
| | Home feed row classifier | Tests the plain `FEpost_home` literal first. Only rows that contain it build the exact `0x0B`-prefixed browse ID (`valueOf(char)` + `concat`) and then test the lockup template. Before, every row built that string and ran both searches. A single `"\u000bFEpost_home"` constant is not possible: the JVM backend accepts only printable string constants (`XAX.JVM.DESCRIPTOR`, `JVM-LDC-STRING`). |
| | Shorts entry is a post | Looks up the protobuf-lite `toByteArray` Method once per process (slot 8) instead of a `getMethod` and a `Class[0]` per entry. |
| | Swipe indicator update | Reads the indicator's current gravity and start/end margins and writes them, with `setLayoutParams` (a layout request), only when they differ. During a swipe they normally match, so a touch move no longer requests a layout. The live-chat offset still applies, because it changes the end margin. |

Startup and hook installation are unchanged apart from the one extra array slot. The shared AND3 gate, which
allocates three byte arrays and makes a JNI call per decision, predates 1.4.4 and is left as is. Every rewritten
function calls it no more often than before.

The XAX workspace keeps a batch's own call to a function it also replaces pointing at the old version. So a
supplied caller names a replaced callee by its `@` definition, never by its `F` handle; the first attempt left the
old row classifier reachable. The JVM backend's printable-constant rule rejected a second attempt at build time.

## Verification

| Status | Check |
| --- | --- |
| EXECUTED | Pinned XAX `f02b613` (ledger 0048): both stages edit and verify; replaying them reproduces the final store byte for byte (SHA-256 `69983462…34fa`); reapplying stage 01 is rejected (`WORKSPACE-EXPECTED-ROOT`). |
| MEASURED | Application DEX `classes2.dex` 718,684 → 719,056 bytes (+372) for the cache and guard branches; APK size unchanged (4,691,603 bytes). Rebuilding the pre-optimization store reproduced its earlier APK byte for byte. |
| EXECUTED | Pixel 8 Pro, YouTube 21.47.483: all startup self-checks pass; Home scroll logged `Feed post rows filtered` ×10; with **Hide posts in Shorts** on, 30 Shorts showed no post counter or Post chip and `Shorts post removed` was logged; swipe indicators switched brightness → volume → brightness with correct levels inside the 16:9 area; no crash. |
| EXECUTED | Pixel 11 Pro, YouTube 21.49.127: startup self-checks pass and every hook installs except Premium offer (view removed by YouTube); Home scroll logged `Feed post rows filtered` ×19; 30 Shorts with no post and `Shorts post removed` ×3; swipe indicators switched sides with correct levels inside the 16:9 area; no crash. |
| NOT MEASURED | Per-call latency and allocation counts on device; the claims above follow from the removed operations. |
| NOT RUN | YouTube Music. |

[Evidence](../../../../evidence/optimize_20261210/README.md).
