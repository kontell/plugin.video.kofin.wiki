# SyncPlay

Watch in step with other Jellyfin clients — everyone's playback starts, pauses and seeks together.

Turn on **Enable SyncPlay** on the Playback tab. A **SyncPlay** entry appears at the root of the add-on; with the setting off there is no entry and no SyncPlay running at all.

From that entry you can start a **New group…**, join one someone else has running, or **Leave group**. Start playing something while in a group and the group follows you.

## Staying in sync

- **Drift correction** nudges playback speed to hold position with the group, rather than only obeying the group's play/pause/seek commands. It needs Kodi's own *Sync playback to display* setting.
- **Sync tolerance (ms)** is how far out you have to drift before correction engages. Lower is tighter and corrects more often; 75 ms by default.
- **Group notifications** shows members joining and leaving, and waiting-for-others messages. Errors are always shown regardless.

## Get the server plugin

SyncPlay works against a stock Jellyfin server, but works considerably better with [SyncPlay V2](https://github.com/kontell/jellyfin-plugin-syncplayv2) installed — see [[Companion server plugins]]. The server plugin is backwards compatible with existing clients.

## Downloads and groups

If the item is downloaded on your device it plays from your disk while the group plays from the server; you stay in sync either way. See [[Downloads]].
