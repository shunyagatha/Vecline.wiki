Vecline ships in two editors: a VS Code extension and a Figma plugin. Both **embed** the engine rather than resolving it at your runtime — the `.vsix` carries `node_modules/vecline`, the Figma plugin inlines `vecline/core` into a single HTML file — so the version you get is fixed at packaging time and only changes when the extension itself is republished. `scripts/sync-extension-versions.mjs --check` runs in CI to stop either of them drifting behind the released engine.

Neither uploads anything. Both report SSIM and PSNR measured by rendering the result back to pixels, not estimated from the settings.

## VS Code

**Marketplace ID:** `ShunyaGatha.vecline-vscode` · requires VS Code `^1.85.0` · MIT.

### The three commands

| Command (palette title) | Command ID | Writes |
|---|---|---|
| Vecline: Convert to SVG | `vecline.vectorize` | `name.svg`, traced with `vecline.preset` |
| Vecline: Convert to Component | `vecline.component` | `Name.tsx` / `.vue` / `.svelte`, per `vecline.framework` |
| Vecline: Convert to SVG (lossless, or fail) | `vecline.lossless` | `name.svg` that is bit-exact — or an error message, never a silent near-miss |

All three pass `verify: true` to the engine, so every result is scored before it is announced.

The component extension follows the framework: `react` and `solid` both emit `.tsx`, `vue` emits `.vue`, `svelte` emits `.svelte`. The component name is the file stem in PascalCase, with `Icon` prefixed when the stem starts with a digit — `2x-logo.png` becomes `Icon2xLogo`, because no framework accepts a component whose name starts with a number.

### How to invoke it

**Right-click in the explorer.** The three commands appear on any file matching `\.(png|jpg|jpeg|webp|gif|bmp)$`.

**Command palette, with the image open.** This path reads `window.tabGroups.activeTabGroup.activeTab`, not `window.activeTextEditor`. That distinction is the whole reason the palette path works: VS Code opens PNG/JPEG/WebP/GIF/BMP in its built-in Image Preview, a webview editor, so `activeTextEditor` is always `undefined` for exactly the files these commands accept. `tabGroups` sees every editor kind. A text-editor lookup remains as a fallback for an image genuinely opened as text.

### Where results are written

Beside the source, never over it: same directory, same file stem, new extension. There is no setting to overwrite the original, and the extension never writes to the image it read.

### What the notification says

The tail of every success message is the measurement. Run against `corpus/src/logo-tux.png` (265×314) and `corpus/src/photo-cat.jpg` through the same calls the extension makes:

```
Vecline → logo-tux.svg   11.6 KB → 15.8 KB · bit-exact (SSIM 1.0000, PSNR ∞, zero differing pixels)
Vecline → photo-cat.svg  273.0 KB → 3478.2 KB · SSIM 0.8966 · PSNR 34.9 dB
```

Two things worth reading honestly off those lines. The logo's SVG is **larger** than its PNG (15.8 KB against 11.6 KB) — bit-exact vectors of a 265×314 image are not automatically smaller, and the extension reports the size either way rather than only when it flatters. The photograph is 3.4 MB and SSIM 0.8966: tracing a photograph cannot be exact, and the number is how close it got.

When the engine returns no quality report at all, the message ends `· not verified` rather than printing a zero. An unmeasured result claiming `0.0000` would be worse than one that admits it was not checked.

### Settings

| Setting | Type | Default | What it does |
|---|---|---|---|
| `vecline.preset` | enum | `auto` | `auto` inspects the image and picks. Otherwise `logo`, `lineart`, `poster`, `photo`, `detailed`, `pixelart`. Applies to **Convert to SVG** and **Convert to Component**; the lossless command ignores it |
| `vecline.framework` | enum | `react` | Target for **Convert to Component** — also `vue`, `svelte`, `solid` |
| `vecline.currentColor` | boolean | `true` | Map solid fills to `currentColor` so CSS `color` drives them. Gradients are left alone |
| `vecline.openAfterConvert` | boolean | `true` | Open the generated file once it is written |

