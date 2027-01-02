# LookDev Assist

**Render. Compare. Refine.** — Zero-setup multi-camera, multi-pass, and Path Tracer still rendering with a built-in A/B Split-Wipe & Flicker timeline, made for **Character, Prop, and Environment Look-Dev Artists** in Unreal Engine.

<!-- FAB LINK: Replace https://www.fab.com below with your live Fab listing URL once published -->
<div class="lda-cta-row" markdown>
[Quick Start Guide :material-arrow-right:](quick-start.md){ .md-button .md-button--primary }
<span class="lda-fab-link"><strong>Available on Fab:</strong> <a href="https://www.fab.com" target="_blank" rel="noopener">View LookDev Assist on Fab</a> <em>(listing link coming soon)</em></span>
</div>

![LookDev Assist Overview](assets/hero_cover.jpg){ .doc-hero }

---

## About the Plugin

Checking a skin shader tweak, lighting rig change, or roughness adjustment in Unreal normally means wiring up a Level Sequence, configuring Movie Render Queue or Movie Render Graph, exporting stills to disk, and alt-tabbing to an external viewer to compare iterations.

**LookDev Assist** pulls that entire loop into a single dockable Editor tab—split it beside your Level Viewport or float it cleanly on a second monitor, with **zero Sequencer or Movie Render Queue setup required**.

---

## Key Features

<div class="lda-features" markdown>

- **Zero-Setup Multi-Camera Batching:** Detects every `CineCameraActor` in your level, lets you pilot the viewport to any camera in one click, and renders checked angles automatically.
- **10 Built-In Passes + Custom AOVs:** Batch-export Beauty, Lighting, and PBR diagnostic buffers alongside your own Post-Process Material AOVs in one pass.
- **Interactive A/B Comparisons:** Inspect changes right inside Unreal with a draggable **Split Wipe**, instant **Flicker** (++space++), **Swap A⇄B**, synced pan/zoom, and an **RGB / Alpha** matte view.
- **Per-Camera Timeline & Persistent Notes:** Dedicated filmstrip tabs with timestamps, double-click external open, non-destructive `Import` / `Clear`, and filename-keyed notes that survive restarts.
- **One-Click Lumen & Path Tracer:** Switch between Deferred (Lumen) and Path Tracer instantly, with dedicated Path Tracer controls and automatic cold-render shader flushing.
- **Presets & Production Output:** 8 built-in presets plus custom project presets, PNG / EXR / JPEG export with alpha and linear workflows, custom resolutions, and VRAM safeguards.
- **Match Outliner Visibility:** Hide lights, light-rig folders, backdrops, post-process volumes, or meshes with the Outliner eye icon—your renders match automatically without dirtying the level.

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

- **Last-Used Settings & Export Location:** `<YourProject>/Saved/LookDevAssist/lookdev_settings.json`
- **Custom Presets:** `<YourProject>/Saved/LookDevAssist/Presets/`
- **Rendered Images & Persistent Notes:** Your chosen **Export Location** *(defaults to `<YourProject>/Saved/LookDevAssist/Renders/`, with notes stored in `lookdev_timeline.json`)*
