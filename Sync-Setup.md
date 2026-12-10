Sync updates your **MyAnimeList** list as you watch in Jellyfin.

**What each list site can do:**

| | MyAnimeList | AniList, Kitsu | Annict, Shikimori, Simkl |
|---|---|---|---|
| Updated when you watch | Yes | Not yet | Not yet |
| Manual Sync into Jellyfin | Yes | Yes | No |
| Manual Sync from Jellyfin | Yes | No | No |

You can already link accounts on all six sites, but only MyAnimeList is updated as you watch. The others are on the [roadmap](https://github.com/StuxieDev/MyAnimeListPlugin/blob/main/ROADMAP.md).
 Set up [[Metadata Setup|metadata]] first: sync finds each anime through the MyAnimeList ID the metadata puts on its season or movie.

## Quick start

1. Open **Dashboard → Plugins → MyAnimeList → Sync**.
2. Check the **API endpoint** (below), then click **Generate Callback URL**.
3. Create an app on MyAnimeList with that callback URL ([[Provider Apps]]).
4. Pick **MyAnimeList** as the **Provider**, enter the app's **Client ID** and **Client Secret**, and **Save**.
5. Click **Manual connect a user**, pick the **User**, click **Authorize User**, and open the link that appears while signed in to the list site as that user. Then click **Test Authentication**: it shows the list site's username.
6. Choose the user's settings (**Only change anime in Plan To Watch?**, **Automatically set completed shows as rewatching?**, **Libraries to check**) and **Save**.

Repeat step 5 for each user. Steps 1–4 are done once.

## Server settings

These apply to the whole server.

### API endpoint

The address the list sites send you back to after you sign in. It only goes into the callback URL.

- **If everyone uses Jellyfin on your home network (or over a VPN),** you can usually leave it empty: the plugin works out the local address, and shows it under the field.
- **If anyone signs in from outside,** enter the address they use to reach Jellyfin, with `http://` or `https://` and the port if there is one, such as `https://jellyfin.example.com` or `http://192.168.1.10:8096`.

To check it, open `<API endpoint>/AniSync/apiUrlTest` in a browser. It should say **This is the correct URL.**

### Generate Callback URL

Shows the callback URL to give the list site, built from the API endpoint: `<API endpoint>/AniSync/authCallback`. It must match the app's redirect URL exactly.

### Callback Redirect URL

Optional. Where the browser goes after a successful sign-in, such as back to Jellyfin. `{{LocalIpAddress}}` and `{{LocalPort}}` are replaced with the server's local address and port. Left empty, the page just says the sign-in worked.

### Custom ARM server base URL

Optional. An [ARM server](https://github.com/BeeeQueue/arm-server) translates an anime's ID between list sites. The plugin uses the public one unless you enter your own, such as `http://localhost:3000`.

### Anime List Save Location

Optional. The plugin keeps a small (under 10 MB) copy of the [anime-lists](https://github.com/Anime-Lists/anime-lists) data, used to match anime across sites. It's kept in Jellyfin's cache folder unless you enter another folder here. **Test Save Location** checks that the plugin can write there.

### Enable User Authentication Pages?

Lets each user link their own accounts from a **MyAnimeList Sync** page in their menu, so the admin doesn't have to share sign-in links. Only list sites with a client ID saved here are offered (and Kitsu, which needs none).

It needs the **Plugin Pages** plugin, which in turn needs **File Transformation** (both from [IAmParadox27's repository](https://github.com/IAmParadox27/jellyfin-plugin-pages)). Install them, tick this, save and restart Jellyfin. Turning it off also needs a restart.

### Ticking watched updates providers?

Also sends an update when you **mark** an episode or movie as played, not only when you finish playing it. If you mark several episodes of a season at once, only the highest-numbered one is sent. This is less tested than the playback updates: if Jellyfin misbehaves after you mark something as played, turn it off.

### Allow updating NSFW anime?

Off by default: adult anime aren't updated on your list.

### Provider, Client ID and Client Secret

Pick the list site, then enter the details of the app you created on it ([[Provider Apps]]). Each list site keeps its own details. For watching to update your list, set up **MyAnimeList**.

| Provider | What to enter |
|---|---|
| MyAnimeList, AniList, Shikimori, Simkl | The app's **Client ID** and **Client Secret**. |
| Kitsu | No app: the fields become **Username** and **Password**, entered per user when you authorize them. |
| Annict | A **Personal Access Token**, entered per user. |

**Shikimori App Name** (Shikimori only): your Shikimori app's name, exactly as it's shown on Shikimori. Shikimori requires it with every request and may block an app that doesn't send it.

**Update all episodes to current point** (Simkl only): Simkl tracks each episode separately. Ticked, finishing episode 10 also marks episodes 1–9 as watched. Unticked, only episode 10 is marked.

**These details, and every user's sign-in, are stored in plain text in the plugin's settings file** (`plugins/configurations/Jellyfin.Plugin.MyAnimeList.xml`). Make sure only Jellyfin can read it.

## Linking a user

Click **Manual connect a user**, then:

- **User:** the Jellyfin user to link.
- **Authorize User:** makes a sign-in link. Open it in a browser signed in to the list site *as that user*, and allow the app. Link one user at a time, and wait for each to finish.
- **Authentication Link Expiry:** how many minutes the link works for. An expired link still opens, but the sign-in isn't saved.
- **Test Authentication:** shows the user's name on the list site if linking worked. If it doesn't, authorize again.
- **Deauthenticate:** unlinks the user from that list site.

## User settings

These are set for each user. Pick the user first.

### Only change anime in Plan To Watch?

On by default. With it on, the plugin only updates anime that are already on the user's list as **Plan to Watch** or **Watching** (and completed anime being re-watched, below). It never adds an anime that isn't on the list.

With it off, the plugin also adds anime that aren't on the list yet, and updates anime on other lists (On Hold, Dropped).

Leave it on unless every library it watches holds only anime, and the metadata is right.

### Automatically set completed shows as rewatching?

On by default. When you watch an anime that's already **Completed** on your list:

- **On:** watching **episode 1** starts a re-watch. The re-watching flag goes on, the following episodes move the progress on, and the last episode turns the flag off and adds one to the re-watch count. A one-episode anime or a movie adds one to the count straight away. Watching a later episode on its own (the finale, say) isn't a re-watch and changes nothing.
- **Off:** completed anime are left alone.

Re-watches work this way from v0.3.1. Before it, they didn't set the flag and raised the count too early ([#12](https://github.com/StuxieDev/MyAnimeListPlugin/issues/12)).

### Libraries to check

The libraries whose anime are synced. **If none is ticked, every library is checked,** which can put non-anime shows on your list. A library holding only anime is the safest choice.

## Manual Sync

The **Manual Sync** tab brings a whole list across in one go, either way:

- **Update Jellyfin with provider progress:** marks episodes and movies as played in Jellyfin, from a user's list on MyAnimeList, AniList or Kitsu.
- **Update provider with Jellyfin progress:** sends what's played in Jellyfin to MyAnimeList.

Choose which entries to bring across: **Completed**, **Watching**, or both.

## Troubleshooting

- **Nothing changes on my list:** watching only updates MyAnimeList (see the table at the top). Check that the user is linked (**Test Authentication**), the library is ticked, and the season has a MyAnimeList ID (the show's **Edit metadata → External IDs**). With **Only change anime in Plan To Watch?** on, the anime must already be on the list. Jellyfin's log shows a line for every step.
- **The wrong anime is updated:** fix the season's MyAnimeList ID ([[Metadata Setup]]).
- **The list site shows an error when you open the sign-in link** (often a redirect URI mismatch): the app's redirect URL must be exactly the URL from **Generate Callback URL**. Check it reaches Jellyfin with `/AniSync/apiUrlTest`.
- **"User not found or link already used/expired":** make a new link with **Authorize User**, and open it within the **Authentication Link Expiry**.
- Still stuck? [Open an issue](https://github.com/StuxieDev/MyAnimeListPlugin/issues/new/choose) with the log lines.
