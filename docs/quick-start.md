# Quick Start Guide

Follow these **5 simple steps** to complete your first render and A/B comparison in under two minutes.

---

<div class="lda-step" markdown>
### Step 1 — Place a CineCameraActor
Make sure you have at least one **CineCameraActor** placed in your level and framed on your asset.
</div>

<div class="lda-step" markdown>
### Step 2 — Open LookDev Assist
Click the **LookDev Assist** icon in the top Level Editor toolbar *(or open **Window → LookDev Assist**)*. You can float it freely or drag the tab onto any edge of your Level Viewport to split side-by-side.

Your scene cameras are detected automatically under **Cameras** in the top-left panel. Click the small **camera icon** on any row if you want to pilot your Level Viewport straight to that camera and adjust framing.
</div>

<div class="lda-step" markdown>
### Step 3 — Pick a Preset & Hit Render
1. Check the camera(s) you want to render *(cameras start unchecked on a new session—check one or click **All**)*.
2. Leave **Presets** on **Quick Draft (Default)** *(1080p PNG Beauty — fast and clean for look-dev iterations)*.
3. Click the blue **Render** button at the bottom left.

Your render automatically appears in the center viewer and gets added to that camera's filmstrip tab along the bottom.
</div>

<div class="lda-step" markdown>
### Step 4 — Make a Tweak & Render Again
Try adjusting a material roughness value or toggling a light off with the **Outliner eye icon** *(LookDev Assist automatically matches Outliner visibility!)*, then click **Render** again.

You now have two snapshots in your camera's timeline.
</div>

<div class="lda-step" markdown>
### Step 5 — Compare A vs. B
1. Click **A** on your first render thumbnail and **B** on your second thumbnail.
2. Drag the amber **Split Wipe** divider across the viewport to compare them side-by-side.
3. Click **Flicker** in the top-left bar and press ++space++ to rapidly flip between **A** and **B**.
4. Jot a short note underneath each thumbnail (e.g. `Key light off`) and press ++enter++ to save it.
</div>

---

## Where to Go Next

- Want to batch-render multiple angles? Read [Camera Select](cameras.md).
- Want to export PBR masks or custom AOVs? Read [Render Settings](render-settings.md).
- Want to compare Lumen vs. Path Tracing? Read [Deferred vs. Path Tracing](deferred-vs-path-tracing.md).
