The library surface of `vecline` 1.46.0. Everything here was checked against the code: signatures come from the sources in `src/`, and every number on this page was produced by running the built package.

For the command line, see [[CLI Reference]].

## Two entry points, and the line between them

`vecline` is the Node entry point. It re-exports all 105 names from `vecline/core` and adds 32 more — the parts that need real codecs: reading image files, rendering an SVG back to pixels, re-encoding bitmaps, PDF and Office conversion, and the verified-lossless guarantee that depends on being able to render. It statically imports `sharp` and `@resvg/resvg-js` (both `optionalDependencies`), so it only runs on Node — `engines` is `>=18.17`.

`vecline/core` is the portable half. Tracing every import specifier in the built module graph reachable from `dist/esm/core.js` reaches **46 modules, with zero external and zero `node:` imports**. `test/portability.test.ts` asserts the same contract against the sources, and adds that no core module mentions `Buffer` outside a comment. Bundled for the browser with esbuild it builds clean — 0 errors, 0 warnings, 98,743 bytes minified — with no native module to shim.

Verification lives in the Node half because it needs a renderer. That is the whole reason for the split: measuring output means rasterising it, and rasterising means a binary.

### Subpath exports

| Import specifier | External imports in its graph | What you get |
| --- | --- | --- |
| `vecline` | `sharp`, `@resvg/resvg-js`, `node:*` | all of core, plus `loadRaster`, `decodeRaster`, `encodeRaster`, `rasterizeSvg`, `vectorize`, `verifySvg`, `renderPdfPages`, `imagesToPdf`, `convertOffice`, `faviconSet`, `responsiveSet` |
| `vecline/core` | none | 105 named exports — the tracers, metrics, SVG builders, DXF/EPS/PDF/G-code writers, colour science, BMP/ICO/PNM/TGA codecs |
| `vecline/vectorize` | none | 22 named exports — the vectorisation functions and their internals only |
| `vecline/metrics` | none | `compareImages`, `ssimPlane`, `severity`, `compositeScore` |
| `vecline/formats` | none | 17 named exports — BMP/ICO/PNM/TGA decoders *and* encoders |
| `vecline/codecs` | none | the pluggable codec registry (`registerDecoder`, `findEncoder`, …) |
| `vecline/ops` | `sharp` | `editImage`, `hasOps` — a typed adapter over sharp, kept out of core on purpose |
| `vecline/vite` | `sharp`, `@resvg/resvg-js`, `node:*` | `veclinePlugin` for `import logo from './logo.png?svg'` |
| `vecline/package.json` | — | the manifest |

One surprise worth naming: **`centerlineTrace` is not in `vecline/vectorize`.** It comes from `vecline/core` (or from `vecline`).

### Both module systems, with their own types

Every entry in the `exports` map carries a `types` field *inside* each condition:

```jsonc
"./core": {
  "import":  { "types": "./dist/esm/core.d.ts", "default": "./dist/esm/core.js" },
  "require": { "types": "./dist/cjs/core.d.ts", "default": "./dist/cjs/core.js" },
  "default": "./dist/esm/core.js"
}
```

A single top-level `types` would hand a CommonJS consumer the ESM declarations, which is wrong under TypeScript's `node16`/`nodenext` resolution. Per-condition types mean both consumers resolve correctly. `dist/cjs/package.json` is `{"type":"commonjs"}`, so the CJS build loads as CJS even though the package root is `"type": "module"`.

**ESM**

```js
import { loadRaster, verifySvg } from 'vecline';
import { trace, vectorizeExact, compareImages } from 'vecline/core';
```

**CommonJS**

```js
const { loadRaster, verifySvg } = require('vecline');
const { trace, vectorizeExact, compareImages } = require('vecline/core');
```

Both were run against the published `exports` map, from a directory that resolves `vecline` through `node_modules`, and returned identical results (`VERSION` `1.46.0` from either).

## `RasterImage`

Every function on this page speaks one type.

```ts
interface RasterImage {
  width: number;
  height: number;
  data: Uint8ClampedArray;   // length is exactly width * height * 4
}
```

The invariants, all of which downstream code assumes rather than checks per-loop:

- **Straight (non-premultiplied) RGBA8.** Not premultiplied. Every decoder normalises to this and every encoder consumes it, so no module has to guess.
- **sRGB.** On decode, `toColorspace('srgb')` converts CMYK and greyscale sources and makes an embedded ICC profile be applied rather than reinterpreted, `ensureAlpha()` guarantees four channels, and 16-bit sources are reduced to 8-bit — that is the only depth SVG paint servers can express. `embed` mode sidesteps the reduction by carrying the original bytes through untouched.
- **`data.length === width * height * 4`.** Exactly. A short buffer reads past its end as zeroes and would silently trace a partly-black image.

