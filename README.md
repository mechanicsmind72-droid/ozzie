# Ozzie Agency – Real Estate Website

Static, scroll-driven website for Ozzie Agency (Kandivali West, Mumbai). No build step, no dependencies.

- `index.html` – the website (dark theme)
- `frames/` – 122 video frames that drive the scroll animation
- `img/` – gallery and section images

## Run locally
Browsers block image loading from `file://`, so use a local server:

    python3 -m http.server 8000

then open http://localhost:8000

## Deploy to GitHub Pages
1. Push this folder to a GitHub repository (files at the repository root).
2. Settings → Pages → Source: *Deploy from a branch* → `main` / `(root)` → Save.
3. Your site appears at `https://<username>.github.io/<repo>/`.

## Deploy to Vercel
1. Import the GitHub repository at https://vercel.com/new.
2. Framework Preset: **Other**. Leave Build Command and Output Directory empty.
3. Click Deploy. (Or run `npx vercel --prod` inside this folder.)

## Before launch
- Connect the lead form (search `TODO (go-live)` in `index.html`) to your CRM, Formspree or a Google Sheet webhook. Leads are currently only kept in the visitor's own browser.
- Replace the sample testimonials, floor plans, and amenities with real details.
- Confirm the RERA number in the footer and add your phone / WhatsApp number.
- Replace the images in `img/` with project renders or photos (keep file names, or update the paths).

## Uploading to GitHub from the browser
GitHub's web uploader accepts at most 100 files at once. This project has about 75 files, so drag the *contents* of this folder
(index.html, vercel.json, README.md, the `frames` folder and the `img` folder) into the upload page in one go.
Make sure `index.html` and the `frames/` and `img/` folders all sit at the same level in the repository root.
If the scroll video is blank after deploying, open your site, press F12 → Network, and check that `frames/f001.webp` loads (status 200).
