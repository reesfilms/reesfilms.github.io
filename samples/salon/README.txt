# Dot Larkin Hair: sample one-page site

A fictional business (Ashby Corners, Vermont). Built by Rees Films as a sample of what an agency receives.

## What is in this folder
- `index.html`: the whole page (semantic HTML, landmarks, one h1, skip link).
- `style.css`: all styling. Colors are CSS variables at the top (`:root`).
- `README.txt`: this file.
No JavaScript, no frameworks, no external fonts, images or network requests.

## Edit it
- Text: change it in `index.html`. The letter is the first block; prices are in the table under "What it costs"; hours are in "Find the stairs".
- Phone: search for `15550100124` (the `tel:` links and the structured data) and `(555) 010-0124`, and replace all. Booking is by phone only; there is no booking link.
- Address: "22 Water Street, Ashby Corners, Vermont 05672" appears in the page text and the structured data (JSON-LD in the head). It is fictional; replace both.
- Colors: `--bg`, `--ink`, `--plum`, `--soft` in `style.css`.
- Photos: the tilted dashed frame beside the letter is where the client's portrait goes. Replace the `<div class="frame" ...>` with `<img src="portrait.jpg" alt="..." width="..." height="...">` (photo in this folder) and update the caption. The frame is 4:5 portrait; edit `.frame` in `style.css` for another shape.

## Deploy
Upload the folder contents to any static host. Nothing to build. `index.html` must stay in the root.

## What was tested
build_check (Playwright, Chromium) at 320, 375, 768, 1280 and 1440 px. Last run: PASS with 0 horizontal overflow, 0 tap targets under 44 px, 0 contrast fails, 0 external requests. Not tested: real devices, screen readers, Lighthouse.
