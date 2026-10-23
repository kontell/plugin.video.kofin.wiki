# Migrating from Jellyfin-Kodi

Both add-ons put your Jellyfin libraries into Kodi's own library, so they must not be syncing at the same time, and jellyfin-kodi's rows have to go before Kofin syncs. Kofin can be used alongside jellyfin-kodi to browse libraries.

1. **Remove jellyfin-kodi's library** with its own tool: its settings → **Reset local Kodi database**.
2. **Disable or uninstall jellyfin-kodi.** Its background service must not be running.
3. **Install Kofin** and carry on with [[First run]].

Resetting is **per Kodi profile**. Do it in every profile that synced.

## What does not carry over

Watched state, resume points and favourites live on the Jellyfin server, so they survive the move by themselves — Kofin reads them back on the first sync.

Anything local to Kodi does not: playlists you built by hand from the old add-on's rows, and skin widgets pinned to its library nodes, will need rebuilding once your libraries have synced.
