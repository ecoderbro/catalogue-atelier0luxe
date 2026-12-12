# Shelf – product catalog
Static site, no build step. Put two images in `image/`:
- `icon.jpg` – square app icon + favicon (512x512 recommended)
- `logo.jpg` – your brand logo (shown on the home page and header)

Push to GitHub, import the repo in Vercel (Framework: Other). Open once online; after that it works offline and can be installed.
Products are stored on the device (IndexedDB). Use Settings > Export backup regularly.
After changing files, bump `V` in `sw.js` (e.g. shelf-v2).
