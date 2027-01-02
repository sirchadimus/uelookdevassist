# Camera Select

LookDev Assist automatically detects every `CineCameraActor` in your active level—no Level Sequence or camera-cut setup needed.

![Camera Selection and Multi-Camera Renders](assets/multicam.jpg){ .doc-shot }

---

## Camera List Controls

The section header displays **`Cameras (checked/total)`** (for example, `Cameras (0/3)`). On a new session launch, cameras start **unchecked** so you always choose which angles to render—and the bottom button prompts **`Select Camera(s) to Render`** until at least one camera is checked.

| Control | Description |
| :--- | :--- |
| **Checkbox** | Marks a camera to be included in the next render batch. Checked cameras show a green **`● RENDER`** tag. |
| **Camera Name** | Clicking a camera's name selects it as the active camera and switches the bottom timeline strip to that camera's tab. |
| **Camera Pilot Icon** | Clicking the small Unreal camera icon on any row selects that camera, switches to its timeline tab, **and pilots (locks) your active Level Viewport** straight to that camera so you can tweak framing immediately. |
| **All / None** | Quickly check or uncheck every camera in the list. |
| **Refresh** | Manually rescans the active level for `CineCameraActor`s *(LookDev Assist also updates automatically when cameras are added, deleted, or when you open a new map)*. |

---

## Multi-Camera Batch Behavior

- **Single Click, Multiple Angles:** Check as many cameras as you need (e.g. `Camera_01_Front`, `Camera_02_Closeup`, `Camera_03_Profile`) and hit **Render**.
- **Organized Output Subfolders:** Each camera automatically exports to its own subfolder inside your **Export Location** (e.g. `<ExportLocation>/Camera_01_Front/`).
- **Dedicated Timeline Tabs:** Each camera gets its own timeline tab at the bottom so renders from different angles never get mixed together.
- **First-Camera Focus:** When a multi-camera batch completes, the center viewer automatically focuses on the **first camera** in your batch rather than jumping to the last one.

!!! tip "Hiding Camera Gizmos in the Outliner"
    Even with **Match Outliner Visibility** enabled, LookDev Assist never hides cameras—so you can safely hide camera actor gizmos in the Outliner to keep your viewport clean while still rendering through them.
