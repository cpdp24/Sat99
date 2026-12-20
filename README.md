# SET99

Vite + React + Tailwind. Deploys to GitHub Pages automatically.

## One-time setup
1. Paste your SET99 code into `src/App.jsx` (no other file needs editing).
2. Create a GitHub repo and push these files to the `main` branch.
3. Repo -> Settings -> Pages -> Source: **GitHub Actions**.
4. Every push to `main` now builds and deploys the site. No config changes needed, whatever the repo name.

## Run locally
```
npm install
npm run dev
```
