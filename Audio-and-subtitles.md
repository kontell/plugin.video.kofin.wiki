# Audio and subtitles

## Which tracks you get

**Use Jellyfin's default tracks** (Playback tab, on by default) makes Kofin honour the audio and subtitle preferences set on your Jellyfin account, so a device using Kofin picks the same tracks as the web client. Turn it off to let Kodi's own language preferences decide.

Your Jellyfin preferences are editable without leaving Kodi: Settings → Account → **Jellyfin account settings**.

## Changing tracks during playback

Kodi's own audio and subtitle menus work normally for tracks that are in the stream you are playing.

Some tracks are not. An image-based subtitle track, or an audio track the server did not include in a transcode, only exists server-side — Kodi cannot see it, so it cannot offer it. Kofin adds a context entry for those:

1. Leave fullscreen with **Back**. Playback keeps running.
2. Bring up the context menu on the item that is playing.
3. Choose **Audio and subtitle streams**, **Audio stream** or **Subtitles** — whichever appears depends on what this playback actually offers.

There is no context menu over fullscreen video in Kodi, which is why the trip back to the listing is necessary.

Picking a track from that menu tells the server, and two kinds of change are worth knowing about:

- A subtitle marked **downloaded from the server** is fetched and added to the running playback — no interruption.
- A track marked **burned in, restarts playback** has to be rendered into the video, so playback restarts at your position. Kofin says so on the entry before you pick it.
