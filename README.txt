# Orbit Pong app package

This package keeps the original Orbit Pong game code and adds installable-web-app files.

## Publish it
1. Create a GitHub repository named `orbit-pong`.
2. Upload every item in this folder to the repository's top level (so `index.html` is at the root).
3. In the repository, open Settings → Pages.
4. Under Build and deployment, choose Deploy from a branch, select `main` and `/ (root)`, then Save.
5. Wait for GitHub Pages to publish the site.

## Install on Android
1. Open the published HTTPS site in Chrome.
2. Open Chrome's ⋮ menu.
3. Tap Install app (or Add to Home screen if that is what Chrome offers).
4. Launch Orbit Pong from the new home-screen icon.

The first visit needs internet access. The service worker caches the game files for later launches.
