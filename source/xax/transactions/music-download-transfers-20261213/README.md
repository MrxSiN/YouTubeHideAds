# Check YouTube Music audio links before handoff

Music downloads start from the song menu. The shared settings renderer skips the current-song row in Music and still renders the current-video row in YouTube.

The Music picker checks the selected audio candidate off the main thread. It uses a one-byte HTTP range on the public media URL, accepts HTTP 200 or 206, and disconnects after reading the status. Each request has a 2.5-second connect timeout and read timeout. Redirects and caching are disabled. The picker can try its existing public iOS response after a failed primary check. It shares direct M4A only after a successful check and the existing expiry validation. Available playlists and watch links still use the existing handoff paths.

**EXECUTED** with the pinned XAX compiler. All three edits verified, an independent replay produced the same canonical store, and repeating the final edit was rejected with `WORKSPACE-EXPECTED-ROOT`. [Exact roots and hashes](manifest.json).
