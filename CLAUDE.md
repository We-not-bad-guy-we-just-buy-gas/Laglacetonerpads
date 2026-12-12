# CLAUDE.md: La Glace toner pads page

One-page website that advertises La Glace toner pads (a student workshop project).

## Rules
- Plain HTML and CSS with a little JavaScript. No framework, no build step. Everything lives in `index.html`.
- Section order is fixed: Image, Details, Pros, Cons, Review, How to buy, Contact. Contact is always last.
- The sticky navbar links to every section by id (`#image`, `#details`, `#pros`, `#cons`, `#review`, `#buy`, `#contact`) and scrolls smoothly.
- Product photo: `images/la-glace-pads.webp`. Keep it under 100 KB.
- Reviews link out to Lemon8 posts. Never paste review text.
- Facebook link is a search link until the real page URL is known.

## Design
- Palette: dusty rose `#D9A3AD` (pink `#FFC0CB` mixed with a little black), page background `#FBF1F3`, text `#3A2A2F`. Blue `#6F9BEA` and green `#5DBB93` are reserved for the two jar formulas.
- Fonts: Bricolage Grotesque (headings), Hanken Grotesk (body), from Google Fonts.
- Clean look: white framed boxes for Pros and Cons (green dots for pros, red-pink dots for cons). Contact has no frame.
- Supports light and dark mode, mobile layout, and reduced motion.

## Preview and publish
- Preview: `python3 -m http.server 8000`, then open http://localhost:8000
- Publish: GitHub Pages (Settings > Pages > Deploy from branch `main`, folder `/ (root)`) or Cloudflare Pages.
