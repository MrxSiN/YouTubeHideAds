# Install the Music album hook on its own

A review of the changes since 1.5.0 found that `@install_music_download_menus_and_album` installed the
album header hook only after Music's bottom-sheet opener resolved. If Music renamed that fragment marker,
album downloads would stop working too, although the two hooks are independent.

`01-install-album-hook-first.batch` calls the album installer before the opener check. The menu
hooks, their shared search and their log lines are unchanged.

The same installer also runs in YouTube, where Music's classes do not exist. There it now logs
`Downloads Music album header hook unavailable` as well as the menu opener line. Nothing else changes.

**EXECUTED** with the pinned XAX compiler. The batch verified, an independent replay produced the same store
byte for byte, and the next stage builds on it. [Exact roots and hashes](manifest.json).
On the Pixel 8 Pro with YouTube Music 9.50.51, the log shows `Downloads Music album header hook installed`
before the bottom-sheet and menu opener lines.
