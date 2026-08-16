Every message quoted below was produced by running the code, not read off a doc comment. Numbers were measured on Windows 11, Node v26.5.0, vecline 1.46.0, sharp 0.35.3, @resvg/resvg-js 2.6.2. Your absolute sizes will differ; the ratios are the point.

## Start here

Three things turn a confusing failure into a legible one.

| Do this | What it gives you |
| --- | --- |
| `vecline info <file>` | Colour count, run density, and the mode it would pick — before you convert anything |
| `--json` (every command but `mcp` and `serve`) | The machine-readable result. On `vectorize` it also carries `notes` — the sentences explaining what was chosen and why |
| `VECLINE_DEBUG=1` | Prints the stack trace for any error that reaches the top-level handler |

```
$ vecline info flat-ui.png
flat-ui.png  2.2 KB
  format     png
  size       256×256
  space      srgb
  alpha      yes
  colours    4
  run density 1.0%
  best mode  pixel — bit-exact vector output is achievable
```

`VECLINE_DEBUG` only adds a stack for errors thrown up to the CLI's top-level `catch`. Argument-validation failures go through `fail()`, which prints one line and exits directly, by design.

---

## `expects a decoded RasterImage`

The single most common API mistake. The library takes **decoded pixels**, not file bytes.

```
TypeError: trace() expects a decoded RasterImage ({ width, height, data }), but got
a Buffer of 11913 bytes. `width`/`height` must be integers, saw undefinedxundefined.
Encoded file bytes must be decoded first — use the `vecline` CLI, or decode to RGBA8 yourself.
```

**Why the check exists.** The tracers read `source.width` / `source.height` arithmetically and never re-read them. A missing width does not throw — it propagates as `NaN` all the way to the serialiser and comes back out as `<svg width="undefined" viewBox="0 0 undefined undefined">`: a structurally invalid document that renders as nothing, from a call that reported success. A library whose claim is that its output is measured cannot also emit unmeasurable garbage silently, so the boundary rejects it up front.

**The fix.**

```js
import { decodeRaster, trace } from 'vecline';

const { image } = await decodeRaster('logo.png');   // { width, height, data }
const { svg } = trace(image);                        // not the file bytes
```

`decodeRaster` takes a path or a `Uint8Array` and returns `{ image, meta, bytes }`. In a browser, `ImageData` from a canvas is already the right layout — straight (non-premultiplied) RGBA8 — and can be handed over directly.

The second sentence of the message tells you which invariant failed:

| Second sentence | What you passed |
| --- | --- |
| `` It is not an object. `` | `null` or `undefined` |
| `` `width`/`height` must be integers, saw undefinedxundefined. `` | File bytes (`Buffer`, `Uint8Array`), or an object with no dimensions |
| `` `width`/`height` must be positive, saw 0x0. `` | A zero-sized image |
| `` `data` is not a typed array. `` | `data` was an array, string, or missing |
| `` `data` must be exactly width*height*4 = 400 bytes, saw 100. `` | Wrong-length buffer — often RGB instead of RGBA, or a stale buffer after a resize |

The length check matters more than it looks: a short buffer reads past its end as zeroes and would otherwise trace a partly-black image without complaint.

Functions that enforce this: `trace`, `vectorizeExact`, `vectorizeExactContours`, `centerlineTrace`, `centerlinePolylines`.

---

## Native module load failures

`sharp` (libvips) and `@resvg/resvg-js` are **optional dependencies**, and both are imported *statically*. If either is absent or fails to `dlopen`, the failure happens at import time, before any of your code runs. With `sharp` blocked at resolution, importing the main entry point fails like this:

```
ERR_MODULE_NOT_FOUND | Cannot find package 'sharp' imported from …/dist/esm/io/decode.js
```

or, when the package installed but its native binary did not match the platform, sharp's own message:

```
Could not load the "sharp" module using the <platform> runtime
Possible solutions:
- Ensure optional dependencies can be installed:
    npm install --include=optional sharp
…
```

