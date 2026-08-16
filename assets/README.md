# Assets

| File | Size | Mark | Used by |
| --- | --- | --- | --- |
| `ocean-mark.svg` | 76×76 | `#002231` | `interface.composerIcon` |
| `ocean-mark-dark.svg` | 76×76 | `#C1D3D8` | source for `logo-dark.png` |
| `logo.png` | 192×192 | `#002231` on transparent | `interface.logo` (light UI) |
| `logo-dark.png` | 192×192 | `#C1D3D8` on transparent | `interface.logoDark` (dark UI) |
| `app-icon.png` | 1024×1024 | `#C1D3D8` on `#002231` | store icon, opaque |

PNGs are rendered from the SVGs with the mark at 70% of the canvas, matching the padding ratio
of the reference plugins in `openai/plugins`. To regenerate after a brand change:

```bash
magick -background none ocean-mark.svg      -resize 134x134 -gravity center -extent 192x192   logo.png
magick -background none ocean-mark-dark.svg -resize 134x134 -gravity center -extent 192x192   logo-dark.png
magick -background '#002231' ocean-mark-dark.svg -resize 716x716 -gravity center -extent 1024x1024 app-icon.png
```

Screenshots go here too and get listed in `interface.screenshots`; the array is empty until then.
