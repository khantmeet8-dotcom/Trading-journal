# Trade Journal PWA

## Version 9 update
- Custom P&L keypad with larger number keys.
- Profit or Loss can be selected before or after entering the amount.
- Existing journal storage keys are unchanged; keep the same site URL and browser profile to retain local data.

## Files
- `index.html` — trading journal app
- `manifest.webmanifest` — installable app metadata
- `sw.js` — offline caching service worker
- `icon-192.png` and `icon-512.png` — app icons

## Publish with GitHub Pages
1. Create a GitHub repository, for example `trade-journal`.
2. Upload **all files and folders in this package** to the repository root. Keep all files together in the repository root.
3. Open the repository's **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**.
5. Choose branch `main` and folder `/(root)`, then click **Save**.
6. Wait for the Pages deployment to finish. Open the published URL shown in Settings → Pages.
7. On Android Chrome, open that HTTPS URL, tap the browser menu (⋮), then **Install app** or **Add to Home screen**.

## Important data and privacy notes
- GitHub Pages hosts the app files publicly. Do not upload personal trading records or PINs into the repository.
- Journal entries and PIN are stored in browser storage on the device/browser that uses the app. They are not synced to GitHub or other devices.
- The PIN is a basic access screen, not encryption. It does not securely encrypt journal data.
- Keep using the same published site URL and browser profile to access the same locally stored entries.
- For a new release, replace the app files and update the cache version in `sw.js` (for example `trade-journal-pwa-v9`) so installed copies refresh.
