# Abihani Express Website

Static site for share-link fallbacks. Deployed at **abihaniexpress.com.ng**.

## Structure
- `/` — landing page (download link)
- `/reel/{id}` — opens the app or offers download
- `/profile/{id}` — opens the app or offers download

## Deploy on Vercel
1. Push this folder to `github.com/Abihaniisa/AbihaniExpress`
2. In Vercel: New Project → import repo → root directory = `website` → deploy
3. Vercel → Domains → add `abihaniexpress.com.ng` + follow DNS instructions

## After deploy — test
- `https://abihaniexpress.com.ng/` → landing
- `https://abihaniexpress.com.ng/reel/<real-reel-id>` → tries app, falls back to download
- `https://abihaniexpress.com.ng/profile/<real-user-id>` → tries app, falls back to download

## Updating the APK link
If the GitHub Release filename changes, update the `href` inside each `index.html`.
