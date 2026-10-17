# Kodi version support

Kofin runs on Kodi 21 "Omega" and Kodi 22 "Piers".

This page is about the 0.29 series and earlier. The [[API sync variant]] (0.90 to 0.94) writes none of Kodi's databases, has no such gate and runs on Kodi 22 only; Kofin 0.95 and later run on [[Kodi 23]] and write none of them either.

Syncing writes Kodi's own databases directly, so it is allowed only against database versions Kofin has been tested against. Any other version is **refused for writing** rather than risking your library:

| Kodi | Video database | Music database |
| --- | --- | --- |
| 21 "Omega" | MyVideos131 | MyMusic83 |
| 22 "Piers" | MyVideos146, MyVideos147 | MyMusic84 |

## When a version is refused

The Library tab shows **Sync paused: unknown Kodi database v###**, and nothing is written into Kodi's library.

Everything else keeps working — browsing your libraries through the add-on, playback, downloads and SyncPlay are all unaffected, because none of them touch Kodi's database.

This normally means Kodi has moved ahead of Kofin: a new Kodi release bumped the schema and support has not been added yet. Report it with your Kodi version and the number from that message, and stay on browsing until it lands.

## Why not just write anyway

Kodi's database changes shape between releases, and writing rows that fit the wrong shape corrupts a library quietly rather than loudly. Adding a version means capturing the new schema, checking every writer against it and proving the result is identical to the previous release's, which is why it is a deliberate step rather than a version bump.
