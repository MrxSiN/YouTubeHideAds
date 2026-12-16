# Hide YouTube Premium shelves in the Home feed

YouTube 21.49 can show a Home feed shelf such as "Download, watch offline, and game on with YouTube Premium":
a **Featured** carousel of ordinary videos with a **Try 1 month** button that opens the Premium page.

The shared component hook already asks `F365` whether a component is a Premium promotion. `F365` now
also calls `@premium_home_shelf` with the component path and the component's own payload (at most 1 MiB).
It matches when all of these hold:

- the path is the root of a `horizontal_shelf` or `horizontal_shelf_slots` element, not a video inside it;
- the payload holds the Premium browse ID `SPunlimited`;
- the payload holds neither `FEhistory` nor `FEplaylist_aggregation`, the History and Playlists shelves.
  These can hold `SPunlimited` through a playlist's **Play next in queue** item.

The existing **Premium promotions** switch (default on, under Hide ads) and the Brainfuck AND3 gate (`F59`)
authorize the removal, which reuses the EmptyComponent replacement. Anything else is left alone.
The rule follows Morphe's `AdsFilter` Premium shelf filter
([`b3a2b2317`](https://github.com/MorpheApp/morphe-patches/commit/b3a2b2317)). Morphe also skips shelves on the
Premium page itself. This hook has no browse-ID context, so a shelf on that page that matches would also be hidden.

The check starts with `startsWith("horizontal_shelf")`, so other components skip the regular expression and the
payload decode.

| Status | Check |
| --- | --- |
| EXECUTED | Pinned XAX `f02b613`: the batch verified, an independent replay of both 2026-12-16 stages reproduced the store byte for byte, and applying this batch to its own output was rejected (`WORKSPACE-EXPECTED-ROOT`). [Roots and hashes](manifest.json). |
| EXECUTED | A test-only build ran `@premium_home_shelf` at startup on seven inputs. On the Pixel 8 Pro it logged `Premium shelf self-check (expected 3)=3`: both root shelf forms with `SPunlimited` match. The History and Playlists exclusions, a nested path, a shelf without `SPunlimited` and a `shelf_header` root do not. |
| EXECUTED | Pixel 8 Pro and Pixel 11 Pro, YouTube 21.49.127, production APK: startup self-checks pass, ad layouts are still replaced, and there are no crashes. |
| BLOCKED | Removing a live Premium shelf. The shelf was on screen before this work started. YouTube did not serve it again in about 30 cold starts with diagnostic builds on the Pixel 8 Pro, so the rule rests on Morphe's evidence and the self-check. |

[Evidence](../../../../evidence/premium_home_shelf_20261216/README.md).
