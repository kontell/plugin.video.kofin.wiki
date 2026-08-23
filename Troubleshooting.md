# Troubleshooting

Ask for help in the [Kodi forum thread](https://forum.kodi.tv/showthread.php?tid=388267), or open an [issue](https://github.com/kontell/plugin.video.kofin/issues) if you can name a bug. Either way, bring a log.

## Getting a log

Turn on debug logging in Kodi — Settings → System → Logging → Enable debug logging — then reproduce the problem and find `kodi.log`:

| Platform | Path |
| --- | --- |
| Linux | `~/.kodi/temp/kodi.log` |
| Windows | `%APPDATA%\Kodi\kodi.log` |
| macOS | `~/Library/Logs/kodi.log` |
| Android | `Android/data/org.xbmc.kodi/files/.kodi/temp/kodi.log` |

Kofin tags its own lines `[kofin]`, so `grep kofin kodi.log` usually shows what it did.

**Kodi's log contains your Jellyfin access token**, inside the stream URLs it records. Redact before posting it in public.

## Common problems

### "Sync paused: unknown Kodi database v###"

Kofin writes only the Kodi database versions it has been tested against and refuses the rest rather than risk your library. Browsing, playback and downloads still work — only syncing into Kodi's own database is paused. See [[Kodi version support]].

### Synced items vanish after a library scan

Look in `userdata/advancedsettings.xml` for `<cleanonupdate>true</cleanonupdate>`. Kodi's clean pass treats plugin paths as missing files and deletes the rows. Kofin warns about this at startup and deliberately will not edit the file for you — remove the setting yourself.

### Music categories lost Genres, Artists and Albums

Kodi replaces its own music node tree with your profile's as soon as the profile has one, and never merges the two — so an older Kofin could hide the defaults the first time a music library synced. Update Kofin and restart Kodi: it puts Kodi's own nodes back at service start.

### A custom node or widget doesn't appear

Kodi does not re-read a new or edited node file until the skin reloads. Reload the skin or restart Kodi. See [[Custom nodes and widgets]].

### "Fine sync needs inputstream.tempo 21.4.1 / 22.4.1"

Shown once when you join a SyncPlay group and the [inputstream.tempo](https://github.com/kontell/inputstream.tempo) add-on is missing, disabled, or older than 21.4.1 (Kodi 21) / 22.4.1 (Kodi 22). The group still follows commands; install or update the add-on from its [releases page](https://github.com/kontell/inputstream.tempo/releases) for fine sync. Older builds dropped the first packets after a seek, which some hardware decoders could not take — that is why they are refused. See [[SyncPlay]].

### "Fine sync stopped: rate mismatch"

A member's playback kept running away from the group at a steady rate, faster than a speed correction can keep up with, so Kofin stopped correcting that item. Almost always Kodi's *Sync playback to display* is on and the panel cannot match the video's frame rate (a 23.976 fps film on a 50 Hz mode runs 4 % fast). Turn that Kodi setting off. See [[SyncPlay]].

## Getting an AI agent to help

Kofin is developed with [kodi-drive](https://github.com/kontell/kodi-drive) — a set of Kodi skills for coding agents, covering how Kodi actually behaves and how to find out. If you have Claude Code, Grok Build or any tool that reads the [Agent Skills](https://agentskills.io) standard, it can read your log, the add-on source and Kodi's own source and get much further than a forum post.

Clone what you want it to read:

```sh
mkdir -p ~/dev && cd ~/dev
git clone https://github.com/kontell/plugin.video.kofin.git
git clone https://github.com/kontell/kodi-drive.git
git clone --depth 1 --branch Omega https://github.com/xbmc/xbmc.git   # Kodi 21; use master for Kodi 22
git clone --depth 1 https://github.com/jellyfin/jellyfin.git
cd ~/dev/plugin.video.kofin
```

Claude Code loads the skills from a plugin instead, if you prefer:

```
/plugin marketplace add kontell/kodi-drive
/plugin install kodi-drive
```

Start the agent in `~/dev/plugin.video.kofin` and give it the problem, the versions and the log:

```text
Load the kodi-drive skills, starting with kodi-orientation and kodi-triage.

I'm running Kofin 0.17.0 on Kodi 21.3, against Jellyfin 10.11. My music
library syncs but the albums have no artwork in Kodi. Debug logging is on
and my log is at ~/.kodi/temp/kodi.log.

Read the log and the add-on source in this repo, and tell me what is failing
before you change anything. Kodi's source is in ~/dev/xbmc and Jellyfin's in
~/dev/jellyfin if you need them.
```

Two things make the difference: tell it the exact Kodi, Kofin and Jellyfin versions, and ask it to diagnose before it edits. If it finds a real bug, that diagnosis is exactly what an [issue](https://github.com/kontell/plugin.video.kofin/issues) wants.
