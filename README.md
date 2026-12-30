# PhysLab

A plain HTML/CSS/JavaScript multi-page physics simulation site designed to look like an editorial lab notebook.

## Files
- `index.html` — Home / index
- `purpose.html` — Goals and known approximations
- `simulations.html` — Exoplanet transit, double pendulum (RK4), and 1D quantum barrier (FDTD)
- `notes.html` — Derivations and equations (rendered with KaTeX)
- `about.html` — Project overview and contact section
- `404.html` — Fallback page for GitHub Pages
- `css/style.css` — Shared stylesheet
- `js/` — Individual simulation modules

## Local preview
Extract the zip, open the folder in VS Code, and launch `index.html` with the Live Server extension (or double-click `index.html` in a browser).

## Deploy for free on GitHub Pages
1. Create a public GitHub repository (e.g. `physlab`).
2. Upload the contents of this folder directly to the root of the repository (so `index.html` is at the top level).
3. Go to **Settings -> Pages**, set **Source** to **Deploy from a branch**, pick `main` and `/ (root)`, and click **Save**.
4. Wait ~1–2 minutes and open the live URL GitHub displays at the top of the Pages screen.
