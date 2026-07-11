# SmartStyle — Family Wardrobe

A single-file, offline-first web app for organizing a household's wardrobe and
generating outfit ideas. Add your clothes, tag them by occasion and gender, and
let SmartStyle shuffle together coordinated looks — for one person or for a
couple. Everything runs in the browser; no account, no server, no data leaves
your device.

## Features

- **Multi-member household** — set up one wardrobe shared across family members,
  each with a name, nickname, and role avatar. Switch "who's dressing up today"
  at any time.
- **The Digital Closet** — add wardrobe items with a category (shirt, bottom,
  footwear, jacket, dress, saree, heels, …), occasion, and color. Upload a photo
  of the piece, or let the app draw a clean generated placeholder for it. Filter
  the closet by occasion and gender.
- **Style Generator (Shuffle)** — pick an occasion and get a full outfit
  (top · bottom · footwear) assembled from your tagged pieces.
- **Couple modes** — coordinate two people at once:
  - 💞 **Twinning** — matched, complementary looks.
  - ⚡ **Contrast** — deliberately contrasting pairings.
- **The Lookbook** — save outfits you like and revisit them later, with separate
  solo and couple collections.
- **One-click demo wardrobe** — seed a sample Men + Women wardrobe (drawn as
  abstract swatches) to explore the app immediately, with no photos required.

## Getting started

No build step and no dependencies to install. Just open the file:

```
# Option 1: double-click
smartstyle.html

# Option 2: serve locally (any static server works)
python -m http.server 8000
# then visit http://localhost:8000/smartstyle.html
```

An internet connection is only used to load Google Fonts for styling — the app
itself works fully offline.

## Privacy

SmartStyle is intentionally local-only:

- All data — members, wardrobe items, uploaded photos, and saved looks — is kept
  in your browser's `localStorage`.
- **Uploaded photos never leave your browser.** There is no backend, no upload
  server, and no third-party image or AI service.
- Clearing your browser data (or using the in-app reset) removes everything.

## Tech stack

- A single self-contained `smartstyle.html` — HTML, inline CSS, and vanilla
  JavaScript. No frameworks, no build tooling, no package manager.
- Persistence via `localStorage` (with migration from older data keys).
- Outfit suggestions are generated locally from your tagged wardrobe — there are
  no external API calls or keys.
- Fonts: Playfair Display, Inter, and JetBrains Mono via Google Fonts.

## Project structure

```
smartstyle.html   # the entire application
.gitignore
README.md
```

## License

No license has been specified yet. Add one if you intend others to reuse this
code.
