# Goon Log — GitHub Pages package

## Deploy to GitHub Pages
1. Create a GitHub repository (or open the repository you want to use).
2. Upload **all files in this folder** to the repository's publishing root (the same folder as `index.html`).
3. In GitHub, open **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**.
5. Select your branch (usually `main`) and folder `/ (root)`, then save.
6. Wait for GitHub Pages to publish, then open the URL GitHub provides.

## Install on iPhone
1. Open the published HTTPS URL in **Safari** (not an in-app browser).
2. Tap **Share** → **Add to Home Screen**.
3. Confirm the name and tap **Add**.

The manifest and icons support installation metadata; the Apple touch icon is included separately for iOS.

## Data and privacy
- Session data is stored in the browser's `localStorage` on that device.
- It does **not** sync to GitHub, another phone, or another browser.
- Clearing Safari website data, using private browsing, or removing site data can erase the journal.
- Use **export as JSON** on the Stats page to make a backup. Keep exported backups somewhere private.
- GitHub Pages serves the site publicly to anyone with the URL unless you configure repository/site access separately. Do not enter information you would not want stored on that device or accessible to someone who can use it.

## Notes
- The app is static HTML/CSS/JavaScript; it does not require a server or build step.
- `sw.js` caches the app shell for offline use after the first successful visit. Updates may take a reload after a new deployment.
- Browser storage is best-effort, not a guaranteed archival backup.

## Wardrobe update
Add your own clothes and tags first. Wardrobe and challenge data are stored separately from session logs in localStorage. Replace all deployed files, including wardrobe.js and sw.js. Optional forfeits may be ignored.

## V3
Adds optional weighted activity wheels and tasks. All new data uses activities-v3 in localStorage. Results can be skipped. Replace all files on the same site to retain existing data.

## V3.1
Selectable tags, color multipacks, duplicate warnings, and updated categories. Existing legacy categories are retained when in use; renamed categories migrate automatically.

## V3.2
Category browser, search, filters, sorting, grid/list, grouped variants, favorites, bulk laundry and deletion, statistics and wardrobe navigation. Existing storage key retained.

## V3.3 journal preview
New live journal, optional activity logging, outfit snapshots, recovery and separate archive. Legacy records remain separate. Automatic task scheduling, consequence rules, templates and advanced statistics are not implemented in this preview.

## V3.3.1
Currently Wearing uses a separate local storage key. Select actual inventory items; temporary journal descriptions stay local to the session. Existing saved outfit selections are not automatically treated as worn. Activity menus are grouped. Prior preview limitations remain.

V3.3.2: Eight management destinations, optional visible-session scheduling, rule counters and shared activity history/statistics. Rules offer dismissible forfeits only. Browser testing outstanding.

## V3.4 Toy Record
Adds local equipment inventory, manual session records, noise filtering, charge and cleaning history, and JSON export. No automatic equipment-use instructions. Browser testing outstanding.

## V3.5 preview
Unified template library, search/type filters, name/weight sorting, manual draws, testing and live draw integration. Existing saved entries migrate on first access. Supports clothing and numeric variables for neutral organization/journaling. No automatic equipment-use instructions. Legacy pages retained for compatibility. Browser testing outstanding.
