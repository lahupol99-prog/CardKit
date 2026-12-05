# CardKit

Print-ready business cards and live digital cards for small businesses in India.
One card becomes five files: print-ready PDF, WhatsApp image, QR code, contact file and a live e-card.

> Status: working prototype. Sign-in is a **demo** (accounts are kept in the visitor's browser,
> not on a server). Prices shown (₹499/year, ₹299 first-year offer) are planned; GST not confirmed.

## Pages

| File | What it is |
|---|---|
| `index.html` | Landing page. Log in, categories, "Create your card", the try-it card |
| `studio.html` | Studio. Pick a design, enter details once, customise, preview the digital card, download |
| `favicon.svg` | Icon |
| `.github/workflows/static.yml` | Publishes the site to GitHub Pages on every push to `main` |

No build step. The landing page loads GSAP, Lenis and Three.js from CDNs; the Studio has no outside
dependencies except Google Fonts.

## Publish on GitHub Pages

1. Upload every file in this folder to the repository root (keep the `.github` folder).
2. **Settings → Pages → Source: GitHub Actions** (the included workflow deploys on each push to `main`).
3. The site appears at `https://<user>.github.io/<repo>/`. The Studio is at `.../studio.html`.

## How the two pages connect

- Every "Create your card" button opens `studio.html`. A design chosen on a category page opens in the
  Studio with that design and a sample business (passed in the URL, for example
  `studio.html?tpl=kesar&cat=kirana`).
- "Continue in Studio" under the try-it card carries the typed name, line, phone, layout and colours.
- Both pages share the session and saved cards through `localStorage` (same site, so it always works on GitHub Pages).
- Guests can do everything except download and publish. Those ask for a free account; work done as
  a guest moves into the account on sign-in.

Storage keys: `cardkit.auth.v1` (accounts and session), `cardkit.ws.guest` and `cardkit.ws.<userId>`
(saved cards and business details), `ck-lang` (landing page language).

## Needs a real backend before launch

- Accounts, sessions and password reset emails (the demo resets passwords on the spot)
- Cloud saving across devices (now: one browser only)
- Hosting for `cardkit.in/c/…` digital card links (the QR codes already point there)
- Server-made vector print PDF (now: 300 dpi images, 3 mm bleed, crop marks)
- Pro payments

Sample businesses, names and phone numbers are made up. "CardKit" is a working name.
