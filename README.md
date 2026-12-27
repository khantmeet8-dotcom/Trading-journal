# Trade Journal PWA — Version 24

Updates:
- Moved the Stock / Commodity selector to the far-right side of the Trades heading, matching the highlighted area in the supplied screenshot.
- Kept the compact calculator keypad at its previous 48px button height; no extra keypad height added.
- Updated the service-worker cache version so installed copies refresh the new files.

Deploy by replacing the existing GitHub Pages files with all files in this folder. Existing localStorage keys and journal data are preserved.


Version 25: Moved the Stock / Commodity selector to the far-right of the Trades heading and restored 65px keypad buttons to match the supplied reference screenshot. Service-worker cache version bumped to refresh installed copies.


Version 26: Corrected the Stock / Commodity selector placement. It is now an inline flex item on the Trades heading row, aligned to the far right of the word “Trades” (not absolutely positioned over the entry form). Cache version bumped to v26.


Version 27: Restored the Trades heading to normal block layout so its text remains at its original left position. Only the Stock / Commodity selector is absolutely positioned at the far right of that same heading row. Calculator keypad remains 65px. Cache version bumped to v27.


Version 28: Trades label remains at the original left corner; Stock / Commodity selector is aligned at the far-right corner on the exact same heading row using a two-end flex layout. Existing 65px keypad sizing retained. Cache version bumped to v28.


Version 29: Forced the Trades title and Stock / Commodity selector into a single non-wrapping horizontal flex row with high-specificity CSS. Both are vertically centered and kept at opposite ends of the same line. Cache bumped to v29.


Version 30: Added a small 7px vertical gap between the Profit/Loss amount input and the Profit/Loss buttons to prevent visual overlap. Other layout and calculator sizing unchanged. Cache bumped to v30.


Version 31 changes:
- Applied the approved purple trading logo with white border to the PWA app icons and lock screen.
- Added the approved Neon Trading lock-screen styling with PIN keypad and a fingerprint option. Fingerprint authentication uses WebAuthn platform biometrics where supported; PIN remains the fallback.
- Added browser history handling so Android/device Back navigates to the previous in-app section and does not immediately exit from the dashboard.
- Preserved all v30 journal features, data keys, chart intervals, chart detail interactions, selector placement, keypad sizing and spacing.
- Updated service-worker cache to v31.


Version 32: Embedded the approved logo directly in index.html so it cannot break when app-logo.png is not copied beside the page. Added white border to logo, compacted lock-screen spacing, constrained scrolling to the lock panel, and made the PIN check action span the keypad width. Service-worker cache bumped to v32.


Version 33: Rebuilt the lock screen to match the supplied design. All keypad, delete, confirm and fingerprint buttons work, and the PIN circles fill as you type. Journal data and saved PIN are unchanged. Service-worker cache bumped to v33.


Version 34: Easier layout with a four-button bottom menu (Home, Add, History, Reports), settings behind the gear, a new Home screen, a compact Add trade screen, report tabs, purple theme and new app icons. Journal data keys are unchanged. Cache bumped to v34.


Version 35: Logo built into the page so it shows even when index.html is opened on its own. Settings icon changed to a gear. Cache bumped to v35.


Version 36: Removed the logo and Trading Journal title from the screens inside the app. Cache bumped to v36.


Version 37: Added a Text size setting and an eye button to hide amounts. Restored the Trading Journal title text. Cache bumped to v37.


Version 38: Hidden amounts now show as solid bars instead of blur. Cache bumped to v38.


Version 39: Font size is now chosen by number (14, 16, 18, 20). Cache bumped to v39.


Version 40: Added font size 10 and made the Add trade keypad buttons taller. Cache bumped to v40.


Version 41: Smaller profit/loss figure on Home. Cache bumped to v41.


Version 42: Clearer Add trade keypad colours and spacing. Cache bumped to v42.


Version 43: Add trade keypad now uses the same style as the lock screen keypad. Cache bumped to v43.


Version 67: Photo button is a single +, Paste removed, photo icon on History entries, chart row below the note box, R:R hint text removed, swipe between sections. Cache bumped to v67.

Version 68: Leftover fast taps from PIN entry no longer press anything in the app. Cache bumped to v68.

Version 69: Phone Back button closes an open photo. Cache bumped to v69.

Version 70: Add trade screen is sized to fit the phone screen, up to Save Entry. Cache bumped to v70.

Version 71: Add trade screen fits up to the mistake buttons, with larger keypad and text; scroll for note, chart and Save. Cache bumped to v71.

Version 72: Add trade screen ends right after the mistake buttons. Font sizes are now 14 to 18. Cache bumped to v72.

Version 73: Entries show only ticked items; the typed note opens on tap. Cache bumped to v73.

Version 74: Note symbol shows the typed note in place; tapping an entry opens Update Entry; press and hold to select. Cache bumped to v74.

Version 75: Note symbol added to Home recent trades. Cache bumped to v75.

Version 76: Note symbol is now three dots. Cache bumped to v76.

Version 77: Three dots moved to the second line, under the amount. Cache bumped to v77.

Version 74: Note symbol shows the typed note in place; tapping an entry opens Update Entry; press and hold to select. Cache bumped to v74.

Version 75: Note symbol added to Home recent trades. Cache bumped to v75.

Version 76: Note symbol is now three dots. Cache bumped to v76.
