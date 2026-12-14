# Crankworks Cycle Repair: sample one-page site

A fictional business. Built by Rees Films as a sample of what an agency receives.

## What is in this folder
- `index.html`: the whole page (semantic HTML, landmarks, one h1, skip link).
- `style.css`: all styling. Colors and fonts are CSS variables at the top (`:root`).
- `README.txt`: this file.
No JavaScript, no frameworks, no external fonts, images or network requests. Logo, service icons and the street map are inline SVG.

## Edit it
- Text and prices: in `index.html`. Each service is one `<li>` in the "What we fix" list (icon, name, line, price `<b>`).
- Phone/text and email: search `15550100163` and `crankworks.example`. The "Text us" links use `sms:`.
- Map: the street map is a drawn inline SVG (street names and pin editable in `index.html`). Before launch, replace the whole `<figure class="map">` block with a real map embed (an iframe from your map provider) or a static map image with alt text, and replace the fictional address `214 Alder Street`.
- Colors: `--green`, `--yellow`, `--paper`, `--red` in `style.css`.

## Deploy
Upload the folder contents to any static host (Netlify drop, Cloudflare Pages, GitHub Pages, S3, FTP). Nothing to build. Keep `index.html` in the root.

## Browser support
Current Chrome, Edge, Safari, Firefox, and the previous two years of mobile Safari and Chrome. Uses CSS grid, flexbox and custom properties.

## What was tested
Automated render in Chromium (Playwright) at 320, 375, 768, 1280 and 1440 px wide: no horizontal overflow, every link and button at least 44 px tall (in-sentence links excepted), plus a visual look at the 375 and 1280 screenshots. Not tested: real devices, screen readers, Lighthouse, a measured contrast ratio.
