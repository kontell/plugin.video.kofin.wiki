# Installation

Kofin needs Kodi 21 "Omega" or Kodi 22 "Piers", and a Jellyfin server on 10.11 or later.

## From the repository

Install the [Kontell repository](https://github.com/kontell/repository.kontell) first — that is what keeps Kofin updated afterwards.

1. Download the repository zip from its releases page.
2. In Kodi, Settings → System → Add-ons, turn on **Unknown sources**.
3. Add-ons → Install from zip file → the repository zip.
4. Add-ons → Install from repository → Kontell Repository → Video add-ons → Kofin.

Kodi then updates Kofin along with everything else.

## Recommended: inputstream.tempo

[inputstream.tempo](https://github.com/kontell/inputstream.tempo) is what lets [[SyncPlay]] keep a group together between commands without skipping. It is a recommended dependency rather than a required one — it is a binary add-on and no build exists for every platform Kodi runs on — so Kodi offers it during installation where it can. Install **21.4.1 (Kodi 21) / 22.4.1 (Kodi 22) or later** from its [releases page](https://github.com/kontell/inputstream.tempo/releases); earlier builds are refused. Nothing else in Kofin needs it.

## From a zip

Releases are also published as an installable zip on the [releases page](https://github.com/kontell/plugin.video.kofin/releases). Install it the same way as the repository zip. Updates are manual if you install this way.

Next: [[First run]], or [[Migrating from Jellyfin-Kodi]] if you are coming from that add-on.
