# REXO v2 for Salla (GitHub Pages)

## Files
- `REXO.otf` – your current font file.
- `REXO.css` – updated CSS (disables font-synthesis, sets weight, adds fallback stack).
- `index.html` – simple page to enable GitHub Pages.

## Steps
1) Create a **public** GitHub repo and upload these files.
2) Enable **Settings → Pages** with branch `main`, folder `/ (root)`.
3) Use the CSS URL in Salla:
   `https://username.github.io/repo/REXO.css?v=2`
4) Set the font family in Salla to **REXO** (exactly).

### Optional (WOFF2)
- If you obtain a `REXO.woff2`, upload it alongside the others. The CSS already prefers it.
- Otherwise OTF will be used automatically.
