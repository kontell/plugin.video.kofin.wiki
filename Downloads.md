# Downloads

Keep media on the device so it plays without the server — on a laptop going out, or a box on a flaky connection.

Turn on **Enable downloads** on the Downloads tab. **Download location** is where files are kept; leave it empty and they go in the add-on's own profile folder.

## Downloading something

Context menu on any item → **Jellyfin actions** → **Download**. Shows offer to take the whole series. The same menu has *Cancel download* while one is running and **Delete download** once it is there.

Downloaded items get their own entries in Kodi's library — *Downloaded movies*, *Downloaded shows*, *Downloaded episodes* — and, for music, a Downloaded folder in the music library.

Those entries are Kodi library rows, so *download from libraries you have synced*. Downloading from a browse-only library works and the file plays from disk, but it never appears in those entries — and once the server is unreachable there is no listing left to reach it through. See [[Browsing vs syncing]].

*Parallel video downloads* (2) and *Parallel music downloads* (5) control how many run at once, and *Pause downloads during playback* keeps them out of the way while you are watching.

## Playing them

A downloaded item plays from disk however you reach it — from Kofin, from a Kodi listing, from a widget, or as a [[SyncPlay]] group start. You do not have to be offline, and you do not have to find the download.

Two things still stream: a request that names a specific stream or bitrate (a download only has the tracks it was made with), and anything not downloaded, which reports **Not available offline** when the server is gone.

### Skin intergration

[Contuary](https://github.com/kontell/skin.contuary) has poster glyphs to indicate content is downloaded. These replace the existing watched/ unwatched glyphs.

### Kodi download profile

For an *offline view*, create a separate Kodi profile. In Kofin download settings turn on metadata export. Add the download location to your movies/ shows/ music librarie and set Kodi to use local metadata only.

This way your download profile will act like a regular kodi setup.

## Downloading automatically

- **Download the next episodes automatically** keeps a few episodes ahead of where you are watching — **Episodes to keep ahead** decides how many.
- **Shows downloading new episodes** picks which series that applies to.
- **Download newly added movies**, **Download all new episodes** and **Download new albums** take new library content as it arrives.

Each has a companion "Skip … imports larger than" number. A server-side import of 300 films is not something you want mirrored to a tablet, so a batch bigger than the limit is ignored.

## Clearing up

- **Delete download after watching** — remove it once you have finished it.
- **Delete download automatically** — remove it when the server says the item is watched, wherever it was watched.
- **Delete stale downloads** with **Delete after (days)** — remove anything untouched for that long.
- **Delete all downloads** on the settings tab clears everything at once.

## Size and format

**Transcode videos** shrinks downloads rather than taking the original, either over the limits here — **Maximum download bitrate**, **Maximum download resolution** — or because the Transcoding tab would have transcoded it anyway (HDR, codec). Music has the same three: **Transcode music**, **Transcode music over**, **Transcode music to** and **Transcoded music bitrate**.

**Export NFO files and artwork** writes metadata beside the media, for when the files are also read by a separate Kodi profile or something that is not Kodi.
