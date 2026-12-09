# Pinch

**Press big files small. Keep the quality.**

Pinch is a fast, 100% on-device file compressor for **images**, **videos**, and **large documents**. Everything runs locally in your browser using native Web APIs — no files are ever uploaded to a server.

## Features

- **Images**: Compress JPG, PNG (true 8-bit Median-Cut indexed PNG with transparency), WebP, AVIF, and SVG with progressive multi-step downscaling, subtle crispness sharpening, and an interactive **Before / After split slider**.
- **Videos**: Compress MP4, WebM, MOV, and MKV with perceptual resolution/framerate/bitrate co-optimization, silent audio capture, and optional audio removal.
- **Documents**:
  - **PDF (`.pdf`)**: Structural optimizer that keeps 100% vector text, fonts, links, and layout intact while recompressing oversized embedded images, deflating streams, stripping metadata/thumbnails, and removing orphaned objects.
  - **Office & E-Books (`.docx`, `.pptx`, `.xlsx`, `.odt`, `.odp`, `.ods`, `.epub`)**: Optimizes embedded media inside the document archive while preserving every word, slide, formula, and chart.
  - **Web & Text Docs (`.html`, `.svg`, `.json`, `.xml`, `.csv`, `.txt`, `.md`)**: Smart in-place minification or lossless `.zip` archiving.
- **Batch Mode**: Drop multiple files at once and download all compressed results in a single `.zip`.
- **Light & Dark Mode**: Automatic system detection with manual toggle.
