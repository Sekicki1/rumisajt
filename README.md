# Rumy Sekicki — Landing Page (GitHub Pages export)

Total size: well under 1 MB — safe to upload to GitHub as-is.

## ⚠️ CRITICAL — do not skip this
This folder includes a hidden file called **`.nojekyll`** (empty, no extension). GitHub Pages runs Jekyll by default, and Jekyll **silently ignores any folder starting with `_`** — including our `_ds/` folder that holds the site's stylesheet and fonts. Without `.nojekyll`, GitHub deletes `_ds/` when it builds the site, so the page loses all its styling (falls back to a plain white page with a default serif font) even though everything works fine everywhere else.

**You must upload `.nojekyll` too.** Dotfiles are often hidden in Finder/Explorer and in GitHub's drag-and-drop web uploader — if you don't see it after uploading, create it manually: on GitHub, click **Add file → Create new file**, name it exactly `.nojekyll` (leave it empty), and commit. This single file fixes the "looks broken / wrong fonts / white background" problem completely.

## What's in this folder
- `index.html` — the page
- `support.js`, `image-slot.js` — small runtime scripts the page needs
- `_ds/` — the design-system stylesheet + bundle
- `images/` — the real photos already placed on the site (hero, problem/solution illustrations, Rumy's portrait, testimonial avatars)
- `assets/cta-bg.png` — the background image used behind the "Следваща стъпка" section

Keep this folder structure intact (don't flatten it) — `index.html` references the other files by their relative paths.

## Host on GitHub Pages

1. Create a new GitHub repository (e.g. `rumysekicki-landing`).
2. Upload the **entire contents of this folder** (not just index.html) to the repo root, preserving the folder structure — drag-and-drop the whole folder on github.com, or `git add . / commit / push`.
3. In the repo: **Settings → Pages → Build and deployment → Source: Deploy from a branch**, branch `main`, folder `/ (root)`.
4. Wait ~1 minute — your site will be live at `https://<your-username>.github.io/<repo-name>/`.
5. For a custom domain (e.g. rumysekicki.com), add a `CNAME` file with the domain name in the repo root and point your DNS at GitHub Pages per GitHub's custom-domain docs.

## Notes

- To replace any photo, just overwrite the matching file in `images/` (keep the same filename) or drop a new image directly onto the placeholder in the browser — it persists locally per-browser via localStorage-style state, but for a permanent change on the live site, replace the file in `images/`.
- The language switcher (BG/EN/RU/SR) and all animations are plain HTML/CSS/JS.
- Booking buttons point to the placeholder Google Form links from the original site; update the `ctaHref` value in `index.html` if you set up a different booking flow.
