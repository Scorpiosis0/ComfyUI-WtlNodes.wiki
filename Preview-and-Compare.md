# Preview and Compare Nodes

Three nodes for viewing and comparing images directly in the ComfyUI canvas — all RAM-only with no disk I/O.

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

- Use this anywhere in the middle of a workflow to inspect intermediate results without disrupting the pipeline with a Save Image node.
- Supports batches — all images in the batch are shown in sequence in the preview panel.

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
