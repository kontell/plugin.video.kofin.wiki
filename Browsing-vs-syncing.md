# Browsing vs syncing

Kofin can present a Jellyfin library two ways. Both are supported, and you can use them at once.

## Browsing

The library stays on the server. Kofin fetches each listing as you open it, and nothing is written to Kodi's database. This is how [JellyCon](https://github.com/jellyfin/jellycon) works.

- Nothing to sync, nothing to wait for, nothing to go stale.
- Listings need the server, so they are as fast as it is.
- The content lives inside the add-on: Kodi's own Movies and TV shows sections do not know about it, and neither do skin widgets or "recently added".
  - Add-on library paths can be used to integrate content into a skin and [[Custom nodes and widgets]] can be used to create any widget/ category supported by the Jellyfin server.
- You can download from it, but you cannot browse what you downloaded — the Downloaded entries are Kodi library rows, and with the server unreachable there is nothing left to reach the file through ([[Downloads]]).

## Syncing

Kofin writes the library into Kodi's own database as ordinary rows, and playback resolves back through the add-on. This is how [jellyfin-kodi](https://github.com/jellyfin/jellyfin-kodi) works.

- The content *is* a Kodi library: skins, widgets, "recently added" and Kodi's own context menus all work with no idea Jellyfin is involved.
- Browsing is local, so it is fast even when the server is not.
- A background service keeps it current — over a websocket, and faster still with a companion server plugin ([[Companion server plugins]]).
- Downloads get their own Downloaded movies, shows and episodes entries, so they are still there when the server is not.
- The first sync takes a while, proportional to the library.
- Kodi's database is per profile, and Kofin only writes database versions it has been tested against ([[Kodi version support]]).

## Choosing

Sync the libraries you live in — the ones you want on your home screen, in widgets, and in Kodi's own sections, and anything you intend to download. Leave the rest unsynced; they are still one click away inside the add-on, and they cost nothing when you are not looking at them.

If the client is always on or used everyday syncing will be seamless but if the client is used infrequently the initial catch-up sync may be time consuming enough to be annoying.

Playback is identical either way: it always resolves through Kofin, so transcoding, resume, subtitles and [[SyncPlay]] behave the same.

You can change your mind at any time. Ticking a library syncs it; unticking removes its rows, nodes and playlists and leaves it browsable.
