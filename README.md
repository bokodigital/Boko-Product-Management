# Boko — Product Import & AI SEO Generator

Import products into Shopify from any non-formatted CSV, XLSX, or XLS. The app detects your
columns, maps them to Shopify fields, groups variants, cleans descriptions, generates SEO
content, validates everything, and exports a Shopify-ready CSV — all in the browser. No
server, no login, no data leaving the user's computer.

**Strategize. Execute. Deliver.**

## Live app

Once GitHub Pages is enabled (see below), the app runs at:

```
https://bokodigital.github.io/Boko-Product-Management/
```

## Features

- **Upload** — CSV / XLSX / XLS, any column structure.
- **Auto column mapping** — Shopify field suggestions with confidence scores; every mapping is overridable.
- **Variant detection** — groups rows into products with Color / Size / Material / Style options.
- **Pricing rules** — Sale Price → `Variant Price`, Regular/MRP → `Variant Compare At Price`.
- **Inventory** — maps stock/qty fields; defaults `shopify` tracker + `deny` policy.
- **Images** — splits single, multiple, or `|`-delimited gallery URLs into Shopify image rows; de-dupes.
- **Description cleaning** — strips inline styles/scripts; keeps `<p> <ul> <li> <h2> <h3> <strong>`.
- **AI SEO** — meta title (≤60 chars), meta description (150–160), tags, product type, Google Shopping category.
- **Validation** — missing title/price, duplicate SKU, invalid image URL, incomplete variant options.
- **Exports** — Shopify CSV (37 standard columns), validation report, SEO report, mapping template.

## Run locally

Open `index.html` in any modern browser. That's it.

## Deploy to GitHub Pages

From the repo root, after copying `index.html`, `.nojekyll`, and `README.md` in:

```bash
git add index.html .nojekyll README.md
git commit -m "Add Boko Product Import & AI SEO Generator"
git push origin main
```

Then in GitHub: **Settings → Pages → Build and deployment → Source: Deploy from a branch →
Branch: `main` / `/ (root)` → Save.** The live URL appears within a minute.

## Tech

Single self-contained HTML file. Uses PapaParse (CSV) and SheetJS (XLSX) via CDN, plus
Poppins from Google Fonts. The SEO/mapping/validation engine is pure JavaScript with no
external API calls.

## Brand

Built to Boko Digital brand guidelines — Electric Lime `#BFFC00`, Black `#000000`, White,
White Lilac `#F8F9FC`; Poppins throughout. Replace the inline SVG wordmark in the header
with the official Boko logo asset when available.
