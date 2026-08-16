Vecline does not claim its output is correct. It renders the output back to pixels, compares it against the input, and reports the number. Where the number is bad, it says so. That is the whole of the project's identity, and this page is how it works.

All figures below were produced on vecline 1.46.0, Node v26.5.0, Windows 11, with `@resvg/resvg-js` 2.6.2 and `sharp` 0.35.3. Every one is reproducible from the repository — the two fixtures used throughout are the flat artwork (400×300 PNG, 2,197 bytes) and the photograph (320×240 JPEG at quality 95, 14,873 bytes) that `scripts/bench.mjs` synthesises. See [Reproducing the table](#reproducing-the-table).

## What `--verify` actually does

`--verify` is not a heuristic or a self-report. It runs the finished SVG through a real renderer and diffs the result against the source raster:

1. The SVG is rasterised with resvg at its intrinsic size. If that does not match the reference exactly, it is re-rendered forced to the reference width, so an off-by-one in unit resolution degrades to imprecision rather than a hard failure.
2. resvg returns a **premultiplied** buffer. Un-premultiplying with `round(c * 255 / a)` reproduces resvg's own PNG export bit for bit, so no PNG encode/decode round trip is inserted between the renderer and the comparison.
3. Both images go through `compareImages`, which walks all four channels of every pixel.

The important consequence is stated in `src/api.ts` and is worth repeating: **measurement outranks construction.** A mode can be lossless by design and still fail to round-trip through a particular renderer. When that happens, the measured verdict wins and `result.lossless` is overwritten:

```
if (!result.quality.lossless && result.lossless) {
  notes.push(`Verification found ${...} differing pixel(s) (max ${...}/255). The mode is
    exact by construction, so this is the renderer's decoder, not lost data.`);
}
result.lossless = result.quality.lossless;
```

Reporting the construction-time claim when a measurement contradicts it would be the one lie this tool must not tell.

`--verify` is available on `vectorize`, `convert` and `batch`. `rasterize --verify` does the inverse — it re-decodes the file it just encoded and reports what the encoder cost. Two images already on disk can be compared directly with `vecline verify`, in any combination of raster and SVG. See [[CLI Reference]] for the full option lists.

```
$ vecline verify logo.png logo.svg
logo.png vs logo.svg  400×300

Result  bit-exact (lossless)
  PSNR        ∞
  SSIM        1.000000 (luma 1.000000)
  RMSE        0.0000
