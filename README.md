# CardKit landing page

Landing page for **CardKit**: print-ready business cards and live e-cards for small businesses in India.
One card becomes five files: print-ready PDF, WhatsApp image, QR code, contact file, and a live e-card.

> Status: design preview. The card editor, downloads and sign-up are not live yet.
> Prices shown (₹499/year, ₹299 first-year offer) are planned and GST is not confirmed.

## What's on the page

- Hero with a 3D 90 × 55 mm card (Three.js). Low-end phones and slow connections get a flat card image instead and never download Three.js.
- Bento grid of the five files
- Scroll-pinned deck of 12 business categories. Each opens a category view at `#cat-<name>` (for example `#cat-kirana`)
- How it works timeline
- Free vs Pro e-card compare slider
- Edit-on-card demo (layouts, colours, flip to back)
- Pricing, FAQ, footer
- Page language: English, Marathi, Hindi (headings only; Marathi and Hindi are drafts)

## Files

```
index.html     markup
css/style.css  all styles
js/main.js     all behaviour
favicon.svg
```

No build step. External libraries load from CDNs:

| Library | Version | Source |
|---|---|---|
| GSAP | 3.12.5 | cdnjs |
| Lenis | 1.1.13 | jsDelivr |
| Three.js | 0.160.0 | jsDelivr (loaded only on capable devices) |
| Inter, Mukta | — | Google Fonts |

## Run locally

Open `index.html` directly, or serve the folder:

```bash
npx serve .
# or
python3 -m http.server 8000
```

## Deploy on GitHub Pages

1. Push this folder to a repository (files at the repo root).
2. Settings → Pages → Source: **Deploy from a branch** → `main` / `/ (root)`.
3. The site goes live at `https://<user>.github.io/<repo>/`.

## Notes

- Respects `prefers-reduced-motion`: animations, smooth scroll and the intro spin are turned off.
- Sample businesses, names and phone numbers on the cards are made up.
- "CardKit" is a working name.
