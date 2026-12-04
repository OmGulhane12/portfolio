# Om Gulhane – Portfolio
Static site (HTML/CSS/JS, no build step).

## Before deploying (3 things)
1. Resume is included at `assets/Om_Gulhane_Resume.pdf` (home address removed).
2. Contact form: create a free key at https://web3forms.com (enter gulhaneom466@gmail.com) and replace `YOUR_WEB3FORMS_ACCESS_KEY` in `index.html`.
3. In the `PROJ` array in `index.html`, set each project's `gh` to its exact repo URL; add `live` only if deployed.

## Run locally
`npx serve .`  (or open index.html)

## Deploy on Vercel
- Push this folder to a GitHub repo, then vercel.com → Add New Project → import it → Framework: **Other** → Deploy.
- Or: `npm i -g vercel && vercel --prod` inside this folder.
