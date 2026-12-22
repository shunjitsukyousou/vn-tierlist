# VN tier list

Make tier lists, 3x3s and "favorite VN" memes from VNDB, AniList and MyAnimeList, then share them as an image or as Markdown with links.

It is a single HTML file with no build step and no server. Download `index.html` and open it in a browser, or host it anywhere that serves static files.

## Modes

- **Tier list:** TierMaker-style rows with custom tiers, colors and counters.
- **3×3:** 2×2 up to 5×5, with or without grid lines, square or portrait.
- **Meme:** labelled boxes such as "First VN" or "Favorite OST". Labels can be edited, and one title can fill several boxes.

## Features

- Import lists from a VNDB or AniList username, or from a MyAnimeList export file
- Search visual novels, anime, manga and characters, or add every character from a title
- Place entries into tiers by score, with a minimum you set for each tier
- Export a PNG with the same layout on phones and desktops
- Export and import Markdown, with a link for every entry
- Blur sensitive covers, crop images, undo and redo

## Controls

| Input | Action |
| --- | --- |
| `S`, `A`, `B`… | Send the selected or hovered card to that tier |
| `1`–`9` | Send it to a tier, square or box by position |
| `Backspace` | Take the card off |
| `Delete` | Take the card off, or remove it if it isn't placed |
| Arrows, `Shift` + arrows | Move the selection, move the card |
| `Ctrl` / `Shift` + click | Select several cards |
| `/` | Filter the unplaced cards |
| `Ctrl` + `Z` | Undo |
| Touch | Tap to select, hold to drag |

## Where data goes

Lists and settings are saved in your browser only. The page contacts VNDB and AniList for data and covers.

VNDB doesn't let web pages copy its cover images, so screenshots use copies fetched through a public image proxy (`i0.wp.com`). Copies of placed covers load in the background while the page is idle, unless your browser's data saver is on. You can change the proxy in Settings.

## Credits

Data and images come from [VNDB](https://vndb.org) and [AniList](https://anilist.co). This project isn't affiliated with them, MyAnimeList or TierMaker.

## License

[0BSD](LICENSE): use, change and share the code however you like, with no attribution needed. Cover art and data belong to their owners.
