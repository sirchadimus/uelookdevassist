# Presets

LookDev Assist ships with **8 ready-to-use built-in presets** and lets you save, update, and reuse your own custom studio configurations.

![Presets and Output Controls](assets/presets_output.jpg){ .doc-shot }

---

## Built-In Presets (Read-Only)

Built-in presets are marked **`Default`** in the dropdown and stay protected so you always have clean baselines to return to. On a fresh project launch, **Quick Draft** is selected automatically.

| Preset | Render Path | Passes | Resolution | Format | Key Settings |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Quick Draft** *(Default)* | Deferred (Lumen) | Beauty | `1920×1080` | PNG 8-bit | 1 Spatial · 8 Warm-Up · Cinematic · LOD 0 · Outliner Vis |
| **Quick Draft (Alpha)** | Deferred (Lumen) | Beauty | `1920×1080` | PNG 8-bit + Alpha | Same as Quick Draft with **Transparent Background (Alpha)** ON |
| **High Quality** | Deferred (Lumen) | Beauty | `3840×2160` | PNG 16-bit | 8 Spatial · AA None · 32 Warm-Up · Disable Streaming · Lumen Boost · VSM HQ · Nanite RT |
| **High Quality (Alpha)** | Deferred (Lumen) | Beauty | `3840×2160` | PNG 16-bit + Alpha | Same as High Quality with **Transparent Background (Alpha)** ON |
| **Path Tracer Draft** | Path Tracer | Beauty | `1920×1080` | PNG 8-bit | 64 SPP · Denoiser ON · 12 Bounces · Filter 2.0 · 8 Warm-Up · Nanite RT |
| **Path Tracer High Quality** | Path Tracer | Beauty | `3840×2160` | PNG 16-bit | 256 SPP · Denoiser ON · 16 Bounces · Filter 2.0 · Disable Streaming · Nanite RT |
| **AOV Breakdown** | Deferred (Lumen) | 8 Passes *(Beauty, Detail Lighting, Base Color, Metallic, Roughness, Specular, World Normal, AO)* | `2560×1440` | PNG 8-bit | 4 Spatial · AA None · 24 Warm-Up · Disable Streaming |
| **Linear EXR Comp** | Deferred (Lumen) | 7 Passes *(Beauty + 6 PBR Buffers)* | `3840×2160` | EXR 16-bit Linear | Disable Tone Curve ON · 8 Spatial · AA None · 32 Warm-Up · Disable Streaming · Lumen Boost · VSM HQ · Nanite RT |

---

## Working With Custom Presets

- **Modify Any Setting Freely:** Selecting a built-in preset never locks your controls—change resolution, passes, samples, or CVARs freely for one-off renders.
- **Preset-Relative `● Modified` Dots:** Amber **`● Modified`** indicators compare your current Render Options against the **currently selected preset**. Click **Reset** on any section (or **Reset All**) to snap back to that preset's baseline.
- **Save As:** Click **Save As**, type a name (e.g. `Portfolio 4K Turntable`), and press ++enter++ to save your passes, Render Options, and Output Settings as a **Custom** preset.
- **Update:** When a Custom preset is selected, click **Update** to overwrite it in place without needing to delete and re-save.
- **Delete:** Removes the currently selected Custom preset (disabled for built-in Defaults).

!!! note "Export Location Stays Separate"
    Switching or saving presets **never overwrites your Export Location**—your chosen output folder is persisted independently per project.

### Where Custom Presets Are Saved
Custom presets are stored as clean JSON files inside:
```text
<YourProject>/Saved/LookDevAssist/Presets/
```
You can copy those `.json` files between projects or share them with teammates.
