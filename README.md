# Chart Viewer

A private, non-commercial tool for viewing, transposing and printing your own chord charts from `irealb://` links.
In the viewer, choose sharp or flat enharmonic spelling for transposed chords with the ♯/♭ control.

## Not an official product
This project is not affiliated with, endorsed by or reviewed by iReal Pro or its makers. "iReal Pro" is the name or trademark of its respective owner and is used here only to describe compatibility.

## Not a replacement for iReal Pro
The viewer has no backing tracks or playback. It includes a basic and advanced chart editor, but it is not a replacement for practicing with the original app.

## Technical note
The `irealb://` format is not publicly documented by its vendor. The viewer decodes it in your browser. It may stop working at any time or display charts incorrectly.

## Chart library and database files
The **Library** stores chart lists and charts in the browser's IndexedDB storage for this site. This storage is local to the browser and site origin; it is not synchronized between devices. Use **Export database** to download a `.cvdb` backup and **Import database** to restore it. Importing a `.cvdb` replaces the library currently stored in that browser, after confirmation.

A `.cvdb` file is UTF-8 JSON with `format: "chartviewer-database"`, `version: 1`, and a `collections` array. Each collection has an `id`, `name`, and `charts` array; each chart entry has an `id` and a `song` object using the viewer's existing chart data fields. The Library can also import the existing `.chart` song-list format into the selected chart list. A playlist's **Playlist** panel can save selected songs or all songs to a chosen chart list.

The sidebar keeps search and favorites visible above the chart list; sorting by title, composer/artist, style, or date added and optional composer/artist or style filters are grouped under **Sort & filter**. Charts can be marked as favorites. Favorite status and date added are stored as optional chart-entry fields in `.cvdb` backups; older version 1 backups without these fields remain supported.

Use **Save to library** for browser-local storage, **Export .chart** to share or edit chart files, and **Back up library (.cvdb)** to back up all chart lists. The library stays open as a sidebar on the left while the start page, viewer, or editor appears on the right (above it on narrow screens). **Random** opens a chart from the currently displayed list for practice.

## Content
- The project does not provide songs or chart collections.
- If you paste a link, you are responsible for making sure you may use and share its content.
- Rights to compositions, titles and arrangements remain with their respective owners.
- Pasted links are processed and stored only in your browser.

## Use
Free of charge, without ads and without any warranty. Use at your own risk.

## Deploy to GitHub Pages
The static site lives in `web/`; `web/index.html` is its entry point. The Pages workflow uploads this directory directly, so no Jekyll build or dependencies are needed.

In the repository, open **Settings → Pages → Build and deployment**, set **Source** to **GitHub Actions**, and save. Push to `main` (or run **Deploy to GitHub Pages** from the **Actions** tab) to publish. The site URL will be `https://tfnbrgr.github.io/chart-viewer/`.

The repository must use the `main` branch in the workflow trigger above. If the default branch changes, update that trigger to match.

## Contact
Rights holders with concerns can reach Tim Neuberger at: **mail@timneuberger.de**. Concerns will be reviewed promptly, and justified requests may result in affected content or the project being taken offline.