### Which entry point needs what

Verified by walking the static import graph of the built output:

| Import | Modules reached | External dependencies |
| --- | --- | --- |
| `vecline` | 60 | `sharp`, `@resvg/resvg-js`, and Node built-ins (`node:fs`, `node:fs/promises`, `node:path`, `node:crypto`, `node:child_process`, `node:os`) |
| `vecline/core` | 46 | none — zero external and zero `node:` imports |
| `vecline/vectorize` | 17 | none |
| `vecline/metrics` | 5 | none |
| `vecline/formats` | 7 | none |
| `vecline/codecs` | 1 | none |
| `vecline/ops` | 1 | `sharp` |

So if you are bundling for a browser, Deno, Bun, an edge runtime, or a container where native modules are a problem, **import `vecline/core`**. With `sharp` and `@resvg/resvg-js` deliberately blocked by a resolve hook, `import('vecline')` throws `ERR_MODULE_NOT_FOUND` while `import('vecline/core')` still resolves, exposes 105 exports, and `vectorizeExact` still returns an SVG.

What you lose with `core`: reading PNG/JPEG/WebP files, re-encoding bitmaps, rendering an SVG back to pixels — and therefore `--verify` and the verified lossless guarantee, which need a renderer to measure against. The BMP, ICO, PNM and TGA decoders *are* in `core`; they are implemented from scratch in this package and need nothing external.

### Common causes

- `npm ci --omit=optional` / `--no-optional`. This is the usual one in CI, and it is silent until the first import.
- A lockfile built on one platform and installed on another. sharp ships per-platform packages (`@img/sharp-win32-x64` and friends); a lockfile that only records one will not install the other. See <https://sharp.pixelplumbing.com/install> for the `--os` / `--cpu` / `--libc` install flags.
- Alpine/musl images without the musl build.
- Node older than the package's floor. `engines` requires **Node >= 18.17**.

---

## Documents: LibreOffice and mupdf

Neither engine is bundled. The document commands drive **your** local copy, in a child process, with nothing uploaded anywhere.

### LibreOffice is not installed

```
error LibreOffice was not found. vecline drives your local LibreOffice for Office⇄PDF
conversion — nothing is bundled, so the install stays tiny. Install it from
https://www.libreoffice.org/ (or `brew install --cask libreoffice`, `apt install
libreoffice`), or point VECLINE_SOFFICE at the soffice binary.
```

vecline looks for `soffice` in this order:

1. `$VECLINE_SOFFICE`, then `$SOFFICE_PATH` (either, only if the path exists)
2. Platform defaults — `C:\Program Files\LibreOffice\program\soffice.exe` and the `(x86)` variant on Windows; `/Applications/LibreOffice.app/Contents/MacOS/soffice` on macOS; `/usr/bin/soffice`, `/usr/bin/libreoffice`, `/usr/local/bin/soffice`, `/snap/bin/libreoffice`, `/opt/libreoffice/program/soffice` on Linux
3. Bare `soffice` on `PATH`

If your install is somewhere else, `export VECLINE_SOFFICE=/path/to/soffice`. There is also a `--soffice <path>` flag, but only on `office` and `serve` — `doc` takes the environment variable or nothing.

Two other LibreOffice-shaped failures:

- `LibreOffice produced no PDF — the conversion from .xyz to .pdf may be unsupported.` — LibreOffice ran and exited cleanly but wrote nothing for that format pair.
- `LibreOffice conversion failed.` — it ran and errored. The underlying `Command failed: …` text is attached as the error's `cause` rather than the message, because it carries absolute paths (and therefore your username) and must not travel over the `vecline serve` bridge. Nothing in the CLI prints it: the top-level handler writes `err.message`, and `VECLINE_DEBUG` adds `err.stack`, which does not include a cause. Read `error.cause` yourself if you are calling `convertOffice` from the API.

### PDF input needs mupdf

