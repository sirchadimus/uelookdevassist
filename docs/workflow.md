# Workflow Guide

LookDev Assist is organized into three zones: **Controls** on the left, the **Image Viewer** in the center, and the **Per-Camera Filmstrip Timeline** along the bottom.

---

## Multi-Camera Selection & Viewport Pilot

![Multi-Camera Renders](assets/multicam.jpg){ .doc-shot }

- **Auto-Detection:** LookDev Assist automatically discovers all `CineCameraActor`s in your active level (sorted alphabetically) and updates as you add or delete cameras. Click **Refresh** anytime to rescan.
- **Batch Selection:** Check every camera you want to include in the render batch (marked with a green **`● RENDER`** tag), or use **All** / **None** for quick toggles.
- **1-Click Viewport Pilot (Camera Icon):** Click the **camera icon** on any camera row to simultaneously select that camera in LookDev Assist, switch to its timeline tab, and pilot/lock your active Level Viewport to that `CineCameraActor` so you can adjust framing immediately.
- **Dedicated Per-Camera Tabs:** When rendering multiple cameras, each camera receives its own timeline tab and its own export subfolder (e.g. `<ExportLocation>/Camera_01_Front/`). After a multi-camera batch finishes, the viewer automatically focuses on the **first camera** in your batch.

---

## Multi-Pass Renders & Custom AOVs

![One-Click Multi-Pass Renders](assets/multipass.jpg){ .doc-shot }

Check any combination of the **10 built-in render passes** (or use **All** / **None**):

| Pass | Best Used For |
| :--- | :--- |
| **Beauty** | Final lit look-dev frame (supports both **Deferred / Lumen** and **Path Tracer**). |
| **Lighting Only** | Pure diffuse lighting without albedo/color—ideal for evaluating key/fill/rim ratios. |
| **Detail Lighting** | Lighting + normal maps without base color—great for checking skin pores and micro-detail. |
| **Base Color** | Unlit diffuse albedo values to check texture balance and skin-tone calibration. |
| **Metallic** | Metallic mask verification (black = dielectric, white = metal). |
| **Roughness** | Surface roughness distribution and pore/specular breakup inspection. |
| **Specular** | Specular reflectance buffer. |
| **World Normal** | World-space normal map inspection for seam, smoothing, and normal-map checks. |
| **Subsurface Color** | Subsurface scattering (SSS) albedo mask for skin, foliage, and wax materials. |
| **Ambient Occlusion** | Screen-space / material ambient occlusion pass. |

!!! tip "Razor-Sharp Technical Buffers"
    All technical buffer passes and Custom AOVs automatically suppress **Depth of Field** (`r.DepthOfFieldQuality = 0`) during capture so diagnostic maps stay crisp—while **Beauty** continues to respect your camera's DoF and DoF slider.

### Adding Custom Post-Process Material AOVs

1. Click **`+ Add AOV`** under **Custom AOVs**.
2. Enter a **Pass Name** (e.g. `ZDepth`, `Clay`, `Wireframe`)—used for both the timeline badge and exported filename token `{pass_name}`.
3. Pick any **Post-Process Material** (or Material Instance) asset using the asset picker, or click the arrow to assign the currently selected Content Browser asset.
4. Keep the checkbox enabled to include it in your next render batch. All checked buffer passes and Custom AOVs are batched cleanly into a single render pass per camera.

---

## Image Viewer & A/B Comparisons

![Easy A/B Comparisons](assets/ab_compare.jpg){ .doc-shot }

Select any render thumbnail in the timeline to preview it, or assign **A** and **B** on any two thumbnails (even across different passes or timestamps) to compare them directly.

### Comparison Modes & Viewer Controls

| Control | Action |
| :--- | :--- |
| **Split Wipe** | Side-by-side comparison with a draggable amber vertical divider. |
| **Flicker** | Full-frame A/B toggle—press ++space++ (or click **Flicker** again) to rapidly flip between **A** and **B** and spot micro shader or lighting shifts. |
| **`⇄` (Swap A/B)** | Instantly swaps the **A** and **B** comparison slots. |
| **`RGB` / `Alpha`** | Switches between color **RGB** and a grayscale **Alpha Matte** preview (white = opaque, black = transparent) to inspect PNG transparency edges without leaving Unreal. |
| **Pan & Zoom** | Left- or middle-drag to pan, scroll wheel to zoom smoothly around the cursor. Strictly clipped inside the viewer bounds. |
| **`Fit` / ++f++ / Double-Click** | Fits the full image cleanly inside the viewer window. |
| **`1:1`** | Snaps to true 100% pixel-for-pixel zoom. |
| **`Copy`** | Copies the currently viewed render straight to the Windows clipboard for quick pasting into Slack, Discord, or PureRef. |
| **`Open Folder`** | Opens the render's folder in Windows Explorer with the file highlighted. |

---

## Render Timeline & Persistent Notes

![Render Timeline and Persistent Notes](assets/timeline_notes.jpg){ .doc-shot }

- **Per-Camera Tabs:** Switch between cameras along the top of the timeline strip to inspect each camera's render history independently.
- **Double-Click to Open:** Double-click any thumbnail to launch the full-resolution file on disk in your OS default image viewer (Photoshop, Windows Photos, etc.).
- **Scalable Persistent Notes:** Click inside the note field beneath any thumbnail to jot down iteration notes (e.g. `Roughness 0.5`, `Key light boosted`, `Path tracing`). Press ++enter++ to save or ++shift+enter++ for a new line. Drag the horizontal splitter above the timeline up or down to scale both thumbnails and notes proportionally.
- **Safe `Clear` & `Import`:**
  - **Clear** clears thumbnails from the active camera's timeline view **without deleting files on disk**.
  - **Import** scans the active camera's subfolder inside your current **Export Location** and restores any renders back into the timeline.
  - Because notes are saved in a filename-keyed JSON sidecar (`lookdev_timeline.json`), **your notes automatically survive Clear, Import, and Unreal Editor restarts**.
