# Output Settings

Control your exported file format, bit depth, transparency/linear color, resolution, and export folder directly from the bottom of the left panel.

![Output Settings](assets/presets_output.jpg){ .doc-shot }

---

## File Format & Bit Depth

| Format | Bit Depths | Contextual Option | Best Used For |
| :--- | :--- | :--- | :--- |
| **PNG** | `8-bit`, `16-bit` | **Transparent Background (Alpha)** | Daily look-dev, portfolio stills, alpha cutouts, Photoshop review. |
| **EXR** | `16-bit`, `32-bit` float | **Disable Tone Curve (Linear)** | High-dynamic-range compositing in Nuke, Photoshop, or DaVinci Resolve. |
| **JPEG** | `8-bit` | — | Lightweight quick shares and small file sizes. |

### Transparent Background (Alpha) — PNG
When **PNG** is selected, check **Transparent Background (Alpha)** to preserve the alpha channel (when unchecked, PNG alpha is flattened cleanly to opaque).

- Requires **Edit → Project Settings → Engine → Rendering → Postprocessing → Alpha Output** set to **Enabled** (restart Editor after changing).
- Hide any sky sphere, fog, or studio backdrop with the Outliner eye icon *(with **Match Outliner Visibility** enabled under Game Overrides)*.
- Use the **`RGB` / `Alpha`** toggle in the center viewer bar to verify your alpha matte right inside Unreal.

### Disable Tone Curve (Linear) — EXR
When **EXR** is selected, check **Disable Tone Curve (Linear)** to bypass Unreal's filmic tone curve and export scene-referred linear data for external grading or compositing. *(LookDev Assist applies a soft preview tonemap in the in-plugin viewer so linear HDR EXRs still look readable on screen without altering the raw file on disk.)*

!!! note "Opening 16-bit EXRs in Adobe Photoshop"
    When `16-bit` EXR is selected, LookDev Assist writes genuine **16-bit half-float (`HALF`)** EXR files (~half the file size of 32-bit float). Because Adobe Photoshop does not have a 16-bit floating-point editing mode (only 16-bit integer and 32-bit float), Photoshop automatically displays *all* OpenEXR files in **32-bit** mode when opened. Applications like Nuke, DaVinci Resolve, and Blender read the native 16-bit half-float channels directly.

---

## Resolution

Pick a preset from the **Resolution** dropdown—**1080p (`1920×1080`)**, **1440p (`2560×1440`)**, or **4K (`3840×2160`)**—or type any **Custom** Width and Height (`64` to `16384` pixels) directly into the `Width × Height` fields.

---

## File Naming & Organization

LookDev Assist automatically names each render cleanly using the camera name, pass name, and render timestamp so successive iterations and multi-pass batches never overwrite each other:

```text
<ExportLocation>/<CameraName>/<CameraName>_<PassName>_<YYYYMMDD_HHMMSS>.<ext>
```

For example:

```text
.../Renders/Camera_01_Front/Camera_01_Front_Beauty_20260412_143022.png
.../Renders/Camera_01_Front/Camera_01_Front_WorldNormal_20260412_143022.png
```

---

## Export Location

- **Default on first startup:** `<YourProject>/Saved/LookDevAssist/Renders`
- Click **`...`** to browse for any custom folder on disk.
- LookDev Assist automatically organizes files into **per-camera subfolders** inside your Export Location (e.g. `.../Renders/Camera_01_Front/`).
- Your Export Location is saved per-project and **never overwritten when switching Presets**.
