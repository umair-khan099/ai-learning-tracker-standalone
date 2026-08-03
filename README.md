# AI Engineering Learning Tracker — Standalone

A local, installable version of the tracker. Progress persists in your
browser's `localStorage` (per-browser, per-device — it will not sync
across machines).

## Run it locally

```bash
npm install
npm run dev
```

Then open the URL Vite prints (usually `http://localhost:5173`).

## Build for deployment

```bash
npm run build
```

This outputs a static site to `dist/`. Deploy that folder to Vercel,
Netlify, GitHub Pages, or any static host.

## Notes

- All data (progress, notes, bookmarks, theme, streak history) is stored
  under the `localStorage` key `ai-tracker-state-v1`. Clearing your
  browser's site data will erase it — use the in-app **Export JSON**
  button regularly if you want a backup.
- The **Ask AI** popup opens ChatGPT, Claude, Perplexity, Gemini, Grok,
  Mistral, DeepSeek, and Google Search in new tabs with a generated
  deep-dive prompt for whatever topic you clicked.
