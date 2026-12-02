# Architecture

A map for anyone reading the source. The design records live in `docs/` in the repository (`docs/README.md` is the index); this is the orientation.

## Two processes

**The plugin** (`lib/default.py` → `lib/kofin/plugin/`) handles every `plugin://` invocation — listings, playback resolution, context items, settings buttons, and the listings Kodi's scanner reads. It is started fresh for each one and must stay thin.

**The service** (`lib/service.py` → `lib/kofin/service/`) runs in the background for as long as Kodi does: syncing, the websocket, player monitoring, downloads and SyncPlay. Anything with state belongs here.

The two talk through a closed set of messages (`core/ipc.py`) and a small set of shared window properties (`core/state.py`). Nothing else crosses.

The context menu's entries are scripts of their own (`lib/context_*.py`), each a call into `lib/kofin/plugin/`. Every entry script sits in `lib/`, beside the `kofin` package it imports, because Kodi puts a script's own folder first on its `sys.path`.

## Where things are

| | |
| --- | --- |
| `lib/kofin/core/` | Settings, credentials, HTTP, the Jellyfin API surface, the capability contract, logging |
| `lib/kofin/plugin/` | Route handlers — browse, play, context menus, pickers |
| `lib/kofin/service/` | The background service and its workers |
| `lib/kofin/sync/backends/api/` | The sync: the catalogue, the scanner's source, the pass that patches rows through JSON-RPC, the capability profile |
| `lib/kofin/sync/` | Nodes, playlists and the shared metadata model |
| `lib/kofin/downloads/` | Download queue, files, and offline resolution |
| `lib/kofin/syncplay/` | Group state and timing |

## How a library gets into Kodi

Kofin never opens Kodi's databases. Each synced library is a plugin source that Kodi's scanner imports as it would a folder of files, and Kofin then keeps the rows current through JSON-RPC: it reads them back, compares them with what the server says, and patches the difference. What a Kodi can take is decided at run time from its JSON-RPC schema and add-on API ([[Kodi versions]]).

Kofin's own state is **`kofin.db`** in its add-on data folder: the catalogue of what the server has, what Kodi was given, and what is still pending.

## Tests

`tests/unit` runs against Kodistubs and fakes, with a fake Kodi that answers the scanner's and JSON-RPC's calls the way each supported Kodi does, so a pass is tested against the full feature set and against a Kodi 22 without it. See [[Building and testing]].
