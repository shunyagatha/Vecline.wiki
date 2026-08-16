Every command and flag registered in `vecline` v1.46.0. Everything below was produced by running the binary — the option tables are transcribed from `--help`, and every block of output was pasted from a real run. Elapsed times are from one machine and will differ on yours; every other figure should reproduce exactly.

## Invoking

```
npx vecline <command> [options]
```

The package installs one binary, `vecline`. From a clone the same entry point is `node dist/esm/cli.js`, which is how the examples on this page were run.

```
$ vecline --version
1.46.0
```

## Conventions

**`--json`** is registered on every command except `mcp` and `serve`. It replaces the human report with a machine-readable object. The two streams are separate: the human report goes to **stderr**, and `--json` (like the `placeholder` blurhash string) to **stdout** — so `2>/dev/null` leaves you the machine output on its own. `vecline info logo-tux.png --json`:

```json
{
  "path": "logo-tux.png",
  "kind": "raster",
  "format": "png",
  "width": 265,
  "height": 314,
  "channels": 4,
  "depth": "uchar",
  "hasAlpha": true,
  "space": "srgb",
  "density": 72,
  "hasProfile": false,
  "frames": 1,
  "bytes": 11913,
  "flatness": { "distinctColors": 194, "capped": false, "runRatio": 0.17423386612186034 },
  "suggestion": "trace (approximate) or embed (exact)"
}
```

A perfect score serialises as the string `"Infinity"`, not `null` — `JSON.stringify(Infinity)` is `null`, which would make a bit-exact result indistinguishable from a missing field:

```json
  "rmse": 0,
  "psnr": "Infinity",
  "ssim": 1,
```

**Exit codes**

| Code | Meaning |
|---|---|
| `0` | Success |
| `1` | Error — the message goes to stderr prefixed `error` |
| `2` | A check you asked for failed: `verify --fail-under`, `diff --fail-over`, or `extract` finding a digest or `--against` mismatch |

Set `VECLINE_DEBUG` to any value to get a stack trace after the error message. It applies to errors that propagate out of a command, not to the ones the CLI reports itself (an unreadable file, a wrong file type) — those exit before the handler that prints it.

**`-h` is not always help.** On `rasterize`, `crop` and `convert`, `-h` is `--height`; those three commands accept `--help` only. Everywhere else `-h, --help` works.

```
$ vecline crop photo-cat.jpg -h
error: option '-h, --height <px>' argument missing
```

**Negated flags.** `--no-optimize`, `--no-background`, `--no-generator` and `--no-loop` turn *off* behaviour that is on by default.

## Command index

