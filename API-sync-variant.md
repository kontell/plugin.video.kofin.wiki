# API sync variant

Kofin exists in two variants under one add-on id. Both sync your Jellyfin libraries into Kodi's own library; they differ in how the rows get there.

| | SQL variant | API variant |
| --- | --- | --- |
| Versions | 0.29.x and earlier | 0.90 and later |
| Kodi | 21 "Omega" and 22 "Piers" | 22 "Piers" only |
| How it syncs | Writes Kodi's video and music databases directly | Kodi's scanner and JSON-RPC, with no database access |
| Published in | Kontell Repository | Kontell Development Repository, as pre-releases |

Browsing, playback, downloads, SyncPlay and everything else outside the sync are the same in both.

## Why it exists

Kodi's [add-on rules](https://kodi.wiki/view/Add-on_rules) do not allow an add-on to open Kodi's databases, and that is how the SQL variant syncs, as jellyfin-kodi did before it. The API variant is the sync rebuilt inside those rules.

- Each synced library is offered to Kodi as a plugin source. Kodi's scanner imports it the way it imports a folder of files, and Kofin keeps the rows current through JSON-RPC. Kofin's own state stays in its add-on data folder.
- Kofin changes only the rows Kodi filed from Kofin's own paths, so local sources and other add-ons' library content can share the library with it.
- With no database to write there is no [[database version gate|Kodi version support]].

## Kodi 21 "Omega"

The API variant needs interfaces that Kodi 22 added. It does not install on Omega and will not be ported to it: on Omega, stay on the 0.29 series. The development repository's Kofin builds cannot be installed there.

## Installing