```
error PDF rendering needs the optional 'mupdf' package (pure WASM, no native binary).
Install it with:  npm i mupdf
```

`npm i mupdf` fixes it. It is pure WASM, so there is no native binary to mismatch.

### The MCP server tells you up front

`vecline mcp` probes for both engines once, when it first lists its tools, and annotates the affected tools rather than failing at call time — e.g. `UNAVAILABLE on this machine: needs LibreOffice (install from libreoffice.org, or set VECLINE_SOFFICE).` and `LIMITED on this machine: PDF input needs the optional \`mupdf\` package (npm i mupdf).` If an agent reports a tool as unavailable, that is where it came from.

### Usage errors that look like engine errors

```
error Writing to a single file (-o with an extension) needs exactly one input.
      For many inputs, give a directory as -o with --to <fmt>.
error When -o is a directory, give a target format with --to <fmt>,
      e.g. office "docs/*.docx" --to pdf -o out/
error `doc` renders a PDF, SVG or Office document (docx/xlsx/pptx/…) to images.
      For a raster image use `vecline vectorize` or `vecline edit`.
```

---

## Centreline returns no paths (or the wrong ones)

`vecline centerline` **does not fail** when it finds nothing. It writes a valid, empty SVG and exits 0:

```
$ vecline centerline drawing.png -o drawing.svg --min-length 500 --json
{
  "input": "…/drawing.png",
  "output": "…/drawing.svg",
  "paths": 0,
  "outputBytes": 154
}
```

```svg
<!-- Generated by vecline v1.46.0 -->
<svg xmlns="http://www.w3.org/2000/svg" width="200" height="200" viewBox="0 0 200 200"><title>drawing</title></svg>
```

So **check `paths` in `--json`**. The output size is no help on its own — the `<title>` is the input stem, so an empty document's byte count moves with the filename.

Centreline tracing binarises, thins to a one-pixel skeleton, walks that skeleton into open polylines, simplifies them, then drops polylines shorter than `--min-length`. Every empty result comes from one of those steps.

### Measured causes

A 200×200 test image with two 4-pixel-wide bars (one horizontal, one vertical), traced with defaults, yields **4 stroke paths**. Varying one thing at a time:

| Input / flags | `paths` | Why |
| --- | --- | --- |
| Dark ink on a light ground (default) | 4 | Baseline |
| Light ink on a dark ground, no flag | **1** | Polarity inverted — it skeletonised the *ground*, not the line |
| Same, with `--white-on-black` | 4 | Fixed |
| Light ink on a **transparent** ground, defaults | 4 | Alpha is detected as carrying the shape; every opaque pixel is ink |
| Same, with an explicit `--threshold 128` | **0** | An explicit threshold is a deliberate luminance decision, so alpha detection is switched off — and light ink fails a dark-ink test |
| Same, with `--threshold 128 --white-on-black` | 4 | Fixed |
| Dark ink on light, `--min-length 500` | **0** | Every skeleton polyline was shorter than the filter |

Alpha detection only runs in the default case: threshold `auto` **and** not `--adaptive`. This exists because a design-tool export is opaque ink of one colour on a transparent ground, where a luminance split has nothing to separate — Otsu returns a meaningless cutoff and the polarity guess sends the mask to nothing. The result was an empty trace that then scored a perfect SSIM, because premultiplied RGB cannot see the alpha it dropped.

### Checklist

1. `--json` and read `paths`. Zero means "found nothing", not "worked".
2. If the line is light on dark: add `--white-on-black`.
3. If you passed `--threshold`, drop it first and let auto detect the polarity.
4. Lower `--min-length` (default 3) — anything shorter than it is discarded.
5. Photo of paper, uneven lighting: use `--adaptive`, tune with `--adaptive-window` and `--adaptive-t` (default 15%). One global cutoff either loses the writing in the shadowed corner or floods the lit half.
6. Pixels with alpha below 8 are skipped before anything else. A drawing on a fully transparent layer with no opaque ink has nothing to trace.

