# LookDev Assist

**Render. Compare. Refine.** — Zero-setup multi-camera, multi-pass, and Path Tracer still rendering with an integrated A/B Split-Wipe & Flicker timeline, built for **Character, Prop, and Environment Look-Dev Artists** in Unreal Engine.

<!-- Replace https://www.fab.com with your live Fab product page URL once published -->
**Available on Fab:** [View LookDev Assist on Fab](https://www.fab.com) *(listing link coming soon)*

![LookDev Assist Overview](assets/hero_cover.jpg){ .doc-hero }

---

## About the Plugin

Iterating on shaders, skin shading, lighting rigs, or material polish in Unreal Engine typically means building Level Sequences, configuring Movie Render Queue / Graph settings, exporting stills to disk, and switching over to an external image viewer to compare versions.

**LookDev Assist** streamlines that entire look-dev loop into a single clean Editor window—**no Sequencer or Movie Render Queue setup required**.

---

## Key Features

- **Zero-Setup Multi-Camera Rendering:** Auto-detects every `CineCameraActor` in your level, lets you pilot the Level Viewport straight to any camera in one click, and batch-renders checked cameras automatically.
- **10 Built-In Passes + Custom AOVs:** Export Beauty, Lighting Only, Detail Lighting, Base Color, Metallic, Roughness, Specular, World Normal, Subsurface Color, Ambient Occlusion, and custom Post-Process Material AOVs in one click.
- **Interactive A/B Comparisons:** Compare any two renders side-by-side with a draggable **Split Wipe**, instant **Flicker** (++space++), **Swap A⇄B**, synced pan/zoom, and **RGB / Alpha** matte inspection.
- **Per-Camera Timeline & Persistent Notes:** Dedicated filmstrip tab per camera with timestamps, double-click external open, non-destructive `Import` / `Clear`, and filename-keyed artist notes that survive restarts.
- **Deferred (Lumen) & Path Tracer Support:** Switch between Lumen and Path Tracer in one click with dedicated controls for Samples/Pixel, Denoiser, Max Bounces, Filter Width, and cold-render shader protection.
- **Studio Presets & Full Output Controls:** Includes 8 built-in presets, custom user presets, PNG (8/16-bit + Alpha), EXR (16/32-bit Linear), JPEG, custom resolutions, filename tokens, and VRAM safeguards.
- **Match Outliner Visibility:** Hiding lights, light-rig folders, backdrops, post-process volumes, or meshes with the Outliner eye icon automatically hides them in renders without modifying or dirtying your level.

---

## Technical Requirements

| Requirement | Details |
| :--- | :--- |
| **Plugin Version** | `1.0` (Editor-only plugin — zero runtime game overhead) |
| **Supported Unreal Engine Versions** | **UE 5.7, 5.8, and 5.9** |
| **Supported Platform** | Windows 64-bit (`Win64`) |
| **Required Built-In UE Plugins** | `Movie Render Queue` and `Level Sequence Editor` *(auto-enabled)* |
| **Render Pipeline Backends** | Movie Render Graph (`MRG`) on UE 5.8+; Movie Render Queue (`MRQ`) on UE 5.7 |
| **Path Tracer Requirements** | DirectX 12 GPU with **Support Hardware Ray Tracing** & **Path Tracing** enabled in Project Settings |
| **PNG Alpha Requirements** | **Alpha Output** (`r.PostProcessing.PropagateAlpha`) enabled in Project Settings |
| **Supported Output Formats** | `PNG` (8 / 16-bit + Alpha), `EXR` (16 / 32-bit float + Linear), `JPEG` (8-bit) |

---

## Clean Project Footprint

LookDev Assist never writes temporary sequences, caches, or user files into your `Content/` or `Plugins/` folders:

- **Settings & Custom Presets:** `<YourProject>/Saved/LookDevAssist/`
- **Rendered Images & Persistent Notes:** Your chosen **Export Location** *(defaults to `<YourProject>/Saved/LookDevAssist/Renders/`)*
