# StudyHub PWA folder

This folder contains the current StudyHub HTML website packaged as a Progressive Web App (PWA).

## Files

- `index.html` — the current StudyHub website.
- `manifest.webmanifest` — app name, icon and display settings.
- `sw.js` — service worker for caching the main app shell and same-origin files.
- `icons/` — Android/PWA and Apple home-screen icons.

## Publish free with GitHub Pages

1. Extract the ZIP file.
2. Create a GitHub repository. GitHub Pages on the free plan normally requires a public repository.
3. Upload **the contents of this folder** (not the outer folder itself) to the repository root. `index.html` must be at the root.
4. Open repository **Settings → Pages**.
5. Choose **Deploy from a branch**, select `main` and `/(root)`, then save.
6. Wait for GitHub Pages to publish the site and open the HTTPS URL it provides.
7. On Android Chrome, open the URL, tap the menu, then choose **Install app** or **Add to Home screen**. On iPhone Safari, use **Share → Add to Home Screen**.

## Test locally

A service worker will not register from a `file://` URL. The site must be served over HTTPS or localhost. For a quick local test, run a local web server from this folder, for example:

```bash
python -m http.server 8000
```

Then open `http://localhost:8000` in Chrome.

## Offline notes

The service worker caches the core StudyHub page and app icons. Some features still need internet, including remote AI services (if connected later), external PDF/Excel parser libraries, remote links, payment processing, shared accounts and online leaderboards. Visit the pages while online before expecting their same-origin assets to be available offline.

## Important before public launch

- This PWA packaging does not create a secure backend. Browser-local progress/trials are not account-secure and do not sync between devices.
- Do not upload private student information, passwords, payment details or examination content you do not have permission to distribute. A public GitHub repository exposes its source files.
- Keep third-party libraries and external links reviewed and updated.
- This is an installable website, not a Play Store/App Store binary.
