# Prarthana Content Research

A tile-based UI platform for browsing a curated library of Vedic and Indian scriptural
video content. Static, dependency-free, and hostable on GitHub Pages as-is.

**To publish:** Settings → Pages → Source: *Deploy from a branch* → `main` / `/ (root)`.
It then serves at `https://viperhackss.github.io/Prarthana-content-research/`.

---

## What it does

Two browsing sections, each a three-level drill-down:

| Section | Level 1 | Level 2 | Level 3 |
|---|---|---|---|
| **Videos & Lessons** | Category tiles (10 traditions, each with its own yantra glyph) | Video tiles with YouTube thumbnails | Full-screen embedded player overlay |
| **Lecture Series** | Category tiles | Playlist / channel / archive tiles | Course view — player on the left, syllabus on the right |

Plus three reference views: **Open Library** (public-domain text sources with licence
status), **The Record** (the documented history-of-science material, stated carefully),
and **Embedding** (YouTube ToS and the badge legend).

## Type & design

**League Spartan** carries every heading — a geometric sans set at 800–900 with tight
negative tracking, so the hierarchy reads as weight rather than size. **Cabin** carries
body and UI at 500–700; it is a humanist sans with an open aperture that holds up at
12–13px, which most of this interface is. **Calibri** sits next in both fallback stacks,
so a machine without the webfonts still lands on a humanist sans rather than Arial.
Devanagari runs in Noto Sans Devanagari. Sizes come from a single token scale
(`--fs-micro` → `--fs-4xl`), with the display sizes on `clamp()` so they track viewport
width instead of snapping at breakpoints.

Each of the ten categories is represented by a geometric line-art glyph drawn as inline
SVG — a 24-spoke dharma wheel for the Gita, concentric sheaths converging on a bindu for
the Upanishads, a tri-dosha Venn for Ayurveda, a vāstu-puruṣa grid for temple
architecture, a ṣaṭkoṇa for the darśanas, and so on. The home view opens with a
composite śrī-yantra figure and an auto-scrolling rail of the highest-confidence sources
(hover to pause). Dark "astral" theme by default, parchment light theme via the toggle;
both are token-driven and the whole thing respects `prefers-reduced-motion`.

## Thumbnails and embeds — no API key needed

Two keyless YouTube endpoints do most of the work:

- **Video thumbnails** come straight from `i.ytimg.com/vi/<id>/maxresdefault.jpg`.
  `maxresdefault` is a true 16:9 frame but is missing on many older uploads, so a
  failed load steps down to `hqdefault`, and only then falls back to the category
  glyph. That same chain covers deleted videos and blocked image hosts.
- **Series and playlist tiles use `coverVideoId`** — a real video from that same
  source, named in `data.js`. A playlist has no thumbnail URL you can derive the way
  a video does, so without this every series tile would be a bare glyph. Because it
  resolves to a plain `i.ytimg.com` image, it needs no API key, no CORS preflight
  and no network round-trip beyond the image itself. This is what makes tile art
  reliable rather than best-effort.
- **oEmbed** (`youtube.com/oembed?format=json&url=…`) fills in the remainder — real
  artwork, canonical title and channel name for playlists that have no cover set.
  No key, no quota, cached in `sessionStorage`. It is now an enhancement rather
  than a dependency: a tile that already has a cover still never calls it.

Of 127 entries, 91 tiles carry a real still without any network call beyond the
image. The rest are channels, search-resolved entries and external archives — things
that genuinely have no thumbnail to show, where the category glyph is the honest
answer.

oEmbed doubles as a **keyless validity check**: the course view calls it on load and
reports whether the playlist id actually resolves, so a private, deleted or renamed
playlist is visible without touching the Data API. Every part of this degrades
silently — if the fetch fails, tiles keep the glyph and nothing breaks.

## Course view

For any entry with a **confirmed** playlist id, the course view embeds
`youtube.com/embed/videoseries?list=…`, which carries the full queue on its own.

oEmbed cannot enumerate a playlist's items — only the Data API can. So for a
numbered, per-lesson syllabus, paste a **YouTube Data API v3 key** into the
syllabus panel and the app will:

1. page through `playlistItems.list` to build a real numbered syllabus with thumbnails,
2. call `videos.list?part=status` and flag any lesson where `status.embeddable === false`,
   routing those to YouTube instead of a dead iframe,
3. let you click any lesson to swap the player to that video, in playlist context.

The key is held in `localStorage` under `pcr.ytkey` and is only ever sent to
`googleapis.com`. Without a key everything still works — you just get the player's own
queue instead of a numbered syllabus.

