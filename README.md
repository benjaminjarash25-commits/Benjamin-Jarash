# LIFE OS 2027 — Android home-screen app

This package keeps the existing LIFE OS 2027 app name, manifest, app icons, and core modules. It adds the GHOST assistant section to the app.

## Files
- `index.html` — LIFE OS app with GHOST assistant integrated
- `manifest.json` — existing app name and install details
- `sw.js` — service worker with a refreshed cache version for the GHOST update
- `icon-192.png` — existing app icon
- `icon-512.png` — existing app icon
- `README.md` — this guide

## Upload to GitHub Pages
Upload these six files directly into the repository root (not inside an extra folder). Keep the filenames exactly as shown. If GitHub asks whether to replace existing files, replace all six with this package.

## Important: preserve existing data
The app keeps the existing local storage key (`lifeos-2027-v1`), so data in the same browser profile should remain available. Before replacing files, use the app's Backup section to download a JSON backup. Do not clear browser/site data.

## GHOST capabilities
GHOST includes local commands, progress analysis, suggestions, speech input where supported, and optional spoken replies. Open-ended AI chat requires connecting a secure backend endpoint. Do not put an API key in `index.html` or share it publicly.

## Install
Host the files over HTTPS using GitHub Pages, then open the site in Chrome on Android and choose Install app / Add to Home screen.
