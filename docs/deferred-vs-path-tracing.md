# Deferred vs. Path Tracing

LookDev Assist lets you switch between **Deferred (Lumen)** and **Path Tracer** in a single click—and compare the two side-by-side inside the exact same viewer.

![Lumen and Path Tracing Support](assets/path_tracing.jpg){ .doc-shot }

---

## Switching Render Paths

At the top of **Render Options**, click either side of the segmented toggle:

- **Deferred (Lumen)** *(Cyan)* — Uses Unreal's real-time raster/Lumen pipeline. Ideal for fast daily iterations, multi-pass AOV breakdowns, and matching in-game look-dev.
- **Path Tracer** *(Amber)* — Uses Unreal's unbiased ray-traced Path Tracer for ground-truth global illumination, reflections, shadows, and volumetric subsurface scattering on **Beauty** renders.

*(Note: Even when **Path Tracer** is active, any checked technical buffer passes or Custom AOVs automatically render cleanly through Deferred so your breakdown maps always work.)*

---

## Path Tracer Requirements

Before rendering with **Path Tracer**, confirm these settings under **Edit → Project Settings → Engine → Rendering**:

1. **Default RHI:** `DirectX 12` (Windows)
2. **Support Hardware Ray Tracing:** Enabled
3. **Path Tracing:** Enabled

*(Restart Unreal Editor after changing these settings.)*

---

## Path Tracer Controls

When **Path Tracer** is selected, dedicated controls appear directly beneath the toggle:

| Setting | Range | Recommended Values |
| :--- | :--- | :--- |
| **Samples / Pixel** | `1–2048` | **`64`** for quick drafts · **`128–256`** (Denoiser ON) for look-dev · **`512+`** (Denoiser OFF) for raw micro-detail with zero smoothing. |
| **Path Tracer Denoiser** | On / Off | Cleans noise effectively at moderate sample counts. Turn off at very high SPP (`512+`) if you want raw skin pores and fine normal maps completely untouched. |
| **Max Bounces** | `1–32` | **`12–16`** works well for character skin, eyes, hair, and studio bounce lighting. |
| **Filter Width** | `0.5–4.0` | **`1.5–2.0`** keeps fine detail and normal maps noticeably crisper than Unreal's default `3.0`. |

*(Built-in presets **Path Tracer Draft** and **Path Tracer High Quality** come pre-tuned with these settings.)*

---

## Cold-Render Shader Protection

In standard Unreal Engine, switching straight from a **Lit (Deferred)** viewport to a Path Tracer render can sometimes show grey checkerboard fallback materials (`WorldGridMaterial`) on the first render because Path Tracing hit-group shaders haven't compiled yet.

LookDev Assist prevents this automatically by traversing every scene material's full **`MaterialInstance → Parent → Base UMaterial`** hierarchy and synchronously completing shader and asset compilations before Frame 0 renders.

!!! tip "Comparing Lumen vs. Path Tracing for Skin & Hair"
    Subsurface Scattering (SSS) is evaluated physically via random-walk scattering in the Path Tracer vs. screen-space approximation in Deferred/Lumen—so ears, nostrils, and thin skin can read slightly warmer or stronger in Path Tracing. Render one **Deferred (Lumen)** frame and one **Path Tracer** frame, assign **A** and **B**, and drag the **Split Wipe** divider to dial in your material parity.
