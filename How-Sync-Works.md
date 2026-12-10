## When your list is updated

- **When an episode or movie finishes playing.** Jellyfin decides what counts as finished (by default, about 90% watched). Stopping earlier sends nothing.
- **When you mark one as played**, if **Ticking watched updates providers?** is on.
- **When you run Manual Sync.**

Only items in the user's **Libraries to check** are synced (all libraries, if none is ticked).

## How the anime is found

Sync doesn't search by title. It reads the **MyAnimeList ID** that the plugin's metadata gives the episode's season (or the movie), and finds that anime on your MyAnimeList list. So the metadata decides which anime is updated: fix a wrong match there ([[Metadata Setup]]). Anything without a MyAnimeList ID, such as a non-anime show, is skipped.

**Specials** (season 0) are matched to MyAnimeList's OVAs and specials by the episode's title.

**Long seasons:** if Jellyfin puts more episodes in a season than MyAnimeList has for that anime (a two-cour show filed as one season, say), the plugin follows the anime's **sequels** on MyAnimeList. It marks the earlier parts completed (an earlier part that's already completed is left alone) and updates the right later part. For example, episode 15 of a season whose anime has 12 episodes becomes episode 3 of the sequel.

## What gets changed

| On your list | What happens |
|---|---|
| **Watching** or **Plan to Watch** | Progress moves on to the episode you finished. The last episode marks it **Completed**. Episode 1 sets the start date, and the last episode sets the finish date. |
| **Completed** | With **Automatically set completed shows as rewatching?** on, episode 1 starts a re-watch (below). Otherwise, and for any later episode, it's left alone. |
| Being **re-watched** | Progress moves on. The last episode ends the re-watch and adds one to the re-watch count. |
| **On Hold**, **Dropped**, or not on the list | Left alone while **Only change anime in Plan To Watch?** is on. Otherwise progress is updated (and the anime added, if it wasn't there). |

Progress never goes backwards. Watching an episode you're already past changes nothing, except when it starts a re-watch.

## Re-watches

On MyAnimeList, a re-watch stays on the **Completed** list with the **re-watching** flag on.

1. Watching episode 1 of a completed anime turns the flag on and restarts the progress. The re-watch count doesn't change yet, and the first watch's dates are kept.
2. Each later episode moves the progress on.
3. The last episode turns the flag off and adds one to the re-watch count.

A one-episode anime or a movie does all three at once. Watching a later episode of a completed anime on its own isn't a re-watch, and changes nothing. This is how it works from v0.3.1 ([#12](https://github.com/StuxieDev/MyAnimeListPlugin/issues/12)).

## If an update fails

Nothing is retried later. Watch the episode again, or use **Manual Sync**. Jellyfin's log (**Dashboard → Logs**) has a line for each step, and that's the most useful thing to include in a bug report.
