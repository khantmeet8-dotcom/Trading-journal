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
