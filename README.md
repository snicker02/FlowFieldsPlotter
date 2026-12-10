# Flow Field Plotter

Streamline generator for pen plotters: lines follow a flow field (math fields, an image, or guide strokes) and export as true-millimetre SVG. Living particles mode animates the same field.

Live: https://snicker02.github.io/flowfieldsplotter/

## Changelog
- **v2.1.1**
  - The top-bar **Export** panel has **Record video: MP4** and **Record video: WebM**. They switch to Living particles if needed and start recording; a **■ Stop & save video** button shows in the top bar while it records.
- **v2.1.0**
  - Living particles record MP4 as well as WebM: a **Video format** list (MP4 by default) sits above **Record video**. MP4 is H.264 at a constant 30 fps, encoded with WebCodecs and muxed in the page (no library); browsers without WebCodecs H.264 fall back to MediaRecorder MP4, and WebM still uses MediaRecorder (VP9 / VP8).
- **v2.0.1**
  - Each slider's padlock (kept by Randomize unlocked) sits inside its field instead of on a row of its own (needs snicker-kit 0.4.4).
- **v2.0.0**
  - Desktop runs on snicker-kit, the shared snicker02 control system loaded from the site root: a section rail on the left, floating palettes that keep the artwork visible, compact scrub fields, starred settings and search.
  - Export picks any width × height or a size preset (shape kept or free), as PNG, JPG or WebP.
  - Phones use the kit's docked view with tabs, which replaces the app's own phone tabs.
  - Mode-specific sections (Particles, Streamlines, Line style) appear only in their mode.
  - SVG for plotters is in the Export menu; Auto-draw and Redraw sit in the top bar.

## License
MIT License, Copyright (c) 2026 Brad Stefanov (snicker02). See LICENSE.
