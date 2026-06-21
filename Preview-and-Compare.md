# Preview and Compare Nodes

Nine nodes for collecting, previewing, and comparing images and masks directly in the ComfyUI canvas — all RAM-only with no disk I/O.

---

## RAM Preview Image

**Category:** `WtlNodes/image`

Displays images in the node's preview panel without saving them to disk. A lightweight alternative to the built-in Save Image or Preview Image nodes when you only want to inspect results during a workflow session.

### How It Works

The image tensor is encoded to JPEG/PNG in memory and sent to the browser via WebSocket as base64 data. No file is created in the `output/` or `temp/` directories. The preview updates every time the node runs.

This is the same underlying mechanism used by all interactive nodes in this pack during their live preview loops.

### Parameters

| Parameter | Type | Description |
|---|---|---|
| `images` | IMAGE | One or more images to preview |

### Outputs

None — this is an output node (`OUTPUT_NODE = True`). The image is shown in the node preview; nothing is passed downstream.

### Tips

- Use this anywhere in the middle of a workflow to inspect intermediate results without writing anything to disk.
- Supports batches — all images in the batch are shown in sequence in the preview panel.

---

## Image Batch

**Category:** `WtlNodes/image`

Stacks multiple images into a single `IMAGE` tensor. New input slots appear automatically as you connect images.

### How It Works

All connected images are flattened frame-by-frame and stacked with `torch.stack`. Because a tensor requires uniform dimensions, any frame whose size differs from `image_1` is rescaled and center-cropped using ComfyUI's own `common_upscale(..., "center")` — the same method the built-in `ImageBatch` node uses. No black borders are added.

### Parameters

| Parameter | Type | Description |
|---|---|---|
| `image_1` | IMAGE | First image — sets the target dimensions |
| `image_2+` | IMAGE | Additional images — connect more to auto-expand slots |

### Outputs

| Output | Type | Description |
|---|---|---|
| `batch (crops to image 1 size)` | IMAGE | All frames stacked into a single `(B, H, W, C)` tensor |

### Tips

- Slots trim automatically when you disconnect: trailing empty slots are removed and the remaining inputs are re-labelled sequentially.
- Each input can itself be a multi-frame batch tensor — all frames from all inputs are included in the output.
- If you need to combine images of **different sizes without any cropping**, use **Image Combiner** instead.

---

## Mask Batch

**Category:** `WtlNodes/mask`

The mask equivalent of **Image Batch** — stacks multiple masks into a single `MASK` tensor. Works identically but for `(H, W)` mask tensors.

### Parameters

| Parameter | Type | Description |
|---|---|---|
| `mask_1` | MASK | First mask — sets the target dimensions |
| `mask_2+` | MASK | Additional masks — connect more to auto-expand slots |

### Outputs

| Output | Type | Description |
|---|---|---|
| `batch (crops to mask 1 size)` | MASK | All frames stacked into a single `(B, H, W)` tensor |

---

## Image Combiner

**Category:** `WtlNodes/image`

Combines multiple images into an **IMAGE list** and previews all of them in the node — without cropping or resizing and without writing to disk. The output carries ComfyUI's list icon (3×3 grid), meaning downstream nodes are called once per image in the list.

### How It Works

All connected images are collected frame-by-frame. Each frame is kept at its original dimensions and wrapped in its own `(1, H, W, C)` tensor. The entire collection is sent to the browser as a single RAM-only preview and returned as a Python list with `OUTPUT_IS_LIST = (True,)`.

Because `INPUT_IS_LIST = True` is also set, ComfyUI hands all inputs to a **single `execute` call** rather than looping once per frame — this is what allows all images to appear in the preview simultaneously.

### Parameters

| Parameter | Type | Description |
|---|---|---|
| `image_1` | IMAGE | First image (required) |
| `image_2+` | IMAGE | Additional images — connect more to auto-expand slots |

### Outputs

| Output | Type | Description |
|---|---|---|
| `images` | IMAGE *(list)* | Each image as a separate `(1, H, W, C)` tensor at its original size |

