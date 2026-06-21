# Mask Nodes

Eight nodes for processing and transforming masks — the geometric equivalents of the [[Image Transform]] nodes, plus dedicated mask-specific utilities. All interactive nodes support the [[Live Preview System]].

---

## Shared Concepts

### Enhanced Visibility

All four geometric mask transform nodes (Resize, Rotation, Zoom, Translation) include an `enhanced_visibility` toggle. When enabled, the preview background is filled solid red so the mask edges are clearly visible while you adjust the transform — without red, moving a dark mask over a dark background makes it nearly impossible to judge the position. The output MASK is unaffected by this setting.

### Interpolation Methods

Same as [[Image Transform]] nodes:

| Method | Description |
|---|---|
| `nearest` | No interpolation — preserves hard mask edges. Recommended for most masks. |
| `bilinear` | Smooth interpolation — softens mask edges. |
| `bicubic` | Higher quality smoothing. |
| `lanczos` | Highest quality, slowest. |
| `area` | Best for downscaling. |

> **Tip:** Use `nearest` interpolation for binary masks (segmentation, inpainting) to preserve hard edges. Use `bilinear` or above only if you intentionally want softened mask edges after the transform.

---

## RAM Preview Mask

**Category:** `WtlNodes/mask`

Displays a mask in the node's preview panel without saving anything to disk. The mask batch is converted to greyscale RGB and sent to the browser via WebSocket in memory — the same mechanism used by all interactive nodes during their live preview loops.

### Parameters

| Parameter | Type | Description |
|---|---|---|
| `mask` | MASK | The mask to preview |

### Outputs

None — output node only (`OUTPUT_NODE = True`). The mask is displayed as a greyscale image in the node preview.

### Tips

- Drop this anywhere in a mask chain to inspect intermediate masks without writing to disk.
- All masks in the batch are shown in sequence in the preview panel (white = masked, black = unmasked).

---

## Mask Batch (Handles Preview)

**Category:** `WtlNodes/mask`

Previews multiple masks of **different sizes** in a single node, without any resizing or cropping and without writing to disk. New input slots appear automatically as you connect masks — identical slot expansion behaviour to the Text Append node.

### How It Works

Each connected mask is unpacked frame-by-frame, converted to greyscale RGB in memory, and sent together to the browser via WebSocket. Because masks are never stacked into a tensor, there is no requirement that they share dimensions.

### Parameters

| Parameter | Type | Description |
|---|---|---|
| `mask_1` | MASK | First mask (required) |
| `mask_2+` | MASK | Additional masks — connect more to auto-expand slots |

### Outputs

None — output node only (`OUTPUT_NODE = True`). Nothing is passed downstream.

### Tips

- Use this when you have masks from different sources or at different resolutions that you want to inspect side by side without cropping.
- Slots trim automatically when you disconnect: trailing empty slots are cleaned up and remaining inputs are re-labelled sequentially.

---

## Mask Processor

**Category:** `WtlNodes/mask`

The primary mask editing utility. Dilates or erodes a mask to expand or shrink it, then optionally feathers (blurs) the edges for smooth transitions. Essential for fixing mask boundaries from segmentation models.

### How It Works

**Dilate/Erode:**
A morphological operation using an elliptical structuring element:
- `dilate_erode > 0`: Dilation — expands the white (masked) region outward by N pixels.
- `dilate_erode < 0`: Erosion — shrinks the white region inward by N pixels.
- `dilate_erode = 0`: No change to mask shape.

**Feathering:**
After dilation/erosion, a Gaussian blur of radius `feather` pixels is applied to the mask. This creates a soft, gradient edge instead of a hard binary boundary — important for natural-looking compositing.

### Parameters

| Parameter | Type | Range | Default | Description |
|---|---|---|---|---|
| `mask` | MASK | — | — | Input mask |
| `dilate_erode` | INT | -100 to 100 | 0 | Positive = dilate (expand). Negative = erode (shrink). In pixels. |
| `feather` | INT | 0 to 100 | 0 | Gaussian blur radius for edge softening. 0 = hard edges. |
| `apply_type` | ENUM | — | none | Preview mode. See [[Live Preview System]]. |

### Outputs

| Output | Type | Description |
|---|---|---|
| `MASK` | MASK | Processed mask |

### Tips

- **Typical workflow:** After a segmentation model outputs a mask, use `dilate_erode = 3–8` to expand slightly beyond the detected edges (reduces subject clipping), then `feather = 10–30` for a natural blend.
- Erosion (`dilate_erode = -3` to `-10`) is useful for removing thin fringe artifacts from segmentation masks.
- Feathering alone (at `dilate_erode = 0`) is useful when you want a gradient edge on an existing binary mask.

---

## Mask Filter

**Category:** `WtlNodes/mask`

Filters a batch of masks by their pixel area, keeping only masks that fall within a specified size range. Useful after segmentation models that detect multiple objects — this lets you keep only objects of a certain size and discard the rest.

### How It Works

For each mask in the batch, the node counts the number of non-zero pixels (the area). The `keep` parameter determines which masks pass through:

| `keep` value | Condition |
|---|---|
| `above_x` | Keep masks with area **above** `area_x` pixels |
| `below_x` | Keep masks with area **below** `area_x` pixels |
| `between_x_y` | Keep masks with area **between** `area_x` and `area_y` pixels |

