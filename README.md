# Shelf – product catalog (installable app)
Static site, no build step. Put two images in an `image/` folder:
- `icon.png` – a real PNG, square, 512x512 or larger (app icon, favicon, home-screen icon)
- `logo.png` – your brand logo (logo.jpg also works)

Push to GitHub, import the repo in Vercel (Framework: Other). Must be served over HTTPS (Vercel is).
Install: Android/desktop Chrome & Edge show an Install button in the app; iPhone/iPad: Safari > Share > Add to Home Screen.
Products are stored on the device (IndexedDB). On iPhone the installed app has its own storage, so use Settings > Export / Import backup to move data.
After changing files, bump `V` in `sw.js` (e.g. shelf-v8).
