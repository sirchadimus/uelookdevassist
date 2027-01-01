# Presets & Render Settings

LookDev Assist ships with **8 ready-to-use built-in presets** plus full support for saving, updating, and deleting your own custom configurations.

![Presets and Output Controls](assets/presets_output.jpg){ .doc-shot }

---

## Built-In Presets

Built-in presets are read-only so you always have reliable baselines. Selecting a preset loads its passes, Render Options, and Output Settings—**without ever overwriting your Export Location**.

| Preset | Render Path | Passes | Resolution | Format & Depth | Key Settings |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Quick Draft** *(Default)* | Deferred (Lumen) | Beauty | 1080p (`1920×1080`) | PNG 8-bit | 1 Spatial · 8 Warm-Up · Cinematic · LOD 0 · Outliner Vis |
| **Quick Draft (Alpha)** | Deferred (Lumen) | Beauty | 1080p (`1920×1080`) | PNG 8-bit + Alpha | Same as Quick Draft with **Transparent Background (Alpha)** enabled |
| **High Quality** | Deferred (Lumen) | Beauty | 4K (`3840×2160`) | PNG 16-bit | 8 Spatial · AA None · 32 Warm-Up · Disable Streaming · Lumen Boost · VSM HQ · Nanite RT |
| **High Quality (Alpha)** | Deferred (Lumen) | Beauty | 4K (`3840×2160`) | PNG 16-bit + Alpha | Same as High Quality with **Transparent Background (Alpha)** enabled |
| **Path Tracer Draft** | Path Tracer | Beauty | 1080p (`1920×1080`) | PNG 8-bit | 64 SPP · Denoiser ON · 12 Bounces · Filter Width 2.0 · 8 Warm-Up |
| **Path Tracer High Quality** | Path Tracer | Beauty | 4K (`3840×2160`) | PNG 16-bit | 256 SPP · Denoiser ON · 16 Bounces · Filter Width 2.0 · Disable Streaming · Nanite RT |
| **AOV Breakdown** | Deferred (Lumen) | 8 Passes *(Beauty, Detail Lighting, Base Color, Metallic, Roughness, Specular, World Normal, AO)* | 1440p (`2560×1440`) | PNG 8-bit | 4 Spatial · AA None · 24 Warm-Up · Disable Streaming |
| **Linear EXR Comp** | Deferred (Lumen) | 7 Passes *(Beauty + 6 PBR Buffers)* | 4K (`3840×2160`) | EXR 16-bit Linear | Disable Tone Curve ON · 8 Spatial · AA None · 32 Warm-Up · Lumen Boost · VSM HQ |

### Custom Presets & Modified Indicators

- **Edit Freely:** After picking any preset, tweak any option you like. An amber **`● Modified`** dot appears on fields and sections that differ from the currently selected preset.
- **Save As:** Save your tweaked configuration as a reusable **Custom** preset (stored per-project in `Saved/LookDevAssist/Presets/`).
- **Update / Delete:** When a Custom preset is selected, click **Update** to overwrite it in place or **Delete** to remove it.
- **Reset / Reset All:** Reset an individual section—or all Render Options at once—back to the active preset's baseline.

---

## Render Path: Deferred (Lumen) vs. Path Tracer

![Lumen and Path Tracing Support](assets/path_tracing.jpg){ .doc-shot }

Use the 1-click segmented switch at the top of **Render Options** to toggle between:

- **Deferred (Lumen):** Fast real-time raster/Lumen pipeline for rapid look-dev iterations and multi-pass breakdowns.
- **Path Tracer:** Ground-truth unbiased ray tracing for Beauty renders (technical/buffer passes still render automatically via Deferred).

### Path Tracer Controls

| Setting | Range | Notes |
| :--- | :--- | :--- |
| **Samples / Pixel** | `1–2048` | `64` for quick drafts, `128–256` with Denoiser ON for look-dev, `512+` with Denoiser OFF for raw micro-detail. |
| **Path Tracer Denoiser** | On / Off | Cleans noise cleanly at moderate SPP; turn off at high SPP (`512+`) if you want zero pore softening. |
| **Max Bounces** | `1–32` | `12–16` is ideal for realistic skin subsurface, eyes, hair, and studio bounce lighting. |
| **Filter Width** | `0.5–4.0` | Lower values (`1.5–2.0`) keep skin pores and fine normal maps sharper than Unreal's default `3.0`. |

!!! info "Cold-Render Shader Protection"
    LookDev Assist automatically walks every scene material's full `MaterialInstance → Parent → Base UMaterial` chain and synchronously finishes pending shader and asset compilations before Frame 0—preventing Unreal's default checkerboard fallback material when switching from a Lit viewport straight to Path Tracing.

