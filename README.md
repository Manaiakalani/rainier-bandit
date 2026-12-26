<p align="center">
  <img src="docs/screenshots/jimothy-drizzle.gif" width="720" alt="Jimothy, a Seattle desktop pet raccoon, walks across a rainy desktop, waves, and talks about coffee and drizzle">
</p>

<p align="center">
  <img src="src/assets/icons/jimothy-1024.png" width="96" alt="Jimothy the raccoon logo">
</p>

<h1 align="center">Jimothy</h1>

<p align="center">
  <strong>Rainier Bandit.</strong> The Emerald City's friendliest taskbar trash panda.<br>
  Seattle desktop pet raccoon for Windows and macOS.
</p>

<p align="center">Windows tray · macOS menu bar · click-through · no accounts</p>

<p align="center">
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-blue" alt="License: MIT" /></a>
  <a href="https://github.com/Manaiakalani/rainier-bandit/actions/workflows/ci.yml"><img src="https://github.com/Manaiakalani/rainier-bandit/actions/workflows/ci.yml/badge.svg" alt="CI workflow" /></a>
  <img src="https://img.shields.io/badge/platform-Windows%20%7C%20macOS-lightgrey" alt="Platforms: Windows and macOS" />
  <a href="https://github.com/Manaiakalani/rainier-bandit/releases/latest"><img src="https://img.shields.io/github/v/release/Manaiakalani/rainier-bandit" alt="Latest release" /></a>
</p>

Jimothy is a free, open source desktop mascot and virtual pet for Windows and macOS, with speech bubbles, a click-through overlay, and no accounts or telemetry. He lives on your taskbar. He breathes, sits, naps, talks, and wanders the bottom of the screen when you let him. Empty pixels fall through to the desktop. The pet window stays unfocused, so the app you were using keeps the keyboard. No dock icon.

## Features

- **Jacket or fur**, in small, medium, or large
- **Idle fidgets, roam, and nap**, plus a click that waves, cheers, or jumps
- **Speech bubbles**, a few surprises, and drag and drop
- **Tray and menu bar** for outfit, size, roam, pace, talk, pause, and nap
- **Settings** for look, movement, personality, and launch at login
- **Installers** for Windows (NSIS) and macOS (DMG), built on each platform

<p align="center">
  <img src="docs/screenshots/settings-playwright.png" width="300" alt="Jimothy settings for the Seattle desktop raccoon companion on Windows and macOS">
</p>

## How he stays put

<p align="center">
  <img src="docs/diagrams/how-jimothy-stays.png" width="720" alt="How Jimothy stays on the desktop: the menu bar and settings talk to the main process, the isolated jimothy bridge reaches the pet overlay, and the overlay draws 512px strips and a speech scrap on the taskbar">
</p>

You click him, or you use the menu bar. Both talk to the main process, which keeps the always-on-top window and his settings file. Closing the card leaves him running. The overlay reaches the main process only through the isolated `jimothy` bridge. From there he plays the 512 px strips, pins a paper scrap of speech over his head, and plants his feet on the taskbar.

The editable drawing is [`docs/diagrams/how-jimothy-stays.excalidraw`](docs/diagrams/how-jimothy-stays.excalidraw).

## Questions

### What is Jimothy?

A Seattle desktop pet raccoon. He sits on the taskbar instead of climbing other windows. This repository is Rainier Bandit.

### Is there a raccoon desktop pet for Windows?

Yes. `npm run dist:win` builds an NSIS installer. The tray icon controls outfit, size, roam, pace, talk, pause, nap, and quit.

### Is there a raccoon desktop pet for Mac?

Yes. On a Mac, `npm run dist:mac` builds a DMG and a zip. He lives in the menu bar, with no Dock icon. Signing is described under Package.

### Is this desktop pet free?

Yes. MIT license. The app has no accounts.

### Will the pet steal clicks or the keyboard?

No. Empty sprite pixels are click-through. The pet window is not focusable, and showing it does not take keyboard focus from the app you were using.

### Can the raccoon start at login?

Yes. Launch at login is in settings.

## Run

Jimothy is a TypeScript Electron app. Node.js 22 or newer.

```bash
npm install
npm test
npm start
```

