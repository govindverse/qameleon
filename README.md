# Qameleon 🦎

**From pixels to possibilities.** A browser-local vector studio by Qlearmind.

Qameleon transforms PNG, JPG and WebP into editable SVG paths. The workspace supports automatic vector tracing, before/after comparison, detail and colour controls, named groups, shape recolouring, gradient editing, local project history, project backups and SVG/PNG/JPG/WebP export. Artwork and projects are not sent to an external service.

**Live demo:** [qlearmind.com/build/tools/qameleon/](https://qlearmind.com/build/tools/qameleon/)

## Status

Version 0.1.0 — first beta. Best for logos, icons and illustrations. Photos may require many paths; text is traced as shapes rather than reconstructed as live editable text. The traced SVG uses standard vector geometry and gradients. Actual CorelDRAW import should be checked on the target CorelDRAW version before relying on it in production.

## Run and build

Requires Node.js 24 and a modern browser with WebAssembly and DecompressionStream.

```sh
npm ci
npm run dev
npm run build
npm test
```

The build produces `dist/index.html`, a self-contained tracer and editor that can open locally without an internet connection. The remaining files in `dist/` support the hosted experience, icons and license notice. Keep the license when redistributing.

Browser-local projects can be cleared by the browser; use the Projects page to back them up.

## Acknowledgment

Qameleon is a derivative of [VectorRabbit](https://github.com/off-by-some/VectorRabbit) by Cassidy Bridges, based on upstream commit `3b0f74387ad4273f0bfc115887f722d8ae954891`. The upstream C++/WebAssembly tracer, editor infrastructure, and test suite are reused under the MIT license. Qlearmind's original Qameleon landing page, chameleon identity, examples, brand palette and metadata distinguish this adaptation. The four raster study images in assets/qameleon-art were generated for Qameleon, then embedded in SVG containers for local preview. The trace engine processes the raster pixels; the examples are not pre-traced SVG outputs. See [LICENSE](LICENSE) for the original copyright and permission notice and [UPSTREAM-README.md](UPSTREAM-README.md) for the upstream technical documentation.

Qlearmind does not claim authorship of VectorRabbit's tracing algorithm or imply affiliation or endorsement by the original author.

## Privacy

No sign-in, watermark, analytics or server-side image processing in this beta. Hosting still receives ordinary page-access requests. Local projects are persisted in IndexedDB and can be deleted or backed up using the workspace.