This is byte-for-byte the layout of the browser's `ImageData`, so canvas pixels go straight in with no conversion. A `{ width, height, data, colorSpace: 'srgb' }` object was passed to `vectorizeExact` unmodified and traced correctly — the extra key is ignored.

`createImage(width, height)` from `vecline/core` allocates a zeroed one.

## Decode first — the tracers take pixels, not file bytes

There is no PNG or JPEG decoder in the tracers. Give them decoded pixels.

**Node** — `loadRaster` returns the image, what could be learned about the file before decoding, and the original encoded bytes (kept so `embed` mode can preserve them):

```js
import { loadRaster } from 'vecline';

const { image, meta, bytes } = await loadRaster('corpus/src/logo-tux.png');
// meta -> { format: 'png', width: 265, height: 314, channels: 4, depth: 'uchar',
//           hasAlpha: true, space: 'srgb', density: 72, hasProfile: false,
//           frames: 1, bytes: 11913 }
// bytes.length === 11913, image.data.length === 265 * 314 * 4 === 332840
```

`decodeRaster(input, opts?)` is the lower-level form; like `loadRaster` it accepts a path or a `Uint8Array`. Both take `DecodeOptions`:

| Option | Default | Meaning |
| --- | --- | --- |
| `applyOrientation` | `true` | honour the EXIF tag, which can swap width and height |
| `limitInputPixels` | `false` | decompression-bomb ceiling, in pixels. It is off by default, so set a number if you are decoding untrusted input |

**Browser** — decode with the platform, then hand over the `ImageData`:

```js
import { vectorizeExact } from 'vecline/core';

const bitmap = await createImageBitmap(fileBlob);
const canvas = new OffscreenCanvas(bitmap.width, bitmap.height);
const ctx = canvas.getContext('2d');
ctx.drawImage(bitmap, 0, 0);

const { data, width, height } = ctx.getImageData(0, 0, bitmap.width, bitmap.height);
const { svg } = vectorizeExact({ width, height, data });
```

**Browser, without a canvas** — BMP, ICO, PNM and TGA are implemented from scratch in this package, so `vecline/core` can decode and re-encode all four with nothing external:

```js
import { sniffFallbackFormat, decodeBmp, encodeBmp } from 'vecline/core';

sniffFallbackFormat(bytes);        // 'bmp' | 'ico' | 'pnm' | null  (TGA has no signature)
const { image, bitDepth } = decodeBmp(bytes);
```

Verified round-trip: an 8×8 solid image encoded to a 246-byte BMP, sniffed as `bmp`, and decoded back at `bitDepth` 24 to a byte-identical buffer.

## The input guard

Five entry points reject anything that is not a decoded `RasterImage`, before doing any work: `trace`, `vectorizeExact`, `vectorizeExactContours`, `centerlineTrace`, `centerlinePolylines`.

```js
trace(fs.readFileSync('corpus/src/logo-tux.png'));
// TypeError: trace() expects a decoded RasterImage ({ width, height, data }),
// but got a Buffer of 11913 bytes. `width`/`height` must be integers, saw
// undefinedxundefined. Encoded file bytes must be decoded first — use the
// `vecline` CLI, or decode to RGBA8 yourself.

trace({ width: 4, height: 4, data: new Uint8ClampedArray(10) });
// TypeError: ... but got an object with keys [width, height, data]. `data` must
// be exactly width*height*4 = 64 bytes, saw 10. ...
```

**Why the guard exists.** The tracers index `source.width`/`source.height` arithmetically and never re-read them, so a *missing* value does not throw — it propagates as `NaN`/`undefined` all the way to the serialiser and comes back out as `<svg width="undefined" viewBox="0 0 undefined undefined">`. That is a structurally invalid document which renders as nothing, returned from a call that reported success. Handing a `Buffer` straight to `trace()` is the natural mistake, since the CLI takes file bytes, and it does exactly that. A library whose claim is that its output is measured cannot also emit unmeasurable garbage without complaint.

`compareImages` does **not** carry this guard. It has its own precondition and its own error: `Error: Cannot compare images of different sizes: 2x2 vs 3x3`.

## `vectorizeExact(img, opts?) -> ExactOutput`

Bit-exact vectorisation as real, editable geometry — no embedded bitmap. There are two exact encodings and neither wins everywhere, so this computes both and keeps the smaller:

