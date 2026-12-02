# Rasid · Shop Billing

Offline billing and GST invoices for small shops. Plain HTML, CSS and JavaScript, with no backend and no build step.

## Files
- `index.html`: the whole app
- `manifest.json`: makes it installable
- `sw.js`: service worker for offline use (caches the app, the PDF and QR libraries, and the fonts)
- `icon-192.png`, `icon-512.png`, `icon-maskable-512.png`, `apple-touch-icon.png`: app icons

## Deploy on Vercel
1. Put this folder in a Git repo (or drag it into the Vercel dashboard).
2. Framework preset: **Other**. No build command. Output directory: the folder root.
3. Open the site once while online. After that it works fully offline.

## Install on a phone
- **Android (Chrome):** open the site, then tap ⋮ → *Install app* (or *Add to Home screen*).
- **iPhone (Safari):** open the site, tap Share → *Add to Home Screen*.

## Data
Everything is stored in the browser on that device (IndexedDB). Use **Settings → Backup now** every week and keep the file safe; **Restore** loads it on any phone.

## Backups
- **Automatic (Chrome/Edge on computers, Chrome on Android):** Settings → *Choose backup folder*. After every change the app writes `rasid-data.json` (latest data) to that folder, and once a day it keeps a dated copy `Rasid-backup-YYYY-MM-DD.json` (last 30 days). If the browser asks again for permission, a banner on Home has an *Allow access* button.
- **iPhone / Safari:** folders are not supported, so Home shows a daily reminder; *Back up now* saves the file through the share sheet.
- **Getting data back:** on a fresh or cleared device the setup screen shows *Restore from backup*. Pick `rasid-data.json` or any dated backup file. (Also in Settings → Restore.)
