<p align="center">
  <img src="logo.png" alt="TexMorph MC logo" width="256">
</p>

# TexMorph MC

An offline, single-file **Minecraft texture converter** — open `texture-mc.html` in any browser, no install, no server, no libraries.

## What it does

- **Single texture mode** — turns a blurry or upscaled image (JPEG screenshots, AI art, photos) into a clean pixel-art texture: detects the pixel grid, removes the background, cleans anti-aliasing fringes, reduces the palette, and exports at 16/32/64 px or any size.
- **Sprite sheet mode** — drops in a sprite sheet, detects the layout (gutters or packed sprites), and cuts it into **one PNG file per sprite**, downloadable as a `.zip`. Each sprite can be retouched pixel by pixel (brush, eraser, eyedropper, undo/redo), included or excluded from the export, or reassembled into a cleaned-up sheet.
- **Cube block mode** (new) — loads a green-screen **cube template** (the classic 6-face layout: 4 side faces in a row, top above, bottom below) and extracts each face as its own texture. Faces are named `up / down / north / east / south / west`, ready to plug into a Minecraft block model. Works even when faces touch without gutters; exports all 6 as a `.zip`, as a rebuilt template, or one by one — each face stays retouchable pixel by pixel.

## Usage

- Double-click `Launch-Texture-MC.bat` (Windows), or just open `texture-mc.html` in a browser.
- Drag & drop, paste (Ctrl+V), or pick an image. Three generated samples are built in ("Try the sample" / "Try a sprite sheet" / "Try a block template").
- Settings are remembered between sessions.

## Files

| File | Purpose |
|---|---|
| `texture-mc.html` | The entire app (HTML + CSS + JS, self-contained) |
| `index.html` | Same app, for GitHub Pages |
| `Launch-Texture-MC.bat` | Windows launcher |
| `logo.png` | Project logo |

## Notes

- Works fully offline from `file://`; nothing is uploaded anywhere.
- Tested in Chrome. Layout auto-detection assumes same-size sprites on a regular layout — for odd layouts, untick "Detect layout" and enter the number of sprites manually.
- In cube block mode, if the template's faces are soft AI art (no clean pixel grid), faces are extracted at full resolution — pick an output resolution (16–64 px) to downscale, or set a cell size under Grid.

## License

[MIT](LICENSE) © 2027 archimedv2
