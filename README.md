# VYAS VIVAHA – Vyas & Deeksha

Wedding welcome page. Shows a welcome screen for 4 seconds, then opens the venue on Google Maps.

Single static file (`index.html`): no build step, works on GitHub Pages as is.

## Publish on GitHub Pages
1. Create a new public repository (e.g. `vyas-vivaha`).
2. Upload `index.html`, `.nojekyll` and `README.md` to the repository root.
3. Go to **Settings → Pages**.
4. Under **Build and deployment**, set Source to **Deploy from a branch**, Branch **main**, folder **/ (root)**, then Save.
5. After about a minute the site is live at `https://<your-username>.github.io/vyas-vivaha/`.

## Edit
- Venue link: search for `maps.app.goo.gl` in `index.html` (it appears twice).
- Fonts load from Google Fonts, so the page needs an internet connection.