```

`vecline verify --fail-under 0.9` exits `2` when mean SSIM falls below the threshold, which is the CI form.

## The metrics, and where each one is blind

Four independent numbers are reported because no one of them is sufficient. Each is computed the way its literature defines it, so the values are comparable against other tools rather than being a private scale.

| Metric | What it measures | Where it is blind |
|---|---|---|
| **Exact pixels** / `maxChannelDiff` | Count of pixels matching on all four channels; largest single-channel deviation | Says nothing about how wrong the rest are. One pixel off by 1 and one pixel off by 200 both score "not exact" |
| **PSNR** (dB) | `10·log₁₀(255² / MSE)`, MSE taken over all four premultiplied RGBA channels. `Infinity` exactly when bit-identical | Purely per-pixel. It cannot tell where the error is, so two completely different failures can score the same |
| **SSIM** | Wang–Bovik–Sheikh–Simoncelli 2004: 11×11 Gaussian window, σ=1.5, K₁=0.01, K₂=0.03, L=255, `valid` convolution. Mean over premultiplied R, G, B; `ssimLuma` reported separately over Rec.709 luma | Local structure only. A uniform colour cast across the whole frame preserves structure everywhere and barely dents the score |
| **CIEDE2000** | Perceptual colour distance, mean / p95 / max, over both images flattened onto a background (white by default) | An average over the frame. A small, severe local error is diluted by the millions of correct pixels around it |

When the two images are bit-identical, `compareImages` short-circuits: SSIM and the CIEDE2000 pass are skipped entirely and the exact values (1 and 0) are returned. That is why the bit-exact rows below cost almost nothing to verify.

### Measured evidence for those blind spots

Three corruptions of the same 320×240 synthetic photograph (76,800 px), each measured with `compareImages(ref, candidate, { severity: true })`:

- **B** — `+6` added to every colour channel of every pixel, clamped at 255.
- **C** — a solid 48×48 magenta block at (136, 96): 2,304 px, 3.00% of the frame.
- **D** — every 33rd pixel in raster order set to magenta: 2,328 px, 3.03%. 33 shares no factor with the 320-pixel stride, so no two marked pixels ever touch.

| Corruption | Pixels exact | PSNR | SSIM | mean ΔE₀₀ | p95 ΔE₀₀ | max ΔE₀₀ | Coherence | Composite |
|---|--:|--:|--:|--:|--:|--:|--:|--:|
| **B** — uniform `+6` | 0.00% | 33.84 dB | 0.9923 | 1.883 | 2.30 | 2.37 | 0.6496 | 0.8577 |
| **C** — one solid block | 97.00% | 23.95 dB | 0.9698 | 0.857 | 0.00 | 31.87 | 0.9701 | 0.8597 |
| **D** — scattered pixels | 96.97% | 23.36 dB | 0.3474 | 0.978 | 0.00 | 87.37 | 1.0000 | 0.5152 |

Read the columns, not the rows:

- **PSNR** puts C and D within 0.59 dB of each other. One is a magenta rectangle sitting in the middle of the picture; the other is invisible salt-and-pepper noise. PSNR is blind to arrangement because MSE is a sum over independent pixels.
- **Mean ΔE₀₀** ranks the invisible `+6` lift (1.883) as more than twice as wrong as the magenta block (0.857). That is not a bug — it is what a frame-wide mean does to a 3% local catastrophe. That is why `max` is printed next to the mean. Note that `p95` does not rescue it either: with 97% of the frame exact, the 95th percentile is 0.00 for both C and D. Only the maximum sees a 3% catastrophe.
- **SSIM** barely notices the global lift (0.9923) because B preserves local covariance perfectly, and collapses on scattered noise (0.3474) because that destroys it. It is the best single proxy for "does this look like the original" and still cannot rank B and C sensibly against each other.

The p95 comes from a 10,001-bin histogram (0.01-wide bins) rather than a sorted array — a 12-megapixel comparison would otherwise need a full sorted copy of the per-pixel field just to answer one question. So **p95 is quantised to 0.01 and ΔE₀₀ above 100 is clamped into the top bin**; the mean and the max are exact.

### Alpha: `premultiplied` vs `straight`

`verify --alpha-mode` (default `premultiplied`) treats colour under zero alpha as invisible, which is what a renderer does. `straight` compares the raw stored bytes. On two 64×64 images that are entirely transparent — one storing red under the transparency, one storing blue:

| `alphaMode` | Pixels exact | PSNR | SSIM |
|---|--:|--:|--:|
| `premultiplied` (default) | 100.00% | ∞ | 1.0000 |
| `straight` | 0.00% | 3.01 dB | 0.3334 |

Neither answer is wrong. `premultiplied` answers "will anyone see a difference"; `straight` answers "are these the same bytes". Pick deliberately.

## What "bit-exact" means, and which inputs get it

Bit-exact means `exactPixels === pixels`: every channel of every pixel of the rendered SVG equals the source raster. `psnr` is `Infinity` exactly then, and `lossless` is `true`.

Two modes can reach it, for different reasons:

- **`pixel`** builds real vector geometry — greedy-meshed rectangles — that reproduces the raster exactly. Genuine `<path>` output you can open in an editor: one path per distinct colour, so abutting rectangles accumulate coverage together inside a single path and cannot leave the hairline seams that separate elements produce.
- **`embed`** wraps the encoded bitmap in an `<image>`. Exact in the strongest sense — the *file* survives, not just its 8-bit rendering — but it is a bitmap in an SVG container, so it scales by interpolation and has no editable shapes.

Auto mode routes to `pixel` only when the result would be a file worth having. From `isPixelFeasible`, all of these must hold:

- at most 4,096 distinct colours (the counter caps there),
- `runRatio × pixels ≤ 600,000` estimated rectangles,
- and **either** horizontal run density ≤ 12% **or** ≤ 64 distinct colours.

Either signal alone is enough for the last test, and that matters. A dense 32×32 four-colour sprite — colour changing almost every pixel — measures 74.5% run density, which looks photographic; but four colours across a thousand pixels is unmistakably artwork, and the colour test carries it:

```
$ vecline vectorize dense.png -o dense.svg --verify
✓ dense.svg  32×32  pixel mode  4 shapes  629 B → 6.3 KB  177 ms
  · Auto-selected pixel mode: 4 distinct colours, 74.5% run density. Output is bit-exact.

