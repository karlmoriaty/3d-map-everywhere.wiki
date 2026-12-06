# 3D Map Portfolio · Wiki

Ten walkable 3D scenes that run directly in the browser. Click a link and you're inside — no downloads, no installs.

- **Live site**: [karlmoriaty.github.io/3d-map-everywhere](https://karlmoriaty.github.io/3d-map-everywhere/)
- **Source repository**: [karlmoriaty/3d-map-everywhere](https://github.com/karlmoriaty/3d-map-everywhere)
- **Current version**: v0.3.3

> This Wiki documents what the README does not: per-map dossiers, the build pipeline, manifest fields, deployment details, and failure post-mortems. For a quick start, read the repository's top-level README.

## Contents

| Page | What it covers |
| :--- | :--- |
| **[Live Site](Live-Site)** | **Jump to the portfolio gallery** |
| **[Documentation Site](Documentation-Site)** | **Jump to the VitePress documentation** |
| [Map Guide](Map-Guide) | All ten maps: controls, techniques, and asset provenance |
| [Architecture](Architecture) | Build pipeline, `map.json` contract, dependency matrix, rendering families |
| [Development](Development) | Local setup, commands, verification tools, cross-platform notes |
| [Deployment](Deployment) | GitHub Pages workflow, Tencent Cloud mirror, CDN cache, profile cards |
| [Assets & Licensing](Assets-Licensing) | Third-party assets, licence terms, original-work declarations |
| [FAQ](FAQ) | Browser requirements, offline use, load times, mobile support |

## The project in 30 seconds

**What it is**: A static portfolio of 3D scenes. Each map is an independent project; the root build script collects them into a single site.

**Technical base**: Nine maps use Three.js; one (Neon After Hours) is written from scratch in raw WebGL 2. Geometry, textures, shaders, and audio are generated procedurally wherever possible to avoid external assets.

**Three hard constraints**:

1. **Fully static** — no backend, no database. The build output runs on any static host.
2. **Zero external dependencies** — no CDN, no Google Fonts, no online map tiles. The two single-file cathedrals even embed Three.js itself.
3. **Independently deployable** — every map opens on its own and also works as a chapter of the portfolio.

## Quick start

```bash
npm ci
npm run dev
```

Requires Node.js 22.12+. See the [Development](Development) page for detailed commands and per-map development.

## The build pipeline at a glance

```
maps/<slug>/map.json  ──┐
maps/<slug>/src/*     ──┼─→ npm run build per map → dist/
maps/<slug>/images/*  ──┘                         │
                                                  ├─→ play/<slug>/   the scene
site/index.html + renderGallery ──────────────────┼─→ media/<slug>/   cover images
                                                  └─→ index.html     gallery home
```

See [Architecture](Architecture) for the full story.
