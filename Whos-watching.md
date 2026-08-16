# Who's watching?

Jellyfin can put more than one user on a session. When it does, everything watched on that device counts for all of them — watched flags and resume points land on every account, not just the one you logged in with.

Kofin surfaces this as a **Who's watching?** entry at the root of the add-on. Open it, tick whoever is on the sofa, confirm.

The logged-in user owns the session and is always on it, so they appear in the dialog title rather than as a checkbox.

The choice survives a Kodi restart. Jellyfin sessions do not, so Kofin re-attaches the same people when a new session comes up.

## The shortlist

A server with fifty accounts makes that dialog useless, so the Advanced tab has **Who's watching shortlist** to narrow it:

- **All** — everyone on the server (the default).
- **A selection** — just the people who watch on this device.
- **Nothing at all** — the feature is off. The root entry disappears and anyone currently attached is detached, since the picker was the only way off the session.

## For skins

The root entry's visibility and the current co-watchers are published as window properties, so a skin can put the same control on its home screen. See [[Skin integration]].
