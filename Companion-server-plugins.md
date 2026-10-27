# Companion server plugins

Optional Jellyfin server plugin, Kofin works better with them.

## Installation

1.  Dashboard -> Plugins -> Manange Repositoires -> New Repository: `https://repository.kontell.workers.dev/jellyfin/manifest.json`
2.  Dashboard -> Plugins -> Install Kofin Sync Queue & SyncPlay v2, then restart the server (more reliable to do this from systemd rather than the Jellyfin dashboard).

## KofinSyncQueue

Gives Kofin a typed change feed, so catching up after the add-on has been away touches only what actually changed instead of re-checking the library.

Without it Kofin uses the official KodiSyncQueue plugin, or real-time websocket updates if you have neither. **Library status** on the Library tab says whether KofinSyncQueue is available; Kodi's log names which of the three is in use.

## SyncPlay V2

Makes [[SyncPlay]] work better. Stock SyncPlay works, but this is what Kofin is developed against.

## On the Kodi side

**Kofin Lyrics** (`script.kofin.lyrics`) is a Kodi add-on rather than a server plugin, from the same repository — see [[Lyrics]].

For Jellyfin Live TV, [Kofin PVR](https://github.com/kontell/pvr.kofin) is a separate Kodi add-on.
