# Béjaïa Weather — Website + installable app

This package keeps the existing weather dashboard and adds Progressive Web App (PWA) support.

## Test on your computer

1. Install Python 3 if needed.
2. Open a terminal in this folder.
3. Run: `python -m http.server 8000`
4. Visit `http://localhost:8000` in Chrome or Edge.

Do not open `index.html` directly with `file://`: service workers require HTTPS or localhost.

## Publish as a website

Upload the **contents** of this folder to any static web host that serves HTTPS (for example GitHub Pages, Cloudflare Pages, or Netlify). Keep `index.html`, `manifest.webmanifest`, `service-worker.js`, and the `icons` folder together at the same site path.

## Install on Android

Open the HTTPS website in Chrome. Use the Install app prompt/button if shown, or Chrome menu → Install app / Add to Home screen.

## Install on iPhone

Open the HTTPS website in Safari → Share → Add to Home Screen. iOS may not show the same in-page install prompt as Android.

## Offline behaviour

The service worker caches the app shell so the interface can reopen after a successful visit. Live forecasts, air quality, marine data, map styles/tiles, charts from the CDN, and RainViewer radar still need an internet connection. The app does not pretend to have fresh weather while offline.

## Later Google Play release

Once the hosted PWA is stable, it can be packaged for Android (for example as a Trusted Web Activity) and prepared for Play Console review. That is a separate publishing step and may require developer registration and store assets.


LANGUAGES
---------
The dashboard supports English, French, and Arabic. The language selector is in the top bar. The selected language is saved in the browser and Arabic automatically switches the page to right-to-left layout.

The initial language follows the browser language when it is French or Arabic; otherwise English is used. Visitors can change it at any time.
