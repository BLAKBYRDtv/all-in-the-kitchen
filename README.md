# All In The Kitchen

Website for All In The Kitchen — fish, chicken and wing dinners, pickup at 2000 5th St NE, Washington, DC.

Plain static site: no build step. Netlify publishes the repo root.

## Files
- `index.html` — the whole site (layout, styles, menu, order builder)
- `images/` — food photos
- `favicon.svg`, `404.html`, `robots.txt`, `netlify.toml`

## Common edits (all in `index.html`)
- **Prices / menu items:** the `MENU` object near the bottom of the file.
- **Number that receives text orders:** `KITCHEN_PHONE`.
- **Hours, address, Instagram:** the "strip" and "visit" sections.
- **Photos:** replace files in `images/` with the same names.

## How ordering works
Customers add items, pick sides, then tap **Text my order** — it opens a text to the kitchen with the full order, total, name and pickup time. Payment is ahead (202-459-1699) or at pickup.

## Photo credits
- `images/whiting.jpg` — Unsplash photo-1719459341702 (Unsplash License)
- `images/fish-fries.jpg` — Winston Tjia on Unsplash (Unsplash License)
- Other food photos from All In The Kitchen's own flyer artwork.
Replace with photos of her actual plates when available.
