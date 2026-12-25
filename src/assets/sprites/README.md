# Jimothy Production Sprites

Live runtime sheets are in `jacketed/` and `non-jacketed/`, with 512 px cells. The renderer loads the sheets listed in `src/renderer/sprite-manifest.json`; packaged apps include only these directories and the application icons.

## Folder structure

```
src/assets/sprites/
  jacketed/       Jimothy wearing the black JIMOTHY zip-up jacket
  non-jacketed/   Natural raccoon: no clothing
```

Both styles provide the same eight animations:

| Animation | File | Frames | Loop |
|---|---|---:|---|
| Idle | `idle.png` | 8 | Yes |
| Walk | `walk-right.png` | 8 | Yes |
| Run | `run-right.png` | 8 | Yes |
| Paw wave | `wave.png` | 8 | No |
| Sit | `sit.png` | 8 | No |
| Sleep | `sleep.png` | 8 | Yes |
| Happy bounce | `celebrate.png` | 8 | No |
| Startled | `jump.png` | 8 | No |

## Sprite format

Every file is a horizontal sprite strip: one row of equally sized 512 × 512 px frames. Jimothy stays in the same relative position in every frame, with feet at the bottom and the body centered horizontally. Strip width is `frameCount × 512`.

Because frames are not trimmed and need no per-frame placement offsets, corresponding frames line up pixel-for-pixel when sliced or scaled. `src/renderer/sprite-manifest.json` is the source of truth for frame counts, playback timings, and looping.

## Source art utilities

The legacy packing scripts use ignored working inputs under `src/assets/sprites/_work/`:

- `npm run pack:sprites` reads `source-images/` by default; override it with `JIMOTHY_SPRITE_IMAGES`.
- `node scripts/pack-redo-walk.js` reads `redo-animation-sheets/` by default; override it with `JIMOTHY_REDO_SHEETS`.

These are authoring utilities, not part of the application build. They may generate intermediate `jimothy_*.png` sheets that are not runtime assets.
