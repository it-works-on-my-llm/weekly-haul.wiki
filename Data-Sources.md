Pull List doesn't include any comic data. You download it yourself, and the app builds its database on your computer. Here's what you need and why.

## What you download

| Source | Needed? | What it gives | Size | License |
|---|---|---|---|---|
| [Grand Comics Database](https://www.comics.org) (GCD), SQLite dump | Required | Issues, series, cover dates, on-sale dates, prices, credits, formats, variants | about 7.4 GB unzipped | CC BY-SA 4.0 |
| [Marvel Database](https://marvel.fandom.com) "current pages" dump | Recommended if you read Marvel books | Release dates for many Marvel issues GCD hasn't dated | about 230 MB compressed | CC BY-SA |

### Getting the GCD dump

1. Make a free account on comics.org (the download page needs you to be signed in).
2. Go to comics.org/download, accept the data license, and choose **Download SQLite Dump**.
3. Point Pull List at the zip file, or the unzipped `.db` file.

GCD publishes a fresh dump every couple of weeks. A newer dump has more corrections, so your numbers may differ slightly from ours (see [[Reproducing the Results]]).

### Getting the Marvel Database dump

1. Open marvel.fandom.com/wiki/Special:Statistics.
2. In the database download section, click the date next to **Current pages** (not "Current pages and history").
3. Point Pull List at the `.7z` file.

Please use the official dump. Fandom's terms don't allow scraping the site, and the dump is the approved way to use the wiki's text in bulk. Pull List reads only release dates and cover months from it.

## Optional: covers

Covers come from your own free API keys and are cached on your computer. They're never included in the app or in anything you export.

| Service | What it's used for |
|---|---|
| [Comic Vine](https://comicvine.gamespot.com/api/) | Covers, especially older books. Non-commercial use only; the app links back to Comic Vine |
| [Metron](https://metron.cloud) | Covers and story arcs, strongest for recent books |

Neither has usable release dates for older books (we checked; see [[How Release Dates Were Rebuilt]]), so they're used only for covers.

## Credits

Data from the Grand Comics Database™ (CC BY-SA 4.0), the Marvel Database community (CC BY-SA), Metron (CC BY-SA 4.0) and Comic Vine.
