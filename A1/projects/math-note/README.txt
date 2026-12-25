MathNote Studio — Installable PWA Package
========================================

Files included:
- index.html (main high-contrast glassy app)
- manifest.webmanifest (app name, colors, standalone mode, icons)
- sw.js (service worker for offline caching)
- icons/ (192x192, 512x512, maskable PNG & SVG icons)

How to install:
1. Quick local test: unzip, open a terminal in this folder, and run:
     python3 -m http.server 8080
   Open http://localhost:8080 in Chrome or Edge, then click "Install" in the header or address bar.
2. Phone & everywhere install: upload this folder to any HTTPS static host (GitHub Pages, Netlify, Cloudflare Pages, or Vercel), open the URL on Android Chrome or iOS Safari, and tap "Install App" / "Add to Home Screen".
