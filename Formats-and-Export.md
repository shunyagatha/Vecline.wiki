Vecline reads a file, normalises it to straight (non-premultiplied) RGBA8 in sRGB, and writes it out again — as another raster, as vector geometry, as a document, or as machine instructions. Everything on this page was produced by running Vecline 1.46.0, not by reading its README.

The rule worth internalising first: **decode is normalisation, and normalisation costs something.** A 16-bit source comes back 8-bit. A CMYK or greyscale source comes back sRGB. An EXIF-rotated JPEG comes back upright, which can swap its width and height. None of that is hidden — `decodeRaster` reports the source's real `depth`, `space`, `channels` and `orientation` in its metadata — but it means "lossless" always has to name *which* thing was preserved.

## Raster formats

Ten formats decode and the same ten encode. The matrix is square by design: anything Vecline can read, it can write.

Six go through libvips (`sharp`). The other four — BMP, ICO, PNM, TGA — libvips is not built with, so Vecline implements them in pure TypeScript rather than adding a second native dependency. They live in the portable core and work with no binary at all. (This build's `sharp.format.ppm` reports `input.buffer: false` and `output.buffer: false`; BMP, ICO and TGA are not in `sharp.format` at all.)

| Format | Decoder | Encoder | Alpha | Notes |
| --- | --- | --- | --- | --- |
| PNG | libvips | libvips | full | `palette: false` on purpose — indexing is lossy above 256 colours |
| JPEG | libvips | libvips (mozjpeg) | **none** — flattened | 4:4:4 chroma at quality ≥ 90, 4:2:0 below |
| WebP | libvips | libvips | full | lossy by default; `lossless: true` for exact |
| AVIF | libvips (heif) | libvips | full | 4:4:4 chroma; `lossless: true` for exact |
| TIFF | libvips | libvips | full | deflate compression |
| GIF | libvips | libvips | **1-bit only** | 256-entry palette |
| BMP | Vecline (TS) | Vecline (TS) | full | 24-bit `BI_RGB` when opaque; 32-bit `BITMAPV4HEADER`/`BI_BITFIELDS` when not |
| ICO | Vecline (TS) | Vecline (TS) | full | PNG payload above 48 px; at or below, whichever of PNG and DIB is smaller |
| PNM | Vecline (TS) | Vecline (TS) | **none** — flattened | P1–P6 in, P6/P5/P4 out |
| TGA | Vecline (TS) | Vecline (TS) | full | RLE by default, raw packets on noise |

TGA is the one format identified last rather than first. It carries no leading magic bytes, so guessing at it early risks misreading another format's header; it only gets a turn after every real codec has declined.

### Alpha, measured

A four-pixel strip — opaque red, red at alpha 128, fully transparent, opaque blue — encoded with `encodeRaster` defaults and decoded back:

| Format | Alpha channel recovered | RGBA exact |
| --- | --- | --- |
| PNG, TIFF, BMP, ICO, TGA | `[255, 128, 0, 255]` | yes |
| WebP | `[255, 128, 0, 255]` | no — lossy by default; `lossless: true` makes it exact |
| AVIF | `[255, 128, 1, 255]` | no — lossy by default; `lossless: true` makes it exact |
| GIF | `[255, 255, 0, 255]` | no — partial alpha snaps opaque |
| JPEG, PNM | `[255, 255, 255, 255]` | no — composited over the background |

Alpha survives WebP and AVIF as a channel — the transparent pixel stays transparent — but the colour under it does not: at defaults WebP returned `253,1,0,255 | 201,11,70,128 | 84,21,211,0 | 2,1,255,255` for that strip. With `lossless: true` both come back byte-identical.

For JPEG and PNM the `background` option decides what transparency becomes; it defaults to opaque white. This is the single most common surprise when converting a logo: `convert logo.png logo.pnm` does not fail, warn, or exit non-zero — it silently paints the transparent region white.

### Which paths are lossless

Encoding a 768×512 photograph (`corpus/src/photo-parrots.png`, no alpha) with `encodeRaster` defaults, then decoding and comparing every pixel:

| Format | Output | Pixels differing | Exact |
| --- | --- | --- | --- |
| PNG | 812,700 B | 0 | yes |
| TIFF | 659,806 B | 0 | yes |
| BMP | 1,179,702 B | 0 | yes |
| PNM | 1,179,663 B | 0 | yes |
| TGA | 1,106,243 B | 0 | yes |
| ICO | 812,722 B | 0 | yes |
| AVIF | 91,580 B | 381,742 (97.08 %) | no |
| JPEG | 86,489 B | 384,103 (97.68 %) | no |
| WebP | 52,400 B | 387,286 (98.49 %) | no |
| GIF | 198,870 B | 390,672 (99.35 %) | no |

WebP and AVIF move into the exact column with `lossless: true` (CLI: `--lossless`). GIF moves there only if the image already fits a 256-entry palette — and "fits" is tighter than it sounds. A 100×60 opaque test image with 200 distinct colours round-tripped exactly, at 2,679 bytes. The same image built with 256 distinct colours came back at 2,922 bytes with 48 of its 6,000 pixels changed.

```console
$ vecline convert photo.png photo.webp --lossless
✓ photo.webp  png → webp  768×512  544.5 KB → 413.1 KB (-24%)

$ vecline verify photo.png photo.webp --json
  "exactPixels": 393216, "exactRatio": 1, "psnr": "Infinity"
```

Note what `--lossless` means on each route. On raster → raster it selects the codec's lossless mode and nothing is measured — it does not even refuse a target that has no lossless mode, so `convert photo.png x.jpg --lossless` succeeds and hands you a lossy JPEG. Verify it yourself if it matters. On raster → SVG it is a *verified* guarantee: every candidate is rendered back to pixels and compared, and if nothing comes back bit-identical the command fails rather than quietly returning a near miss. See [[Quality and Verification]].

### Formats that are not built in

HEIC, JPEG XL and JPEG 2000 do not decode. This is a deliberate position rather than an oversight: the prebuilt libvips that ships with `sharp` cannot read or write any of them, and bundling a WASM codec for each would add tens of megabytes to every install for formats most users never touch.

```console
$ node -e "const s=require('sharp'); console.log(s.format.jxl.input.buffer, s.format.jp2.input.buffer)"
false false
```

So Vecline ships the socket instead of the codec. Register your own and it works everywhere a built-in format works — `decodeRaster` consults the registry by signature, `encodeRaster` by format name:

```ts
import { registerDecoder, registeredFormats } from 'vecline/codecs';

registerDecoder({
  format: 'jxl',
  canDecode: (b) => b.length > 2 && b[0] === 0xff && b[1] === 0x0a,
  decode: async (bytes) => { /* → { width, height, data: RGBA8 } */ },
});

registeredFormats(); // { decode: ['jxl'], encode: [] }
```

The registry is pure — it holds functions and imports nothing — so it lives in the portable core. Most-recently-registered wins among registered decoders, and a registration can displace a libvips-backed format: registering a decoder that matches the PNG signature does take over PNG decoding. It cannot displace BMP, ICO or PNM — those are matched by the built-in fallbacks before the registry is consulted.

## The conversion matrix

`vecline convert in out` picks a route from both ends: the output extension, and a content sniff of the input bytes (sniffed, never inferred from the extension — a `.txt` holding `<svg>` is still an SVG, and converts as one).

| From ↓ / To → | Raster (10 formats) | SVG | DXF / EPS / PDF | G-code |
| --- | --- | --- | --- | --- |
| **Raster** | `convert` — exact for PNG/TIFF/BMP/PNM/TGA/ICO | `convert`, `vectorize` — exact in `pixel`, `embed`, `lossless` modes | `convert` — traced geometry, approximate | `gcode` — centreline, approximate |
| **SVG** | `rasterize` — renders at any size you ask for | `optimize` — render-preserving | not supported (rasterize first) | not supported |
| **PDF** | `doc` — one image per page, needs `mupdf` | `doc -f svg` — renders then traces each page | not supported | — |
| **Office** | `doc` — via PDF, needs LibreOffice + `mupdf` | `doc -f svg` — same path | `office --to pdf` | — |
| **Many images** | `batch` | `batch --to svg` | — | — |
| — | `pdf` combines images into one multi-page PDF | `sprite`, `component` | `favicon`, `responsive` sets | — |

The three routes that are exact end to end:

- **Raster → raster**, into PNG, TIFF, BMP, PNM (opaque sources only), TGA or ICO.
- **Raster → SVG** in `pixel` mode: real vector geometry, exact by construction — `--verify` measures it (0 of 83,210 pixels differ on `logo-tux.png`), and `--mode lossless` makes that verification mandatory.
- **Raster → SVG** in `embed` mode: the original file bytes carried inside the SVG, recoverable byte-for-byte with `extract`.

Everything else — `trace`, DXF, EPS, PDF export, G-code, and every lossy codec — is an approximation. Be careful what measures it: `convert --verify` produces a quality block only on the raster → SVG route. For a raster → raster result, measure it afterwards with `vecline verify`, which compares rasters against rasters and refuses a DXF, EPS or PDF candidate outright.

### What exactness costs

Tracing `corpus/src/logo-tux.png` (265×314, 194 colours, 11,913 bytes):

| Output | Bytes | SSIM | Differing pixels |
| --- | --- | --- | --- |
| `--mode pixel` SVG | 165,490 | 1.0000 | 0 of 83,210 |
| `--mode embed` SVG | 16,245 | 1.0000 | 0 of 83,210 |
| `.pdf` (traced, 16 colour paths) | 98,825 | not measured | approximate |
| `.eps` (traced) | 155,079 | not measured | approximate |
| `.dxf` (traced, no units) | 158,140 | not measured | approximate |

Pixel mode is exact and fourteen times larger than the PNG it came from, because it is emitting real geometry for every run of colour. Embed mode is exact and small, because it is the PNG plus base64 overhead plus an SVG wrapper — but it is a bitmap in a wrapper, not editable geometry. Choosing between them is the whole point of [[Modes and Presets]].

Embed mode records a SHA-256 of the payload, so the round trip is provable rather than assumed:

```console
$ vecline extract logo.svg -o recovered.png --against logo.png --json
  "sha256": "e4f4c801…", "recordedSha256": "e4f4c801…",
  "digestVerified": true, "isOriginalFile": true, "matchesSource": true
```

## Vector and document outputs

DXF, EPS, PDF and G-code are all written over the same substrate: `traceGeometry()` runs the quantise → segment → contour → fit pipeline and hands back per-colour Béziers as data, without ever producing an SVG string. All four writers are pure text, so they work in the portable core with no libvips and no resvg.

| Output | Curves | Colour | Produced by |
| --- | --- | --- | --- |
| **SVG** | native cubic | RGB, gradients | `vectorize`, `convert *.svg` |
| **DXF** | flattened to polylines (12 samples per Bézier) | per-colour layers, 24-bit true colour + ACI fallback | `convert *.dxf` |
| **EPS** | native cubic (`curveto`) | `setrgbcolor` or `setcmykcolor` | `convert *.eps` |
| **PDF** | native cubic (`c`) | `rg` or `k` | `convert *.pdf` |
| **G-code** | polylines | none — it is a toolpath | `gcode` |
| **Sprite sheet** | inherits source | inherits source | `sprite` |
| **Component** | inherits source | `currentColor` optional | `component` |

DXF is the odd one out on curves, and deliberately so. `LWPOLYLINE` is the entity every CAD and cutter program reads; splines are not. EPS and PDF both fill with the even-odd rule (`eofill` / `f*`) so holes survive, and both flip Y into up-is-up page space.

**CMYK is honest but uncalibrated.** `--cmyk` on `.eps` and `.pdf` output converts each RGB colour with a naive formula — no ICC profile, no rendering intent, no ink limit. The first colour of the traced Tux EPS, with and without the flag:

```
RGB  0.008 0.008 0.016 setrgbcolor
CMYK 0.5   0.5   0     0.984 setcmykcolor
```

That is enough for a printer that wants CMYK separations at all rather than a flat sRGB file, which is where most free JS tools stop. It is not colour management. If the job needs a specific profile, colour-manage it downstream.

### Sprite sheets and components

`sprite` packs SVGs into one `<symbol>` sheet; raster inputs are traced first (`mode: auto`). Symbol ids come from the filenames.

```console
$ vecline sprite corpus/src/vector-tiger.svg corpus/src/vector-source.svg -o sprite.svg --minify --json
  "symbols": ["vector-tiger", "vector-source"], "outputBytes": 68720
```

`component` emits `.tsx` for React and Solid, `.vue`, `.svelte`, or `.jsx` with `--js`. It accepts an SVG directly or traces a raster first. `--current-color` rewrites solid hex `fill` and `stroke` values to `currentColor` so CSS `color` drives the icon; gradients and `none` are left alone.

`favicon` writes a complete set plus the markup to reference it:

```console
$ vecline favicon logo.png -o public --json
  "files": ["favicon.ico", "apple-touch-icon.png", "icon-192.png",
            "icon-512.png", "icon-maskable-512.png", "manifest.webmanifest"]
```

## Documents

Two document capabilities exist, and both are **bring-your-own engine**. Vecline's runtime dependencies are `commander` and `tinyglobby`; `sharp` and `@resvg/resvg-js` are optional. Bundling a PDF engine or an office suite would end that.

### PDF → images (`mupdf`)

`doc` renders PDF pages via the optional [`mupdf`](https://www.npmjs.com/package/mupdf) package — pure WASM, no native binary to compile. It is loaded by dynamic import only when a PDF is actually rendered, so users who never touch PDFs never pay for it.

```console
$ npm i mupdf
$ vecline pdf corpus/src/logo-tux.png corpus/src/photo-parrots.png -o report.pdf --json
  "pages": 2, "outputBytes": 57855

$ vecline doc report.pdf -o out --dpi 150 --json
  "kind": "PDF", "pages": 2,
  "files": [ { "file": "report-1.png", "width": 415,  "height": 491 },
             { "file": "report-2.png", "width": 1200, "height": 800 } ]
```

Pages are labelled by their real page number, not by output index — so `--pages 3-5` writes `report-3`, `report-4`, `report-5`, and a later `--pages 1-2` cannot overwrite them. A single-page result drops the suffix entirely (`report.png`, not `report-1.png`), and that rule wins: `--pages 2` alone writes `report.png`. Default resolution is `scale: 2` (≈144 dpi); `--dpi` overrides it.

`-f svg` renders each page and then traces it, which is how a scanned or raster-only PDF becomes real vector output.

### Office ⇄ PDF (LibreOffice)

`office` drives **your own LibreOffice** through a plain child process. Nothing is bundled, nothing is uploaded, and every format LibreOffice reads or writes is available in both directions: `docx, doc, odt, rtf, txt, html, xlsx, xls, ods, csv, pptx, ppt, odp ⇄ pdf`.

The invocation is exactly:

```
soffice --headless --norestore --convert-to <ext> --outdir <tmp> <input>
```

The binary is located from `$VECLINE_SOFFICE` or `$SOFFICE_PATH` first, then the usual per-platform install paths, then bare `soffice` on `PATH`; `--soffice <path>` overrides all of it. If none of that finds it, the error names the fix rather than failing generically. Batch mode (`--to pdf`) runs sequentially — LibreOffice serialises on one user profile anyway — and a file that fails is recorded while the batch continues.

`doc` on a `.docx`/`.xlsx`/`.pptx` chains both engines: LibreOffice to PDF, then `mupdf` to images. That path needs both installed.

> This machine had no LibreOffice installed while this page was written, so no Office conversion timings or sizes are quoted here. The argv, format list and lookup order above are read from the source.

### Images → one PDF

The complement of `doc`. Each page embeds its image as a JPEG stream (`DCTDecode`) sized to the page, so the file stays small and every reader opens it.

Defaults are 96 dpi and JPEG quality 85. Because JPEG has no alpha, transparent regions are composited onto `background` (white by default) rather than turning black.

## Cut-ready and maker output

This is where format choices stop being cosmetic and start costing material.

### Why DXF units matter

A DXF with no `$INSUNITS` header says nothing about scale. LightBurn, LibreCAD and Fusion each then apply their own default — so the same file cuts at three different sizes depending on what opened it, and the maker discovers this after the cut.

By default Vecline writes exactly that unit-less file, but it says so:

```console
$ vecline convert logo.png part.dxf
  No units declared — pass `--units mm --physical-width <n>` to cut at a known size.
✓ part.dxf  DXF  16 colour path(s)  154.4 KB
```

Give it a physical width and the coordinates become real measurements, not pixels:

```console
$ vecline convert logo.png part.dxf --units mm --physical-width 100
  Physical size: 100mm × 118.49mm (declared via $INSUNITS)
✓ part.dxf  DXF  16 colour path(s)  215.7 KB
```

The source is 265 px wide, so 100 mm makes 2.65 px/mm, and every vertex is divided through. The first vertex reads `129, 306` in the unit-less file and `48.679, 115.472` in the millimetre one. The height follows: 314 / 2.65 = 118.49 mm.

A `HEADER` section is emitted declaring both `$INSUNITS` and `$MEASUREMENT`, because importers disagree about which one to consult:

| `--units` | `$INSUNITS` | `$MEASUREMENT` |
| --- | --- | --- |
| `in` | 1 | 0 (imperial) |
| `mm` | 4 | 1 (metric) |
| `cm` | 5 | 1 |
| `m` | 6 | 1 |

`--physical-width` without `--units` is refused rather than guessed at — the number would mean nothing:

```console
$ vecline convert logo.png part.dxf --physical-width 100
error --physical-width needs --units too, or the number means nothing. Try `--units mm`.
```

### True arcs instead of faceted polylines

The DXF writer emits real `CIRCLE` and `ELLIPSE` entities where a contour is a clean circle or ellipse: one arc the machine cuts in a single move, not a ring of short chords. Detection is **on by default** on this path — `traceGeometry` treats it as enabled unless you pass `primitives: false` — so a plain `convert` already produces arcs. (`vectorize --primitives` is the separate flag for the SVG side.)

On a 200×200 image holding one black disc of radius 70 on white:

```ts
import { traceGeometry, toDxf } from 'vecline/core';

toDxf(traceGeometry(img, { colors: 2, primitives: false }), { units: 'mm', pixelsPerUnit: 2 });
// 3 LWPOLYLINE, 9,520 bytes

toDxf(traceGeometry(img, { colors: 2 }), { units: 'mm', pixelsPerUnit: 2 });
// 2 CIRCLE + 1 LWPOLYLINE, 324 bytes
```

Twenty-nine times smaller, and the cutter follows an arc rather than 12 samples per Bézier. Two circles rather than one, because detection runs per sub-path: the disc and the hole it leaves in the white ground are each recognised — exactly what a cutter wants. The outer rectangle deliberately falls through to a polyline — a closed four-vertex `LWPOLYLINE` is already exact.

The same thing through the CLI, on a PNG of that image:

```console
$ vecline convert circle.png circle.dxf --units mm --physical-width 100
  Physical size: 100mm × 100.00mm (declared via $INSUNITS)
✓ circle.dxf  DXF  2 colour path(s)  324 B
```

### G-code

`gcode` pairs centreline tracing with a GRBL-style toolpath writer: rapid travel with the tool up, tool down, cut along each stroke at a feed rate, tool up, repeat. Y is flipped into bed space (origin bottom-left) and pixels scale to real units via `--scale`.

```console
$ vecline gcode corpus/src/logo-tux.png -o tux.gcode --units mm --scale 0.5 --json
  "tool": "laser", "paths": 5, "outputBytes": 547
```

```gcode
; vecline G-code
; mode=laser feed=1000 mm
G21
G90
G0 F3000
M5
G0 X65.5 Y133
M3 S1000
G1 X67 Y131 F1000
```

`--units mm` emits `G21`, `--units in` emits `G20`. `--tool laser` toggles `M3`/`M5`; `--tool pen` raises and lowers Z instead. There is no `--verify` on this command — nothing is measured here. See [[Centreline and Toolpaths]] for the tracing side.

## Gotchas

**`convert` cannot read a PDF.** `convert doc.pdf page.png` routes to raster→raster and hits the decoder, which says so plainly. Use `doc` for PDFs.

```console
$ vecline convert doc.pdf page.png
error Could not read image metadata: Input buffer contains unsupported image format.
      Supported inputs: PNG, JPEG, WebP, AVIF, TIFF, GIF, BMP, ICO, PNM/PPM, TGA.
```

**DXF/EPS/PDF export needs a raster input.** These routes go through `traceGeometry`, which starts from pixels. `convert logo.svg out.dxf` fails with `.dxf export needs a raster input; got an SVG. Rasterize it first.` G-code is the same: `gcode logo.svg` fails with `logo.svg is an SVG; G-code export needs a raster line drawing.`

**An unregistered output extension is refused, not guessed.** `convert logo.png out.heic` fails with `cannot write .heic — expected an image extension, .svg, .dxf, .eps or .pdf.`

**ICO above 256 px is out of spec.** The ICO directory stores width and height in one byte each, so anything ≥ 256 records as `0`. Vecline's own decoder sidesteps this by delegating PNG entries to a real codec, which recovers the true size — a 768×512 image round-tripped exactly — but icon consumers expect ≤ 256 px, so do not treat ICO as a general container.

**GIF's 256-entry palette is not 256 arbitrary colours.** Measured above: exact at 200 distinct colours, 48 of 6,000 pixels off at 256.

**PNM and JPEG discard transparency silently.** They composite over `background`, which defaults to white.

**16-bit precision does not survive decode.** SVG paint servers cannot express it, so the pipeline reduces to 8-bit. The metadata still tells you what came in (`depth: 'ushort'`, `space: 'rgb16'`), so you can detect it and route around this library if you need the extra bits.

## See also

- [[CLI Reference]] — every command and flag
- [[API Reference]] — `decodeRaster`, `encodeRaster`, `traceGeometry`, the exporters
- [[Modes and Presets]] — choosing between `pixel`, `trace`, `embed` and `lossless`
- [[Quality and Verification]] — what SSIM, PSNR and CIEDE2000 are measuring
- [[Centreline and Toolpaths]] — line art to plotters, lasers and CNC