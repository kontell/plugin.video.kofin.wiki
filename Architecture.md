# Architecture

A map for anyone reading the source. The design records live in `docs/` in the repository; this is the orientation.

## Two processes

**The plugin** (`default.py` → `lib/kofin/plugin/`) handles every `plugin://` invocation — listings, playback resolution, context items, settings buttons. It is started fresh for each one and must stay thin.

**The service** (`service.py` → `lib/kofin/service/`) runs in the background for as long as Kodi does: syncing, the websocket, player monitoring, downloads and SyncPlay. Anything with state belongs here.

The two talk through a closed set of messages (`core/ipc.py`) and a small set of shared window properties (`core/state.py`). Nothing else crosses.

## Where things are

| | |
| --- | --- |
| `lib/kofin/core/` | Settings, credentials, HTTP, the Jellyfin API surface, logging |
| `lib/kofin/plugin/` | Route handlers — browse, play, context menus, pickers |
| `lib/kofin/service/` | The background service and its workers |
| `lib/kofin/sync/` | The Kodi database writers, the sync pipeline, nodes and playlists |
| `lib/kofin/downloads/` | Download queue, files, and offline resolution |
| `lib/kofin/syncplay/` | Group state and timing |

## Three databases

- **Kodi's own** MyVideos and MyMusic — written directly, and only at versions the [[schema gate|Kodi-version-support]] allows.
- **`kofin.db`** — maps Jellyfin ids to Kodi ids, with checksums so a repeated sync is a no-op.
- **`sync.json`** — the resumable work queue. An entry leaves it on success, or when the server says the item is gone.

Chapter thumbnails additionally write Kodi's texture cache at playback time, and revert it afterwards.

## Tests

`tests/unit` runs against Kodistubs and fakes. The writer suite builds pristine databases from checked-in schema dumps and runs the real writers against every supported Kodi version, checking full fidelity, idempotency and that removal leaves no orphans. See [[Building and testing]].