The same applies to `vecline gcode`, which calls the same `centerlinePolylines` — an empty toolpath has the same causes.

---

## The SVG is enormous

Almost always: pixel mode on photographic input. Pixel mode is *bit-exact*, and being bit-exact about a photograph means spelling out every colour run as a rectangle.

One photograph, three modes, all measured with `--verify`. The input is the repo corpus image reduced to 400×400:

```
vecline edit corpus/src/photo-cat.jpg --resize 400x400 --fit fill -o cat400.png
```

| Mode | Output | Shapes | Accuracy |
| --- | --- | --- | --- |
| `--mode pixel` | **3.95 MB** | 74,599 | bit-exact, SSIM 1.000000, PSNR ∞ |
| `--mode embed` | **529.1 KB** | 1 | bit-exact, SSIM 1.000000, PSNR ∞ |
| `--mode trace` | **491.1 KB** | 48 | SSIM 0.907711, PSNR 35.05 dB, ΔE2000 mean 2.393 |

At full size (1600×1598) the same photograph in pixel mode is **105,058 shapes and a 22.42 MB SVG**.

**Fix:** if you need exactness, use `--mode embed` — the original file bytes are carried inside the SVG verbatim, and `vecline extract` hands them back with a recorded SHA-256 to check. If you need real curves, use `--mode trace`. Do not use pixel mode on anything photographic; that is what `auto` is for.

`auto` decides from colour count and run density before producing anything. Pixel mode is chosen only when the palette is ≤ 4096 colours, the estimated rectangle count is at most 600,000, **and** either run density ≤ 12% or the palette is ≤ 64 colours. A photograph fails all of those and goes to the tracer:

```
· Auto-selected trace mode: >4096 distinct colours, 92.7% run density. Tracing approximates;
  use --mode embed if you need this image reproduced exactly.
```

### If you go far past the budget

```
Exact contours would need <N> regions, over the 200,000 budget. This input is photographic.
Pixel-exact vectorisation would need more than 4,000,000 rectangles. This input is
photographic; use --mode embed for a lossless result or --mode trace for real curves.
```

These are the defaults on `vectorizeExactContours` (200,000 connected components) and `vectorizePixels` (4,000,000 rectangles). Both are raisable via the `maxRegions` / `maxRects` options in the API, but the message is telling you the truth: change mode instead. Note the counts are formatted with `toLocaleString()`, so digit grouping follows your runtime locale — searching for the exact grouped number may not match what you saw.

### `--lossless` picked `embed` and you wanted geometry

`--lossless` builds every exact candidate, renders each one back and compares it pixel by pixel, then picks. It reports the trade — on the same 400×400 photograph:

```
· Alternative: exact geometry (rectangles), 4,146,094 bytes.
· Alternative: embed (original bytes preserved), 541,804 bytes.
· Verified bit-exact by rendering and comparing every pixel — embed (image/png).
· Exact geometry would be 7.7x larger than the embedded bitmap (4,146,094 vs 541,775 bytes),
  so the bitmap was used. Both are bit-exact; pass --prefer geometry to force real paths.
```

Use `--prefer geometry` to override, or `--max-geometry-ratio <n>` to change how much larger geometry is allowed to be under `--prefer auto`.

If it cannot find any exact candidate at all, that is a bug, and the message says so:

```
Could not produce a bit-exact SVG for this input. Tried:
  - <candidate>: <n> pixel(s) differ (max <d>/255)
This should not happen; please report it with the input image.
```

Please do report it, with the input, at <https://github.com/shunyagatha/Vecline>.

---

## The SVG looks blurry, or `auto` gave me an `<image>`

An anti-aliased logo is not flat artwork, whatever it looks like. Tux (265×314, 194 colours, 17.4% run density) goes to the tracer under `auto`, and then gets overruled:

