# Architecture

## Build pipeline

The root script `scripts/build.mjs` collects ten independent projects into one static site:

1. **Scan** every valid slug directory under `maps/` (regex `^[a-z0-9]+(?:-[a-z0-9]+)*$`).
2. **Read and validate** each `map.json`: required fields, date format, views array, image filenames, and actual image existence.
3. **Build each map** by running `npm run build` **inside its own directory**. It deliberately does not use `npm --workspace`, because FAT32 drives cannot create workspace symlinks.
4. **Stage the output**: map build → `dist/play/<slug>/`; declared cover and scene images → `dist/media/<slug>/`.
5. **Render the gallery**: `site/index.html` template + `renderGallery()` inject the chapter list → `dist/index.html`.
6. **Publish atomically**: rename the old `dist` to a backup, rename the new output into place, and roll back on failure.

Output structure:

```
dist/
├── index.html            gallery home (chapters generated from map.json)
├── play/
│   ├── atlantis-resort/  each map's build output
│   └── ...
├── media/
│   ├── atlantis-resort/  that map's declared cover and scene images
│   └── ...
├── LICENSE.txt
└── assets/               gallery's own assets
```

## map.json contract

Every map must provide one. Fields and validation rules:

| Field | Type | Meaning |
| :--- | :--- | :--- |
| `title` | string | English name, e.g. `Atlantis Resort` |
| `name` | string | Short display name in Chinese (required by the manifest contract) |
| `summary` | string | One-line description |
| `added` | `YYYY-MM-DD` | Date added; determines gallery order (ascending) |
| `cover` | string | Cover filename, must be a local `png/jpg/webp` |
| `views` | array | At least one; each has `label` / `file` / `alt` |

Validation failures throw and abort the build. See `maps/atlantis-resort/map.json` in the source for a complete example.

**Filename rules**: `cover` and `views[].file` must match `^[a-z0-9-]+\.(png|jpe?g|webp)$` and the files must exist under `images/`. Relative paths are not allowed.

## Dependency matrix

| Map | Build dependencies | Notes |
| :--- | :--- | :--- |
| Kyoto Street | three, vite | TS source, 102 asset modules |
| Chongqing 8D Rain Box | three, typescript, vite, vite-plugin-singlefile | Offline single file |
| Naruto Uzumaki House | *no package dependencies* | Node built-ins; `three-r160.min.js` is a repo file |
| Merry Christmas | three, spark, gltf-transform, meshoptimizer, sharp, playwright-core, vite | Most dependencies |
| Atlantis Resort | three, three-mesh-bvh, vite | |
| Konoha Night Festival | three, vite | |
| Ordinary Alley | three, vite | |
| Cologne / Great Miracle / Neon After Hours | *none* | Single-file HTML, Three.js inlined |

CI (`pages.yml`) explicitly runs `npm install` for only three maps: `kyoto-street`, `ordinary-alley`, and `myhometown-chongqing`. Other dependencies come from their own `npm run build` or the root `npm ci`.

## Rendering families

**Three.js based (9)**

- Standard WebGLRenderer: Atlantis Resort, Konoha Night Festival, Kyoto Street, Cologne Cathedral, Great Miracle, Naruto Uzumaki House, Ordinary Alley
- Gaussian splatting: Merry Christmas (SparkJS, `woobles.spz`)
- Inlined single file: Cologne Cathedral, Great Miracle, Naruto Uzumaki House

**Raw WebGL 2 (1)**

- Neon After Hours: no library at all; geometry, textures, glyphs, and audio generated in code. Runs offline from a single HTML file.

**Post-processing**: UnrealBloom (Merry Christmas, Cologne), a custom toon core (Kyoto Street), deck reflections (Merry Christmas).

## Procedural generation strategy

The portfolio minimises external assets through:

- **Canvas2D textures**: all of Kyoto Street's textures; Chongqing's paving and stone
- **GLSL shaders**: raindrop ripples, wet surfaces, water, neon reflections
- **Web Audio synthesis**: Merry Christmas interaction sounds; Chongqing's rain and pentatonic melody (zero audio files)
- **Code modelling**: Naruto's voxels, Neon After Hours' street, Cologne's stone detail

Real assets are limited to: Gaussian splat models, Draco-compressed characters, OSM geodata, and Wikimedia photographs. See [Assets & Licensing](Assets-Licensing).

## Zero-external-dependency constraint

Verified on 2026-12-06: all ten maps make **zero external requests**.

| Category | Status |
| :--- | :--- |
| jsDelivr / unpkg / CDN | 0 |
| Google Fonts | 0 (system font stacks instead) |
| Online map tiles | 0 (OSM data shipped with the site) |
| External images / audio | 0 (local or procedural) |

The two single-file cathedrals used to depend on a CDN; Three.js and the required addons are now bundled into an IIFE and inlined. See the [FAQ](FAQ).

## Known engineering trade-offs

**Cross-chunk tree-shaking**: when a library lands in a separate chunk, Rollup's side-effect analysis cannot see reads of instance properties from another chunk and may delete assignments in the library's constructor. Merry Christmas therefore disables `manualChunks` and ships one 3.5 MB chunk. See the [FAQ](FAQ).

**FAT32 and workspaces**: the root build script intentionally avoids `npm --workspace` and runs `npm run build` per directory for compatibility with filesystems that cannot create symlinks.

**Back to**: [Wiki Home](Home) · [Map Guide](Map-Guide) · [Development](Development)
