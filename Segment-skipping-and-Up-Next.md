# Segment skipping and Up Next

Both are on the **Playback** tab, and both are off until you turn them on.

## Media segments

Jellyfin marks up intros, credits, recaps, previews and commercials. Turn on **React to media segments** and Kofin fetches them at playback start.

Each type is then set independently:

| Setting | Default |
| --- | --- |
| **Intros** | Ask |
| **Credits** | Ask |
| **Recaps** | Off |
| **Previews** | Off |
| **Commercials** | Off |

- **Off** — the segment is ignored.
- **Auto** — playback skips past it.
- **Ask** — a skip button appears; press it or ignore it.

**Hide the skip button after** (50% by default) takes the button away once the segment is half gone, so it stops covering the picture for a skip you have clearly decided against.

Your server has to have the segments in the first place — that means a Jellyfin plugin that detects them, such as Intro Skipper.

## Up Next

**Offer Play Next** puts the next episode on screen at the credits, or near the end when the episode has no credits segment.

- **Play Next lead time** — how many seconds before the end it appears, when there is no credits segment to go on. 30 by default.
- **Autoplay next episode** — start the next one when the prompt runs out instead of stopping.
