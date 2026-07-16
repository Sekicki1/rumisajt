# Rumy Sekicki — Landing Page (GitHub Pages export)

This folder now includes a **GitHub Actions workflow** (`.github/workflows/deploy.yml`) that builds and deploys the site automatically — it bypasses Jekyll entirely, so the `{{ }}` template syntax in `index.html` and the `assets/` folder are never mis-parsed or stripped. This fixes the "pages build and deployment / build (dynamic)" error from before.

## Host on GitHub Pages
1. Create a repo (e.g. `rumysekicki-landing`).
2. Upload **everything in this folder** to the repo root — `index.html`, `assets/`, `.github/` (and `.nojekyll`), keeping the folder structure intact. On github.com's upload page, if you don't see the `.github` folder in your file picker (some OS file pickers hide dot-folders), use `git push` instead, or drag the whole unzipped folder onto the upload page rather than picking files one by one.
3. Go to **Settings → Pages → Build and deployment → Source**, and switch it to **"GitHub Actions"** (not "Deploy from a branch").
4. Push/upload — the included workflow runs automatically and deploys. Watch progress under the **Actions** tab.
5. Live in ~1 minute at `https://<username>.github.io/<repo>/`.
6. Custom domain: add a `CNAME` file with your domain and point DNS per GitHub's docs.

## Notes
- Languages: Bulgarian, English, Russian, Serbian (Cyrillic), Spanish.
- Optimized for mobile: hamburger menu, 44px touch targets, safe-area padding for iPhone notch/home indicator.
- Booking buttons point to placeholder Google Form links — update `ctaHref` in `index.html` if needed.
