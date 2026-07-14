# Fish Diary — Landing site

Static, single-file marketing site for the Fish Diary Android app (angler's diary: catches, trips, bait catalogue, species guide, stats). Deep-water nautical palette, lantern-lit cards on a moody navy background.

## Structure

- `index.html` — the entire site (inline styles, no external CSS/JS/CDN, no store links)
- `logo.png` — brand mark used in the nav and footer
- `package.json` — runs `serve` on `$PORT` (default 3000)
- `railway.json` — Railway deploy config (NIXPACKS)

## Run locally

```bash
npm install
npm start
```

Then open http://localhost:3000
