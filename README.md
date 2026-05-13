# Yosh Art Collective

A single-page art collective website. Single static HTML file + assets — no build step, no server needed.

## File structure

```
yosh-deploy/
├── index.html                  # the page
├── README.md                   # this file
└── assets/
    ├── fonts/                  # PP Neue Montreal (5 weights)
    │   ├── PPNeueMontreal-Book.otf
    │   ├── PPNeueMontreal-Medium.otf
    │   ├── PPNeueMontreal-Bold.otf
    │   ├── PPNeueMontreal-Italic.otf
    │   └── PPNeueMontreal-SemiBoldItalic.otf
    └── images/                 # WebP photos + the arrow SVG
        ├── hero-1.webp         # Lygia Pape gallery view
        ├── hero-2.webp         # blue marble (slide 2)
        ├── featured-bg.webp    # gallery photo behind featured works
        ├── cat-1..4.webp       # browse-by-categories tiles
        ├── col-1, col-2, col-A..E.webp   # collection of artworks
        ├── shortlist-big.webp, shortlist-small.webp
        ├── footer.webp         # gallery photo above footer
        └── arrow.svg           # the chevron icon used everywhere
```

## Run locally

The page uses relative paths and `fetch`-style behavior won't apply, so you can open it three ways:

**Easiest** — open `index.html` directly in a browser. Works because everything is relative.

**Or with a tiny local server** (recommended — matches deployed behavior exactly):

```bash
# Python 3
python3 -m http.server 8000

# Or with Node (if you have it)
npx serve .
```

Then visit http://localhost:8000

## Deploy (3 options)

### Option 1 — Cloudflare Pages via GitHub (recommended)

1. Create a public repo on GitHub, push this folder to it.
2. Go to https://pages.cloudflare.com → "Create a project" → connect your GitHub.
3. Pick this repo. Leave build settings empty (this is a static site, no build needed).
4. Click "Save and Deploy". Site goes live at `your-project.pages.dev` in ~30 seconds.

Every `git push` triggers a redeploy automatically.

### Option 2 — Vercel via GitHub

Same idea. Push to GitHub, then at https://vercel.com → "Add New Project" → import the repo → deploy. Live at `your-project.vercel.app`.

### Option 3 — GitHub Pages (no extra service)

1. Push to GitHub (public repo).
2. Settings → Pages → "Deploy from a branch" → `main` → `/ (root)` → Save.
3. Live at `username.github.io/repo-name` in a few minutes.

Slightly slower CDN than Cloudflare/Vercel but no separate account.

### Option 4 — Drag and drop (no GitHub)

Go to https://app.netlify.com/drop and drag this whole folder onto the page. Instant URL.

## Browser support

WebP, CSS backdrop-filter, CSS mask, and CSS custom properties are all used. Works in:

- Chrome / Edge 88+
- Firefox 103+
- Safari 15.4+
- Mobile Safari 15.4+

iOS Safari before 15.4 won't show the glass-blur effects (they fall back to solid colors, which still looks fine).

## License notes

- **PP Neue Montreal** is a licensed font from Pangram Pangram. The OTF files in `assets/fonts/` should not be redistributed outside your own deploys.
- Images in `assets/images/` are from your supplied Tosh_Assets pack.
