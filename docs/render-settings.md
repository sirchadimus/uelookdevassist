# Render Settings

All render passes, Custom AOVs, Anti-Aliasing, Game Overrides, and Console Variables (CVARs) live in one organized sidebar—no Movie Render Queue graph editing required.

![Render Passes and Custom AOVs](assets/multipass.jpg){ .doc-shot }

---

## Render Passes & Custom AOVs

Check any combination of the **10 built-in passes** (or click **All** / **None**):

| Pass | Best Used For |
| :--- | :--- |
| **Beauty** | Final lit look-dev frame *(supports both Deferred/Lumen and Path Tracer)*. |
| **Lighting Only** | Pure diffuse lighting without albedo—ideal for evaluating key/fill/rim lighting balance. |
| **Detail Lighting** | Lighting + normal maps without base color—great for inspecting skin pores and micro-detail. |
| **Base Color** | Unlit diffuse albedo map for checking texture values and color calibration. |
| **Metallic** | Metallic mask check (`0` = dielectric, `1` = metal). |
| **Roughness** | Surface roughness map and specular breakup verification. |
| **Specular** | Specular reflectance buffer. |
| **World Normal** | World-space normal inspection for seams, smoothing groups, and normal maps. |
| **Subsurface Color** | Subsurface scattering (SSS) albedo mask. |
| **Ambient Occlusion** | Screen-space / material ambient occlusion pass. |

!!! tip "Automatic Crisp Technical Passes"
    Technical buffer passes and Custom AOVs automatically disable **Depth of Field** (`r.DepthOfFieldQuality = 0`) so diagnostic masks stay sharp, while **Beauty** continues to respect your camera's DoF and DoF slider.

### Custom Post-Process Material AOVs
1. Click **`+ Add AOV`** under **Custom AOVs**.
2. Enter a **Pass Name** (e.g. `ZDepth`, `Clay`, `Wireframe`)—used for both the timeline badge and the `{pass_name}` filename token.
3. Assign any **Post-Process Material** (or Material Instance) via the asset picker.
4. Keep the checkbox enabled to batch-export it alongside your built-in passes.

---

## Render Options

![Render Controls in One Panel](assets/render_controls.jpg){ .doc-shot }

Collapsed sections display a concise inline summary (e.g. `1x · Default · 8 warm-up` or `Cine · LOD0 · Outliner`) so you can verify active settings without expanding every section.

### Anti-Aliasing
- **Spatial Samples (`1–256`):** Sub-pixel jittered samples averaged per still frame (used for Deferred/Lumen and technical passes).
- **Override Anti-Aliasing & AA Method (`None`, `FXAA`, `TAA`, `TSR`):** Pair **None** with **8+ Spatial Samples** for ultra-crisp renders with zero temporal blur.
- **Engine Warm-Up / Render Warm-Up:** Allows Lumen GI, reflections, cloth/hair, and exposure to settle before Frame 0 is captured.

### Game Overrides
Applied temporarily during capture only—your Editor viewport settings are never altered.

- **Enable Game Overrides:** Master toggle for the overrides below.
- **Cinematic Quality Scalability:** Temporarily bumps all scalability groups to Cinematic during render.
- **Disable Texture Streaming:** Forces mip 0 across textures for maximum sharpness. *(Uses more GPU VRAM on 8–12 GB cards—leave OFF in heavy scenes if you approach VRAM limits.)*
- **Force LOD 0:** Locks static meshes, skeletal meshes, MetaHumans, and hair grooms to highest-detail LOD 0.
- **Disable Grass / Foliage Culling:** Prevents distance culling on grass and foliage during environment renders.
- **Match Outliner Visibility *(ON by default)*:** Automatically mirrors your Editor **Outliner eye-icon** state (lights, skylights, light-rig folders, post-process volumes, backdrops, meshes, and hidden sublevels) onto the temporary render world—so what you hide in your viewport stays hidden in your renders without modifying or dirtying your level.
- **Low-VRAM Tiled Render (2×2):** Splits heavy 4K–8K renders into 2×2 tiles (10% overlap, paged to system RAM) to reduce peak framebuffer VRAM by ~75%.

!!! warning "Low-VRAM Tiled Render Note (Deferred / Lumen)"
    In Deferred (Lumen) mode, Unreal alters/disables Auto-Exposure and Vignette and evaluates Lumen screen traces per tile, which can subtly shift brightness or bounce lighting compared to non-tiled renders. Lock Exposure to **Manual** for consistent brightness; tiled rendering behaves cleanest in **Path Tracer** or with Bloom disabled.

### Console Variables (CVARs)
- **Depth of Field (`0–4`):** Overrides `r.DepthOfFieldQuality` on Beauty passes *(when set to `0` in Path Tracer mode, also disables `r.PathTracing.EnableReferenceDOF`)*.
- **Bloom (`0–5`):** Overrides `r.BloomQuality`.
- **Screen % (`25–200%`):** Overrides `r.ScreenPercentage` for supersampling, displaying a live **`Internal: W × H`** readout and an amber VRAM warning above 4K.
- **Lumen Reflections Override:** Enables `r.Lumen.Reflections.Allow` with sliders for **Max Roughness** (`0.0–1.0`) and **Max Bounces** (`1–8`).
- **Virtual Shadow Maps (VSM) High Quality:** Enhances local VSM resolution LOD bias and SMRT ray/sample counts.
- **Nanite Full-Detail Ray Tracing:** Sets `r.RayTracing.Nanite.Mode = 1` so ray-traced shadows, Lumen, and Path Tracing trace full-detail Nanite geometry rather than fallback meshes.
- **Custom CVARs (`+ Add Custom CVAR`):** Add any Unreal console variable key-value pair—applied cleanly per render and reverted automatically afterward.
