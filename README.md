# rtslab — unit model galleries

Model-review galleries for **rtslab**, a networked RTS of chunky cartoon robots.
Each unit gets a full turntable (both sides) and animation previews, rendered
from the game's OpenSCAD → Godot model pipeline.

**Live site:** https://theurgistic.github.io/rtslab-galleries/

This repo is **generated** — the pages + WebP images are produced by
`scripts/build-gallery-site.sh` in the (private) rtslab repo. Don't hand-edit;
re-run the script and push.

Each `<unit>/` folder holds the unit's `index.html` plus its WebP stills and
animation clips; the top-level `index.html` is the landing page.
