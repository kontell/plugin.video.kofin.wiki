# Settings reference

Every tab in Kofin's settings, in order. Defaults in brackets.

## Account

Server address, **Log in…** / **Log out**, and the server and user you are connected as. **Use Jellyfin's default tracks** (on by default) makes playback honour the audio and subtitle preferences on your Jellyfin account; **Jellyfin account settings** is only shown while that is on, and edits those preferences without leaving Kodi. **Test connection** re-checks the server without logging out.

**Clean databases** (visible only while logged out) removes Kofin's and jellyfin-kodi's library data — see [[Migrating from Jellyfin-Kodi]] and [[Uninstalling]]. **Restart Kofin** bounces the background service.

## Library

| | |
| --- | --- |
| **Select libraries to sync** | Which server libraries become Kodi library rows ([[Browsing vs syncing]]) |
| **Synced libraries** / **Sync status** | Read-only: what is synced and how it is going |
| **Update libraries** | Run a sync now |
| **Repair libraries** | Re-build everything rather than only what changed |
| **Refresh boxsets** | Rebuild movie sets |
| **Notify about new content** | Toast when new items are added [on] |
| **Movies: prefer critic rating** | Rotten Tomatoes instead of the community rating, rescaled to Kodi's ten [off] |

## Sync

| | |
| --- | --- |
| **Hide update status below (items)** | Silence the progress dialog for small syncs [100] |
| **Sync during video playback** | Keep applying updates while watching [on] |
| **Sync music playlists** | Mirror Jellyfin playlists to Music → Playlists → Kofin, one way [off] |
| **Items per request** / **Download threads** | Sync pacing [50 / 3] |
| **Compress artwork**, **Maximum artwork resolution** | Cap and re-encode art [off / unlimited] |
| **Chapter images from the server** | Jellyfin chapter thumbnails in Kodi's chapter list [on] |
| **Pre-cache cast images when idle** | Instant cast art in info dialogs, at ~60 KB a person [off] |

## Skipping & Next up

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
| **Resume offset (seconds)** | Rewind on resume [10 back] |
| **Who's watching shortlist** | Which users the picker offers ([[Who's watching|Whos-watching]]) |
| **Enable Delete from server** | Adds Delete to the Jellyfin actions menu. Permanent, and for everyone [off] |
| **Delete without confirmation** | [off] |
| **Offer to delete after watching** | Always asks, whatever the setting above says [off] |
| **Reuse language invoker** | Faster plugin listings. Turn off if several skin widgets load `plugin://` paths at once; needs a Kodi restart [[Custom nodes and widgets]] [on] |
