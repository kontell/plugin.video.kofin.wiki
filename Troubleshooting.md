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

### A feature is missing

**Library status** on the Library tab counts what the running Kodi lacks under **Not on this Kodi**; select the line to see which features. Nothing is wrong: the feature needs an interface this Kodi does not have. See [[Kodi versions]].

### "Kodi cannot import" in Library status

Kodi's library holds a special only if it has an episode number. Select the line to see which ones. Give each an episode number on the server, or play them from the Kofin add-on.

### "Library sync is off"

Kodi's library holds rows an earlier Kofin wrote directly, which this Kofin does not adopt. See [[Kodi versions]].

### Synced items vanish after a library scan

Look in `userdata/advancedsettings.xml` for `<cleanonupdate>true</cleanonupdate>` and remove it. On Kodi 22, a clean that runs while Kofin is disabled or failing deletes Kofin's video items. A music update while Kofin is disabled or failing deletes every song on Kodi 22 and Kodi 23, with the setting on or off. See [[Library syncing]].

### A custom node or widget doesn't appear

Kodi does not re-read a new or edited node file until the skin reloads. Reload the skin or restart Kodi. See [[Custom nodes and widgets]].

### "Fine sync stopped: rate mismatch"

A member's playback kept running away from the group at a steady rate, faster than a speed correction can keep up with, so Kofin stopped correcting that item. Almost always Kodi's *Sync playback to display* is on and the panel cannot match the video's frame rate (a 23.976 fps film on a 50 Hz mode runs 4 % fast). Turn that Kodi setting off. See [[SyncPlay]].

## Getting an AI agent to help

Kofin is developed with [kodi-drive](https://github.com/kontell/kodi-drive) — a set of Kodi skills for coding agents, covering how Kodi actually behaves and how to find out. If you have Claude Code, Grok Build or any tool that reads the [Agent Skills](https://agentskills.io) standard, it can read your log, the add-on source and Kodi's own source and reliably diagnose any problem.

Clone what you want it to read:

```sh
mkdir -p ~/dev && cd ~/dev
git clone https://github.com/kontell/plugin.video.kofin.git
git clone https://github.com/kontell/kodi-drive.git
git clone --depth 1 https://github.com/xbmc/xbmc.git   # master covers Kodi 22 and 23
git clone --depth 1 https://github.com/jellyfin/jellyfin.git
cd ~/dev/plugin.video.kofin
```

Claude Code loads the skills from a plugin instead, if you prefer:

```
/plugin marketplace add kontell/kodi-drive
/plugin install kodi-drive
```

Start the agent in `~/dev/plugin.video.kofin` and give it the problem:

```text
Load the kodi-drive skills, starting with kodi-orientation and kodi-triage.

I'm running Kofin and something is wrong.

The Kodi device can be access via (adb, ssh, local device, etc)

Diagnose the problem first and use the Kodi/ Jellyfin sources in ~/dev/* as necessary.
```

The two things that make it work well: giving it access to the git clones and adb/ ssh access to the problem device.