## Confidence handling

The research brief marks each source **H** (URL/handle verified) or **M** (channel
verified, playlist id *not* confirmed). This app does not paper over that distinction:

- **H** → badge reads `Verified`, and playlist ids are embedded.
- **M** → badge reads `Confirm id`. The app **refuses to embed a playlist it cannot
  vouch for** and instead shows the verified channel URL plus the exact search term from
  the brief, with a one-click YouTube search. Once you confirm the id via
  `playlists.list`, add it as `playlistId` in `data.js` and the embed and syllabus appear
  automatically.

Two further badges carry the brief's rigour flags: `Rigorous` (NPTEL / IIT-grade) and
`Vet each` (mixed-quality space — check every video before including it).

## Finding things

- **Search** across every tradition and both sections at once — matches title, speaker,
  what it covers, and the tradition itself. Press `/` from anywhere to focus it.
  Ranking favours whole-word hits over substrings, lifts the tradition whose name you
  typed, and breaks ties toward verified sources — so "gita" leads with the Bhagavad
  Gita series rather than the Ashtavakra Gita.
- **Continue** — the last few things you opened, on the home view.
- **Audience** — All / Secular / Devotional, implementing the brief's
  "Secular ↔ Devotional toggle" so the same scripture surfaces different sources.
- **Language** — All / English / Hindi / Sanskrit.

## Mobile

Built for a phone first, not shrunk to fit one. Section tabs and filter chips become
horizontal scroll rails rather than stacking into rows that push content off-screen; the
result count moves to the front of the filter rail so it stays visible without scrolling.
Every control clears a 44px touch target. The player goes full-bleed under 640px, the
course view stacks its syllabus below the player under 1024px, and safe-area insets keep
the header and footer clear of notches and home indicators. Hover-only affordances are
replaced with always-visible ones on coarse pointers. Verified with no sideways scroll
across 320–1440px on every route, in both themes.

## Files

```
├── index.html              app shell + SVG symbol sprite (all glyphs and icons)
├── assets/css/app.css      theme tokens, tiles, course view, responsive rules
├── assets/js/data.js       the entire catalogue — edit this to add sources
├── assets/js/app.js        hash router, tiles, player, oEmbed enrichment, syllabus
├── build-standalone.js     inlines everything into one portable HTML file
├── RESEARCH-SOURCE.md      the original research brief, verbatim
└── README.md
```

`data.js` is the only file you need to touch to add content. Each item:

```js
{
  id: 'unique-slug',
  kind: 'video' | 'playlist' | 'channel' | 'external' | 'search',
  title, speaker,
  lang: ['English'],           // 'English' | 'Hindi' | 'Sanskrit'
  audience: 'secular' | 'devotional' | 'both',
  conf: 'H' | 'M',
  scope, covers, fit,          // shown on tiles and in the course-view fact table
  videoId:    'abc123',        // kind: 'video'
  playlistId: 'PL…',           // kind: 'playlist' — enables the embed + syllabus
  url, search,                 // link-out and the exact search term for M-confidence items
  rigour: 'rigorous' | 'vet-each',   // optional
  licence: '…'                 // optional, shown in the fact table
}
```

Items with `kind: 'video'` land in **Videos & Lessons**; everything else lands in
**Lecture Series**.

## Single-file build

`node build-standalone.js` inlines the CSS, catalogue and app into one
`dist-standalone.html` you can open from disk or drop anywhere — no server, no
assets folder. It sets `window.PCR_STANDALONE`, which hides the API-key form,
since sandboxed hosts block `googleapis.com`. The file is gitignored; regenerate
it whenever the sources change.

## Theme

The palette follows the viewer's OS until they pick one with the toggle, at which
point the choice is stored and wins in both directions. Dark is the design's
default when there is no signal either way.

## Running locally

No build step, no dependencies.

```sh
python3 -m http.server 8899
# open http://localhost:8899/
```

Serve it rather than opening `index.html` from disk — `file://` blocks the oEmbed
fetch, so playlist tiles would keep their glyph placeholders.

## Content and licensing

Every URL in `data.js` is transcribed verbatim from `RESEARCH-SOURCE.md` — nothing is
invented. Videos are embedded through YouTube's own player and are never downloaded or
re-hosted, per YouTube's Terms of Service. The Open Library view records the licence
status of each downloadable text source; only *Sacred Books of the East*, Griffith,
LibriVox and Wikisource are safe to ship inside an app, with attribution.

Before any bulk rollout, validate every id via the YouTube Data API v3
(`videos.list` / `playlists.list` with `part=status`) and check `status.embeddable`.
