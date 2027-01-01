# LookDev Assist

**Render. Compare. Refine.** — Zero-setup multi-camera, multi-pass, and Path Tracer still rendering with an integrated A/B Split-Wipe & Flicker timeline built for **Character, Prop, and Environment Look-Dev Artists** in Unreal Engine.

![LookDev Assist Overview](assets/hero_cover.jpg){ .doc-hero }

[:material-rocket-launch: Installation & Setup](installation.md){ .md-button .md-button--primary }
[:material-book-open-variant: Workflow Guide](workflow.md){ .md-button }
[:material-bug-outline: Report a Bug / Support](https://docs.google.com/forms/d/e/1FAIpQLSf9Kj5_hd9ILm6wzrVdcuyqogbfa-D_kgemeg2M8zPkPE8pJg/viewform){ .md-button }

---

## Why LookDev Assist?

Evaluating skin shading, roughness response, lighting rigs, or look-dev iterations inside Unreal normally requires setting up Level Sequences, configuring Movie Render Queue / Graph presets, exporting files to disk, and alt-tabbing to Photoshop to flip between renders.

**LookDev Assist** keeps the entire render-and-compare loop inside one clean Editor window—with **zero Sequencer or MRQ setup**.

<div class="lda-grid" markdown>
<div class="lda-card" markdown>
#### Zero-Setup Multi-Camera
Auto-detects all `CineCameraActor`s in your level, lets you pilot the viewport straight to any camera in one click, and renders checked cameras in a single batch.
</div>
<div class="lda-card" markdown>
#### 10 Built-In Passes + Custom AOVs
Export Beauty, Lighting, Base Color, Roughness, Specular, World Normal, Subsurface, AO, and your own Post-Process Material AOVs in one click.
</div>
<div class="lda-card amber" markdown>
#### Interactive A/B Comparison
Compare any two renders with a draggable **Split Wipe**, instant **Flicker** (`Space`), **Swap A⇄B**, synced pan/zoom, and **RGB / Alpha** matte inspection.
</div>
<div class="lda-card" markdown>
#### Per-Camera Timeline & Notes
Organized per-camera filmstrip tabs with timestamps, double-click external open, `Import` / `Clear`, and persistent per-render notes that survive restarts.
</div>
<div class="lda-card amber" markdown>
#### Deferred (Lumen) & Path Tracer
Switch between Lumen and Path Tracer in one click with dedicated controls for Samples/Pixel, Denoiser, Max Bounces, Filter Width, and cold-render shader protection.
</div>
<div class="lda-card" markdown>
#### Match Outliner Visibility
Hiding lights, light-rig folders, backdrops, post-process volumes, or meshes with the Outliner eye icon automatically hides them in renders without modifying your level.
</div>
</div>

---

## 3-Step Quick Start

1. **Open LookDev Assist** from the **LookDev Assist** icon in the top Level Editor toolbar (or **Tools → LookDev Assist**).
2. **Check one or more cameras** under **Cameras** *(click the camera icon on any row to pilot your viewport to that camera)* and pick a preset such as **Quick Draft**.
3. **Click Render** — your renders appear automatically in the per-camera filmstrip at the bottom. Click **A** and **B** on any two thumbnails to compare them with **Split Wipe** or **Flicker** (++space++).

---

## Supported Engine Versions & Platforms

| Requirement | Details |
| :--- | :--- |
| **Unreal Engine** | **5.7, 5.8, and 5.9** |
| **Platform** | Windows 64-bit (`Win64`) — Editor-only plugin |
| **Required Built-In Plugins** | `Movie Render Queue` and `Level Sequence Editor` *(auto-enabled)* |
| **Render Backends** | Movie Render Graph (MRG) on UE 5.8+; Movie Render Queue (MRQ) on UE 5.7 |
| **Output Formats** | PNG (8 / 16-bit + Alpha), EXR (16 / 32-bit float + Linear), JPEG (8-bit) |

!!! tip "Need help or found a bug?"
    Check the [Troubleshooting & FAQ](troubleshooting.md) page first, or submit a report anytime via the [Support Form](https://docs.google.com/forms/d/e/1FAIpQLSf9Kj5_hd9ILm6wzrVdcuyqogbfa-D_kgemeg2M8zPkPE8pJg/viewform).
