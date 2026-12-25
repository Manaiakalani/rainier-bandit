# AGENTS.md

## What this is

Rainier Bandit / Jimothy: a Seattle desktop pet raccoon for Windows (tray, NSIS) and macOS (menu bar, DMG/zip) built as a TypeScript Electron app. Node >= 22. Renderer is sandboxed with context isolation, no Node integration; the pet overlay window is click-through on empty pixels and never takes focus.

## Commands

```bash
npm install
npm test           # builds main/preload/settings, then node --test scripts/test.cjs
npm start          # full build, then electron .
npm run dev        # build + electron . --dev (detached DevTools)
npm run typecheck  # tsc --noEmit -p tsconfig.typecheck.json
npm run lint       # biome lint src scripts
npm run verify     # typecheck + lint + test + build (run before pushing)
npm run smoke      # build + launch real app and verify overlay/sprite/settings
```

Packaging: `npm run dist:win` (NSIS, must run on Windows), `npm run dist:mac` (DMG+zip, must run on a Mac), `npm run pack` (unpacked app for current OS), `npm run build` (tsc main + esbuild preload/renderer/settings + copy renderer). Sprite tools: `generate:sprite-manifest`, `pack:sprites`, `pack-redo-walk.js`.

`npm run smoke` needs a display; headless Linux: `xvfb-run -a npm run smoke` (CI sets `ELECTRON_EXTRA_ARGS=--no-sandbox`).

## CI / Deploy

`.github/workflows/ci.yml` (push/PR, Node 22): typecheck, lint, test, build, `xvfb-run -a npm run smoke`, then unpacked `electron-builder --dir`. Releases are built locally per platform (no deploy workflow).

## Architecture & pitfalls

- `src/main/` Electron main process (window, tray/menu, settings file), `src/preload/` the isolated `jimothy` bridge, `src/renderer/` pet overlay + settings, `src/shared/` types/settings/layout math. The overlay reaches main only through the `jimothy` bridge.
- Security is intentional: pages load from the `jimothy://local` origin (serves only this app's renderer + sprite files), strict CSP blocking inline scripts and remote images, and Electron fuses disabling `ELECTRON_RUN_AS_NODE`, inspect args, and extra `file://` privileges. Don't weaken these or add remote content.
- **Sprites**: live sheets are 512×512 cells (idle, walk, run, wave, sit, sleep, jump, celebrate). Only the live sheets under `src/assets/sprites/jacketed|non-jacketed/*.png` and `src/assets/icons/**` are packaged (see `build.files` in `package.json`). Source art in the git-ignored `src/assets/sprites/_work/` is **not in the repo** — repacking needs `JIMOTHY_SPRITE_IMAGES` (and `JIMOTHY_REDO_SHEETS` for `pack-redo-walk.js`).
- Signing/notarization for macOS uses `APPLE_ID`, `APPLE_APP_SPECIFIC_PASSWORD`, `APPLE_TEAM_ID`, `CSC_LINK`, `CSC_KEY_PASSWORD` — env only, never commit them. Without them the DMG builds but Gatekeeper blocks it.
- `JIMOTHY_USER_DATA` overrides the settings directory (useful for isolated testing). Packaged app is an agent (`LSUIElement`), no Dock icon.
- Committed `dist/`, `release/`, `build/` artifacts should not be edited by hand; regenerate with the scripts above.
