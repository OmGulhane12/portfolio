# Om Gulhane – Portfolio
Static site (HTML/CSS/JS, no build step).

## Before deploying
1. Resume: `assets/Om_Gulhane_Resume.pdf` (home address removed).
2. Contact form: create a free key at https://web3forms.com (enter gulhaneom466@gmail.com) and replace `YOUR_WEB3FORMS_ACCESS_KEY` in `index.html`.
3. In the `PROJ` array in `index.html`, set each project's `gh` to its exact repo URL; add `live` only if deployed.
4. **Replace `https://omgulhaneportofilo.vercel.app` with your real site address** in `index.html`, `sitemap.xml` and `robots.txt` (find and replace across all three).

## Get found on Google
1. Deploy, then open https://search.google.com/search-console and add your site as a URL-prefix property. The verification meta tag is already in `index.html`.
2. Sitemaps → submit `sitemap.xml`.
3. URL Inspection → paste your home URL → Request indexing.
4. Indexing takes a few days. Check with a search for `site:your-site.vercel.app`.
5. Link to the site from your GitHub profile, LinkedIn and resume. Those links help it rank for "Om Gulhane".

## Interactive extras
- Press Ctrl K (⌘ K on Mac) for the command menu: jump to sections or projects, switch theme, copy email, download resume.

## Run locally
`npx serve .`  (or open index.html)

## Deploy on Vercel
- Push this folder to a GitHub repo, then vercel.com → Add New Project → import it → Framework: **Other** → Deploy.
- Or: `npm i -g vercel && vercel --prod` inside this folder.
