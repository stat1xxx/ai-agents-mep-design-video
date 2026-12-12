# MEP Agents Video

A 34-second procedural video (1920×1080, 30 fps) showing six AI agents designing every
engineering system of an 8-storey office building: HVAC, plumbing, electrical, fire
protection, low-voltage, plus a coordinator agent that resolves clashes.

Everything is generated in code. The drawing, the 3D model, the camera moves and the
music track contain no stock footage and no third-party audio.

![2D plan](docs/preview_plan.jpg)
![Above the ceiling](docs/preview_3d.jpg)

> The building and all numbers in the video come from a procedural model made for the
> visualization. They are not a real engineering project.

## Timeline

| Time | Scene |
|---|---|
| 0–10 s | Live 2D CAD drawing: five agents draw their systems in parallel, with real drafting symbols, size tags and named cursors |
| 10–13.5 s | Full sheet with title block and legend; the coordinator marks clashes (red revision clouds) and resolves them (green) |
| 13.5–17.4 s | 2D → 3D: the sheet crossfades into 3D and the systems extrude out of the drawing |
| 17.4–23 s | Fly-through above the ceiling: ducts, pipes, sprinklers, trays, lights, hangers, beams |
| 23–34 s | Floors 2–8 stack up, orbit around the glass building, end card with stats |

## Project layout

```
src/index.html      the whole animation (Three.js + Canvas 2D), exposes grab(t) -> JPEG
scripts/render.py   films the page frame by frame with headless Chrome and pipes it into ffmpeg
scripts/music.py    synthesizes the original soundtrack (numpy/scipy), 110 BPM, A minor
scripts/build.sh    full pipeline: render, music, mux, loudness -14 LUFS, strip metadata
docs/prompt.md      prompts to recreate the video
docs/post.md        post text for X
```

## Requirements

- Node.js (only to install three.js)
- Python 3.10+
- ffmpeg
- Chrome or Chromium (Playwright's bundled Chromium also works)

## Build

```bash
npm install
pip install -r requirements.txt
python -m playwright install chromium   # skip if you point CHROME at an installed browser

bash scripts/build.sh                   # -> out/video.mp4
```

Optional environment variables:

- `CHROME=/path/to/chrome` uses an installed browser instead of Playwright's Chromium
- `PORT=8765` sets the port of the local static server used while rendering

Rendering runs on the CPU (SwiftShader WebGL), so no GPU is needed. On 2 CPU cores
the full build takes about 6–7 minutes.

## Previewing single frames

```bash
python scripts/render.py stills 5,12,20,31 out/stills
```

The page is deterministic: `grab(t)` always renders the same frame for the same time `t`.

## Customizing

Edit `src/index.html`:

- **Timeline:** the `T_*` constants and `DUR`
- **2D camera path:** the `CK` keyframes (`[time, centerX, centerZ, pixelsPerMeter]`)
- **Systems layout:** the HVAC, PLUMBING, ELECTRICAL, FIRE and LOW VOLTAGE generator blocks
- **Colors and agent names:** the `AG` array
- **End card text and stats:** `finalCard()`

If you change scene times, update `T_3D`, `T_FLY`, `T_STACK` and `T_CARD` in
`scripts/music.py` so the music accents still land on the cuts, and update the split
point in `scripts/build.sh`.
