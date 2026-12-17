# Batch Scaler improvements

## Why
A batch calculator that can be trusted during real prep at the bar (assumed, not yet confirmed).

## To do
Problems found by reading the code:
- [x] Loading a saved recipe restores the scale mode and bottle settings, not just the drink count.
- [x] "Finished bottles" mode fills exactly the requested volume, with no overfill.
- [x] Deleting a recipe, or saving over an existing name, asks first.
- [x] Unsaved work survives a page reload.
- [x] A missing bottle size is flagged instead of showing 0 bottles and 0 cost.

New features:
- [x] "Dilution %" field, default 0. Shows the water to add and counts it in total volume and bottle fill.
- [x] Prep sheet button: a clean list of amounts to print or copy.
- [x] Backup: Export saves a file and Import reads one, replacing the text box.

## Constraints
- Stays a single `index.html` with no installs.
- Previously saved recipes and backups keep working.
- Nothing is pushed to the live GitHub Pages site without approval.

## Approaches
- Improve the existing file (chosen): small changes, nothing new to set up.
- Rebuild with a framework: adds setup without helping any item above.

## Open question
Are batches served straight from the bottle, or still stirred or shaken with ice to order?