### Buttons

| Button | Color | Action |
|---|---|---|
| 📦 Save as ZIP | Purple | Packs all previewed frames as numbered PNGs into a single ZIP archive and downloads it |

### Tips

- The list output pairs naturally with any node that has `INPUT_IS_LIST` — each downstream node will be called once per image.
- Use this when images have different sizes and you need to preserve each one's original dimensions.
- The ZIP download uses a pure-JS uncompressed archive (no external library) — every file inside is a lossless PNG.

---

## Mask Combiner

**Category:** `WtlNodes/mask`

The mask equivalent of **Image Combiner** — combines multiple masks into a **MASK list** and previews all of them in the node. Each mask keeps its original dimensions.

### Parameters

| Parameter | Type | Description |
|---|---|---|
| `mask_1` | MASK | First mask (required) |
| `mask_2+` | MASK | Additional masks — connect more to auto-expand slots |

### Outputs

| Output | Type | Description |
|---|---|---|
| `masks` | MASK *(list)* | Each mask as a separate `(1, H, W)` tensor at its original size |

### Tips

- Masks are visualised as greyscale images in the preview panel.
- Like Image Combiner, pairs naturally with any downstream node that accepts a MASK list.

---

## RAM Image Compare

**Category:** `WtlNodes/image`

Compares two images side by side with an interactive divider, directly in the node's preview. No disk I/O. Supports two comparison modes: a draggable slide divider or a click-to-toggle reveal.

### How It Works

Both images are encoded to base64 in memory and embedded in the node's UI via a custom frontend component. The comparison widget is rendered in the node preview panel and allows real-time interactive comparison without saving either image.

**Modes:**

| Mode | Behavior |
|---|---|
| `slide` | A draggable vertical divider splits the two images. Drag left/right to reveal more of either image. |
| `click` | Click anywhere in the preview to toggle between image A and image B. |

### Parameters

| Parameter | Type | Default | Description |
|---|---|---|---|
| `compare_mode` | ENUM | slide | Comparison UI mode |
| `image_a` | IMAGE | — | First image (left side in slide mode) |
| `image_b` | IMAGE | — | Second image (right side in slide mode) |

### Outputs

None — output node only.

### Tips

- `slide` mode is best for comparing subtle differences (color grading before/after, sharpness, etc.).
- `click` mode is best for fast A/B decisions where you want to mentally snapshot each version.
- Works with any resolution — images are scaled to fit the node preview size.
- Useful as the final node after a color grading chain to compare the graded result against the original.

---

## Blind Comparer

**Category:** `WtlNodes/image`

A tournament bracket comparison tool that accepts any number of images and runs a series of blind head-to-head votes to determine the best one. Images are shown without labels so results aren't biased by generation order or naming.

### How It Works

The node accepts a dynamic number of images (`image_1`, `image_2`, ..., expanding as you connect more). When the workflow runs:

1. All connected images are collected into a bracket.
2. The first pair is displayed side by side in the node's preview.
3. Two buttons — **Vote Left** and **Vote Right** — appear in the UI.
4. The winning image advances to the next round; the loser is eliminated.
5. If an odd number of images is present in a round, the odd-one-out gets a **bye** (automatic advancement).
6. The bracket continues until one image remains — the champion is displayed.

The entire session is RAM-only: no images are saved.

### Parameters

| Parameter | Type | Description |
|---|---|---|
| `image_1` | IMAGE | First image (required) |
| `image_2+` | IMAGE | Additional images (connect more to auto-expand slots) |

### Outputs

None — output node only. The champion is displayed in the node preview at the end of the bracket.

### Tips

- Works best with 4, 8, or 16 images for clean bracket sizing (powers of 2 avoid byes).
- Useful after generating multiple style variations, sampler comparisons, or LoRA weight tests — run the Blind Comparer to find the objectively most appealing result without knowing which is which.
- The randomization of display order within each match prevents positional bias.
- After the champion is determined, you can identify which image it was by its slot number (image_N) in the node.
