# Oriel Hair Studio: sample one-page site

A fictional business. Built by Rees Films as a sample of what an agency receives.

## What is in this folder
- `index.html`: the whole page (semantic HTML, landmarks, one h1, skip link).
- `style.css`: all styling. Every color is a CSS variable in `:root` at the top; nothing else holds a color value.
- `README.txt`: this file.
No JavaScript, no frameworks, no external fonts, images or network requests. The hero drawing is inline SVG, colored by the same variables.

## Edit it
- Text and prices: in `index.html`, inside "Services and prices". Each row is `<div><dt>Name</dt><dd>$00</dd></div>`; the dotted leader is drawn in CSS.
- Booking link: this sample uses `https://book.oriel-hair.example/` (two places: header and bottom band). Replace it with the client's real booking system address before launch.
- Address: the sample address is fictional (`214 Alder Street`). Replace it with the real one.
- Phone and email: search `15550100177` and `oriel-hair.example`.
- Colors: `--clay` (accent), `--sage` (green band), `--bg`, `--blush`, `--ink` in `style.css`.
- Images: none are used. To add a photo put it in the folder and use `<img src="photo.jpg" alt="...">`.

## Deploy
Upload the folder contents to any static host (Netlify drop, Cloudflare Pages, GitHub Pages, S3, FTP). Nothing to build. Keep `index.html` in the root.

## Browser support
Current Chrome, Edge, Safari, Firefox, and the previous two years of mobile Safari and Chrome. Uses CSS grid, flexbox and custom properties.

## What was tested
Automated render in Chromium (Playwright) at 320, 375, 768, 1280 and 1440 px wide: no horizontal overflow, every link and button at least 44 px tall (in-sentence links excepted), plus a visual look at the 375 and 1280 screenshots. Not tested: real devices, screen readers, Lighthouse, a measured contrast ratio.
