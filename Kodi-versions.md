# Kodi versions

Kofin v0.29.2 writes to Kodi databases directly as emby/ jellyfin for Kodi do, it runs on Kodi v21 & v22.

Kofin 0.96 uses the Kodi API to sync Jellyfin libraries to Kodi databases, it runs on Kodi v22 & v23. 

It is built to work with contributions currently drafted on kontell/xbmc, where those contribs are not available it falls back to upstream Kodi capability either in v22 or v23.

| Kofin | Kodi | Published in |
| --- | --- | --- |
| 0.96 and later | 22 "Piers", and 23Q | Kontell Development Repository |
| 0.29.2 | 21 "Omega" and 22 "Piers" | Kontell Repository |

## What each Kodi gets

Kodi 23 gains the rows below through [changes to Kodi](https://github.com/kontell/xbmc/pulls?q=is%3Apr+base%3Aconsolidated) that are not in Kodi itself yet. [kontell/xbmc releases](https://github.com/kontell/xbmc/releases) has builds of Kodi 23 that carry them. A Kodi 23 without them has what Kodi 22 has.

| | Kodi v21 & v22, with Kofin 0.29.2 | Kodi v22 & v23 | kontell/xbmc |
| --- | --- | --- | --- |
| Library syncing | Kofin writes Kodi's databases directly | Kodi's scanner and JSON-RPC | Kodi's scanner and JSON-RPC |
| Movie versions | Grouped under the movie | The default version is imported and plays; the others are not imported | Grouped under the movie as they are imported |
| A version or an extra removed on the server | Leaves Kodi at the next sync | Leaves with Kodi's **Clean library** on Kodi 23; on Kodi 22 it stays until the movie leaves | Leaves Kodi at the next sync |
| Season plots | Follow the server | Set when the show is imported | Follow the server |
| Favourite episodes | Tagged in Kodi's library, and the **Favorite episodes** node lists them | In Kofin's own views | Tagged in Kodi's library, and the **Favorite episodes** node lists them |
| Default, forced and hearing-impaired stream flags | Set | Not set | Set |
| A collection whose movies have all left | Removed | Its empty set stays until **Clean library** runs; nothing lists it | Removed |
| Recently added albums | Follow the server's order | Ordered by when Kodi scanned them | Follow the server's order |
| Chapter images | The server's images in the chapter list | None | The server's images in the chapter list, when a movie or an episode plays directly |
| [[SyncPlay]] fine sync | Through the inputstream.tempo add-on | A group member follows the group's commands | Keeps the group's position between commands |
| Sync speed (WAL) | Fast, WAL on | Slow, WAL off\* | Fast, WAL on |

\* Kodi's databases use a rollback journal unless something switches them to write-ahead logging, and on these Kodis nothing does. To enable it by hand, close Kodi and run `sqlite3 <file> 'PRAGMA journal_mode=WAL'` on each `MyVideos*.db` and `MyMusic*.db` in the profile's `userdata/Database` folder. The mode stays in the file, and a database the 0.29 series ever wrote already has it.

## Installing

Both repositories, and how to install them, are at [kontell/repository.kontell](https://github.com/kontell/repository.kontell).

## Migration from 0.29 series

Libraries cannot be migrated, you must **clean before you update.** Kofin 0.96 has no **Clean databases** button.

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
