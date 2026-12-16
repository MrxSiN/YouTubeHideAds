# Retry failed YouTube Music downloads and hide the Download badge

The in-app single-track save callback can receive a failed transfer with a saved-library match. Music's duplicate check then stops the requested save. The hook clears the saved-library match in that call's argument after it recognizes the failed state. Music uses the original track model and save request to submit the transfer again.

The Music song-menu hooks reuse the Download offer matcher and the existing Premium promotions gate. The renderer below the matched offer has a title, promotional subtitle, badge and click action. The transaction clears subtitle field 2 and badge field 15 when the renderer, title, badge and click action all match. It reparses the original menu type before allowing Music to render it.

**EXECUTED** with the pinned XAX compiler. Both edits verified and replayed to the identical canonical store. Applying the final edit a second time returned `WORKSPACE-EXPECTED-ROOT`. [Exact roots and hashes](manifest.json) · [Pixel 8 Pro checks](../../../../evidence/music_download_recovery_20261213/README.md).
