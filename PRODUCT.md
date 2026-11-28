# Product

<!-- impeccable:product-schema 1 -->

## Platform

web

## Users

Anyone holding a file in the wrong format: a HEIC from an iPhone that a form won't take, a MOV that needs to be an MP4, a DOCX that must be a PDF, a RAR on a Mac, a PDF to merge, split, compress, sign or fill, a video too big to send. They want the converted file immediately and do not want to upload private documents to an unknown server. (Inferred from the site copy and feature set; not interviewed.)

## Product Purpose

Transmute converts images, video, audio, documents, spreadsheets, data files and archives entirely inside the browser tab, and ships PDF tools, video-to-screenshots and file split/join alongside the converter. Success is the right file, downloaded, with no upload, no account and no limit beyond the device's memory.

## Positioning

Every engine runs locally (WebCodecs, FFmpeg.wasm, pdf.js, pdf-lib, SheetJS, libarchive and others), loaded only when a format needs it. No server ever sees a file, so there is nothing to leak and nothing to pay for.

## Operating Context

Static site on GitHub Pages at xan.gripe/transmute/, part of the xan.gripe family of free tools by k3 (Peel, Deadbolt, Vitra, Vesper). Four views behind hash routes: converter (#), PDF tools (#pdf, #pdf/<tool>), screenshots (#shots), split and join (#split). Files are dropped, picked or pasted.

## Capabilities and Constraints

- 53 input formats and over 400 conversion pairs across seven categories (counts are computed live from js/formats.js).
- PDF tools: merge, split, organize, compress, sign and add text, fill forms.
- Screenshots: evenly spaced or every N seconds, exact frames for MP4/MOV/WebM/MKV/TS.
- Split and join: lazy byte-range parts, no size limit beyond disk.
- Engines load from CDNs on first use; the video fallback engine is about 30 MB.
- Devtools-blocking script in the page head is a deliberate owner choice.

## Brand Commitments

- Name: Transmute. Plain, specific voice: say exactly what converts to what and what the limits are.
- Sibling of Peel; the two link to each other.

## Evidence on Hand

- The live format matrix in js/formats.js; README limitations list.
- No testimonials, user counts or press exist; none may be invented.

## Product Principles

1. The file is the job: drop, pick a format, download, nothing in between.
2. Be exact about formats and limits; never imply a conversion that does not exist.
3. Nothing leaves the device.
4. Every tool is one click from every other, without a learning curve.
