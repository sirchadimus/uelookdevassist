# Changelog

All notable releases of **LookDev Assist**.

---

## Version 1.0 — Initial Release

- **Zero-Setup Multi-Camera Rendering:** Auto-detect `CineCameraActor`s, batch render checked cameras with zero Sequencer or Movie Render Queue setup, and pilot the Level Viewport directly from any camera row.
- **10 Built-In Passes + Custom AOVs:** Export Beauty, Lighting Only, Detail Lighting, Base Color, Metallic, Roughness, Specular, World Normal, Subsurface Color, Ambient Occlusion, and custom Post-Process Material AOVs in one click.
- **Interactive A/B Comparison Viewer:** Strictly clipped auto-fit pan/zoom, draggable **Split Wipe**, **Flicker Mode** (++space++), **Swap A⇄B**, **RGB / Alpha** matte inspection, Clipboard Copy, and Open Folder.
- **Per-Camera Filmstrip Timeline & Persistent Notes:** Dedicated tabs per camera, double-click external open, `Import` / `Clear`, and filename-keyed notes that persist across restarts and re-imports.
- **8 Built-In Presets + Custom Presets:** Quick Draft, Quick Draft (Alpha), High Quality, High Quality (Alpha), Path Tracer Draft, Path Tracer High Quality, AOV Breakdown, and Linear EXR Comp—plus Save As, Update, Delete, and preset-relative `Modified` indicators & Reset controls.
- **Deferred (Lumen) & Path Tracer Support:** 1-click Render Path toggle, Path Tracer controls (`Samples / Pixel`, `Denoiser`, `Max Bounces`, `Filter Width`), and deep material parent-chain shader flushing to prevent cold-render fallback materials.
- **Match Outliner Visibility & VRAM Safeguards:** WYSIWYG Outliner eye-icon sync into PIE renders without dirtying your level, bounded full-res/thumbnail VRAM caching, live Screen % resolution readout, and optional Low-VRAM 2×2 Tiled Rendering.
- **Unreal Engine Compatibility:** Verified on **UE 5.7, 5.8, and 5.9** (`Win64`).