```
$ vecline vectorize corpus/src/logo-tux.png -o tux.svg --verify
· Auto-selected trace mode: 194 distinct colours, 17.4% run density. Tracing approximates;
  use --mode embed if you need this image reproduced exactly.
· Auto-tuned trace for rich colour (194 colours): 32-colour palette.
· Switched to embed: tracing produced 126,850 bytes at SSIM 0.9884, while an exact copy is
  16,245 bytes. Smaller and bit-exact, so there was nothing to trade.
  Use --mode trace to force real curves.
```

That check exists because the pre-conversion signals misjudge soft edges badly — the traced result was **10.6x the size of the source file and still approximate** (126,850 bytes against 11,913), while an embedded copy was smaller *and* exact. If you genuinely want editable geometry rather than the smallest exact file, pass `--mode trace` and accept the size.

Run it with `--verify` as shown. The SSIM in that note is read off the traced candidate's quality report, which only exists when you asked for one — without `--verify` the line prints `SSIM 0.0000`.

**Pixel art scaled up looks smoothed.** The browser interpolates an embedded bitmap by default. Pass `--image-rendering pixelated` on `vectorize`; it lands as `image-rendering="pixelated"` on the emitted `<image>`. (`rasterize` has an `--image-rendering` flag too, but it only accepts `optimizeQuality` and `optimizeSpeed`.)

**Rendering an SVG to PNG comes out soft.** `rasterize` uses the SVG's intrinsic size unless told otherwise, and reports it:

```
$ vecline rasterize corpus/src/vector-tiger.svg -o t.png
✓ t.png  900×900  png  166.9 KB

$ vecline rasterize corpus/src/vector-tiger.svg -o t.png --scale 3
✓ t.png  2700×2700  png  643.1 KB
  · SVG intrinsic size 900×900
```

Use `--width`, `--height`, `--scale` or `--dpi`. For crisp UI/pixel-art rendering also consider `--shape-rendering crispEdges`, which turns antialiasing off: on a filled triangle it drops the rendered alpha channel from 15 distinct levels to 2.

---

## The render is blank, or a layer is missing

**External `<image href>` references.** resvg will not read sibling files on its own, so vecline inlines them as data URIs first — but only when it knows where to look. From the CLI this is automatic (the base directory comes from the input path). From the API it does not happen unless you say so:

```js
import { rasterizeSvg, baseDirFor } from 'vecline';

await rasterizeSvg(svg);                                    // 0 opaque pixels, 0 files inlined
await rasterizeSvg(svg, { baseDir: baseDirFor(svgPath) });  // 65,536 opaque pixels, 1 file inlined
```

Both numbers above are measured on a 256×256 SVG whose only content is `<image href="flat-ui.png">`. Without `baseDir` the reference resolves to nothing and the page renders empty — silently, because a missing reference is treated as the SVG author's problem and the rest of the document still renders. `--json` on `rasterize` reports an `inlined` array; if it is empty and your document references files, that is your answer.

`http(s)` hrefs are never fetched. Only relative paths, absolute paths and `file:` URLs are inlined, and only for `.png`, `.jpg`/`.jpeg`, `.webp`, `.gif` and `.svg`.

**Text renders in the wrong font.** resvg only sees fonts installed on the machine (plus anything you add with `--font-dir`). A family it cannot find is substituted rather than reported. One 300×80 document with a deliberately missing family measured 1,228 inked pixels on the system default and 1,419 with `defaultFontFamily: 'Arial'` — visibly different metrics, no warning. Use `--font-dir <dir...>` to point at your project's fonts and `--default-font <family>` to control the fallback, or convert text to paths before rasterising if the render must be reproducible across machines.

---

## Comparing two images fails

```
error Size mismatch: 265×314 vs 400×400. Use --width to render both at one size.
```

`verify` and `diff` need identical dimensions. When one side is an SVG, `--width` renders both at that width. The API is stricter and does not resize for you:

