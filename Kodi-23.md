# Kodi 23

Kofin 0.95 and later are for Kodi 23. They are the [[API sync variant]] with everything the companion add-on did on Kodi 22 done by Kodi itself.

| | |
| --- | --- |
| Versions | 0.95 and later |
| Kodi | 23 alpha 1 and later, with the Kodi changes listed below |
| Published in | Kontell Development Repository, as pre-releases |

## The Kodi it needs

Kofin uses thirteen changes to Kodi that are not in Kodi 23 yet: [kontell/xbmc #1 to #13](https://github.com/kontell/xbmc/pulls?q=is%3Apr+base%3Aconsolidated). A Kodi 23 without them does not install Kofin 0.95, and one that has some but not all of them installs it and leaves **Library sync is off**, with **Library status** naming what is missing.

## Installing

Install [repository.kontell.dev-1.0.1.zip](https://kontell.github.io/repository.kontell/repository.kontell.dev-1.0.1.zip) or later. Earlier versions of the repository list nothing on Kodi 23.

If **Kofin Companion** is installed, uninstall it. Kodi 23 does its work, and on Kodi 23 it does nothing.

## Coming from Kodi 22

A profile that ran the API variant on Kodi 22 keeps its library when Kodi is upgraded. Kofin 0.95 then lists the default, forced and hearing-impaired flags of every stream, which Kodi takes only when a library is imported again: **Library status** names each such library, and **Repair** imports it again.

A profile that ran the 0.29 series needs the clean start described in [[API sync variant|API-sync-variant#upgrading-from-029x]].

## What is different from Kodi 22

- A movie's versions are grouped under it as they are imported.
- A version or an extra removed on the server leaves Kodi at the next sync.
- The server's chapter images are in the chapter list when a movie or an episode plays directly.
- Favourite episodes are tagged in Kodi's library, and the **Favorite episodes** node lists them.
- Season plots follow the server.
- Streams carry the server's default, forced and hearing-impaired flags.
- A collection whose movies have all left is removed.
- Recently added albums follow the server's order.
- Kodi's databases use write-ahead logging and index the names it looks up, so imports are faster on slow storage.
