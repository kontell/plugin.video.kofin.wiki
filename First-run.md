# First run

Kofin appears under Add-ons → Video add-ons → Kofin. Open it and choose Settings, or open the add-on's settings directly.

## 1. Connect

On the **Account** tab, enter your server address and press **Log in…**. You can log in with a username and password, or with Quick Connect.

The address may be a bare host or IP (`192.168.1.10`), a `host:port`, or a full URL. `http` and port `8096` are assumed when you leave the scheme and port out. Use `https://` over the internet.

**Test connection** re-checks the server without logging out, and is the quickest way to tell a wrong address from a wrong password.

Log in stores a Jellyfin access token — not your password — in Kodi's add-on settings. Like every Kodi add-on setting it is plain text under `userdata/addon_data/plugin.video.kofin/`, so be careful sharing Kodi backups. Logging out revokes the token on the server.

## 2. Browse, or sync

You can use Kofin now: open it and your libraries are there, served live from the server.

To have libraries become part of Kodi's own library instead, go to the settings **Library** tab → **Select libraries to sync** and tick the ones you want. The background service syncs them; the first pass can take a while and later ones are incremental.

Which to choose is [[Browsing vs syncing]] — it is the one page worth reading before you decide.

## 3. Optional, but worth knowing

- **Playback** tab — intro/credit skipping and Play Next are off by default. See [[Segment skipping and Up Next]].
- **Transcoding** tab — Kofin direct plays where it can. See [[Playback]].
- **Downloads** tab — off by default. See [[Downloads]].
- For faster syncing, install the [[Companion server plugins]].
