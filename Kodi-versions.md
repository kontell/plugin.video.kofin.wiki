# Kodi versions

Kofin runs on Kodi 22 "Piers" and Kodi 23. One build installs on both. It decides each feature from what the running Kodi offers: a feature the Kodi has is used, and one it lacks is left out by name, without errors. **Library status** on the Library tab lists what this Kodi lacks under **Not on this Kodi**; pick the row to read the list.

| | Versions | Kodi |
| --- | --- | --- |
| Kofin | 0.96 and later | 22, and 23 alpha 1 and later |
| Published in | Kontell Development Repository, as pre-releases | |

## What each Kodi gets

Kodi 23 gains the rows below through [changes to Kodi](https://github.com/kontell/xbmc/pulls?q=is%3Apr+base%3Aconsolidated) that are not in Kodi itself yet. [kontell/xbmc releases](https://github.com/kontell/xbmc/releases) has builds of Kodi 23 that carry them. A Kodi 23 without them has what Kodi 22 has.

| | Kodi 22, and Kodi 23 without the changes | Kodi 23 with the changes |
| --- | --- | --- |
| Library sync through Kodi's scanner and JSON-RPC | yes | yes |
| A movie's versions | The default version is imported and plays; the others are not imported | Grouped under the movie as they are imported |
| A version or an extra removed on the server | Leaves with Kodi's **Clean library** on Kodi 23; on Kodi 22 it stays until the movie leaves | Leaves Kodi at the next sync |
| Season plots | Set when the show is imported | Follow the server |
| Favourite episodes | In Kofin's own views | Tagged in Kodi's library, and the **Favorite episodes** node lists them |
| Default, forced and hearing-impaired stream flags | Not set | Set |
| A collection whose movies have all left | Its empty set stays until **Clean library** runs; nothing lists it | Removed |
| Recently added albums | Ordered by when Kodi scanned them | Follow the server's order |
| Chapter images | None | The server's images in the chapter list, when a movie or an episode plays directly |
| [[SyncPlay]] fine sync | A group member follows the group's commands | Keeps the group's position between commands |

## Installing

Install [repository.kontell.dev-1.0.1.zip](https://kontell.github.io/repository.kontell/repository.kontell.dev-1.0.1.zip) or later, then install Kofin from the Kontell Development Repository. The Kontell Repository serves the 0.29 series, which is not developed further; Kodi updates an add-on only from the repository it was installed from, so installing the development repository does not move 0.29 to 0.96 by itself.

If **Kofin Companion** is installed, uninstall it. Kofin no longer uses it.

## Moving a profile to another Kodi

A profile keeps its library when Kodi is upgraded. On a Kodi that has more of the features above, the next sync applies what the earlier Kodi could not. Stream flags are the exception: Kodi takes them only when a library is imported again, so **Library status** names each such library and **Repair** imports it again.

## Coming from the 0.29 series

The 0.29 series wrote Kodi's databases directly, and Kofin does not adopt the rows it wrote. Until Kodi's library holds none of them it syncs nothing, and **Library status** reports **Library sync is off**; browsing and playback through the add-on still work. Local sources and other add-ons' content can stay.

While still on 0.29, **Log out** and run **Clean databases**, then install the development repository and Kofin from it. If you have already updated, close Kodi and delete `Database/MyVideos*.db`, `Database/MyMusic*.db`, `addon_data/plugin.video.kofin/kofin.db` (with `kofin.db-wal` and `kofin.db-shm` if they are there) and `addon_data/plugin.video.kofin/sync.json` from the profile's `userdata` folder; Kodi makes new, empty databases when it next starts. Either way empties the whole video and music library, local sources included, and is per Kodi profile.

## Kodi 21

Kofin 0.96 does not install on Kodi 21 "Omega". The 0.29 series in the Kontell Repository runs there.
