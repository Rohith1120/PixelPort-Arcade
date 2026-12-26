# PixelPort Arcade

A responsive browser arcade with 14 original games, cinematic artwork, scores and favorites, real-time 3D rendering in eight games, and a software Canvas fallback.

## Run locally

Open `index.html` in a modern web browser, or start a local static server:

```bash
python -m http.server 8000
```

Visit http://localhost:8000. There are no npm dependencies or backend services required.

## Files

- `index.html` – arcade interface
- `games.js` – game logic, puzzles and controls
- `premium.js` – 3D renderer and upgraded games
- `premium.css` – visual styling
- `assets/` – game artwork and environment textures

## Hosting

Upload all files in this folder (including the assets directory) to the root of a GitHub repository. For a public repository, you can enable GitHub Pages from Settings → Pages and select the main branch and root folder. Repository visibility and hosting are your choice.
