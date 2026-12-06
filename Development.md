# Development

## Requirements

- **Node.js 22.12+** (CI pins 22; Kyoto Street's Vite 7 needs a recent version)
- npm comes with Node
- No Rust, no global build tools

## Common commands

From the repository root:

```bash
npm ci          # install root dependencies
npm run dev     # build + start the preview (address printed in the terminal)
npm run build   # full build, output to dist/
npm run preview # preview only
```

Develop a single map:

```bash
cd maps/atlantis-resort
npm install
npm run dev
```

Every map is an independent project with its own `package.json`. Some maps (Cologne Cathedral, Great Miracle, Neon After Hours) are pure single files — double-click `index.html`, no build needed.

## Per-map build behaviour

| Map | `npm run build` output | Notes |
| :--- | :--- | :--- |
| Chongqing 8D Rain Box | `dist/index.html` + `dist-wall/index.html` | The latter is the offline single file |
| Naruto Uzumaki House | `preview.html` (single file) | Built from `shell.html` + `core.ts` and friends |
| Kyoto Street | `dist/` (Vite) | Unminified by default; publish with `npx vite build --minify` |
| Cologne / Great Miracle / Neon After Hours | no build step | Source is the artifact |

> Naruto's `preview.html` is a **build artifact** — do not edit it directly. Template changes belong in `shell.html`.

## Verification tools

Several maps ship deep verification harnesses worth reading when writing a new one.

**Naruto Uzumaki House — collision audit**

```bash
cd maps/narutouzumaki-house
node audit-ramen.cjs
```

OBB + SAT separating-axis tests over a 480.3-second cycle (1,921 sample points), checking 240 moving meshes against 433 static obstacles for interpenetration, mutual collision, and out-of-bounds. Results go to `collision-report.json`.

**Kyoto Street — 39 headless scripts** (`tools/`)

```bash
npm run check            # import + build every module; verify export contracts and finite geometry
npm run check:boot       # headless boot: built, loading layer removed, no pageerror
node tools/shoot.mjs --views=hero,store,interior   # fixed-camera captures
node tools/perf.mjs      # 8 s of real dragging; interactive fps and draw calls
node tools/flicker.mjs   # frame-to-frame luminance difference; flicker verdict
node tools/weather-check.mjs  # press real keys through every weather state and assert
node tools/img-diff.mjs  # pixel comparison against a fixed baseline
```

`npm run check` runs in Node (`HAS_DOM === false`) and executes no canvas code, so a `ReferenceError` in the browser can silently remove an asset while every check stays green. That is why `check:placed` reconciles the placement table against actual scene assets.

**Merry Christmas — local run**

```bash
cd maps/merry-christmas-miss-ranran
npm run dev     # http://127.0.0.1:5173
npm run build
```

## Adding a map

1. Create a lowercase directory under `maps/` (letters, digits, hyphens only).
2. Add buildable web source and runtime assets.
3. Add `package.json` and `map.json`; `npm run build` must produce `dist/index.html` using **relative asset paths** (`base: './'`).
4. Put cover and scene images in `images/`, with filenames matching `^[a-z0-9-]+\.(png|jpe?g|webp)$`.
5. Run `npm run build` at the root — the gallery, chapters, and play path are generated automatically.

The `map.json` field contract lives in [Architecture](Architecture).

## Cross-platform notes

**Windows and safe-delete**: `npm run build` may fail at cleanup with a `node-safe-delete-shim` trash error (exit 1), leaving a stale `dist`. Work around it:

- Stop any preview service holding port 4173 (Windows locks the directory, causing `EPERM: rename dist`).
- Move `maps/*/dist` and `.portfolio-build-*` into a temp folder, then rebuild.
- CI runs on Ubuntu and is unaffected.

**FAT32 drives**: the root build script deliberately avoids `npm --workspace` because that filesystem cannot create symlinks; it runs `npm run build` inside each map instead.

**Case-insensitive filesystems**: renaming a directory's case on Windows takes two steps (rename to a temporary name, then to the target); a direct `Move-Item` fails with "parameter error".

## Debugging advice

- **Verifying "zero external dependencies"**: headless browsers must use `--disable-extensions`, or extension traffic is mistaken for page traffic. Inspect `importmap`, `@import`, and `new URL()` too — grepping `src=` alone is not enough.
- **Works locally, breaks online**: compare local and production chunk layouts. Different chunk layouts mean different bundler behaviour; see the [FAQ](FAQ).
- **CDN cache**: GitHub Pages sends `Cache-Control: max-age=600`. If you see stale content, bust it with a query string or wait ten minutes before suspecting the code.

**Back to**: [Wiki Home](Home) · [Architecture](Architecture) · [Deployment](Deployment)
