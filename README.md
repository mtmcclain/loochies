# Loochies

Lemmings-style puzzle as a mobile-first PWA (iPhone Safari → Share → Add to Home Screen).

Play: https://mtmcclain.github.io/loochies/?v=15

## What’s in the game
- Brunette pixel-girl Loochies from `assets/loochies-art.png`
- Jobs: Walker (default), Blocker, Builder, Digger, Basher, Floater
- Five hand-authored levels (one skill each, then mix via Next/Levels)
- Floor-level EXIT, fatal pits/high falls (floaters survive)
- Optional sounds in `assets/sounds/` (silent if a file is missing)

## Controls
1. Tap a job button, then tap a Loochie.
2. **Restart** retries the level. **Next** / **Levels** cycle 1–5.

## Levels
1. **Blocker** — pit on the right; turn them back to EXIT on the left
2. **Floater** — high ledge; float the drop to the door on the low floor
3. **Builder** — floor gap; build a bridge at floor height
4. **Basher** — brick wall; bash through to EXIT
5. **Digger** — dirt mound; dig a shaft down, then walk to EXIT

## Run locally
1. From the repo root: `python3 -m http.server 8000` or `npx serve .`
2. Open the local URL in a browser.
3. iPhone: Safari → Share → Add to Home Screen.

## Tech
Static HTML/Canvas, integer scaling, no build step. PWA: `manifest.webmanifest` + `sw.js`.
