# SyncPlay

Watch in step with other Jellyfin clients — everyone's playback starts, pauses and seeks together.

Turn on **Enable SyncPlay** on the Playback tab. A **SyncPlay** entry appears at the root of the add-on.

From that entry you can start a **New group…**, join one someone else has running, or **Leave group**. Start playing something while in a group and the group follows you.

## Staying in sync

Everyone converges on the group's commands — start, pause, seek. Between commands, **fine sync** keeps a member on the group position without skipping: when a member has slipped, it plays a few percent faster or slower for a few seconds to catch up.

Fine sync needs the [inputstream.tempo](https://github.com/kontell/inputstream.tempo) add-on. Kofin lists it as a recommended dependency, so Kodi offers it where a build exists for your platform; without it a group still follows commands, and Kofin says so once when you join a group. Kodi's *Sync playback to display* needs to be turned off for fine sync to work.

On the Playback tab:

- **Fine sync through inputstream.tempo** — on by default. Direct-play video only: a transcoded stream or a music track follows commands alone. Audio is decoded to PCM for the session, so **passthrough is suspended** while you are in a group.
- **Largest error closed by tempo (ms)** — up to this much slip is closed by a speed change; anything larger is closed with a skip. 2.5 seconds by default; higher means fewer skips and longer speed changes.
- **Fastest correction speed (%)** — the most playback speed may change during a correction, 25 % by default (a 2.5 second slip takes 10 seconds). Changes above 5 % ramp in and out rather than jumping. Lower is less noticeable but slower.
- **Shorter video queue during sessions (Kodi 22)** — sets Kodi's *Audio/video queue time* to 1 second while in a group and puts your value back afterwards, so a correction is heard in about 2 seconds instead of 5. Turn it off on a slow or unreliable network. Kodi 21's queue is fixed at 8 seconds.
- **Group notifications** shows members joining and leaving, and waiting-for-others messages. Errors are always shown regardless.

If playback on a member keeps running away from the group at a steady rate — typically *Sync playback to display* on with a panel that cannot match the frame rate — Kofin stops correcting that item and shows *Fine sync stopped: rate mismatch* once.

## Get the server plugin

SyncPlay works against a stock Jellyfin server, but works considerably better with [SyncPlay V2](https://github.com/kontell/jellyfin-plugin-syncplayv2) installed — see [[Companion server plugins]]. The server plugin is backwards compatible with existing clients.

## Downloads

If the item is downloaded on your device it plays from your disk while the group plays from the server; you stay in sync either way. See [[Downloads]].

## Transcoding

Transcoded playback is supported but fine sync will have to work harder for a transcoding member. When skipping expect a transcoding member to take a little time to catch up with the group, but they should catch up.

## Hot joining

When a member joins an in-progress playback group, existing members should not be disturbed.

## Testing your server

[syncplay-conformance](https://github.com/kontell/syncplay-conformance) drives your server with fake clients and checks the behaviours SyncPlay depends on — useful for finding out what your server actually supports before blaming a client.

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