Accuracy  bit-exact (lossless)
  PSNR        ∞
  SSIM        1.000000 (luma 1.000000)
  RMSE        0.0000
```

Requiring both signals would have pushed that sprite to the tracer, which is exactly wrong.

`vecline info` prints the two signals:

```
$ vecline info logo.png
logo.png  2.1 KB
  format     png
  size       400×300
  space      srgb
  alpha      yes
  colours    4
  run density 1.0%
  best mode  pixel — bit-exact vector output is achievable

$ vecline info photo.jpg
photo.jpg  14.5 KB
  format     jpeg
  size       320×240
  space      srgb
  alpha      no
  colours    >4096
  run density 89.8%
  best mode  trace (approximate) or embed (exact)
```

One caveat, because the two are not the same code path: `info`'s `best mode` line is computed from the run-density test alone (`capped || runRatio > 0.12`). It applies neither the ≤64-colour escape hatch nor the rectangle budget. On the dense sprite above, `info` says `trace (approximate) or embed (exact)` while auto mode routes it to `pixel` and returns a bit-exact file. Read `info` as a report of the two signals; the decision belongs to `vectorize`.

In practice: logos, icons, UI screenshots, pixel art and flat vector-style artwork are bit-exact. Photographs are not, and `trace` never claims to be — it reports how close it landed.

### The bench table

`npm run bench` on this machine:

| Input | Mode | In | Out | Pixels exact | PSNR | SSIM | Mean ΔE₀₀ |
|---|---|--:|--:|--:|--:|--:|--:|
| Flat artwork, 400×300 | `pixel` | 2.1 KB | 7.5 KB | 100.00% | ∞ | 1.0000 | 0.000 |
| Pixel art sprite, 128×128 | `pixel` | 0.5 KB | 0.6 KB | 100.00% | ∞ | 1.0000 | 0.000 |
| Flat artwork, 400×300 | `embed` | 2.1 KB | 3.2 KB | 100.00% | ∞ | 1.0000 | 0.000 |
| Photo, 320×240 | `embed` | 14.5 KB | 19.7 KB | 87.94% | 58.04 dB | 0.9982 | 0.060 |
| Photo, 320×240 | `trace auto` | 14.5 KB | 52.9 KB | 0.01% | 31.31 dB | 0.8476 | 2.931 |
| Photo, 320×240 | `trace --preset photo` | 14.5 KB | 52.9 KB | 0.01% | 31.31 dB | 0.8476 | 2.931 |
| Flat artwork, 400×300 | `lossless` → pixel | 2.1 KB | 3.9 KB | 100.00% | ∞ | 1.0000 | 0.000 |
| Pixel art sprite, 128×128 | `lossless` → pixel | 0.5 KB | 0.6 KB | 100.00% | ∞ | 1.0000 | 0.000 |
| Photo, 320×240 | `lossless` → embed | 14.5 KB | 230.5 KB | 100.00% | ∞ | 1.0000 | 0.000 |

Row 4 is the interesting one, and the next section is about it.

## Why photo + embed is not 100% exact

Embedding a JPEG preserves the original file **byte for byte**. It is not re-encoded, so it picks up no second generation of artefacts. And yet verification finds differing pixels.

```
$ vecline vectorize photo.jpg -o photo-embed.svg --mode embed --verify --severity
✓ photo-embed.svg  320×240  embed mode  1 shape  14.5 KB → 19.7 KB  271 ms
  · JPEG payload kept verbatim — no re-encoding, so no second generation of
    artefacts. A verification pass may still show a difference of 1–3 levels per
    channel: that is the SVG renderer's JPEG decoder rounding its inverse DCT
    differently from the reference decoder, not data loss.
  · Original file bytes preserved verbatim inside the SVG.
  · Verification found 9264 differing pixel(s) (max 3/255). The mode is exact by
    construction, so this is the renderer's decoder, not lost data.

