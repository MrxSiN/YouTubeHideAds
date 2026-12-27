# Build

Release **1.5.2 (versionCode 172)** applies two [background playback and diagnostics transactions](../source/xax/transactions/background-diagnostics-20261227/README.md)
and three [release transactions](../source/xax/transactions/release-1.5.2/README.md) to the 1.5.1 store. Its branding archive adds the reset
confirmation text in every language and is linked the same way with manifest `versionName` 1.5.2; it pins BLAKE3
`e3a782a6c4d718ce0b3d98efbb877634c4e5f30e064abd4a55ac71e149687edb`. Always run `apksigner verify` on the built APK before installing it.

Release **1.5.1 (versionCode 171)** applies two [release transactions](../source/xax/transactions/release-1.5.1/README.md)
to the store after the post-1.5.0 download, review-fix and Premium shelf transactions. Its branding archive is linked
the same way with manifest `versionName` 1.5.1; it pins BLAKE3 `23065ef309eb1069ffa5a30e7a49302c991e7e504ce60248bdddbab3cfa346cb`.

Release **1.5.0 (versionCode 170)** applies ten [release transactions](../source/xax/transactions/release-1.5.0/README.md)
(the ported localization of pull request #30 and the version stages) to the optimization store. Its branding archive is
linked from the merged `source/branding` with AAPT2 9.3.1-15703166, the android-37.0 `android.jar` and the notice in
CRLF; it pins BLAKE3 `1cb645bb33bfb13c2298737029303d1e5d49cf3a2e3175837b11f2d06403bfae`.

Release **1.4.4 (versionCode 169)** applies one [settings and downloads transaction](../source/xax/transactions/settings-downloads-20261206/README.md)
and two [version transactions](../source/xax/transactions/release-1.4.4/README.md) to the 1.4.3 store. Its branding
archive is rebuilt for versionName 1.4.4 with AAPT2 9.3.1-15703166, the android-37.0 `android.jar` and the notice in
CRLF; the same commands reproduce the 1.4.3 archive.

Release **1.4.1 (versionCode 166)** applies seven [version transactions](../source/xax/transactions/release-1.4.1/README.md)
to the Music 9.47.52 source below, with the branding archive rebuilt for versionName 1.4.1.

The source after 1.4.0 changes the signing identity to certificate `1218cf62…`, the key shared with
TwitterHideAds, and documents how a build snapshot and the inputs are made:
[transactions](../source/xax/transactions/music-fixes-20261130/README.md). Users of 1.4.0 or older must uninstall
before installing a build signed with it.

Release **1.4.0 (versionCode 165)** applies seven [version transactions](../source/xax/transactions/release-1.4.0/manifest.json)
to build 164 and is built the same way as build 164 below, with the branding archive rebuilt for versionName 1.4.0.
[Release record](../evidence/release_1_4_0_20261118/README.md).

Development build **164** applies nine [native transactions](../source/xax/transactions/perf-20261118/README.md)
to build 163 with the latest XAX seed (ledger 0036). The canonical source root is a snapshot without
external digests; a build snapshot adds the BLAKE3 of the 13 pinned inputs and of the signing
material, then `xaxc build-signed SNAPSHOT APK PROVENANCE CAPABILITY CAPABILITY INPUT...` builds
it (the capability is both the transport and a declared input; it is never stored). Built that
way, the unchanged build 163 store reproduces its recorded production DEX byte for byte.
[Build record](../evidence/perf_20261118/build.json).

Development build **163** adds Music exclusive audio and counterpart switching. Four
[native transactions](../source/xax/transactions/music-audio-20261118/README.md) extend build 162.
The native compiler pin and every BF/JNI/third-party input remain unchanged; the retention reason
records the newer inspected toolchain main. [Build and scoped device evidence](../evidence/music_audio_20261118/README.md).

Development build **162** adds YouTube Premium header removal and shared download/export support.
Ten [native transactions](../source/xax/transactions/downloads-20261117/README.md) extend build 161;
independent native replay is byte-identical and rejects stale roots. Production unsigned and
separately signed Music/YouTube development APKs have identical DEX, native libraries and static
resources. The separate cache fixture is excluded from normal APKs.
[Exact build and device evidence](../evidence/downloads_20261117/README.md).

Development build **161** adds Music's native welcome-offer cancellation. Three native
[transactions](../source/xax/transactions/music-welcome-20261117/README.md) extend build 160;
native/JNI/third-party inputs and compiler pins remain unchanged. Controlled host-layout fixtures
use a separate test-only graph and are excluded from the final development and production APKs.
[Exact identities and checks](../evidence/music_welcome_20261117/README.md).

Development build **160** extends Music Premium controls using four
[exact-root transactions](../source/xax/transactions/music-premium-20261116/README.md).
It retains build 159's exact toolchains and native/third-party inputs. Native edit/verify and
resolve/build produce the production-package unsigned APK and separately signed development
variants. [Build and device record](../evidence/music_premium_20261116/README.md).

Development build **159** adds Music background playback. [toolchains.json](../toolchains.json)
pins the latest inspected XAX main and its released native Windows seed. Five
[exact-root transactions](../source/xax/transactions/music-background-20261116/README.md) edit and
verify source; native resolve/build produce the production-package unsigned APK and separately
signed development variants. Existing BF/JNI/native/third-party DEX inputs are retained unchanged.
The connected MCP grants no mutable store, so native compiler CLI operations are used.
[Build, replay and device evidence](../evidence/music_background_20261116/README.md).

The build 158 workflow below describes the preceding Music ad increment.

Development build **158** adds YouTube Music ads. Current toolchain commits and the native Windows
compiler identity are pinned in [toolchains.json](../toolchains.json). Native `edit` plus mandatory
`verify` apply the checked-in transactions; native `resolve` and `build`/`build-signed` produce APKs.
The connected MCP deployment grants no mutable store, so these operations use the compiler CLI.
No private compiler patch or Python application generator is used.
[Build, inputs, replay and device evidence](../evidence/music_ads_20261116/README.md).

Static branding is compiled from `source/branding` with the pinned AAPT2. Its Android framework
resource input is identified in the new build record. Native libraries and third-party DEX are
unchanged and checked against their existing canonical BLAKE3 pins. BBC's current shared-library ABI
is not substituted for the shipped 4,096-cell, budgeted ABI. Release signing still requires the
external private capability matching the existing certificate; it is never stored in this repository.

Earlier build records below are historical. Their SDK-only and missing-native-target statements
describe those earlier toolchains, rather than the current build 158 workflow.

Development build **1.3.0 (versionCode 157)** was built with XAX `main` at `affbb53`, unchanged since 1.2.1, so the
compiler files, native inputs, DEX and signer are the same. The branding archive was rebuilt for versionName 1.3.0
(swipe pill drawables included). The store is the 1.2.1 carrier plus the 1.3.0 feature edits, applied in order: ui,
speed, blacklist, captions, ryd, player, quality, dearrow, polish, release. The `polish` step is the same-day rebuild
(More videos sheet swipe fix and runtime trimming, 473 functions); the first 157 store is recorded as superseded.
[Build record](../evidence/release_1_3_0_20261114/build.json).

Development build **1.2.1 (versionCode 156)** was built with XAX `main` at `affbb53`, whose `xax_construct.py` and
`xax_android_libxposed_jvm.py` are byte-identical to the 1.2.0 compiler; constructing the 1.2.0 carrier there
reproduced the 1.2.0 store and APK byte for byte first. Native inputs, DEX and signer are unchanged; the branding
archive was rebuilt for versionName 1.2.1. [Build record](../evidence/release_1_2_1_20261114/build.json).

Release **1.2.0 (versionCode 155)** was built with the same compiler (`xax_construct.py` and
`xax_android_libxposed_jvm.py` at the hashes below), native inputs and signing capability as 1.1.0; only
the store and the branding archive changed. [Build record](../evidence/release_1_2_0_20261030/README.md). Before that, release **1.1.0 (versionCode 153)** was built with the same `D:/GitHub/XAX` `3cca599` compiler SDK and a
rebuilt `libbrainfuckc_bridge.so` (source and flags in the [build 153 record](../evidence/device_perf_20261028/build.json)).
Development build 132 was built with `D:/GitHub/XAX` at `3cca599`, which now
contains the Android libxposed profile. Its `xax_construct.py` and `xax_android_libxposed_jvm.py`
are byte-identical to the compiler recorded for build 131; the separate `D:/GitHub/XAX-libxposed-jvm`
checkout no longer exists. XAX-MCP 0.5.0 does not yet implement the Android/JVM target, so the
compiler SDK is used directly. [Toolchain record](../evidence/ui_redesign_20261027/toolchain.json).

Development build **131**'s compatible external JVM SDK,
input digests, signed APK and scoped device checks are recorded in
[background playback evidence](../evidence/background_playback_20261027/README.md).
Development build 127:
[Build/input identities](../evidence/sponsorblock_slider_device_20261022/build.json),
[compiler hashes](../evidence/sponsorblock_slider_device_20261022/toolchain.json) and
[phone verification](../evidence/sponsorblock_slider_device_20261022/README.md) identify the exact accepted APK.
Compiler and native/DEX inputs are unchanged; the static archive includes shared slider XML.
These records take precedence over older milestones. Application source is BF plus one XAX store; branding XML is static data. There is no
repository build script.

For the background feature, the original temporary snapshot retains only some caches. The existing
`D:/GitHub/XAX-libxposed-jvm` checkout at `52e880895d0f6e57113cf0e74ededf2b7b25cc40`
supports the branding-v2 profile and round-trips the baseline store to the exact same root. It was
used without compiler edits; current source hashes are in the new toolchain record. The active
`D:/GitHub/XAX` and native `D:/GitHub/XAX-MCP` paths are not replacements for that JVM profile.

The designated `D:/GitHub/BBC/build/bbc.exe` compiled the authored AND3 policy as a standalone
Windows executable, with all eight inputs passing. Its current shared-library path needs a
65,536-cell tape and ignores the budget; this app retains the pinned 4,096-cell `bfc_call_v1`
library and bridge. Only BF annotations change. All 11 packaged native paths and the third-party
DEX pin remain unchanged; the branding digest intentionally changes for the development version
and bundled Morphe notice. No ABI, native dependency or signing-capability migration is performed.

## Required external tools

| Tool | Recorded location / role |
| --- | --- |
| [BBC](https://github.com/MrxSiN/BBC) (formerly BrainfuckCC, originally brainfuckC) | Checkout D:/GitHub/BBC. The shipped policy libraries come from its earlier BrainfuckCC stages (D:/GitHub/BrainfuckCC, and D:/GitHub/brainfuckC for the earliest builds); their generic JNI bridge was the transport until build 135 |
| XAX | D:/GitHub/XAX is the active checkout; build 77 uses the isolated snapshot described below |
| XAX-MCP | D:/GitHub/XAX-MCP; external workspace/carrier/build/export tooling, when configured with the compatible XAX profile |
| Android SDK | AAPT2 build-tools 36.0.0 and android-37.0/android.jar for static branding only |
| Android platform-tools | D:/Android/platform-tools/adb.exe for arm64 compiler stages and device checks |

The retained XAX snapshot starts from commit
`0876b591f39908e98aa31f746ae2e26bb88c837e` and adds the **branding-v2 extension** to
`xax_construct.py` and `xax_android_libxposed_jvm.py`. Its path and used-file hashes are in the
current toolchain record. The active checkout removed its Android profile during earlier work;
do not assume it or a clean base checkout can build this store. Preserve the compatible snapshot.
Re-extracting the base commit alone does not reproduce the extension. No compiler source or private
signing capability is vendored here.

The 2026-10-21 inspection also checked `D:/GitHub/Ballsdeep_Brainfuck_Compiler` and
`D:/GitHub/XAX-MCP`. The current compiler uses a BFX/native path with a 65,536-cell ABI; this app's
pinned JNI inputs use `bfc_call_v1` and 4,096 cells. The current XAX checkout has no compatible JVM
module backend, and the native MCP construct operation is unavailable. This release therefore uses
the retained compatible SDK and unchanged native inputs. [Inspection identities](../evidence/sponsorblock_ui_20261022/toolchain.json).

Branded metadata uses `android-libxposed-jvm-module-v2` followed by NUL. The module record includes
an optional 32-byte branding digest and input closure. Unbranded v1 identities remain unchanged;
an older compiler must reject the branded store rather than silently discard branding.

## Policy inputs

Run the external compiler from its own checkout, keeping generated inputs under ignored
`build/inputs`. The recorded dynamic backend is `bootstrap.android_device_stages`, with whole-line
annotations stripped by `--annotated`. Example invocation from the external checkout:

```text
python -m bootstrap.android_device_stages --serial SERIAL --annotated D:/Android/AndroidStudioProjects/YouTubeHideAds/source/brainfuck-runtime/settings_snapshot.bf -o D:/Android/AndroidStudioProjects/YouTubeHideAds/build/inputs/libsettings_snapshot.so
```

Compile the nine `.bf` files under `source/` (`and3.bf` to `liband3.so`). All seven AND3 gates call
that one library; after editing `and3.bf`, verify all eight Boolean inputs through the packaged JNI boundary.

On hosts without Linux x86-64, BF compiler stages run on the arm64 phone over ADB. Those external
tools may use Python/C; neither their source nor generated conventional-language source belongs in
this application repository.

## Other pinned inputs

- From build 135, `libbrainfuckc_bridge.so` is a drop-in rebuild that caches resolved libraries and
  uses a native tape; its external source and flags are in the [build 135 record](../evidence/device_perf_20261028/build.json).
  Earlier builds used the generic bridge below.
- Generic `libbrainfuckc_bridge.so`, built externally from the JNI bridge of BrainfuckCC (now BBC) with the Android
  NDK for AArch64/API 28, 16 KiB maximum page size and `-ldl`.
- DexKit 2.3.1 arm64 `libdexkit.so` from its AAR. Its Java classes are identical to 2.3.0, so the DEX below is unchanged.
- A prebuilt third-party `classes.dex` combining DexKit, flatbuffers-java 23.5.26 and kotlin-stdlib
  2.4.10. D8 was used once with release/min-api 28 for these dependencies; application DEX is XAX-generated.
- Static `branding.apk`, compiled below. It is an input archive, not the installable module.

Every input is pinned by BLAKE3 in the canonical store. The toolchain record lists the input digests;
`build.json` lists final packaged native SHA-256 values. A mismatched input must fail the build.

## Branding input

Create ignored `build/branding` and `build/inputs` directories. Run from the application root with
AAPT2 36.0.0 available:

```text
aapt2 compile --dir source/branding/res -o build/branding/compiled.zip
aapt2 link -I C:/Users/SiN/AppData/Local/Android/Sdk/platforms/android-37.0/android.jar --manifest source/branding/AndroidManifest.xml -o build/inputs/branding.apk build/branding/compiled.zip
```

The external profile permits only AndroidManifest.xml, resources.arsc and res/*, rejects duplicate
entries and uncompressed totals above 2 MiB, validates binary manifest chunk bounds, and replaces the
single integer versionCode placeholder with the module record's value. The versionName stays in the
static manifest; update and repin the branding archive when changing it. XAX then packages its DEX,
metadata and native inputs and signs the final APK. The static manifest adds no launcher or permissions.

## Construct, build and export

The canonical source is `source/xax/youtubehideads.xax`. Ignored JSON carriers are editing transport.
The tested external APIs are `xax_construct.construct`, `xax_compiler.StoreReader` / `write_store`
and `xax_android_libxposed_jvm.build_module`. Configure external tooling to import the compatible
snapshot and resolve the pinned input closure. Signing uses the external private capability; never
copy it into the repo, carrier, evidence or logs.

With a compatible XAX-MCP server, the equivalent flow is workspace open → carrier export/edit →
construct → build → artifact/store export. Compatibility of a different server/compiler version is
not established by the local build evidence. The module configuration is `package.android` in the
construct carrier; bump its `version_code` for each device install.

After a behavioral edit, verify semantic construction, native policy/source correspondence and
input digests, then test the candidate on the device. Promote the exact tested store and signed APK.
Do not substitute temporary probe builds or rebuild with different inputs after device acceptance.
The release 1.2.0/code 155 build has 9 more functions than 1.1.0 (350 in the exported carrier, against 341); 1.1.0/code 153 has 342 by the earlier count; development build 127 had 263 functions, 11 native paths, no topics probe or automatic Shorts navigation,
and packages 636 startup checks plus 64 UI checks when the first SponsorBlock page opens. Both suites pass in the accepted dark and light device processes. Store/APK identities belong in the dated build record.

## Releases

There is no build script in this repository. A release is built with the external tools above, from `source/**/*.bf`
(BBC), `source/branding` (AAPT2) and `source/xax/youtubehideads.xax` plus pinned inputs (XAX). Releases are
published by hand with the locally built APK. Two GitHub Actions workflows then run:
[`release.yml`](../.github/workflows/release.yml) checks the package, version, release signing certificate and the
SHA-256 in `RELEASE_NOTES.md`; [`xposed-sync.yml`](../.github/workflows/xposed-sync.yml) mirrors the APK to
[Xposed-Modules-Repo](https://github.com/Xposed-Modules-Repo/io.github.mrxsin.youtubehideads), which feeds
modules.lsposed.org.

## Install and validate

```text
D:/Android/platform-tools/adb.exe -s SERIAL install -r YouTubeHideAds-v1.2.0.apk
```

Settings are under **You > Settings > YouTube Hide Ads** in YouTube. Preferences and AI caches live in YouTube's own
data, so clearing YouTube data resets them. A development build named `org.youtubehideads.module` should be
uninstalled first; its settings carry over.

Enable **YouTube Hide Ads** in Vector for YouTube, allow the package update to settle, then force-stop
and reopen YouTube. Verify the installed version/digest, startup checks and targeted behavior.
A transient old APK-path cache occurred after build 74; a later force-stop/reopen resolved it.
Do not uninstall or clear user data to work around an unverified older version.

The framework log shows what happened, in lines beginning with `YouTubeHideAds:`, for example `Ad policy
self-check passed (70 cases)`, `SponsorBlock self-check passed (277 cases)`, `Ad component hook installed`,
`Shorts feed removal hooks installed (paired, insert, response, restore, seed)` and `Video ad suppressed`.

| Problem | Try |
| --- | --- |
| No module log lines | Check that the module is enabled with YouTube in scope, then force-stop YouTube. |
| `UnsatisfiedLinkError` right after an update | Let the install settle, then force-stop and reopen YouTube. The manager can briefly keep the old APK path. |
| A self-check reports `false` | That feature stays off. Report the `YouTubeHideAds:` log lines. |
| A feed switch seems ignored | Reload the feed; removals apply to newly loaded components. |
| Broken after a YouTube update | YouTube may have changed its internal classes. Use **Report a problem** on the Compatibility & diagnostics page, or report the log lines with the YouTube version. |

See [testing](TESTING.md), [current evidence](../evidence/sponsorblock_slider_device_20261022/README.md), and
[dated milestones](../evidence/README.md). Documentation edits alone do not require a new build/install.
