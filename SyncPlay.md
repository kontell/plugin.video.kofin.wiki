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

## Testing your server

[syncplay-conformance](https://github.com/kontell/syncplay-conformance) drives your server with fake clients and checks the behaviours SyncPlay depends on — useful for finding out what your server actually supports before blaming an add-on.

It needs Python 3.11+ and two or three throwaway users with SyncPlay access set to *Allow creating and joining groups* and at least one movie in their library:

```bash
git clone https://github.com/kontell/syncplay-conformance
cd syncplay-conformance
python3 -m venv .venv && . .venv/bin/activate
pip install -r requirements.txt

python -m syncplay_kit run \
    --base https://your.jellyfin.server \
    --user syncbot-a:pw --user syncbot-b:pw --user syncbot-c:pw \
    --suite fast
```

`--suite fast` takes 2–3 minutes; `--suite all` adds the disconnect/reconnect scenarios (about 5 minutes more). With only two users, the scenarios that need a third member are skipped. Each scenario prints `PASS` or `FAIL` and the run exits 0 only if everything passed; `python -m syncplay_kit list` shows the scenarios individually.

What to expect:

- **Stock Jellyfin (protocol v1):** most of the run fails, and that is the point. Only `group_info_members` tests plain v1 behaviour; the robustness checks (`group_wait_deadline`, `buffering_grace_*`) and every v2 scenario fail by design — they are exactly what [SyncPlay V2](https://github.com/kontell/jellyfin-plugin-syncplayv2) fixes.
- **With SyncPlay V2 installed:** the full suite should pass (`hot_join` needs plugin 10.11.0.2 or later).

If SyncPlay only misbehaves through your reverse proxy, `python tools/doctor.py --base https://your.jellyfin.server --user alice:secret` checks the deployment itself — WebSocket upgrade, keep-alives, clock offset — with proxy templates in the kit's `docs/operators.md`.

## Downloads and groups

If the item is downloaded on your device it plays from your disk while the group plays from the server; you stay in sync either way. See [[Downloads]].
