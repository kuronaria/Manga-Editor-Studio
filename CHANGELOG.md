# Changelog

All notable changes to this project are listed here. The format is loosely based
on [Keep a Changelog](https://keepachangelog.com/), and versioning follows SemVer
(the `0.x` line is alpha — things may still change).

## [0.1.1] - 2026-12-25

### Added
- **Clean quality (Fast / Best)** in Detection settings — Lama MPE (faster, lighter)
  vs Lama Large (best quality).
- **Detection settings** panel: detection size, box threshold, unclip ratio — used by
  Auto-TL and OCR so box placement / cleaning can be tuned per material.
- **Auto-fit**: box text automatically shrinks to fit its box (toggle in the Text panel).

### Changed
- **Manga-aware translation prompts** — more natural, idiomatic wording, kept concise
  so it fits a speech bubble.

### Fixed
- OCR now writes its result to the box it was run on, even if another box is selected
  while the request is still in flight.

### Performance
- Local OCR cleans the selected region in a **single** backend call (previously two
  full pipeline runs).

## [0.1.0] - initial alpha

- First public release: a manual manga editor built on top of
  [manga-image-translator](https://github.com/zyddnys/manga-image-translator).
- Features: page queue, manual two-click box selection, OCR (local manga-ocr or an
  OpenAI-compatible "Proxy"), per-page Auto-TL, ML clean/inpaint + manual white/black/
  erase brush, glossary (names/terms + honorifics), typesetting (font/size/align/outline),
  per-page layers, and PNG export.
