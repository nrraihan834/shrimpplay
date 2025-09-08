# ShrimpPlay – Quests • Memory • Gacha

A tiny gamified web app (single HTML file) with:
- Quest system (claim rewards, daily quest demo)
- Memory matching game (performance-based rewards)
- Gacha / Garapon (weighted rarity, inventory)

Everything stores locally via `localStorage`.

## Run locally
Just open `index.html` in a browser.

## Deploy on GitHub + Vercel

### 1) GitHub
1. Create a new repository (e.g., `shrimp-play`).
2. Upload `index.html` and this `README.md`.

### 2) Vercel
1. Sign in to [vercel.com](https://vercel.com) using GitHub.
2. **New Project** → import your repo.
3. Framework preset: **Other**.
4. Build Command: *(leave empty)*.
5. Output Directory: `/` (root).
6. Deploy → your site will be live at `https://<project>.vercel.app`.

> Tip: Any push to GitHub auto-redeploys on Vercel.

## Customize
- Edit quests in the `QUESTS` array.
- Adjust gacha ratios in `WEIGHTS` and items in `POOL`.
- Change starter coins in the `init()` section.

Enjoy! 🦐
