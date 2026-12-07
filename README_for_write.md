# Hiraeth — Eternal Longing

An illustrated web story about a girl who keeps the last light burning on a drowned coast.
Built as Design Components (`.dc.html`): an inline-styled template plus a small logic class,
rendered by the bundled `support.js` runtime. Chapter text lives in plain Markdown files.

## Structure

```
.
├── index.html                 # Redirects to Hiraeth.dc.html (handy for GitHub Pages)
├── Hiraeth.dc.html            # Main page: cover, contents, cast, quotes, map, credits
├── Hiraeth Chapter.dc.html    # Chapter reader: Hiraeth Chapter.dc.html?ch=1, ?ch=2 …
├── FramedMedia.dc.html        # Shared framed-image component (<dc-import name="FramedMedia">)
├── chapters/
│   ├── INDEX.md               # ← THE chapter list. Edit this when you add a chapter
│   ├── 01-absence.md          # One Markdown file per chapter's text
│   ├── 02-assembly.md
│   ├── 03-memory.md
│   ├── TEMPLATE.md            # Copy this to start a new chapter
│   └── chapters.js            # Generated from the above (don't edit)
├── content/
│   ├── PLATES.md              # ← The home page plates (Volume 1). Edit this to change them
│   └── plates.js              # Generated from PLATES.md (don't edit)
├── components.js              # Generated: FramedMedia bundled so pages open from disk
├── tools/build.py             # Regenerates the generated files
├── support.js                 # Page runtime (generated, do not hand-edit)
├── image-slot.js              # Image slot web component
├── vendor/                    # React 18.3.1, bundled so the site works offline
├── assets/                    # Images and video
├── archive/                   # Earlier explorations, kept for reference
└── .github/workflows/         # Optional: rebuilds chapters automatically on push
```

## Viewing it

Double-click `Hiraeth.dc.html` (or `index.html`). Everything the pages need is in the folder,
so it works straight from disk. Fonts come from Google Fonts and need internet; without it
the text falls back to system fonts.

## Adding a chapter

1. Copy `chapters/TEMPLATE.md` to a new file, e.g. `chapters/04-revelation.md`, and write the text.
2. Open `chapters/INDEX.md` and, on that chapter's row, put the file name in `File`
   and set `Status` (e.g. `New` or `Out now`). Add a `Cover` image path if you have one.
   For a brand-new chapter, add a row; order of rows = chapter order.
3. Rebuild:
   ```bash
   python3 tools/build.py
   ```
4. Refresh the page. The contents list, the "N out now" count and the reader all update.

Pushing to GitHub? If the workflow in `.github/workflows/` is enabled, step 3 runs for you
on every push, so you can even add chapters from the github.com editor.

## Changing the home page plates

Edit the table in `content/PLATES.md` (title, image, label), then run `python3 tools/build.py`
or push to GitHub and let the Action rebuild. Add or delete rows to add or remove plates.

### Writing chapter text

| In the .md file              | On the page                          |
|------------------------------|--------------------------------------|
| First paragraph              | Paragraph with the big drop cap      |
| Blank line between lines     | New paragraph                        |
| `> A line`                   | Large pull quote                     |
| `![Caption](assets/pic.jpg)` | Full-width plate with caption        |
| `# Heading`, `<!-- note -->` | Ignored (for your own reference)     |

Text is plain: `*italic*` and `**bold**` markers are removed rather than styled.

## Design notes

- Type: Space Grotesk (display), JetBrains Mono (meta), Literata (story text), Gochi Hand (notes).
- Palette: cream `#f4f3ef` canvas, ink `#111010`.
- Motion: event-driven reveals (IntersectionObserver), inertia scroll, scroll-velocity marquees.
  See `archive/PROJECT_NOTES.md` for the full animation system and the bugs to avoid.

## Credits

Words by [Author] · Pictures by [Illustrator]. Background artworks in `assets/` are placeholders;
confirm you have the rights before publishing the repo publicly.