Masks that do not meet the condition are zeroed out (replaced with a blank mask of the same dimensions).

### Parameters

| Parameter | Type | Range | Default | Description |
|---|---|---|---|---|
| `masks` | MASK | — | — | Input mask batch |
| `area_x` | INT | 0 to 10,000,000 | 3000 | Primary area threshold in pixels |
| `area_y` | INT | 0 to 10,000,000 | 5000 | Secondary area threshold (used with `between_x_y`) |
| `keep` | ENUM | above_x / below_x / between_x_y | above_x | Filter condition |
| `apply_type` | ENUM | — | none | Preview mode. See [[Live Preview System]]. |

### Outputs

| Output | Type | Description |
|---|---|---|
| `MASK` | MASK | Filtered mask batch (non-matching masks are zeroed) |

### Tips

- For person segmentation: `keep = above_x`, `area_x = 5000` typically filters out small background detections.
- For isolating small details: `keep = between_x_y` with a tight range.
- Values are in absolute pixels — scale thresholds based on your image resolution.

---

## Mask Resize

**Category:** `WtlNodes/mask`

Resizes a mask to a target size, with the same Absolute/Multiplier modes and fit options as [[Image Transform#Image Resize]].

### Parameters

| Parameter | Type | Range | Default | Description |
|---|---|---|---|---|
| `mask` | MASK | — | — | Input mask |
| `resize_by` | BOOLEAN | — | false (Absolute) | Toggle between Absolute (pixel dimensions) and Multiplier mode |
| `width` | INT | 64 to 8192 | 512 | Target width (Absolute mode) |
| `height` | INT | 64 to 8192 | 512 | Target height (Absolute mode) |
| `multiplier` | FLOAT | 0.1 to 8.0 | 1.0 | Scale factor (Multiplier mode) |
| `interpolation` | ENUM | — | nearest | Interpolation method. Default `nearest` for binary mask integrity. |
| `fit_mode` | ENUM | crop / adjust / fit | crop | Canvas fit behavior |
| `enhanced_visibility` | BOOLEAN | — | false | Fills preview background red to make mask edges visible during adjustment |
| `apply_type` | ENUM | — | none | Preview mode. See [[Live Preview System]]. |

### Outputs

| Output | Type | Description |
|---|---|---|
| `MASK` | MASK | Resized mask |

---

## Mask Rotation

**Category:** `WtlNodes/mask`

Rotates a mask by an arbitrary angle in degrees. Identical functionality to [[Image Transform#Image Rotation]] but operating on MASK type.

### Parameters

| Parameter | Type | Range | Default | Description |
|---|---|---|---|---|
| `mask` | MASK | — | — | Input mask |
| `rotate` | FLOAT | -360.0 to 360.0 | 0.0 | Rotation angle in degrees |
| `interpolation` | ENUM | — | nearest | Interpolation method |
| `fit_mode` | ENUM | crop / fit / adjust / none | crop | Canvas fit behavior |
| `enhanced_visibility` | BOOLEAN | — | false | Fills preview background red to make mask edges visible during adjustment |
| `apply_type` | ENUM | — | none | Preview mode. See [[Live Preview System]]. |

### Outputs

| Output | Type | Description |
|---|---|---|
| `MASK` | MASK | Rotated mask |

---

## Mask Zoom

**Category:** `WtlNodes/mask`

Zooms and optionally translates a mask. Identical functionality to [[Image Transform#Image Zoom]] but operating on MASK type.

### Parameters

| Parameter | Type | Range | Default | Description |
|---|---|---|---|---|
| `mask` | MASK | — | — | Input mask |
| `zoom` | FLOAT | 0.1 to 5.0 | 1.0 | Zoom factor. 1.0 = no change. |
| `translate_x` | INT | -4096 to 4096 | 0 | Horizontal offset after zoom |
| `translate_y` | INT | -4096 to 4096 | 0 | Vertical offset after zoom |
| `interpolation` | ENUM | — | nearest | Interpolation method |
| `enhanced_visibility` | BOOLEAN | — | false | Fills preview background red to make mask edges visible during adjustment |
| `apply_type` | ENUM | — | none | Preview mode. See [[Live Preview System]]. |

### Outputs

| Output | Type | Description |
|---|---|---|
| `MASK` | MASK | Zoomed/translated mask |

---

## Mask Translation

**Category:** `WtlNodes/mask`

Shifts a mask horizontally and/or vertically by a pixel offset. Identical to [[Image Transform#Image Translation]] but for MASK type.

### Parameters

| Parameter | Type | Range | Default | Description |
|---|---|---|---|---|
| `mask` | MASK | — | — | Input mask |
| `translate_x` | INT | -4096 to 4096 | 0 | Horizontal shift in pixels |
| `translate_y` | INT | -4096 to 4096 | 0 | Vertical shift in pixels |
| `enhanced_visibility` | BOOLEAN | — | false | Fills preview background red to make mask edges visible during adjustment |
| `apply_type` | ENUM | — | none | Preview mode. See [[Live Preview System]]. |

### Outputs

| Output | Type | Description |
|---|---|---|
| `MASK` | MASK | Translated mask |
