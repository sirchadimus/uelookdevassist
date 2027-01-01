# A/B Comparisons

Compare any two renders directly inside LookDev Assist—whether checking a lighting tweak, a roughness change, different passes, or **Lumen vs. Path Tracing**—without alt-tabbing to external software.

![Easy A/B Comparisons](assets/ab_compare.jpg){ .doc-shot }

---

## Assigning A & B

1. Click any thumbnail in the bottom timeline to preview it as a single image.
2. Click **`A`** (Amber) on one render card and **`B`** (Sky Cyan) on a second render card.
3. The center viewer immediately switches into **Split Wipe** mode with **A** on the left and **B** on the right.

*(You can compare renders from any timestamp or pass—and clicking **`⇄`** in the top toolbar swaps A and B instantly.)*

---

## Comparison Modes

### Split Wipe
- Displays **A** on the left and **B** on the right separated by a crisp amber vertical line with a center grip handle.
- Left-click and drag the divider handle smoothly across the frame to inspect shading, skin tones, lighting falloff, or normal detail side-by-side.

### Flicker Mode
- Click **Flicker** in the top-left toolbar to view **A** or **B** full-frame.
- Press ++space++ (or click **Flicker** again) to rapidly alternate between **A** and **B**—ideal for catching subtle specular, bounce-light, or silhouette shifts that a split line can hide.

---

## Viewer Toolbar & Shortcuts

| Control / Shortcut | Action |
| :--- | :--- |
| **Split Wipe / Flicker** | Switch between draggable split-wipe and full-frame flicker comparison. |
| **`⇄` (Swap A/B)** | Instantly swaps which render is assigned to **A** vs. **B**. |
| **`RGB` / `Alpha`** | Toggles between color **RGB** and a grayscale **Alpha Matte** preview *(white = opaque, black = transparent)*—works in both single and A/B modes! |
| **Left / Middle Drag** | Pan smoothly around zoomed-in renders *(always synced across A & B and strictly clipped inside the viewer bounds)*. |
| **Mouse Wheel** | Zoom smoothly toward the cursor (`5%`–`1600%`). |
| **`Fit` / ++f++ / Double-Click** | Auto-fits the image cleanly inside the viewer window. |
| **`1:1`** | Snaps to exact 100% pixel-for-pixel zoom. |
| **`Copy`** | Copies the active image directly to the Windows clipboard for quick pasting into PureRef, Discord, Slack, or reviews. |
| **`Open Folder`** | Opens the active image's folder in Windows Explorer. |
| **`Help`** | Opens the LookDev Assist About dialog with version info and quick links to **Documentation** and **Support**. |
