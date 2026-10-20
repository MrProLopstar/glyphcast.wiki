# Encoding

`glc encode <video...> [options]`; `glc help encode` lists everything. The useful ones:

| Option | What it does | Cost |
|---|---|---|
| `--cols 180` | grid width; height follows the video | grows with cells |
| `--cols 120,180` | several grids for quality switching | one file per grid |
| `--detail` | keeps the 2×4 dot pattern of sharp cells: text and thin lines | about +50% |
| `--shades` | with `--detail`: exact edges between two strong colors | +50–130% |
| `--embed` | Opus sound inside the `.gcast` | sound bitrate |
| `--poster` | writes `<name>.jpg` | — |
| `--threshold 3` | how much a cell may change before it is resent | higher = smaller, blockier |
| `--fps 24` | frame rate | linear |

## Rough sizes (one minute, 24 fps, picture only)

| Grid | plain | `--detail` |
|---|---|---|
| 120 columns | ~0.3 MB | ~0.5 MB |
| 180 columns | ~0.5 MB | ~1.0 MB |

Size depends on the grid and motion, not on the source resolution. Cartoons and screen recordings compress best, film grain and confetti worst.

## Tips

- 180 columns with `--detail` looks good full screen; 120 is fine for an embed.
- For the hub, `glc publish movie.mp4 --title "Name"` makes three grids with sound and uploads them (after `glc login`).
- Black bars are cropped automatically; `--no-crop` keeps them.
