# Skin integration

Kofin publishes window properties on the Home window so a skin can build its own entry points instead of sending people into the add-on. [Contuary](https://github.com/kontell/skin.contuary) uses all of them and is the working reference.

Read them with `Window(Home).Property(...)`.

## Menu entries

| Property | |
| --- | --- |
| `kofin.menu.who` | The Who's watching? entry is on offer |
| `kofin.menu.syncplay` | The SyncPlay entry is on offer |
| `kofin.who.names` | The co-watchers currently on the session |

The two menu properties exist because a skin cannot read an add-on's settings — both entries come and go with settings, and these mirror them. Gate your home buttons on them and they hide exactly when the add-on's own root entries do.

## State

| Property | |
| --- | --- |
| `kofin.online` | The server is reachable |
| `kofin.sync.active` | A sync is running |
| `kofin.playing.id` | The Jellyfin id of the playing item |

## Libraries

The generated library nodes are also published as numbered properties — `Kofin.nodes.<n>.title`, `.path`, `.content`, `.artwork`, `.type`, `.id`, with `Kofin.nodes.total` — so a skin can lay out a row of library tiles with the server's own artwork. `Kofin.wnodes.*` is the same list narrowed to what suits a widget row.

`.path` is ready to run as a builtin; `.content` is the raw path to point a widget at.

Downloaded content has its own entries in that list, so a skin can offer a Downloads tile that disappears when the feature is off.

## Lyrics

A skin can draw lyrics itself rather than using the companion add-on:

| Property | |
| --- | --- |
| `kofin.lyric.has` | This song has lyrics |
| `kofin.lyric.path` | Directory to bind a list to — it changes per song |
| `kofin.lyric.control` | **Set by the skin**: the id of the list to drive |

Render the path's contents in a fixedlist and set `kofin.lyric.control` to that control's id. Kofin then moves the highlight line by line in time with the music, and stays silent for skins that declare nothing. See [[Lyrics]].

## Custom entry points

Anything the add-on lists can be addressed directly, so a widget can point at one genre or one library's unwatched films — see [[Custom nodes and widgets]].