- **Rectangles** (greedy meshing) — unbeatable when regions are blocky, as pixel art already is.
- **Contours** (crack following) — one outline per region, so a large region with a complicated edge costs its perimeter rather than its area.

Both are exact, so choosing on size costs nothing. Exactness holds because every vertex sits on an integer lattice point of the pixel grid: an antialiasing rasteriser computes coverage of exactly 1.0 inside and exactly 0.0 outside, with nothing partial to round.

```ts
{ svg: string; shapes: number; colors: number;
  strategy: 'rectangles' | 'contours';
  sizes: { rectangles: number; contours?: number } }
```

`sizes.contours` is absent when the contour attempt was refused or failed; rectangles always work, so that is a size optimisation missed, not an error.

`ExactOptions` extends `PixelVectorizeOptions` (`background`, `maxRects`, `crispEdges`, `title`, `generator`) and adds `maxRegions` — a refusal threshold, default 200,000, because photographic input produces roughly one region per pixel, where the contour form is both enormous and pointless.

## `trace(source, opts?) -> TraceOutput`

Approximate vectorisation: colour regions become filled paths whose outlines are simplified and then curve-fitted, falling back to straight segments wherever no curve fits within `fitError`.

The pipeline is quantise → segment → contour → fit. Contours come off the pixel grid exactly; everything else is approximate and each approximation has a knob. Quantisation to `colors` is the largest loss on most images, `tolerance` bounds how far the simplified outline may move, and `fitError` bounds the Bézier fit — all three in pixels, all three reported back as a measured score rather than assumed.

```ts
{ svg: string; shapes: number; colors: number;
  regions: number;      // connected regions found, before merging into shared paths
  despeckled: number }  // regions absorbed by the despeckle pass
```

`TraceOptions` is large. The defaults are exported as `TRACE_DEFAULTS`:

| Option | Default | Note |
| --- | --- | --- |
| `colors` | `16` | maximum palette size |
| `alphaLevels` | `8` | partial-alpha levels preserved |
| `minArea` | `0` | the constant is `0`, but `trace()` substitutes `autoMinArea(width * height)` when you omit the option; passing `0` explicitly turns despeckling off |
| `tolerance` | `0.4` | Douglas–Peucker, in pixels |
| `fitError` | `0.4` | maximum Bézier fitting error, in pixels |
| `cornerAngle` | `75` | degrees above which a vertex is a corner |
| `precision` | `2` | decimals kept in path coordinates |
| `background` | `true` | dominant colour becomes one full-canvas rect |
| `optimize` | `true` | merge adjacent curves where one fits both |
| `primitives` | `false` | emit real `<circle>`/`<ellipse>`/`<rect>`/arcs |
| `gradients` | `false` | reconstruct ramps as gradients |
| `turnPolicy` | `'left'` | diagonal self-touch resolution |
| `extendUnder` | `false` | extend fills under later regions |
| `groupByColor` | `false` | one Inkscape/Illustrator layer per colour |
| `polygonOnly` | `false` | skip curve fitting entirely |
| `refineIterations` | `4` | Lloyd relaxation passes during palette construction |
| `speckleScope` | `'all'` | `'isolated'` spares antialiasing fringe from `minArea` |

`autoMinArea(pixels)` is `Math.min(16, Math.round(pixels / 50_000))` — 2 for a 265×314 image.

Also available: `fixedPalette` (trace to exact brand or spot colours, overriding `colors`), `threshold`/`adaptive` (potrace-style binarisation, with Bradley–Roth local thresholding for photographs of paper), `blur`/`blurDelta`, `rightAngleEnhance`, `strokeWidth`, `optimizeError`, `fillStrategy`, and the `gradient*` family.

`traceSeparations(source, opts?)` returns a `Separation[]` — `{ color, svg }` per colour, each SVG self-contained. That is what screen-print, vinyl and DTF workflows need, and it costs no more than a normal trace: it runs the layered tracer once and splits its layers.

## `centerlineTrace(image, opts?) -> CenterlineOutput`

Outline tracing draws *both* edges of every stroke, so a pen, laser or cutter runs each line twice. For line art, signatures, schematics and UI strokes, what you want is the medial axis: one open path down the middle. The pipeline is threshold → Zhang–Suen thinning to a one-pixel skeleton → walk the skeleton graph into open polylines → Douglas–Peucker simplify → emit as stroked `<path fill="none">`.

```ts
{ svg: string; paths: number; length: number; inkPixels: number }
```

On `corpus/src/logo-tux.png` with defaults: 5 paths, 471.65 px of total skeleton length, thinned from 43,030 ink pixels, in a 761-byte SVG.

