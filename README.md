# june ☆ — a private archive

A five-section personal site that reads like a cult digital diary: hand-coded,
content-driven, and easy to update without touching code.

> *mostly offline. occasionally honest. always curating.*

---

## What's in the box

```
june/
├── index.html         — home (cover, latest entry, currently, recent images)
├── journal.html       — index + single post (seven templates)
├── gallery.html       — image archive (three view modes + lightbox)
├── via.html           — inspiration board (filterable masonry)
├── shrine.html        — the experimental room (draggables, quiz, guestbook)
│
├── content.json       — ★ all your content lives here ★
├── css/
│   ├── tokens.css     — palette, type, spacing
│   ├── base.css       — reset + utilities
│   ├── components.css — nav, cards, posts, gallery, via
│   └── home.css       — home-page specific bits
├── js/
│   └── site.js        — renders content.json, powers all interactions
└── assets/
    ├── img/           — your photographs (currently 35 placeholder JPGs)
    └── fonts/         — (empty; Google Fonts loaded via CDN)
```

---

## How to update content

**Everything lives in `content.json`.** You never need to open an HTML file.

### Add a journal entry

Open `content.json`, add a new object to the `journal` array at the **top**:

```json
{
  "id": "a-new-post",
  "title": "a new post",
  "date": "2026-07-15",
  "category": "diary",
  "mood": "soft focus",
  "weather": "clear",
  "soundtrack": "mazzy star — fade into you",
  "tags": ["diary", "lisbon"],
  "layout": "text-annotation",
  "cover": "assets/img/yourphoto.jpg",
  "body": [
    "first paragraph...",
    "second paragraph..."
  ]
}
```

`layout` can be one of:

| layout           | best for                                                  |
|------------------|-----------------------------------------------------------|
| `text-annotation`| standard diary entry with image at the bottom             |
| `photo-dump`     | 2–8 photos with captions; uses `images` array, not `body` |
| `scanned`        | a single scanned notebook page                            |
| `list-collage`   | a numbered list (5–10 items)                              |
| `playlist`       | a list of tracks; uses `playlist` array                   |
| `editorial`      | long-form with a hero image at the top                    |
| `private`        | a private-style entry with a diagonal rose stripe         |

For a **photo dump**, use:

```json
{
  "id": "from-the-coast",
  "title": "from the coast",
  "date": "2026-07-20",
  "category": "photo dump",
  "layout": "photo-dump",
  "images": [
    { "src": "assets/img/a.jpg", "caption": "tuesday, too early" },
    { "src": "assets/img/b.jpg", "caption": "her hat" }
  ]
}
```

For a **playlist**:

```json
{
  "id": "july-listen",
  "title": "currently listening, july",
  "date": "2026-07-01",
  "category": "playlist",
  "layout": "playlist",
  "playlist": [
    { "track": "doubtless", "artist": "fka twigs" }
  ]
}
```

### Add to the gallery

Append to `gallery` in `content.json`:

```json
{ "src": "assets/img/your.jpg", "date": "2026-07-15",
  "location": "lisbon", "camera": "mamiya 7", "caption": "the dress" }
```

The grid auto-assigns sizes to keep it art-directed. To force a specific
layout shape, set `"size": "s1" | "s2" | "s3" | "wide" | "tall"` on the item.

### Add to via (inspiration)

```json
{ "src": "assets/img/ref.jpg", "tag": "fashion",
  "via": "isabel marant, ss23", "saved": "2026-07-08" }
```

Tags are auto-collected into the filter bar. The "shuffle" button re-rolls
order on click.

### Update "currently" (the always-on module)

```json
"currently": {
  "listening": "...",
  "wearing":   "...",
  "reading":   "...",
  "watching":  "...",
  "thinking":  "...",
  "mood":      "..."
}
```

### Update site meta

```json
"site": {
  "name": "june",
  "tagline": "a private archive — 2019 → present",
  "intro": "mostly offline. occasionally honest. always curating.",
  "mood": "soft focus",
  "location": "lisbon",
  "onlineStatus": "writing in a notebook",
  "lastUpdated": "2026-07-15",
  "visitorCount": 48927
}
```

---

## Posting workflow (suggested)

