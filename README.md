# PPTX to Video

Electron desktop app that converts a PowerPoint (`.pptx`) presentation into an
MP4 video. Slide parsing is real (no stub/mock): it unzips the `.pptx` OOXML
package and reads the actual slide XML (text runs with formatting, images,
backgrounds, theme colors). Video export is done by shelling out to a real
`ffmpeg` binary via `fluent-ffmpeg`.

## How it works

1. **Parse** (`src/lib/pptx-parser.js`) — unzips the `.pptx` with `jszip`,
   parses `ppt/presentation.xml`, each `ppt/slides/slideN.xml`, and relevant
   `.rels`/theme files with `fast-xml-parser`. Produces slide size, background,
   and a list of shapes (text with per-run bold/italic/color/font/size, or
   images resolved from `ppt/media`).
2. **Render** (`src/lib/slide-renderer.js`) — for each slide, builds an HTML
   page laying out the parsed shapes with pixel positions derived from the
   EMU coordinates, loads it into an offscreen `BrowserWindow`, and captures
   a PNG frame at the requested resolution.
3. **Export** (`src/lib/video-exporter.js`) — feeds the PNG frames into
   `ffmpeg` with a `-filter_complex` graph (per-slide duration, optional
   fade transition, optional background audio track) to produce an `.mp4`.

## Development

```bash
npm install
npm start          # launch the Electron app
```

`ffmpeg` is resolved via `src/lib/ffmpeg-path.js`:
- Packaged app → the `ffmpeg.exe` bundled under `resources/ffmpeg-win64` (see below).
- Dev/test → the `FFMPEG_PATH` env var if set, otherwise whatever `ffmpeg` is
  on your `PATH`. Install ffmpeg locally (e.g. `apt install ffmpeg`, `brew
  install ffmpeg`) for `npm start` to be able to export video.

### Automated pipeline smoke test

Runs parse → render → export end-to-end against a generated sample `.pptx`
(no PowerPoint required) and asserts a non-trivial `.mp4` comes out:

```bash
node scripts/generate-sample-pptx.js sample.pptx
FFMPEG_PATH=/path/to/ffmpeg npx electron scripts/test-pipeline.js sample.pptx
```

On Linux without a display, run it under Xvfb (Electron's offscreen renderer
still needs a display backend to initialize):

```bash
FFMPEG_PATH=/path/to/ffmpeg xvfb-run -a npx electron --no-sandbox scripts/test-pipeline.js sample.pptx
```

## Building the Windows .exe

```bash
node scripts/fetch-ffmpeg.js   # downloads a real ffmpeg.exe into resources/ffmpeg-win64/
npm run dist:win                # electron-builder --win nsis portable --x64
```

Output lands in `release/`:
- `PPTX to Video Setup <version>.exe` — NSIS installer.
- `PPTX to Video <version>.exe` — portable, no-install single-file build.

Both bundle `resources/ffmpeg-win64/ffmpeg.exe` as an extra resource, so the
packaged app doesn't depend on the end user having ffmpeg installed.

Building the NSIS installer target on Linux requires `wine` (electron-builder
runs the Windows `makensis.exe` through it); the portable target does not.
On a real Windows machine, or in CI with `electron-builder`'s own Windows
runners, both targets build natively without wine.

### Building behind a GitHub-restricted network

electron-builder and Electron itself normally fetch their toolchain (NSIS,
the Electron binary for the target platform, etc.) from `github.com` release
assets. If your network blocks that, point the two downloaders at mirrors
that serve the same files, e.g.:

```bash
export ELECTRON_MIRROR="https://npmmirror.com/mirrors/electron/"
export ELECTRON_BUILDER_BINARIES_MIRROR="https://npmmirror.com/mirrors/electron-builder-binaries/"
npm run dist:win
```

## Project layout

```
src/main/main.js         Electron main process, IPC handlers
src/preload/preload.js   contextBridge API exposed to the renderer
src/renderer/            UI: pick a .pptx, set durations/transition, export
src/lib/pptx-parser.js   real OOXML slide parsing
src/lib/slide-renderer.js  slide -> PNG frame rendering
src/lib/video-exporter.js  frames -> .mp4 via ffmpeg
src/lib/ffmpeg-path.js   resolves which ffmpeg binary to shell out to
scripts/fetch-ffmpeg.js  downloads ffmpeg.exe for bundling into the Windows build
scripts/generate-sample-pptx.js  builds a minimal real .pptx fixture for testing
scripts/test-pipeline.js  end-to-end smoke test (parse/render/export)
```
