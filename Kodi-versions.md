# Kodi versions

Kofin 0.96 runs on Kodi 22 "Piers" and Kodi 23, one build for both. It decides each feature from what the running Kodi offers: a feature the Kodi has is used, and one it lacks is left out by name, without errors. **Library status** on the Library tab lists what this Kodi lacks under **Not on this Kodi**; pick the row to read the list. Kodi 21 "Omega" runs Kofin 0.29.2, which writes Kodi's databases directly.

| Kofin | Kodi | Published in |
| --- | --- | --- |
| 0.96 and later | 22 "Piers", and 23 alpha 1 and later | Kontell Development Repository, as pre-releases |
| 0.29.2 | 21 "Omega" and 22 "Piers" | Kontell Repository |

## What each Kodi gets

Kodi 23 gains the rows below through [changes to Kodi](https://github.com/kontell/xbmc/pulls?q=is%3Apr+base%3Aconsolidated) that are not in Kodi itself yet. [kontell/xbmc releases](https://github.com/kontell/xbmc/releases) has builds of Kodi 23 that carry them. A Kodi 23 without them has what Kodi 22 has.

| | Kodi 21, with Kofin 0.29.2 | Kodi 22, and Kodi 23 without the changes | Kodi 23 with the changes |
| --- | --- | --- | --- |
| How the library is synced | Kofin writes Kodi's databases directly | Kodi's scanner and JSON-RPC | Kodi's scanner and JSON-RPC |
| A movie's versions | Grouped under the movie | The default version is imported and plays; the others are not imported | Grouped under the movie as they are imported |
| A version or an extra removed on the server | Leaves Kodi at the next sync | Leaves with Kodi's **Clean library** on Kodi 23; on Kodi 22 it stays until the movie leaves | Leaves Kodi at the next sync |
| Season plots | Follow the server | Set when the show is imported | Follow the server |
| Favourite episodes | Tagged in Kodi's library, and the **Favorite episodes** node lists them | In Kofin's own views | Tagged in Kodi's library, and the **Favorite episodes** node lists them |
| Default, forced and hearing-impaired stream flags | Set | Not set | Set |
| A collection whose movies have all left | Removed | Its empty set stays until **Clean library** runs; nothing lists it | Removed |
| Recently added albums | Follow the server's order | Ordered by when Kodi scanned them | Follow the server's order |
| Chapter images | The server's images in the chapter list | None | The server's images in the chapter list, when a movie or an episode plays directly |
| [[SyncPlay]] fine sync | Through the inputstream.tempo add-on | A group member follows the group's commands | Keeps the group's position between commands |

## Installing

Both repositories, and how to install them, are at [kontell/repository.kontell](https://github.com/kontell/repository.kontell).

If **Kofin Companion** is installed, uninstall it. Kofin no longer uses it.

## Migration from 0.29 series

The two cannot share a library. Kofin 0.96 does not adopt rows the 0.29 series wrote, and the first time it sets a profile up Kodi's library must hold none of them; local sources and other add-ons' content can stay. Until then it syncs nothing, and **Library status** on the Library tab of its settings reports **Library sync is off**; browsing and playback through the add-on still work.

**Clean before you update.** Kofin 0.96 has no **Clean databases** button. The first two ways below empty Kodi's whole video and music library, local sources included; the third removes Kofin's rows alone.

### With Clean databases

While still on 0.29.2:

1. **Log out** — Settings → Account.
2. Run **Clean databases**.
3. Install the development repository and install Kofin from it.
4. Log in and choose the libraries to sync.

### By deleting the database files

If you have already updated, or would rather not use the tool, close Kodi and delete from the profile's `userdata` folder:

- `Database/MyVideos*.db` and `Database/MyMusic*.db`. Kodi makes new, empty ones when it next starts.
- `addon_data/plugin.video.kofin/kofin.db` (with `kofin.db-wal` and `kofin.db-shm` if they are there) and `addon_data/plugin.video.kofin/sync.json`.

### Whichever way

- It is **per Kodi profile**.
- Clean databases leaves Kodi's databases in the faster journal mode the 0.29 series set; new database files start in Kodi's default.

Going back to 0.29.2 needs the same clean start: it does not adopt a library Kofin 0.96 filed either.
