# Skamkraft

Skamkraft is a **static, client-only web app** (a browser UI for the public
[SpaceTraders](https://spacetraders.io) game API). It is plain HTML/CSS/JS using
jQuery + fabric.js and native ES modules. There is **no build step, no bundler,
no package manager, and no automated tests/linters** in this repository.

The app's "backend" is the external public API at `https://api.spacetraders.io/v2`
(configured in `js/skama_code/api/config.js`). No local backend is needed.

## Cursor Cloud specific instructions

### Dependency
- The UI imports a shared library that lives in `js/skama_code/` (gitignored).
  It is cloned from `https://github.com/anulax1225/skama_code` by `setup.bat`
  and by the Cursor update script. Do not commit `js/skama_code/`.

### Running the app (dev)
- Serve the repo **root** over HTTP and open `index.html`. ES modules and the
  jQuery AJAX template loader do not work from `file://`, and asset/template
  paths are absolute (e.g. `/assets/...`), so the server MUST run from the repo
  root, not a subfolder.
- Example: `python3 -m http.server 8000` (from `/workspace`), then open
  `http://localhost:8000/index.html`.
- There are no lint/test/build commands.

### Known upstream blockers (NOT environment issues)
These are pre-existing problems in the published code/API, not setup problems.
Do not "fix" them by inventing files unless that is the actual task.
1. **Missing dependency modules.** Controllers in `js/controllers/` import
   modules that do not exist in the public `skama_code` repo, e.g.
   `js/skama_code/ui/notifications.js`, `js/skama_code/services/index.js`,
   `js/skama_code/ui/status_panel.js`, `js/skama_code/ui/planet_helpers.js`,
   `js/skama_code/ui/client_helpers.js`. `menu_mod.js` (loaded on every screen)
   imports `notifications.js`, so the whole ES-module graph fails and the page
   renders blank. The front-end `main` was developed against a newer, unpublished
   `skama_code`.
2. **SpaceTraders registration changed.** SpaceTraders v2.3.0 now requires an
   account Bearer token to register; the app's anonymous `POST /v2/register`
   returns `{"error":{"code":4103,...}}` ("Missing Bearer token"). The app's
   error handler maps every failure to "Name already took.", which is misleading.
   So the register/login UI cannot complete a session against the current API
   even after the missing modules are supplied.
