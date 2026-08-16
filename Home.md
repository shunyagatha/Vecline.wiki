Vecline is a free, MIT-licensed image and document toolkit for JavaScript, built on one idea: **the output is measured, never asserted**. Any conversion can be rendered back to pixels and scored against its source with real SSIM, PSNR and CIEDE2000, so you learn how close a result actually landed instead of taking the tool's word for it. On flat artwork — logos, icons, UI, screenshots, pixel art — the SVG rasterises back bit-exact and Vecline says so; on photographs it says how far off it is, because that is the honest answer.

It is **not** a neural tracer. There is no model, no training set, no inference — the pipeline is classical (Wu colour quantisation, connected-component labelling, crack-following contours, Schneider curve fitting), which is why the same input produces the same bytes forever and why nothing ever has to leave your machine.

### Who it is for

- **Web and app developers** who want a logo as real vector geometry, a favicon set, a responsive `<picture>` ladder, or a typed React/Vue/Svelte/Solid component — and a number proving the conversion did not damage anything.
- **CI and asset pipelines** that need a gate: `vecline verify --fail-under 0.98` exits non-zero, `vecline vectorize --lossless` fails rather than returning a near-miss.
- **Makers** — laser, plotter, CNC, vinyl — who need centreline (single-stroke) paths, DXF that declares its own physical size, EPS, print PDF, and GRBL-style G-code.
- **Anyone handling documents they cannot upload.** PDF and Office rendering runs through your own machine, not a service.
- **AI agents and IDEs**, through an MCP server whose `measure` and `diff` tools let a model check its own output.

## Install

Node.js **18.17+**. Everything below is one npm package, `vecline` (currently **1.46.0**).

```bash
npm install -g vecline        # the CLI
npm install vecline           # the library
npx vecline info logo.png     # or nothing at all
```

Install footprint, measured on this machine (Windows 11, x64, Node 26.5.0):

| Command | Packages | `node_modules` |
|---|--:|--:|
| `npm install vecline` | 12 | 29 MB |
| `npm install vecline --omit=optional` | 5 | 4.3 MB |

The difference is `sharp` and `resvg`, the native codecs. Without them the zero-dependency core still traces and measures — see [[Library API]].

### The other surfaces