Accuracy  87.94% pixels exact
  PSNR        58.04 dB
  SSIM        0.998225 (luma 0.999735)
  RMSE        0.3197
  CIEDE2000   mean 0.060  p95 0.480  max 3.006
  Max channel 3/255
  Coherence   1.0000  (0 cluster(s), largest 0px)
  Composite   0.9991 (geometric mean; 1.0 is bit-exact)
```

9,264 of 76,800 pixels differ — 12% of the frame — by at most 3 levels out of 255. Mean ΔE₀₀ is 0.060 and p95 is 0.480; the worst single pixel reaches 3.006, just past the 2.0 just-noticeable-difference line. The severity pass finds no cluster at all (coherence 1.0000): the error is one-pixel dust spread over the frame, not a region.

The reason is that a JPEG is not pixels. It is a set of DCT coefficients, and turning them back into pixels requires an inverse DCT, a colour transform and a rounding step. The reference decoder that read `photo.jpg` on the way in and resvg's decoder on the way out are two independent implementations of that arithmetic. They agree to within a level or three, not exactly. The bytes are intact; the *rendering* of those bytes differs.

That the bytes are intact is not asserted either — it is provable:

```
$ vecline extract photo-embed.svg -o recovered.jpg --against photo.jpg
✓ recovered.jpg  image/jpeg  14.5 KB
  sha256   70271e9414f60bc1aeb58187bdb426942137a4d7b0bca7cdc2adb91d5a0e1707
  digest   matches the value recorded when the SVG was written
  payload  the original file, preserved byte for byte
  vs source byte-identical to photo.jpg
```

So there are two different, both-true statements about the same file, and Vecline reports both: **the payload is byte-identical, and the render is 87.94% pixel-identical.**

If pixel-exactness through a renderer is what you need, re-encode the payload as PNG. `--mode lossless` does this automatically, and does it by *measuring* the candidates rather than reasoning about them:

```
$ vecline vectorize photo.jpg -o photo-lossless.svg --lossless --verify
✓ photo-lossless.svg  320×240  embed mode  1 shape  14.5 KB → 230.5 KB  1136 ms
  · Rejected 1 candidate(s) that were not bit-exact: embed (original bytes
    preserved): 9264 pixel(s) differ (max 3/255).
  · Alternative: exact geometry (rectangles), 2,090,770 bytes.
  · Verified bit-exact by rendering and comparing every pixel — embed (image/png).
  · Exact geometry would be 8.9x larger than the embedded bitmap (2,090,770 vs
    236,058 bytes), so the bitmap was used. Both are bit-exact; pass
    --prefer geometry to force real paths.

Accuracy  bit-exact (lossless)
  PSNR        ∞
