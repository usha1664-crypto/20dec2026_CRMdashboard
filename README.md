# AI Business Management Dashboard

A local-first, responsive dashboard built with HTML5, CSS3, vanilla JavaScript, Chart.js and LocalStorage.

## Run locally
1. Extract the ZIP.
2. Open `index.html` in Chrome, Edge, Firefox or Safari.
3. For a local web server (recommended), open a terminal in this folder and run:
   - Python: `python -m http.server 8000`
   - Then visit `http://localhost:8000`.

Chart.js is loaded from jsDelivr, so charts require an internet connection. The rest of the app and its LocalStorage data run in the browser.

## Deploy with GitHub Pages
1. Create or open a GitHub repository.
2. Upload `index.html`, `style.css`, and `script.js` to the repository root (same folder).
3. Commit and push the files.
4. Open **Settings → Pages** in the repository.
5. Under **Build and deployment**, choose **Deploy from a branch**.
6. Select branch `main` and folder `/ (root)`, then Save.
7. Wait for the Pages deployment and open the URL shown in the Pages section.

Important: `index.html` must be in the published root, and the filename must be lowercase exactly as shown.

## Data and limitations
- Data is saved in the current browser's LocalStorage, not synced between devices or users.
- Clearing browser data can remove records. Use Settings → Export backup (JSON) to save a backup.
- This first version uses demo data and has no authentication or server-side database.
- Currency display defaults to INR. Change it in Settings.
- Chart.js is loaded from a free CDN.

## Extending later
The `Store` object in `script.js` isolates data loading and saving. Replace its `load()` and `save()` methods with Supabase or Firebase calls when adding authentication and cloud persistence. Add server-side authorization and validation before using this for sensitive or production financial records.
