## Requirements

- Jellyfin 12.0 or newer.
- For sync: a MyAnimeList account. (AniList and Kitsu accounts can be used with **Manual Sync** to bring a list into Jellyfin.)

## Install

1. In Jellyfin, open **Dashboard → Plugins → Repositories** and add this repository URL:
   ```
   https://github.com/StuxieDev/MyAnimeListPlugin/releases/latest/download/manifest.json
   ```
2. Open the **Catalogue**, install **MyAnimeList**, and restart Jellyfin.
3. Set up [[metadata|Metadata Setup]] first, then [[sync|Sync Setup]] if you want it. Sync relies on the metadata.

## Moving from ryandash's MyAnimeList and MyAnimeList-Sync, or vosmiic's Ani-Sync

1. Uninstall the old plugins and restart Jellyfin. Don't run them alongside this one: they register the same metadata provider and the same `/AniSync` web addresses, and they clash.
2. Install this plugin and restart again.
3. Your **metadata** settings carry over, because this plugin reads the same settings file.
4. Your **sync** settings don't. Enter your provider app details and link your accounts again under the **Sync** tab (see [[Sync Setup]]). The provider apps you already created still work, and so does their callback URL.

This plugin has its own plugin ID, so the old plugins' repositories never "update" over it.

## Updating

Jellyfin offers new versions under **Dashboard → Plugins → Updates**. Each version is in the [changelog](https://github.com/StuxieDev/MyAnimeListPlugin/blob/main/CHANGELOG.md).

**If you installed `26.10.23.1`:** the first two releases were renumbered (`26.10.23` → `0.1.0`, `26.10.23-1` → `0.1.1`). Jellyfin treats `26.10.23.1` as newer than any `0.x` release, so it won't offer updates. Uninstall the plugin, restart, and install it again from the catalogue.