```
Cannot compare images of different sizes: 265x314 vs 400x400
diff needs two images of the same size: got 265×314 and 400×400. Resize one to match first.
```

---

## Exit codes

| Code | Meaning |
| --- | --- |
| 0 | Success |
| 1 | Any error — bad arguments, unreadable input, a failed conversion |
| 2 | **The work succeeded but the measurement failed.** `verify --fail-under` below threshold; `diff --fail-over` above threshold; `extract` whose payload does not match `--against` or whose recorded SHA-256 does not verify |

Code 2 is the one to gate CI on:

```
$ vecline verify cat400.png c-trace.svg --fail-under 0.99
cat400.png vs c-trace.svg  400×400

Result  0.22% pixels exact
  PSNR        35.05 dB
  SSIM        0.907711 (luma 0.945231)
  RMSE        4.5079
  CIEDE2000   mean 2.393  p95 5.220  max 27.205
  Max channel 63/255
fail mean SSIM 0.907711 is below --fail-under 0.99
$ echo $?
2
```

`vecline batch` exits 1 if any file in the run failed; the run itself continues past failures rather than dying on file 30 of 50, and prints `<n> succeeded, <n> failed.` at the end.

---

## Input and file errors

| Message | Cause |
| --- | --- |
| `<file> is already an SVG. Did you mean \`vecline rasterize\`?` | SVG passed to `vectorize` |
| `<file> does not look like an SVG. Did you mean \`vecline vectorize\`?` | Raster passed to `rasterize` |
| `<file> is already an SVG.` | SVG passed to `centerline` |
| `<file> is an SVG; G-code export needs a raster line drawing.` | SVG passed to `gcode` |
| `<file> is an SVG. \`edit\` works on raster images; rasterize it first.` | SVG passed to `edit` |
| `.dxf export needs a raster input; got an SVG. Rasterize it first.` | SVG passed to `convert` with a `.dxf`/`.eps`/`.pdf` output extension |
| `Could not read image metadata: <libvips message>. Supported inputs: PNG, JPEG, WebP, AVIF, TIFF, GIF, BMP, ICO, PNM/PPM, TGA.` | Not a format any decoder recognised. If you have registered custom codecs via `vecline/codecs`, the message appends `, plus registered: <formats>` |
| `Cannot read <path>: ENOENT: no such file or directory…` | Path is wrong |
| `cannot write <ext> — expected an image extension, .svg, .dxf, .eps or .pdf.` | `convert` output extension is not one it can produce |
| `<file> contains no embedded bitmap. Only SVGs written by embed mode carry one.` | `extract` on an SVG that is real geometry, not an embedded bitmap |
| `--lossless cannot be honoured by jpeg: JPEG has no lossless mode. Use PNG, or WebP/AVIF with --lossless.` | Lossless requested from a format that cannot deliver it. The GIF variant reads `GIF is limited to 256 colours` |
| `--physical-width needs --units too, or the number means nothing. Try \`--units mm\`.` | DXF physical sizing without a unit |
| `--token was given but is empty. Refusing to start with authentication silently disabled.` | `vecline serve --token=` or `--token "$UNSET_VAR"` |

---

## Environment variables

| Variable | Effect |
| --- | --- |
| `VECLINE_DEBUG` | Any non-empty value (including `0`) prints the stack trace for errors reaching the top-level handler |
| `VECLINE_SOFFICE` | Path to the LibreOffice `soffice` binary; checked first, and only used if the path exists |
| `SOFFICE_PATH` | Same, checked second |
| `VECLINE_TOKEN` | Shared secret for `vecline serve`. Outranks `--token` (readable from the process table); `--token-file` outranks both |

---

## Still stuck

Open an issue at <https://github.com/shunyagatha/Vecline> with the input file, the exact command, and the `--json` output. For anything about accuracy, include the `--verify` block — the numbers are the point of this project, and a report with them attached is one that can be acted on.

See also: [[CLI Reference]] and [[API Reference]].