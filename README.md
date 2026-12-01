# Clearlabel food scanner

A barcode food scanner PWA: 0–100 health score with breakdown, additive risk ratings, dietary preference checks, better alternatives, Supermarket mode (scan several, live ranking + explanation), side-by-side compare, history and saved items.

## Deploy (GitHub + Vercel)
1. Create a repo, add `index.html`, `manifest.json`, `icon.svg`, `sw.js`.
2. Import the repo in Vercel → Framework preset "Other" → Deploy. No build step.
3. Open the Vercel URL on your phone → Share → Add to Home Screen.

Camera scanning needs HTTPS (Vercel provides it). Android Chrome uses the built-in BarcodeDetector; iPhone Safari loads ZXing automatically.

## Data
Products come from Open Food Facts (free, no key, ODbL licence — keep the attribution). Scores are computed in the browser: 60% nutrition (Nutri-Score points), 30% additives (tiered list in `ADD`), 10% organic. Any high-risk additive caps the score at 49. Edit `ADD` to change additive ratings.
