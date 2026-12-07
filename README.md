# FreeCell

A FreeCell card game that installs on a phone's home screen and plays offline.

## Put it online (GitHub Pages)
1. Create a new public repository on GitHub, e.g. `freecell`.
2. Add file → Upload files, and upload all the files in this folder (there are no subfolders).
3. Settings → Pages → Source: "Deploy from a branch", branch `main`, folder `/ (root)` → Save.
4. After a minute the game is at `https://<your-username>.github.io/freecell/`.

## Install on Android
Open that address in Chrome (with a signal), tap ⋮ → **Install app** (or **Add to Home screen**).
After the first open it works with no connection.

## Updating
Upload a new `index.html`. The phone picks it up next time the game is opened with a signal.
If you change `sw.js`, also bump `CACHE = 'freecell-v1'` to `v2` etc.

Court cards: SVG-cards by David Bellot and Huub de Beer, LGPL-2.1.
