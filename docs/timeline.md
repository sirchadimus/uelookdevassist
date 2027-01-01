# Timeline

Every render you capture is automatically stored on a per-camera filmstrip timeline along the bottom of LookDev Assist—complete with pass badges, timestamps, and persistent artist notes.

![Render Timeline and Persistent Notes](assets/timeline_notes.jpg){ .doc-shot }

---

## Per-Camera Tabs

- Each camera gets its own dedicated tab along the top of the timeline strip showing its render count (e.g. `Camera_01_Front (4)`, `Camera_02_Closeup (3)`).
- Clicking a tab switches the filmstrip to that camera and previews its most recent render.

---

## Thumbnail Card Actions

| Element | Action |
| :--- | :--- |
| **Single-Click Thumbnail** | Loads that render into the center Image Viewer. |
| **Double-Click Thumbnail** | Opens the full-resolution image on disk in your OS default image viewer (Photoshop, Windows Photos, etc.). |
| **Pass Badge (Top-Right)** | Identifies the render pass (`Beauty`, `Roughness`, `World Normal`, or your Custom AOV name). |
| **`A` / `B` Pills** | Assigns the render to comparison slot **A** (Amber) or **B** (Cyan). |
| **Timestamp** | Displays the capture time (`HH:MM:SS`). |
| **`×` Button** | Removes that single thumbnail from the timeline view *(leaves the image file safely on disk)*. |

---

## Persistent Notes

- Click inside the **`Add note...`** text box beneath any thumbnail to record iteration notes (e.g. `Boosted key light`, `Roughness 0.5`, `Path tracing 128 SPP`).
- Press ++enter++ to save, or ++shift+enter++ to add a new line.
- **Scalable Layout:** Drag the horizontal splitter bar above the timeline up or down to resize thumbnails and expand the note area proportionally.
- **Survives Restarts & Re-Imports:** Notes are saved in a filename-keyed JSON sidecar (`lookdev_timeline.json`) inside your Export Location—so closing Unreal, clearing the timeline, and re-importing later **automatically restores all your notes**.

---

## Safe `Clear` & `Import`

- **`Clear`:** Removes all thumbnails from the active camera's timeline view to declutter your workspace. **It never deletes rendered files from disk**, and your persistent notes remain preserved.
- **`Import`:** Scans the active camera's subfolder inside your current **Export Location**, loads any PNG/EXR/JPEG files not already shown on the timeline, and automatically reattaches any previously saved notes matching those filenames.

!!! info "VRAM-Friendly Caching"
    Filmstrip thumbnails are cached as lightweight downscaled textures (`<= 512 px`) while the center viewer bounds full-resolution textures to at most 2 active A/B images—so you can keep unlimited renders on your timeline without bloating GPU VRAM.