| Surface | How to get it | What it gives you |
|---|---|---|
| **VS Code** | `code --install-extension ShunyaGatha.vecline-vscode`, or the [Marketplace listing](https://marketplace.visualstudio.com/items?itemName=ShunyaGatha.vecline-vscode) | Right-click a PNG/JPEG → SVG, or a component, with the measured SSIM and PSNR in the notification |
| **Figma** | Build `extensions/figma` (`npm install && npm run build`), then in the Figma **desktop** app: `Plugins → Development → Import plugin from manifest…` | Trace, centreline, or pixel-exact on a selected layer; the result is placed beside your layer, never over it |
| **Claude Desktop** | Download [`vecline.mcpb`](https://github.com/shunyagatha/Vecline/releases/latest/download/vecline.mcpb) and open it | One-click MCP install, no config file to edit |
| **Any MCP client** | `{"command": "npx", "args": ["-y", "vecline", "mcp"]}` | 12 tools; see [[MCP Server]] |
| **Browser** | [vecline.xyz](https://vecline.xyz) | The whole toolkit in a tab, nothing uploaded |

The `.mcpb` bundle is 9.6 KB — it is a *launcher*, not a vendored copy of the package. It prefers a `vecline` already on your `PATH` and otherwise runs `npx -y vecline@<pinned> mcp`, so the platform-specific native binaries are chosen at run time rather than baked into one bundle that would fail silently on the wrong OS.

Vecline is also listed in the [MCP registry](https://registry.modelcontextprotocol.io) as `io.github.shunyagatha/vecline` and on [Smithery](https://smithery.ai/servers/shunyagatha/vecline).

## Quick start

The four commands below took **1.4 s** in total on a 400×300 flat-artwork PNG.

```bash
vecline info logo.png                              # what is this, and what should I do with it
vecline vectorize logo.png --verify                # convert, then prove it
vecline rasterize logo.svg -o logo@4x.png --scale 4
vecline verify logo.png logo.svg                   # score any two images, in any combination
```

`info` reads the pixels and recommends a strategy before you commit to one:

```
logo.png  2.1 KB
  format     png
  size       400×300
  space      srgb
  alpha      yes
  colours    4
  run density 1.0%
  best mode  pixel — bit-exact vector output is achievable
```

`vectorize --verify` renders the SVG it just wrote back to pixels and compares it against the input:

```
✓ logo.svg  400×300  pixel mode  4 shapes  2.1 KB → 7.5 KB  189 ms
  · Auto-selected pixel mode: 4 distinct colours, 1.0% run density. Output is bit-exact.

Accuracy  bit-exact (lossless)
  PSNR        ∞
  SSIM        1.000000 (luma 1.000000)
  RMSE        0.0000
```

`PSNR ∞` is not a rounding. It is what PSNR evaluates to when zero pixels differ.

There are 25 commands in all; [[CLI Reference]] documents every flag.

## Three strategies, and when each applies

Raster → SVG has three honest answers, and Vecline exposes all three rather than picking one and hiding the trade.

| Strategy | Output | Exact? | Right for |
|---|---|---|---|
| **`pixel`** | Real vector geometry — a rectangle tiling or contours, integer corners on the pixel grid | **Bit-exact** | Logos, icons, screenshots, diagrams, pixel art, flat colour |
| **`trace`** | Real cubic Bézier curves | Approximate, and measured | Photographs, complex art, anything you want to scale or edit |
| **`embed`** | The bitmap inside an SVG wrapper | **Exact by construction** — payload optionally byte-identical | You need *this exact image*, in an SVG container |

`auto` (the default) inspects the image and chooses between `pixel` and `trace`. `--lossless` overrides everything: it returns a bit-exact result or it fails.

### The same photograph, all four ways

A 320×240 JPEG, 14.5 KB, 89.8% run density, more than 4096 distinct colours. Every row below is `--verify` output — the SVG rendered back and scored, not estimated:

| Mode | Shapes | Size | Pixels exact | PSNR | SSIM | Mean ΔE₀₀ |
|---|--:|--:|--:|--:|--:|--:|
| `pixel` | 42,933 | 1.99 MB | 100% | ∞ | 1.000000 | 0.000 |
| `trace` (auto) | 48 | 53.0 KB | 0.01% | 31.31 dB | 0.847583 | 2.931 |
| `embed` (JPEG preserved) | 1 | 19.7 KB | 87.94% | 58.04 dB | 0.998225 | 0.060 |
| `--lossless` → `embed` (PNG) | 1 | 230.5 KB | 100% | ∞ | 1.000000 | 0.000 |

Three of those rows are worth reading twice, because glossing over them is how tools mislead people:

- **`pixel` *can* do a photograph exactly** — 42,933 shapes and 1.99 MB of them. `auto` never offers it here: it sees >4096 colours at 89.8% run density and routes to `trace`. `--lossless` does consider it, measures it at 8.9x the size of the exact embedded bitmap (2,090,770 vs 236,058 bytes), and says so rather than silently producing that file.
- **`trace` at 0.01% pixels exact — 7 pixels of 76,800 — is not a bug.** A photograph holds more independent information than any compact set of Béziers can encode. Tracing is approximation by definition; the SSIM is how close it got.
- **`embed` with the original JPEG bytes preserved does not render back 100% identical either**, and the reason is instructive: the bytes survive verbatim, but the SVG renderer's JPEG decoder rounds its inverse DCT differently from the reference decoder. Maximum disagreement was 3/255 across 9,264 pixels. No data was lost — two decoders simply disagree in the last bit, and `--lossless` is strict enough to notice, reject that candidate, and re-encode as PNG.

On the flat 400×300 artwork above, all three strategies come back bit-exact and the only question is size: `trace` 4.0 KB, `embed` 3.2 KB, `pixel` 7.5 KB. That is the shape of flat art — see [[Modes and Presets]] for how `auto` decides.

## What makes this different

- **It measures.** SSIM is Wang, Bovik, Sheikh & Simoncelli 2004 with a Gaussian 11×11 window at σ=1.5 and `valid` convolution, matching the reference MATLAB `ssim_index.m`; CIEDE2000 is validated against all 34 pairs of the Sharma, Wu & Dalal test set. Values are comparable against other tools rather than defined by this one. See [[Accuracy and Metrics]].
- **Bit-exact on flat art, by construction and by check.** Crack following puts every vertex on an integer lattice point of the pixel grid, so an antialiasing rasteriser computes coverage of exactly 1.0 inside and 0.0 outside — there is nothing to round. Then the result is rendered back and compared anyway. See [[The Lossless Guarantee]].
- **Local and private.** Nothing is uploaded, ever. All 12 MCP tools are annotated `openWorldHint: false`; Office conversion drives *your* LibreOffice through a child process; PDF rendering uses an optional pure-WASM decoder in-process. There is no server to send anything to.
- **Deterministic, not neural.** Tracing the same photograph twice produced two files with an identical SHA-256. A trained model will still make cleaner shapes out of a difficult photograph — that is the honest trade, and what you get in return is reproducibility, privacy, and numbers you can check.
- **Portable.** `vecline/core` bundles for a browser at **96.4 KB** minified with no `node:` specifier surviving into the output, and takes a plain `{ width, height, data }` — `data` is a `Uint8ClampedArray` of exactly `width * height * 4`, byte-for-byte the layout of `ImageData`, so canvas pixels go straight in.
- **MIT, and honest about limits.** [[Limitations]] is a page, not a footnote.

## Where to go next

**Using it**

| Page | |
|---|---|
| [[CLI Reference]] | All 25 commands and their flags |
| [[Library API]] | Entry points, subpath exports, and which ones need native codecs |
| [[Modes and Presets]] | How `auto` chooses, and when to override it |
| [[Formats]] | Ten raster formats plus SVG; every format it reads, it writes |

**Measurement**

| Page | |
|---|---|
| [[Accuracy and Metrics]] | SSIM, PSNR, CIEDE2000, severity, and what each one cannot tell you |
| [[The Lossless Guarantee]] | `--lossless`, `extract`, and byte-identical round trips |
| [[Comparison]] | Scored against potrace, imagetracerjs and vtracer, on the same renderer |

**Beyond SVG**

| Page | |
|---|---|
| [[Maker Exports]] | Centreline tracing, DXF at a real cut size, EPS, print PDF, G-code |
| [[Documents and Office]] | PDF and Office → images, images → PDF, Office ⇄ PDF |
| [[Web Asset Pipelines]] | Favicons, responsive sets, placeholders, palettes, sprites, components |
| [[Image Editing]] | `vecline edit`, content-aware crop, and the `vecline/ops` entry point |

**Integrations**

| Page | |
|---|---|
| [[MCP Server]] | 12 tools for AI agents and IDEs, and how they degrade when a dependency is absent |
| [[Editor Integrations]] | The VS Code extension and the Figma plugin |
| [[Build and CI]] | The Vite/Rollup plugin, the GitHub Action, and `vecline batch` |
| [[Vecline Studio]] | vecline.xyz, and `vecline serve` for local Office conversion |

**Reference**

| Page | |
|---|---|
| [[Limitations]] | What it cannot do, stated before you invest |
| [[Contributing]] | Building, testing, and why fixtures are generated rather than committed |

Source: [github.com/shunyagatha/Vecline](https://github.com/shunyagatha/Vecline) · [releases](https://github.com/shunyagatha/Vecline/releases) · [CHANGELOG](https://github.com/shunyagatha/Vecline/blob/main/CHANGELOG.md) · [privacy policy](https://vecline.xyz/privacy.html)