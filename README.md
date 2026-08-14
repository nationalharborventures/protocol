# PROTOCOL

A self-contained bodybuilding tracker. Runs offline, needs no server, and stores each
user's account + tracking data **only in their device's browser** (`localStorage`).
Nothing is uploaded. Installable as a PWA (Add to Home Screen → launches fullscreen).

## Files
| File | Purpose |
|------|---------|
| `index.html` | The entire app (HTML + CSS + JS in one file). |
| `manifest.webmanifest` | PWA metadata — name, icons, colors, standalone display. |
| `sw.js` | Service worker — caches the app shell for offline launch. |
| `icon-192.png`, `icon-512.png` | App icons (also maskable). |
| `apple-touch-icon.png` | iOS home-screen icon. |
| `favicon.png` | Browser-tab icon. |
| `.nojekyll` | Tells GitHub Pages to serve files as-is. |

## What's functional
Everything on the board is live and saved:
- **Accounts + sessions** — email/phone + passcode, or Google/Apple buttons (all device-local).
- **Supplements & training** — tap to check off.
- **Nutrition** — “Log food” adds calories + protein/carbs/fat to today's totals.
- **Hydration / Sleep / Bodyweight / Mood / Energy** — all loggable.
- **Progress photo** — add from your device (stored locally).
- **Recovery notes** — free-text the coach factors in.
- **Coach** — headline + message + tips generated from your real numbers (offline, no API).
- **Streak / trends / consistency** — computed from your logged history.
- **Automatic day rollover** — a new calendar day snapshots yesterday into your 7-day trends and resets today.

## Per-weekday plans
Each day of the week has its **own** workout, supplement stack, and nutrition goals
(calories, protein, carbs, fat, water). The board automatically loads the right plan for
the current day, and at midnight rollover it swaps to the next day's plan. New accounts
start with a sensible PPL-style week (training days vs. lower-carb rest days) — all fully
editable. Editing e.g. "Monday" changes every Monday going forward; editing the current
day updates today's board live without wiping your logged progress.

## Everything is editable (avatar → Settings)
- **Global:** name · goal weight · accent color · units (kg/lb) · show/hide progress photo
- **Per weekday** (pick the day at the top of "Weekly plan"): calories, protein, carbs,
  fat, water · full supplement stack (add/edit/delete) · workout name + exercises (add/edit/delete)
- **Copy a day's plan to any other day(s)** in one tap
- **Data:** reset today · erase all data · sign out

## Deploy — GitHub Pages
1. Create a new **public** repo on GitHub (e.g. `protocol`).
2. Push these files to it (see commands below).
3. Repo **Settings → Pages → Build and deployment → Source: Deploy from a branch**,
   Branch: `main` / `/ (root)` → **Save**.
4. Wait ~1 min. Your app is live at `https://<username>.github.io/<repo>/`.
5. Open that URL on your phone → **Share → Add to Home Screen**.

> Because it's served over HTTPS, the service worker registers and the app works offline
> and shows a real install prompt.

## Updating later
Edit `index.html`, bump `CACHE = 'protocol-v1'` → `'protocol-v2'` in `sw.js` (so devices
pick up the new version), commit, and push. Pages redeploys automatically.

## Notes / next steps
- Data is **per-device** (no cross-phone sync). Cross-device sync needs a backend (Firebase/Supabase).
- Google/Apple buttons create a **device-local** account, not real federated sign-in
  (that needs a domain + OAuth credentials).
