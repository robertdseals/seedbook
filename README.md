# Shaley Gardens — Garden Planner & Journal (PWA)

An offline-first, mobile-friendly garden planner that tracks:
- Custom location, USDA hardiness zone, and frost dates (with US ZIP estimator & frost-free toggle)
- When to start seeds indoors, harden off, transplant outdoors, direct sow, and fall sow
- Plant requirements tailored to your climate (29 curated vegetables, herbs, and flowers + custom plants)
- Active seed starts & garden batches with stage progression
- Seed packet inventory with automatic viability badges
- Garden journal for problems/pests (with Resolve tracking), successes, germination notes, harvests, and resized offline photos
- Care checklist & JSON export/import backups

## How to Host & Install on Your Phone

1. Upload the contents of this folder (`index.html`, `styles.css`, `app.js`, `manifest.webmanifest`, `sw.js`, `data/`, `assets/`) to any static HTTPS host:
   - **Netlify Drop:** https://app.netlify.com/drop (drag & drop this folder)
   - **Cloudflare Pages** or **GitHub Pages**
2. Open the resulting `https://...` URL on your phone:
   - **iPhone (Safari):** Share → **Add to Home Screen**
   - **Android (Chrome):** Menu (⋮) → **Install app**

## First-Time Setup
1. Tap **Adjust Area** (or the **Zone** button) and enter your US ZIP code or local frost dates.
2. Add your seed packets under **Seeds**.
3. Use **Calendar → Only My Seeds** to view your personalized year-round schedule.
4. Back up periodically via **Settings → Export JSON**.
