# Background playback on YouTube 21.51 and truthful diagnostics

Fixes [issue #34](https://github.com/MrxSiN/YouTubeHideAds/issues/34). YouTube 21.51 removed experiment `45770945`.
Background playback required it, so none of its hooks were installed. Compatibility & diagnostics still showed OK,
because it looked for the player observer line, which is logged before those hooks.

`01-background-playback-and-diagnostics.batch`

- **Background playback:** the foreground resume role no longer decides whether the feature installs. When the flag
  exists, it is overridden as before. Otherwise the unique `void` no-argument method that uses number `314951` is
  hooked. If neither is found, only automatic resume is left to YouTube.
- **Exclusive audio (Music):** the external audio controller is found by its prototype and three library calls. The
  previous exact opcode run no longer matched Music 9.51.51.
- **Diagnostics:** a feature shows OK only when every hook it needs was installed. Return YouTube Dislike and DeArrow
  now record their events for this page. Music has its own feature list, opened from the end of the module's page.

`02-dexkit-2.3.1.batch` pins DexKit 2.3.1 `libdexkit.so`
(SHA-256 `87cd13b54a1b97b408e602e9566a4f228d340e23a85382d13dfddf914b83eb91`). Its Java classes match 2.3.0.

**EXECUTED** with the pinned XAX compiler: both stages applied, the final store verified, an independent replay gave the
same bytes, and applying stage 01 to the final store was rejected with `XAX.WORKSPACE.STALE_ROOT`.
[Roots and hashes](manifest.json) · [device checks](../../../../evidence/background_diagnostics_20261227/README.md).
