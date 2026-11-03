# Kofin and Local Libraries

You can keep a local Kodi library, scanned from your own files, beside the libraries Kofin syncs. Kodi keeps one library for both and treats some items from the two as the same item. This page says what happens when the same show, movie, collection or album is in both. It applies to Kodi 22 and Kodi 23.

## What Kodi merges

| Item | Kodi makes one item of the two when they have | What you see |
| --- | --- | --- |
| TV show | the same IMDb, TMDb or TVDB id, or the same title and premiere date | One show with both sources' episodes, with the server's details and artwork |
| Collection | the same name | One collection with both sources' movies, with the server's artwork and plot |
| Album | the same MusicBrainz album id | One album with both sources' songs |
| Artist | the same MusicBrainz artist id, or the same name | One artist |
| Genre, actor, studio, tag | the same name | One entry |

Episodes and songs are never merged. If both sources have the same episode, the show lists it twice.

An album whose files carry no MusicBrainz ids stays an album of its own, but its artist is still merged by name.

Each source's items keep their own watched states. Marking one of your episodes watched sends nothing to the server, even inside a show Kofin shares.

## The same movie in both

Each copy is a movie of its own, so Kodi lists the movie twice.

The exception is a copy that a scraper identified, rather than an NFO file, and that Kodi scanned after Kofin imported the movie. With **Group the different versions of videos** on **Auto**, Kodi makes that copy a version of Kofin's movie. Auto is the default; the setting is under **Settings** > **Media** > **Library** > **Video Library**. Kodi then shows one movie, and it plays your copy because **Make the most recent version the default version** is on by default.

- To play Kofin's copy, open the movie's context menu, choose **Manage...** > **Manage versions**, select Kofin's version and choose **Set as default**.
- To keep the copies apart in future scans, set **Group the different versions of videos** to **Off**.
- To keep Kofin's copy as the default in future scans, turn off **Make the most recent version the default version** (an Advanced setting).

Either way, Kofin keeps syncing the movie.

## Removing things

When you untick a library in Kofin, or an item leaves the server, only Kofin's items go:

- **A show both sources have** goes with Kofin's episodes, and Kofin then has Kodi scan your source, so your show comes back with its episodes and watched states. This needs your files to be in a Kodi source (**Videos** > **Files**).
- **A movie that is a version of Kofin's** comes back as a movie of its own.
- **A collection** stays while one of your movies is in it.
- **An album both sources have** keeps your songs.

**Clean library** and **Repair libraries** keep your items. Run **Clean library** with Kofin enabled ([[Library syncing]] explains why).

When you remove your own source from Kodi, or set its content to **None**, Kodi deletes a show it shares with Kofin, Kofin's episodes included. Kofin notices and imports them again within seconds. A movie that is a version of Kofin's stays, playing Kofin's copy.

Kofin also imports again anything of its own that you remove from Kodi's library with **Remove from library**. To remove Kofin's items, untick the library in **Select libraries to sync**, or remove them on the server.

## Kofin's download folder

Don't add Kofin's download folder as a source in the same Kodi profile. Kofin already plays downloaded items from it, and Kodi would add each download as a second copy, which stays after the download is deleted until you run **Clean library**. **Export NFO files and artwork** ([[Downloads]]) is for a separate Kodi profile or another program that reads the folder.
