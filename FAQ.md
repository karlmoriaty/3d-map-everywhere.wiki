# FAQ

## What browser do I need?

Any modern browser with **WebGL 2** (Chrome or Edge recommended, with hardware acceleration enabled). All ten maps have been tested with WebGL 2 available.

> "Christmas cabin failed to start. Please use a WebGL 2 capable browser and refresh." is a **catch-all message**, not necessarily a browser problem. Any exception inside `run()` produces it. It really happened on 2026-12-06, caused by the bundler removing `Reflector`'s camera property — not by browser support. Fixed.

## Can I open them offline?

Two groups:

- **Single-file maps**: Cologne Cathedral, Great Miracle, Neon After Hours, Naruto Uzumaki House — double-click the HTML; fully offline. Neon After Hours is pure WebGL 2 with no external resources; the other three embed Three.js.
- **Multi-file maps**: the remaining six — need an HTTP server (ES modules and relative assets), but all resources are local and no internet connection is required. The CI-built site has a CDN, but the pages make no external requests.

## Why is the main site slow in mainland China?

- GitHub Pages can be intermittent there.
- Merry Christmas has a [Tencent Cloud mirror](https://merry-christmas-godfather-d5gue4af7d05465c7.webapps.tcloudbase.com/).
- Every map can be built locally and self-hosted — no backend, no database.

## Why does one map take several seconds to load?

Kyoto Street's published measurements: warm-frame median **7.2–7.5 s** over the public network (800×500), **6.15 s** locally (1600×900). Causes:

- `import.meta.glob` splits assets into about 100 lazy chunks, meaning hundreds of round trips over the public network.
- The first load warms shader and disk caches; cold starts can read 9.5–12 s.

Mitigations: concurrent chunk pre-warming at startup and three submission-layer batches (shape canonicalisation + static merging + sway merging), reducing unique geometry from 10,432 to 4,225.

## Do they work on mobile?

Most support one-finger rotate and two-finger zoom. Experience varies:

- Kyoto Street, Great Miracle, Chongqing 8D Rain Box, and Ordinary Alley explicitly support touch
- Merry Christmas and Neon After Hours are desktop-oriented; viewable but awkward on a phone
- Maps generally lower texture resolution and sample counts on small screens

## Why does one map use different fonts?

To eliminate the Google Fonts dependency, Great Miracle uses a system font stack:

```css
--serif: 'Cormorant Garamond', 'Songti SC', 'STSong', 'SimSun', 'Times New Roman', serif;
--sans: 'Noto Sans SC', 'PingFang SC', 'Microsoft YaHei', 'Hiragino Sans GB', sans-serif;
```

macOS uses Songti / PingFang, Windows uses SimSun / Microsoft YaHei. Visually close, not identical.

## Can cross-chunk tree-shaking destroy library code?

**Yes — it actually happened.**

On 2026-12-06 Merry Christmas failed to boot: `deck.camera` was undefined. When Three.js moved into its own chunk, Rollup's cross-chunk side-effect analysis could not see reads of `Reflector` instance properties from the page, so it deleted `this.camera = new PerspectiveCamera()` from the constructor as dead code.

**How to detect it**: compare local and production chunk layouts. If library code moved to a different chunk and production misbehaves, suspect this first.

**How it was fixed**: Merry Christmas disables `manualChunks` and ships a single 3.5 MB chunk, trading independent Three.js caching for correctness.

**A fallback was also added**: `if (!deck.camera) deck.camera = new T.PerspectiveCamera()`. Note that this only saves that one line — `Reflector`'s internal `const virtualCamera = this.camera` is a closure captured at construction time and cannot be patched afterwards.

## How do I verify "zero external dependencies" really?

Check all three:

1. **Source grep**: `importmap`, `@import`, `new URL()`, `https://` — grepping `src=` alone is not enough.
2. **Artifact inspection**: built HTML/CSS contains no external resource URLs.
3. **Runtime capture**: headless browser listening for `Network.requestWillBeSent`, confirming only the site's own domain.

⚠️ Always pass `--disable-extensions` when capturing. Browser extensions (including built-in Edge features) issue their own requests, which are easily mistaken for page traffic.

## I changed something but the page didn't change

Check in order:

1. Did the artifact hash change? If not, the build did not pick up new code (on Windows, a safe-delete failure may have aborted the build).
2. Did CI succeed? Read the Actions log.
3. GitHub Pages sends `Cache-Control: max-age=600`; bust with `?cb=<timestamp>`.
4. A soft refresh is not enough — try `Ctrl + Shift + R`.

## Why isn't my profile card updating?

Those cards are not live data but static SVGs that need the generator workflow re-run. See [Deployment](Deployment).

**Back to**: [Wiki Home](Home) · [Architecture](Architecture)