```

The cost is honest and large: 14.5 KB → 230.5 KB. `--embed-strategy png` reaches the same file without the search.

## Severity: where the error is, not just how much

`--severity` (on `vectorize`, alongside `--verify`) adds the axis the four aggregates cannot supply. It exists because a global average cannot distinguish two very different failures: a fine dusting of half-wrong pixels along every edge — the antialiasing any vector approximation produces, invisible in practice — and one solid wrong-coloured blob in the middle of a face. Averaged over a megapixel they can score the same.

The algorithm, over the per-pixel ΔE₀₀ field already computed:

1. Mark pixels with ΔE₀₀ > 2.0 (the usual JND line, and the same default `diff --threshold` uses).
2. **Morphologically open** them: a marked pixel survives only if at least 4 of its 8 neighbours are also marked. A pixel on a one-pixel-wide filament has at most two, so edge dust is deleted; a pixel inside a solid region has eight, so regions survive intact.
3. Label the survivors into 4-connected clusters with an explicit stack (recursion would blow the call stack on exactly the large contiguous region that matters).
4. `mass = √(Σ area²) / pixels`, `score = 1 − mass`. Squaring before summing is what makes one blob of 400 px outweigh 400 scattered singles by a factor of 400 instead of tying with them; the square root returns it to pixel units so the ratio is interpretable.

### What an aggregate hides — a real case

The same photograph traced twice. The **only** difference is palette size:

| | `--colors 8` | `--colors 48` | Change |
|---|--:|--:|--:|
| Output | 11.6 KB (11,921 B) | 53.0 KB (54,231 B) | 4.5× |
| SSIM | 0.844329 | 0.847583 | **+0.0033** |
| PSNR | 23.95 dB | 31.31 dB | +7.36 dB |
| Mean ΔE₀₀ | 7.478 | 2.931 | −4.547 |
| Max channel | 160/255 | 56/255 | −104 |
| Clusters / largest | 9 / 72,711 px | 39 / 47,977 px | — |
| **Coherence** | **0.0532** | **0.3753** | **7.1×** |
| **Composite** | **0.3883** | **0.6778** | **1.75×** |

Read SSIM alone and the two files are the same file — it moves by a third of a percent. Every other axis says otherwise: PSNR gains 7.4 dB, mean perceptual error drops by 61%, and the 8-colour version's largest coherent wrong region covers 72,711 of 76,800 pixels — 95% of the frame in one blob, which is what banding *is*. Coherence is the number that makes the banding visible in the report.

**What coherence itself is blind to:** it counts area past a fixed ΔE₀₀ = 2.0 line, not magnitude. Corruption B in the table above — a uniform `+6` lift whose worst pixel is ΔE₀₀ 2.37, i.e. barely at the JND — scores 0.6496 with a largest cluster of 26,907 px, because a lot of area crosses the line by a hair. Coherence answers "is the error gathered into one place", not "is that place badly wrong". Read it next to `max` and `p95`, never instead of them.

### The composite score

`--severity` also prints one number combining all three axes:

```
composite = (p · s² · v)^(1/4)   where  p = min(1, PSNR/40), s = SSIM, v = severity score
```

Three deliberate choices, each with a reason:

- **Geometric, not arithmetic.** An arithmetic mean lets a strong axis carry a collapsed one, so a result that is sharp and correctly coloured but has a hole in it still scores well. Multiplying means any axis near zero drags the whole score down — a result with a hole in it is not "mostly fine".
- **PSNR saturates at 40 dB.** It is unbounded above, and past 40 dB per-pixel differences stop being visible, so more dB should not keep buying score.
- **SSIM is squared**, so structure counts double: it is the axis that best tracks what a person calls "does this look like the original".

It returns exactly `1` only for a bit-exact result.

## The size-budget receipt

`--max-bytes` and `--max-nodes` are the inverse of a quality target: relax until the file fits, rather than escalate until it is accurate. Every other tracer ships this as an opaque simplification slider. Vecline renders *both* the unconstrained result and the settled one, and tells you in SSIM exactly what the smaller file cost.

```
$ vecline vectorize photo.jpg -o rb.svg --mode trace --max-bytes 20KB --verify
✓ rb.svg  320×240  trace mode  48 shapes  14.5 KB → 18.6 KB  1403 ms
  · Auto-tuned trace for photographic content: 48-colour palette with gradient
    de-banding.
  · Met the budget in 7 steps: 54231→19021 bytes, 18880→818 nodes, for 0.0608 SSIM.
  · Absorbed 837 specks below --min-area.

Budget  met  in 7 steps
  size        53.0 KB → 18.6 KB (-65%)  target 19.5 KB
  accuracy    0.8476 → 0.7868  −0.0608 SSIM paid

Accuracy  0.01% pixels exact
  PSNR        28.62 dB
  SSIM        0.786794 (luma 0.793040)
  RMSE        9.4568
  CIEDE2000   mean 3.533  p95 8.410  max 79.304
  Max channel 192/255
