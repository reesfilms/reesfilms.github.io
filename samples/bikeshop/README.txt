# Lund Street Cycles: sample one-page site

A fictional business (Orrin Falls, Minnesota). Built by Rees Films as a sample of what an agency receives.

## What is in this folder
- `index.html`: the whole page (semantic HTML, landmarks, one h1, skip link).
- `style.css`: all styling. Colors are CSS variables at the top (`:root`).
- `README.txt`: this file.
No JavaScript, no frameworks, no external fonts, images or network requests.

## Edit it
- Text: change it in `index.html`. Prices are in the "Price board" table; hours are in "Open".
- Phone: search for `15550100156` (the `tel:` links and the structured data) and `(555) 010-0156`, and replace all.
- Address: "410 Lund Street, Orrin Falls, MN 56389" appears in "Where" and the structured data (JSON-LD in the head). It is fictional; replace both.
- Waiting time: the "Right now" note (about four days for a tune-up) is a dated claim. The real owner must keep it current or remove it.
- Colors: `--ink`, `--kraft`, `--paper`, `--yel` in `style.css`.
- Photos: the wide dashed frame under the yellow banner is where the client's shop-front photo goes. Replace the `<div class="frame" ...>` with `<img src="shop.jpg" alt="..." width="..." height="...">` (photo in this folder) and update the caption. The frame is 300 px high; edit `.frame` in `style.css` to change that.

## Deploy
Upload the folder contents to any static host. Nothing to build. `index.html` must stay in the root.

## What was tested
build_check (Playwright, Chromium) at 320, 375, 768, 1280 and 1440 px. Last run: PASS with 0 horizontal overflow, 0 tap targets under 44 px, 0 contrast fails, 0 external requests. Not tested: real devices, screen readers, Lighthouse.
