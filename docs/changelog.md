# Changelog

All notable releases of **LookDev Assist**.

---

## Version 1.0 — Initial Release

- **Dockable Editor Tab & Toolbar Integration:** Launches from the dedicated Level Editor toolbar icon or **`Window → LookDev Assist`** as a native dockable tab—split side-by-side with your Level Viewport or float cleanly on a second monitor without Unreal's bottom Content Drawer / Output Log bar.
- **Zero-Setup Multi-Camera Rendering:** Auto-detects every `CineCameraActor` in your level (starting unchecked on a new session so you choose exactly what to render), lets you pilot the Level Viewport straight to any camera in one click, and batch-renders checked cameras with zero Sequencer or Movie Render Queue setup.
- **10 Built-In Passes + Custom AOVs:** Export Beauty, Lighting Only, Detail Lighting, Base Color, Metallic, Roughness, Specular, World Normal, Subsurface Color, Ambient Occlusion, and custom Post-Process Material AOVs in one click.
- **Interactive A/B Comparison Viewer:** Strictly clipped auto-fit pan/zoom (`5%–1600%`), draggable **Split Wipe**, **Flicker Mode** (++space++), **Swap A⇄B** (`⇄`), **RGB / Alpha** matte inspection, Clipboard Copy, Open Folder, and a clean **Help** dialog with version, documentation, and support links.
- **Per-Camera Filmstrip Timeline & Persistent Notes:** Dedicated tabs per camera, double-click external open, non-destructive `Import` / `Clear`, and filename-keyed notes (`lookdev_timeline.json`) that persist across restarts and re-imports.
- **8 Built-In Presets + Custom Project Presets:** Quick Draft, Quick Draft (Alpha), High Quality, High Quality (Alpha), Path Tracer Draft, Path Tracer High Quality, AOV Breakdown, and Linear EXR Comp—plus Save As, Update, Delete, and preset-relative `● Modified` indicators & Reset controls.
- **Deferred (Lumen) & Path Tracer Support:** 1-click Render Path toggle, Path Tracer controls (`Samples / Pixel`, `Denoiser`, `Max Bounces`, `Filter Width`), and deep material parent-chain shader flushing to prevent cold-render fallback materials.
- **Match Outliner Visibility & VRAM Safeguards:** Mirrors Outliner eye-icon hidden actors, light rigs, post-process volumes, and sublevels into temporary PIE renders without dirtying your level, plus bounded full-res/thumbnail VRAM caching, live Screen % resolution readout, and optional Low-VRAM 2×2 Tiled Rendering.
- **Unreal Engine Compatibility:** Verified on **UE 5.7** (`MRQ`), **UE 5.8** (`MRG`), and **UE 5.9** (`MRG`) on Windows 64-bit (`Win64`).
