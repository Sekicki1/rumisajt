# Rumy Sekicki — Landing Page (GitHub Pages export)

Only two things in this folder: `index.html` and `assets/`. Upload both to your repo root, keeping `assets/` intact — `index.html` references everything inside it by relative path.

## ⚠️ Include the hidden `.nojekyll` file
This folder also contains an empty file called **`.nojekyll`**. GitHub Pages runs Jekyll by default, which silently ignores folders/files starting with `_` — without this file, parts of `assets/` could be dropped during the Pages build. Dotfiles are often hidden in Finder/Explorer and in GitHub's web uploader — if you don't see it after uploading, go to **Add file → Create new file** on GitHub, name it exactly `.nojekyll` (empty), and commit.

## Host on GitHub Pages
1. Create a repo (e.g. `rumysekicki-landing`).
2. Upload `index.html`, `assets/`, and `.nojekyll` to the repo root.
3. **Settings → Pages → Deploy from a branch**, branch `main`, folder `/ (root)`.
4. Live in ~1 minute at `https://<username>.github.io/<repo>/`.
5. Custom domain: add a `CNAME` file with your domain and point DNS per GitHub's docs.

## Notes
- Languages: Bulgarian, English, Russian, Serbian (Cyrillic), Spanish.
- Optimized for mobile: hamburger menu, 44px touch targets, safe-area padding for iPhone notch/home indicator.
- Booking buttons point to placeholder Google Form links — update `ctaHref` in `index.html` if needed.
