# Image Transform Nodes

Four nodes for geometric image manipulation — resize, rotate, zoom, and translate — all using configurable interpolation and supporting the [[Live Preview System]].

---

## Shared Concepts

### Interpolation Methods

All transform nodes expose an `interpolation` parameter with the same set of options:

| Method | Description |
|---|---|
| `nearest` | No interpolation, picks the nearest pixel. Fastest; produces a pixelated look. |
| `bilinear` | Linear interpolation between 4 neighboring pixels. Good balance of quality and speed. |
| `bicubic` | Cubic interpolation across 16 pixels. Sharper than bilinear, best for upscaling. |
| `lanczos` | High-quality sinc-based interpolation. Best quality for downscaling, slowest. |
| `area` | Pixel-area averaging. Best for significant downscaling, avoids aliasing. |

### Fit Modes (images)

When the transformed image does not fill the canvas exactly:

| Mode | Behavior |
|---|---|
| `crop` | Crops any areas that fall outside the canvas boundary |
| `adjust` | Adjusts (expands) the canvas to contain the full transformed image |
| `fit` | Scales the image to fit within the canvas with letterboxing/pillarboxing |
| `none` | No adjustment; content outside bounds is clipped |

### Background Color

`bg_color` fills any empty canvas areas created by transforms. Options: `black` or `white`.

---

## Image Resize

**Category:** `WtlNodes/image`

Resizes an image to a target size either by absolute pixel dimensions or by a multiplier. Supports multiple fit modes for non-uniform scaling.

### Parameters

| Parameter | Type | Range | Default | Description |
|---|---|---|---|---|
| `image` | IMAGE | — | — | Input image |
| `resize_by` | BOOLEAN | — | false (Absolute) | Toggle between Absolute (pixel dimensions) and Multiplier mode |
| `width` | INT | 64 to 8192 | 512 | Target width in pixels (used when `resize_by = Absolute`) |
| `height` | INT | 64 to 8192 | 512 | Target height in pixels (used when `resize_by = Absolute`) |
| `multiplier` | FLOAT | 0.1 to 8.0 | 1.0 | Scale factor applied to both dimensions (used when `resize_by = Multiplier`) |
| `interpolation` | ENUM | — | bilinear | Interpolation method (see above) |
| `fit_mode` | ENUM | crop / adjust / fit | crop | How to handle aspect ratio mismatch |
| `bg_color` | ENUM | black / white | black | Fill color for empty areas (used with `fit` mode) |
| `apply_type` | ENUM | — | none | Preview mode. See [[Live Preview System]]. |

### Outputs

| Output | Type | Description |
|---|---|---|
| `IMAGE` | IMAGE | Resized image |

### Tips

- `Multiplier` mode with `multiplier = 2.0` and `interpolation = bicubic` is useful for quick 2× upscaling in a workflow.
- `fit_mode = adjust` is useful when you want to guarantee the full image is visible at all times, even at the cost of changing output resolution.

---

## Image Rotation

**Category:** `WtlNodes/image`

Rotates an image by an arbitrary angle in degrees. Supports multiple modes for handling the canvas area revealed by rotation.

### Parameters

| Parameter | Type | Range | Default | Description |
|---|---|---|---|---|
| `image` | IMAGE | — | — | Input image |
| `rotate` | FLOAT | -360.0 to 360.0 | 0.0 | Rotation angle in degrees. Positive = counterclockwise. |
| `interpolation` | ENUM | — | bilinear | Interpolation method |
| `fit_mode` | ENUM | crop / fit / adjust / none | crop | How to handle the canvas after rotation |
| `bg_color` | ENUM | black / white | black | Fill color for areas revealed by rotation |
| `apply_type` | ENUM | — | none | Preview mode. See [[Live Preview System]]. |

### Outputs

| Output | Type | Description |
|---|---|---|
| `IMAGE` | IMAGE | Rotated image |

### Tips

- `fit_mode = none` keeps the original canvas size with black/white fill in corners — best for subtle tilts.
- `fit_mode = fit` scales the rotated image down to fit the original canvas, eliminating black corners.
- `fit_mode = adjust` expands the canvas to contain the full rotated image at original scale.

---

## Image Zoom

**Category:** `WtlNodes/image`

Zooms into or out of an image by a scale factor, with optional X/Y translation applied simultaneously. Useful for crop-zoom effects, Ken Burns-style animation frames, or generating variations at different framing.

### How It Works

The transform is a combined scale + translate affine operation applied to the image grid. The zoom is anchored to the image center — a zoom of 2.0 will expand the central region to fill the full canvas, cropping all edges.

`translate_x` and `translate_y` shift the image after zooming, allowing the zoom center to be offset from the frame center.

### Parameters

| Parameter | Type | Range | Default | Description |
|---|---|---|---|---|
| `image` | IMAGE | — | — | Input image |
| `zoom` | FLOAT | 0.1 to 5.0 | 1.0 | Zoom factor. 1.0 = no zoom; 2.0 = 2× crop-in; 0.5 = zoom out (shows edges). |
| `interpolation` | ENUM | — | bilinear | Interpolation method |
| `translate_x` | INT | -4096 to 4096 | 0 | Horizontal offset in pixels after zoom |
| `translate_y` | INT | -4096 to 4096 | 0 | Vertical offset in pixels after zoom |
| `bg_color` | ENUM | black / white | black | Fill for areas outside the image after zoom-out |
| `apply_type` | ENUM | — | none | Preview mode. See [[Live Preview System]]. |

### Outputs

| Output | Type | Description |
|---|---|---|
| `IMAGE` | IMAGE | Zoomed/translated image |

---

## Image Translation

**Category:** `WtlNodes/image`

Shifts an image horizontally and/or vertically by a fixed pixel offset. The simplest transform node — no scaling, no rotation.

### Parameters

| Parameter | Type | Range | Default | Description |
|---|---|---|---|---|
| `image` | IMAGE | — | — | Input image |
| `translate_x` | INT | -4096 to 4096 | 0 | Horizontal shift in pixels. Positive = right. |
| `translate_y` | INT | -4096 to 4096 | 0 | Vertical shift in pixels. Positive = down. |
| `bg_color` | ENUM | black / white | black | Color used to fill the area vacated by the shift |
| `apply_type` | ENUM | — | none | Preview mode. See [[Live Preview System]]. |

### Outputs

| Output | Type | Description |
|---|---|---|
| `IMAGE` | IMAGE | Translated image |
