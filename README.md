# yanteng320.github.io

Personal academic homepage of **Yanteng Zhang** — https://yanteng320.github.io

Static site (no build step required): `index.html` + `assets/site/{style.css, main.js, data.js, globe.js}`.

## Quick Guide

- **Deploy to GitHub Pages**: Create a public repository named `YANTENG320.github.io` (or `yanteng320.github.io`), upload all files from this folder to the `main` branch root, and enable GitHub Pages under **Settings → Pages → Deploy from a branch (`main` / root)**.
- **Update Publications & News**: Edit `assets/site/data.js`. Paper thumbnails live in `assets/img/work/`.
- **Swap Portrait Photo**: Replace `assets/img/profile.jpg` (a backup formal Google Scholar headshot is included at `assets/img/profile_scholar.jpg`).
- **Optional Google Analytics 4 & Live Visitor Map**:
  1. Uncomment the GA4 snippet in `index.html` and replace `G-XXXXXXXXXX` with your own Measurement ID.
  2. Add `GA4_PROPERTY_ID` and `GA4_SA_KEY` in GitHub repository **Settings → Secrets and variables → Actions** to enable the scheduled visitor globe sync (`.github/workflows/visitors.yml`).
