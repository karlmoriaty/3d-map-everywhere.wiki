# Assets & Licensing

## Code licence

The web source is **MIT licensed**, copyright © 2026 karlmoriaty. See `LICENSE` at the repository root; it is copied to `dist/LICENSE.txt` on build.

Runtime assets and third-party materials follow their own terms and are not all covered by MIT.

## Third-party asset inventory

### Atlantis Resort

| Asset | Source / licence |
| :--- | :--- |
| Protagonist, seahorse, spiral motorcycle, clownfish | Based on GPT-generated images, modelled in 3D with codex |
| Protagonist run animation | Mixamo (Adobe) |
| Rendering libraries | Three.js (MIT), three-mesh-bvh (MIT), Draco (Apache 2.0) |

### Konoha Night Festival

| Asset | Source / licence |
| :--- | :--- |
| Sets, models, textures, screenshots | From the author's Konoha Village project |
| Characters and franchise marks | Rights belong to the original holder, Masashi Kishimoto; this is a fan project |
| Some ground / building / bark base textures | Poly Haven, CC0 |
| Some material textures | Generated with codex AI |
| Run animation | Mixamo |
| Rendering libraries | Three.js, Draco |

### Ordinary Alley

| Asset | Source / licence |
| :--- | :--- |
| Street and building footprints | OpenStreetMap snapshot, © OpenStreetMap contributors, ODbL |
| 20 real-world photographs | Wikimedia Commons, CC BY-SA; authors and sources in `public/data/photos.json` |
| Supplementary TopoExport footprints | Overture Buildings 2026, not field-surveyed |

Photographs are only resized and JPEG-compressed; previews are container crops. The photographs are **not** covered by the code's MIT licence.

### Procedurally generated parts

The following maps generate geometry, textures, shaders, and audio in code, with no external asset files:

- Neon After Hours: all geometry / textures / glyphs / audio, raw WebGL 2
- Chongqing 8D Rain Box: geometry, Canvas2D textures, GLSL shaders, PMREM environment maps, WebAudio audio
- Kyoto Street: all Canvas2D textures, no external images
- Naruto Uzumaki House: voxel models, textures, particles all generated in code
- Merry Christmas: audio synthesised live with Web Audio; 3D toys generated with GPT-image then simplified and WebP-compressed with `@gltf-transform`

## Original work and boundaries

- Ordinary Alley is **stylised modelling**, not a photographic panorama or survey-grade reconstruction; approximate coordinates are marked "indicative position" and the dashed route shows visiting order, not walking directions.
- Kyoto Street's store name, signage copy, posters, packaging, and bottle labels are **entirely invented** and do not reference real brands. Object dimensions are tuned for composition and readability, not measured.
- Great Miracle's timeline follows published milestones with indicative interpolation; ornament is a summarised reconstruction. "Full plan" is a design vision, not a completion promise.
- Cologne Cathedral follows official dimensions, but the surrounding blocks are an artistic environment design.

Full details live in `ASSETS.md`, `LICENSE`, and each map's README in the repository.

**Back to**: [Wiki Home](Home) · [Map Guide](Map-Guide)
