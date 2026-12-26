# 3D Portfolio

A ring of glass project cards on a quiet snow moon. Drag (or use the arrow keys) to spin it, click a card to open it, or use the list of links to go straight to a live demo.

**Live:** https://ivankuper.github.io/portfolio-3d/

![Screenshot](docs/screenshot.jpg)

- One `index.html`, no build step. 3D with [three.js](https://threejs.org/) r170 (WebGL2): one pinned file from a CDN, checked with an integrity hash.
- Everything you see and hear is made in code: the small scene on each card, the snow, the sky and the planet, the sounds. There are no image, model or audio files.
- The picture: HDR rendering, image-based light, soft shadows, mist with light from the lantern, ambient occlusion, bloom, depth of field, motion blur, film-like colour.
- The page picks a quality level for the device and steps down by itself when frames get slow. `?q=0` to `?q=3` forces a level, `?perf` writes frame numbers to the canvas `data-` attributes.
- The project list is plain HTML links, so the page still works without WebGL or JavaScript, with a keyboard and with a screen reader. The 3D cards are built from that list.
- Works on phones (touch drag) and respects "reduce motion". Sound is off until you press Sound.

To run locally, open `index.html` in a browser (or serve the folder, for example `python3 -m http.server`).