### Eight platform packages, not one

The extension is published as eight platform-specific `.vsix` files. All eight are live for 1.46.0:

| Target | Native packages the archive must contain |
|---|---|
| `win32-x64` | `@img/sharp-win32-x64`, `@resvg/resvg-js-win32-x64-msvc` |
| `win32-arm64` | `@img/sharp-win32-arm64`, `@resvg/resvg-js-win32-arm64-msvc` |
| `linux-x64` | `@img/sharp-linux-x64`, `@img/sharp-libvips-linux-x64`, `@resvg/resvg-js-linux-x64-gnu` |
| `linux-arm64` | `@img/sharp-linux-arm64`, `@img/sharp-libvips-linux-arm64`, `@resvg/resvg-js-linux-arm64-gnu` |
| `alpine-x64` | `@img/sharp-linuxmusl-x64`, `@img/sharp-libvips-linuxmusl-x64`, `@resvg/resvg-js-linux-x64-musl` |
| `alpine-arm64` | `@img/sharp-linuxmusl-arm64`, `@img/sharp-libvips-linuxmusl-arm64`, `@resvg/resvg-js-linux-arm64-musl` |
| `darwin-x64` | `@img/sharp-darwin-x64`, `@img/sharp-libvips-darwin-x64`, `@resvg/resvg-js-darwin-x64` |
| `darwin-arm64` | `@img/sharp-darwin-arm64`, `@img/sharp-libvips-darwin-arm64`, `@resvg/resvg-js-darwin-arm64` |

**Why it has to be eight.** This is a correctness fix, not an optimisation. The engine depends on `sharp` and `@resvg/resvg-js`, which ship per-platform native binaries. A single universal `.vsix` built on the Ubuntu runner contained only `sharp-linux-x64`. It installed cleanly on Windows and macOS and then failed on first use with *"Could not load the sharp module using the win32-x64 runtime"*. It weighed 11 MB and looked entirely healthy; nothing short of reading its contents caught it.

Note the asymmetry in the table: Windows has no separate `sharp-libvips-*` package, because libvips is linked into the binding there. A rule like "always expect three" would be wrong, so the expected set was derived by running a clean `npm install --os/--cpu/--libc` per target and recording what appeared. Three scoped packages carry no platform of their own and so are expected everywhere rather than counted as foreign: `@img/colour`, `@img/sharp-wasm32` (the architecture-independent WASM fallback, which only looks like a prebuild) and `@resvg/resvg-js`.

Every target is cross-installed from the **same lockfile** with npm's `--os` / `--cpu` / `--libc` selectors, so the dependency tree stays reproducible while only the binaries change. `scripts/verify-vsix.mjs` then walks the zip's central directory before anything is published and asserts five things: the entrypoint and manifest are present, a licence file is present under any of the names vsce emits, the engine is present with a `dist/`, this target's native packages are all there, and **no other platform's are**. That last check matters as much as the fourth — a package silently carrying every platform is mostly dead weight.

Publishing is a separate job that waits on all eight packaging jobs, so a half-published version where some platforms carry the new build and others still serve the old one cannot happen.

Downloaded from the Marketplace, a 1.46.0 package runs 14.7–15.9 MB depending on target — `win32-x64` is 15,552,878 bytes, `linux-x64` 15,422,536, the smallest `win32-arm64` at 14,702,868 and the largest `darwin-x64` at 15,929,141. That size is the cost of the extension working offline, which is the point of it.

## Figma

Built from `extensions/figma` and imported in the Figma **desktop app** via `Plugins → Development → Import plugin from manifest…`. Figma's browser build has no `Plugins → Development` menu — it offers only installed plugins, "Run last plugin" and "Manage plugins…" — so local development needs the desktop app.

The panel is 340×460 with `themeColors: true`, so it follows the editor's light/dark setting rather than guessing.

### The three modes

