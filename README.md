# Resonance / Motion Study
Independent design reconstruction inspired by [Orchestrated](https://orchestrated.nl/). Not affiliated with the original studio. Original procedural artwork and synthesized audio.

## Run locally
Node 20+. No dependencies. Run `npm run dev` and open http://127.0.0.1:3000. Run `npm test` to validate module syntax, content and local assets.

## Architecture
- public/world.js: WebGL2 terrain, dust and scroll camera, resolution cap, fallback.
- public/audio.js: user-initiated ambient audio.
- public/projects.js: six original studies.
- public/app.js: accessible dialog, timed showreel, gallery, scroll reveals.
- public/style.css: responsive layout and reduced-motion styles.

## Deployment
Vercel: import repository (Other framework; public output). GitHub Pages: Settings > Pages > Source > GitHub Actions, then run Deploy Pages workflow. The site uses relative asset URLs to support subpaths.

## Limitations
This is an independently styled approximation rather than a pixel-identical clone; original client videos, fonts and brand assets are not included. Hardware WebGL and visual regression need browser testing.
