# OsteoMyo 3D — Human Anatomy Atlas

Interactive 3D human anatomy atlas built with Three.js: 206 bones, 92 muscles with origin/insertion vectors, 17 visceral organs, brain and peripheral nervous system, plus a clinical quiz.

**Live site:** https://jackedgudfellow.github.io/osteomyo-3d-anatomy/

## Run locally

This is a static build. Serve the folder with any static server, for example:

```
python3 -m http.server 8000
```

then open http://localhost:8000.

## Changing the site URL

`scripts/set-site-url.py` updates the canonical, Open Graph, robots and sitemap URLs:

```
python3 scripts/set-site-url.py https://your-domain/
```
