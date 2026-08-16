# Browsing vs syncing

Kofin can present a Jellyfin library two ways, and you pick per library on the Library tab. Both are supported, and most people end up using both at once.

## Browsing

The library stays on the server. Kofin fetches each listing as you open it, and nothing is written to Kodi's database. This is how [JellyCon](https://github.com/jellyfin/jellycon) works.

- Nothing to sync, nothing to wait for, nothing to go stale.
- New items appear the moment the server has them.
- Listings need the server, so they are as fast as it is.
- The content lives inside the add-on: Kodi's own Movies and TV shows sections do not know about it, and neither do most skin widgets or "recently added".

## Syncing

Kofin writes the library into Kodi's own database as ordinary rows, and playback resolves back through the add-on. This is how [jellyfin-kodi](https://github.com/jellyfin/jellyfin-kodi) works.

- The content *is* a Kodi library: skins, widgets, "recently added" and Kodi's own context menus all work with no idea Jellyfin is involved.
- Browsing is local, so it is fast even when the server is not.
- A background service keeps it current — over a websocket, and faster still with a companion server plugin ([[Companion server plugins]]).
- The first sync takes a while, proportional to the library.
- Kodi's database is per profile, and Kofin only writes database versions it has been tested against ([[Kodi version support]]).

## Choosing

Sync the libraries you live in — the ones you want on your home screen, in widgets, and in Kodi's own sections. Leave the rest unsynced; they are still one click away inside the add-on, and they cost nothing when you are not looking at them.

Playback is identical either way: it always resolves through Kofin, so transcoding, resume, subtitles and [[SyncPlay]] behave the same.

You can change your mind at any time. Ticking a library syncs it; unticking removes its rows, nodes and playlists and leaves it browsable.
