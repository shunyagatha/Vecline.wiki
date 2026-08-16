`vecline mcp` starts a [Model Context Protocol](https://modelcontextprotocol.io) server on stdio, so an agent or IDE can call Vecline's conversion, tracing, export and measurement directly instead of shelling out and parsing text.

The implementation is a dependency-free JSON-RPC 2.0 loop (`src/mcp/server.ts`, 437 lines) over the handshake that matters — `initialize`, `notifications/initialized`, `tools/list`, `tools/call`, plus `ping`. It adds nothing to the install: the server imports only `node:` builtins and Vecline's own modules. The package's non-optional dependencies are `commander` and `tinyglobby`; `sharp` and `@resvg/resvg-js` are declared optional.

```console
$ vecline mcp --help
Usage: vecline mcp [options]

Start the MCP server (stdio), exposing vecline as tools for AI agents/IDEs

Options:
  -h, --help  display help for command
```

Everything runs on your machine. Every tool works on local files — eight read and write, four only read — and none of them opens a socket, which is why all twelve are advertised as `openWorldHint: false`.

## The twelve tools

Taken from `tools/list` on v1.46.0, not from memory.

| Tool | Required | Optional | Access |
| --- | --- | --- | --- |
| `vectorize` | `input` | `output`, `mode`, `preset`, `colors` | writes |
| `convert` | `input`, `output` | `cmyk` | writes |
| `centerline` | `input` | `output`, `gcode`, `tool` | writes |
| `measure` | `reference`, `candidate` | — | read-only |
| `diff` | `reference`, `candidate` | `output`, `threshold` | writes |
| `crop` | `input`, `output` | `aspect`, `width`, `height` | writes |
| `palette` | `input` | `colors` | read-only |
| `placeholder` | `input` | — | read-only |
| `image_info` | `input` | — | read-only |
| `doc_to_images` | `input`, `outDir` | `format`, `dpi`, `pages` | writes |
| `office_convert` | `input`, `output` | — | writes |
| `images_to_pdf` | `inputs`, `output` | `dpi` | writes |

Enumerated values, where the schema constrains them:

- `vectorize.mode` — `auto`, `lossless`, `pixel`, `trace`, `embed`
- `vectorize.preset` — `auto`, `logo`, `lineart`, `poster`, `photo`, `detailed`
- `centerline.tool` — `laser`, `pen`

### Annotations

Each tool carries MCP behavioural annotations so a client can decide what needs confirming before it runs. `measure`, `palette`, `placeholder` and `image_info` are `readOnlyHint: true`. The other eight are `destructiveHint: true` and `idempotentHint: true` — destructive because they will overwrite whatever already sits at the output path, which is what "destructive" means in this contract regardless of intent. All twelve are `openWorldHint: false`.

### Three tools worth an agent's attention

`measure` and `diff` do not estimate. They rasterise both sides — SVG input is rendered first — and score the pixels. `measure` returns PSNR, SSIM, mean CIEDE2000 and a `lossless` flag; `diff` returns changed-pixel count and fraction, max and mean CIEDE2000, and SSIM. Either way a model can check its own output rather than assert it worked. `vectorize` with `mode: "lossless"` returns geometry that rasterises back bit-exact on flat artwork.

`diff` requires both images to be the same size and says so rather than resampling silently:

> `Error: Size mismatch: 240×160 vs 480×320. Render both at one size first.`

## Setup

The command is the same everywhere — `npx -y vecline mcp` — but the config file shape is not.

**Claude Desktop** (`claude_desktop_config.json`). Cursor, Windsurf and Continue take the same shape:

```jsonc
{
  "mcpServers": {
    "vecline": { "command": "npx", "args": ["-y", "vecline", "mcp"] }
  }
}
```

**VS Code** (`.vscode/mcp.json` for a workspace). The top-level key is `servers`, not `mcpServers`, and the transport is named explicitly:

```jsonc
{
  "servers": {
    "vecline": { "type": "stdio", "command": "npx", "args": ["-y", "vecline", "mcp"] }
  }
}
```

**Codex** (`~/.codex/config.toml`, or `.codex/config.toml` to scope it to one project). TOML, and the table is `mcp_servers`:

```toml
[mcp_servers.vecline]
command = "npx"
args = ["-y", "vecline", "mcp"]
```

**Claude Code** writes the config for you:

```bash
claude mcp add vecline -- npx -y vecline mcp
```

If you already have Vecline installed (`npm i -g vecline`), use `vecline` as the command and drop the `-y vecline` arguments — it skips npx resolution entirely.

### One-click bundle

Download [`vecline.mcpb`](https://github.com/shunyagatha/Vecline/releases/latest/download/vecline.mcpb) from the latest release and open it with Claude Desktop. No config file to edit.

The bundle is 9,856 bytes and contains four entries — `manifest.json`, `package.json`, `icon.png`, `server/index.js`. It is that small because it is a *launcher*, not a vendored copy of the package. `server/index.js` prefers a `vecline` already on your `PATH` and otherwise spawns `npx -y vecline@1.46.0 mcp`, pinned so a bundle always launches the version it was tested against.

That indirection is deliberate. The image path uses `sharp` and `@resvg/resvg-js`, which ship prebuilt native binaries selected per platform and architecture. Baking them in would mean one `.mcpb` per OS/arch, with the wrong one breaking decoding quietly instead of loudly. Resolving at launch lets npm pick the right binaries for the machine actually running it.

The bundle exposes one optional setting, `soffice_path`, which the manifest maps to the `VECLINE_SOFFICE` environment variable. Leave it empty to auto-detect.

The asset is built and attached by CI on every `v*` tag, so it tracks the release rather than being uploaded by hand. Verified: the `releases/latest/download` URL returns 200, and the manifest inside the current asset reads `1.46.0` — matching `vecline@latest` on npm.

### Registries

Vecline is listed in the [official MCP registry](https://registry.modelcontextprotocol.io) as `io.github.shunyagatha/vecline` and on [Smithery](https://smithery.ai/servers/shunyagatha/vecline). Both are declared `stdio` / local: a hosted deployment would quietly break the guarantee that nothing is uploaded, so there is no remote endpoint to point at.

## Capability probing

Two of the tools need something Vecline deliberately does not bundle. PDF rendering needs the optional `mupdf` package, which is not a dependency of `vecline` at all — not even an optional one — so you install it yourself with `npm i mupdf`. The Office paths need your own LibreOffice.

Rather than failing cold, the server probes for both once and folds the result into the tool descriptions returned by `tools/list`. An agent then picks a different tool or tells you what to install, instead of retrying something that cannot work.

Here is the real annotation from a machine that has `mupdf` but no LibreOffice:

```
doc_to_images  … [LIMITED on this machine: Office input needs LibreOffice (install from libreoffice.org).]
office_convert … [UNAVAILABLE on this machine: needs LibreOffice (install from libreoffice.org, or set VECLINE_SOFFICE).]
```

The other ten come back with no capability note on the description. `doc_to_images` gets a different note depending on what is missing — one for absent `mupdf`, one for absent LibreOffice, and a combined one when both are gone, because SVG input still works in every case.

Calling an unavailable tool anyway returns an `isError: true` result with a message you can act on rather than a stack trace:

> `Error: LibreOffice was not found. vecline drives your local LibreOffice for Office⇄PDF conversion — nothing is bundled, so the install stays tiny. Install it from https://www.libreoffice.org/ (or `brew install --cask libreoffice`, `apt install libreoffice`), or point VECLINE_SOFFICE at the soffice binary.`

### Where the probe is approximate

Two limits, both worth knowing before you trust the annotation:

- **It is an existence check, not an execution check.** The LibreOffice probe looks at `VECLINE_SOFFICE`, then `SOFFICE_PATH`, then a short list of standard install locations per platform, and reports available if a file is *there*. Pointing `VECLINE_SOFFICE` at any existing file flips `office_convert` to available — setting it to a `package.json` was enough to clear every capability note from `tools/list`. The failure then surfaces at call time instead.
- **A LibreOffice that is only on `PATH` reads as unavailable.** The probe does not search `PATH`, but `office_convert` falls back to a bare `soffice` invocation, so the tool can succeed on a machine where the annotation says it will not. If that is your setup, set `VECLINE_SOFFICE` to the binary and the two will agree.

The probe result is cached for the life of the process. Install LibreOffice or `mupdf` while the server is running and you must restart it before `tools/list` reflects the change.

Office input is recognised by extension: `docx`, `doc`, `odt`, `rtf`, `xlsx`, `xls`, `ods`, `pptx`, `ppt`, `odp`.

## A worked session

You can drive the server by hand — it is line-delimited JSON on stdin and stdout. This is a real transcript, not a sketch. The input was a 240×160 PNG of four flat colour quadrants (635 bytes).

```console
$ printf '%s\n' \
  '{"jsonrpc":"2.0","id":1,"method":"initialize","params":{}}' \
  '{"jsonrpc":"2.0","id":2,"method":"tools/call","params":{"name":"vectorize","arguments":{"input":"flat.png","output":"flat.svg","mode":"lossless"}}}' \
  | vecline mcp
{"jsonrpc":"2.0","id":1,"result":{"protocolVersion":"2024-11-05","capabilities":{"tools":{}},"serverInfo":{"name":"vecline","version":"1.46.0"}}}
{"jsonrpc":"2.0","id":2,"result":{"content":[{"type":"text","text":"Wrote flat.svg — pixel mode, 4 shapes, 4 colours, lossless=true."}]}}
```

The tool claims `lossless=true`. Do not take its word for it — that is what `measure` is for:

```console
$ printf '%s\n' \
  '{"jsonrpc":"2.0","id":3,"method":"tools/call","params":{"name":"measure","arguments":{"reference":"flat.png","candidate":"flat.svg"}}}' \
  | vecline mcp
{"jsonrpc":"2.0","id":3,"result":{"content":[{"type":"text","text":"{\n  \"psnr\": \"Infinity\",\n  \"ssim\": 1,\n  \"deltaE\": 0,\n  \"lossless\": true\n}"}]}}
```

PSNR `Infinity`, SSIM `1`, mean ΔE `0`. The SVG was re-rendered to pixels and compared against the source; there is no differing pixel. The output is 341 bytes against the PNG's 635, and it is four real `<path>` elements, not an embedded bitmap.

That two-step loop — call a tool, then measure the result — is the reason to hand an agent this server rather than a hosted vectoriser. The agent can verify.

### Honest note on `mode`

`lossless` means *provably bit-exact*, not *always vector geometry*. Among the candidates that verify bit-exact it takes real geometry, unless that geometry would be more than 4x the size of the embedded bitmap — then it takes the bitmap.

On the flat PNG above that guard never bit, and the answer was `pixel` mode with four real paths. On `corpus/src/logo-tux.png` — 265×314, 194 distinct colours, anti-aliased — the same request resolved to `embed` mode: one shape, the raster embedded. The note it returns says why:

```
Exact geometry would be 9.7x larger than the embedded bitmap (156,782 vs 16,222 bytes),
so the bitmap was used. Both are bit-exact; pass --prefer geometry to force real paths.
```

`lossless=true` is still true; it just is not what you wanted. The MCP schema has no `prefer` argument, so ask for `mode: "pixel"` instead — on that same logo it returns 193 shapes and still measures bit-exact — or `mode: "trace"` if you want fewer, smoother shapes and are willing to read the score (it comes back at 32 shapes and not lossless).

## Protocol details

Things worth knowing if you are writing a client rather than using one.

| | |
| --- | --- |
| Transport | stdio, one JSON object per line |
| Protocol version | `2024-11-05`, replied unconditionally |
| Server info | `{ name: "vecline", version: "1.46.0" }` |
| Capabilities | `{ tools: {} }` only |

The server **ignores the `protocolVersion` you request** and always answers `2024-11-05`. Sending `2025-06-18` in `initialize` still returns `2024-11-05`. Clients that accept the server's stated version work fine; a client that hard-requires a newer one will not.

There are no resources, no prompts and no sampling — anything outside the five supported methods returns a JSON-RPC `-32601`:

```json
{"jsonrpc":"2.0","id":3,"error":{"code":-32601,"message":"Method not found: resources/list"}}
```

Unless it arrives without an `id`. A message with no `id` is a notification, and an unknown notification is dropped in silence rather than answered with an error — which is why `notifications/initialized` costs nothing to send.

**Responses are not ordered.** Each input line is dispatched independently and its reply is written when it resolves, so a slow `vectorize` can answer *after* a later `image_info`. This is legal — the `id` is what pairs a reply to its request — but a client that assumes FIFO will mis-attribute results.

Tool failures come back as a successful JSON-RPC result carrying `isError: true` and a text message prefixed `Error: `, not as a JSON-RPC error object. That is the MCP convention: the call was delivered, the work did not succeed, and the model gets to read why.

## Troubleshooting

**Nothing happens / the client shows the server as failed.** Run `npx -y vecline mcp` in a terminal and type a line of JSON at it. If `initialize` answers, the problem is in the client config, not the server. Node 18.17 or newer is required.

**stdout must stay clean.** stdout is the JSON-RPC channel; a single stray byte corrupts the stream. The server never writes to it except to reply, and the `.mcpb` launcher inherits stdio untouched and puts its own failures on stderr. If you wrap the command in a shell script, keep your own output on stderr.

**The `.mcpb` bundle refuses to start.** It needs either `vecline` or `npx` to be runnable, and says so on stderr if neither is. Install Node from nodejs.org, or `npm install -g vecline`.

**`office_convert` says UNAVAILABLE but LibreOffice is installed.** It is probably on `PATH` only. Set `VECLINE_SOFFICE` to the `soffice` binary and restart the server.

**PDF input fails in `doc_to_images`.** `npm i mupdf`, then restart the server so the probe re-runs.

## See also

- [[CLI Reference]] — the same operations as commands, with more options than the MCP schemas expose
- [[API Reference]] — calling the same code from JavaScript