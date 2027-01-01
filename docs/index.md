# LookDev Assist

**Render. Compare. Refine.** — Zero-setup multi-camera, multi-pass, and Path Tracer still rendering with an integrated A/B Split-Wipe & Flicker timeline, built for **Character, Prop, and Environment Look-Dev Artists** in Unreal Engine.

![LookDev Assist Overview](assets/hero_cover.jpg){ .doc-hero }

[:material-download: Installation Guide](installation.md){ .md-button .md-button--primary }
[:material-rocket-launch: Quick Start Guide](quick-start.md){ .md-button }
[:material-bug-outline: Support / Report a Bug](https://docs.google.com/forms/d/e/1FAIpQLSf9Kj5_hd9ILm6wzrVdcuyqogbfa-D_kgemeg2M8zPkPE8pJg/viewform){ .md-button }

---

## About the Plugin

Iterating on shaders, skin shading, lighting rigs, or material polish in Unreal Engine typically means building Level Sequences, configuring Movie Render Queue / Graph settings, exporting stills to disk, and switching over to an external image viewer to compare versions.

**LookDev Assist** streamlines that entire look-dev loop into a single clean Editor window—**no Sequencer or Movie Render Queue setup required**.

---

## Key Features

<div class="lda-grid" markdown>
<div class="lda-card" markdown>
#### Zero-Setup Multi-Camera
Auto-detects every `CineCameraActor` in your level, pilots the viewport straight to any camera in one click, and batch-renders checked cameras automatically.
</div>
<div class="lda-card" markdown>
#### 10 Built-In Passes + Custom AOVs
Export Beauty, Lighting, Detail Lighting, Base Color, Metallic, Roughness, Specular, World Normal, Subsurface Color, Ambient Occlusion, and custom Post-Process Material AOVs in one click.
</div>
<div class="lda-card amber" markdown>
#### Interactive A/B Comparisons
Compare any two renders side-by-side with a draggable **Split Wipe**, instant **Flicker** (++space++), **Swap A⇄B**, synced pan/zoom, and **RGB / Alpha** matte inspection.
</div>
<div class="lda-card" markdown>
#### Per-Camera Timeline & Persistent Notes
Dedicated filmstrip tab per camera with timestamps, double-click external open, non-destructive `Import` / `Clear`, and filename-keyed artist notes that survive restarts.
</div>
<div class="lda-card amber" markdown>
#### Deferred (Lumen) & Path Tracer
Toggle between Lumen and Path Tracer in one click with dedicated controls for Samples/Pixel, Denoiser, Max Bounces, Filter Width, and cold-render shader protection.
</div>
<div class="lda-card" markdown>
#### Studio Presets & Match Outliner Visibility
Includes 8 built-in presets, custom user presets, full PNG/Alpha/EXR/JPEG output controls, VRAM safeguards, and automatic Outliner eye-icon visibility matching.
</div>
</div>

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
