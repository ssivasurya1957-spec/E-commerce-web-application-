# NovaCart — GitHub Pages

This repository is arranged to deploy with GitHub Pages' **Deploy from a branch** setting: choose `main` and `/(root)`. The root `index.html` and its `css/`, `js/`, and `images/` folders are the static site. Push the project contents to the repository root and GitHub Pages will serve the site at the repository URL.

## Important: backend features

GitHub Pages serves static files only. It cannot run `server.js` or PostgreSQL. Sign-in, product loading, cart, checkout, orders, and admin tools require the Express API and a persistent PostgreSQL database hosted separately.

Before publishing, set `window.NOVACART_API_BASE` in both `js/config.js` and `public/js/config.js` to the HTTPS origin of your separately hosted API. Configure that API to allow requests from your GitHub Pages origin. Do not put database credentials or server secrets in these browser files.

## Run the complete app locally

```bash
npm install
npm start
```

Open <http://localhost:4000> to use the full app with the bundled local database option.