| Mode (dropdown label) | What it actually does | For |
|---|---|---|
| **Trace — filled colour contours** | Quantises to a palette and emits closed filled contours | Logos, icons, flat artwork, anything with regions |
| **Centerline — single strokes** | Binarises, thins the ink to a one-pixel skeleton, emits **open** stroked polylines | Line drawings, signatures, scanned sketches, plotter/laser toolpaths |
| **Pixel-exact — lossless, or fail** | Reconstructs the image as real vector regions, bit for bit — or refuses | Flat artwork with a countable number of colours |

Centreline is a different operation, not a flag on the same one — that is why it is a mode rather than a checkbox. It calls `centerlineTrace`, where Trace calls `trace`, and the plugin hands each a disjoint set of options: `trace` gets `colors` and `gradients`, `centerlineTrace` gets `adaptive`, `blackOnWhite` and `simplify`.

Each mode dims the controls it ignores rather than hiding them, so the layout does not jump and it stays obvious the setting still exists. Colours and gradients belong to Trace; **Uneven lighting** to Centerline; Pixel-exact takes no parameters at all, because it reconstructs every pixel.

Centreline runs with a Douglas–Peucker tolerance of 4 px rather than the engine's default of 1. Thinning produces a discrete skeleton carrying about 0.6 px of its own jitter, and a tolerance below that preserves the jitter as geometry — forty vertices describing a wobble that belongs to the pixel grid, not the artwork.

### Uneven lighting, and why it is off

Adaptive (Bradley–Roth) thresholding marks a pixel as ink when it sits below its own neighbourhood mean. That is exactly right for a photograph of paper with a shadow across it, and wrong for flat artwork: a pixel inside a large uniform fill **is** its own neighbourhood, so the comparison decides nothing and the mask breaks up along noise.

