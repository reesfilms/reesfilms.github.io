# Teague Plumbing & Drain: sample one-page site

A fictional business (Pellham Junction, Michigan). Built by Rees Films as a sample of what an agency receives.

## What is in this folder
- `index.html`: the whole page (semantic HTML, landmarks, one h1, skip link).
- `style.css`: all styling. Colors are CSS variables at the top (`:root`).
- `README.txt`: this file.
No JavaScript, no frameworks, no external fonts, images or network requests.

## Edit it
- Text: change it in `index.html`. Prices are in the table under "What it costs".
- Phone: search for `15550100188` (the `tel:` links and the structured data) and `(555) 010-0188`, and replace all.
- Address: "1417 Ferry Road, Pellham Junction, MI 49288" appears in the left rail, the page's structured data (JSON-LD in the head) and the title. It is fictional; replace all three.
- Colors: `--ink` (navy), `--paper` (background), `--red` (call button) in `style.css`.
- Photos: the dashed frame near the middle of the page is where the client's van photo goes. Replace the `<div class="frame" ...>` with `<img src="van.jpg" alt="..." width="..." height="...">` (put the photo in this folder) and update the caption. Keep the 3:2 shape or edit `.frame` in `style.css`.

## Deploy
Upload the folder contents to any static host. Nothing to build. `index.html` must stay in the root.

## What was tested
build_check (Playwright, Chromium) at 320, 375, 768, 1280 and 1440 px. Last run 2026-12-15, after the final layout change: PASS with 0 horizontal overflow, 0 tap targets under 44 px, 0 contrast fails, 0 external requests. Not tested: real devices, screen readers, Lighthouse.