The 0.9x releases are pre-releases, published in the **Kontell Development Repository**. Install [repository.kontell.dev-1.0.0.zip](https://kontell.github.io/repository.kontell/repository.kontell.dev-1.0.0.zip).

Both variants share an add-on id, so once the development repository is installed Kodi's automatic updates take 0.29.x to 0.9x. If you already use Kofin, read the next section first.

## Upgrading from 0.29.x

The two variants cannot share a library. The API variant does not adopt rows the SQL variant wrote, and the first time it sets a profile up Kodi's library must hold none of them. Until then it syncs nothing, and **Library status** on the Library tab of its settings reports **Library sync is off**; browsing and playback through the add-on still work.

From 0.93.4, local sources and other add-ons' library content can stay. Up to 0.93.3, Kodi's video and music libraries both had to be empty.

**Clean before you update.** The API variant has no **Clean databases** button. The first two ways below empty Kodi's whole video and music library, local sources included; the third removes Kofin's rows alone.

### With Clean databases (recommended)

While still on 0.29.x:

1. **Log out** — Settings → Account.
2. Run **Clean databases**.
3. Install the development repository and install the 0.9x zip.
4. Log in and choose the libraries to sync.

### By deleting the database files

If you have already updated, or would rather not use the tool, close Kodi and delete from the profile's `userdata` folder:

- `Database/MyVideos*.db` and `Database/MyMusic*.db`. Kodi makes new, empty ones when it next starts.
- `addon_data/plugin.video.kofin/kofin.db` (with `kofin.db-wal` and `kofin.db-shm` if they are there) and `addon_data/plugin.video.kofin/sync.json`.

### Keeping local sources and other add-ons' content

For 0.93.4 and later. While still on 0.29.x:

1. Deselect every synced library in Kofin's settings and wait for the removal to finish.
2. Close Kodi and delete `addon_data/plugin.video.kofin/kofin.db` (with `kofin.db-wal` and `kofin.db-shm` if they are there) and `addon_data/plugin.video.kofin/sync.json`.
3. Install the development repository and install the 0.9x zip.
4. Choose the libraries to sync.

### Whichever way

- The check is made once, at first set-up.
- It is **per Kodi profile**.
- Clean databases leaves Kodi's databases in the faster journal mode the SQL variant set; new database files start in Kodi's default. See [the effect on import time](#import-time-and-wal).

Going back to 0.29.x needs the same clean start: the SQL variant does not adopt an API-variant library either.

## What is different in use

- An import is a Kodi library scan, one at a time. Kofin shows a progress bar for its own part and Kodi shows its scanning dialog for video.
- Two Kodi settings are changed for the import. **Ignore video extras on scan** is turned off once, with a notice, so that extras can be imported. **Download actor thumbnails** is turned off for the length of a large video scan and then put back.
- One setting, **Library nodes and playlists**, switches the Kofin node tree, the smart playlists and the Jellyfin playlists together.
- **Library status** on the Library tab lists each synced library with what is in Kodi and what is on the server, and names a library that needs a Repair.
- Kodi's own Movies and TV shows nodes are added beside Kofin's the first time the tree is written. The home screen shows them after one Kodi restart.
- Settings that only steered the direct database writer are gone: **Clean databases**, **Refresh boxsets**, the actor artwork pre-cache, the sync-during-playback limits and the language invoker toggle. A library leaves Kodi when you deselect it.

## Feature gaps

What the SQL variant does and the API variant does not, as of 0.93.2.

### Closed by the companion add-on

[Kofin Companion](https://github.com/kontell/service.kofin.companion) is an optional service add-on that does what Kodi's public interfaces cannot yet do. Install it from the Kontell Development Repository, under Services. Kofin works without it, and each row below then stays as the middle column describes.

| | Without the companion | With it |
| --- | --- | --- |
| Movie versions | Each version is imported as a movie of its own, to be grouped by hand in Kodi's Versions Manager | Grouped under their movie |
| Versions and extras removed or renamed on the server | Stay in Kodi until the movie leaves or Kodi's Clean library runs | Follow the server |
| Chapter images | None | The server's images in the chapter list |
| Favourite episodes | Listed in Kofin's own views only | Tagged in Kodi's library |
| Season plots | Set at import, never updated | Updated |
| Default, forced and hearing-impaired stream flags | Not set | Set |
| A collection whose movies have all left | Can stay behind as an empty set | Removed |
| Import time | Kodi's default journal mode | Much shorter, see below |

The companion add-on writes Kodi's databases. **It is a stopgap.** Each thing it does stands in for an interface Kodi lacks. The intention is to contribute those interfaces to Kodi and to retire the companion by Kodi 23.

#### Import time and WAL

Kodi creates its databases with a rollback journal, where each small write it commits is a journal file created, synced to disk and removed. On slow storage that is most of an import. The companion switches Kodi's databases to write-ahead logging (WAL) and adds three indexes for the name lookups Kodi's scanner makes for every cast member, tag and studio.

First imports on a Raspberry Pi 3 with its databases on an SD card:

| | Stock Kodi | With the companion |
| --- | --- | --- |
| 22,381 songs, 7,873 of them played | 52 min | 18 min |
| 1,788 movies (Kodi's scan) | 21 min | 7 min |
| 79 shows, 4,316 episodes (Kodi's scan) | 22 min | 5 min |

The journal mode is kept in the database file. It stays after the companion is removed, and a database the SQL variant ever wrote already has it.

### Still open

These are not covered by the companion.

**Music**

- Recently added albums are ordered by when Kodi scanned them, not by the server's date added.
- Artists are matched by name, and artist MusicBrainz ids are not sent.
- An album or an artist with no songs does not appear.
- Kodi's music library is one tree; there are no per-library music nodes.
- Song ratings are not synced.

**TV shows and movies**

- A special with no episode number and a season with no episodes cannot be filed by Kodi. They appear when browsing through the add-on.
- A collection none of whose movies are synced does not appear.
- A show's date added is the one Kodi derives from its newest episode.
- Watched state is synced for the movie, not for each of its versions.

**Downloads and playlists**

- The download badge is on movies and episodes, not on seasons and shows, and there is no Downloaded episodes node.
- Music-library download subscriptions are not available; playlist subscriptions are.
- The **Save playlist to Jellyfin** and **Download playlist** context menu entries are not there yet.