Turning it on by default was measured to be wrong, and the measurement re-runs here. Subject: `extensions/figma/carousel/1-three-steps.png`, a 1920×1080 flat panel from this repo, driven through the same `centerlineTrace` call the plugin makes (`simplify: 4`, `blackOnWhite` from the plugin's own minority-class rule). Each skeleton vertex is then checked against the pixel beneath it, with ink defined as the minority luminance class — the metric `test/centerline-lands-on-ink.test.ts` uses:

| Thresholding | Paths | Vertices | On ink | On empty canvas |
|---|---|---|---|---|
| Global cutoff (default) | 831 | 2,217 | 93.2% | 6.8% |
| Adaptive (**Uneven lighting** on) | 1,575 | 3,787 | 49.7% | **50.3%** |

Adaptive nearly doubles the geometry and puts half of it where there is no artwork. A design tool mostly holds flat vector artwork, so the global cutoff is the default and the photograph case is a checkbox.

### Pixel-exact refuses rather than approximating

Two ceilings, applied to the **result** rather than to a guess about the input: **8,000 shapes** and **2,000,000 bytes**. Measured on real files:

| Input | Shapes | SVG | Outcome |
|---|---|---|---|
| `corpus/src/logo-tux.png` (265×314 logo) | 193 | 0.15 MB | inserted |
| `extensions/figma/carousel/1-three-steps.png` (1920×1080 flat UI panel) | 639 | 0.40 MB | inserted |
| `corpus/src/photo-cat.jpg` (1600×1598 photograph) | 105,058 | 22.42 MB | refused, pointed at Trace |

The gap between 639 and 105,058 is why the cut is clean. Past the ceiling the mode declines and tells you the numbers, rather than dropping a hundred thousand rectangles into your document.

Even under the ceiling, the guarantee is enforced by measurement: the SVG is rendered back and inserted **only** if PSNR is infinite. A near-miss is refused, and a render that could not be scored at all is also a failure here — where for the other two modes it is merely reported as "not measured". Success reads `Lossless ✓ · bit-exact · N shapes`, not a high SSIM.

Two other refusals worth knowing. A trace producing zero geometry is reported as a failure, not scored — an empty centreline trace of a transparent layer once rendered to a blank image and scored a perfect 1.0000 over nothing. And when the mean ink width exceeds 24 px, Centerline still returns its result (engraving toolpaths legitimately want a fill's medial axis) but attaches an advisory as its own longer-lived toast, because a solid shape's medial axis is a fan of ribs, not a stroke.

### Where the result lands

Beside the source, never over it, with a 40-unit gap, and named `<source> (vecline)`. The result is bound to the layer it was **traced from** by node id, not to whatever is selected when it finishes — a trace takes around half a second and you are free to click elsewhere during it.

The placement decision lives in a Figma-free module so it can be unit-tested. Exercised directly, with a 100×80 source at (20, 10) inside a container at (300, 50):

| Source's parent | Reparent into it | Result lands at |
|---|---|---|
| The page | yes | (160, 10) |
| A plain frame (`layoutMode: NONE`) | yes | (160, 10) — the frame's own space |
| An auto-layout frame | no | (460, 60) — page-absolute |
| A parent that cannot take children | no | (460, 60) — page-absolute |
| No absolute bounding box available | no | (160, 10) — best available, still to the right |

The two coordinate spaces are the reason this is not a one-liner. `createNodeFromSvg` parents the new node to the **page**, where coordinates are absolute, while `source.x` is relative to whatever container the source sits in. Those agree only when the source is a direct child of the page. Nest the same layer in a frame and the spaces add together, dropping the copy on top of the original — and painting above it, because the page's last child is on top. An auto-layout parent is excluded from adoption because it would immediately reflow the new child into the stack.

### Privacy

`networkAccess.allowedDomains` is `["none"]`, and that is enforced by Figma rather than promised in prose. The tracer runs inside the plugin iframe; the artwork never leaves the document.

### How it is split

Figma runs a plugin in two halves that can do different things.

| Half | Runs in | Can | Cannot |
|---|---|---|---|
| `src/code.ts` → `dist/code.js` (2,161 bytes) | Figma's sandbox | Read and write the document, export the selection, insert nodes | Decode a PNG or rasterise an SVG — no DOM |
| `src/ui.ts` → `dist/ui.html` (70,526 bytes, engine inlined) | The plugin iframe | Decode, trace, render back, score — it has a canvas | Touch the document |

The selection is exported to PNG at **scale 1**, its own size. It was 2× on the theory that more input detail would help; the measurement recorded against the constant is a logo with a gradient at 1× scoring SSIM 0.9301 with 2,804 h/v path commands at 8 KB, against 2× scoring 0.9033 with 5,108 commands at 14 KB. The tracer emits an axis-aligned staircase rather than curves at its default tolerance, so doubling the input doubles the steps, and shrinking the result back lands every step on a half-pixel. That was the ragged edges.

The iframe half is the reason `vecline/core` exists as a separate entry point: zero dependencies, no Node built-ins, so it survives being bundled for a sandboxed iframe. `test/portability.test.ts` asserts that on every build (12 tests; the core bundles to 96.4 KB minified). `build.mjs` aliases `vecline/core` to the repo's own `dist/esm/core.js`, not to `node_modules` — resolving it from `node_modules` once shipped a plugin bundling an older published engine while the repo's source moved ahead.

The sandbox half touches no DOM by design, only the `figma` global, so it runs under Node with that global stubbed, against the **built** bundle:

```bash
cd extensions/figma && npm run build
npm test -- figma          # from the repo root
```

That covers 17 tests across three files: placement arithmetic on its own including a sweep of container origins, the sandbox driven through every message it can receive (`ready`, `traced`, `failed`), and pixel-exact never presenting a non-bit-exact result as lossless.

## See also

- [[CLI Reference]] — the same conversions from a terminal
- [[API Reference]] — `loadRaster`, `vectorize` and `toComponent`, which VS Code calls; `trace`, `centerlineTrace`, `vectorizeExact` and `compareImages` from `vecline/core`, which Figma calls