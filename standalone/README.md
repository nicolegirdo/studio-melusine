# Standalone portfolio (single HTML page)

`index.html` is a self-contained version of Studio Melusiné (EN/RU, project galleries, mobile layout) that runs without a build step. Images and video are in `_blob/` and referenced by relative paths, so the folder can be opened from any static host or a local server, e.g. `python3 -m http.server -d standalone`.

It is separate from the React/Vite app in `src/` and is not part of the Vite build.
