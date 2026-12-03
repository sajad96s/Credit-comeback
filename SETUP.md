# Credit Comeback: setup

## Run locally

No build step and no configuration. Serve the folder:

```bash
python3 -m http.server 8000
```

Open http://localhost:8000. Report reading and PDF letters need the CDN libraries the first time; after that the service worker serves them offline.

## Install on a phone

Open the hosted page in Safari → Share → **Add to Home Screen**. (The hosted URL is **unverified**; there is no `manifest.webmanifest`, so the Home Screen app relies on the `apple-mobile-web-app-*` tags.)

## Tests

There are **no automated tests**. Verification on 2026-12-03 was a smoke check: `index.html` loaded in headless Chromium with network blocked, five tabs rendered (Home, Report, Letters, Cards, Learn) and no JavaScript errors.

Add Playwright tests (`node --test`, as in `sajad96s/Financial-freedom`) for anything you change, especially the report parser and letter wording.

## Deploy

Merge to `main` (owner approval required). Bump `CACHE` in `sw.js` (currently `credit-comeback-v3`) when cached assets change.

## Data

Data is stored only in this browser's `localStorage` (`creditComeback.v1`). Clearing Safari data or deleting the Home Screen app removes it. Back up from **Learn → Backup → Save backup file**.