---

## Render Controls (All in One Panel)

![Render Controls in One Panel](assets/render_controls.jpg){ .doc-shot }

### Anti-Aliasing

- **Spatial Samples (`1–256`):** Sub-pixel jittered samples averaged per still frame (applies to Deferred/Lumen & technical passes).
- **Override Anti-Aliasing & AA Method (`None`, `FXAA`, `TAA`, `TSR`):** Pair **None** with **8+ Spatial Samples** for maximum crispness without temporal blur.
- **Engine Warm-Up / Render Warm-Up:** Lets Lumen GI, reflections, hair/cloth, and exposure converge cleanly before capturing Frame 0.

### Game Overrides

- **Enable Game Overrides:** Master switch applied only during capture (never alters your Editor viewport).
- **Cinematic Quality Scalability:** Temporarily bumps all scalability groups to Cinematic during render.
- **Disable Texture Streaming:** Forces mip 0 across textures for maximum close-up sharpness. *(Uses more GPU VRAM on 8–12 GB cards—leave OFF in heavy scenes if you approach VRAM limits.)*
- **Force LOD 0:** Keeps static/skeletal meshes, MetaHumans, and hair grooms locked to highest-detail LOD 0.
- **Disable Grass / Foliage Culling:** Prevents distance culling on foliage for environment look-dev.
- **Match Outliner Visibility *(ON by default)*:** Automatically mirrors Editor **Outliner eye-icon** visibility (actors, lights, skylights, light-rig folders, post-process volumes, backdrops, and hidden sublevels) onto the temporary render world—so what you hide in your viewport stays hidden in your renders without modifying or dirtying your level.
- **Low-VRAM Tiled Render (2×2):** Splits heavy 4K–8K renders into 2×2 tiles (10% overlap, paged to system RAM) to reduce peak framebuffer/GBuffer VRAM by ~75%.

!!! warning "Low-VRAM Tiled Render Trade-Off (Deferred / Lumen)"
    In **Deferred (Lumen)** mode, Unreal alters/disables Auto-Exposure and Vignette and runs Lumen screen traces per tile, which can subtly shift overall brightness or soft bounce lighting compared to non-tiled renders. Lock Exposure to **Manual** for consistent brightness; tiled rendering behaves cleanest in **Path Tracer** or with Bloom disabled.

### Console Variables (CVARs)

- **Depth of Field (`0–4`):** Overrides `r.DepthOfFieldQuality` for Beauty renders (when set to `0` in Path Tracer mode, also disables `r.PathTracing.EnableReferenceDOF`).
- **Bloom (`0–5`):** Overrides `r.BloomQuality`.
- **Screen % (`25–200%`):** Overrides `r.ScreenPercentage` for supersampling (shows a live **Internal Resolution** readout and an amber VRAM warning above 4K).
- **Lumen Reflections Override:** Enables `r.Lumen.Reflections.Allow` with sliders for **Max Roughness** (`0.0–1.0`) and **Max Bounces** (`1–8`).
- **Virtual Shadow Maps (VSM) High Quality:** Boosts local VSM resolution LOD bias and SMRT ray/sample counts.
- **Nanite Full-Detail Ray Tracing:** Sets `r.RayTracing.Nanite.Mode = 1` so ray-traced shadows, Lumen, and Path Tracing trace full-detail Nanite geometry instead of fallback proxy meshes.
- **Custom CVARs (`+ Add Custom CVAR`):** Add any Unreal console variable key-value pair—applied only during the render and reverted automatically afterward.

---

## Output Settings

| Option | Details |
| :--- | :--- |
| **File Format & Bit Depth** | **PNG** (`8-bit`, `16-bit`), **EXR** (`16-bit`, `32-bit float`), **JPEG** (`8-bit`). |
| **Transparent Background (Alpha)** | Shown for **PNG**; writes alpha transparency when Project Settings *Alpha Output* is enabled. |
| **Disable Tone Curve (Linear)** | Shown for **EXR**; exports raw scene-linear data for Nuke, Photoshop, or DaVinci Resolve. |
| **Resolution** | `1080p`, `1440p`, `4K`, or any **Custom** Width × Height (`64–16384`). |
| **File Name Format** | Supports tokens: `{camera_name}`, `{pass_name}`, `{date}`, `{frame_number}`. |
| **Export Location** | Defaults to `<ProjectRoot>/Saved/LookDevAssist/Renders`. Remembered per-project and never overwritten by Presets. |
