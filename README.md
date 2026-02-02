# Nandi Business Awards 2026 (Static Website)

This is a **ready-to-deploy** website for GitHub Pages (no build step).

## What's included
- Modern landing page (poster hero background)
- Categories section (search + filters)
- Nomination form (works on GitHub Pages) with:
  - Validation
  - Local storage saving
  - CSV export (Admin panel)
- Voting page template (`vote.html`) with:
  - Nominees loaded from `assets/nominees.json`
  - Local vote storage + CSV export (device-local)
- Privacy page, 404 page, favicon, sitemap, robots.txt

> Note: Because GitHub Pages is static hosting, form submissions and votes are **device-local by default**.
> For official centralized nominations/voting, connect to Google Forms or a backend later.

## Deploy to GitHub Pages (free)
1. Create a new GitHub repository (e.g., `nandi-business-awards`).
2. Upload all files from this folder.
3. Go to **Settings → Pages**:
   - Source: **Deploy from a branch**
   - Branch: `main`
   - Folder: `/ (root)`
4. Your site will be available at:
   - `https://YOUR-USERNAME.github.io/REPO-NAME/`

## Edit nominees for voting
Open `assets/nominees.json` and replace the example nominees with verified nominees.

## Replace hero image
Replace `assets/NAndi.jpeg` with your updated poster image (keep the same filename).

---

© KNCCI Nandi Chapter