`npm run dev` is the same build with detached DevTools (`--dev`). `npm run typecheck` and `npm run lint` cover the TypeScript and Biome checks. `npm run verify` runs those, the unit tests, and a full build. `npm run smoke` launches the real app on a display (or `xvfb-run`) and checks that the overlay stays unfocused, draws a sprite, and opens settings.

### Environment variables

| Variable | Used by | Purpose |
| --- | --- | --- |
| `JIMOTHY_USER_DATA` | the app | Keep Jimothy's settings in a different folder instead of the default user-data path |
| `JIMOTHY_SPRITE_IMAGES` | `npm run pack:sprites` | Override the source-image directory for sprite packing |
| `JIMOTHY_REDO_SHEETS` | `node scripts/pack-redo-walk.js` | Override the animation-sheet output directory |
| `APPLE_ID`, `APPLE_APP_SPECIFIC_PASSWORD`, `APPLE_TEAM_ID`, `CSC_LINK`, `CSC_KEY_PASSWORD` | `npm run dist:mac` | Sign and notarize the macOS build (see Package) |

CI (`.github/workflows/ci.yml`) runs the same typecheck, lint, unit tests, and build on every push and pull request, then `xvfb-run -a npm run smoke` and an unpacked `electron-builder --dir` package.

## Package

```bash
npm run dist:win    # NSIS installer, from Windows
npm run dist:mac    # DMG and zip, from macOS
```

macOS builds have to be made on a Mac. The packaged app is an agent (`LSUIElement`): menu bar only, no Dock icon. `npm run pack` builds an unpacked app for the machine you are on. Packaging uses the Electron and electron-builder versions in `package.json`.

The renderer is sandboxed, with context isolation on and Node integration off. Pages load from a `jimothy://local` origin that only serves this app's renderer and sprite files. A strict content security policy blocks inline scripts and remote images. The packaged app turns on Electron fuses that disable `ELECTRON_RUN_AS_NODE`, Node inspect arguments, and extra `file://` privileges.

To sign and notarize a Mac build, set these before `npm run dist:mac`:

- `APPLE_ID`
- `APPLE_APP_SPECIFIC_PASSWORD`
- `APPLE_TEAM_ID`
- `CSC_LINK`, the Developer ID `.p12`
- `CSC_KEY_PASSWORD`

Without those, the DMG still builds. Gatekeeper blocks it until a Developer ID signs it.

## Layout

```
src/main/          Electron main process
src/preload/       Isolated bridge
src/renderer/      Pet overlay and settings
src/shared/        Types, settings, layout math
src/assets/sprites Jacketed and non-jacketed 512 px sheets
scripts/           Build, sprite-packing, screenshot, smoke, and test helpers
docs/              Diagrams, screenshots, and HTML previews
```

Live sheets are 512 by 512 pixel cells: idle, walk, run, wave, sit, sleep, jump, and celebrate. Walk and run play the full 8-pose strip. Only these live sheets and the icons are included in packaged apps.

The legacy sprite-packing scripts read source art from the ignored `src/assets/sprites/_work/` directory (not included in this repository). Set `JIMOTHY_SPRITE_IMAGES` to override the source-image directory for `npm run pack:sprites`, or `JIMOTHY_REDO_SHEETS` to override the animation-sheet directory for `node scripts/pack-redo-walk.js`.

## Known limitations & troubleshooting

- **Unsigned macOS builds are blocked by Gatekeeper.** Without the signing
  variables above, the DMG still builds but macOS refuses to open it until a
  Developer ID signs (and notarizes) it.
- **Build installers on the target platform.** `dist:win` must run on Windows
  and `dist:mac` on a Mac; `npm run pack` produces an unpacked app for the
  machine you are on.
- **The smoke test needs a display.** On a headless Linux box, run it under
  `xvfb-run -a npm run smoke`, the way CI does.
- **Sprite source art is not in the repo.** The packing scripts expect the
  ignored `src/assets/sprites/_work/` directory, so repacking sprites needs
  your own source images.

## Contributing

Issues and pull requests are welcome. Read [AGENTS.md](AGENTS.md) for the architecture and security constraints, run `npm run verify` before opening a PR, and run `npm run smoke` when your change touches the overlay, tray, or settings window. Please report security problems privately as described in [SECURITY.md](SECURITY.md).

## License

MIT — see [LICENSE](LICENSE). Jimothy does not ship game assets, CD keys, or anything that is not his own raccoon.
