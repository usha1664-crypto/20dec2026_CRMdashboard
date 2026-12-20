# Deploy AI Business Hub to Vercel

## Option 1 — Deploy with the Vercel website
1. Extract this ZIP on your computer.
2. Sign in to https://vercel.com/.
3. From the Vercel dashboard, choose **Add New → Project**.
4. Import the GitHub repository containing these files, or use Vercel's supported deployment workflow to upload/deploy the project.
5. Keep the project framework preset as **Other**.
6. Leave the build command and output directory empty; this is a static HTML/CSS/JavaScript site.
7. Click **Deploy**.
8. Open the deployment URL shown by Vercel.

## Option 2 — Deploy using Vercel CLI
1. Install Node.js from https://nodejs.org/ if it is not already installed.
2. Open a terminal in the extracted project folder.
3. Install the Vercel CLI:
   `npm install -g vercel`
4. Sign in:
   `vercel login`
5. Deploy a preview:
   `vercel`
6. Deploy to production:
   `vercel --prod`

## Project structure
The project root contains:
- `index.html` — dashboard page
- `style.css` — responsive styling
- `script.js` — dashboard functionality and LocalStorage persistence
- `vercel.json` — Vercel configuration

## Notes
- No build step or paid API is required.
- Chart.js is loaded from jsDelivr, so charts need an internet connection.
- Records are stored in the browser's LocalStorage. They are not shared between browsers or devices.
- This is a frontend-only first version; add Supabase or Firebase for cloud database, authentication and multi-user access.
