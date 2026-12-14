# Calder Emergency Plumbing: sample one-page site

A fictional business. Built by Rees Films as a sample of what an agency receives.

## What is in this folder
- `index.html`: the whole page (semantic HTML, landmarks, one h1, skip link).
- `style.css`: all styling. Colors and fonts are CSS variables at the top (`:root`).
- `README.txt`: this file.
No JavaScript, no frameworks, no external fonts, images or network requests. The logo and the service-area map are inline SVG, colored by the CSS variables.

## Edit it
- Text: change it in `index.html`. Prices are in the "Services and prices" list.
- Phone: search for `15550100142` (the `tel:` links) and `(555) 010-0142` and replace all. Email: search `calder-plumbing.example`.
- Colors: `--accent` (orange), `--bg` (dark), `--paper` (light sections) in `style.css`.
- Service area: the drawn map and the arrival-time table list the same seven towns; change both together. The address and license number are fictional (a sample format); replace them.
- Images: there are none. To add a photo, put it in this folder and use `<img src="photo.jpg" alt="...">`.

## Deploy
Upload the folder contents to any static host (Netlify drop, Cloudflare Pages, GitHub Pages, S3, plain FTP). Nothing to build. `index.html` must stay in the root.

## Browser support
Current Chrome, Edge, Safari, Firefox, and the previous two years of mobile Safari and Chrome. Uses CSS grid, flexbox, custom properties and `position: sticky`.

## What was tested
Automated render in Chromium (Playwright) at 320, 375, 768, 1280 and 1440 px wide: no horizontal overflow, every link and button at least 44 px tall (in-sentence links excepted), plus a visual look at the 375 and 1280 screenshots. Not tested: real devices, screen readers, Lighthouse, a measured contrast ratio.