| Option | Default |
| --- | --- |
| `threshold` | `'auto'` (Otsu); or a 0–255 number |
| `blackOnWhite` | `true` |
| `adaptive` / `adaptiveWindow` / `adaptiveT` | off / `0` (an eighth of the shorter side) / `15` |
| `strokeWidth` | `1` |
| `stroke` | `#000` |
| `simplify` | `1` px |
| `minLength` | `3` px |
| `precision` | `2` |

`centerlinePolylines(image, opts?)` returns the skeleton polylines as `Point[][]` in image coordinates, already simplified at `simplify`. That is the input to G-code.

## `compareImages(reference, candidate, opts?) -> QualityReport`

The measurement half. Every value is computed the way its literature defines it, so the numbers are comparable against other tools rather than being a private scale.

```ts
{ width, height, pixels,
  exactPixels, exactRatio, maxChannelDiff,
  mse, rmse, psnr,           // psnr is Infinity exactly when bit-identical
  ssim, ssimLuma,            // ssim is the mean of the per-channel SSIM over R, G, B
  deltaE: { mean, p95, max },// CIEDE2000, both images composited on deltaEBackground
  deltaEBackground, alphaMode, lossless,
  severity?, composite? }
```

`CompareOptions`: `alphaMode` (`'premultiplied'` default — colour under zero alpha is invisible, which is what a renderer does; `'straight'` compares raw stored bytes), `deltaEBackground` (white by default), `severity`, `skipDeltaE`, `skipSsim`.

`severity` and `composite` are **`undefined` unless `severity: true` is passed** — verified, not assumed. They cost an extra pass, and they answer a different question: global aggregates cannot separate a harmless dusting of antialiasing from one solid wrong-coloured region, so the severity pass opens the differing pixels morphologically, clusters what survives, and drives its score from the sum of squared cluster areas — one blob of 400 px outweighs 400 scattered singles by a factor of 400.

`composite` is `(min(psnr/40, 1) · ssim² · severity.score)^(1/4)` — a weighted geometric mean, with SSIM squared because structure is the axis that best tracks whether a person calls the result a match. Geometric, so no strong axis can carry a collapsed one.

On Node, `verifySvg(svg, reference, compare?, rasterizeOpts?)` renders an SVG at the reference image's exact size and runs this comparison for you.

## `optimizeSvg(svg, opts?) -> string`

A small, conservative minifier — not an SVGO clone. It strips the XML prologue, doctype and comments, collapses inter-tag whitespace, rounds coordinates, and drops attributes equal to their SVG default (`fill-opacity="1"`, `stroke-opacity="1"`, `fill-rule="nonzero"`). Everything is render-preserving by construction. `OptimizeOptions`: `precision` (default 2), `stripProlog` (default true).

```js
const before = '<?xml version="1.0"?>\n<!-- hi -->\n'
  + '<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 10 10">\n'
  + '  <path d="M 1.23456 2.34567 L 8.7654 9.87654 Z" fill="#ff0000"/>\n</svg>\n';

optimizeSvg(before);
// 168 bytes -> 114 bytes
// <svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 10 10"><path d="M1.23 2.35L8.77 9.88Z" fill="#ff0000"/></svg>
```

The rounder is not a context-free regex, because SVG path data lets two numbers abut with no delimiter: `l12.004.513` is *two* numbers, and naively rounding `12.004` to `12` deletes the `.` that was separating them, so `12 0.51` reads back as `120.51`. Separators are therefore decided after rounding, from the emitted text.

Honest limit: it earns its keep on SVG from elsewhere. Run over `trace()` output on `corpus/src/logo-tux.png` at 12 colours it took **20,227 bytes to 20,226** — the tracer emits no inter-tag whitespace, and on that image it emitted no fractional coordinate at all (every path is integer lattice moves, `M`/`h`/`v`/`z`), so the rounding pass had nothing to round. The one byte is the trailing newline that `optimizeSvg` trims.

The tracers do not call it for you. The CLI runs it behind `--minify` (and as the `optimize` command), and `veclinePlugin` runs it on every emitted SVG unless you pass `minify: false`.

## Non-SVG export formats

`trace()` serialises straight to an SVG string. The CAD, print and machine writers need the fitted paths as data, so `traceGeometry` runs the same quantise → segment → contour → fit pipeline and hands back per-colour Béziers without ever touching SVG. None of it needs a codec, so all of it is in `vecline/core`.

