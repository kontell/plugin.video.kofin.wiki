# Browsing vs syncing

Kofin can present a Jellyfin library in two ways and you can use them at once.

## Browsing

The library stays on the server. Kofin fetches each listing as you open it, and nothing is written to Kodi's database. This is how [JellyCon](https://github.com/jellyfin/jellycon) works.

- Nothing to sync, nothing to wait for, nothing to go stale.
- Listings need the server, so they are as fast as it is.
- The content lives inside the add-on: Kodi's own Movies and TV shows sections do not know about it, and neither do skin widgets or "recently added".
- Add-on library paths can be used to integrate content into a skin and [[Custom nodes and widgets]] can be used to create any widget/ category supported by the Jellyfin server.
- You can download from it, but you cannot browse what you downloaded.

## Syncing

Kofin offers the library to Kodi's scanner, which imports it into Kodi's own library, and playback resolves back through the add-on. Kodi's databases are Kodi's: Kofin keeps the rows current through JSON-RPC.

- The content *is* a Kodi library: skins, widgets, "recently added" and Kodi's own context menus all work with no idea Jellyfin is involved.
- Browsing is local, so it is fast even when the server is not.
- A background service keeps it current — over a websocket, and faster still with a [[Companion server plugins]].
- Downloads get their own Downloaded movies, Downloaded shows and (on Kodi 23 with the Kontell changes) Downloaded episodes entries, and a Downloaded music playlist.
- The first sync takes a while, proportional to the library size.

## Choosing

For the best experience, sync the libraries.

If the client is always on or used everyday syncing will be seamless but if the client is used infrequently the initial catch-up sync may be time consuming enough to be annoying.

Playback is identical either way: it always resolves through Kofin, so transcoding, resume, subtitles and [[SyncPlay]] behave the same.

You can change your mind at any time. Ticking a library syncs it; unticking removes its rows, nodes and playlists and leaves it browsable.
