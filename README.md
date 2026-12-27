# 3D Portfolio

A ring of glass project cards over a frozen pool on a quiet snow moon. Drag (or use the arrow keys) to spin it, click a card to open it, or use the list of links to go straight to a live demo.

**Live:** https://ivankuper.github.io/portfolio-3d/

![Screenshot](docs/screenshot.jpg)

- One `index.html`, no build step. 3D with [three.js](https://threejs.org/) r170 (WebGL2): one pinned file from a CDN, checked with an integrity hash.
- Everything you see and hear is made in code: the small moving scene on each card, the ice that mirrors them, the wind-carved snow, the mountains, the sky and the planet, the sounds. There are no image, model or audio files.
- The picture: HDR rendering, image-based light, soft shadows, low mist where the lantern throws a beam of colour through every card, ambient occlusion, bloom, depth of field, film-like colour. Nothing is blurred by motion, so the words stay readable while the ring turns.
- The page picks a quality level for the device, measures the real cost of a frame during the opening and sets the picture size to hold 60 frames a second; if frames get slow later it measures again and steps down. `?q=0` to `?q=3` forces a level, `?perf` writes frame numbers to the canvas `data-` attributes.
- The project list is plain HTML links, so the page still works without WebGL or JavaScript, with a keyboard and with a screen reader. The 3D cards are built from that list.
- Works on phones (touch drag) and respects "reduce motion". Sound is off until you press Sound.

To run locally, open `index.html` in a browser (or serve the folder, for example `python3 -m http.server`).
