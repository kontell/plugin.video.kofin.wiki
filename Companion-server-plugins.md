# Companion server plugins

Optional Jellyfin server plugin, Kofin works bettwer with them.

## Install

Add the Kontell plugin repository, then install from the catalog - Jellyfin unpacks the plugin into the right place (with the right ownership) itself:

1.  Dashboard -> Plugins -> Manange Repositoires -> New Repository: `https://repository.kontell.workers.dev/jellyfin/manifest.json`
2.  Dashboard -> Plugins -> Install Kofin Sync Queue & SyncPlay v2, then restart the server (more reliable to do this from systemd rather than the dashboard).

## KofinSyncQueue

[jellyfin-plugin-kofinsyncqueue](https://github.com/kontell/jellyfin-plugin-kofinsyncqueue)

Gives Kofin a typed change feed, so catching up after the add-on has been away touches only what actually changed instead of re-checking the library.

Without it Kofin uses the official KodiSyncQueue plugin, or real-time websocket updates if you have neither. The Library tab tells you which of the three is used.

## SyncPlay V2

[jellyfin-plugin-syncplayv2](https://github.com/kontell/jellyfin-plugin-syncplayv2)

Makes [[SyncPlay]] work better. Stock SyncPlay works, but this is what Kofin is developed against.

## On the Kodi side

**Kofin Lyrics** (`script.kofin.lyrics`) is a Kodi add-on rather than a server plugin, from the same repository — see [[Lyrics]].

For Jellyfin Live TV, [Kofin PVR](https://github.com/kontell/pvr.kofin) is a separate Kodi add-on.
