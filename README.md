# Chart Viewer

A private, non-commercial tool for viewing, transposing and printing your own chord charts from `irealb://` links.

## Not an official product
This project is not affiliated with, endorsed by or reviewed by iReal Pro or its makers. "iReal Pro" is the name or trademark of its respective owner and is used here only to describe compatibility.

## Not a replacement for iReal Pro
The viewer has no backing tracks, no playback and no editor. If you want to create charts or practice with them, you need the original app.

## Technical note
The `irealb://` format is not publicly documented by its vendor. The viewer decodes it in your browser. It may stop working at any time or display charts incorrectly.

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
