## Turn it on

1. Open your anime library's settings (**Dashboard → Libraries → your library → Manage library**).
2. Under the metadata downloaders for **series**, **seasons**, **episodes** and **movies**, tick **MyAnimeList**, and move it to the top if you want it to win over the others. Do the same for **image fetchers** if you want MyAnimeList's posters.
3. Save, then refresh the library's metadata (**Scan Library → Replace all metadata**, or **Refresh metadata** on a single show).

**Sync needs this.** Sync finds the anime on your list through the MyAnimeList ID this metadata puts on each **season** (and on each movie). A season without a MyAnimeList ID isn't synced. If a show syncs the wrong anime, or nothing at all, fix its MyAnimeList ID first (see below).

## Naming your folders

For the best matches, name each show's folder after its MyAnimeList title, and its seasons `Season 01`, `Season 02`…:

```
Anime
└── Anime Name A
    ├── Specials
    │   └── Anime Name A - S00E01 - Special Title.mkv
    ├── Season 01
    │   ├── Anime Name A - S01E01-E02.mkv
    │   └── Anime Name A - S01E03.mkv
    └── Season 02
        └── Anime Name A - S02E01.mkv
```

- On MyAnimeList, each season is usually its own anime with its own ID, so check each season's MyAnimeList ID, not only the show's.
- If a special has several episodes, number them `S00E01`, `S00E02`… so the right one is picked.

## Choosing the anime yourself

To skip the search, put the MyAnimeList ID in the show's folder name as `[mal-<id>]`. The ID is the number in the anime's MyAnimeList address (`myanimelist.net/anime/16498/…` → `16498`):

```
Anime
└── Attack on Titan [mal-16498]
    └── Season 01
        └── Attack on Titan - S01E01.mkv
```

You can also use Jellyfin's **Identify** on a show or movie and enter the MyAnimeList ID.

## Settings

The **Metadata** tab under **Dashboard → Plugins → MyAnimeList**:

| Setting | What it does |
|---|---|
| **Primary / Backup Jikan URL** | Where metadata comes from. The plugin uses [Jikan](https://jikan.moe) (through [Tenrai](https://tenrai.org) by default) and switches to the backup if the primary fails. Leave them as they are unless you run your own Jikan. |
| **Title Language / Original Title Language** | Which of MyAnimeList's titles (Romaji, English, Japanese…) become the title and the original title. |
| **Filter People by Language Preference**, **People in Cast & Crew**, **Max People** | Which voice actors and staff are added, and how many. |
| **Max Genres** | How many genres are added. |
| **Search/Recent Cache Duration**, **Backup for Other Cache Duration** | How long results are kept before they're fetched again. |
| **Enable NSFW Results** | Include adult anime in searches. Off by default. |
| **Exclude special episodes from regular searches** | Keeps specials from matching regular episodes. |
| **Enable TVDB-to-MAL mapping for special episodes (season 0)** | Matches specials through their TVDB numbering. In beta. |
| **Disable file-based caching** | Keeps the cache in memory only. Restart afterwards to clear it. |
| **Enable fallback to the first search result** | When nothing matches well, use Jikan's first result rather than nothing. Can pick the wrong anime. |
| **Fields** | Which fields are filled in for series, seasons, episodes and movies. |
| **Enable additional debug logging** | More detail in Jellyfin's log, for bug reports. |
| **Force refreshes and identify to ignore current metadata** | For development only. Turn it off after use. |
