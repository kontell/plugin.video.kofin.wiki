# Settings reference

Every tab in Kofin's settings, in order. Defaults in brackets.

## Account

Server address, **Find servers on local network**, **Log in…** / **Log out**, and the server and user you are connected as. **Use Jellyfin's default tracks** (on by default) makes playback honour the audio and subtitle preferences on your Jellyfin account; **Jellyfin account settings** is only shown while that is on, and edits those preferences without leaving Kodi. **Test connection** re-checks the server without logging out. **Restart Kofin** bounces the background service.

## Library

| | |
| --- | --- |
| **Select libraries to sync** | Which server libraries become Kodi library rows ([[Browsing vs syncing]]) |
| **Show library update progress** | Kodi's library-update progress while a library syncs [on] |
| **Hide update status below (items)** | Hide that progress for syncs smaller than this [100] |
| **Library status** | What is synced, what is pending, what the sync is doing, whether the server has KofinSyncQueue ([[Companion server plugins]]), and what this Kodi lacks ([[Kodi versions]]) |
| **Notify about new content** | Toast when new items are added [on] |
| **Update libraries** | Re-read every library from the server now |
| **Repair libraries** | Remove and re-sync the libraries you pick, restoring watched state from the server |
| **Scheduled full update** | Re-read every library this often, in days. Turn it on if the server lacks the KofinSyncQueue plugin, or deletions there do not reach Kodi [off] |
| **Library nodes and playlists** | The Kofin library nodes and smart playlists, and Jellyfin playlists copied to Videos → Playlists → Kofin and Music → Playlists → Kofin. Off removes every node and playlist Kofin created and lists the synced libraries through Kofin's own entries instead [off] |
| **Maximum artwork resolution**, **Compress artwork** | Cap and re-encode synced artwork [1080 / on] |
| **Movies: prefer critic rating** | Rotten Tomatoes instead of the community rating, rescaled to Kodi's ten [off] |

## Skipping & Play next

Media segment skipping and the Play Next prompt. See [[Segment skipping and Up Next]].

## SyncPlay

Watch in sync with other Jellyfin clients. See [[SyncPlay]].

## Transcoding

Direct play, remux and transcode, codec and HDR allow-lists, resolution and bitrate caps, context-menu bitrates, and the separate music transcoding settings. All of it is [[Playback]].

## Downloads

Off by default; everything about it is [[Downloads]].

## Advanced

| | |
| --- | --- |
| **Verify SSL certificate** | [on] |
| **Notify on server connection changes** | [on] |
| **Use the server's splashscreen as the backdrop** | Your server's own artwork behind the add-on [on] |
| **Show cast in add-on listings** | Fetch cast and crew for the shorter add-on listings, so the information dialog can show them [off] |
| **Resume offset (seconds)** | Rewind on resume [10 back] |
| **Who's watching shortlist** | Which users the picker offers ([[Who's watching|Whos-watching]]) |
| **Enable Delete from server** | Adds Delete to the Jellyfin actions menu. Permanent, and for everyone [off] |
| **Delete without confirmation** | [off] |
| **Offer to delete after watching** | Always asks, whatever the setting above says [off] |
