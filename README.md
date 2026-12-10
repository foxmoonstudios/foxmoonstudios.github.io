# foxmoonstudios.com

The Foxmoon Studios website: one static page, served by GitHub Pages at
[foxmoonstudios.com](https://foxmoonstudios.com). No build step. Edit the
files, commit, push, and Pages publishes the change in a minute or two.

Pages tells browsers to keep each file for 10 minutes, so a reload can show
new HTML with the old `styles.css`. Every page links the stylesheet as
`styles.css?v=<date>`: after changing `styles.css`, change that `v` on all of
them (`index.html`, `404.html` and the four `press/` pages) so browsers fetch
the new one.

| File | What |
|---|---|
| `index.html` | The page: the hero, the games, the links, the press kits, the contact email. |
| `styles.css` | All the styling. The colours and fonts are at the top. |
| `404.html` | The page GitHub Pages shows for a link that doesn't exist. |
| `CNAME` | The custom domain. Pages reads it; don't delete it. |
| `press/` | The press kit pages (below). |
| `assets/` | Images, the fox's animation and the fonts (below). |
| `.nojekyll` | Tells Pages to serve the files as they are. |

## Preview it

From this folder:

```
python -m http.server 8000
```

then open <http://localhost:8000>.

## Change the games

Each game is one `<li class="game">` in `index.html`, in the order they show
on the page. Copy one to add a game; delete one to drop it. `styles.css` still
has the styles for a smaller Prototypes tier under the released games
(`.prototypes`, `.game--small`) if one comes back.

The Steam games' art is linked straight from Steam (the `capsule_616x353`
image), so it costs the repo nothing. Steam gives each new upload a new
address, so **when a store page's art changes, the old link can stop
working**. Either paste in the new address (open the store page, right-click
the capsule, copy the image address) or, better, put the file in
`assets/games/` and point the `src` at it. Dead Position's card uses the cover
from its press kit (`press/img/dead-position/dead-position-cover-thumb.webp`).

## The press kits

`press/index.html` is the press hub at
[foxmoonstudios.com/press](https://foxmoonstudios.com/press/): the studio fact
sheet, the games, the studio logos and how to get keys. Each game has its own
kit at `press/<game>/index.html` (`dead-position`, `lanky-looters`, `salt`):
a fact sheet, the description and features, the trailer, the screenshots and
the logos and key art. The pages use the same `styles.css` (the "Press kit
pages" section), and printing one gives a plain fact sheet.

The images live in `press/img/<game>/`: every image is there at full size
(screenshots and art as JPG, anything with transparency as PNG) with a
`-thumb.webp` beside it for the grid. They were made from the files in the
public Google Drive folders the "Download the whole kit" buttons open (the
Foxmoon Studios Drive, `Press Kits/<game>`). The Drive kits add what's too big
for the repo: the full-size key art, GIFs and MP4 clips, and a PDF of each
fact sheet.

Dead Position's media are made by the game itself (`art/store/media.py` in
its repo), and the finished files live in the same Drive under
`Store Media/Dead Position`. Its kit holds copies of those under kit names:
the PNG screenshots (`Screenshots/DeadPosition_<NN>_<name>.png`), the itch.io
GIFs (`GIFs/DeadPosition_GIF_<NN>_<name>.gif`), the Steam description's clips
(`Clips (MP4)/DeadPosition_Clip_<NN>_<name>.mp4`) and the demo trailer
(`Dead Position - Demo Trailer (1080p60).mp4`). Its page here uses the JPG
screenshots from `screenshots/jpg/` (with a 640x360 WebP thumbnail each), the
cover from `itch/`, and the logo, hero and main capsule from `steam/`. The key
art and capsules are the codev's (11 November 2026), which the Steam page
shows, so a remake of the store media changes the screenshots, GIFs and clips
here but not the art.

When a game changes (a new update, new screenshots, a new trailer), change
its page by hand like the rest of the site, and drop the new files into its
Drive folder too. Partnier/Keymailer links each game's press kit to its page
here, so keep the addresses as they are.

The home page's Press kits section (`id="press"`, where the nav's Press link
scrolls) links the hub and each game's kit: add a button there for a new kit.

## Change the social links

The socials show twice in `index.html`: as the row of icons in Join the
community (`<ul class="socials">`) and as the small icons in the footer
(`<ul class="footer-socials">`). Add, remove or reorder a platform in both,
and in the `sameAs` list in the page's `<head>`, which tells search engines
these profiles are the studio's. Each icon is a `<symbol>` at the top of the
`<body>`, used by its `id` (`#i-bluesky`). Steam isn't a social:
it's the "Find our games on" button under the games.

## Assets

Everything in `assets/` comes from the Dead Position art package
(`art/logo/kit/` and `art/store/itch/`), resized and converted for the web:

| File | From |
|---|---|
| `fox-loop.webm` | `logo/kit/animated/foxmoon_loop.webm` (as is: VP9 with alpha) |
| `fox-still.webp` | The loop's first frame, 900 px, so the still and the video line up exactly |
| `fox-mark.webp` | `logo/kit/logo/foxmoon_256.png` at 128 px |
| `wordmark.webp` | `logo/kit/wordmark/foxmoon_studios.png` at 1400 px |
| `galaxy.webp`, `galaxy-1280.webp` | `store/itch/foxmoon_galaxy_background.jpg` |
| `og-image.jpg` | `logo/kit/lockup/foxmoon_wide_night.png`, cropped to 1200x630 for link previews |
| `favicon-64.png`, `icon-192.png`, `../favicon.ico` | `logo/kit/logo/foxmoon_512.png` |
| `apple-touch-icon.png` | `logo/kit/logo/foxmoon_avatar_1024.png` at 180 px |
| `fonts/` | Barlow and Barlow Condensed (SIL Open Font License, `fonts/OFL.txt`), the nearest web fonts to the wordmark's Bahnschrift |

The fox animates in Chrome, Edge and Firefox. Safari can't show a WebM
video's transparency, so Safari and every iOS browser get the still, and so
does anyone with reduced motion turned on. The pause button beside the fox
stops it for everyone else.

The platform icons are from [Simple Icons](https://simpleicons.org) (CC0).

## The domain

Pages is set to the custom domain `foxmoonstudios.com` with HTTPS enforced.
The domain is registered through Google Workspace at Squarespace, and its
DNS has these records for the site:

| Type | Host | Value |
|---|---|---|
| A | @ | 185.199.108.153 |
| A | @ | 185.199.109.153 |
| A | @ | 185.199.110.153 |
| A | @ | 185.199.111.153 |
| CNAME | www | foxmoonstudios.github.io. |
| TXT | _github-pages-challenge-foxmoonstudios | (GitHub's verification code) |

The TXT record proves to GitHub that the foxmoonstudios org owns the domain
(org Settings > Pages > Verified domains), so no other account can point a
Pages site at it. Keep it.

The MX, SPF (TXT on @) and DKIM (`google._domainkey`) records are for the
studio's email. Leave them alone.
