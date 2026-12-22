# VN tier list

Make tier lists, 3x3s and "favorite VN" memes from VNDB, AniList and MyAnimeList, then share them on social media, as an image, as Markdown with links, or as a link that opens the list.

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
- Start a post on X, Bluesky, Threads, Mastodon, Reddit or Discord with the list as text and the screenshot ready to paste
- Copy a link that opens the whole list, without touching the lists of whoever opens it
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

## Sharing

The icons under **Share** open a post for you to check. Nothing is posted until you send it on the site.

These sites let a web page fill in the text of a post, but not attach a picture. So on a computer, clicking an icon also copies the screenshot, and you paste it into the post. On a phone, the icons use the share menu, which hands the app you pick the screenshot and the text together.

| Site | Text of the post | Limit |
| --- | --- | --- |
| X | Plain text and a link to the list | 280 |
| Bluesky | Plain text and a link to the list | 300 |
| Threads | Plain text and a link to the list | 500 |
| Mastodon | Plain text and a link to the list | 500 |
| Reddit | Markdown | 40,000 |
| Discord | Markdown, copied with a second button because Discord has no page that fills in a message | 2,000 |

X, Bluesky, Threads and Mastodon show Markdown as symbols, so they get the same list as plain text. A list over the limit is cut short, and the post ends with a link to the whole list. Pictures over 5 MB are scaled down for posts. **Download PNG** always gives the full size.

### List links

The whole list is packed into the part of the address after `#`, which browsers don't send to the server. It holds the title, tiers, order, crops and layout. Scores and unplaced entries are included only if they are turned on under **Markdown**. Uploaded pictures are left out, and so are covers and titles from VNDB, AniList and MAL, which are looked up again when the link is opened. Very long lists (around 1,000 entries) don't fit in a link.

Opening a link shows the list without saving it. Your own lists stay as they are unless you choose to replace one.

Links from a downloaded copy point to the [public page](https://shunjitsukyousou.github.io/vn-tierlist/). To change that, edit `HOME` in `index.html`.

## Where data goes

Lists and settings are saved in your browser only, and leave it only when you share them. The page contacts VNDB and AniList for data and covers.

VNDB doesn't let web pages copy its cover images, so screenshots use copies fetched through a public image proxy (`i0.wp.com`). Copies of placed covers load in the background while the page is idle, unless your browser's data saver is on. You can change the proxy in Settings.

## Credits

Data and images come from [VNDB](https://vndb.org) and [AniList](https://anilist.co). Site icons come from [Simple Icons](https://simpleicons.org) (CC0), and the logos belong to their owners. This project isn't affiliated with any of them, MyAnimeList or TierMaker.

## License

[0BSD](LICENSE): use, change and share the code however you like, with no attribution needed. Cover art and data belong to their owners.
