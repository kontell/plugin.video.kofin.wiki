# Downloads

Download video & music to the local device for offline usage or better performance on a poor connection.

Turn on *Enable downloads* in the Downloads tab 

## Downloading

Context menu on any item → *Jellyfin actions* → *Download*. Shows offer to take the whole series. The same menu has *Cancel download* while one is running and *Delete download* on completion.

With **Library nodes and playlists** on (Settings → Library), downloaded items get their own entries in Kodi's library — *Downloaded movies*, *Downloaded shows* and, on Kodi 23 with the Kontell changes, *Downloaded episodes*. Downloaded music always gets a *Downloaded music* playlist under Music → Playlists → Kofin.

Those entries are Kodi library rows, so *download from libraries you have synced*. Downloading from a browse-only library works and the file plays from disk, but it never appears in those entries — and once the server is unreachable there is no listing left to reach it through. See [[Browsing vs syncing]].

*Parallel video downloads* (2) and *Parallel music downloads* (5) control how many run at once, and *Pause downloads during playback* keeps them out of the way while you are watching.

## Playing them

A downloaded item plays from disk however you reach it — from Kofin, from a Kodi listing, from a widget, or as a [[SyncPlay]] group start. You do not have to be offline, and you do not have to find the download.

Two things still stream: a request that names a specific stream or bitrate (a download only has the tracks it was made with), and anything not downloaded, which reports **Not available offline** when the server is gone.

### Skin intergration

[Contuary](https://github.com/kontell/skin.contuary) has poster glyphs to indicate content is downloaded. These replace the existing watched/ unwatched glyphs.

### Kodi download profile

For an *offline view*, create a separate Kodi profile and in Kofin download settings turn on metadata export. Add the download location to your movies/ shows/ music libraries in the download profile and set Kodi to use local metadata only.

This way your download profile will act like a regular kodi setup.

## Downloading automatically

- *Download the next episodes automatically* keeps a few episodes ahead of where you are watching — *Episodes to keep ahead* decides how many.
- *Shows downloading new episodes* picks which series that applies to.
- *Download newly added movies*, *Download all new episodes* and *Download new albums* take new library content as it arrives.

Each has a companion "Skip … imports larger than" number so a batch bigger than the limit is ignored.

## Clearing up

- *Delete download after watching* — remove it once you have finished it.
- *Delete download automatically* — remove it when the server says the item is watched, wherever it was watched.
- *Delete stale downloads* with *Delete after (days)* — remove anything untouched for that long.
- *Delete all downloads* on the settings tab clears everything at once.

## Size and format

*Transcode videos* uses the server to transcode when over the limits here — *Maximum download bitrate*, *Maximum download resolution* — or because the Transcoding tab would have transcoded it anyway (HDR, codec). 

Music has the same capability: *Transcode music*, *Transcode music over*, *Transcode music to* and *Transcoded music bitrate*.

*Export NFO files and artwork* writes metadata beside the media, for when the files are also read by a separate Kodi profile or other program.