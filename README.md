# সহজ নাগরিক সেবা — Shoroj Nagorik Seba

An accessible, **voice-first** citizen-services Progressive Web App (PWA) for Bangladesh.
Built as a single static site — no build step, no framework, no backend.

Designed for the people most often left out of digital services: the elderly,
rural residents, people with disabilities, and people with limited reading skills.

## Accessibility features
- **Talks back** — taps are read aloud in Bangla (Web Speech API).
- **Live captions** — every spoken phrase also shows as on-screen text, so it still
  works on phones that have no Bangla voice, and for deaf users.
- **Adjustable text size** (A− / A / A+) and a **high-contrast dark mode**.
- **Big touch targets**, colour + icon coding, and very short flows (home → service → action).
- **Emergency confirm** so 999 is never dialled by accident.
- **Works offline** after the first visit (service worker), for low-connectivity areas.
- **Installable** to the home screen as an app.

## Files
| File | Purpose |
|------|---------|
| `index.html` | The entire app (HTML + CSS + JS inline) |
| `manifest.webmanifest` | PWA metadata (name, icons, colours) |
| `sw.js` | Service worker — offline caching |
| `icon-*.png`, `apple-touch-icon.png`, `favicon-32.png` | App icons |
| `vercel.json` | Clean URLs + correct headers for `sw.js` and the manifest |

## Deploy to Vercel

### Option A — drag & drop (no tools)
1. Go to https://vercel.com/new
2. Drag this whole folder onto the page (or zip it and upload).
3. Framework preset: **Other**. Build command: *(leave empty)*. Output dir: *(leave empty / `.`)*.
4. Click **Deploy**. Done.

### Option B — Vercel CLI
```bash
npm i -g vercel      # once
cd sns               # this folder
vercel               # preview deploy
vercel --prod        # production deploy
```

### Option C — Git
Push this folder to a GitHub repo and **Import Project** on Vercel.
No settings needed; it deploys as a static site.

## Notes
- It is a static site, so Vercel needs **no build command** and **no install command**.
- Spoken audio depends on the device having a Bangla text-to-speech voice; where one
  isn't installed, the on-screen captions cover the same information.
- The helpline numbers (999, 333, 16263, 109) are well-known Bangladeshi public lines —
  verify them before any real-world rollout.