```js
import { traceGeometry, toDxf, toEps, toPdf, toGcode, centerlinePolylines } from 'vecline/core';

const geometry = traceGeometry(image, { colors: 8 });
// { width: 265, height: 314, paths: [ { color, subpaths, primitives? }, ... ] }
// largest-area colour first, so a renderer draws detail over broad fields

toDxf(geometry, { units: 'mm', pixelsPerUnit: 10 });   // string
toEps(geometry);                                        // string
toPdf(geometry);                                        // Uint8Array — text assembled to bytes

toGcode(centerlinePolylines(image, { threshold: 'auto' }),
        { units: 'mm', mode: 'laser', scale: 0.1, height: image.height });  // string
```

Measured on `corpus/src/logo-tux.png` (265×314) at 8 colours: 8 geometry paths, DXF 105,704 bytes, EPS 95,112 bytes, PDF 60,933 bytes. The centreline pass on the same image yielded 5 polylines and 565 bytes of G-code, opening:

```gcode
; vecline G-code
; mode=laser feed=1000 mm
G21
G90
G0 F3000
M5
```

`DxfOptions.units` accepts `'none' | 'in' | 'mm' | 'cm' | 'm'` and sets `$INSUNITS` in the header (`'none'` is the default, and is what every DXF this exporter wrote before the option existed said — silently). `pixelsPerUnit` says how many source pixels make one unit, which is the difference between a drawing and a part: without it the receiving program guesses a scale, and the guess is usually wrong — something a maker discovers after the cut, in material. `curveSteps` (default 12) sets how finely Béziers are flattened to `LWPOLYLINE` vertices.

`GcodeOptions`: `units` (`'mm'` G21 / `'in'` G20), `mode` (`'laser'` toggles M3/M5, `'pen'` raises and lowers Z), `feed` (1000), `travelFeed` (3000), `power` (1000), `scale`, `height` (for the Y flip to bed coordinates), `penUp` (5), `penDown` (0).

## Worked example: measured, not asserted

```js
import { loadRaster, verifySvg } from 'vecline';
import { vectorizeExact } from 'vecline/core';

const { image } = await loadRaster('corpus/src/logo-tux.png');
// png 265x314, 11,913 bytes on disk; image.data.length === 265 * 314 * 4

const { svg, strategy, shapes, sizes } = vectorizeExact(image);
// strategy 'contours', 193 shapes, 193 colours
// sizes { rectangles: 165429, contours: 156744 } -> the smaller one was kept

const q = await verifySvg(svg, image);
// ssim 1   psnr Infinity   83210 / 83210 pixels exact
// deltaE.max 0   lossless true
```

That is the identity claim in one run: the SVG was rendered back to pixels and every one of the 83,210 pixels matched on all four channels. `psnr` is `Infinity` only when that is true.

The same file through the high-level `vectorize()` shows the honesty side. Asked for `mode: 'lossless'` it reported `mode: 'embed'` at 16,222 bytes, and said why:

> Exact geometry would be 9.7x larger than the embedded bitmap (156,782 vs 16,222 bytes), so the bitmap was used. Both are bit-exact; pass `--prefer geometry` to force real paths.

The API spelling of that CLI flag is `losslessPrefer`: `vectorize(input, { mode: 'lossless', losslessPrefer: 'geometry' })` returns `mode: 'pixel'` at 156,782 bytes, still `lossless: true`, and swaps the note for "Kept real geometry over the smaller embedded bitmap; pass `--prefer size` to invert that."

And the approximate path reports its distance rather than claiming perfection. `trace(image, { colors: 12 })` on the same logo gave 12 shapes from 207 regions with 1,184 regions despeckled, 20,227 bytes, verified at **SSIM 0.9335, PSNR 27.63 dB, mean ΔE2000 0.998**. Twelve colours cannot reproduce that image's shading, and the numbers say so.

## Registering your own codec

`vecline/codecs` is the socket for raster formats outside the ten `RasterFormat` covers (`png`, `jpeg`, `webp`, `avif`, `tiff`, `gif`, `bmp`, `ico`, `pnm`, `tga`) — HEIC and JPEG XL, for instance. Register a WASM decoder or encoder and it plugs into the same pipeline: a registered codec is tried at the same signature tier as the built-in BMP/ICO/PNM fallbacks, so once registered its format reads anywhere any other format does. The registry only holds functions, so it lives in the core.

```js
import { registerDecoder, registeredFormats } from 'vecline/core';
registeredFormats();   // { decode: [], encode: [] } out of the box
```

Also exported: `registerEncoder`, `unregisterDecoder`, `unregisterEncoder`, `findDecoder`, `findEncoder`.