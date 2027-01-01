# Installation & Setup

LookDev Assist is an **Editor-only** plugin—it adds zero runtime overhead to packaged games and never modifies or pollutes your project's Content Browser.

---

## Installing from Fab (Epic Games Launcher)

1. Purchase or claim **LookDev Assist** on **Fab**.
2. Open the **Epic Games Launcher → Unreal Engine → Library → Fab Library**.
3. Click **Install to Engine** and choose your Unreal Engine version (**5.7**, **5.8**, or **5.9**).
4. Open your Unreal Engine project and navigate to **Edit → Plugins**.
5. Search for **LookDev Assist**, check **Enabled**, and click **Restart Now**.

---

## Manual Project Installation

If installing a standalone plugin ZIP directly into a single project:

1. Unzip the archive so you have a folder named `UELookDevAssist` containing `UELookDevAssist.uplugin`, `Binaries/`, and `Resources/`.
2. Copy that folder into your project's `Plugins` directory:
   ```text
   <YourProject>/Plugins/UELookDevAssist/
   ```
   *(Create the `Plugins` folder next to your `.uproject` file if it doesn't exist.)*
3. Launch your project in the matching Unreal Engine version (`5.7`, `5.8`, or `5.9`).
4. If prompted to enable `UELookDevAssist` or its built-in dependencies (**Movie Render Queue**, **Level Sequence Editor**), click **Yes** and restart the Editor.

---

## Launching the Window

Once enabled, open LookDev Assist from either location:

- **Top Level Editor Toolbar:** Click the **LookDev Assist** layered prism icon in the plugin toolbar area.
- **Main Menu:** **Window → LookDev Assist**.

LookDev Assist opens as a native **dockable Editor tab**:

- **Split beside your Level Viewport:** Drag the **LookDev Assist** tab onto any edge of your Level Viewport to work side-by-side with your scene.
- **Float freely:** Undock it onto a second monitor (or anywhere on screen) for a clean, distraction-free workspace. Unreal automatically remembers your preferred docked or floating layout between sessions.

---

## Optional Project Settings

LookDev Assist works out of the box for standard **Deferred (Lumen)** renders. Enable the following Unreal Project Settings only if you plan to use **Path Tracing** or **Transparent PNG (Alpha)** exports:

### Enabling Path Tracer Support

1. Open **Edit → Project Settings → Engine → Rendering**.
2. Under **Default RHI**, ensure **DirectX 12** is selected (Windows).
3. Enable **Support Hardware Ray Tracing** (`r.RayTracing = 1`).
4. Enable **Path Tracing** (`r.PathTracing = 1`).
5. Restart Unreal Editor if prompted.

### Enabling Transparent PNG (Alpha) Exports

1. Open **Edit → Project Settings → Engine → Rendering → Postprocessing**.
2. Set **Alpha Output** (`r.PostProcessing.PropagateAlpha`) to **Enabled**.
3. Restart Unreal Editor if prompted.
4. Hide any sky sphere, fog, or studio backdrop with the Outliner eye icon (ensure **Match Outliner Visibility** is checked under *Render Options → Game Overrides*), then pick **Quick Draft (Alpha)**, **High Quality (Alpha)**, or check **Transparent Background (Alpha)** under **Output Settings**.

!!! note "Clean Project Footprint"
    LookDev Assist never saves temporary sequences, settings, or render caches inside your `Content/` or `Plugins/` folders. All user settings and custom presets live in `<YourProject>/Saved/LookDevAssist/`, and renders export cleanly to your chosen **Export Location** (defaulting to `<YourProject>/Saved/LookDevAssist/Renders/`).
