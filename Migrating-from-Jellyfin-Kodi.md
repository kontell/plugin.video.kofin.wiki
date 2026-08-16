# Migrating from Jellyfin-Kodi

Both add-ons write to Kodi's own database, so they must not be syncing libraries at the same time and the old data has to go before Kofin syncs (Kofin can be used along side jellyfin-kodi to browse libraries).

1. **Disable or uninstall jellyfin-kodi.** Its background service must not be running.
2. **Install Kofin** and open Add-ons → Video add-ons → Kofin → Settings → Account.
3. **Run "Clean databases"** — the button is only visible while logged out.

Clean databases removes jellyfin-kodi's and Kofin's library data, nodes and playlists, and offers to remove the music library, cached server artwork and custom library nodes as well.

Cleaning is **per Kodi profile**. Run it in every profile that synced.

Then carry on with [[First run]].

## What does not carry over

Watched state, resume points and favourites live on the Jellyfin server, so they survive the move by themselves — Kofin reads them back on the first sync.

Anything local to Kodi does not: playlists you built by hand from the old add-on's rows, and skin widgets pinned to its library nodes, will need rebuilding once your libraries have synced.
