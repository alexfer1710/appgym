# Gym11

Mobile-first **progressive web app (PWA)** for logging weight-training sessions, browsing your history and getting suggested loads based on your previous workouts. It installs on a phone's home screen, works offline and syncs between devices.

Built with plain HTML, CSS and JavaScript (ES modules). No frameworks and no build step. The only backend is a small API on Cloudflare Pages Functions for cloud backups.

## Features

- **Workout logging.** Record exercises, sets, reps and weight during a session. The active session is saved after every change, and the rest timer uses timestamps so it recovers correctly after the phone screen locks.
- **Suggested loads.** Proposes the weight for each exercise from your most recent logged sets, with separate history per pulley and grip variant, and taking muscle-fatigue flags into account.
- **History.** Calendar and list views of past sessions.
- **Editable exercise catalogue.** Starts from a bundled catalogue with illustrations; you can add and edit exercises.
- **Offline first.** A service worker caches the whole app and its illustrations (about 24 MB on first install). Data lives in IndexedDB on the device.
- **Cross-device sync.** Backups go to Cloudflare Workers KV. Every backup is a new entry (never overwritten), and changes made on different devices are merged record by record, with the most recent edit winning.
- **Import and export.** Export all data as JSON from Settings. The importer shows what it will import before confirming and skips duplicates.
- **Safe updates.** A new version waits until you tap "Update now" and is never applied while a workout is in progress. Updates remove old caches, never your data.

## Install on your phone

1. Open the published HTTPS URL in Safari (iPhone) or Chrome (Android).
2. iPhone: **Share → Add to Home Screen**. Android: **menu → Install app**.
3. Open Gym11 from its icon and wait for **Ready to use offline** in Settings.

## Run locally

```sh
python3 -m http.server 4173
```

Open `http://localhost:4173`. The ES modules and the service worker need HTTP(S), so don't open `index.html` as a file.

To try the cloud sync locally with a simulated KV store:

```sh
npx wrangler@4 pages dev . --kv BACKUPS
```

## Tests

Requires Node.js 20 or later, no packages to install:

```sh
npm test
```

## Deployment

The app is static files plus one API route, so it deploys easily:

- **Cloudflare Pages** (needed for cloud sync): connect the repository, production branch `main`, no framework, empty build command, output directory `.`. Bind a Workers KV namespace as `BACKUPS`.
- **GitHub Pages** (offline app only, without sync): Settings → Pages → *Deploy from a branch* → `main` and `/(root)`. Relative paths let it run under a sub-path such as `/appgym/`.

On every release, bump `VERSION` in `sw.js`, and add any new runtime files to its `FILES` list so the service worker caches them.

## Project structure

```
index.html, styles.css        # Mobile UI, light mode
js/db.js                      # IndexedDB wrapper (stores: exercises, sessions, settings, drafts)
js/model.js                   # Exercise identity, ordering by recent use, weight suggestions
js/app.js                     # Navigation and workout flow
js/cloud.js                   # Profile, sync, restore and sign out
js/transfer.js                # Data validation, import and export
js/icons.js                   # Inline SVG icons
functions/api/[[path]].js     # Cloudflare Pages Functions API (login, backups)
data/catalog.json             # Initial exercise catalogue
assets/                       # Illustrations and icons
manifest.json, sw.js          # Installability and offline support
tests/, tools/                # Automated tests and utilities
```

## Cloud sync API

| Method | Route | Purpose |
|---|---|---|
| `POST` | `/api/login` | Open or create a profile |
| `GET`, `POST` | `/api/profiles/<id>/backups` | List or upload backups |
| `GET` | `/api/profiles/<id>/backups/<date or latest>` | Download a backup |

## Limitations

- **Simple profile login, no passwords.** A profile is identified by a first name plus the initial of the surname. It is meant for personal use among people who trust each other, not for sensitive data. Real authentication would be needed before opening it up.
- **Data stays on the device** unless you sign in; workouts are never sent anywhere without a profile.
- **Changing domain creates separate storage** (a browser limitation). Export before and import after.
- **Persistent storage** is requested from the browser, which decides whether to grant it. Export JSON backups from time to time.

## Credits

Some exercise illustrations come from [RepDB](https://repdb.co); others were contributed as custom images. Line icons are adapted from [Lucide](https://lucide.dev) (ISC license).

## Author

Alex Fernández Pacheco
