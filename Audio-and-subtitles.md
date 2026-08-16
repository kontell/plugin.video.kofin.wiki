# Audio and subtitles

## Which tracks you get

**Use Jellyfin's default tracks** (Playback tab, on by default) makes Kofin honour the audio and subtitle preferences set on your Jellyfin account, so a device using Kofin picks the same tracks as the web client. Turn it off to let Kodi's own language preferences decide.

Your Jellyfin preferences are editable without leaving Kodi: Settings → Account → **Jellyfin account settings**.

## Changing tracks during playback

This depends on how the item is playing — see [[Playback]] for what decides that.

**Direct play behaves like any other Kodi playback.** Kodi has the whole file, so every audio and subtitle track is already in front of it and Kodi's own menus switch between them exactly as they do for local media. Nothing here is needed.

**Transcoding is where it changes.** The server builds a new stream and puts one audio track and one subtitle track in it. Everything else still exists, but only on the server — Kodi cannot see it, so it cannot offer it. The same is true of an image-based subtitle on any play method, since it is pictures rather than text and has to be drawn into the video.

Kofin adds a context entry for those:

1. Leave fullscreen with **Back**. Playback keeps running.
2. Bring up the context menu on the item that is playing.
3. Choose **Audio and subtitle streams**, **Audio stream** or **Subtitles** — whichever appears depends on what this playback actually offers.

The entry appears whenever there is more than one track to choose from, direct play included. On a direct play it mostly repeats what Kodi's own menus already give you; on a transcode it is the only way to reach the rest.

There is no context menu over fullscreen video in Kodi, which is why the trip back to the listing is necessary.

Picking a track from that menu tells the server, and two kinds of change are worth knowing about:

- A subtitle marked **downloaded from the server** is fetched and added to the running playback — no interruption.
- A track marked **burned in, restarts playback** has to be rendered into the video, so playback restarts at your position. Kofin says so on the entry before you pick it.
