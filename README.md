# Business Security Log

An installable, offline-capable app for on-site business security operations — patrol checkpoints, incident reports, visitor sign-in/out, and shift handovers.

## Features
- **Patrol Log** — log checkpoints with timestamp, notes, and optional photo
- **Incident Report** — location, severity (Low/Medium/High), people involved, description, photo evidence
- **Visitor Log** — sign visitors in with purpose and host, sign them out with one tap; shows who's still on-site
- **Shift Handover** — outgoing staff logs a summary, pending issues, and who they're handing over to
- **PIN Lock** — optional 4–8 digit PIN (hashed, not stored in plain text) gates the whole app
- **Export All Logs (CSV)** — pulls every log type into one spreadsheet file

## Data notes
- Everything is stored only on this device's browser storage — clearing browsing data erases all logs. Export to CSV regularly if you need a permanent record.
- The PIN lock protects the app screen; it's the same lightweight approach used in the Naira Calculator app, not full encryption. For genuinely sensitive digital security needs (passwords, 2FA), see the separate Security Toolkit app instead.
- Photos are stored as part of each log entry — a large number of photo-heavy entries will use more storage. No hard limit is enforced beyond your device's browser storage capacity.

## Files
- `index.html` — the app
- `manifest.json`, `sw.js` — PWA install + offline support
- `icon.svg`, `icon-192.png`, `icon-512.png` — app icons

## Deploy
Create a new GitHub repo, upload these 7 files, enable GitHub Pages (Settings → Pages → Deploy from branch → main → root).
