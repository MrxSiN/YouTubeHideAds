# Route YouTube Music album downloads

Music can put the Premium sheet inside the album header's serial Download command. By the time
the command reaches the resolver, it carries the sheet identity without an album ID. The header
binder can read the playlist ID from the Download button's encoded entity key.

The hook discovers the Music header presenter through its Elements services and page padding anchors.
It reads the header renderer directly or through the detail-page wrapper. The existing Brainfuck
gate authorizes an edit after the hook validates the album ID and Download button. The hook substitutes
native playlist ADD for the unique Premium panel in the serial action list or a direct upsell whose
encoded ID matches the button's album ID. The download router uses the configured mode when the action runs.
Binding the replacement requires either download mode.

**EXECUTED** with the pinned XAX compiler. Verification succeeded, a second replay reproduced the
canonical store byte for byte and applying the batch to its own output returned
`WORKSPACE-EXPECTED-ROOT`. [Exact roots and hashes](manifest.json) ·
[Pixel 8 Pro checks](../../../../evidence/music_album_download_20261213/README.md).
