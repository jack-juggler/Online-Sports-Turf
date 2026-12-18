# Online Support Turf: frontend

Court booking website for net cricket, football, padel tennis, badminton, volleyball and table tennis.
React 19 + Vite. No backend is needed: by default the app runs on **demo data** stored in the browser.

## Run it

```bash
cd frontend
npm install
npm run dev          # http://localhost:5173
```

Windows PowerShell blocks `npm` scripts on some computers. Either use Command Prompt (cmd), run
`npm.cmd install` and `npm.cmd run dev`, or allow scripts once with
`Set-ExecutionPolicy -Scope CurrentUser -ExecutionPolicy RemoteSigned`.

Other commands: `npm run build` (output in `dist/`), `npm run preview`, `npm test`, `npm run lint`.
Do not open `dist/index.html` by double-clicking; serve the folder (`npm run preview`) instead.

## Demo logins

| Role | Email | Password |
|---|---|---|
| Player | player@example.com | Password123 |
| Venue owner | owner@example.com | Password123 |
| Admin | admin@example.com | ChangeMe123 |

The login page has one-click buttons for these. Everything you book or change is saved in this browser only.
The footer link "Reset demo data" puts the sample venues back.

## What is in it

- Public site: home, find courts (filters), venue page with live slot grid, about, contact, help and FAQ, terms, privacy.
- Accounts: login, register (player or venue owner), forgot password, profile, dashboard.
- Booking: pick hours, 10-minute hold, checkout (Easypaisa, JazzCash or card, sandbox), booking ticket with calendar file, my bookings, cancel with refund rules.
- Owner panel: overview, add and edit venues and courts, bookings.
- Admin panel: overview, approve or reject venues, suspend or reactivate users.

## Brand

Logo files are in `public/brand/` (`logo-mark.svg`, `logo-mark-512.png`, `logo-mark-192.png`,
`logo-lockup.png`, `logo-lockup-on-dark.png`). Colours and type are in `src/styles/tokens.css`:
court blue `#1b3bd0`, deep blue `#0a1550`, cone orange `#ff6a2b` (actions only), Archivo and Figtree fonts.

## Connecting a real backend later

Every screen talks to `src/api/index.js`. Build a backend that follows
[`../docs/FRONTEND_API_CONTRACT.md`](../docs/FRONTEND_API_CONTRACT.md), then create `.env`:

```
VITE_API_MODE=real
VITE_API_URL=/api/v1        # optional, this is the default
```

`src/api/real.js` holds the calls; `src/api/mock/` is the demo data layer and can be deleted afterwards.
Contact details shown on the Contact page are in `src/data/site.js` and are placeholders.

## Not included

Urdu and right-to-left layout, real payments, maps and GPS search, notifications, and the backend.
