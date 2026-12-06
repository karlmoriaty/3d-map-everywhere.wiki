# Map Guide

A dossier for each of the ten maps: how to play, which keys do what, technical highlights, and asset provenance. Ordered by date added.

Common controls: most maps support **left-drag to orbit / scroll to zoom / right-drag to pan**, with one-finger rotate and two-finger pinch on touch devices. The tables below list only map-specific controls.

---

## 🎄 Merry Christmas

- **Added**: 2026-12-04　**slug**: `merry-christmas-miss-ranran`
- [Play](https://karlmoriaty.github.io/3d-map-everywhere/play/merry-christmas-miss-ranran/) · [Tencent Cloud mirror](https://merry-christmas-godfather-d5gue4af7d05465c7.webapps.tcloudbase.com/) · [Source](https://github.com/karlmoriaty/3d-map-everywhere/tree/main/maps/merry-christmas-miss-ranran)

A Christmas night aboard a space-station observation deck. A glowing Earth fills the porthole; inside are a decorated tree, six gift boxes you can open, and a record player that never stops.

![Christmas cabin](https://karlmoriaty.github.io/3d-map-everywhere/media/merry-christmas-miss-ranran/cockpit.jpg)

**Map-specific controls**

| Key | Action |
| :--- | :--- |
| `V` | Fly out through the window and orbit the ship and Moon in 360° |
| `G` | Toggle zero-gravity float for the whole cabin |
| `E` | Engineering wireframe + point-cloud x-ray mode |
| `H` | Hide all HUD elements (recording mode) |
| `C` | Crouch / stand |
| `F` | Lock the crosshair and enter free-roam FPS (`Esc` to exit) |
| `WASD` | Cabin roaming / deep-space flight; hold `Shift` to accelerate |

There are also two directed camera tours, one in 9:16 and one in 16:9.

**Technical notes**: Three.js 0.180 + SparkJS 3D Gaussian splatting + Web Audio synthesis. Box 1 contains a real Gaussian Splatting model (`woobles.spz`); the other five contain optimised `.glb` designer toys. Three.js and all dependencies are **inlined into a single file** — no CDN.

> ⚠️ This map once failed to boot because the bundler removed `Reflector`'s camera property as dead code. See the [FAQ](FAQ).

---

## 🏙 Chongqing 8D Rain Box

- **Added**: 2026-12-05　**slug**: `myhometown-chongqing`
- [Play](https://karlmoriaty.github.io/3d-map-everywhere/play/myhometown-chongqing/) · [Source](https://github.com/karlmoriaty/3d-map-everywhere/tree/main/maps/myhometown-chongqing)

A 1:150 museum-grade cross-section of Chongqing. Underground: a subway through the mountain and a 1969 air-raid-shelter hotpot cave. At street level: bluestone steps, stilt houses, and yellow taxis. Overhead: the Liziba monorail through a building and the Yangtze cableway.

![Chongqing diorama](https://karlmoriaty.github.io/3d-map-everywhere/media/myhometown-chongqing/cover.jpg)

**Map-specific controls**

| Key | Action |
| :--- | :--- |
| `1` / `2` / `3` | Miniature panorama / stepped street / subway and underground section |
| `4` | Explode the three tiers vertically and project eight CAD callout cards |
| `Space` | Synchronised convergence of monorail, cableway, taxis, and subway |
| `M` | Toggle the procedural WebAudio soundscape |

Three climates: mountain rain at night (default), golden-hour sunshine, and first snow. Umbrellas, fallen leaves, snow, and bloom all respond to the switch.

**Technical notes**: TypeScript + Three.js 0.172 + Vite 6 + `vite-plugin-singlefile`. All geometry, Canvas2D textures, GLSL shaders, offscreen PMREM environment maps, and audio are generated locally — zero network requests. `dist-wall/index.html` is the offline single-file build.

---

## 🍥 Naruto Uzumaki House

- **Added**: 2026-12-05　**slug**: `narutouzumaki-house`
- [Play](https://karlmoriaty.github.io/3d-map-everywhere/play/narutouzumaki-house/) · [Source](https://github.com/karlmoriaty/3d-map-everywhere/tree/main/maps/narutouzumaki-house)

A voxel miniature ramen stall on an old wooden pushcart. A delivery scooter loops for pickup, the noodle basket rises and falls, the chef pulls dough, a bamboo jib swings lanterns into place, and customers and a stray cat come and go.

![Ramen stall](https://karlmoriaty.github.io/3d-map-everywhere/media/narutouzumaki-house/cover.jpg)

**Map-specific interaction**

- Click the **three physical knobs** on the front of the cart: stall speed / day-night cycle / steam intensity
- Four lighting moods plus simulated night rain (`Space`)
- The ⌖ button in the top-right resets the view; drag to look around; the camera drifts slowly when idle

**Technical notes**: Three.js r160 **inlined**; `preview.html` is the final single file. All models, textures, and particles are generated in code. Custom ShaderMaterials drive steam, rain streaks, ripples, wet-ground light bands, halos, and the swaying noren curtain.

**Verification highlight**: `audit-ramen.cjs` uses OBB + SAT separating-axis tests across 1,921 sample points over a 480.3-second cycle, checking 240 moving meshes against 433 static obstacles — **0 interpenetrations, 0 moving-vs-moving collisions, 0 out-of-bounds excursions** (see `collision-report.json`).

> Note: `preview.html` is a build artifact. Edit the template `shell.html` instead.

---

## 🌸 Kyoto Street

- **Added**: 2026-12-05　**slug**: `kyoto-street`
- [Play](https://karlmoriaty.github.io/3d-map-everywhere/play/kyoto-street/) · [Source](https://github.com/karlmoriaty/3d-map-everywhere/tree/main/maps/kyoto-street)

A miniature Japanese rural station corner: a single-track tram and platform, a 24-hour convenience store with a full glass frontage (shelves, fridges, and products all visible), vending machines, bicycle parking, utility poles, and three cherry trees shedding petals. **No text labels, watermarks, or controls appear in the frame.**

![Kyoto Street diorama](https://karlmoriaty.github.io/3d-map-everywhere/media/kyoto-street/cover.jpg)

**Map-specific controls**

| Key | Action |
| :--- | :--- |
| `1`–`5` | Clear / overcast / rain / dusk / night |
| `W` / `Shift+W` | Cycle weather forward / backward |
| `?style=toon` | Cel shading + inverted-hull outlines + DoF/Bloom |
| `?fps=0` | Hide the top-right FPS readout |
| `?weather=rain` | Set the starting weather |

**Technical notes**: This is the most heavily engineered map — Three.js r186 + Vite 7 + TypeScript. **102 asset module files**, one object per file, collected by `import.meta.glob` and assembled asynchronously. Zero external textures; all are generated with Canvas2D. `tools/` holds 39 headless verification scripts (bounding-box checks, out-of-crop detection, per-asset ablation, frame jitter, startup phase attribution, pixel-baseline comparison, and more).

**Measured figures**: RTX 4060 + headless Chrome — time to first visible frame is 6.15 s locally and 7.2–7.5 s over the public network. The scene has 20,044 meshes, 4,225 unique geometries, and 1,129 textures. See the map's README for the full measurements.

---

## 🕍 Cologne Cathedral

- **Added**: 2026-12-05　**slug**: `colognecathedral-germanylegacy`
- [Play](https://karlmoriaty.github.io/3d-map-everywhere/play/colognecathedral-germanylegacy/) · [Source](https://github.com/karlmoriaty/3d-map-everywhere/tree/main/maps/colognecathedral-germanylegacy)

Cologne Cathedral modelled at true scale (1 unit = 1 metre): the 157.3 m twin spires, flying buttresses, and Gothic stone detail, surrounded by the cathedral plaza, the Rhine waterfront, and the Hohenzollern Bridge.

![Cologne Cathedral](https://karlmoriaty.github.io/3d-map-everywhere/media/colognecathedral-germanylegacy/cover.jpg)

**Map-specific interaction**: Six curated camera presets (full panorama, west façade and twin spires, openwork spire, flying buttresses and south transept, east choir, plaza looking up). Click any part of the cathedral to focus smoothly. Day and blue-hour night change the architectural uplighting, stained glass, and plaza lamps together.

**Technical notes**: Single-file HTML with procedural stone and metal materials plus world-space triplanar box UV mapping. The night scene follows the real *Licht Kunst Licht* concept with layered 2700 K wall-grazing light. Three.js 0.170 and the post-processing chain are **inlined** — no CDN.

---

## ⛪ Great Miracle

- **Added**: 2026-12-05　**slug**: `great-miracle`
- [Play](https://karlmoriaty.github.io/3d-map-everywhere/play/great-miracle/) · [Source](https://github.com/karlmoriaty/3d-map-everywhere/tree/main/maps/great-miracle)

A procedural model of the Sagrada Família. It opens in blue-hour night; you can follow the main elements growing along an 1882–2026 timeline or inspect the full plan with all 18 towers.

![Great Miracle](https://karlmoriaty.github.io/3d-map-everywhere/media/great-miracle/cover.jpg)

**Map-specific controls**

| Key | Action |
| :--- | :--- |
| `Space` | Play / pause the construction sequence |
| `D` / `N` | Daylight / blue hour |
| `O` / `R` | Auto-orbit / reset to panorama |

With the timeline focused, arrow keys step year by year. Touch supports one-finger rotation and two-finger zoom and pan.

**Technical notes**: Single-file HTML with Three.js 0.170, OrbitControls, and BufferGeometryUtils inlined. The timeline follows published milestones with indicative interpolation between stages. "2026" refers to the external completion of the Jesus Tower, not the whole basilica.

---

## 🍜 Konoha Night Festival

- **Added**: 2026-12-01　**slug**: `konoha-night-festival`
- [Play](https://karlmoriaty.github.io/3d-map-everywhere/play/konoha-night-festival/) · [Source](https://github.com/karlmoriaty/3d-map-everywhere/tree/main/maps/konoha-night-festival)

The Hidden Leaf Village after dark. Hokage Rock watches over the streets, red lanterns line the main road, warm light spills from Ichiraku's noren curtain, and a swing still moves under the cherry trees.

![Konoha at night](https://karlmoriaty.github.io/3d-map-everywhere/media/konoha-night-festival/panorama.webp)

**Map-specific controls**

| Key | Action |
| :--- | :--- |
| `M` | Sightseeing mode ⇄ third-person walking |
| `WASD` / `Shift` / `Space` | Walk / sprint / jump |
| `H` / `R` | Hide UI / replay the opening camera move |

Four viewpoints: Ichiraku, the village gate, night cherry blossoms, and panorama. Lanterns, signs, and festival stalls are solid and can block your path.

**Technical notes**: Three.js + Draco-compressed models + Blender-baked lighting. The hero run model ships with idle, walk, run, and jump animations. Some base textures for ground, buildings, and bark come from Poly Haven (CC0) — see [Assets & Licensing](Assets-Licensing).

---

## 🌃 Neon After Hours

- **Added**: 2026-12-05　**slug**: `futuredream-street`
- [Play](https://karlmoriaty.github.io/3d-map-everywhere/play/futuredream-street/) · [Source](https://github.com/karlmoriaty/3d-map-everywhere/tree/main/maps/futuredream-street)

A 3D cyberpunk rain-night street: neon signs glowing through the rain, broken reflections on wet asphalt, slanting raindrops, and fog in the distance.

![Neon rain-night street](https://karlmoriaty.github.io/3d-map-everywhere/media/futuredream-street/cover.jpg)

**Map-specific interaction**

| Action | Function |
| :--- | :--- |
| Mouse move | Slight camera parallax |
| `Space` / pause button | Pause or resume the animation |
| `F` / fullscreen button | Toggle fullscreen |
| `H` | Show / hide the UI |
| Save button | Export a PNG without UI elements |

**Technical notes**: The **only map that does not use Three.js** — pure WebGL 2, a single file with no CDN and no external models, images, fonts, or audio. Geometry, materials, textures, and even visible glyphs are generated in code. Planar reflections, puddle zones, raindrop ripples, distance fog, bloom, and edge smoothing are all hand-written. Animation is capped at 60 fps, and continuous scheduling stops when paused or in the background.

---

## 🫧 Atlantis Resort

- **Added**: 2026-11-27　**slug**: `atlantis-resort`
- [Play](https://karlmoriaty.github.io/3d-map-everywhere/play/atlantis-resort/) · [Source](https://github.com/karlmoriaty/3d-map-everywhere/tree/main/maps/atlantis-resort)

Three glass domes on the seabed form a colourful town linked by golden arcades. A clock tower, warm pendant lamps, flower boxes on windowsills; jellyfish drift overhead and a whale passes beyond the reef.

![Atlantis Resort](https://karlmoriaty.github.io/3d-map-everywhere/media/atlantis-resort/panorama.png)

**Map-specific controls**

| Key | Action |
| :--- | :--- |
| `1`–`5` | Switch between five camera views |
| `WASD` / arrows | Walk in first or third person |
| `Shift` / `Space` | Run / jump |
| `E` | Interact near shop doors and the motorcycle |
| `H` | Toggle the UI |

The five views include the glass tunnel, dome panorama, and whale over the reef. You can ride a bubble motorcycle, visit the ice-cream parlour, and send a postcard from the shell post office.

**Technical notes**: Three.js + three-mesh-bvh + Draco decoder. Water shaders, baked lighting, and a walkable third-person character. The protagonist, seahorse, motorcycle, and clownfish are based on GPT-generated images turned into 3D models via codex; the run animation includes Mixamo data.

---

## 🏮 Ordinary Alley

- **Added**: 2026-12-05　**slug**: `ordinary-alley`
- [Play](https://karlmoriaty.github.io/3d-map-everywhere/play/ordinary-alley/) · [Source](https://github.com/karlmoriaty/3d-map-everywhere/tree/main/maps/ordinary-alley)

An interactive 3D guide to Fuzhou's Three Lanes and Seven Alleys, built on real OpenStreetMap street and building footprints. White walls, tiled roofs, window tracery, and trees are stylised models — **not photographic panoramas and not survey-grade reconstructions**.

![Ordinary Alley](https://karlmoriaty.github.io/3d-map-everywhere/media/ordinary-alley/cover.jpg)

**Map-specific interaction**

- Left-drag to rotate, right-drag to pan, scroll to zoom; touch supports one-finger rotate and two-finger pinch
- Click a place label or an entry in the left index to fly there and open its description
- Search by name, lane, address, or description text; filter by former residence, cultural site, or lane
- 3D / top-down view, face north, toggle labels, day/night switch
- A five-stop aerial tour with pause, resume, and manual skip

**Technical notes**: Three.js 0.180 + Vite 6 + TypeScript. 901 building footprints, 107 road segments, and 294 courtyard holes come from a saved OSM snapshot; 20 guide locations each carry sources and accuracy flags. Approximate coordinates are marked "indicative position". Map data © OpenStreetMap contributors (ODbL). Twenty real photographs come from Wikimedia Commons (CC BY-SA) — see [Assets & Licensing](Assets-Licensing).

---

**Back to**: [Wiki Home](Home)
