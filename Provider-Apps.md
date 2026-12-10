Most list sites need an "app" registered with them before the plugin can use your list. You create it once, and every Jellyfin user then signs in through it.

**Start with MyAnimeList:** it's the list that's updated as you watch. AniList and Kitsu can be used with **Manual Sync** to bring a list into Jellyfin. Annict, Shikimori and Simkl can be linked, but aren't used yet (see [[Sync Setup]]).

Every app needs the plugin's **callback URL**. Get it from **Generate Callback URL** on the plugin's **Sync** tab ([[Sync Setup]]). It looks like `https://jellyfin.example.com/AniSync/authCallback`, and the app's redirect URL must match it exactly.

Keep each app's client secret private. Anyone with it can act as your app.

## MyAnimeList

1. Go to [myanimelist.net/apiconfig](https://myanimelist.net/apiconfig) and click **Create ID**.
2. Fill in the form:
   - **App Type:** `web`.
   - **App Redirect URL:** the plugin's callback URL.
   - **Homepage URL:** your Jellyfin address is fine.
   - **Commercial / Non-Commercial:** `non-commercial`.
   - Fill in the name and description honestly: MyAnimeList staff review apps and can remove ones that break the [API terms](https://myanimelist.net/static/apiagreement.html).
3. Save, open the app, and copy its **Client ID** and **Client Secret** into the plugin.

## AniList

1. Go to [anilist.co/settings/developer](https://anilist.co/settings/developer) and click **Create New Client**.
2. Give it a name, and set the **Redirect URL** to the plugin's callback URL.
3. Save, and copy the **ID** and **Secret** into the plugin's **Client ID** and **Client Secret**.

## Kitsu

No app needed. Pick **Kitsu** in the plugin, then enter the user's Kitsu **Username** and **Password** when you authorize them.

## Annict

1. Go to [annict.com/settings/apps](https://annict.com/settings/apps) and create a **personal access token** with **read and write** access.
2. Pick **Annict** in the plugin, and enter the token as the user's **Personal Access Token**. Each user needs their own token.

## Shikimori

1. Go to [shikimori.one/oauth/applications](https://shikimori.one/oauth/applications) and create an application.
2. Set the **Redirect URI** to the plugin's callback URL, and tick the **`user_rates`** scope (so the plugin can update lists).
3. Save, and copy the **Client ID** and **Client Secret** into the plugin.
4. Enter the app's name, exactly as it's shown on Shikimori, as the plugin's **Shikimori App Name**.

## Simkl

1. Go to [simkl.com/settings/developer/new](https://simkl.com/settings/developer/new/) and create an app.
2. Set the **Redirect URI** to the plugin's callback URL.
3. Save, and copy the **Client ID** and **Client Secret** into the plugin.

Then link each user: see **Linking a user** in [[Sync Setup]].
