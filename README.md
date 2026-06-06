# Budget Tracker — PWA

A clean, fast personal budget tracker that works on any device including iPhone.
Installs as an app on iOS and Android. Works offline. Data saved locally in the browser.

---

## How to host for free on GitHub Pages

### Step 1 — Create a GitHub account
Go to https://github.com and sign up (free).

### Step 2 — Create a new repository
1. Click the "+" icon → "New repository"
2. Name it: `budget-tracker` (or anything you like)
3. Set it to **Public**
4. Click "Create repository"

### Step 3 — Upload the files
1. Click "uploading an existing file" on the repo page
2. Drag and drop ALL files from this folder:
   - index.html
   - manifest.json
   - sw.js
   - icons/ (the whole folder)
3. Click "Commit changes"

### Step 4 — Enable GitHub Pages
1. Go to your repo → Settings → Pages (left sidebar)
2. Under "Source", select "Deploy from a branch"
3. Select branch: **main**, folder: **/ (root)**
4. Click Save
5. Wait 1–2 minutes, then your URL will be:
   `https://YOUR-USERNAME.github.io/budget-tracker`

---

## How users install it on iPhone
1. Open the URL in **Safari** (must be Safari, not Chrome)
2. Tap the **Share** button (box with arrow)
3. Scroll down and tap **"Add to Home Screen"**
4. Tap "Add" — it appears on the home screen like a real app
5. Opens fullscreen, works offline, data saves automatically

## How users install it on Android
1. Open the URL in Chrome
2. Tap the menu (⋮) → "Add to Home screen" or "Install app"

---

## Selling it on Gumroad
1. Go to https://gumroad.com and create a free account
2. Create a new product → type: "Digital product"
3. In the description, link to your GitHub Pages URL
4. Buyers pay → get the URL → bookmark or install it
5. Suggested price: $7–$12

Or alternatively, zip this entire folder and sell the zip — buyers host it themselves or just open index.html locally on desktop.

---

## Files in this package
- `index.html` — the full app
- `manifest.json` — PWA configuration
- `sw.js` — service worker (enables offline use)
- `icons/` — app icons for home screen
- `README.md` — this file
