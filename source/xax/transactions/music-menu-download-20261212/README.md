# Route Download from the YouTube Music song menu

Music can open a Premium sheet when a listener taps **Download** in a track menu. This sheet's command has no song ID. The item menu carries the selected song in its watch and queue endpoints. The outer serial command carries the menu's interaction tag, and the inner sheet command carries its own panel payload and tracking bytes.

The native hook locates Music's menu and bottom sheet openers by the host's fragment marker and interaction tag. It retains one validated track identity per menu. The Download command has to match the menu's interaction tag or the click tracking bytes in its unique Premium offer row. The existing download gate then authorizes a one-use binding for the exact nested command. The in-app path dispatches a native save. External mode can open the audio and video picker from an attached menu or activity view. The host still executes the sibling command that closes the menu.

Some Music accounts receive a direct offline upsell endpoint instead. Field 1 of that endpoint can contain URI-escaped, URL-safe Base64 parameters with the song ID in protobuf field 4. The Music-specific parser checks the bounded parameter, alphabet, padding and ID before using the same download gate. [Music endpoint reference](https://github.com/MorpheApp/morphe-patches/blob/44031c561ea048c8f196877f30a49c13bfd6afb6/extensions/music/src/main/java/app/morphe/extension/music/patches/DownloadsPatch.java) · [Android Base64](https://developer.android.com/reference/android/util/Base64).

**EXECUTED** with the pinned XAX compiler. Both edits verified. A fresh replay reproduced the final store byte for byte, and applying the second transaction again was rejected with `WORKSPACE-EXPECTED-ROOT`. [Exact roots and hashes](manifest.json).
