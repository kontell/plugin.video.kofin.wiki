# Playback

Everything on this page is the **Transcoding** tab, plus two entries on **Playback**.

## How a stream is chosen

Kofin asks the server for the best it can play, in this order:

- **Force direct play** (on by default) — play the original file untouched wherever Kodi can.
- **Force remux** — repackage the container, keep the streams. Use when direct play stutters but the codecs are fine.
- **Force transcode** — let the server re-encode. Costs server CPU; use when the client cannot handle the source at all.

**Direct play video codecs** and **Direct play audio codecs** narrow what counts as playable, which is how you force a specific codec down the transcode path. **Allowed HDR types** does the same for HDR: leave a format out and the server tone-maps it instead of sending it.

When something does get transcoded, **Preferred video codec**, **Preferred audio codec**, **Maximum audio channels** and **Transcode audio bitrate** decide what it is transcoded to.

## Caps

- **Maximum resolution** — Unlimited, 480p, 720p, 1080p, 1440p or 4K. Wider media is downscaled by the server.
- **Maximum streaming bitrate** — a ceiling for the whole stream.

## Play with transcoding

The context menu on any item has **Play with transcoding**, which plays that one item at a bitrate you pick — useful for a single file over a slow link without changing your settings.

The offered bitrates are **Context menu bitrates** on the Transcoding tab (3, 10 and 20 Mbps by default). Clear the list and the context entry disappears.

## Resume

**Resume offset** on the Playback tab rewinds a few seconds when you resume something, so you get a run-up rather than landing mid-word. The default is 10 seconds back.

## Music

**Transcode music** is separate and off by default. When on, **Maximum music bitrate** decides which tracks are worth transcoding, and **Music transcode codec** and **Music transcode bitrate** what they become.

It also decides what Kofin writes into Kodi's music database, which is the part worth understanding before you flip it:

| **Transcode music** | Each song row holds | |
| --- | --- | --- |
| **Off** | a direct link to your server — `…/Audio/<id>/stream.flac?static=true` | Kodi fetches the file itself. Nothing goes through the add-on, and the track arrives exactly as it is on the server. |
| **On** | a `plugin://` path | Playback runs through Kofin, which is what lets it ask the server for a transcode. |

Two consequences:

**Changing it needs a repair.** The new form applies to songs written after the change, so existing rows keep the old one. Library tab → **Repair libraries**, and pick your music libraries.

**Play music through Kodi's library, not by file path.** With direct links Kodi cannot match a raw server URL back to its song row: opened that way a track plays but arrives with no database id — no title, artist or album, and the play is never reported to your Jellyfin account. Everything that goes through the library is fine, which is Kodi's own music sections, Kofin's generated playlists, and widgets. It is only hand-made playlists and scripts holding raw URLs that lose the connection.

## See also

- [[Audio and subtitles]] — track choice, and reaching tracks mid-playback
- [[Downloads]] — downloads have their own transcoding settings
