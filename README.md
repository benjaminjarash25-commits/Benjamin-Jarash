# LEVEL UP — Android home-screen app

## What it does
- Daily habit checklist with editable, addable and deletable habits.
- Separate completion checklist for each date in 2027.
- Gym, finance, learning, career and journal logs.
- Goals editor.
- Local autosave in the browser and JSON backup/restore.
- Installable PWA when hosted on an HTTPS website.

## Important storage note
This version saves data in the browser on the device using localStorage. It does not automatically sync to the cloud or between phones. Do not clear browser/site data unless you have exported a backup. Use **Backup → Download backup** regularly.

## Make it installable on Android
The app must be hosted at an HTTPS address for service workers and installation to work.

An easy option is GitHub Pages:
1. Sign in or create a GitHub account.
2. Create a new public repository, for example `life-os-2027`.
3. Upload all files from this folder to the repository root.
4. In repository Settings → Pages, choose deploy from branch `main` and folder `/ (root)`.
5. Wait for GitHub Pages to publish the site. It will provide an HTTPS URL.
6. Open that URL in Chrome on your Android phone.
7. Tap Chrome menu ⋮ → **Install app** or **Add to Home screen**.
8. Open LEVEL UP from the new home-screen icon.

## Files
- `index.html`: app and interface
- `manifest.json`: installable app details
- `sw.js`: offline app shell
- `icon-192.png`, `icon-512.png`: app icons

## Year
The app is set up for calendar year 2027. Habit records and logs validate dates within 2027.


Branding update: LEVEL UP app name and supplied Toji-inspired artwork are used for the PWA icons. The existing localStorage key `lifeos-2027-v1` is intentionally unchanged so existing browser data remains readable. Export a backup before replacing hosted files.