1. Drop a new JPG into `assets/img/`
2. Open `content.json` and add the entry to the **top** of `journal`
3. Save. Refresh. Done.

The whole site is plain HTML + CSS + a single JS file. No build step, no
dependencies, no lockfile. Drag the folder onto Netlify, Vercel, Cloudflare
Pages, GitHub Pages, or any static host. It will run.

---

## Renaming / rebranding

| what              | where                                  |
|-------------------|----------------------------------------|
| name (june, etc.) | `content.json → site.name` + `index.html` `<title>` |
| accent color      | `css/tokens.css` (`--rose` and `--rose-deep`) |
| fonts             | `css/tokens.css` + the Google Fonts link in each HTML `<head>` |
| nav links         | search `nav-links` in each HTML file   |
| footer            | each HTML file, `.foot` block          |
| shrine stickers   | `content.json → shrine.stickers`       |
| shrine badges     | `content.json → shrine.badges`         |
| webring           | `content.json → shrine.webring`        |
| shrine playlist   | `content.json → shrine.playlist`       |

---

## Content management (longer term)

Right now `content.json` is the CMS. If you outgrow it:

- **Hosted**: swap `content.json` for a Notion database, a Sanity studio, or
  a Ghost blog — just have `site.js` fetch from the new endpoint and adapt
  the render functions (`renderHome`, `renderJournalIndex`, etc.).
- **Local**: convert `content.json` to markdown files and run `site.js`
  against a tiny build step (e.g. `node build.js` that reads `./journal/*.md`
  and writes `content.json`).

The render functions in `js/site.js` are intentionally simple — most of them
are <20 lines — so swapping the data source is a small change.

---

## Accessibility checklist

The site is built to a reasonable baseline:

- Semantic HTML (`<nav>`, `<main>`, `<article>`, `<section>`, `<footer>`,
  `<h1>`–`<h3>`)
- Single `<h1>` per page (visible + screen-reader only where needed)
- Skip link
- Visible focus rings (dashed rose outline)
- `prefers-reduced-motion` honored globally
- `prefers-color-scheme: dark` automatically swaps the palette
- All images have alt text
- Ambient sound is **opt-in** (button at bottom right, muted by default,
  starts at zero gain and ramps up only on click)
- Lightbox supports `Esc` to close, `←` / `→` to navigate
- No autoplay video, no autoplay audio
- Contrast: body text on paper is `#1a1a1a` on `#f3ede4` = 13.4:1
- All interactive elements are keyboard-reachable

If you add new features, please keep these intact.

---

## Design system at a glance

| token              | value                     | used for              |
|--------------------|---------------------------|-----------------------|
| `--paper`          | `#f3ede4`                 | base background       |
| `--ink`            | `#1a1a1a`                 | text                  |
| `--rose`           | `#d98a9b`                 | primary accent        |
| `--rose-deep`      | `#b85f73`                 | emphasis + links      |
| `--cream`          | `#ece3d3`                 | alternate bg          |
| `--blue`           | `#93a8b3`                 | secondary accent      |
| `--font-display`   | Cormorant Garamond        | headlines             |
| `--font-editorial` | EB Garamond               | body                  |
| `--font-sans`      | Inter                     | nav, UI               |
| `--font-mono`      | JetBrains Mono            | metadata, timestamps  |
| `--font-hand`      | Caveat                    | annotations, notes    |

---

## What's intentionally not here

- No analytics, no tracking, no cookies
- No comments (the guestbook is the only feedback channel)
- No search (intentional — the archive is meant to be browsed, not queried)
- No infinite scroll (the home page is finite; via shows all in one column flow)
- No mobile app (the mobile web is the app)
- No CMS UI (the file is the CMS; you're reading the source)
- No 2x retina images served separately (the Unsplash URLs are 1200w; consider
  adding `srcset` for production, or using a build step that converts to AVIF)

---

## Credits

- Type: Cormorant Garamond, EB Garamond, Inter, JetBrains Mono, Caveat (Google Fonts)
- Imagery: placeholder photos from Unsplash (free to use). Replace with your
  own and update the `src` fields in `content.json`.
- Made with hand-coded HTML, CSS, and vanilla JS. No frameworks. No build.
