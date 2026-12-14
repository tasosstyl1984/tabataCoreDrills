---
paths:
  - "js/admin.js"
  - "css/site.css"
  - "index.html"
---

# Admin crop display (locked)

Exercise images, the plan cover and the Ready pill share one crop dialog (`openCropDialog` → `layoutCropper`). Do not give the cover or the pill a separate crop layout.

## On open

- The photo keeps its own aspect ratio. Display size only: 72% of the fit scale, centered in Cropper's container (`getContainerData`).
- `viewMode` stays `0`. Mode `1` or `2` glues the photo to the top and bottom of the stage.
- `.crop-stage` padding stays `0`. The margin sits outside the checkerboard. Padding inside the stage makes Cropper's box taller than the visible area, so the photo sits low.
- Do not set a width or height on `cropper.container`. That node is the stage, not the cropper box.
- Do not cap `.cropper-canvas`, its wrap or the drag box with `max-height`.

## What may differ

- Exercise frame and export: 3:2, 1536×1024.
- Cover and pill frame and export: 8:5, 1200×750.
- The slider zooms in from the fit size. Fit recenters the whole photo. Dragging moves the aspect-locked frame.
