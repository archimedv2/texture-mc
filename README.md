<p align="center">
  <img src="logo.png" alt="TexMorph MC logo" width="256">
</p>

# TexMorph MC

An offline, single-file **Minecraft texture converter** — open `texture-mc.html` in any browser, no install, no server, no libraries.

## What it does

- **Single texture mode** — turns a blurry or upscaled image (JPEG screenshots, AI art, photos) into a clean pixel-art texture: detects the pixel grid, removes the background, cleans anti-aliasing fringes, reduces the palette, and exports at 16/32/64 px or any size.
- **Sprite sheet mode** — drops in a sprite sheet, detects the layout (gutters or packed sprites), and cuts it into **one PNG file per sprite**, downloadable as a `.zip`. Each sprite can be retouched pixel by pixel (brush, eraser, eyedropper, undo/redo), included or excluded from the export, or reassembled into a cleaned-up sheet.

## Usage

- Double-click `Launch-Texture-MC.bat` (Windows), or just open `texture-mc.html` in a browser.
- Drag & drop, paste (Ctrl+V), or pick an image. Two generated samples are built in ("Try the sample" / "Try a sprite sheet").
- Settings are remembered between sessions.

## Files

| File | Purpose |
|---|---|
| `texture-mc.html` | The entire app (HTML + CSS + JS, self-contained) |
| `Launch-Texture-MC.bat` | Windows launcher |
| `logo.png` | Project logo |

## Notes

- Works fully offline from `file://`; nothing is uploaded anywhere.
- Tested in Chrome. Layout auto-detection assumes same-size sprites on a regular layout — for odd layouts, untick "Detect layout" and enter the number of sprites manually.

## License

[MIT](LICENSE) © 2027 archimedv2
