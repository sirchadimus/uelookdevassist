# Troubleshooting & FAQ

Quick solutions to the most common setup and rendering questions.

---

### My Transparent PNG still has a solid/black background

Two things are required for transparent PNG cutouts in Unreal Engine:

1. Enable **Edit → Project Settings → Engine → Rendering → Postprocessing → Alpha Output** (`r.PostProcessing.PropagateAlpha = Enabled`) and restart the Editor.
2. Hide any opaque sky sphere, studio cyclorama/backdrop, or exponential height fog in your Outliner (with **Match Outliner Visibility** checked under *Render Options → Game Overrides*).
3. Check **Transparent Background (Alpha)** under **Output Settings** (or select **Quick Draft (Alpha)** / **High Quality (Alpha)**).

*(Tip: Click the **`RGB` / `Alpha`** button in the top viewer toolbar to inspect the grayscale alpha matte right inside LookDev Assist!)*

---

### Path Tracer says Hardware Ray Tracing / Path Tracing must be enabled

Path Tracing requires DirectX 12 and Project Settings flags enabled:

1. Open **Edit → Project Settings → Engine → Rendering**.
2. Set **Default RHI** to **DirectX 12**.
3. Check **Support Hardware Ray Tracing**.
4. Check **Path Tracing**.
5. Restart Unreal Editor.

---

### Turning lights on/off in the Outliner doesn't affect my renders

Make sure **Enable Game Overrides** and **Match Outliner Visibility** are both checked under **Render Options → Game Overrides** (enabled by default in all built-in presets).

When enabled, LookDev Assist mirrors your Editor Outliner eye-icon state—including lights, skylights, light-rig folders, post-process volumes, meshes, and hidden sublevels—into the temporary render world without modifying or dirtying your level.

---

### Running out of GPU VRAM on 4K / 8K or heavy MetaHuman renders

LookDev Assist automatically releases full-resolution viewer textures and runs garbage collection before every render, and keeps filmstrip thumbnails downscaled (`<= 512 px`). If a very heavy scene still approaches GPU memory limits:

1. **Uncheck `Disable Texture Streaming`** under *Game Overrides* (this setting forces mip 0 for every texture in the level, which can add several GB of VRAM).
2. **Check `Screen %`** under *CVARs*—watch the live `Internal: W × H` readout (e.g. 4K at 150% renders internally at 5760×3240).
3. **Enable `Low-VRAM Tiled Render (2×2)`** under *Game Overrides* to cut peak framebuffer VRAM by ~75%. *(Lock Exposure to Manual when using tiled rendering in Deferred/Lumen mode.)*

---

### Subsurface Scattering (SSS) looks stronger in Path Tracing than in Lumen

This is expected Unreal Engine behavior. Deferred/Lumen uses a screen-space Subsurface Profile approximation, whereas the **Path Tracer** evaluates physically-based random-walk volumetric scattering inside the mesh—often appearing slightly warmer or deeper on ears, nostrils, and thin skin regions. Use **Split Wipe** inside LookDev Assist to compare Lumen vs. Path Tracing side-by-side when tuning your SSS profile or scale.

---

### My renders are blurry when Depth of Field is active

By default, Unreal `CineCameraActor`s enable physical camera Depth of Field based on their Focus Distance and Aperture (`f-stop`). Either:

- Adjust the camera's **Focus Distance** / **Aperture** in Details (click the camera icon in LookDev Assist to pilot the camera and verify focus in your viewport), **or**
- Enable **Depth of Field** under **Render Options → Console Variables (CVARs)** and set it to **`0`** to cleanly disable DoF for Beauty renders (works in both Deferred and Path Tracer modes).

---

### Where does LookDev Assist store settings, presets, and notes?

LookDev Assist keeps all user data cleanly outside the plugin folder so plugin updates never wipe your work:

| Data | Location |
| :--- | :--- |
| **Last-used settings & Export Location** | `<ProjectRoot>/Saved/LookDevAssist/lookdev_settings.json` |
| **Custom user presets** | `<ProjectRoot>/Saved/LookDevAssist/Presets/*.json` |
| **Rendered images** | `<ExportLocation>/<CameraName>/` *(defaults to `<ProjectRoot>/Saved/LookDevAssist/Renders/`)* |
| **Timeline manifest & persistent notes** | `<ExportLocation>/lookdev_timeline.json` |

---

## Still Need Help?

If you run into a bug, crash, or unexpected behavior, submit a report using the support form below (please include your **Unreal Engine version**, **Render Path**, and any **Output Log** errors):

[:material-bug-outline: Submit a Bug Report / Support Request](https://docs.google.com/forms/d/e/1FAIpQLSf9Kj5_hd9ILm6wzrVdcuyqogbfa-D_kgemeg2M8zPkPE8pJg/viewform){ .md-button .md-button--primary }