| Command | Aliases | Purpose |
|---|---|---|
| [`vectorize`](#vectorize) | `trace` | Raster to SVG |
| [`rasterize`](#rasterize) | `render` | SVG to raster |
| [`convert`](#convert) | | Convert by file extension, either direction |
| [`batch`](#batch) | | Many files at once |
| [`centerline`](#centerline) | | Line art to single-stroke centreline paths |
| [`gcode`](#gcode) | | Line art to GRBL-style toolpaths |
| [`animate`](#animate) | | Animated GIF/WebP to one CSS-animated SVG |
| [`optimize`](#optimize) | `minify` | Minify an SVG |
| [`sprite`](#sprite) | | Pack images/SVGs into one `<symbol>` sheet |
| [`component`](#component) | | Image or SVG to a React/Vue/Svelte/Solid component |
| [`pdf`](#pdf) | | Images to one multi-page PDF |
| [`doc`](#doc) | | PDF/SVG/Office to one image per page |
| [`office`](#office) | | Office documents to/from PDF via LibreOffice |
| [`edit`](#edit) | | Resize, rotate, crop, tone adjustments |
| [`crop`](#crop) | | Content-aware crop to an aspect ratio |
| [`favicon`](#favicon) | | Favicon / PWA icon set + manifest + `<head>` |
| [`responsive`](#responsive) | | Variant set + `<picture>` markup |
| [`placeholder`](#placeholder) | | BlurHash string or LQIP-SVG |
| [`palette`](#palette) | | Dominant-colour palette as JSON or CSS |
| [`verify`](#verify) | | Score two images against each other |
| [`diff`](#diff) | | CIEDE2000 difference heatmap |
| [`extract`](#extract) | | Recover a bitmap embedded in an SVG |
| [`info`](#info) | | Inspect a file, recommend a strategy |
| [`mcp`](#mcp) | | MCP server over stdio |
| [`serve`](#serve) | | Local conversion bridge for Vecline Studio |

---

## Raster to vector

### `vectorize`

`vecline vectorize [options] <input>` — alias `trace`. Reads PNG, JPEG, WebP, AVIF, TIFF, GIF, BMP, ICO, PNM or TGA and writes an SVG. Output defaults to `<input>.svg`.

`--mode` takes five values. Three are actual strategies — `pixel`, `trace`, `embed` — and the other two choose between them:

| `--mode` | What it emits | Exact? |
|---|---|---|
| `pixel` | Real vector geometry: one path per distinct colour, every region of that colour merged into it | Yes |
| `trace` | Real Bézier curves fitted to region outlines | No — approximate |
| `embed` | The original bitmap inside an SVG wrapper | Yes, byte-for-byte |
| `lossless` | Builds `pixel` and `embed` candidates, renders and verifies each, and keeps the best exact one | Yes |
| `auto` (default) | Inspects the image and picks | Depends |

**Core options**

| Option | Effect | Default |
|---|---|---|
| `-o, --output <file>` | Output path | `<input>.svg` |
| `-m, --mode <mode>` | `auto`, `lossless`, `pixel`, `trace`, `embed` | `auto` |
| `-p, --preset <preset>` | `auto`, `logo`, `lineart`, `poster`, `photo`, `detailed`, `pixelart`, `exact` | `auto` |
| `-l, --lossless` | Bit-exact or fail. Same as `--mode lossless` | off |
| `--verify` | Render the result back and measure it against the input | off |
| `--json` | Machine-readable output on stdout | off |

The named presets are starting points; every field below stays overridable. Their actual values:

| Preset | `colors` | `minArea` | `tolerance` | `fitError` | `cornerAngle` | other |
|---|--:|--:|--:|--:|--:|---|
| `logo` | 16 | 8 | 0.6 | 0.6 | 75 | |
| `lineart` | 6 | 4 | 0.6 | 0.6 | 60 | |
| `poster` | 32 | 12 | 0.5 | 0.5 | 80 | |
| `photo` | 48 | — | — | — | — | `gradients: true` |
| `detailed` | 48 | 2 | 0.3 | 0.3 | 60 | |

`pixelart` routes straight to `pixel` mode; `exact` routes to the lossless solver. `photo` deliberately carries no `minArea`/`tolerance`/`cornerAngle` override — despeckling at 16px erased exactly the feather and hair detail a photograph is made of, and the measurement caught it.

**Tracing geometry**

| Option | Effect | Default |
|---|---|---|
| `-c, --colors <n>` | Palette size for trace mode | preset |
| `--alpha-levels <n>` | Distinct alpha levels to keep | preset |
| `--min-area <px>` | Absorb regions smaller than this | preset |
| `--tolerance <px>` | Outline simplification tolerance | preset |
| `--fit-error <px>` | Maximum curve fitting error | preset |
| `--corner-angle <deg>` | Turn angle treated as a sharp corner | preset |
| `--polygon` | Emit polygons instead of curves | off |
| `--primitives` | Recognise circles, ellipses, rectangles, rounded rectangles and sectors — smaller, editable, a real arc for CAD | off |
| `--primitive-error <px>` | Per-vertex residual budget for `--primitives` | — |
| `--no-optimize` | Do not merge adjacent curves a single curve fits | merging on |
| `--opt-tolerance <n>` | Error budget for a curve merge | `--fit-error` |
| `--turn-policy <policy>` | Resolve diagonal self-touches (checkerboard saddles): `left`, `right`, `black`, `white`, `minority`, `majority` | — |
| `--right-angle` | Snap near-axis corners to exact 90°, for crisper UI and pixel art | off |
| `--right-angle-threshold <deg>` | Degrees of slack for `--right-angle` | — |

**Colour**

| Option | Effect | Default |
|---|---|---|
| `--refine-iterations <n>` | Lloyd relaxation passes during palette construction | — |
| `--fill-strategy <how>` | How each palette colour is picked from its cluster: `mean`, `dominant`, `median` | — |
| `--palette <colors>` | Trace to exactly these comma-separated colours, e.g. `"#fff,#e4002b,#000"` | — |
| `--gradients` | Reconstruct smooth colour ramps as SVG gradients | off |
| `--layers` | One named Inkscape/Illustrator layer per colour, separation-ready | off |
| `--blur <radius>` | Selective edge-preserving blur before quantisation, 1–5 | off |
| `--blur-delta <n>` | Edge-preservation threshold for `--blur` | — |
| `--no-background` | Do not collapse the dominant colour into one rectangle | collapse on |
| `--extend-under` | Run each colour under the ones painted after it: no seams, and smaller on flat art | off |
| `--stroke-width <n>` | Stroke each path in its own fill colour to hide seams | — |

A gradient is accepted only where the ramp is a measurably accurate fit *and* replaces more bands than it costs, so `--gradients` sometimes changes nothing: on `logo-tux.png`, `--mode trace` and `--mode trace --gradients` produce byte-identical 126,850-byte files.

**Binarisation** (two-colour output)

| Option | Effect | Default |
|---|---|---|
| `--threshold <cutoff>` | Reduce to two colours by luminance: `0`–`255`, or `auto` for Otsu | off |
| `--black-on-white <bool>` | With `--threshold`: dark pixels are the shape | `true` |
| `--adaptive` | Threshold against each pixel's own neighbourhood (Bradley–Roth) instead of one global cutoff — for photos of paper where a corner sits in shadow | off |
| `--adaptive-window <px>` | Neighbourhood side for `--adaptive`; `0` = an eighth of the shorter side, never below 3px | `0` |
| `--adaptive-t <pct>` | How far below the local mean counts as ink, in percent | `15` |
| `--speckle-scope <scope>` | Which small regions `--min-area` may absorb: `all`, or `isolated` (only specks surrounded by a single colour, sparing antialiasing fringe) | — |

**Budgets and targets**

| Option | Effect | Default |
|---|---|---|
| `--target-ssim <v>` | Escalate settings until SSIM reaches this | — |
| `--target-psnr <db>` | Escalate settings until PSNR reaches this | — |
| `--max-bytes <size>` | Relax until the SVG fits, and report the accuracy it cost. Accepts `40000`, `40KB`, `1.5MB` | — |
| `--max-nodes <n>` | Relax until the geometry has at most this many anchor points | — |
| `--max-colors <n>` | Palette ceiling during refinement | — |
| `--max-steps <n>` | Refinement attempts | — |
| `--severity` | With `--verify`: also report where the error is (coherent regions vs edge dust) and a single composite score | off |

`--max-bytes` parses decimal units — `KB` is 1000 bytes, because that is what a "40 KB page budget" means. Reported file sizes elsewhere use 1024, so a `20KB` budget prints as a `19.5 KB` target.

`--severity` adds two lines to the accuracy block:

```
  Coherence   0.9987  (107 cluster(s), largest 12px)
  Composite   0.9976 (geometric mean; 1.0 is bit-exact)
```

**Lossless tuning**

| Option | Effect | Default |
|---|---|---|
| `--prefer <what>` | What lossless optimises for once exactness is assured: `auto`, `geometry`, `size` | `auto` |
| `--max-geometry-ratio <n>` | How much larger real geometry may be than the alternative under `--prefer auto` | `4` |
| `--embed-strategy <s>` | Payload handling for embed mode: `auto`, `preserve`, `png`, `webp` | `auto` |

**Background removal** (shared with `rasterize`, `convert`, `batch`)

| Option | Effect | Default |
|---|---|---|
| `-t, --transparent [color]` | Make the background transparent; detects the colour when omitted | off |
| `--bg-tolerance <n>` | How far a pixel may sit from the background colour (Oklab distance) | — |
| `--bg-everywhere` | Remove matching pixels anywhere, not just those reachable from the edge | off |
| `--feather` | Fade the cut instead of a hard edge | off |

**Output shaping**

| Option | Effect | Default |
|---|---|---|
| `--minify` | Minify the output SVG (render-preserving) | off |
| `--precision <n>` | Decimals kept in path coordinates | — |
| `--xlink` | Use `xlink:href` for SVG 1.1 consumers | off |
| `--image-rendering <mode>` | Scaling hint for embedded bitmaps: `auto`, `optimizeQuality`, `optimizeSpeed`, `pixelated` | — |
| `--no-generator` | Omit the generator comment | comment on |
| `--title <text>` | Document `<title>` | — |

**Worked example.** `auto` mode on a 265×314 logo, with the result rendered back and scored:

```
$ vecline vectorize logo-tux.png -o tux.svg --verify
✓ tux.svg  265×314  embed mode  1 shape  11.6 KB → 15.9 KB  578 ms
  · Auto-selected trace mode: 194 distinct colours, 17.4% run density. Tracing approximates; use --mode embed if you need this image reproduced exactly.
  · Auto-tuned trace for rich colour (194 colours): 32-colour palette.
  · Switched to embed: tracing produced 126,850 bytes at SSIM 0.9884, while an exact copy is 16,245 bytes. Smaller and bit-exact, so there was nothing to trade. Use --mode trace to force real curves.

Accuracy  bit-exact (lossless)
  PSNR        ∞
  SSIM        1.000000 (luma 1.000000)
  RMSE        0.0000
```

The notes are the point: `auto` traced the image, measured 0.9884 SSIM at 126,850 bytes, compared that against a 16,245-byte exact copy, and switched. Forcing real geometry on the same file costs size but stays exact:

```
$ vecline vectorize logo-tux.png -o tux-px.svg --mode pixel --verify
✓ tux-px.svg  265×314  pixel mode  193 shapes  11.6 KB → 161.6 KB  220 ms

Accuracy  bit-exact (lossless)
  PSNR        ∞
  SSIM        1.000000 (luma 1.000000)
  RMSE        0.0000
```

`--mode lossless` shows the same weighing done explicitly. It builds every exact candidate, verifies each by rendering it, and reports the ones it did not keep:

```
$ vecline vectorize logo-tux.png -o tux-ll.svg --mode lossless --verify
✓ tux-ll.svg  265×314  embed mode  1 shape  11.6 KB → 15.9 KB  685 ms
  · Alternative: exact geometry (contours), 156,805 bytes.
  · Alternative: embed (image/png), 24,592 bytes.
  · Verified bit-exact by rendering and comparing every pixel — embed (original bytes preserved).
  · Exact geometry would be 9.7x larger than the embedded bitmap (156,805 vs 16,245 bytes), so the bitmap was used. Both are bit-exact; pass --prefer geometry to force real paths.
```

9.7 is over the `--max-geometry-ratio` default of 4, which is why the bitmap won.

And a size budget on a photograph, which reports what the accuracy cost:

```
$ vecline vectorize small.jpg -o small-budget.svg --mode trace --max-bytes 20KB --verify
✓ small-budget.svg  172×178  trace mode  32 shapes  8.8 KB → 18.8 KB  700 ms
  · Auto-tuned trace for rich colour (3000 colours): 32-colour palette.
  · Met the budget in 7 steps: 79800→19229 bytes, 24786→2890 nodes, for 0.1664 SSIM.
  · Absorbed 3855 specks below --min-area.

Budget  met  in 7 steps
  size        77.9 KB → 18.8 KB (-76%)  target 19.5 KB
  accuracy    0.9956 → 0.8293  −0.1664 SSIM paid

Accuracy  64.01% pixels exact
  PSNR        19.06 dB
  SSIM        0.829285 (luma 0.833687)
  RMSE        28.4227
  CIEDE2000   mean 3.234  p95 24.230  max 63.859
  Max channel 227/255
```

The budget was met and the accuracy block says exactly what that bought: a mean ΔE of 3.234 is a visible difference, not a rounding wobble.

### `centerline`

`vecline centerline [options] <input>` — traces line art to single-stroke centreline paths, for a plotter, laser, CNC or a scanned signature. Unlike `vectorize`, which outlines each region, this produces one path *down the middle* of each stroke. Output defaults to `<input>.svg`.

| Option | Effect | Default |
|---|---|---|
| `-o, --output <file>` | Output SVG path | `<input>.svg` |
| `--threshold <cutoff>` | Binarise cutoff `0`–`255`, or `auto` for Otsu | `auto` |
| `--white-on-black` | The line is light on a dark ground | off |
| `--adaptive` | Binarise against each pixel's own neighbourhood (Bradley–Roth) | off |
| `--adaptive-window <px>` | Neighbourhood side for `--adaptive`; `0` = an eighth of the shorter side | `0` |
| `--adaptive-t <pct>` | Percent below the local mean that counts as ink | `15` |
| `--stroke-width <n>` | Stroke width in px | `1` |
| `--stroke <color>` | Stroke colour | `#000` |
| `--simplify <px>` | Douglas–Peucker tolerance | `1` |
| `--min-length <px>` | Drop strokes shorter than this | `3` |
| `--json` | Machine-readable output on stdout | off |

```
$ vecline centerline logo-tux.png -o tux-center.svg
✓ tux-center.svg  centreline  5 stroke path(s)  822 B
```

### `gcode`

`vecline gcode [options] <input>` — GRBL-style toolpaths from line art, for a laser cutter or pen plotter. Output defaults to `<input>.gcode`.

| Option | Effect | Default |
|---|---|---|
| `-o, --output <file>` | Output `.gcode`/`.nc` path | `<input>.gcode` |
| `--tool <mode>` | Machine mode: `laser`, `pen` | `laser` |
| `--feed <n>` | Cutting/drawing feed rate | `1000` |
| `--power <n>` | Laser power (S value) | `1000` |
| `--scale <n>` | Units per pixel | `1` |
| `--units <u>` | `mm`, `in` | `mm` |
| `--threshold <cutoff>` | Binarise cutoff `0`–`255`, or `auto` | `auto` |
| `--white-on-black` | The line is light on a dark ground | off |
| `--simplify <px>` | Path simplification tolerance | `1` |
| `--adaptive` | Binarise against each pixel's own neighbourhood (Bradley–Roth) | off |
| `--adaptive-window <px>` | Neighbourhood side for `--adaptive`; `0` = an eighth of the shorter side | `0` |
| `--adaptive-t <pct>` | Percent below the local mean that counts as ink | `15` |
| `--json` | Machine-readable output on stdout | off |

```
$ vecline gcode logo-tux.png -o tux.gcode --tool pen
✓ tux.gcode  pen G-code  5 toolpath(s)  549 B
```

### `animate`

`vecline animate [options] <input>` — traces an animated GIF or WebP into one SVG driven by a CSS keyframe flipbook. One shared palette across all frames, no JavaScript. Output defaults to `<input>.svg`.

| Option | Effect | Default |
|---|---|---|
| `-o, --output <file>` | Output SVG path | `<input>.svg` |
| `-c, --colors <n>` | Palette size shared across frames | `16` |
| `--max-frames <n>` | Cap frames (sampled evenly) to bound size | — |
| `--fps <n>` | Playback rate when the source carries no delays | `10` |
| `--no-loop` | Freeze on the first frame (no animation) | loops |
| `--minify` | Minify the assembled SVG | off |
| `--json` | Machine-readable output on stdout | off |

On a 4-frame 64×64 GIF whose frames each carry a 100 ms delay:

```
$ vecline animate spin.gif -o spin.svg -c 8
✓ spin.svg  64×64  4 frames  0.40s loop  1.9 KB
```

The loop length is the sum of the source's own frame delays; a frame with no delay, or a delay of zero, counts as 100 ms — which is what browsers clamp to, and why four 100 ms frames give a 0.40 s loop. `--no-loop` keeps the same frame count in the report but writes only frame 0, which is why the file collapses to 365 B on the same input.

---

## Vector to raster

### `rasterize`

`vecline rasterize [options] <input>` — alias `render`. Renders an SVG to PNG, JPEG, WebP, AVIF, TIFF or GIF, exactly at whatever resolution you ask for. Output defaults to `<input>.png`. **Help is `--help`; `-h` is `--height`.**

| Option | Effect | Default |
|---|---|---|
| `-o, --output <file>` | Output path | `<input>.png` |
| `-w, --width <px>` | Output width | intrinsic |
| `-h, --height <px>` | Output height | intrinsic |
| `-s, --scale <factor>` | Uniform zoom | `1` |
| `--dpi <n>` | Resolution for physical units | — |
| `-b, --background <color>` | Paint under the artwork | transparent |
| `-f, --format <fmt>` | Output format | inferred from extension |
| `-q, --quality <n>` | Lossy encoder quality | `92` |
| `--lossless` | Lossless WebP/AVIF | off |
| `--effort <n>` | Encoder effort (PNG 0–9, WebP 0–6, AVIF 0–9) | — |
| `--shape-rendering <mode>` | `optimizeSpeed`, `crispEdges`, `geometricPrecision` | `geometricPrecision` |
| `--text-rendering <mode>` | `optimizeSpeed`, `optimizeLegibility`, `geometricPrecision` | `optimizeLegibility` |
| `--image-rendering <mode>` | `optimizeQuality`, `optimizeSpeed` | `optimizeQuality` |
| `--font-dir <dir...>` | Extra font directories | — |
| `--default-font <family>` | Fallback font family | — |
| `-t, --transparent [color]` | Make the background transparent; detects the colour when omitted | off |
| `--bg-tolerance <n>` | How far a pixel may sit from the background colour (Oklab distance) | — |
| `--bg-everywhere` | Remove matching pixels anywhere, not just from the edge inwards | off |
| `--feather` | Fade the cut instead of a hard edge | off |
| `--verify` | Re-decode the encoded file and report what the encoder cost | off |
| `--json` | Machine-readable output on stdout | off |

`--verify` here answers a different question from `vectorize --verify`: it decodes the file that was just written and compares it to the framebuffer that was rendered, so the score is the encoder's error alone.

```
$ vecline rasterize vector-tiger.svg -o tiger.png -w 800 --verify
✓ tiger.png  800×800  png  146.0 KB
  · SVG intrinsic size 900×900

Encoding fidelity  bit-exact (lossless)
  PSNR        ∞
  SSIM        1.000000 (luma 1.000000)
  RMSE        0.0000
```

---

## Converting

### `convert`

`vecline convert [options] <input> <output>` — converts in whichever direction the two file extensions imply. This is the one command that reaches the vector export formats: `.svg`, `.dxf`, `.eps` and `.pdf` out. **Help is `--help`; `-h` is `--height`.**

| Option | Effect | Default |
|---|---|---|
| `-m, --mode <mode>` | Strategy for raster → SVG: `auto`, `lossless`, `pixel`, `trace`, `embed` | `auto` |
| `-p, --preset <preset>` | `auto`, `logo`, `lineart`, `poster`, `photo`, `detailed`, `pixelart`, `exact` | `auto` |
| `-c, --colors <n>` | Palette size | preset |
| `--tolerance <px>` | Outline simplification tolerance | preset |
| `--precision <n>` | Decimals kept in path coordinates | — |
| `-w, --width <px>` | Output width for SVG → raster | intrinsic |
| `-h, --height <px>` | Output height for SVG → raster | intrinsic |
| `-s, --scale <factor>` | Uniform zoom | `1` |
| `-b, --background <color>` | Background colour | — |
| `-q, --quality <n>` | Lossy encoder quality | `92` |
| `-l, --lossless` | Bit-exact or fail | off |
| `-t, --transparent [color]` | Make the background transparent; detects the colour when omitted | off |
| `--bg-tolerance <n>` | Oklab distance allowed from the background colour | — |
| `--bg-everywhere` | Remove matching pixels anywhere | off |
| `--feather` | Fade the cut instead of a hard edge | off |
| `--cmyk` | Emit CMYK colours for `.pdf`/`.eps` output (print/prepress) | off |
| `--units <unit>` | Physical unit to declare in `.dxf` output: `mm`, `cm`, `in`, `m` | — |
| `--physical-width <n>` | Width of the finished part in `--units`, so it cuts at a known size | — |
| `--verify` | Measure the result | off |
| `--json` | Machine-readable output | off |

**Worked example.** A DXF that declares its own physical size, so the machine cuts it at 120 mm rather than at whatever the importer guesses:

```
$ vecline convert logo-tux.png tux.dxf --units mm --physical-width 120
  Physical size: 120mm × 142.19mm (declared via $INSUNITS)
✓ tux.dxf  DXF  16 colour path(s)  217.8 KB
```

The same file to prepress EPS, and an SVG back down to a raster:

```
$ vecline convert logo-tux.png tux.eps --cmyk
✓ tux.eps  EPS  16 colour path(s)  151.5 KB

$ vecline convert vector-tiger.svg tiger512.png -w 512
✓ tiger512.png  512×512  png  85.8 KB
  · SVG intrinsic size 900×900
```

### `batch`

`vecline batch [options] <patterns...>` — converts many files at once from glob patterns, in parallel.

| Option | Effect | Default |
|---|---|---|
| `-o, --out-dir <dir>` | Destination directory | **required** |
| `--to <ext>` | Target extension | `svg` |
| `-m, --mode <mode>` | `auto`, `lossless`, `pixel`, `trace`, `embed` | `auto` |
| `-p, --preset <preset>` | `auto`, `logo`, `lineart`, `poster`, `photo`, `detailed`, `pixelart`, `exact` | `auto` |
| `-c, --colors <n>` | Palette size | preset |
| `-q, --quality <n>` | Lossy encoder quality | `92` |
| `-l, --lossless` | Bit-exact or fail | off |
| `-t, --transparent [color]` | Make the background transparent; detects the colour when omitted | off |
| `--concurrency <n>` | Parallel workers | `4` |
| `--verify` | Measure every result | off |
| `--summary <file>` | Write a Markdown report (sizes + savings) — point it at `$GITHUB_STEP_SUMMARY` in CI | — |
| `--json` | Machine-readable output | off |

```
$ vecline batch "batchin/*.png" -o batchout --to svg --verify --summary summary.md
2 files → batchout

✓ logo-tux.svg  265×314  embed mode  1 shape  11.6 KB → 15.9 KB  639 ms
  ...
✓ alpha-dice.svg  800×600  embed mode  1 shape  219.3 KB → 292.8 KB  1340 ms
  ...
2 succeeded, 0 failed.
```

`summary.md` from that run, ready to paste into a job summary:

```markdown
## vecline

2 converted. Total 230.9 KB → 308.6 KB (+33.6%).

| File | Output | In | Out | Change |
|---|---|--:|--:|--:|
| logo-tux.png | logo-tux.svg | 11.6 KB | 15.9 KB | +36.4% |
| alpha-dice.png | alpha-dice.svg | 219.3 KB | 292.8 KB | +33.5% |
```

The report is honest about growth. Both files went *up* in size, because `auto` measured that an exact embedded copy beat the traced alternative on both size and accuracy — the SVG wrapper is the overhead you paid for.

---

## SVG utilities

### `optimize`

`vecline optimize [options] <input>` — alias `minify`. Strips the prologue and comments, rounds coordinates and drops attributes at their default value. Render-preserving.

| Option | Effect | Default |
|---|---|---|
| `-o, --output <file>` | Output path | `<input>.min.svg` — the input is not touched |
| `--precision <n>` | Decimals to keep | `2` |
| `--json` | Machine-readable output on stdout | off |

```
$ vecline optimize vector-tiger.svg -o tiger.min.svg
✓ tiger.min.svg  67.0 KB → 61.6 KB  (−8.1%)
```

### `sprite`

`vecline sprite [options] <inputs...>` — packs images and SVGs into one `<symbol>` sheet, each referenced by `<use href="#id">`. The symbol id comes from each input's filename stem.

| Option | Effect | Default |
|---|---|---|
| `-o, --output <file>` | Output sprite path | `sprite.svg` |
| `--minify` | Minify the sheet | off |
| `--json` | Machine-readable output on stdout | off |

```
$ vecline sprite tux-center.svg vector-tiger.svg -o sprite.svg
✓ sprite.svg  2 symbols  67.8 KB
  use: <svg><use href="#tux-center"/></svg>
```

### `component`

`vecline component [options] <input>` — turns a raster image or SVG into a framework component. Output defaults to `<Name>.<ext>`.

| Option | Effect | Default |
|---|---|---|
| `-o, --output <file>` | Output path | `<Name>.<ext>` |
| `-f, --framework <fw>` | `react`, `vue`, `svelte`, `solid` | `react` |
| `-n, --name <name>` | Component name | `Icon` |
| `--current-color` | Use `currentColor` for solid fills, so CSS `color` drives it | off |
| `--js` | Emit JavaScript instead of TypeScript | TypeScript |
| `--json` | Machine-readable output on stdout | off |

```
$ vecline component logo-tux.png -n TuxIcon -o TuxIcon.tsx
✓ TuxIcon.tsx  react component "TuxIcon"  123.9 KB
```

---

## Documents

### `pdf`

`vecline pdf [options] <inputs...>` — combines images into one multi-page PDF, one image per page. It assembles the PDF itself, so it needs no external engine.

| Option | Effect | Default |
|---|---|---|
| `-o, --output <file>` | Output PDF path | **required** |
| `--dpi <n>` | Page resolution used to size each page (pixels per inch) | `96` |
| `-q, --quality <n>` | JPEG quality for the embedded page images | `85` |
| `--json` | Machine-readable output | off |

```
$ vecline pdf logo-tux.png photo-cat.jpg -o pages.pdf
✓ pages.pdf  2 pages  223.8 KB
```

### `doc`

`vecline doc [options] <input>` — renders a document to images, one file per page. Accepts PDF, SVG, and Office formats (`docx`, `xlsx`, `pptx` and their ODF siblings).

| Option | Effect | Default |
|---|---|---|
| `-o, --output <dir>` | Output directory | alongside the input |
| `-f, --format <fmt>` | Per page: `png`, `jpeg`, `webp`, `avif`, `tiff` — or `svg` to vectorise each page | `png` |
| `--dpi <n>` | Render resolution in DPI (overrides `--scale`) | — |
| `--scale <n>` | Scale relative to native size | `2` for a PDF (≈144 dpi), `1` for an SVG |
| `--pages <spec>` | Pages to render, 1-based, e.g. `"1,3-5"` | all |
| `-q, --quality <n>` | Lossy encoder quality | — |
| `--json` | Machine-readable output on stdout | off |

`--pages` applies to the PDF rendering stage. An SVG is always one page; an Office document is converted to PDF first, so a page spec applies to it too. Pages are labelled by their real page number, so `--pages 3-5` writes `doc-3`, `doc-4`, `doc-5`.

**External tools.** An SVG page is rendered in-process. A PDF page needs the optional `mupdf` package (pure WASM, no native binary), which is *not* a dependency of vecline — the error says so verbatim: `PDF rendering needs the optional 'mupdf' package (pure WASM, no native binary). Install it with:  npm i mupdf`. An Office input goes through LibreOffice to PDF first and then through mupdf, so `doc report.docx` needs both, and `doc report.svg` needs neither. See [`office`](#office) for what happens when LibreOffice is missing.

```
$ vecline doc pages.pdf -o pages-out --dpi 96
✓ PDF pages.pdf → 2 images in pages-out
  pages-1.png  265×314
  pages-2.png  1600×1598

$ vecline doc vector-tiger.svg -o tigerpages --scale 0.5
✓ SVG vector-tiger.svg → 1 image in tigerpages
  vector-tiger.png  450×450
```

The same PDF with no `--dpi` and no `--scale` renders larger, because the PDF path defaults to scale 2:

```
$ vecline doc pages.pdf -o pd-default
✓ PDF pages.pdf → 2 images in pd-default
  pages-1.png  398×471
  pages-2.png  2400×2397
```

### `office`

`vecline office [options] <inputs...>` — converts Office documents to and from PDF, and between Office formats, by driving the LibreOffice you already have. Accepts `docx`, `xlsx`, `pptx`, `odt`, `ods`, `odp`, `rtf`, `html`, `csv`, `txt` and `pdf`.

| Option | Effect | Default |
|---|---|---|
| `-o, --output <path>` | Output file (single input) — or output directory when `--to` is given | **required** |
| `--to <fmt>` | Target format for batch mode, e.g. `pdf`, `docx`; writes `<outdir>/<stem>.<fmt>` per input | — |
| `--soffice <path>` | Path to the LibreOffice `soffice` binary | auto-detected |
| `--timeout <s>` | Conversion timeout in seconds | `120` |
| `--json` | Machine-readable output | off |

**External tool: LibreOffice.** Nothing is bundled, which is why the install stays small. Detection order is `$VECLINE_SOFFICE` or `$SOFFICE_PATH` (used only when that path exists), then the platform's usual install paths (`C:\Program Files\LibreOffice\program\soffice.exe` and the `(x86)` variant on Windows, `/Applications/LibreOffice.app/Contents/MacOS/soffice` on macOS, `/usr/bin/soffice`, `/usr/bin/libreoffice`, `/usr/local/bin/soffice`, `/snap/bin/libreoffice`, `/opt/libreoffice/program/soffice` on Linux), then a bare `soffice` on PATH.

When it is absent the command exits `1` and says how to fix it:

```
$ vecline office note.txt -o note.pdf
error LibreOffice was not found. vecline drives your local LibreOffice for Office⇄PDF conversion — nothing is bundled, so the install stays tiny. Install it from https://www.libreoffice.org/ (or `brew install --cask libreoffice`, `apt install libreoffice`), or point VECLINE_SOFFICE at the soffice binary.
```

In batch mode (`--to`) a file that fails is recorded and the run continues, so a 50-file job never dies on file 30. Two inputs that would land on the same output name are disambiguated rather than silently overwritten.

---

## Image editing

### `edit`

`vecline edit [options] <input>` — resize, rotate, crop and tone adjustments on a raster image.

| Option | Effect | Default |
|---|---|---|
| `-o, --output <file>` | Output path. Omitted, it **rewrites the input in place**, in the same format | in place |
| `--resize <WxH>` | Resize, e.g. `800x600`, `800x`, `x600` | — |
| `--fit <mode>` | How resize reconciles a differing aspect ratio: `cover`, `contain`, `fill`, `inside`, `outside` | — |
| `--rotate <deg>` | Rotate clockwise; multiples of 90 are lossless | — |
| `--flip` | Mirror top-to-bottom | off |
| `--flop` | Mirror left-to-right | off |
| `--crop <x,y,w,h>` | Crop to a pixel region | — |
| `--trim` | Auto-crop a uniform border | off |
| `--blur <sigma>` | Gaussian blur | — |
| `--sharpen <sigma>` | Unsharp mask | — |
| `--median <size>` | Median filter — denoise without softening edges | — |
| `--clahe <WxH>` | Contrast-limited adaptive histogram equalisation, e.g. `8x8` | — |
| `--gamma <g>` | Gamma correction, 1.0–3.0 | — |
| `--grayscale` | Desaturate to greyscale | off |
| `--negate` | Photographic negative | off |
| `--sepia` | Sepia tone (a 3×3 channel recombination) | off |
| `--normalize` | Stretch contrast to the full range | off |
| `--threshold <n>` | Binarise at this luminance, 0–255 | — |
| `--tint <color>` | Tint toward a colour, preserving alpha | — |
| `--dilate <px>` | Grow foreground (morphological dilation) | — |
| `--erode <px>` | Shrink foreground (morphological erosion) | — |
| `--brightness <factor>` | Brightness multiplier (1 = unchanged) | `1` |
| `--saturation <factor>` | Saturation multiplier (1 = unchanged) | `1` |
| `--hue <deg>` | Hue rotation in degrees | `0` |
| `--lightness <n>` | Additive lightness | `0` |
| `--unflatten` | Make pure-white pixels transparent | off |
| `-b, --background <color>` | Flatten transparency onto this colour | — |
| `-q, --quality <n>` | Lossy encoder quality | `92` |
| `--json` | Machine-readable output on stdout | off |

```
$ vecline edit photo-cat.jpg -o cat-small.jpg --resize 640x --grayscale
✓ cat-small.jpg  1600×1598 → 640×639  jpeg  54.6 KB
```

### `crop`

`vecline crop [options] <input>` — crops to an aspect ratio while keeping the interesting subject rather than the geometric centre. **Help is `--help`; `-h` is `--height`.**

| Option | Effect | Default |
|---|---|---|
| `-o, --output <file>` | Output path | `<input>-crop.<ext>` |
| `-a, --aspect <w:h>` | Target aspect ratio, e.g. `1:1`, `16:9`, `4:5` | `1:1` |
| `-w, --width <px>` | Exact output width | — |
| `-h, --height <px>` | Exact output height | — |
| `--min-scale <n>` | Smallest window as a fraction of the max fitting window | — |
| `-q, --quality <n>` | Lossy encoder quality | — |
| `--json` | Machine-readable output on stdout | off |

The report names the window it chose, so you can see it did not take the centre:

```
$ vecline crop photo-cat.jpg -a 16:9 -o cat-wide.jpg
✓ cat-wide.jpg  1600×1598 → crop 1600×900 @ (0,504) → 1600×900  177.2 KB
```

A centred 900px-tall window on a 1598px-tall image would have started at y=349. It picked y=504.

---

## Web assets

### `favicon`

`vecline favicon [options] <input>` — a full favicon and PWA icon set, a manifest, and the `<head>` markup, from one image. Square sources work best.

| Option | Effect | Default |
|---|---|---|
| `-o, --out-dir <dir>` | Output directory | `.` |
| `-n, --name <name>` | App name for the manifest | `App` |
| `--theme-color <color>` | Manifest `theme_color` | `#ffffff` |
| `--background-color <color>` | Manifest `background_color` | `#ffffff` |
| `--json` | Machine-readable output on stdout | off |

Note this command uses `-o, --out-dir`, not `--output`.

```
$ vecline favicon logo-tux.png -o icons -n Tux
✓ 6 icon files → icons
  · favicon.ico  6.2 KB
  · apple-touch-icon.png  27.3 KB
  · icon-192.png  30.4 KB
  · icon-512.png  148.3 KB
  · icon-maskable-512.png  105.7 KB
  · manifest.webmanifest  470 B

Paste into <head>:
<link rel="icon" href="/favicon.ico" sizes="any">
<link rel="icon" type="image/png" href="/icon-192.png">
<link rel="apple-touch-icon" href="/apple-touch-icon.png">
<meta name="theme-color" content="#ffffff">
<link rel="manifest" href="/manifest.webmanifest">
```

### `responsive`

`vecline responsive [options] <input>` — a variant set plus the `<picture>` element that selects between them.

| Option | Effect | Default |
|---|---|---|
| `-o, --out-dir <dir>` | Output directory | `.` |
| `--widths <list>` | Comma-separated target widths | `320,640,960,1280` |
| `--formats <list>` | Comma-separated formats, best first | `avif,webp,jpeg` |
| `-q, --quality <n>` | Lossy quality | `74` |
| `--alt <text>` | Alt text for the `<img>` | `""` |
| `--json` | Machine-readable output on stdout | off |

```
$ vecline responsive photo-cat.jpg -o resp --widths 320,640
✓ 6 variants → resp

Markup:
<picture>
  <source type="image/avif" srcset="photo-cat-320.avif 320w, photo-cat-640.avif 640w" sizes="100vw">
  <source type="image/webp" srcset="photo-cat-320.webp 320w, photo-cat-640.webp 640w" sizes="100vw">
  <img src="photo-cat-640.jpg" srcset="photo-cat-320.jpg 320w, photo-cat-640.jpg 640w" sizes="100vw" alt="" loading="lazy" decoding="async">
</picture>
```

The last format in `--formats` becomes the `<img>` fallback; the ones before it become `<source>` elements in order.

### `placeholder`

`vecline placeholder [options] <input>` — a lazy-load placeholder. Prints to stdout unless `-o` is given.

| Option | Effect | Default |
|---|---|---|
| `-f, --format <fmt>` | `blurhash` or `svg` | `blurhash` |
| `-o, --output <file>` | Write to a file (SVG); otherwise printed to stdout | stdout |
| `--json` | Machine-readable output on stdout | off |

```
$ vecline placeholder photo-cat.jpg
LYLDf7IA~ps+^+x]S5WXxvW=M|kC
```

### `palette`

`vecline palette [options] <input>` — a perceptual dominant-colour palette with each colour's share of the image.

| Option | Effect | Default |
|---|---|---|
| `-c, --colors <n>` | Palette size | `6` |
| `--css` | Emit CSS custom properties instead of JSON | off |
| `--json` | Machine-readable output on stdout | off |

```
$ vecline palette logo-tux.png
logo-tux.png  6 colours
  #fcfcfa  32.8%
  #030305  30.7%
  #f0bb0f  19.6%
  #b98522  7.8%
  #574630  4.9%
  #c4c3c2  4.1%

$ vecline palette logo-tux.png --css
:root {
  --color-1: #fcfcfa;
  --color-2: #030305;
  --color-3: #f0bb0f;
  --color-4: #b98522;
  --color-5: #574630;
  --color-6: #c4c3c2;
}
```

---

## Measurement

These three are the reason the project exists: they let you check a claim instead of believing one.

### `verify`

`vecline verify [options] <reference> <candidate>` — scores two images against each other. Either side may be a raster or an SVG, in any combination; an SVG is rendered before comparison.

| Option | Effect | Default |
|---|---|---|
| `--alpha-mode <mode>` | How to treat colour under transparency: `premultiplied`, `straight` | `premultiplied` |
| `-b, --background <color>` | Flattening colour for CIEDE2000 | white (`255,255,255,255`) |
| `-w, --width <px>` | Render both at this width first | native |
| `--fail-under <ssim>` | Exit `2` if SSIM falls below this | — |
| `--json` | Machine-readable output | off |

```
$ vecline verify logo-tux.png tux.svg
logo-tux.png vs tux.svg  265×314

Result  bit-exact (lossless)
  PSNR        ∞
  SSIM        1.000000 (luma 1.000000)
  RMSE        0.0000
```

`--fail-under` is the CI gate:

```
$ vecline verify logo-tux.png tux.svg --fail-under 0.99 ; echo $?
0
$ vecline verify logo-tux.png tux-center.svg --fail-under 0.99
...
fail mean SSIM 0.487213 is below --fail-under 0.99
$ echo $?
2
```

An approximate result reports what it actually cost, rather than rounding up to "perfect":

```
$ vecline vectorize small.jpg -o small.svg --mode trace --preset photo --verify
✓ small.svg  172×178  trace mode  48 shapes  8.8 KB → 89.1 KB  347 ms

Accuracy  64.69% pixels exact
  PSNR        45.83 dB
  SSIM        0.995889 (luma 0.999150)
  RMSE        1.3037
  CIEDE2000   mean 0.437  p95 2.030  max 6.856
  Max channel 24/255
```

### `diff`

`vecline diff [options] <reference> <candidate>` — paints a CIEDE2000 heatmap of where two images differ, for visual regression.

| Option | Effect | Default |
|---|---|---|
| `-o, --output <file>` | Heatmap output path | `diff.png` |
| `-t, --threshold <de>` | CIEDE2000 above which a pixel counts as changed | `2` |
| `-w, --width <px>` | Render both at this width first | native |
| `--fail-over <fraction>` | Exit `2` if the changed fraction exceeds this (0–1) | — |
| `--json` | Machine-readable output | off |

The threshold is perceptual, not per-channel — the default of 2 is the just-noticeable difference the implementation documents. A change in alpha is scaled onto the same ΔE axis, so one threshold governs both a colour shift and a pixel appearing or disappearing.

```
$ vecline diff small.jpg small.svg -o small-diff.png
small.jpg vs small.svg  30616 px
  1602 changed (5.233%)
  ΔE max 6.86  mean 0.437  ·  SSIM 0.995889  ·  heatmap → small-diff.png
```

### `extract`

`vecline extract [options] <input.svg>` — recovers the original bitmap from an SVG produced by `embed` mode, and proves it is unchanged. The output extension defaults to the media type recorded in the SVG. A digest mismatch, or an `--against` file that differs, exits `2`.

| Option | Effect | Default |
|---|---|---|
| `-o, --output <file>` | Output path | the recorded media type |
| `--against <file>` | Also compare byte-for-byte against this file | — |
| `--json` | Machine-readable output | off |

```
$ vecline extract tux.svg -o recovered.png --against logo-tux.png
✓ recovered.png  image/png  11.6 KB
  sha256   e4f4c8010312078a37ca1797a8c9eaa5156d0fec407d7875522ca31a3d78c586
  digest   matches the value recorded when the SVG was written
  payload  the original file, preserved byte for byte
  vs source byte-identical to logo-tux.png
```

The digest was written into the SVG at conversion time, so the first three lines are self-verifying without the original. `--against` adds the independent check.

### `info`

`vecline info [options] <input>` — inspects a file and recommends a strategy. The recommendation is derived from two measurements: how many distinct colours the image has, and its run density (the proportion of horizontal pixel runs, which is what decides whether `pixel` mode produces sane geometry rather than one rectangle per pixel).

| Option | Effect | Default |
|---|---|---|
| `--json` | Machine-readable output | off |

```
$ vecline info logo-tux.png
logo-tux.png  11.6 KB
  format     png
  size       265×314
  space      srgb
  alpha      yes
  colours    194
  run density 17.4%
  best mode  trace (approximate) or embed (exact)
```

A flatter image gets a different verdict. Rasterising one of the repo's own vector sources makes this reproducible:

```
$ vecline rasterize vector-source.svg -o flat.png -w 600
✓ flat.png  600×600  png  15.1 KB

$ vecline info flat.png
flat.png  15.1 KB
  format     png
  size       600×600
  space      srgb
  alpha      yes
  colours    57
  run density 3.1%
  best mode  pixel — bit-exact vector output is achievable
```

And `vectorize` agrees with `info`, for the same two reasons:

```
$ vecline vectorize flat.png -o flat.svg --verify
✓ flat.svg  600×600  pixel mode  56 shapes  15.1 KB → 96.0 KB  218 ms
  · Auto-selected pixel mode: 57 distinct colours, 3.1% run density. Output is bit-exact.

Accuracy  bit-exact (lossless)
  PSNR        ∞
  SSIM        1.000000 (luma 1.000000)
  RMSE        0.0000
```

56 paths for 57 colours because one of those colours is full transparency, which needs no path. Flatten the same artwork onto white and the count matches exactly: 57 colours, 57 shapes.

An SVG input gets the short report — there is nothing to recommend:

```
$ vecline info vector-tiger.svg
vector-tiger.svg  67.0 KB
  kind       SVG
  intrinsic  900×900
```

---

## Servers

### `mcp`

`vecline mcp` — starts the MCP server on stdio, exposing vecline as tools for AI agents and IDEs. No options beyond `-h, --help`.

```
$ echo '{"jsonrpc":"2.0","id":1,"method":"initialize","params":{"protocolVersion":"2024-11-05","capabilities":{},"clientInfo":{"name":"probe","version":"0"}}}' | vecline mcp
{"jsonrpc":"2.0","id":1,"result":{"protocolVersion":"2024-11-05","capabilities":{"tools":{}},"serverInfo":{"name":"vecline","version":"1.46.0"}}}
```

`tools/list` returns twelve: `vectorize`, `convert`, `centerline`, `measure`, `diff`, `crop`, `palette`, `placeholder`, `image_info`, `doc_to_images`, `office_convert`, `images_to_pdf`.

### `serve`

`vecline serve [options]` — runs the local conversion bridge, so [Vecline Studio](https://vecline.xyz) in the browser can use your LibreOffice. The file goes to your own machine and never to a server.

| Option | Effect | Default |
|---|---|---|
| `-p, --port <n>` | Port to listen on (loopback only) | `7654` |
| `--allow-origin <origin...>` | Additional browser origins permitted to connect | — |
| `--token <secret>` | Shared secret — visible in the process table, so prefer the alternatives below | — |
| `--token-file <path>` | Read the shared secret from this file | — |
| `--soffice <path>` | LibreOffice binary, when it is not on PATH | auto-detected |

The secret may also come from `VECLINE_TOKEN`. The listener binds loopback only. There is no `--json` here.

```
$ vecline serve --port 7799
✓ vecline serve — http://127.0.0.1:7799
  Loopback only. Vecline Studio at https://vecline.xyz can now convert Office documents
  through this process — the file goes to your own machine, never to a server.
  LibreOffice was not found — install it from libreoffice.org, or pass --soffice <path>.
  Ctrl-C to stop.
```

The bridge starts either way and reports its capabilities honestly, so the browser can grey out what it cannot do:

```
$ curl -s http://127.0.0.1:7799/health
{"name":"vecline","version":"1.46.0","capabilities":{"office":false,"formats":["pdf","docx","doc","odt","rtf","txt","html","xlsx","xls","ods","csv","pptx","ppt","odp"]}}
```

`"office": false` is this machine, which has no LibreOffice installed. With one present it reports `true` and the format list becomes actionable.

---

## Environment variables

| Variable | Read by | Effect |
|---|---|---|
| `VECLINE_SOFFICE` | `office`, `doc`, `serve`, `mcp` | Path to the `soffice` binary, checked before the platform's default locations. Used only if the path exists |
| `SOFFICE_PATH` | same | Fallback alias for the above |
| `VECLINE_TOKEN` | `serve` | Shared secret for the bridge, instead of `--token` |
| `VECLINE_DEBUG` | all | Print a stack trace after the error message, for errors that propagate out of a command |

## See also

- [[Home]]
- [[API Reference]]
- [[Modes and Presets]]
- [[Measuring Quality]]