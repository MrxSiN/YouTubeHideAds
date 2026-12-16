# Recover download choices for public videos

The download picker obtained its streams from VISIONOS. That lookup can return without formats for public
videos that still play in YouTube. The picker now requests the same video from the anonymous iOS client
once when the preferred lookup offers no usable choices. The iOS response must report successful
playback and identify the requested video. When the first response supplies an HLS manifest, the picker
keeps it for sending to another app.

One shared HTTPS request path takes an explicit client ID and retains the existing connection, response
size and read bounds. The picker checks both clients' direct stream URLs and keeps original audio on
multi-audio uploads, using the track ID and DRC metadata. The offline resolver keeps its existing
VISIONOS behavior and format allowlist. No signing, branding or native policy inputs changed.

The [manifest](manifest.json) identifies the 1.5.0 input and the resulting store. The pinned XAX compiler
applies and verifies the native transaction, reproduces the resulting store byte for byte on a fresh replay,
and rejects a replay against the result with `WORKSPACE-EXPECTED-ROOT`.

[Pixel 8 Pro verification](../../../../evidence/download_picker_fallback_20261212/README.md).
