# Lyrics

Jellyfin stores lyrics with your music, timed or plain. Kodi has nowhere to put them — its music database has no lyrics column — so Kofin hands them over at playback instead.

**Jellyfin song lyrics** on the Playback tab has three settings:

| | |
| --- | --- |
| **Off** | Kofin does nothing with lyrics. |
| **Show with Kofin Lyrics** | The companion add-on draws them over the visualisation, scrolling in time for timed lyrics. |
| **Hand to a lyrics addon** | Kofin gives the server's lyrics to your existing lyrics add-on (`script.cu.lrclyrics` and friends) instead of letting it search online. |

"Show with Kofin Lyrics" needs the **Kofin Lyrics** add-on (`script.kofin.lyrics`) installed from the same repository.

Handing them to another add-on is worth choosing if you already have one you like: the lyrics come from your own library rather than a web search, so they match the track you are actually playing.

Skins can render the lyrics themselves — see [[Skin integration]].
