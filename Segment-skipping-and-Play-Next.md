# Segment skipping and Play Next

Both are on the **Skipping & Play Next** tab, default off.

## Media segments

If you have a Jellyfin server plugin which creates media segments, turn on **Skip media segments** and Kofin fetches them at playback start.

Each type is set independently:

| Setting | Default |
| --- | --- |
| **Intros** | Ask |
| **Credits** | Ask |
| **Recaps** | Off |
| **Previews** | Off |
| **Commercials** | Off |

*Hide the skip button after* (50% by default) takes the button away once the segment is half gone.

## Up Next

**Offer Play Next** puts the next episode on screen at the credits, or near the end when the episode has no credits segment.

- *Play Next lead time* — how many seconds before the end it appears, when there is no credits segment to go on. 30 by default.
- *Autoplay next episode* — start the next one when the prompt runs out instead of stopping.