```

19,021 bytes against a 20,000-byte ceiling: 4.9% under, in 7 steps. `--max-bytes` parses decimal units (`20KB` = 20,000 bytes) because that is what a "40 KB page budget" means; the `target 19.5 KB` in the display is the same 20,000 bytes formatted with 1024-byte KB. Only the baseline and the settled result are rendered — intermediate steps are judged on bytes and node counts alone, which is why the budget search can afford a default of eight steps where a quality target defaults to six.

Two design notes worth knowing, both learned the hard way:

- **The search is a plain bisection** for the *least* relaxation that still meets the budget, which is the most accurate result that fits. An earlier version expanded through a fixed ladder before bisecting; on a four-step budget the ladder ate most of the steps and a 200 KB target settled at 127 KB.
- **The relaxation levers are staged, not fired together.** Curve-fit tolerance and coordinate precision are continuous and run first (precision starts falling at `t = 0.2`); the structural levers are *discontinuous* and idle until later — speckle absorption at `t = 0.55`, palette trimming at `t = 0.75`. On a photograph, `minArea` reaching ~20 took a file from 319 KB straight to 62 KB — a 5× cliff with nothing in between, so a budget landing in that gap could not be hit at all.

The full receipt is on the API result as `result.budget`. From `vectorize(source, { mode: 'trace', maxBytes: 20000, verify: true })` on the same photograph:

```json
{
  "targetBytes": 20000, "bytes": 19001, "nodes": 818,
  "met": true, "steps": 7,
  "baselineBytes": 54211, "baselineNodes": 18880,
  "baselineSsim": 0.8475829686539167,
  "ssim": 0.7867937339320754,
  "ssimCost": -0.06078923472184128
}
```

Those byte counts sit 20 below the CLI transcript above because the CLI fills in a document title from the filename — `<title>photo</title>`, exactly 20 bytes — and the library call did not.

When the budget cannot be reached, `met` is `false` and the closest result is returned with a note saying so, rather than relaxing further and quietly discarding structure.

Note: the CLI `--json` payload carries `quality`, `settled` and `notes` (the budget line appears in `notes`) but does **not** include a `budget` object — that field is on the library result only.

## Using the metrics from code

```js
import { loadRaster, vectorize } from 'vecline';
import { readFile } from 'node:fs/promises';

const source = await loadRaster(await readFile('photo.jpg'));
const result = await vectorize(source, {
  mode: 'trace',
  verify: true,
  compare: { severity: true },
});

const q = result.quality;
console.log(result.mode, q.lossless, q.ssim.toFixed(6), q.psnr.toFixed(2));
// → trace false 0.847583 31.31
console.log(q.severity.clusters, q.severity.largestCluster,
            q.severity.score.toFixed(4), q.composite.toFixed(4));
// → 39 47977 0.3753 0.6778
```

`verifySvg(svg, referenceImage, compareOptions?, rasterizeOptions?)` is exported for comparing an SVG you produced some other way.

The metrics themselves live behind a dedicated subpath:

```js
import { compareImages, severity, compositeScore, ssimPlane } from 'vecline/metrics';
```

`vecline/metrics` imports only four plain-TypeScript modules of the portable core — its own `ssim` and `severity`, plus `color` and `image`. No libvips, no resvg, no native bindings, so it runs in a browser or a worker. `test/portability.test.ts` holds that line: it lists all three metrics modules in the portable set and asserts they import no Node built-in and no native module. Rendering an SVG back to pixels does need the Node entry point, since `@resvg/resvg-js` and `sharp` are optional dependencies of the full package.

`CompareOptions` also carries `skipDeltaE` and `skipSsim`, which matter on large photographs: the CIEDE2000 pass is the expensive part, and `ssimPlane` allocates nine full-size float planes per call and is called four times (R, G, B, luma).

## Reproducing the table

```bash
npm run bench            # markdown table
npm run bench -- --json  # machine-readable
```

Fixtures are **synthesised** by `scripts/bench.mjs`, not downloaded, so the numbers do not depend on assets that might move, change, or carry an unclear licence. Anyone who clones the repository gets the same figures.

The metric implementations are covered by `test/metrics.test.ts`, `test/severity.test.ts` and `test/budget.test.ts` — 33 tests, including an end-to-end budget case asserting that an unreachable budget reports honestly instead of silently failing.
