# Library syncing

What happens when you tick or untick a library in **Select libraries to sync**.

## Adding a library

### 1. kofin.db enumeration

Kofin reads the library from the server into `kofin.db`, its own catalogue. Kodi has not been touched yet.

### 2. Kodi scanning

Kofin points Kodi's scanner at the library, music first. The scanner reads from `kofin.db`, not the server, and imports each item as it would a local file.

Video arrives with its metadata, artwork, cast, watched state and resume point. A movie names its collection, so Kodi creates the collection with a name and nothing else.

Songs arrive with their tags, and Kodi builds the albums and artists from them.

### 3. Kodi metadata update

Kofin reads each row back from Kodi, compares it with `kofin.db` and writes only the differences through JSON-RPC.

- **Collections** get their plot and artwork.
- **Albums and artists** get their artwork and descriptions.
- **Songs** get their play counts.
- **Video watched states and resume points** came with the scan, so they are written here only if they differ.

An item stays pending until its row has been read back, and a failed item is retried on the next pass. **Library status** shows what is pending.

### After the first sync

A new item takes the same three stages on its own. A changed watched state or resume point goes into `kofin.db` and then stage 3, with no scan.

## Removing a library

Untick the library and confirm. This affects this device only: the server is not touched.

### 1. kofin.db

Kofin marks every item of the library for removal and stops syncing it.

### 2. Kodi removal

- **Video:** one call, and Kodi deletes every row under the library.
- **Music:** Kodi has no call to remove music, so Kofin has the scanner read each album folder again with its songs gone. Albums and artists leave with their songs.

Nodes and playlists follow, if you use them.

### 3. Confirmation

Kofin reads Kodi back and forgets the items in `kofin.db` only once Kodi no longer lists them. Anything still there stays pending for the next pass.

A show in two libraries can share one Kodi row and leave with the removal. Kofin imports it again for the library that keeps it.

## Removal on Kodi 22 and Kodi 23

Video removal differs; music removal does not. A Kodi 23 without the Kontell changes behaves as Kodi 22 does.

| | Kodi 22 | Kodi 23 with the Kontell changes |
| --- | --- | --- |
| Deleting rows | Item by item | All in one database transaction |
| Lists and widgets on screen | Reload after every item, so removal is faster with none showing | Reload once, at the end |
| Progress bar | Counts the items as they go | Stays at 0 until the removal finishes |
| If the removal is interrupted | Items already deleted stay deleted, and Kofin removes the rest on the next pass | Nothing is deleted, and Kofin runs the removal again on the next pass |
| A collection left with no movies | Stays in Kodi's database until **Clean library**; nothing lists it | Deleted with its movies |

## Clean on update

**Leave it off.** Do not put `<cleanonupdate>true</cleanonupdate>` in `advancedsettings.xml`.

With it on, Kodi cleans the library after each library update. If that update runs while Kofin is disabled or failing, Kodi 22 cannot confirm Kofin's items and deletes them, up to the whole video library. Enabling Kofin again does not bring them back, and **Repair libraries** may bring back little or nothing. Kodi 23 with the Kontell changes keeps them.

Kofin does not need the setting: it removes items that leave the server. For anything left over, run **Clean library** by hand with Kofin enabled.

Leaving it off does not protect music. On both versions, a music update while Kofin is disabled or failing removes every song from the Kodi DB, with the setting on or off.

## Manual clean

Don't use with Kofin disabled on v22 as it will ask for confirmation for every folder (potentially thousands). Remove libraries through Kofin settings.

## Music - Update library on startup

Don't enable this in Kodi as it may start removing music entries before the Kofin service has started, requiring Kofin to then put them back.