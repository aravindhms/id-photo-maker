# Passport & ID Photo Sheet Tiler

A 100% client-side, single-page HTML5 `<canvas>` utility for cropping portrait photos to official biometric ID standards and tiling crisp 300 DPI copies onto standard print sheets (`A5`, `4×6 in`, `A4`).

**Live Demo:** https://id-photo-maker-six.vercel.app

![Passport & ID Photo Sheet Tiler — Split View Workspace](assets/preview.png)

## Features

- **100% Local & Private:** Photos are processed strictly in the browser—never uploaded to any server.
- **Portrait Loader & Studio Sample:** Drag-and-drop or file picker (`JPEG`, `PNG`, `WebP`) with EXIF orientation support, plus a built-in high-res sample portrait.
- **Official ID Dimension Presets:**
  - India Passport / Visa / OCI (`35 × 45 mm`)
  - US / India OCI Square (`51 × 51 mm`)
  - Schengen / UK / EU / Australia (`35 × 45 mm`)
  - PAN Card / Stamp Size (`25 × 35 mm`)
  - Custom width/height in `mm`
- **Interactive Biometric Cropper:** Drag-to-pan, wheel-to-zoom, arrow-key nudging, fine straighten (`-10°` to `+10°` in `0.1°` increments), horizontal flip, and toggleable non-printing alignment guides.
- **Automatic Background Replacement:** Replace backgrounds locally in-browser using either an on-device MediaPipe AI Portrait Mask (`selfie_segmenter` WASM) or a zero-network Offline Wall Cutout fallback, with Pure White, Studio Off-White, Light Blue, Passport Blue, or custom color swatches plus mask cutoff and edge softness controls.
- **Tone & Studio Polish:** Brightness, Contrast, Warmth/White Balance, and subtle 3×3 unsharp print sharpening.
- **Print Sheet Layout Engine:** Auto-optimized or manual orientation for `A5`, `4×6 in`, and `A4`, configurable gap/margin, `0.5pt` borders, and two cut-guide modes (`Mid-Gutter Scissor Lines` and `Exact Photo Edges`).
- **300 DPI Print & Export:** Lossless PNG (with `pHYs` 300 DPI metadata), 98% JPEG (with JFIF 300 DPI metadata), and exact-millimeter `window.print()` / PDF output.

## Usage

Open `index.html` directly in any modern browser or serve it via any static file host.
