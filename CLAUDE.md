# Workout app: notes for Claude

A personal workout PWA. Plain HTML, CSS and JS modules. No build step, no dependencies.

## Layout
- `index.html`, `css/app.css`: shell and styles
- `js/app.js`: all views, routing (hash routes) and UI logic
- `js/data.js`: built-in exercises, routines and HIIT presets
- `js/store.js`: localStorage persistence (history, settings, active workout, custom routines, custom exercises), JSON export/import
- `js/timer.js`, `js/sound.js`: countdown, beeps, vibration, wake lock
- `sw.js`: offline cache
- `img/`: exercise photos (free-exercise-db), fetched with `tools/fetch_images.py`

## Conventions
- All user data lives in the browser's localStorage only. Any new stored data must be included in `exportJSON`/`importJSON` in `store.js`.
- After changing any app file, bump `SHELL` in `sw.js` so installed copies refresh.
- Custom exercises (`custom: true`) have no photos. Use the placeholder, and don't add them to the image cache.
- Use `esc()` when putting user text into HTML.

## Run and test
- `python3 -m http.server 8000`, then open http://localhost:8000
- Playwright/Chromium is available for headless checks. There is no test suite.

## Workflow
- Work on a branch and open a PR. Don't push to `main` directly.
- Hosting: GitHub Pages deploys `main` at https://stevenclaw694-coder.github.io/workout---app/
- A merge doesn't always start a Pages build. If the site is stale, a new commit to `main` (even a trivial README edit) starts one. Check the Actions tab.
- Cloud sessions can't reach the Pages API or the live site. The user checks the deploy on their phone.
- Keep `Project_status.md` up to date at the end of each piece of work.
